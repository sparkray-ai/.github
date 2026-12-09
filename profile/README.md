<div align="center">

# SparkRay

### Unified Multimodal AI API for Video, Image, Audio & Text Generation

**100+ production model families · Transparent USD per-request billing · One API contract**

[**Get an API Key**](https://sparkray.ai) &nbsp;·&nbsp; [Models](https://sparkray.ai/models) &nbsp;·&nbsp; [Documentation](https://sparkray.ai/docs) &nbsp;·&nbsp; [Status](https://status.sparkray.ai) &nbsp;·&nbsp; [Remote MCP](https://mcp.sparkray.ai)

<sub>[中文快速入口](#-中文简介)</sub>

</div>

<br>

Modern generative AI spans dozens of specialized providers — each with its own authentication scheme, polling semantics, file-upload protocol, and credit table. **SparkRay** places a single, reliable developer gateway in front of leading video, image, audio, and language models so switching models is a string change, not an integration rewrite.

<br>

## Architecture Overview

```text
Your App / Agent / Workflow (SDK · CLI · MCP · ComfyUI · n8n)
                      │
                      ▼  HTTPS + Bearer sk-sr-...
           ┌──────────────────────┐
           │   api.sparkray.ai    │  Unified Auth · USD Quotes · Idempotency
           └──────────┬───────────┘
                      │
        ┌─────────────┴─────────────┐
        ▼                           ▼
 Asynchronous Media Queue     Synchronous LLM Gateway
  • Video · Image · Audio      • OpenAI /v1/chat/completions
  • 202 Accepted + taskId      • Anthropic /v1/messages
  • Signed Webhooks (HMAC)     • Gemini generateContent
        │
        ▼
  files.sparkray.ai  (Signed, time-bounded delivery URLs)
```

- **Transparent USD pricing, never opaque credits** — Query the exact USD estimate before execution; SparkRay holds only the quoted amount and settles actual usage. Failed tasks release the hold automatically at `$0.00`.
- **One consistent contract** — Media generation follows one durable async lifecycle (`createTask` → `202` → poll or signed `X-SparkRay-Signature` webhook). Text models speak OpenAI, Anthropic, and Gemini wire formats out of the box.
- **Built for reliability & governance** — Per-key USD spend caps, `Idempotency-Key` safety, per-request retention overrides (`X-SparkRay-Retention`), and instant output deletion (`DELETE /v1/tasks/{taskId}/content`).

<br>

## Capabilities

| Modality | Workflows & Highlights |
|:--|:--|
| **Video** | Text-to-video, image-to-video, first/last-frame control, video editing, upscaling, lip-sync & talking avatars<br><sub>Seedance 2.5 · Kling 3.0 · MiniMax H3 · Wan 3.0 · LTX 2.5 · Vidu Q3 · Veo</sub> |
| **Image** | High-resolution text-to-image, multi-reference editing, inpainting, LoRA inference & upscaling<br><sub>GPT Image 2.5 · Nano Banana Pro · Seedream 5.0 Pro · Qwen Image 3.0 · FLUX.1 Dev · Z-Image</sub> |
| **Text & Reasoning** | Streaming chat, tool calling, structured outputs, and multimodal vision/audio inputs<br><sub>Claude · GPT · Gemini · DeepSeek · Kimi · Qwen · GLM</sub> |
| **Audio** | Multi-speaker text-to-speech, music generation, sound effects & transcription<br><sub>Gemini TTS · Suno · MiniMax Music · MiniMax Speech · Seed Speech</sub> |

<div align="right"><a href="https://sparkray.ai/models"><b>Explore the full model catalog »</b></a></div>

<br>

## Quickstart

```bash
curl https://api.sparkray.ai/api/v1/jobs/createTask \
  -H "Authorization: Bearer $SPARKRAY_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
        "model": "bytedance/seedance-2.5/text-to-video",
        "input": { "prompt": "A ceramic lantern glowing gently in morning mountain mist" }
      }'
```

A `202 Accepted` response returns a `taskId`. Poll `GET /api/v1/jobs/recordInfo?taskId=...` until terminal status, or provide `callBackUrl` to receive an HMAC-SHA256 signed webhook.

<br>

## Official SDKs

| Language | Package | Repository |
|:--|:--|:--|
| **TypeScript / JS** | `npm install @sparkray/sdk` | [sparkray-sdk](https://github.com/sparkray-ai/sparkray-sdk) |
| **Python** | `pip install sparkray` | [sparkray-python](https://github.com/sparkray-ai/sparkray-python) |
| **Go** | `go get github.com/sparkray-ai/sparkray-go` | [sparkray-go](https://github.com/sparkray-ai/sparkray-go) |
| **Java** | Maven `ai.sparkray:sparkray-java` | [sparkray-java](https://github.com/sparkray-ai/sparkray-java) |
| **PHP** | `composer require sparkray/sparkray-php` | [sparkray-php](https://github.com/sparkray-ai/sparkray-php) |

## Developer Tools & Integrations

| Integration | Quick Start | Repository |
|:--|:--|:--|
| **CLI** | `npx @sparkray/cli status` | [sparkray-cli](https://github.com/sparkray-ai/sparkray-cli) |
| **MCP Server** | Local stdio (`npx @sparkray/mcp`) or hosted `https://mcp.sparkray.ai/mcp` | [sparkray-mcp](https://github.com/sparkray-ai/sparkray-mcp) |
| **Agent Skill** | `npx skills add sparkray-ai/sparkray-skill` | [sparkray-skill](https://github.com/sparkray-ai/sparkray-skill) |
| **ComfyUI Nodes** | `git clone https://github.com/sparkray-ai/comfyui-sparkray` | [comfyui-sparkray](https://github.com/sparkray-ai/comfyui-sparkray) |
| **n8n Community Node** | `@sparkray/n8n-nodes-sparkray` | [n8n-nodes-sparkray](https://github.com/sparkray-ai/n8n-nodes-sparkray) |

<br>

## 中文简介

**SparkRay** 是面向开发者与创意团队的一站式多模态 AI 模型 API 平台，一个接口即可调用全球主流视频、图像、音频与大语言模型：

- **统一接口与 USD 透明计价**：无复杂积分换算，调用前即可获取精确美元报价，失败任务自动全额释放预扣。
- **开箱即用的工具生态**：提供 TypeScript / Python / Go / Java / PHP 官方 SDK、CLI、本地与托管 MCP（`https://mcp.sparkray.ai`）、Agent Skill、ComfyUI 节点及 n8n 节点。
- **快速链接**：[官网与控制台](https://sparkray.ai) · [开发文档](https://sparkray.ai/docs) · [模型目录](https://sparkray.ai/models) · [服务状态](https://status.sparkray.ai)

<br>

---

<div align="center">
  <sub>Operated by <b>Sonovista Technology Limited</b> · <a href="https://sparkray.ai/docs">Docs</a> · <a href="https://status.sparkray.ai">Status</a> · <a href="https://sparkray.ai/contact">Support</a></sub>
</div>
