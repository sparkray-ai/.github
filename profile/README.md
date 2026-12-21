<p align="center"><a href="https://sparkray.ai"><img src="./assets/sparkray-banner.png" alt="SparkRay — Unified Multimodal AI API & Creative Studio" width="100%" /></a></p>

<div align="center">

# SparkRay

### Unified Multimodal AI API for Video, Image, Audio & Text Generation

**One API key · Pay as you go in US dollars · One task lifecycle for every media model**

[**Get an API Key**](https://sparkray.ai/console/keys) &nbsp;·&nbsp; [Models](https://sparkray.ai/models) &nbsp;·&nbsp; [Documentation](https://sparkray.ai/docs) &nbsp;·&nbsp; [Status](https://status.sparkray.ai)

<br>

[![SparkRay API Status](https://status.sparkray.ai/badge.svg?theme=dark)](https://status.sparkray.ai)

</div>

<br>

**SparkRay** puts video, image, audio and language models behind one API at `api.sparkray.ai`. Every media model follows the same task lifecycle, so moving to another model means changing the model ID and its input fields, not rewriting your integration.

<br>

## Architecture Overview

```text
Your App / Agent / Workflow (SDK · CLI · MCP · ComfyUI · n8n)
                      │
                      ▼  HTTPS + Bearer sk-sr-...
           ┌──────────────────────┐
           │   api.sparkray.ai    │  USD quotes · Idempotency · Spend caps
           └──────────┬───────────┘
                      │
        ┌─────────────┴─────────────┐
        ▼                           ▼
 Asynchronous media tasks     Text models
  • Video · Image · Audio      • /v1/chat/completions
  • 202 Accepted + taskId      • /v1/responses · /v1/messages
  • Signed webhooks (HMAC)     • /v1/embeddings · streaming
```

- **USD pay-as-you-go pricing** — A free quote returns the USD amount that would be reserved for your exact request before anything runs. Billing is settled per task: the reservation is held while a task runs, and a rejected or failed task's reservation is released.
- **A price guard for paid calls** — Send the quoted amount as `expectedCost`. If the reservation would be higher, the request is refused with `409` and no task is created.
- **One consistent contract** — Media generation follows one async lifecycle (`POST /v1/tasks` → `202` with `taskId` → poll `GET /v1/tasks/{taskId}` or receive a webhook signed with `X-SparkRay-Signature`). Text models are served on compatible endpoints: `/v1/chat/completions`, `/v1/responses`, `/v1/messages` and `/v1/embeddings`.
- **Built for reliability & governance** — Repeating a create with the same `Idempotency-Key` returns the original task instead of creating a second one, spend caps per API key, and permanent deletion of a task's inputs and outputs (`DELETE /v1/tasks/{taskId}/content`).

<br>

## Capabilities

| Modality | Workflows & Highlights |
|:--|:--|
| **Video** | Text-to-video, image-to-video and video editing<br><sub>Seedance · Kling · MiniMax · Wan · LTX · Vidu · Veo</sub> |
| **Image** | Text-to-image, multi-reference editing and LoRA inference<br><sub>GPT Image · Nano Banana · Seedream · Qwen Image · FLUX · Z-Image</sub> |
| **Text & Reasoning** | Chat with streaming over OpenAI-compatible endpoints<br><sub>Claude · GPT · Gemini · DeepSeek · Kimi · Qwen · GLM</sub> |
| **Audio** | Speech-to-text (`/v1/audio/transcriptions`), text-to-speech (`/v1/audio/speech`) and music generation<br><sub>Scribe V3 · Seed ASR · Gemini TTS · Suno · MiniMax</sub> |

<div align="right"><a href="https://sparkray.ai/models"><b>Explore the full model catalog »</b></a></div>

<br>

## Quickstart

Quote first, decide, then pay. Needs `curl`, `jq`, `uuidgen` and your key in `SPARKRAY_API_KEY`. Run the blocks in order in one bash or zsh session.

**0. Check your key and pick a model (free, read-only).**

```bash
curl -sS https://api.sparkray.ai/v1/models \
  -H "Authorization: Bearer $SPARKRAY_API_KEY" \
  | jq -r 'if .data then .data[].id else .error.message end'
```

Replace `<model-id>` below with one of those IDs. Input fields depend on the model; `GET /v1/models/<model-id>` returns its schema.

**1. Get a free quote.** It reserves nothing and creates nothing.

```bash
MODEL='<model-id>'
INPUT='{"prompt": "A ceramic lantern glowing gently in morning mountain mist"}'
IDEMPOTENCY_KEY=$(uuidgen)

QUOTE=$(curl -sS https://api.sparkray.ai/api/v1/jobs/quote \
  -H "Authorization: Bearer $SPARKRAY_API_KEY" \
  -H "Content-Type: application/json" \
  -d "$(jq -n --arg model "$MODEL" --argjson input "$INPUT" '{model: $model, input: $input}')")
printf '%s\n' "$QUOTE" | jq '{code, msg, amountUsd: .data.amountUsd, maxAmountUsd: .data.maxAmountUsd}'
AMOUNT=$(printf '%s' "$QUOTE" | jq -r '.data | (.amountUsd // .amount) | strings')
```

`amountUsd` is the amount step 2 would reserve. `maxAmountUsd`, present for some models only, is the worst case for this input. A `503` means pricing is temporarily unavailable: quote again later, do not create the task without a quote.

**2. Paid step — run it only after you accept the quoted amount.** It sends `expectedCost` exactly as quoted; if the price has gone up the server answers `409` and creates nothing. Without a positive decimal quote nothing is sent. The `Idempotency-Key` comes from step 1, so if this call times out you can run this block again: the server returns the original task instead of creating and charging a second one.

```bash
TASK_ID=''
DECIMAL='^[0-9]+([.][0-9]+)?$'
NONZERO='[1-9]'
if [[ $AMOUNT =~ $DECIMAL && $AMOUNT =~ $NONZERO ]]; then
  CREATED=$(curl -sS https://api.sparkray.ai/v1/tasks \
    -H "Authorization: Bearer $SPARKRAY_API_KEY" \
    -H "Content-Type: application/json" \
    -H "Idempotency-Key: $IDEMPOTENCY_KEY" \
    -d "$(jq -n --arg model "$MODEL" --argjson input "$INPUT" --arg cost "$AMOUNT" \
          '{model: $model, input: $input, expectedCost: $cost}')")
  printf '%s\n' "$CREATED" | jq .
  TASK_ID=$(printf '%s' "$CREATED" | jq -r '.taskId // empty')
else
  echo "No usable quote; nothing was created." >&2
fi
```

**3. Wait for the result.** A task's deadline is 20 minutes after it was created, so this waits at most 21 minutes.

```bash
if [ -n "$TASK_ID" ]; then
  END=$((SECONDS + 1260))
  DELAY=2
  while :; do
    TASK=$(curl -sS "https://api.sparkray.ai/v1/tasks/$TASK_ID" \
      -H "Authorization: Bearer $SPARKRAY_API_KEY")
    STATE=$(printf '%s' "$TASK" | jq -r '.state // empty')
    case "$STATE" in
      queued|running) ;;
      *) break ;;
    esac
    if [ "$SECONDS" -ge "$END" ]; then
      echo "Task $TASK_ID is still $STATE. Run this block again later; do not create it again." >&2
      break
    fi
    sleep "$DELAY"
    DELAY=5
  done
  printf '%s\n' "$TASK" | jq 'if .error then . else {taskId, state, settled, cost, errorCode, errorMessage, output} end'
else
  echo "No task was created; nothing to wait for." >&2
fi
```

The task ends as `succeeded`, `failed`, `expired` or `canceled`. `cost` is the reservation while `settled` is `false` and the final charge once it is `true`. An `errorCode` of `review_pending` on a queued or running task means it is being verified: keep polling, never resubmit. If polling stops on a network or rate-limit error, run step 3 again: it resumes waiting for the same task. `output` is model-specific; `POST /api/v1/common/download-url` returns a short-lived download link for a file in it — use it right away and do not store or log it. Set `webhookUrl` (public HTTPS) on the create call to be notified instead of polling.

<br>

## Ecosystem & Official Packages

Official TypeScript, Python, CLI, MCP, Agent Skill, n8n and Go packages are published and ready to install:

```bash
# TypeScript / JavaScript SDK & CLI
npm install @sparkray/sdk
npm install -g @sparkray/cli

# Python SDK (zero runtime dependencies, Python 3.11+)
pip install sparkray

# Go SDK (zero runtime dependencies, Go 1.23+)
go get github.com/sparkray-ai/sparkray-go@v0.2.0

# PHP SDK (zero runtime dependencies, PHP 8.1+)
composer require sparkray/sparkray-php

# MCP Server (or connect directly to Hosted Remote MCP at https://mcp.sparkray.ai/mcp)
npx @sparkray/mcp
```

| Repository | What it is | Registry / Package |
|:--|:--|:--|
| [sparkray-sdk](https://github.com/sparkray-ai/sparkray-sdk) | TypeScript / JavaScript SDK for Node.js | [`@sparkray/sdk`](https://www.npmjs.com/package/@sparkray/sdk) (npm) |
| [sparkray-python](https://github.com/sparkray-ai/sparkray-python) | Python SDK (sync & async, zero dependencies) | [`sparkray`](https://pypi.org/project/sparkray/) (PyPI) |
| [sparkray-go](https://github.com/sparkray-ai/sparkray-go) | Go SDK (zero dependencies) | [`github.com/sparkray-ai/sparkray-go`](https://pkg.go.dev/github.com/sparkray-ai/sparkray-go) (pkg.go.dev) |
| [sparkray-php](https://github.com/sparkray-ai/sparkray-php) | PHP 8.1+ SDK (zero dependencies) | [`sparkray/sparkray-php`](https://packagist.org/packages/sparkray/sparkray-php) (Packagist) |
| [sparkray-java](https://github.com/sparkray-ai/sparkray-java) | Java / JVM SDK | `ai.sparkray:sparkray-java` |
| [sparkray-cli](https://github.com/sparkray-ai/sparkray-cli) | Command-line client (`batch`, `compare`, `audio transcribe`, `webhooks replay`) | [`@sparkray/cli`](https://www.npmjs.com/package/@sparkray/cli) (npm) |
| [sparkray-mcp](https://github.com/sparkray-ai/sparkray-mcp) | Hosted Remote MCP at [https://mcp.sparkray.ai/mcp](https://mcp.sparkray.ai/mcp) (OAuth 2.1 or `Bearer sk-sr-…`) & local stdio MCP | [`@sparkray/mcp`](https://www.npmjs.com/package/@sparkray/mcp) (npm) |
| [sparkray-skill](https://github.com/sparkray-ai/sparkray-skill) | Agent Skill for Cursor, Claude Code and Codex | [`@sparkray/skill`](https://www.npmjs.com/package/@sparkray/skill) (npm) |
| [comfyui-sparkray](https://github.com/sparkray-ai/comfyui-sparkray) | ComfyUI custom nodes for cloud image, video and audio models | [`comfyui-sparkray`](https://registry.comfy.org/publishers/sparkray) (Comfy Registry) |
| [n8n-nodes-sparkray](https://github.com/sparkray-ai/n8n-nodes-sparkray) | n8n community node with quoted, capped paid runs and billing webhooks | [`@sparkray/n8n-nodes-sparkray`](https://www.npmjs.com/package/@sparkray/n8n-nodes-sparkray) (npm) |

<br>

---

<div align="center">
  <sub><b>SparkRay</b> · <a href="https://sparkray.ai/docs">Docs</a> · <a href="https://status.sparkray.ai">Status</a> · <a href="https://sparkray.ai/contact">Support</a></sub>
</div>
