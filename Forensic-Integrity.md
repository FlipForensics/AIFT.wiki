# Forensic Integrity

AIFT is designed to produce defensible, auditable output. This page documents every integrity mechanism in the tool.

---

## Evidence Is Read-Only

AIFT never writes to or modifies evidence files. The Dissect framework opens disk images in read-only mode. Uploaded evidence is stored in the case directory but is never altered after intake. Path-mode evidence is accessed directly from disk without copying, and is also never modified.

---

## Hash Chain

Evidence integrity is verified through a dual-hash chain:

### On Intake

When evidence is first loaded, AIFT computes **SHA-256** and **MD5** digests in a single streaming pass (4 MiB chunks) over the evidence descriptor's `files_to_hash`. Direct file evidence hashes that file. Split EWF/raw evidence hashes each validated segment and stores per-file entries in `evidence_file_hashes`. Archive evidence is verified as the original archive container even when Dissect analyzes an extracted target. Directory-only evidence remains `N/A (directory)`. In multi-image cases, hashes are computed independently for each image.

> **Optional:** Hashing can be disabled in **Settings → Advanced** by unchecking **Compute Evidence Hashes**. This speeds up intake for very large images but skips integrity verification. When hashing is skipped, the report shows a **SKIPPED** badge instead of PASS/FAIL, and the audit log records the skipped status. Headless runs (CLI, REST automation, MCP) honor the same `evidence.compute_hashes` setting by default; an explicit `skip_hashing` (or `--skip-hashing` / `--no-skip-hashing`) choice on the run overrides it.

### Before Report Generation

Before generating the final HTML/JSON reports, AIFT re-computes SHA-256 for stored `evidence_file_hashes` entries when present; otherwise it falls back to the evidence source path. In multi-image cases, each image is verified independently. The result per image is:

- **PASS** — Hash matches. Evidence has not been modified since intake.
- **FAIL** — Re-verified SHA-256 did not match the intake SHA-256.
- **SKIPPED** — Hashing was disabled at intake. No verification is performed.
- **UNAVAILABLE** — Hash verification could not be performed, such as directory/non-file evidence, missing intake hash/path, missing evidence file, or a verification error.

The verification result is recorded in the audit log (`hash_verification` action) and displayed in the generated report. Multi-image reports show a verification badge for each image, labeled with the image name.

### Evidence Replacement Rollback

When replacing image evidence, AIFT stages the new evidence outside the active evidence directory and commits it only after stale parsed, analysis, chat, and report outputs are cleaned. If replacement fails after cleanup starts, previous evidence is restored, parsed/analysis state is invalidated, and the failure is recorded as `evidence_replacement_failed`.

### Implementation

- `app/utils/hasher.py` — `compute_hashes()` produces `{sha256, md5, size_bytes}`. `verify_hash()` re-computes SHA-256 and compares against a stored value.
- Streaming with 4 MiB chunks keeps memory bounded even for multi-gigabyte images.
- An optional progress callback supports UI feedback during long hash operations.

---

## Audit Trail

Every significant action is logged to `cases/<uuid>/audit.jsonl` as a single-line JSON object. The audit log is **append-only** and is never overwritten or truncated.

### Audit Record Format

Each record contains:

| Field | Description |
|-------|-------------|
| `timestamp` | UTC ISO 8601 with millisecond precision (e.g., `2025-01-15T14:30:00.123Z`) |
| `action` | Action type string (see below) |
| `details` | Action-specific metadata dictionary |
| `session_id` | UUID identifying the current session |
| `tool_version` | AIFT version string |
| `dissect_version` | Installed Dissect framework version |

### Action Types

The following action types are defined in `app/logging/audit.py`:

| Action | When It Is Logged |
|--------|-------------------|
| `case_created` | A new case directory is initialized |
| `image_added` | A new image slot is created in a multi-image case |
| `image_deleted` | An image is removed from a multi-image case |
| `evidence_intake` | Evidence is loaded and hashed; also logged with N/A placeholder hashes when hashing is skipped or the evidence is a directory |
| `evidence_intake_file_hashed` | Headless automation hashed one evidence source file |
| `evidence_replacement_failed` | Evidence replacement failed before commit; details record the stage, whether parsed outputs were invalidated, and whether stale output files may remain unused on disk |
| `image_opened` | Dissect successfully opens the disk image |
| `parsing_started` | Artifact parsing begins |
| `parse_startup_failed` | Parsing failed while preparing the parsing workspace before artifact parsing began |
| `parsing_completed` | Artifact parsing finishes successfully |
| `parsing_failed` | An artifact fails to parse, or a parse run fails at runtime before completion |
| `parsing_cancelled` | Artifact parsing was cancelled before completion |
| `parsing_capped` | Parsing output was capped (e.g., row limit reached) |
| `analysis_started` | AI analysis begins for an artifact |
| `analysis_startup_failed` | Analysis failed while preparing the analysis workspace before AI analysis began |
| `analysis_completed` | AI analysis finishes for an artifact |
| `citation_validation` | Post-analysis citation spot-check results |
| `artifact_ai_projection` | Columns were filtered before sending to AI |
| `artifact_ai_projection_warning` | Column filter config referenced missing columns |
| `artifact_deduplicated` | Duplicate rows removed from artifact data |
| `inline_csv_truncated` | Legacy action retained for old logs; current artifact analysis chunks oversized CSV data instead of truncating it |
| `chunked_analysis_started` | Artifact data was split into chunks for analysis |
| `prompt_submitted` | A prompt was sent to the AI provider |
| `chat_message_sent` | A chat message was sent by the user |
| `chat_response_received` | A chat response was received from the AI |
| `chat_data_retrieval` | Artifact data was retrieved for chat context |
| `chat_history_cleared` | Chat history was cleared |
| `report_generated` | HTML/JSON report was generated |
| `report_generation_failed` | Report generation failed; details record the errors and the hash-verification outcome |
| `hash_verification` | Evidence hash re-verification result |
| `automation_started` | Headless automation run started |
| `automation_completed` | Headless automation run completed successfully |
| `automation_failed` | Headless automation run failed |
| `automation_cancelled` | Headless automation run was cancelled before completion |
| `config_changed` | Configuration was modified |

