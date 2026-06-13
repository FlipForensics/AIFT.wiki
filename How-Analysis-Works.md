# How Analysis Works

This page describes the full analysis pipeline — from raw parsed CSV data to the final AI-generated findings.

## Pipeline Overview

```
Parsed CSVs
    │
    ▼
Date Filtering (7-day buffer when enabled)
    │
    ▼
Column Projection (from artifact_ai_columns.yaml)
    │
    ▼
Deduplication (optional, configurable)
    │
    ▼
Statistics Computation (record count, time range, top-20 values)
    │
    ▼
Token Budgeting & Template Selection
    │
    ├── Fits in budget ──► Single AI call per artifact
    │
    └── Exceeds budget ──► Chunked analysis with hierarchical merge
    │
    ▼
Per-Artifact Findings
    │
    ▼
Citation Validation (spot-check against source CSVs)
    │
    ▼
IOC Extraction (IPs, domains, hashes, etc.)
    │
    ▼
Cross-Artifact Summary
```

## Data Preparation

### Date Filtering

Date filtering narrows the AI analysis input to a relevant time window around your investigation:

1. **Explicit date range**: If you set an analysis date range in the UI, CLI (`--date-start` / `--date-end`), REST automation API (`date_range`), or MCP `aift_start_triage` (`date_range`), it is applied to every artifact selected for AI analysis.
2. **Parsing is unaffected**: Parsing writes artifact CSVs independently of the date filter. By default all rows are preserved, but a positive `analysis.artifact_csv_row_limit` caps parsed CSV output before analysis. The date filter only changes the data sent into AI analysis and the generated analysis-input CSVs.
3. **Buffer**: A **7-day buffer** is applied before and after the selected range.
4. **Rows without timestamps** are included unfiltered so timestamp-less evidence is not silently dropped.
5. **Projection order**: Date filtering runs against the source CSV schema before AI column projection, so timestamp columns can be omitted from the final AI-visible CSV without disabling the filter.

### Deduplication

When enabled (default: `True`, configured via `analysis.artifact_deduplication_enabled`), deduplication removes rows that differ only in timestamp or record-ID columns:

- **Variant columns**: Columns matching timestamp or identifier hints (e.g., `ts`, `timestamp`, `record_id`).
- **Base columns**: All other columns used for uniqueness comparison.
- Deduplicated rows are annotated with a `_dedup_comment` noting how many duplicates were removed.
- Analysis-input CSVs are written to `parsed_deduplicated/` next to the source `parsed/` directory. In current image-scoped cases, that means `images/<image_id>/parsed_deduplicated/`.
- The analysis-input CSV reserves `row_ref` for AIFT's generated source-row citation identifier. If parsed source data already contains a `row_ref` column, that source field is preserved as `source_row_ref` or a suffixed variant.

### Column Projection

If an `artifact_ai_columns.yaml` config file defines a projection for an artifact, only the specified columns are sent to the AI. This reduces noise and token usage by excluding low-value columns.

- Column matching is case-insensitive.
- Missing columns generate audit log warnings.
- If no projection is defined, all columns are included.

### Statistics Computation

For each artifact, the system computes:

- **Record count** after filtering
- **Time range** (earliest and latest timestamps)
- **Top-20 frequent values** per column, excluding low-signal values (`none`, `null`, `n/a`, `unknown`, `-`)

Statistics are only included in the prompt when the resolved analysis input budget is at least `shortened_prompt_cutoff_tokens` (see Small Context Mode below).

## Per-Artifact Analysis

### Prompt Construction

Each artifact analysis prompt is built from a template and includes these sections:

| Section | Content |
|---------|---------|
| **Priority Directives** | Numbered list prioritizing investigation context and DFIR checks |
| **Investigation Context** | Your investigation description |
| **IOC Targets** | All extracted indicators of compromise from the investigation context |
| **Artifact Identity** | Key, name, and description of the artifact |
| **Dataset Scope** | Total record count and time range |
| **Statistics** | Top-20 values per column (omitted in small context mode) |
| **Analysis Instructions** | Artifact-specific forensic guidance from `prompts/artifact_instructions/` |
| **Full Data** | The filtered, deduplicated CSV data |
| **Final Context Reminder** | Appended at the end to survive left-side truncation; repeats artifact identity, the full analyst-provided investigation context, and every extracted IOC target |

The system prompt (`prompts/system_prompt.md`) is sent separately and enforces forensic integrity rules: evidence-only analysis, mandatory citations, confidence ratings, and no fabrication.

AIFT also automatically appends the current date and time in UTC to every analysis and chat prompt, so the AI can relate evidence timestamps to the present.

### Artifact-Specific Instructions

Each artifact has a dedicated instruction file containing forensic-specific analysis guidance. The instruction directory is selected based on the detected OS type:

