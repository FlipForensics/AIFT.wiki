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

**Cause:** The `config.yaml` file has malformed YAML syntax (bad indentation, stray characters, etc.).

**Fix:** Delete `config.yaml` and restart AIFT. A fresh default config will be created automatically:

```bash
rm config.yaml
python aift.py
```

You can also check for specific validation errors in the console — AIFT logs warnings like `Config validation: server.port: must be an integer between 1 and 65535` for individual invalid values.

---

## AI Provider Connection Failures

### Wrong API Key

**Symptom:** Analysis fails with an authentication error (401 Unauthorized or similar).

**Fix:** Verify your API key in the settings modal or `config.yaml`. For cloud providers, you can also set environment variables:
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

**Fix:** Increase `request_timeout_seconds` for the relevant provider in `config.yaml` or via the UI (for local models). Defaults:
- Cloud providers (Claude, OpenAI, Kimi): 600 seconds (10 minutes)
- Local models: 3600 seconds (1 hour)

### Firewall or Proxy

**Symptom:** Connection hangs or fails with network errors for cloud providers.

**Fix:** Ensure outbound HTTPS (port 443) is allowed to the provider's API endpoint. Check corporate proxy settings. AIFT does not have built-in proxy configuration — use standard `HTTPS_PROXY` environment variables if needed.

---

## Large Evidence Files

**Symptom:** Upload is slow, times out, or the browser runs out of memory.

**Fix:** Use **path mode** instead of uploading. In the evidence step, select the local path option and enter the filesystem path to your E01 or ZIP file. AIFT will read the evidence directly from disk without copying it into the case directory.

**Timeout during intake:** Even in path mode, AIFT computes SHA-256 and MD5 hashes of the evidence file, which can take 10–30+ minutes for 100 GB+ images depending on disk speed. If evidence intake times out, increase `evidence.intake_timeout_seconds` in Settings → Advanced (default: 7200 seconds / 2 hours). Alternatively, disable hashing entirely by unchecking **Compute Evidence Hashes** in Settings → Advanced — the report will show SKIPPED instead of PASS/FAIL for hash verification.

**Disk space:** When using upload mode, AIFT copies the evidence into `cases/<uuid>/evidence/`. Ensure you have sufficient free disk space (at least 1x the evidence size for upload, plus space for parsed CSV output).

---

## Parsing Failures

### `UnsupportedPluginError` — Artifact Not Present

**Symptom:** A specific artifact shows as skipped during parsing with a message indicating the artifact is not present in the image.

**This is normal.** Not every disk image contains every artifact. For example, a Windows server image may not have browser history, a clean install may not have prefetch data, or a minimal Linux container may lack shell history files. The parsing continues with the remaining artifacts.

### `PluginError` — Actual Parse Failure

**Symptom:** An artifact fails with an error during parsing, logged as `parsing_failed` in the audit trail.

**Cause:** The artifact data exists but Dissect encountered an error reading it (corrupted data, unsupported format variant, etc.).

**Fix:** This is usually not recoverable. Exclude the failing artifact from your selection and re-run. Check the console output and `audit.jsonl` for the specific error details. If the artifact is critical, try parsing the image with a different tool (e.g., Eric Zimmerman's tools) for that specific artifact.

---

## Local Model Issues

### Context Window Too Small

**Symptom:** The local model returns an error about exceeding the maximum context length, or the response is truncated/empty.

**Fix:** AIFT sends substantial prompts (system prompt + investigation context + artifact data). Ensure your local model supports at least 32K tokens of context. Reduce `analysis.ai_max_tokens` in the advanced settings to match your model's context window. Smaller models may need a lower value.

### Timeout

**Symptom:** Analysis fails with a timeout error when using a local model.

**Fix:** Local inference can be slow, especially on CPU or with large models. Increase `ai.local.request_timeout_seconds` in config.yaml or via the UI advanced settings. The default is already 3600 seconds (1 hour).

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
2. Change `server.port` in `config.yaml` to an unused port (e.g., 5001)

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

### Images Not Appearing in Artifact Tabs

**Symptom:** After submitting multiple images, the artifact selection step shows only one image or no tabs.

**Cause:** One or more images failed during intake (hash computation, Dissect opening, or metadata extraction).

**Fix:** Check the metadata summary cards on the evidence page. Images that failed intake will show an error message. Fix or remove the failed image and resubmit. The artifact tabs only appear for images that completed intake successfully.

### Cross-Image Correlation Missing from Report

**Symptom:** A multi-image analysis completes but the report does not include a cross-system analysis section.

**Cause:** The cross-image correlation phase runs only when two or more images have analysis results. If only one image produced results (e.g., the other images had no artifacts to analyze), the cross-image step is skipped.

**Fix:** Ensure at least two images have artifacts selected for "Parse and use in AI" mode, and that those artifacts parse and analyze successfully.
