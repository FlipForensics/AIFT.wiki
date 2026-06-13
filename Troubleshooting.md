# Troubleshooting

Common issues and how to resolve them.

---

## Python Version Errors

**Symptom:** On startup, you see:

```
UnsupportedPythonVersionError: Unsupported Python version detected: X.Y.Z.
AIFT currently supports Python 3.10-3.13.
Install Python 3.13 and recreate the virtual environment (.venv).
```

**Cause:** AIFT requires Python 3.10 through 3.13. Python 3.9 and earlier lack required syntax features. Python 3.14+ is not yet supported due to potential breaking changes in dependencies (particularly Dissect).

**Fix:** Install Python 3.13 (recommended) and recreate your virtual environment:

```bash
python3.13 -m venv .venv
source .venv/bin/activate   # Linux/Mac
.venv\Scripts\activate      # Windows
pip install -r requirements.txt
```

---

## config.yaml Issues

**Symptom:** Startup errors mentioning `Invalid configuration format` or YAML parse errors.

**Cause:** The `config/config.yaml` file has malformed YAML syntax (bad indentation, stray characters, etc.).

**Fix:** Delete `config/config.yaml` and restart AIFT. A fresh default config will be created automatically:

```bash
rm config/config.yaml
python aift.py
```

You can also check for specific validation errors in the console — AIFT logs warnings like `Config validation: server.port: must be an integer between 1 and 65535` for individual invalid values.

---

## Flask Development Server Warning

**Symptom:** AIFT starts, but the console shows:

```text
WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
```

**Cause:** AIFT is running through Flask's built-in development server. This is normal when starting the app with `python aift.py`.