- **Windows:** `prompts/artifact_instructions/` (e.g., `evtx.md`, `prefetch.md`)
- **Linux:** `prompts/artifact_instructions_linux/` (e.g., `bash_history.md`, `wtmp.md`)

These are resolved through a 3-tier fallback:

1. Instruction file matching the artifact key in the OS-appropriate directory
2. Guidance fields from artifact metadata
3. Generic fallback message

## Chunking

### When Chunking Triggers

Chunking activates when the estimated token count of the full prompt (artifact prompt + system prompt) exceeds the reserved input budget. It also activates when the provider's CSV attachment fallback would inline the attachment and exceed that same budget.

### How Data Is Split

CSV data is split at **row boundaries**; no row is silently dropped or truncated:

1. The header row is preserved for every chunk.
2. Data rows are accumulated until adding the next row would exceed the CSV budget.
3. Each chunk gets the full prompt template with its portion of the data.
4. The Final Analysis Rules and Final Context Reminder are appended to every chunk.

The per-chunk CSV budget is **token-aware** rather than a fixed characters-per-token assumption. AIFT measures the token density of the actual CSV payload — token-dense data such as Cyrillic or CJK event logs packs far fewer characters into the same token budget than ASCII — and derives a character budget from the tokens available per chunk request. Each planned chunk prompt is then verified against the reserved input token budget, shrinking the budget and re-splitting on row boundaries in a bounded loop when needed. Rows are never truncated or dropped; a controlled error is raised only when a single CSV row by itself cannot fit within the input budget.

### Hierarchical Merge

After all chunks are analyzed independently, their findings are merged:

1. **Round 1**: Each chunk produces independent findings.
2. **Subsequent rounds**: Findings are grouped into batches that fit within the token budget, then merged using the `chunk_merge.md` prompt template. The AI deduplicates findings, resolves contradictions, and reorders by severity/confidence.
3. **Repeat** until a single consolidated result remains or the maximum number of rounds is reached.

**Maximum merge rounds**: Configurable via `analysis.max_merge_rounds` (default: **5**). The fallback triggers when this round limit is exceeded, and also when a merge batch prompt would exceed the reserved input token budget (for example, when batching cannot reduce the finding count, or a single finding is larger than the budget). In both cases the remaining partial findings are concatenated into a fallback merge prompt instead of failing the artifact, so the completed chunk analyses are never discarded. If the concatenated findings are still too large, each finding is capped to fit the fallback findings budget, with a minimum cap of 200 characters per finding before the final fallback merge request is sent. Any such truncation is surfaced as a visible processing warning and recorded in the case audit log.

All intermediate results are saved to the case directory:
- `artifact_{key}_chunk_{N}.md` — individual chunk analyses
- `artifact_{key}_merge_r{round}_b{batch}.md` — merge round results
- `artifact_{key}_merge_fallback.md` — fallback concatenation (if needed)

## Cross-Artifact Summary

After all individual artifact analyses complete, a cross-artifact summary is generated. The summary prompt includes:

- Priority directives and investigation context
- IOC targets extracted from the investigation context
- Host metadata (hostname, OS version, domain)
- All per-artifact findings

The AI correlates findings across artifacts to produce an executive summary, incident timeline, IOC status assessment, attack narrative, gaps/unknowns, and recommended next steps.

Before sending the summary prompt, AIFT checks the reserved input budget. If all per-artifact findings do not fit, it compresses them with `compress_findings.md` in bounded rounds, then rebuilds the summary prompt. Failed or unavailable artifact analyses are represented as `Analysis Failures / Data Gaps`, not as findings.

## Multi-Image Analysis

When a case contains multiple images, the analysis follows a three-phase pipeline. For full details, see [[Multi-Image Analysis|Multi-Image-Analysis]].

### Phase 1: Per-Artifact Analysis

For each image in the case, the standard single-image pipeline runs: date filtering for every artifact selected for AI, column projection, deduplication, statistics, token budgeting, per-artifact AI analysis (with chunking if needed), citation validation, and IOC extraction. The analyzer's state (OS type, CSV paths, date range, OS-specific artifact analysis instructions, and AI column projections) is swapped for each image under a thread lock to prevent concurrent state corruption. Progress events include `image_id` and `image_label` so the frontend can route updates to the correct image section.

### Phase 2: Per-Image Summary

After all artifacts for an image are analyzed, a cross-artifact summary is generated for that image using the standard `summary_prompt.md` template. This produces a per-system executive summary.

### Phase 3: Cross-Image Correlation

After all per-image summaries complete, a cross-image correlation step combines findings across systems. The `cross_image_prompt.md` template receives the investigation context, a metadata table of all systems (label, hostname, OS, domain, IPs), and all per-image summaries. The AI produces a structured cross-system analysis covering:

- Cross-system executive summary
- Cross-system connections (shared accounts, network paths, lateral movement)
- Multi-system timeline
- Patient zero assessment
- Shared IOCs across systems
- Scope assessment
- Gaps and recommendations

This phase is skipped for single-image cases.