---

## AI Guardrails

The AI system prompt (`prompts/system_prompt.md`) enforces strict forensic analysis rules:

1. **Evidence only.** Analyze only the data provided. Never fabricate records, timestamps, or values. If a claim is not directly supported by provided data, do not make it.

2. **Cite everything.** Every finding must reference specific records: exact timestamp, exact value, artifact source. If a field is missing from the source data, say so.

3. **Be honest about uncertainty.** Use "may indicate" or "insufficient data" when uncertain. Never present speculation as fact. "Nothing suspicious detected" is a valid result — say it when it's true.

4. **Confidence on every finding.** HIGH = data clearly supports it. MEDIUM = suggestive but alternatives exist. LOW = weak indicator, needs corroboration.

5. **Incident first.** Lead with the most dangerous findings. Descriptive context is supporting material, not the goal.

6. **Note what's missing.** Absence of expected evidence (cleared logs, gaps in timelines, missing artifacts) can itself be a finding. Flag it.

7. **Treat workflow material as context.** Investigation context, CSV rows, artifact metadata/guidance, prior chunk findings, per-artifact findings, and per-image summaries are workflow material. Use them for analysis, cite source rows for claims, and mark unsupported conclusions as data gaps.

---

## Citation Validation

After the AI produces its analysis, AIFT performs automated spot-checking of cited values against the source CSV data (`app/analyzer/citations.py`).

### What Is Checked

- **Timestamps** — ISO timestamps cited in the analysis text are matched against all timestamp columns in the source CSV, using multiple normalization formats (with/without timezone, fractional seconds, space vs `T` separator).
- **Row references** — References like "row 5" are validated against actual row numbers in the CSV.
- **Column names** — Cited column/field names are matched against CSV headers with three-tier matching: exact → fuzzy (case/whitespace/underscore normalization) → unverifiable.

### Limits

`analysis.citation_spot_check_limit` is the configured citation validation cap, but AIFT applies an internal minimum of 500 citations per category. With the default value of 20, AIFT still validates up to 500 unique timestamps, row references, and column names per artifact. If more citations are present, AIFT selects deterministic coverage across first/last, evenly spaced, and uncommon normalized citation keys.

### Output

Unverifiable citations produce warning strings such as:
- `"Note: AI cited timestamp 2024-03-15T10:30:00Z which could not be verified in the source data."`
- `"Note: AI cited row 999 which could not be verified in the source data."`
- `"Note: AI cited column 'ProcessName' which does not match any column in the source data — citation is unverifiable."`

These warnings are included in the report and logged to the audit trail under `citation_validation`. Audit details include `citation_counts` totals with total, checked, and skipped counts.

---

## Prompt Audit Trail

Primary analysis prompts are saved to `cases/<uuid>/prompts/`. Artifact, chunk/merge, summary, and cross-image prompts are saved. When CSV attachment mode is used, saved artifact prompt files may contain an attachment reference instead of inline CSV rows; the analysis-input CSV is the authoritative attached row source. Transient compression prompts used only to fit oversized summary/correlation input are not saved separately; their compressed output is reflected in the saved final prompt.

---

## Report Disclaimer

Every generated HTML report includes this footer disclaimer:

> *"This report was generated with AI assistance. All findings should be independently verified by a qualified forensic examiner before being used in any legal or formal proceeding."*

---

## Guidance for Using AIFT Output in Proceedings

AIFT is a triage tool designed to accelerate initial forensic analysis. When considering AIFT output for legal, regulatory, or formal proceedings:

- **Treat it as a starting point.** The AI analysis highlights areas of interest but does not replace manual forensic examination.
- **Verify every cited finding.** Use the source CSV data and original evidence to confirm timestamps, values, and interpretations.
- **Review citation validation warnings.** Any unverifiable citations flagged by the spot-check should be investigated manually.
- **Check the hash verification status.** A PASS confirms evidence integrity; a FAIL means the evidence may have changed since intake; a SKIPPED means hashing was disabled during intake.
- **Retain the full audit trail.** The `audit.jsonl` file and saved prompts document the complete analysis chain of custody.
- **Disclose the use of AI.** The report disclaimer should be included in any submission or testimony referencing AIFT output.
