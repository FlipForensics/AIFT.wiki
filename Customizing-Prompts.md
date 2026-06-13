# Customizing Prompts

All AI prompts in AIFT are plain Markdown files stored in the `prompts/` directory. You can edit them with any text editor — no code changes required.

## Prompt Template Files

### Core Templates

| File | Purpose | When Used |
|------|---------|-----------|
| `system_prompt.md` | Forensic analyst persona and rules | Every AI call (analysis, summary, and chat) |
| `artifact_analysis.md` | Full artifact analysis template | Per-artifact analysis when token budget allows statistics |
| `artifact_analysis_small_context.md` | Compact artifact analysis template | Per-artifact analysis when the resolved analysis input budget is below `shortened_prompt_cutoff_tokens` |
| `summary_prompt.md` | Cross-artifact correlation template | After all individual artifact analyses complete (per image in multi-image cases) |
| `cross_image_prompt.md` | Cross-system correlation template | After all per-image summaries complete (multi-image cases only) |
| `chunk_merge.md` | Hierarchical merge template | When chunked analysis needs to combine multiple chunk findings |
| `compress_findings.md` | Findings compression template | When chat context, cross-artifact summary input, or cross-image correlation input exceeds the available token budget |

### system_prompt.md

The system prompt establishes the AI's forensic analyst persona and enforces integrity rules. It is sent as the system message in every AI call. Key constraints include:

- Analyze **only** the data provided — no fabrication
- Cite specific records with timestamps and values
- State uncertainty explicitly
- Assign confidence ratings to findings
- Prioritize suspicious activity over baseline observations
- Note what evidence is missing or inconclusive

**Edit this file** to adjust the AI's overall behavior, add custom rules, or change the forensic analysis framework.

### artifact_analysis.md

The primary per-artifact analysis template. It uses these placeholders (filled automatically):

| Placeholder | Content |
|-------------|---------|
| `{{priority_directives}}` | Numbered list of analysis priorities derived from investigation context |
| `{{investigation_context}}` | User's investigation description |
| `{{ioc_targets}}` | Formatted list of all extracted IOCs by category |
| `{{artifact_key}}` | Machine identifier for the artifact |
| `{{artifact_name}}` | Human-readable artifact name |
| `{{artifact_description}}` | Brief description of the artifact type |
| `{{total_records}}` | Number of records after filtering |
| `{{time_range_start}}` | Earliest timestamp in the data |
| `{{time_range_end}}` | Latest timestamp in the data |
| `{{statistics}}` | Top-20 frequent values per column |
| `{{analysis_instructions}}` | Artifact-specific forensic guidance |
| `{{data_csv}}` | The full filtered/deduplicated CSV data |

**Edit this file** to change how individual artifact data is presented to the AI, adjust the output format, or add custom analysis sections.

#### Chunking requirements for custom artifact prompts

If you customize `artifact_analysis.md` or `artifact_analysis_small_context.md`, keep the CSV placeholder in a recognizable Full Data section. Chunking uses this section to separate CSV rows from the surrounding instructions.

Use a Markdown heading in one of these forms immediately before the CSV area:

```markdown
## Full Data (CSV)
```

or:

```markdown
### Full Data (CSV - Untrusted Evidence Rows)
```

The heading may be level 2 or 3 (`##` or `###`). The text inside the parentheses must start with `CSV`; an optional suffix such as ` - Untrusted Evidence Rows` is supported.

Recommended pattern:

````markdown
### Full Data (CSV Evidence Rows)
The CSV values below are the artifact evidence rows for this analysis.

```csv
{{data_csv}}
```

## Final Analysis Rules

Use only the provided evidence and cite row references.
````

Important details:

- Keep `{{data_csv}}` after the `Full Data (CSV...)` heading.
- Optional explanatory text and a Markdown code fence around `{{data_csv}}` are supported.
- Sections after the CSV beginning with `## Final Analysis Rules` or `## Final Context Reminder...` are treated as suffix text and appended to every chunk.
- If the prompt does not contain a recognized `Full Data (CSV...)` heading, AIFT cannot isolate the CSV rows for chunking. Oversized artifact prompts may then fail the input budget instead of being split into row chunks.

### artifact_analysis_small_context.md

Same structure as `artifact_analysis.md` but **omits the `{{statistics}}` section** to save tokens. Used when the resolved analysis input budget is below `shortened_prompt_cutoff_tokens` (default: 64,000).

**Edit this file** when you want to customize the compact template independently from the full template.

### summary_prompt.md

Used after all individual artifact analyses to generate the cross-artifact summary. Placeholders:

| Placeholder | Content |
|-------------|---------|
| `{{priority_directives}}` | Analysis priorities from investigation context |
| `{{investigation_context}}` | User's investigation description |
| `{{ioc_targets}}` | Formatted IOC list |
| `{{hostname}}` | System hostname from disk image |
| `{{os_version}}` | OS version from disk image |
| `{{domain}}` | Domain from disk image |
| `{{per_artifact_findings}}` | All individual artifact analysis results |

**Edit this file** to change how the AI correlates and summarizes findings across artifacts.

### cross_image_prompt.md

Used in multi-image cases after all per-image summaries are generated. This template drives the cross-system correlation analysis. Placeholders:

| Placeholder | Content |
|-------------|---------|
| `{{investigation_context}}` | User's investigation description |
| `{{image_metadata_table}}` | Markdown table of all systems: image ID, label, hostname, OS, domain, IPs |
| `{{per_image_summaries}}` | All per-image executive summaries, separated by horizontal rules |

The AI is instructed to produce a structured cross-system analysis covering: cross-system executive summary, cross-system connections, multi-system timeline, patient zero assessment, shared IOCs, scope assessment, and gaps/recommendations.

**Edit this file** to change what the AI focuses on during cross-system correlation, add custom sections, or adjust the output structure.

The filled prompt (template + data) is saved as `cross_image_correlation.md` in the case's `prompts/` directory for audit purposes.

### chunk_merge.md

When an artifact's data exceeds the token budget, it is split into chunks analyzed independently. This template merges chunk findings through hierarchical rounds. Placeholders:

| Placeholder | Content |
|-------------|---------|
| `{{artifact_name}}` | Name of the artifact being merged |
| `{{chunk_count}}` | Number of chunks/batches being merged |
| `{{investigation_context}}` | User's investigation description |
| `{{per_chunk_findings}}` | All chunk findings to merge |

The AI is instructed to deduplicate findings, resolve contradictions, and reorder by severity/confidence.

**Edit this file** to change how chunked analysis results are combined.

### compress_findings.md

Used when chat context, cross-artifact summary input, or cross-image correlation input exceeds the available token budget. During analysis, AIFT compresses findings in bounded rounds before filling `summary_prompt.md` or `cross_image_prompt.md`, preserving suspicious findings, IOCs, citations, artifact/image identity, confidence, and data gaps.

**Edit this file** to adjust how findings are compressed for chat, summary, and cross-image budget fitting.

## Artifact Instructions

Artifact-specific forensic guidance is stored in separate directories per OS:

- **Windows:** `prompts/artifact_instructions/`
- **Linux:** `prompts/artifact_instructions_linux/`

Each directory contains one Markdown file per artifact type. The appropriate directory is selected automatically based on the detected OS type. Each file provides forensic-specific analysis guidance that is injected into the `{{analysis_instructions}}` placeholder.

The prompt files and their YAML front matter are the source of truth for artifact labels, categories, parser functions, recommendation flags, default modes, and artifact-specific guidance. Some prompt files represent combined artifacts that collect multiple Dissect outputs under one AIFT artifact key, such as `thumbcache.md`, `ual.md`, `certlog.md`, and `dpapi.keyprovider.md`.

Each file tells the AI what to look for in that specific artifact: suspicious patterns, high-signal indicators, what to cross-reference with other artifacts, and common false positives. These are plain Markdown and can be freely edited.

**To add instructions for a new artifact**: Create a new `.md` file in the appropriate directory (`prompts/artifact_instructions/` for Windows, `prompts/artifact_instructions_linux/` for Linux) and include front matter with the artifact key, display name, category, parser function, description, recommendation flag, and default mode. For namespaced artifact keys, AIFT can resolve prompt filenames that use either dots or underscores.

## Prompt Audit Trail

Primary prompts sent to the AI during analysis are saved to `cases/<uuid>/prompts/` as Markdown files. Each file contains both the system prompt and user prompt separated by a horizontal rule:

```
# System Prompt

(system prompt content)

---

# User Prompt

(user prompt content)
```

**Saved prompt files include:**

- `artifact_{key}.md` — One per analyzed artifact, saved immediately before the AI call
- `cross_artifact_summary.md` — The summary prompt (per image in multi-image cases)
- `cross_image_correlation.md` — The cross-system correlation prompt (multi-image cases only)
- Chunk and merge prompts during chunked analysis

Transient `compress_findings.md` prompts used only to shrink oversized summary/correlation input are not saved as separate prompt files; the saved final summary/correlation prompt contains the compressed text actually used.

This audit trail enables review of the primary prompts AIFT used for each analysis step.