The cross-image correlation prompt uses the same budget-fitting path. If all per-image summaries do not fit, AIFT compresses the per-image summary text with `compress_findings.md` before filling `{{per_image_summaries}}`.

### Result Structure

Current analysis results are image-scoped for both one-image and multi-image cases. The persisted result contains an `images` object keyed by image ID. `cross_image_summary` is `null` for single-image cases and populated only when cross-image correlation runs for two or more images:

```
{
    "images": {
        "<image_id>": {
            "label": "DC01",
            "per_artifact": [...],
            "summary": "...",
            "metadata": { "hostname": "...", "os_type": "...", ... }
        },
        ...
    },
    "cross_image_summary": "...",
    "model_info": { ... }
}
```

## Citation Validation

After each artifact analysis, cited values are spot-checked against the source CSV data. `analysis.citation_spot_check_limit` is the configured cap, but AIFT applies an internal minimum of **500** unique timestamps, row references, and column names per artifact. If more citations are present, AIFT selects deterministic coverage across first/last, evenly spaced, and uncommon normalized citation keys.

Three types of citations are validated:

| Citation Type | What's Checked |
|---------------|----------------|
| **ISO timestamps** | Normalized to multiple formats (with/without timezone, fractional seconds, T vs space separator) and searched in CSV timestamp columns |
| **Row references** | Row numbers verified to exist within the CSV |
| **Column names** | Three-tier matching: exact match, fuzzy match (case/whitespace-insensitive), or unverifiable |

Warnings are generated for timestamps not found in CSV, out-of-range row references, fuzzy column name matches, and unverifiable column names. Up to 10 warnings per artifact are logged to the audit trail, along with `citation_counts` totals for checked and skipped citations.

## IOC Extraction

Indicators of compromise are extracted from the investigation context using regex patterns:

| IOC Type | Examples |
|----------|----------|
| **URLs** | `https://example.com/payload` |
| **IPv4 addresses** | `192.168.1.100` |
| **Domains** | `evil.example.com` (filtered to exclude `.local`, `.lan`, `.internal`, filenames, and domains already in URLs) |
| **Hashes** | MD5 (32 hex), SHA-1 (40 hex), SHA-256 (64 hex) |
| **Email addresses** | `attacker@example.com` |
| **File paths** | Windows paths (`C:\Users\Admin\malware.exe`) and absolute POSIX paths (`/tmp/payload.sh`) |
| **Filenames** | Executables, scripts, and libraries (`.exe`, `.dll`, `.ps1`, `.bat`, `.lnk`, `.sh`, `.py`, `.elf`, `.so`, etc.) |
| **Suspicious tools** | Known tool keywords: mimikatz, rubeus, psexec, cobalt strike, bloodhound, metasploit, and others |

Each artifact prompt includes every extracted IOC value by category, with the AI instructed to classify each as Observed, Not Observed, or Not Assessable.

## Small Context Mode

When the resolved analysis input budget is below `shortened_prompt_cutoff_tokens` (default: **64,000 tokens**), the system switches to a smaller prompt template (`artifact_analysis_small_context.md`) that **omits the statistics section** to save tokens. All other prompt sections remain the same.

## Token Estimation

Token counts are estimated using a two-tier approach:

1. **Tiktoken** (when available and using OpenAI-compatible providers): Uses the model-specific BPE tokenizer, falling back to `cl100k_base` encoding.
2. **Character-based fallback**: ASCII characters are divided by 4 (the `TOKEN_CHAR_RATIO`), non-ASCII characters are multiplied by 1.5, and a 1.1x safety margin is applied.

## Configuration Reference

| Config Key | Default | Purpose |
|------------|---------|---------|
| `analysis.ai_max_tokens` | 128,000 | AI context window size |
| `analysis.ai_response_max_tokens` | 4,096 | Response token reserve |
| `analysis.ai_input_safety_margin_tokens` | 1,024 | Safety reserve before input budget checks |
| `analysis.shortened_prompt_cutoff_tokens` | 64,000 | Threshold for small context template |
| `analysis.artifact_csv_row_limit` | 0 | Parsed CSV row cap; 0 means unlimited |
| `analysis.artifact_deduplication_enabled` | True | Enable/disable row deduplication |
| `analysis.artifact_ai_columns_config_path` | `config/artifact_ai_columns.yaml` | Column projection config path |
| `analysis.citation_spot_check_limit` | 20 | Configured citation validation cap; AIFT applies a 500-per-category minimum |
| `analysis.max_merge_rounds` | 5 | Max hierarchical merge iterations |

## Prompt Audit Trail

Primary analysis prompts are saved to `cases/<uuid>/prompts/` as markdown files containing both the system prompt and user prompt. Artifact, chunk/merge, summary, and cross-image prompts are saved. Transient compression prompts used only to fit oversized summary/correlation input are not saved separately; their compressed output is reflected in the saved final prompt.
