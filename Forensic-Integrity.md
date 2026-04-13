# Forensic Integrity

AIFT is designed to produce defensible, auditable output. This page documents every integrity mechanism in the tool.

---

## Evidence Is Read-Only

AIFT never writes to or modifies evidence files. The Dissect framework opens disk images in read-only mode. Uploaded evidence is stored in the case directory but is never altered after intake. Path-mode evidence is accessed directly from disk without copying, and is also never modified.

---

## Hash Chain

Evidence integrity is verified through a dual-hash chain:

### On Intake

When evidence is first loaded, AIFT computes **SHA-256** and **MD5** digests in a single streaming pass (4 MiB chunks) over the evidence file. Both hashes and the file size in bytes are recorded in the audit log under the `evidence_intake` action. In multi-image cases, hashes are computed independently for each image.

> **Optional:** Hashing can be disabled in **Settings → Advanced** by unchecking **Compute Evidence Hashes**. This speeds up intake for very large images but skips integrity verification. When hashing is skipped, the report shows a **SKIPPED** badge instead of PASS/FAIL, and the audit log records the skipped status.

### Before Report Generation

Before generating the final HTML report, AIFT re-computes the SHA-256 hash and compares it against the value recorded at intake. In multi-image cases, each image is verified independently. The result per image is:

- **PASS** — Hash matches. Evidence has not been modified since intake.
- **FAIL** — Hash mismatch. Evidence may have been altered, or the file was moved/replaced.
- **SKIPPED** — Hashing was disabled at intake. No verification is performed.

The verification result is recorded in the audit log (`hash_verification` action) and displayed in the generated report. Multi-image reports show a verification badge for each image, labeled with the image name.

### Implementation

- `app/hasher.py` — `compute_hashes()` produces `{sha256, md5, size_bytes}`. `verify_hash()` re-computes SHA-256 and compares against a stored value.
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

The following action types are defined in `app/audit.py`:

| Action | When It Is Logged |
|--------|-------------------|
| `case_created` | A new case directory is initialized |
| `image_added` | A new image slot is created in a multi-image case |
| `image_deleted` | An image is removed from a multi-image case |
| `evidence_intake` | Evidence file is loaded and hashed |
| `image_opened` | Dissect successfully opens the disk image |
| `parsing_started` | Artifact parsing begins |
| `parsing_completed` | Artifact parsing finishes successfully |
| `parsing_failed` | An artifact fails to parse |
| `parsing_capped` | Parsing output was capped (e.g., row limit reached) |
| `analysis_started` | AI analysis begins for an artifact |
| `analysis_completed` | AI analysis finishes for an artifact |
| `citation_validation` | Post-analysis citation spot-check results |
| `artifact_ai_projection` | Columns were filtered before sending to AI |
| `artifact_ai_projection_warning` | Column filter config referenced missing columns |
| `artifact_deduplicated` | Duplicate rows removed from artifact data |
| `inline_csv_truncated` | CSV data was truncated to fit token budget |
| `chunked_analysis_started` | Artifact data was split into chunks for analysis |
| `prompt_submitted` | A prompt was sent to the AI provider |
| `chat_message_sent` | A chat message was sent by the user |
| `chat_response_received` | A chat response was received from the AI |
| `chat_data_retrieval` | Artifact data was retrieved for chat context |
| `chat_history_cleared` | Chat history was cleared |
| `report_generated` | HTML report was generated |
| `hash_verification` | Evidence hash re-verification result |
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

---

## Citation Validation

After the AI produces its analysis, AIFT performs automated spot-checking of cited values against the source CSV data (`app/analyzer/citations.py`).

### What Is Checked

- **Timestamps** — ISO timestamps cited in the analysis text are matched against all timestamp columns in the source CSV, using multiple normalization formats (with/without timezone, fractional seconds, space vs `T` separator).
- **Row references** — References like "row 5" are validated against actual row numbers in the CSV.
- **Column names** — Cited column/field names are matched against CSV headers with three-tier matching: exact → fuzzy (case/whitespace/underscore normalization) → unverifiable.

### Limits

The number of citations checked per category per artifact is controlled by `analysis.citation_spot_check_limit` (default: 20).

### Output

Unverifiable citations produce warning strings such as:
- `"Note: AI cited timestamp 2024-03-15T10:30:00Z which could not be verified in the source data."`
- `"Note: AI cited row 999 which could not be verified in the source data."`
- `"Note: AI cited column 'ProcessName' which does not match any column in the source data — citation is unverifiable."`

These warnings are included in the report and logged to the audit trail under `citation_validation`.

---

## Prompt Audit Trail

Every prompt sent to the AI — including the full system prompt and user prompt with data — is saved to `cases/<uuid>/prompts/`. This allows complete review of exactly what the AI was asked, regardless of provider, and enables reproducibility of the analysis.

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
