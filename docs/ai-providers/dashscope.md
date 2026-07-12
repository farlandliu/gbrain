# DashScope (Alibaba) — Qwen Chat + Expansion + Embedding

[DashScope](https://help.aliyun.com/zh/model-studio/) (灵积) is Alibaba Cloud's
model service platform. gbrain supports it via the OpenAI-compatible recipe
path for both chat (Qwen family) and embedding.

## Models

### Chat

| Model | Context | Use case |
|---|---|---|
| `qwen-max` | 131K | Complex reasoning, synthesis |
| `qwen-plus` | 131K | Default workhorse (reasoning tier) |
| `qwen-turbo` | 131K | Fast classification, expansion (utility tier) |

All three support tool calling and the subagent loop. Prompt caching is
not supported — subagent loops run hot (cost scales linearly with
conversation length).

### Expansion

| Model | Use case |
|---|---|
| `qwen-flash` | Query expansion for hybrid search (utility tier) |

`qwen-flash` is a fast, low-cost model suited for query expansion.
Configure it as the expansion model:

```bash
gbrain config set models.expansion dashscope:qwen-flash
```

### Embedding

| Model | Dims | Notes |
|---|---|---|
| `text-embedding-v3` | 64–1024 (Matryoshka) | Current; default 1024 |
| `text-embedding-v2` | 1024 (fixed) | Legacy |

## Setup

1. Get an API key at
   [help.aliyun.com/zh/model-studio/getting-started](https://help.aliyun.com/zh/model-studio/getting-started/).
2. Export it:
   ```bash
   export DASHSCOPE_API_KEY=<your-key>
   ```

## Configure chat models

```bash
# Set as global default
gbrain config set models.default dashscope:qwen-plus

# Or set per-tier
gbrain config set models.tier.reasoning dashscope:qwen-max
gbrain config set models.tier.utility dashscope:qwen-turbo
gbrain config set models.tier.deep dashscope:qwen-max
```

### Aliases (optional)

Register short names so you can pass `--model qwen-max` without the
provider prefix:

```bash
gbrain config set models.aliases.qwen dashscope:qwen-plus
gbrain config set models.aliases.qwen-max dashscope:qwen-max
gbrain config set models.aliases.qwen-turbo dashscope:qwen-turbo
```

## Configure embedding

See the embedding section in
[docs/ai-providers/zeroentropy.md](./ai-providers/zeroentropy.md) for the
general pattern. DashScope uses the same config keys:

```bash
# File plane (recommended)
# Edit ~/.gbrain/config.json:
{
  "embedding_model": "dashscope:text-embedding-v3",
  "embedding_dimensions": 1024
}

# Or env plane (CI / Docker)
export GBRAIN_EMBEDDING_MODEL=dashscope:text-embedding-v3
export GBRAIN_EMBEDDING_DIMENSIONS=1024
```

Valid dims for `text-embedding-v3`: `64`, `128`, `256`, `512`, `768`,
`1024`. Matryoshka-style — smaller trades quality for storage.

Switching embedding models invalidates the vector index. Re-embed after
changing:

```bash
gbrain embed --stale
```

## China region endpoint

The default endpoint is the international region
(`dashscope-intl.aliyuncs.com`). If your API key is issued for the
China region, override the base URL:

```bash
gbrain config set provider_base_urls.dashscope https://dashscope.aliyuncs.com/compatible-mode/v1
```

## Verify

```bash
gbrain models doctor --json | jq '.probes[] | select(.touchpoint=="chat_config")'
```

Expected: `status: "ok"`.

## Cost anchor

| Model | Input ($/1M tokens) | Output ($/1M tokens) |
|---|---|---|
| `qwen-plus` | $0.0008 | $0.002 |
| `qwen-max` | ~$0.004 | ~$0.012 |
| `qwen-turbo` | ~$0.0003 | ~$0.0006 |
| `qwen-flash` (expansion) | ~$0.00015 | ~$0.0003 |

Check current pricing at the
[DashScope pricing page](https://help.aliyun.com/zh/model-studio/getting-started/).

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `AIConfigError: missing DASHSCOPE_API_KEY` | Env var not set | `export DASHSCOPE_API_KEY=<your-key>` |
| Auth failure on chat calls | Wrong API key or region mismatch | Verify key matches the endpoint region (intl vs China) |
| Subagent loop warns about no prompt caching | Expected for DashScope | Informational only; loop still works, just costs more on long conversations |
| Embedding dim mismatch | Defaulted to 1024 but schema expects different | Set `embedding_dimensions` to match your schema |
