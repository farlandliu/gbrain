# llama-server (local) — Chat + Expansion + Embedding

[`llama-server`](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md)
is the HTTP wrapper that ships with llama.cpp. It exposes OpenAI-compatible
endpoints for chat, expansion, and embedding. The model identity is
whatever you launch the server with — gbrain's recipe ships with empty
model lists because the model is user-driven.

## Setup

### 1. Build llama.cpp (or download a release)

```bash
# Clone and build (CPU only; add `-DGGML_CUDA=ON` for GPU)
git clone https://github.com/ggml-org/llama.cpp.git
cd llama.cpp
cmake -B build
cmake --build build --config Release -j
```

### 2. Launch for embedding

```bash
./build/bin/llama-server \
  --model ./models/your-embedding-model.gguf \
  --embeddings \
  --port 8080
```

### 3. Launch for chat + expansion

```bash
./build/bin/llama-server \
  --model ./models/your-chat-model.gguf \
  --port 8080
```

Chat and embedding require separate server instances on different ports
since `--embeddings` changes the server's behavior.

### 4. Configure gbrain

```bash
# Point at your server (skip if running locally on default port)
gbrain config set provider_base_urls.llama-server http://your-host:8080/v1

# Embedding (required: explicit model + dims)
gbrain config set embedding_model llama-server:your-embedding-model
gbrain config set embedding_dimensions 1024

# Chat
gbrain config set models.default llama-server:your-chat-model

# Expansion
gbrain config set models.expansion llama-server:your-chat-model
```

Env vars work too:

```bash
export LLAMA_SERVER_BASE_URL=http://your-host:8080/v1
# Optional: if you front llama-server with nginx + bearer auth
export LLAMA_SERVER_API_KEY=your-bearer-token
```

### 5. Verify

```bash
gbrain models doctor --json | jq '.probes[]'
# Expect: status "ok" for embedding_config, chat_config, expansion_config
```

## User-driven models

Unlike hosted providers, llama-server's model identity is whatever GGUF
you loaded at launch. You MUST specify:

- `--embedding-model llama-server:<id>` — matches your launched model
- `--embedding-dimensions <N>` — your model's native dimension

The wizard refuses to pick implicit defaults. Check your model's docs
for the correct embedding dimension.

## Cost

Local inference costs electricity, not API tokens. The recipe declares
`cost_per_1m_tokens_usd: 0` for all touchpoints, so `--max-cost`-bounded
callers (autopilot loops, batch jobs) work without hitting budget caps.

```bash
GBRAIN_MAX_USD=0.01 gbrain search "..." --model llama-server:your-model
# Works: all calls recorded at $0, cumulative cap untouched.
```

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `models doctor` shows network failure | Server not reachable | Start llama-server; verify `LLAMA_SERVER_BASE_URL` |
| Embedding dim mismatch | Defaulted to 0 but schema expects different | Set `embedding_dimensions` to match your model |
| `/v1/models` returns unexpected shape | Old llama.cpp version | Update to a recent commit; recipe sends to `/v1/models` |
