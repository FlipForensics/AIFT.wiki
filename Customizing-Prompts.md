# Customizing Prompts

All AI prompts in AIFT are plain Markdown files stored in the `prompts/` directory. You can edit them with any text editor — no code changes required.

## Prompt Template Files

### Core Templates

| File | Purpose | When Used |
|------|---------|-----------|
| `system_prompt.md` | Forensic analyst persona and rules | Every AI call (analysis, summary, and chat) |
| `artifact_analysis.md` | Full artifact analysis template | Per-artifact analysis when token budget allows statistics |
| `artifact_analysis_small_context.md` | Compact artifact analysis template | Per-artifact analysis when `ai_max_tokens` < `shortened_prompt_cutoff_tokens` |
| `summary_prompt.md` | Cross-artifact correlation template | After all individual artifact analyses complete |
| `chunk_merge.md` | Hierarchical merge template | When chunked analysis needs to combine multiple chunk findings |
| `compress_findings.md` | Findings compression template | During chat when per-artifact findings exceed 80% of the token budget |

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
| `{{ioc_targets}}` | Formatted list of extracted IOCs (up to 20 per category) |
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

### artifact_analysis_small_context.md

Same structure as `artifact_analysis.md` but **omits the `{{statistics}}` section** to save tokens. Used when the configured `ai_max_tokens` is below `shortened_prompt_cutoff_tokens` (default: 64,000).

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

Used during chat when the context block exceeds 80% of the token budget. The AI condenses per-artifact findings into brief bullet-point summaries (2-4 sentences each) while preserving suspicious findings, anomalies, IOCs, and timestamps.

**Edit this file** to adjust how findings are compressed for the chat context window.

## Artifact Instructions

The `prompts/artifact_instructions/` directory contains one Markdown file per artifact type. Each file provides forensic-specific analysis guidance that is injected into the `{{analysis_instructions}}` placeholder.

### Available Instruction Files

| File | Artifact |
|------|----------|
| `activitiescache.md` | Activities Cache — application focus time and user activity timeline |
| `amcache.md` | Amcache — program inventory with SHA-1 hashes |
| `bam.md` | BAM/DAM — user-to-executable mapping with last-execution timestamps |
| `browser.downloads.md` | Browser Downloads — downloaded files with source URLs |
| `browser.history.md` | Browser History — URLs visited with timestamps |
| `cim.md` | WMI Persistence — event subscriptions (trigger, action, binding) |
| `defender.evtx.md` | Defender Logs — detection and response events |
| `defender.quarantine.md` | Defender Quarantine — detected malware entries |
| `evtx.md` | Windows Event Logs — security telemetry (logon, process creation, service install) |
| `mft.md` | MFT — file metadata with MACB timestamps, timestomping detection |
| `muicache.md` | MUIcache — supplementary execution evidence from PE metadata |
| `powershell_history.md` | PowerShell History — user-typed PowerShell commands |
| `prefetch.md` | Prefetch — execution evidence with run count and timing |
| `recyclebin.md` | Recycle Bin — intentionally deleted files with original paths |
| `runkeys.md` | Run/RunOnce Keys — startup persistence |
| `sam.md` | SAM Users — local user accounts with creation dates and group memberships |
| `services.md` | Services — boot/logon persistence and privilege context |
| `shellbags.md` | Shellbags — folder access history from Explorer |
| `shimcache.md` | Shimcache — program presence evidence (not definitive execution proof) |
| `sru.application.md` | SRUM Application — application resource usage (CPU, foreground time) |
| `sru.network_data.md` | SRUM Network Data — network usage stats per application |
| `tasks.md` | Scheduled Tasks — scheduled execution and persistence |
| `usb.md` | USB History — USB device connection history |
| `userassist.md` | UserAssist — GUI-driven program execution via Explorer |
| `usnjrnl.md` | USN Journal — NTFS change journal for file operations |

Each file tells the AI what to look for in that specific artifact — suspicious patterns, high-signal indicators, what to cross-reference with other artifacts, and common false positives. These are plain Markdown and can be freely edited.

**To add instructions for a new artifact**: Create a new `.md` file in `prompts/artifact_instructions/` with the filename matching the artifact key (lowercase, using `.` for namespaced artifacts like `browser.downloads`).

## Prompt Audit Trail

Every prompt sent to the AI during analysis is saved to `cases/<uuid>/prompts/` as a Markdown file. Each file contains both the system prompt and user prompt separated by a horizontal rule:

```
# System Prompt

(system prompt content)

---

# User Prompt

(user prompt content)
```

**Saved prompt files include:**

- `artifact_{key}.md` — One per analyzed artifact, saved immediately before the AI call
- `cross_artifact_summary.md` — The summary prompt
- Chunk and merge prompts during chunked analysis

This audit trail enables full reproducibility — you can review exactly what the AI was asked for every analysis step.
