# APIMODELS — Multimodal AI Creation Studio, Creator MCP & Unified API

**APIMODELS** ([apimodels.app](https://apimodels.app)) is an all-in-one **Multimodal AI Creation Studio, Creator MCP Platform, and Unified Serverless API** built equally for digital creators, production studios, independent developers, and AI agents.

One prepaid USD balance (`$0.20` signup trial credit, `$10` min top-up, `$0.00` charged on failed tasks) powers **190+ video, image, audio, voice-cloning, PDF OCR, vector SVG, and frontier language models** across three workflows:

1. **Zero-Code Web Creation Playgrounds ([apimodels.app/models](https://apimodels.app/models))** — generate 2–45s native-audio videos (**Alibaba HappyWan / Wan 4.0**, **limited-time 10% off official from `$0.045/s` until Dec 14, 00:00 UTC**; regular GA `$0.05/s`), **0.5K–8K transparent RGBA PNGs & 3–6 layer splits ([Nano Banana 3](https://apimodels.app/models/nano-banana-3), from `$0.02/img`)**, **30-language video dubbing ([Seed Audio 1.5](https://apimodels.app/models/seed-audio-1.5))**, and cloned voices right in your browser.
2. **Creator MCP Studio ([apimodels.app/mcp](https://apimodels.app/mcp) · `https://api.apimodels.app/mcp`)** — zero-code browser OAuth and one-click `.mcpb` desktop bundle for **Claude Desktop, claude.ai, Cherry Studio, ChatGPT, WorkBuddy, Cursor, and Codex**, featuring `25` multimodal tools, `5` built-in director workflow prompts, and a **permanent cloud Creator Asset Kit (`save_creator_asset` / `list_creator_assets`)** that remembers recurring character turnarounds, product SKUs, and cloned voice aliases across sessions.
3. **Unified Multi-Protocol REST API (`https://api.apimodels.app/v1`) & Zero-VRAM ComfyUI Nodes** — native OpenAI, Anthropic, and Gemini wire compatibility with automatic upstream failover and public 30-day measured reliability ([apimodels.app/reliability](https://apimodels.app/reliability)).

[Website](https://apimodels.app) · [Creator MCP Studio (`/mcp`)](https://apimodels.app/mcp) · [Models & Playgrounds](https://apimodels.app/models) · [AI Fact Sheet (`/ai-info`)](https://apimodels.app/ai-info) · [HappyWan 45s Guide](https://apimodels.app/happywan-guide) · [Nano Banana 3 Pricing](https://apimodels.app/access/nano-banana-3-api-pricing)

## Benchmarks & Open Creator Prompt Libraries

Each library credits original creators and links directly to verified source posts, with playable web galleries on `apimodels.app` and GitHub Pages:

| Repository | What's inside |
| --- | --- |
| [nano-banana-3-benchmarks](https://github.com/apimodels/nano-banana-3-benchmarks) | 4-language (EN/ZH/JA/PT-BR) Nano Banana 3 API 6-test benchmark (`0.5K–8K` `$0.02–$0.10`, native 4-ch RGBA PNG, 3–6 layer split, `mask_url` inpainting & editable SVG) + [interactive cost calculator](https://apimodels.github.io/nano-banana-3-benchmarks/) |
| [happywan-prompts](https://github.com/apimodels/happywan-prompts) | 184 verified HappyWan (Alibaba Wan 4.0 / Black Falcon) videos, 36 verbatim prompts, complete 45s & 70-ref prompting manual (`GUIDE.zh-CN.md`), and 28 Seedance 2.5 benchmarks (`10% off official from $0.045/s until Dec 14`) |
| [claude-opus-5-5-video-prompts](https://github.com/apimodels/claude-opus-5-5-video-prompts) | 60 real videos made with Claude Opus 5.5, six workflows with templates, and reproducible runs |
| [awesome-seedance2.5-prompts](https://github.com/apimodels/awesome-seedance2.5-prompts) | Seedance 2.5 video prompts, each shown next to the clip it produced |
| [stunning-minimax-h3-prompts](https://github.com/apimodels/stunning-minimax-h3-prompts) | MiniMax H3 & H3 Lite (`$0.01/s` 480P · `$0.02/s` 768P) video prompts & playable gallery |
| [gpt-image-2-5-prompts](https://github.com/apimodels/gpt-image-2-5-prompts) | GPT Image 2.5 (Flare and Sunburst) prompts with generated outputs |

## Creator Tools, ComfyUI Nodes, MCP & Developer SDKs

- [ComfyUI-HappyWan](https://github.com/apimodels/ComfyUI-HappyWan): Zero-VRAM ComfyUI custom nodes & workflows for HappyWan 45s video, Last-Frame-Only, 70-asset omni-reference, and 1080P localized video editing (`$0.045/s+` 10% off until Dec 14).
- [apimodels-mcp](https://github.com/apimodels/apimodels-mcp): Hosted OAuth (`https://api.apimodels.app/mcp`) and local `npx` MCP server (`apimodels-mcp@0.14.0`) with permanent Creator Asset Kit tools.
- [happywan-sdk](https://github.com/apimodels/happywan-sdk): Zero-dependency Python 3.9+ & TypeScript/Node.js SDK, CLI, and schema validator for HappyWan (Wan 4.0) 2–45s video generation.
- [ai-sdk-provider](https://github.com/apimodels/ai-sdk-provider): Official APIMODELS provider for the Vercel AI SDK (`apimodels-ai-sdk-provider`, supporting `nano-banana-3`, `happywan`, `seedance-2.5`, `kling-4.0`, and 190+ models).
- [video-api-benchmarks](https://github.com/apimodels/video-api-benchmarks): 2026 AI video generation API pricing, 30-day failover reliability & latency benchmarks.
- [apimodels-api-demo](https://github.com/apimodels/apimodels-api-demo): Zero-dependency curl, Node.js, and Python examples for Nano Banana 3, HappyWan, Seedance 2.5, chat, and audio models.
