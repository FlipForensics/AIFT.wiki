# Headless Automation

AIFT can run the same triage pipeline without the browser through `aift_cli.py`, the REST automation API, or the MCP server. Headless runs discover evidence, parse selected artifacts, run AI analysis, and write HTML and JSON reports.

Headless runs write the same case `audit.jsonl` trail as the GUI. Once the case directory has been created, any failure or cancellation is recorded as an `automation_failed` or `automation_cancelled` audit entry, and every evidence source receives an `evidence_intake` entry — including skip-hashing runs and directory evidence, which record N/A placeholder hashes.

---

## CLI

Basic use:

```bash
python aift_cli.py -e /path/to/evidence -p "Investigate suspicious activity"
python aift_cli.py -e /evidence/folder -p @prompt.txt -o /output --profile recommended
```

Required arguments:

| Argument | Meaning |
|----------|---------|
| `-e`, `--evidence` | Evidence file or folder. Folders are discovered recursively with the automation discovery logic. |
| `-p`, `--prompt` | Investigation context. Prefix with `@` to load UTF-8 text from a file. |

Common optional arguments:

| Argument | Meaning |
|----------|---------|
| `-o`, `--output` | Optional output directory for copied reports. If omitted, reports stay in the created case folder under `cases/<case_id>/reports/`. |
| `--profile` | Saved profile name such as `recommended`, or an existing artifact profile JSON file path. |
| `--config` | Existing YAML config file path. Defaults to `config/config.yaml`. Custom filenames are allowed. |
| `--case-name` | Human-readable case name. |
| `--skip-hashing` / `--no-skip-hashing` | Skip SHA-256/MD5 evidence hashing, or force it. When neither flag is given, the config's `evidence.compute_hashes` setting decides; hashing stays enabled unless that key is set to `false`. |
| `--date-start`, `--date-end` | Optional AI analysis date filter. Both must be supplied together as `YYYY-MM-DD`, with start on or before end. |
| `--quiet` / `--verbose` | Suppress the startup banner and progress output, or enable debug logging. |
| `--no-logo` | Skip the startup ASCII logo and print only the AIFT version line. |
| `--list-profiles` | List available saved profiles and exit. |
| `--version` | Show version and exit. |

CLI reports include primary output paths and, when different, case-local report paths under `cases/<case_id>/reports/`.

---

## REST Automation API

Start a JSON path-based run:

```http
POST /api/automation/run
Content-Type: application/json
```

```json
{
  "evidence_path": "D:\\Cases\\ACME\\evidence",
  "prompt": "Investigate suspected unauthorized access.",
  "output_dir": "D:\\Cases\\ACME\\reports",
  "profile_name": "recommended",
  "config_path": "E:\\AIFT-Public2\\AIFT\\config\\config.yaml",
  "case_name": "ACME IR",
  "skip_hashing": false,
  "date_range": {
    "start_date": "2026-04-01",
    "end_date": "2026-04-05"
  }
}
```

`evidence_path` and `prompt` are required for JSON requests. Optional string fields may be omitted or `null`. `skip_hashing` may be `true`, `false`, `null`, or omitted; when omitted or `null`, the run config's `evidence.compute_hashes` setting decides (hashing stays enabled unless that key is explicitly `false`). `date_range` may be omitted or `null`; when present it must include valid `start_date` and `end_date`.

Accepted response:

```json
{
  "run_id": "<uuid>",
  "status": "started",
  "status_url": "/api/automation/run/<uuid>/status"
}
```

### Multipart Uploads

`POST /api/automation/run` also accepts `multipart/form-data`. Upload one or more file parts and provide normal fields such as `prompt`, `output_dir`, `profile_name`, `config_path`, `case_name`, `skip_hashing`, and date fields.

For multipart uploads:

- `evidence_path` may be omitted when files are uploaded.
- A single uploaded file is passed to discovery as that file; multiple files are staged as a directory.
- Relative multipart filenames are preserved for folder-shaped evidence.
- Unsafe upload names are rejected, including absolute paths, drive-qualified paths, `..`, NUL, and Windows-invalid filename characters.
- `skip_hashing` accepts `true`/`false`, `1`/`0`, `yes`/`no`, or `on`/`off`. When the field is omitted, the run config's `evidence.compute_hashes` setting decides.
- `date_range` may be a JSON object string, or use `start_date` and `end_date` form fields.
- Uploads obey `evidence.large_file_threshold_mb`; `0` means unlimited.

Files are staged under `cases/_automation_uploads/<run_id>/` until the automation case is created, then moved into `cases/<case_id>/evidence/uploaded/` before discovery.

### Status, Cancellation, and Reports

| Method | Endpoint | Purpose |
|--------|----------|---------|
| `GET` | `/api/automation/run/<run_id>/status` | Poll run status, phase, progress, warnings, errors, and result paths when available. |
| `GET` | `/api/automation/runs` | List active and recently retained runs. |
| `POST` | `/api/automation/run/<run_id>/cancel` | Request cancellation for a started or running run. |
| `GET` | `/api/automation/run/<run_id>/report/html` | Download the generated case-local HTML report. |
| `GET` | `/api/automation/run/<run_id>/report/json` | Download the generated case-local JSON report. |

Cancellation is cooperative. Unknown runs return `404`; inactive runs return `409`. Cancelled status is acknowledged immediately, and the worker finalizes when it observes the cancellation signal.

In completed-run result payloads, `evidence_files_processed` counts the evidence images that were processed successfully; discovered images that failed to process are reported through `warnings`. The CLI summary prints the same count as "X of Y discovered evidence image(s) processed successfully".

Result and status payloads also carry a `notices` list, kept separate from `warnings` so it never affects run success or the CLI partial-success exit code. Running the built-in `recommended` profile adds a coverage advisory here ("The recommended profile deliberately omits some valuable artifacts…"); the CLI prints any notices under a "Notes:" heading, and `--list-profiles` shows the same advisory as a per-profile `notice`.

If `output_dir` is omitted, `null`, or blank, reports stay in the case `reports` directory. If supplied, the directory must be creatable and writable; AIFT verifies it with a temporary probe file.

Prompts longer than 100,000 characters are truncated and reported as a warning. Completed and failed runs, plus cancelled runs after worker finalization, remain in memory according to `automation.run_retention_seconds`; case data and reports remain on disk.

---

## MCP

The optional MCP server wraps the same automation engine for MCP-capable clients. See [[MCP Server|MCP-Server]] for MCP-specific setup, tools, resources, and prompts.
