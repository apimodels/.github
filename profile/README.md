# APIMODELS

APIMODELS ([apimodels.app](https://apimodels.app)) is a reliable, affordable multimodal AI API gateway for indie developers, creators, small studios and the AI agents they run. One API key and OpenAI- and Anthropic-compatible endpoints reach 190+ image, video, audio, OCR, SVG and language models, including **Alibaba HappyWan (Wan 4.0, 2–45s single-pass native audio & 70 refs)**, ByteDance Seedance 2.5, Kuaishou Kling 4.0, Google Veo 3.1, Claude Opus 5.5, Claude Sonnet 5.5, GPT Image 2.6, Seed Audio 1.5 and Nano Banana 2.1. Major models fail over across providers automatically, failed calls are not charged (`$0.00`), and a hosted OAuth MCP server connects it to Claude Code, Cursor and Codex.

[Website](https://apimodels.app) · [Models](https://apimodels.app/models) · [API docs](https://apimodels.app/docs) · [HappyWan 45s Guide](https://apimodels.app/happywan-guide)

```bash
curl https://api.apimodels.app/v1/chat/completions \
  -H "Authorization: Bearer $APIMODELS_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "claude-opus-5-5", "messages": [{"role": "user", "content": "Hello"}]}'
```

## Open prompt libraries

Each library credits the people who wrote the prompts and links to the original posts. The same collections, with the images and videos playing inline, are on apimodels.app.

| Repository | What's inside |
| --- | --- |
| [happywan-prompts](https://github.com/apimodels/happywan-prompts) | 184 verified HappyWan (Alibaba Wan 4.0 / Black Falcon) videos, 36 verbatim prompts, complete official 45s & 70-ref prompting manual (`GUIDE.zh-CN.md`), and 28 Seedance 2.5 benchmarks |
| [claude-opus-5-5-video-prompts](https://github.com/apimodels/claude-opus-5-5-video-prompts) | 60 real videos made with Claude Opus 5.5, six workflows with templates, and our own reproducible run |
| [awesome-seedance2.5-prompts](https://github.com/apimodels/awesome-seedance2.5-prompts) | Seedance 2.5 video prompts, each shown next to the clip it produced |
| [stunning-minimax-h3-prompts](https://github.com/apimodels/stunning-minimax-h3-prompts) | MiniMax H3 (Hailuo 3) video prompts, each with a clip you can watch |
| [gpt-image-2-prompts](https://github.com/apimodels/gpt-image-2-prompts) | Bilingual GPT Image 2 prompts with the images they generated, as CSV and JSON |
| [gpt-image-2-5-prompts](https://github.com/apimodels/gpt-image-2-5-prompts) | GPT Image 2.5 (Flare and Sunburst) prompts, each with the image it produced |

## Use it from code, ComfyUI and agents

- [happywan-sdk](https://github.com/apimodels/happywan-sdk): Zero-dependency Python 3.9+ & TypeScript/Node.js SDK, CLI and schema validator for HappyWan (Wan 4.0) 2–45s video generation.
- [ComfyUI-HappyWan](https://github.com/apimodels/ComfyUI-HappyWan): Zero-VRAM ComfyUI custom nodes & workflows for HappyWan 45s video, Last-Frame-Only, 70-asset omni-reference and 1080P localized video editing.
- [apimodels-mcp](https://github.com/apimodels/apimodels-mcp): Hosted OAuth (`https://api.apimodels.app/mcp`) and local `npx` MCP server (npm `apimodels-mcp`), listed in the official MCP Registry.
- [ai-sdk-provider](https://github.com/apimodels/ai-sdk-provider): Official APIMODELS provider for the Vercel AI SDK (`apimodels-ai-sdk-provider`).
- [video-api-benchmarks](https://github.com/apimodels/video-api-benchmarks): 2026 AI video generation API pricing, reliability & latency benchmarks.
- [apimodels-api-demo](https://github.com/apimodels/apimodels-api-demo): curl, Node.js and Python examples for image, video, chat and audio models.
- [apimodels-apidocs](https://github.com/apimodels/apimodels-apidocs): base URL per SDK and the native endpoints.
- [apimodels-skill](https://github.com/stimQQ/apimodels-skill): Agent Skills for Claude Code and other coding agents.
