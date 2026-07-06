# Claude 4.5 API Examples for PoYo

[![Model page](https://img.shields.io/badge/Model%20page-claude--4--5--api-84cc16)](https://poyo.ai/models/claude-4-5-api)
[![API docs](https://img.shields.io/badge/API%20docs-docs.poyo.ai-22d3ee)](https://docs.poyo.ai/api-manual/chat-series/claude-messages)
[![License: MIT](https://img.shields.io/badge/License-MIT-111827)](LICENSE)
[![Main examples](https://img.shields.io/badge/Main%20examples-PoyoAPI%2Fpoyo--examples-0f172a?logo=github)](https://github.com/PoyoAPI/poyo-examples)

Focused server-side examples for building with the Claude 4.5 model family on PoYo.

Claude 4.5 is useful when teams need coding, agent, document, and assistant workflows with a clear path across Opus, Sonnet, and Haiku variants.

[Try on PoYo](https://poyo.ai/models/claude-4-5-api) | [Get API Key](https://poyo.ai/dashboard/api-key) | [Docs](https://docs.poyo.ai/api-manual/chat-series/claude-messages) | [Pricing](https://poyo.ai/pricing) | [Main Examples](https://github.com/PoyoAPI/poyo-examples)

## What This Repo Covers

- Claude Messages API requests with `claude-sonnet-4-5-20250929`
- Upgrade paths to Opus and Haiku 4.5 variants
- Server-side API key handling
- Node.js backend example
- Prompt examples and production integration notes

## Quick Start

```bash
cp .env.example .env
export POYO_API_KEY="your-api-key"
```

Run the Node.js example:

```bash
cd node
npm start
```

Keep `POYO_API_KEY` on the server. Do not expose it in browser code, mobile apps, screenshots, or public logs.

## Production Pattern

- Keep `POYO_API_KEY` on the server
- Send a Messages API request
- Log model, latency, and usage for cost tracking
- Route Opus, Sonnet, and Haiku intentionally

## Models

This repo uses `claude-opus-4-5-20251101`, `claude-sonnet-4-5-20250929`, `claude-haiku-4-5-20251001`.

## Examples

| Path | What it covers |
| --- | --- |
| [`curl/generate.md`](curl/generate.md) | Copy-paste API request. |
| [`node/`](node/) | Native Node.js backend example. |
| [`docs/prompt-examples.md`](docs/prompt-examples.md) | Practical prompts for product workflows and creative tests. |
| [`docs/production-notes.md`](docs/production-notes.md) | Security and reliability notes before launch. |

## Run Checks

```bash
make check
```

On Windows:

```powershell
./scripts/check.ps1
```

## License

MIT
