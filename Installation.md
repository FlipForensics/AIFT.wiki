# Installation

## System Requirements

| Requirement | Minimum |
|---|---|
| **Python** | 3.10 through 3.13 |
| **RAM** | 8 GB |
| **Disk space** | ~2x the size of the evidence image (for extracted artifacts + CSVs) |
| **OS** | Windows, Linux, or macOS |

> **Python 3.14+ is not supported.** The `dissect.target` library, which AIFT uses to parse forensic images, is not compatible with Python 3.14 or later. AIFT checks the Python version at startup and will exit with a clear error if the runtime is outside the 3.10 -- 3.13 range.

## Step-by-Step Installation

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/AIFT.git
cd AIFT
```

### 2. (Recommended) Create a Virtual Environment

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# Linux / macOS
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

All dependencies are pure Python -- no C compiler, system libraries, or platform-specific packages are needed. The full dependency list:

| Package | Purpose |
|---|---|
| `anthropic` | Claude AI provider SDK |
| `dissect` | Forensic image parsing (Dissect framework) |
| `flask` | Web application framework |
| `httpx` | HTTP client (used by AI provider SDKs) |
| `jinja2` | HTML report templating |
| `markupsafe` | Safe string escaping for Jinja2 |
| `openai` | OpenAI-compatible AI provider SDK |
| `py7zr` | 7-Zip archive extraction |
| `pyyaml` | YAML configuration parsing |
| `tiktoken` | BPE token counting for OpenAI-compatible providers |

### 4. First Run

```bash
python aift.py
```

On first launch, AIFT will:

1. Validate your Python version (exits with an error if outside 3.10 -- 3.13).
2. Auto-create a `config.yaml` file in the project root with sensible defaults.
3. Start a local Flask server on `http://127.0.0.1:5000`.
4. Open your default web browser to the application.

No AI provider is configured out of the box. Click the gear icon in the top-right corner of the UI to set up your preferred provider (Anthropic Claude, OpenAI, Kimi, or a local OpenAI-compatible endpoint like Ollama or LM Studio).

## Troubleshooting

### Python Version Mismatch

**Symptom:** AIFT exits immediately with a message about an unsupported Python version.

**Fix:** Ensure you are running Python 3.10, 3.11, 3.12, or 3.13. Check with:

```bash
python --version
```

If you have multiple Python versions installed, use the correct one explicitly (e.g., `python3.12 aift.py`) or activate the appropriate virtual environment.

### pip Install Failures

**Symptom:** `pip install -r requirements.txt` fails with build or resolution errors.

**Fix:**
- Upgrade pip first: `pip install --upgrade pip`
- Ensure you are using a Python version in the 3.10 -- 3.13 range (some packages may not have wheels for Python 3.14+).
- If behind a corporate proxy, configure pip's proxy settings.

### Port 5000 Already in Use

**Symptom:** Flask fails to start with `Address already in use` or `OSError: [Errno 98]`.

**Fix:** Another application (commonly macOS AirPlay Receiver) is using port 5000. Change the port in `config.yaml`:

```yaml
server:
  port: 8080
```

Then restart AIFT. It will now be available at `http://127.0.0.1:8080`.

### AI Provider Not Configured

**Symptom:** Analysis step shows "AI provider: Not configured".

**Fix:** Open the Settings modal (gear icon), select a provider, enter your API key, and save. You can also set API keys via environment variables:

- `ANTHROPIC_API_KEY` for Claude
- `OPENAI_API_KEY` for OpenAI
- `MOONSHOT_API_KEY` or `KIMI_API_KEY` for Kimi

Environment variables take precedence over values in `config.yaml`.
