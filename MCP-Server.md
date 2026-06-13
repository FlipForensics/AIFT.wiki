# MCP Server

AIFT includes an optional local Model Context Protocol (MCP) server for MCP-capable AI clients. The MCP server is an internal workstation integration layer over AIFT's headless automation engine. It can discover evidence, start triage runs, poll run status, return report paths, expose generated report resources, and provide analyst prompt templates without opening the browser.

The normal web application is unchanged. You do not need MCP support to run:

- `python aift.py`
- `python aift_cli.py`
- the REST automation API
- normal AIFT tests

MCP is intended for trusted local/internal use. It is not hardened as an internet-facing service.

---

## When to Use MCP

Use the MCP server when an AI client or local agent should operate AIFT directly, for example:

- start a forensic triage run from a local evidence path
- poll progress for a long-running analysis
- cancel an active automation run
- retrieve generated JSON reports or `analysis_results.json`
- inspect parsed audit entries through a controlled resource URI
- generate reusable analyst prompts for a triage run or report review

For one-off command-line automation, `aift_cli.py` is still simpler. For browser-driven work, use the normal AIFT UI.

---

## Install MCP Support

The MCP SDK is installed together with the normal AIFT dependencies:

```bash
pip install -r requirements.txt
```

`requirements.txt` includes the official Python MCP SDK (`mcp~=1.27`), so no separate install step is needed for MCP support.

---

## Start the MCP Server

### Stdio Transport

Stdio is the default and preferred transport. The MCP client launches AIFT as a subprocess and communicates over stdin/stdout:

```bash
python aift_mcp.py
```

Equivalent explicit command:

```bash
python aift_mcp.py --transport stdio
```

When using stdio, AIFT keeps stdout protocol-clean. Help text, startup errors, and Python logs go to stderr so they do not corrupt MCP JSON-RPC messages.

Example MCP client configuration:

```json
{
  "mcpServers": {
    "aift": {
      "command": "python",
      "args": [
        "E:\\AIFT-Public2\\AIFT\\aift_mcp.py"
      ],
      "env": {
        "PYTHONUNBUFFERED": "1"
      }
    }
  }
}
```

Adjust the path to match your local AIFT checkout.

### Streamable HTTP Transport

Streamable HTTP is available for local integrations that cannot launch stdio subprocesses:

```bash
python aift_mcp.py --transport streamable-http
```

Default endpoint:

```text
http://127.0.0.1:8765/mcp
```

You can choose another local host and port:

```bash
python aift_mcp.py --transport streamable-http --host 127.0.0.1 --port 8766
```

Binding to a non-loopback address requires an explicit opt-in:

```bash
python aift_mcp.py --transport streamable-http --host 0.0.0.0 --port 8765 --allow-remote
```

Remote exposure is outside the default support model. MCP does not add internet-facing authentication, authorization, rate limiting, or multi-user isolation.

### Logging

Use `--log-level` to control Python logging:

```bash
python aift_mcp.py --log-level INFO
```

Supported values:

- `DEBUG`
- `INFO`
- `WARNING`
- `ERROR`
- `CRITICAL`

Logs always go to stderr.

---

## Tool Inventory

MCP tools are model-callable operations. Some tools only read state; others start or cancel long-running automation work.

| Tool | Side Effect | Purpose |
|---|---:|---|
| `aift_server_info` | No | Return non-secret AIFT/MCP metadata and capability inventory. |
| `aift_list_profiles` | No | Return available artifact profiles and artifact counts. |
| `aift_discover_evidence` | Usually no | Run canonical evidence discovery. Archive fallback may extract into a managed workspace; stale managed workspaces from previous calls are pruned first. |
| `aift_start_triage` | Yes | Start an asynchronous AIFT automation run. |
| `aift_get_run_status` | No | Return status, phase, progress, errors, warnings, and output paths when available. |
| `aift_cancel_run` | Yes | Request cancellation for an active run. |
| `aift_list_runs` | No | Return active and recently retained run summaries. |
| `aift_get_report_paths` | No | Return generated report and `analysis_results.json` paths for a completed or failed run. |

All tool outputs are structured JSON-compatible dictionaries with stable `success`, `errors`, and `warnings` fields.

---

## Typical Workflow

