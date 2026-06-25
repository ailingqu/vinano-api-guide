# ViNano AI API Guide — Claude Code Skill

> 🌐 **Official website:** [vinano.ai](https://vinano.ai) · [API Docs](https://vinano.ai/api) · [API Keys](https://vinano.ai/api-keys)

A comprehensive Claude Code skill for building with the [ViNano AI](https://vinano.ai) API. Covers image generation, video generation, authentication, and includes ready-to-use code examples.

## What is this?

This is an [Agent Skill](https://github.com/anthropics/skills) for [Claude Code](https://claude.ai/code) that teaches Claude how to use the ViNano AI API. Once installed, you can ask Claude to help you integrate ViNano AI image and video generation into your projects.

## Install

```bash
# Add as a Claude Code plugin
claude plugin add github:ailingqu/vinano-api-guide
```

Or manually copy `SKILL.md` to your project:

```bash
mkdir -p .claude/skills/vinano-api-guide
cp SKILL.md .claude/skills/vinano-api-guide/
```

## Usage

After installation, use it in Claude Code:

```
/vinano-api-guide How do I generate an image with Python?
/vinano-api-guide Which models support first/last frame video?
/vinano-api-guide Help me set up async image generation in Node.js
```

Or just ask naturally — Claude will automatically activate the skill when relevant:

> "Help me integrate ViNano AI API into my app"

## What's Covered

- **Authentication** — API key setup and subscription requirements
- **Image Generation** — Latest models, sync & async APIs, img2img, aspect ratios, resolutions
- **Video Generation** — Veo 3.1, Seedance 1.0/1.5/2.0 Pro with full parameter reference
- **Code Examples** — Python, Node.js, cURL for every use case
- **Model Reference** — Capabilities, resolutions, durations, and aspect ratios per model
- **Error Handling** — Status codes, rate limits, troubleshooting

## Supported Models

### Image Models

| Model ID | Name | Notes |
|----------|------|-------|
| `gemini-2.5-flash-image-preview` | Nano Banana | Default, fastest |
| `gemini-3.1-pro-image-preview` | Nano Banana 2 | Higher quality |
| `gemini-3-pro-image-preview` | Nano Banana Pro | Highest quality |
| `sora_image` | GPT-Image 2 | OpenAI model |
| `Seedance-5.0` | Seedance 5.0 | Supports 2k/3k output |

### Video Models

| Model | Modes / Versions | Duration |
|-------|------------------|----------|
| `veo3.1` | fast, pro | — |
| `seedance` 1.0-pro | 480p / 720p / 1080p | 5, 8, 12s |
| `seedance` 1.5-pro | first/last frame | 5, 10, 12s |
| `seedance` 2.0-pro | images + videos + audio | 5, 10, 15s |

## Links

- [ViNano AI](https://vinano.ai) — Main website
- [API Documentation](https://vinano.ai/api) — Interactive API docs
- [Plans](https://vinano.ai/pricing) — Subscription plans & API access
- [API Keys](https://vinano.ai/api-keys) — Manage your API keys

## License

MIT
