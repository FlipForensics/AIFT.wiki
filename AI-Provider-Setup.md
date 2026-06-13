# AI Provider Setup

AIFT supports four AI backends. All configuration is done through the in-app settings modal (gear icon in the top-right corner). No code changes or config file editing required.

---

## Choosing a Provider

| Provider | Cost (example\*) | Quality | Default Context | Best For |
|----------|------------------|---------|-----------------|----------|
| Claude (Anthropic) | ~$3.01 | :star::star::star::star::star: | 128K tokens | Best analysis quality |
| OpenAI GPT | ~$0.94 | :star::star::star::star: | 128K tokens | Good balance of cost and quality |
| Kimi (Moonshot) | ~$0.20 | :star::star::star: | 128K tokens | Budget-friendly cloud option |
| Local (Ollama, etc.) | $0 | :star: – :star::star::star: | Varies by model | Privacy, air-gapped environments |

\*Cost estimates from analyzing a [NIST CFReDS test image](https://cfreds.nist.gov/all/BenjaminDonnachie/CompromisedWindowsServer2022simulation) (Compromised Windows Server 2022 Simulation). Actual costs depend on the number and size of artifacts parsed.

---

## Live Progress (Streaming)

All four providers stream live progress in the GUI during analysis: partial answer and reasoning text appear in real time as the model generates them, and cancelling an in-progress analysis stops the stream immediately rather than running to completion. Provider-specific behavior (for example how OpenAI inlines CSV data while streaming instead of uploading it via the Responses API) is covered in each provider's section below.

---

## Claude (Anthropic)

| Setting | Value |
|---------|-------|
| API key | Get from [console.anthropic.com](https://console.anthropic.com) |
| Default model | `claude-opus-4-8` |
| File attachment | Supported (CSV sent as content block) |
| Request timeout | 600 seconds |

**Setup:**
1. Create an account at [console.anthropic.com](https://console.anthropic.com) and generate an API key.
2. In AIFT, open Settings and select **Claude** as the provider.
3. Paste your API key and click **Save**.
4. Click **Test Connection** to verify.

---

## OpenAI

| Setting | Value |
|---------|-------|
| API key | Get from [platform.openai.com](https://platform.openai.com) |
| Default model | `gpt-5.5` |
| File attachment | Supported (via Responses API) |
| Request timeout | 600 seconds |

During analysis with live progress (the GUI's streaming view), the OpenAI provider streams partial answer and reasoning text as it is generated. In this streamed mode, CSV artifact data is inlined into the prompt instead of being uploaded via the Responses API, so partial output stays visible. When no live progress is requested, the Responses API attachment path is used.

**Setup:**
1. Create an account at [platform.openai.com](https://platform.openai.com) and generate an API key.
2. In AIFT, open Settings and select **OpenAI** as the provider.
3. Paste your API key and click **Save**.
4. Click **Test Connection** to verify.

---

## Kimi (Moonshot)

| Setting | Value |
|---------|-------|
| API key | Get from [platform.moonshot.ai](https://platform.moonshot.ai) |
| Default model | `kimi-k2.6` |
| Default base URL | `https://api.moonshot.ai/v1` |
| File attachment | Supported (via Responses API) |
| Request timeout | 600 seconds |

**Setup:**
1. Create an account at [platform.moonshot.ai](https://platform.moonshot.ai) and generate an API key.
2. In AIFT, open Settings and select **Kimi** as the provider.
3. Paste your API key and click **Save**.
4. Click **Test Connection** to verify.

---

## Local Models (Ollama, LM Studio, vLLM)

| Setting | Value |
|---------|-------|
| Default URL | `http://localhost:11434/v1` |
| Default model | `llama3.1:70b` |
| API key | `not-needed` (placeholder) |
| File attachment | Supported when the server implements the Responses API; falls back to inline CSV in the prompt if not |
| Request timeout | 3600 seconds (1 hour) |

> **CRITICAL:** You **must** set **Analysis Max Tokens** (Settings > Advanced) to match your model's actual context window. For example, if using `qwen3:8b` with a 32K context window, set Analysis Max Tokens to `32000`. The default of `128000` is designed for cloud models and will cause failures or truncation with smaller local models. A minimum of 32K tokens is strongly recommended.

### Ollama Quickstart

```bash
# Pull a model
ollama pull llama3.1:70b

# Start the server
ollama serve
```

Then in AIFT:
1. Open Settings and select **Local** as the provider.
2. Set URL to `http://localhost:11434/v1`.
3. Set model to `llama3.1:70b` (or whichever model you pulled).
4. Go to Advanced settings and set **Analysis Max Tokens** to your model's context window size.
5. Click **Save**, then **Test Connection**.

### Other Local Servers

Any OpenAI-compatible API server works:

- **LM Studio**: Use the server URL shown in the LM Studio UI (typically `http://localhost:1234/v1`).
- **vLLM**: Use the `--api-key` and `--served-model-name` flags when starting vLLM, then configure the URL (typically `http://localhost:8000/v1`).
- **text-generation-webui**: Enable the OpenAI-compatible API extension.

---

## Connection Test

After configuring any provider, click the **Test Connection** button in the settings modal. This sends a small test request (max 256 tokens) to verify that:

- The API key is valid (or the local server is reachable).
- The model name is recognized.
- The endpoint responds correctly.

If the test fails, check your API key, model name, and (for local models) that the server is running.

---

## Environment Variables

API keys can be set via environment variables instead of (or in addition to) the settings UI. Environment variables take highest precedence and override any values in `config/config.yaml`.

| Variable | Provider |
|----------|----------|
| `ANTHROPIC_API_KEY` | Claude |
| `OPENAI_API_KEY` | OpenAI |
| `MOONSHOT_API_KEY` | Kimi |
| `KIMI_API_KEY` | Kimi (fallback if `MOONSHOT_API_KEY` is not set) |

```bash
export ANTHROPIC_API_KEY="sk-ant-..."
export OPENAI_API_KEY="sk-..."
export MOONSHOT_API_KEY="sk-..."
```

The precedence order is: environment variables > `config/config.yaml` > hardcoded defaults.

---

## How Chunking Works

When an artifact's CSV data exceeds the AI model's context budget, AIFT automatically handles it. The same chunking path is used if a provider cannot use CSV file attachments and would otherwise inline a too-large attachment:

1. **Split**: The CSV is divided into row-boundary-aligned chunks, each retaining the original header row, sized to fit within the context window.
2. **Analyze**: Each chunk is sent to the AI as an independent analysis request, producing per-chunk findings.
3. **Merge**: Per-chunk findings are hierarchically merged — grouped into batches that fit the context window, then merged by the AI into combined results. This process repeats in rounds until a single consolidated analysis remains.

This ensures **every retained row is analyzed** regardless of dataset size, model context window, or inline-vs-attachment provider mode.

The maximum number of merge rounds before fallback can be configured via **Max Merge Rounds** in Advanced settings (default: 5). If the merge does not converge within this limit, or a merge batch would not fit the input token budget, AIFT concatenates the remaining partial findings into a fallback merge prompt, caps oversized findings if needed, and sends one final fallback merge request instead of failing the artifact. Any truncation is surfaced as a visible warning and an audit entry.