1. Call `aift_server_info` to verify the server is reachable.
2. Call `aift_list_profiles` to choose an artifact profile.
3. Optionally call `aift_discover_evidence` to inspect discovered targets.
4. Call `aift_start_triage`.
5. Poll `aift_get_run_status` until the status is `completed`, `failed`, or `cancelled`.
6. If the run completed or failed with reports, call `aift_get_report_paths`.
7. Read `aift://runs/{run_id}/report/json` or open the HTML report locally.

Triage runs can take minutes or hours depending on evidence size, selected artifacts, AI provider speed, and model context size. The MCP workflow is intentionally asynchronous.

---

## Tool Examples

### `aift_server_info`

Arguments:

```json
{}
```

Example result:

```json
{
  "success": true,
  "errors": [],
  "warnings": [],
  "tool": {
    "name": "AIFT",
    "version": "2.0"
  },
  "mcp_server": {
    "name": "aift",
    "transport_default": "stdio",
    "sdk_package": "mcp",
    "sdk_version": "1.27.0",
    "optional_dependency": true
  },
  "capabilities": {
    "tools": [
      "aift_server_info",
      "aift_list_profiles",
      "aift_discover_evidence",
      "aift_start_triage",
      "aift_get_run_status",
      "aift_cancel_run",
      "aift_list_runs",
      "aift_get_report_paths"
    ],
    "resources": [
      "aift://runs/{run_id}/status",
      "aift://runs/{run_id}/report/json",
      "aift://runs/{run_id}/analysis-results",
      "aift://cases/{case_id}/audit"
    ],
    "resource_templates": [
      "aift://runs/{run_id}/status",
      "aift://runs/{run_id}/report/json",
      "aift://runs/{run_id}/analysis-results",
      "aift://cases/{case_id}/audit"
    ],
    "prompts": [
      "aift_triage_prompt",
      "aift_report_review_prompt"
    ],
    "automation_tools_enabled": true
  }
}
```

### `aift_list_profiles`

Arguments:

```json
{
  "config_path": "E:\\AIFT-Public2\\AIFT\\config\\config.yaml"
}
```

Example result:

```json
{
  "success": true,
  "errors": [],
  "warnings": [],
  "profiles": [
    {
      "name": "recommended",
      "builtin": true,
      "artifact_count": 51,
      "notice": "The recommended profile deliberately omits some valuable artifacts to keep parsing and AI analysis faster and less expensive. Always select artifacts based on your own investigative needs."
    },
    {
      "name": "all",
      "builtin": true,
      "artifact_count": 103,
      "notice": ""
    }
  ]
}
```

Each profile carries a `notice` field. The built-in `recommended` profile is a lean, high-signal triage core, so it returns a coverage advisory there; every other profile returns an empty string. `artifact_count` is the number of artifact options in the profile.

`config_path` is optional. When omitted, AIFT uses `config/config.yaml` in the project root. When supplied, it can point to any existing YAML config file; it does not have to be named `config.yaml`.

### `aift_discover_evidence`

Arguments:

```json
{
  "evidence_path": "D:\\Cases\\ACME-IR\\evidence"
}
```

Example result:

```json
{
  "success": true,
  "errors": [],
  "warnings": [],
  "source_path": "D:\\Cases\\ACME-IR\\evidence",
  "workspace_dir": "E:\\AIFT-Public2\\AIFT\\cases\\_mcp_discovery\\discovery_ab12cd34ef56",
  "count": 1,
  "evidence": [
    {
      "label": "WIN-WS01.E01",
      "source_path": "D:\\Cases\\ACME-IR\\evidence\\WIN-WS01.E01",
      "dissect_path": "D:\\Cases\\ACME-IR\\evidence\\WIN-WS01.E01",
      "source_mode": "path",
      "files_to_hash": [
        "D:\\Cases\\ACME-IR\\evidence\\WIN-WS01.E01"
      ],
      "extracted_from": "",
      "extraction_root": ""
    }
  ]
}
```

Discovery uses the same Dissect-aware evidence discovery as AIFT automation. Archives may be extracted into a managed workspace when Dissect cannot open them directly.

`config_path` is an optional argument pointing to a YAML config file whose `evidence.archive_max_*` keys bound archive extraction during discovery; when omitted, AIFT uses `config/config.yaml`. If the config cannot be loaded, discovery falls back to the default extraction limits and records a warning in the payload's `warnings` list.

