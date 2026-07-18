# Ollama (local) — Embedding + Chat + Expansion

[Ollama](https://ollama.ai) runs local LLMs with a simple CLI and OpenAI-compatible HTTP API. gbrain's recipe ships with default model lists for embedding, chat, and expansion.

## Setup

### 1. Install Ollama

```bash
# macOS
brew install ollama

# Linux
curl -fsSL https://ollama.ai/install.sh | sh

# Start the server (runs in background)
ollama serve
```

### 2. Pull models

```bash
# Embedding models (pick one or more)
ollama pull nomic-embed-text      # 768 dims, default
ollama pull mxbai-embed-large     # 1024 dims
ollama pull qwen3-embed-8b        # 4096 dims
ollama pull snowflake-arctic-embed-l-v2  # 1024 dims

# Chat + Expansion models (Gemma 3 recommended)
ollama pull gemma3:27b            # 27B params, best quality
ollama pull gemma3:12b            # 12B params, balanced
ollama pull gemma3:4b             # 4B params, fast
ollama pull gemma3:1b             # 1B params, very fast
ollama pull gemma3:latest         # Auto-picks latest release

# Or Gemma 2 (still supported)
ollama pull gemma2:27b
ollama pull gemma2:9b
ollama pull gemma2:2b
```

### 3. Configure gbrain

```bash
# Point at your server (skip if running locally on default port)
gbrain config set provider_base_urls.ollama http://localhost:11434/v1

# Embedding (explicit model + dims required for non-nomic models)
gbrain config set embedding_model ollama:embeddinggemma
gbrain config set embedding_dimensions 1024

gbrain init --embedding-model ollama:embeddinggemma --embedding-dimensions 1024

# For larger embedding models, adjust dimensions:
# gbrain config set embedding_model ollama:qwen3-embed-8b
# gbrain config set embedding_dimensions 4096

# Chat (default: gemma3:latest if configured via wizard)
gbrain config set models.default ollama:gemma4:latest

# Expansion (uses same model as chat by default)
gbrain config set models.expansion ollama:gemma4:latest
```

Env vars work too:

```bash
export OLLAMA_BASE_URL=http://localhost:11434/v1
# Optional: if you front Ollama with a proxy + bearer auth
export OLLAMA_API_KEY=your-bearer-token
```

### 4. Verify

```bash
gbrain models doctor --json | jq '.probes[]'
# Expect: status "ok" for embedding_config, chat_config, expansion_config
```

## Default model lists (recipe)

The recipe declares these defaults so the wizard can auto-pick:

| Touchpoint | Default models | Native dims |
|---|---|---|
| **Embedding** | nomic-embed-text, mxbai-embed-large, all-minilm, qwen3-embed-8b, snowflake-arctic-embed-l-v2 | 768 / 1024 / 4096 |
| **Expansion** | gemma3:27b, gemma3:12b, gemma3:4b, gemma3:1b, gemma3:latest | — |
| **Chat** | gemma3:27b, gemma3:12b, gemma3:4b, gemma3:1b, gemma3:latest, gemma2:27b, gemma2:9b, gemma2:2b | 128K context |

For non-nomic embedding models you **must** specify `--embedding-dimensions` (or `embedding_dimensions` in config) matching the model's native dimension. The recipe sets `trust_custom_dims: true` to allow this.

## Cost

Local inference costs electricity, not API tokens. The recipe declares `cost_per_1m_tokens_usd: 0` for all touchpoints, so `--max-cost`-bounded callers (autopilot loops, batch jobs) work without hitting budget caps.

```bash
GBRAIN_MAX_USD=0.01 gbrain search "..." --model ollama:gemma3:latest
# Works: all calls recorded at $0, cumulative cap untouched.
```

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `models doctor` shows network failure | Server not reachable | Run `ollama serve`; verify `OLLAMA_BASE_URL` |
| Embedding dim mismatch | Defaulted to 768 but model uses different dim | Set `embedding_dimensions` to match your model (see table above) |
| Chat/expansion model not found | Model not pulled | `ollama pull <model>` |
| Slow first request | Model loading from disk | First request loads model into RAM; subsequent calls are fast |
| `supports_subagent_loop` not working | Tool calling requires specific model support | Use Gemma 3 (27b/12b) or Gemma 2 (27b/9b); smaller models may have flaky tool calls |

## Notes

- Chat and expansion use the same underlying model — just different prompts.
- `max_context_tokens: 128000` for Gemma 3 models (Gemma 2 is 8192).
- For multimodal (image) support, pull `gemma3:27b` or `gemma3:12b` with vision; smaller Gemma 3 variants are text-only.
- Ollama serves all touchpoints from a single process — no separate server instances needed.