**Fix:** No action is needed for normal local use. Continue to [http://localhost:5000](http://localhost:5000) or the port configured in `server.port`.

For a production-style local run, a shared workstation, or a deployment behind a reverse proxy, run it with Waitress instead:

```bash
pip install waitress
waitress-serve --listen=127.0.0.1:5000 --call app:create_app
```

Open the URL manually after starting Waitress. Use a different `--listen` port if needed, and avoid binding to `0.0.0.0` unless the machine and network access are intentionally secured.

---

## AI Provider Connection Failures

### Wrong API Key

**Symptom:** Analysis fails with an authentication error (401 Unauthorized or similar).

**Fix:** Verify your API key in the settings modal or `config/config.yaml`. For cloud providers, you can also set environment variables:
- Claude: `ANTHROPIC_API_KEY`
- OpenAI: `OPENAI_API_KEY`
- Kimi: `MOONSHOT_API_KEY` or `KIMI_API_KEY`

Use the **Test Connection** button in the settings modal to verify connectivity before running an analysis.

### Wrong Base URL

**Symptom:** Connection refused or DNS resolution errors, typically with `local` or `kimi` providers.

**Fix:** Verify `base_url` in the provider config. For local models, the default is `http://localhost:11434/v1` (Ollama). Adjust for your server:
- LM Studio: `http://localhost:1234/v1`
- vLLM: `http://localhost:8000/v1`

### Timeout

**Symptom:** Analysis fails with a timeout error after a long wait.

**Fix:** Increase `request_timeout_seconds` for the relevant provider in `config/config.yaml` or via the UI (for local models). Defaults:
- Cloud providers (Claude, OpenAI, Kimi): 600 seconds (10 minutes)
- Local models: 3600 seconds (1 hour)

### Firewall or Proxy

**Symptom:** Connection hangs or fails with network errors for cloud providers.

**Fix:** Ensure outbound HTTPS (port 443) is allowed to the provider's API endpoint. Check corporate proxy settings. AIFT does not have built-in proxy configuration — use standard `HTTPS_PROXY` environment variables if needed.

---

## Large Evidence Files

**Symptom:** Upload is slow, times out, or the browser runs out of memory.

**Fix:** Use **path mode** instead of uploading. In the evidence step, select the local path option and enter the filesystem path to your E01, ZIP, or directory. AIFT will read file and directory evidence directly from disk without copying it into the case directory.

For folders containing multiple images or triage packages, use **Scan Directory** beneath the case name. Enter an absolute local folder path; AIFT shows progress, lists discovered targets, and creates one local-path image card per target.

**Timeout during intake:** Even in path mode, AIFT computes SHA-256 and MD5 hashes of the evidence file, which can take 10–30+ minutes for 100 GB+ images depending on disk speed. If evidence intake times out, increase `evidence.intake_timeout_seconds` in Settings → Advanced (default: 7200 seconds / 2 hours). Alternatively, disable hashing entirely by unchecking **Compute Evidence Hashes** in Settings → Advanced — the report will show SKIPPED instead of PASS/FAIL for hash verification.

**Disk space:** When using upload mode, AIFT copies the evidence into `cases/<case_id>/images/<image_id>/evidence/`. Ensure you have sufficient free disk space (at least 1x the evidence size for upload, plus space for parsed CSV output).

---

## Archive or Triage Package Discovery

**Symptom:** A ZIP or folder contains a KAPE/Velociraptor/acquire-style collection and many nested files, including files with evidence-like extensions such as `.bin`.

**Expected behavior:** AIFT uses Dissect-aware discovery before extension fallback. If Dissect can open the extracted archive root or wrapper directory as a target, that directory is selected instead of an incidental nested file.

**Fix:** Use **Scan Directory** for folders with multiple targets, or upload/provide the archive directly. If the target still looks wrong, confirm the archive extracts cleanly, the extracted folder is readable by the AIFT process, and Dissect can open the triage package outside AIFT.

---

## Parsing Failures

### `UnsupportedPluginError` — Artifact Not Parseable

**Symptom:** A specific artifact shows as skipped during parsing with a message indicating the artifact is not parseable for the image.

**This is normal.** Not every disk image exposes every parser function, and parseable artifacts may still produce zero records. For example, a Windows server image may not have browser history, a clean install may not have prefetch data, or a minimal Linux container may lack shell history files. The parsing continues with the remaining artifacts.

### `PluginError` — Actual Parse Failure

**Symptom:** An artifact fails with an error during parsing, logged as `parsing_failed` in the audit trail.

**Cause:** The artifact data exists but Dissect encountered an error reading it (corrupted data, unsupported format variant, etc.).

**Fix:** This is usually not recoverable. Exclude the failing artifact from your selection and re-run. Check the console output and `audit.jsonl` for the specific error details. If the artifact is critical, try parsing the image with a different tool (e.g., Eric Zimmerman's tools) for that specific artifact.

---

## Local Model Issues

### Rate Limits During Streaming

AIFT retries provider rate-limit errors that happen before any streamed answer or reasoning text is emitted. If a stream is rate-limited after partial output, AIFT stops and reports the error instead of replaying the stream, because retrying could duplicate visible content.

### Reasoning-Only Responses

Reasoning/thinking output is kept separate from answer text. If a local/OpenAI-compatible model returns only `<think>`, `<thinking>`, or `<reasoning>` content, if a leading reasoning block/fence is truncated before its closing marker, or if a streamed Claude or Kimi analysis produces only thinking output with no answer text, AIFT treats the response as empty rather than displaying possible reasoning as an answer.

### Context Window Too Small

**Symptom:** Analysis fails with "Local provider request exceeded the model context length. Reduce prompt size and retry," or the response is truncated/empty.

**Fix:** AIFT sends substantial prompts (system prompt + investigation context + artifact data). Ensure your local model supports at least 32K tokens of context. Reduce `analysis.ai_max_tokens` in the advanced settings to match your model's context window. Smaller models may need a lower value.

### Model Not Found or 404

**Symptom:** Analysis fails immediately with a 404. AIFT distinguishes two causes and appends the server's own error text to both:

- **Missing model** — "The local AI endpoint does not have the configured model `<model>`..." The configured model is not loaded on the server.
- **Base URL missing `/v1`** — "Local AI endpoint returned 404 (not found). This is often caused by a base URL missing `/v1`..."

**Fix:**
- For a missing model, check `ai.local.model` in `config/config.yaml`, and with Ollama pull it first (`ollama pull <model>`).
- For the base-URL case, make sure `ai.local.base_url` ends in `/v1` (for example `http://localhost:11434/v1`).

### Timeout

**Symptom:** Analysis fails with a timeout error when using a local model.

**Fix:** Local inference can be slow, especially on CPU or with large models. Increase `ai.local.request_timeout_seconds` in `config/config.yaml` or via the UI advanced settings. The default is already 3600 seconds (1 hour).

### Out of Memory (OOM)

**Symptom:** The local model server crashes or returns errors during analysis. System may become unresponsive.

**Fix:** Use a smaller model (e.g., 7B or 13B parameter models instead of 70B). Reduce context size via `analysis.ai_max_tokens`. Ensure your GPU has sufficient VRAM for the model, or run with CPU offloading enabled in your inference server (Ollama, LM Studio, etc.).

---

## Browser Not Opening

**Symptom:** AIFT starts successfully but no browser window opens.

**Fix:** Manually navigate to [http://localhost:5000](http://localhost:5000) (or whatever port you configured in `server.port`). Some environments (headless servers, WSL, SSH sessions) do not support automatic browser opening.

---

## Port Already in Use

**Symptom:** Startup fails with `Address already in use` or `OSError: [Errno 98]`.

**Fix:** Another process is using port 5000. Either:
1. Stop the other process (possibly a previous AIFT instance)
2. Change `server.port` in `config/config.yaml` to an unused port (e.g., 5001)

---

## EVTX Taking Too Long

**Symptom:** Parsing Windows Event Logs (EVTX) takes an extremely long time or appears to hang.

**Cause:** Windows event logs can contain millions of records. AIFT streams them to CSV rather than loading into memory, but writing millions of rows still takes significant time.

**Fix:**
- Consider excluding EVTX from parsing if not needed for your investigation.
- Use the **Recommended** artifact profile, which may include a curated subset of artifacts.
- Be patient — progress is reported via SSE during parsing. EVTX is typically the slowest artifact to parse.

---

## Hash Mismatch

**Symptom:** The report shows hash verification as **FAIL**.

**Cause:** The SHA-256 hash computed before report generation does not match the hash recorded during evidence intake. This means:
- The evidence file was modified, moved, or replaced after intake
- The evidence file is on a network share and was changed externally
- File system corruption occurred
- (Rare) A different file is now at the same path

**What to do:**
1. Check if the evidence file was accidentally modified or if the path now points to a different file.
2. If using upload mode, the evidence is stored in `cases/<uuid>/images/<image_id>/evidence/` — verify the file there.
3. If the mismatch cannot be explained, the analysis results for this case should be treated as unreliable. Re-ingest the original evidence and re-run the analysis.
4. The hash mismatch is recorded in `audit.jsonl` for the audit trail.

In multi-image cases, a hash failure for one image does not affect the verification status of other images. Each image is verified independently.

---

## Multi-Image Issues

### Evidence Intake Fails and Artifact Tabs Do Not Appear

**Symptom:** After submitting multiple images, AIFT stays on the evidence step and shows `Evidence intake failed: ...`; artifact tabs do not appear.

**Cause:** One or more images failed during intake, such as during hash computation, Dissect opening, metadata extraction, or artifact discovery. AIFT clears the incomplete case state so later steps cannot use a partially ingested case.

**Fix:** Correct the failed image source or remove that image form, then submit evidence again. The evidence forms are preserved, but artifact selection is available only after intake completes successfully.

### Cross-Image Correlation Missing from Report

**Symptom:** A multi-image analysis completes but the report does not include a cross-system analysis section.

**Cause:** The cross-image correlation phase runs only when two or more images have analysis results. If only one image produced results (e.g., the other images had no artifacts to analyze), the cross-image step is skipped.

**Fix:** Ensure at least two images have artifacts selected for "Parse and use in AI" mode, and that those artifacts parse and analyze successfully.