When `workspace_dir` is omitted, the extraction workspace is created under the managed `cases/_mcp_discovery` directory. Stale workspaces from previous calls are pruned before a new one is created, and failed calls remove the workspace they created, so at most the most recent workspace is kept on disk. Caller-supplied `workspace_dir` paths are never pruned or deleted.

Corrupt or unreadable archives found while scanning a directory are skipped and reported in the payload's `warnings` list instead of failing the call. The call still fails when `evidence_path` itself is a bad archive, and archives rejected for safety reasons always abort discovery.

### `aift_start_triage`

Arguments:

```json
{
  "evidence_path": "D:\\Cases\\ACME-IR\\evidence",
  "prompt": "Suspected unauthorized remote access between 2026-04-01 and 2026-04-05. Look for new accounts, PsExec, RDP activity, suspicious services, and PowerShell execution.",
  "output_dir": "D:\\Cases\\ACME-IR\\reports",
  "profile_name": "recommended",
  "config_path": "E:\\AIFT-Public2\\AIFT\\config\\config.yaml",
  "case_name": "ACME IR April 2026",
  "skip_hashing": false,
  "date_range": {
    "start_date": "2026-04-01",
    "end_date": "2026-04-05"
  }
}
```

`profile_name` accepts either a saved profile name such as `recommended` or an existing artifact profile JSON file path.

Example accepted result:

```json
{
  "success": true,
  "errors": [],
  "warnings": [],
  "run_id": "4de37ae3-9d57-44e1-aa5a-f5d1fc5aa8f1",
  "case_id": "",
  "status": "started",
  "status_url": "aift://runs/4de37ae3-9d57-44e1-aa5a-f5d1fc5aa8f1/status",
  "phase": "initializing",
  "message": "Automation run started",
  "percentage": 0.0
}
```

`status_url` is the MCP resource URI for the run's status (`aift://runs/{run_id}/status`); read it as a resource or call `aift_get_run_status`. REST automation API responses are unchanged and keep their REST polling URL.

`skip_hashing` is optional. When omitted or `null`, the run config's `evidence.compute_hashes` setting decides; hashing stays enabled unless that key is explicitly `false`. Set `true` to skip hashing or `false` to force it. Hashing can be skipped for speed, but the report will show skipped integrity verification.

### `aift_get_run_status`

Arguments:

```json
{
  "run_id": "4de37ae3-9d57-44e1-aa5a-f5d1fc5aa8f1"
}
```

Example running result:

```json
{
  "success": true,
  "errors": [],
  "warnings": [],
  "run_id": "4de37ae3-9d57-44e1-aa5a-f5d1fc5aa8f1",
  "case_id": "5ec4083e-03b8-49c6-920d-0c21685aa17c",
  "status": "running",
  "phase": "parsing",
  "message": "Parsing evtx from WIN-WS01.E01: 14,000 records...",
  "percentage": 42.0,
  "started_at": "2026-05-31T10:15:21Z",
  "elapsed_seconds": 126.4,
  "result": null
}
```

Example completed result:

```json
{
  "success": true,
  "errors": [],
  "warnings": [],
  "run_id": "4de37ae3-9d57-44e1-aa5a-f5d1fc5aa8f1",
  "case_id": "5ec4083e-03b8-49c6-920d-0c21685aa17c",
  "status": "completed",
  "phase": "done",
  "message": "Automation run completed successfully",
  "percentage": 100.0,
  "started_at": "2026-05-31T10:15:21Z",
  "completed_at": "2026-05-31T10:23:48Z",
  "elapsed_seconds": 507.2,
  "result": {
    "html_report_path": "D:\\Cases\\ACME-IR\\reports\\AIFT_report_5ec4083e.html",
    "json_report_path": "D:\\Cases\\ACME-IR\\reports\\AIFT_report_5ec4083e.json",
    "case_local_html_report_path": "E:\\AIFT-Public2\\AIFT\\cases\\5ec4083e-03b8-49c6-920d-0c21685aa17c\\reports\\report_20260531_102348.html",
    "case_local_json_report_path": "E:\\AIFT-Public2\\AIFT\\cases\\5ec4083e-03b8-49c6-920d-0c21685aa17c\\reports\\report_20260531_102348.json",
    "analysis_results_path": "E:\\AIFT-Public2\\AIFT\\cases\\5ec4083e-03b8-49c6-920d-0c21685aa17c\\analysis_results.json",
    "evidence_files_processed": 2,
    "warnings": [],
    "notices": []
  }
}
```

Status and result payloads also carry a `notices` list, kept separate from `warnings` so it never affects run success. When a run uses the built-in `recommended` profile, the coverage advisory appears here.

Headless automation keeps case-owned report copies under the AIFT case `reports` directory. Status/result payloads and `aift_get_report_paths` include `case_local_html_report_path` and `case_local_json_report_path` alongside the primary `html_report_path` and `json_report_path`. When copying to `output_dir` fails after report generation, failed runs can still expose the case-local report paths. REST report downloads validate and prefer the case-local report when available; the MCP JSON report resource uses the case-local JSON before falling back to the primary JSON path.

In result payloads, `evidence_files_processed` counts the evidence images that were processed successfully (opened, hashed, and parsed with usable artifact output), not the number of discovered evidence files. Discovered images that failed to process are reported through `warnings`.

### `aift_cancel_run`

Arguments:

```json
{
  "run_id": "4de37ae3-9d57-44e1-aa5a-f5d1fc5aa8f1"
}
```

Cancellation is acknowledged immediately for active runs. The worker stops after it observes the cancellation signal. If shutdown returns recoverable output paths, later `aift_get_run_status` responses keep status `cancelled` and include `result`. `aift_get_report_paths` remains limited to completed or failed runs.

Example result:

```json
{
  "success": true,
  "errors": [],
  "warnings": [],
  "run_id": "4de37ae3-9d57-44e1-aa5a-f5d1fc5aa8f1",
  "status": "cancelled",
  "message": "Run cancelled"
}
```

### `aift_list_runs`

Arguments:

```json
{}
```

Example result:

```json
{
  "success": true,
  "errors": [],
  "warnings": [],
  "count": 1,
  "runs": [
    {
      "run_id": "4de37ae3-9d57-44e1-aa5a-f5d1fc5aa8f1",
      "case_id": "5ec4083e-03b8-49c6-920d-0c21685aa17c",
      "status": "completed",
      "started_at": "2026-05-31T10:15:21Z",
      "evidence_path": "D:\\Cases\\ACME-IR\\evidence"
    }
  ]
}
```

### `aift_get_report_paths`

Arguments:

```json
{
  "run_id": "4de37ae3-9d57-44e1-aa5a-f5d1fc5aa8f1"
}
```

Example result:

```json
{
  "success": true,
  "errors": [],
  "warnings": [],
  "run_id": "4de37ae3-9d57-44e1-aa5a-f5d1fc5aa8f1",
  "case_id": "5ec4083e-03b8-49c6-920d-0c21685aa17c",
  "status": "completed",
  "html_report_path": "D:\\Cases\\ACME-IR\\reports\\AIFT_report_5ec4083e.html",
  "json_report_path": "D:\\Cases\\ACME-IR\\reports\\AIFT_report_5ec4083e.json",
  "case_local_html_report_path": "E:\\AIFT-Public2\\AIFT\\cases\\5ec4083e-03b8-49c6-920d-0c21685aa17c\\reports\\report_20260531_102348.html",
  "case_local_json_report_path": "E:\\AIFT-Public2\\AIFT\\cases\\5ec4083e-03b8-49c6-920d-0c21685aa17c\\reports\\report_20260531_102348.json",
  "analysis_results_path": "E:\\AIFT-Public2\\AIFT\\cases\\5ec4083e-03b8-49c6-920d-0c21685aa17c\\analysis_results.json"
}
```

---

## Resource Inventory

MCP resources expose generated AIFT outputs after a run has created them.

| Resource URI | Contents |
|---|---|
| `aift://runs/{run_id}/status` | Current run status JSON. |
| `aift://runs/{run_id}/report/json` | Generated JSON report for a completed or failed run. |
| `aift://runs/{run_id}/analysis-results` | Persisted `analysis_results.json`. |
| `aift://cases/{case_id}/audit` | Parsed audit entries from `audit.jsonl`. |

Resources reject unknown run IDs, unavailable report states, missing files, and path escapes outside known AIFT output locations.

Large resource reads are bounded. When a file is too large to return fully, AIFT returns a preview shape like this:

```json
{
  "preview_truncated": true,
  "bytes_returned": 200000,
  "full_path": "D:\\Cases\\ACME-IR\\reports\\AIFT_report.json",
  "preview": "{...}"
}
```

---

## Prompt Inventory

MCP prompts are convenience templates for client-side analyst workflows. They do not replace AIFT's canonical analysis prompts.

| Prompt | Purpose |
|---|---|
| `aift_triage_prompt` | Build investigation context from incident details, dates, suspected activity, systems, usernames, hostnames, and IOCs. |
| `aift_report_review_prompt` | Ask an AI client to review a generated AIFT report for timeline issues, evidence gaps, unsupported conclusions, and follow-up actions. |

Both prompts preserve AIFT's forensic disclaimer stance: AI-assisted findings are not independently verified evidence and require qualified examiner review.

Example `aift_triage_prompt` arguments:

```json
{
  "incident_name": "ACME IR April 2026",
  "date_start": "2026-04-01",
  "date_end": "2026-04-05",
  "suspected_activity": "Unauthorized remote access and possible lateral movement.",
  "known_iocs": [
    "PsExec",
    "10.10.25.44",
    "svc-backup"
  ],
  "hostnames": [
    "WIN-WS01",
    "WIN-DC01"
  ]
}
```

Example generated text:

```text
Incident: ACME IR April 2026.
Focus window: 2026-04-01 through 2026-04-05.
Suspected activity: Unauthorized remote access and possible lateral movement.
Known IOCs and entities: PsExec, 10.10.25.44, svc-backup.
Hostnames of interest: WIN-WS01, WIN-DC01.
Prioritize evidence-backed findings, cite records, call out uncertainty, and identify timeline gaps or recommended follow-up.
AIFT disclaimer stance: AI-assisted findings require qualified forensic examiner review and are not independently verified evidence.
```

---

## Run Retention

MCP and REST automation keep run state in memory so clients can poll status and retrieve output paths. Finished runs are evicted after the configured retention TTL. On-disk case data and reports remain. The retention TTL is applied after the background worker has finalized; a cancelled run is not evicted while its worker is still active.

Default:

```yaml
automation:
  run_retention_seconds: 86400
```

`86400` seconds is 24 hours. The value can be changed in the Advanced settings UI or in `config/config.yaml`. Values below 60 seconds are rejected.

---

## Protocol Smoke Tests

`tests/test_mcp_protocol_smoke.py` includes a stdio protocol smoke test. When the optional MCP SDK client APIs are available, it:

- starts `aift_mcp.py`
- initializes an MCP client session
- lists tools
- calls `aift_server_info`
- calls `aift_list_profiles`

If the MCP SDK is absent or does not expose the required client APIs, the smoke test skips with guidance:

```text
optional MCP Python SDK client APIs are not available; install/update with pip install -r requirements.txt
```

This skip is expected when the MCP SDK is missing or outdated in the active environment. Setting the `AIFT_REQUIRE_MCP` environment variable (as AIFT's CI MCP smoke job does) turns the missing-SDK skip into a hard test failure.

---

## Limitations and Safety Notes

- MCP support is for trusted local/internal analyst use.
- Stdio is the safest default because it does not open a listening socket.
- Streamable HTTP binds to localhost by default.
- Non-loopback Streamable HTTP requires `--allow-remote` and remains outside the default support model.
- MCP does not add internet-facing authentication, authorization, rate limiting, or multi-user isolation.
- Long-running triage should use `aift_start_triage` plus polling, not a synchronous blocking call.
- Source evidence remains read-only.
- Hashing remains enabled unless `skip_hashing` is explicitly set to `true` or the run config sets `evidence.compute_hashes: false`.
- Provider reasoning/thinking text is not returned by MCP tools/resources.
- AI-assisted findings require independent review by a qualified forensic examiner before legal, regulatory, or formal investigative use.

---

## Troubleshooting

### `No module named mcp`

Install or update the AIFT dependencies, which include the MCP SDK:

```bash
pip install -r requirements.txt
```

### Streamable HTTP rejects `0.0.0.0`

This is expected. Use localhost by default:

```bash
python aift_mcp.py --transport streamable-http --host 127.0.0.1 --port 8765
```

Only bind a non-loopback address when you deliberately opt in:

```bash
python aift_mcp.py --transport streamable-http --host 0.0.0.0 --port 8765 --allow-remote
```

### The protocol smoke test skips

Install or update MCP support:

```bash
pip install -r requirements.txt
```

The skip does not mean the core AIFT app is broken.

### A run disappears from `aift_list_runs`

Finished runs are retained in memory only until `automation.run_retention_seconds` expires. Reports and case files remain on disk.
