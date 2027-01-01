## loopling

**Video models make shots. loopling 1.1 makes the film.**
One API key for both: the finished film from your script or a brief, or any video model below by the second.

[Get a key](https://loopling.ai/developers/keys) · [Docs](https://loopling.ai/developers/docs) · [Prices](https://loopling.ai/developers/pricing) · [Models as JSON](https://loopling.ai/v1/models) · [llms.txt](https://loopling.ai/llms.txt)

### loopling 1.1: your script or a brief in, the finished film back

<a href="https://loopling.ai/loopling-1.1"><img src="https://raw.githubusercontent.com/loopling-ai/ai-film-generator-api/main/assets/crossing.webp" width="720" alt="Crossing, a 5-minute animated short film made with loopling 1.1"></a>

**Crossing** · 5:16 · 18 scenes · no lines of dialogue.

One API call writes the script and makes every shot, the voiceover, the music and the edit: 15 seconds to 40 minutes, $0.30 a second at 720p, $0.45 at 1080p.

**From your agent:** `npx skills add loopling-ai/script-to-film`, then *Make a film from my-script.fountain, 90 seconds, vertical.* [Script to film](https://github.com/loopling-ai/script-to-film) works in Claude Code, Codex and Cursor, and from your terminal. With no key: add [loopling's MCP server](https://github.com/loopling-ai/video-generation-mcp), sign in, and paste your script in the chat.

**From your code:**

```bash
curl https://loopling.ai/v1/films \
  -H "Authorization: Bearer $LOOPLING_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"brief": "Your wish, in your own words.", "seconds": 90, "aspect_ratio": "16:9"}'
```

[Watch the films](https://loopling.ai/loopling-1.1) · [Code and examples](https://github.com/loopling-ai/ai-film-generator-api) · [Full guide](https://loopling.ai/developers/docs/films)

**[AI Short Drama Maker](https://github.com/loopling-ai/ai-short-drama-maker).** A series from one file: read each episode's script, say yes, get the finished vertical video, with the same characters in every one.

### Video models, per second

<!-- prices:start table models=all -->
| Model | `model` | 480p | 720p | 1080p | 2K | 4K | Length |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- |
| Wan 3.0 | `wan-3.0` | – | $0.0770 | $0.1540 | – | – | 4–15 s |
| MAGI-2.5 | `magi-2.5` | – | – | $0.0770 | – | – | 4–30 s |
| PixVerse V7 | `pixverse-v7` | $0.0270 | $0.0540 | $0.1080 | $0.2025 | – | 4–60 s |
| Gemini Omni 1.2 Flash | `omni-1.2-flash` | – | $0.0535 | $0.0802 | – | $0.1605 | 3–15 s |
| Seedance 2.6 | `seedance-2.6` | – | $0.1690 | $0.4790 | – | $0.7783 | 4–30 s |
| Seedance 2.6 Flash | `seedance-2.6-flash` | $0.0384 | $0.0781 | $0.1571 | – | – | 4–30 s |
| Muse Video 2 | `muse-video-2` | – | $0.0616 | – | – | – | 4–30 s |
| Kling 4.5 | `kling-4.5` | $0.0295 | – | $0.1398 | – | – | 3–45 s |
| Kling 4.0 | `kling-4.0` | – | $0.0905 | $0.1355 | – | – | 4–30 s |
| Seedance 2.0 Mini | `seedance-2.0-mini` | $0.0270 | $0.0582 | – | – | – | 4–15 s |
| HappyWan | `happywan` | $0.0385 | $0.0770 | $0.1540 | – | – | 2–45 s |
| MAGI-2 | `magi-2` | – | – | $0.0616 | – | – | 4–30 s |
| Seedance 2.5 Flash | `seedance-2.5-flash` | $0.0517 | $0.1164 | – | – | – | 4–30 s |
| Seedance 2.5 | `seedance-2.5` | $0.0775 | $0.1745 | $0.4150 | – | $0.7035 | 4–30 s |
| Seedance 2.0 | `seedance-2.0` | $0.0541 | $0.1164 | $0.2881 | – | $0.5980 | 4–15 s |
| Seedance 2.0 Fast | `seedance-2.0-fast` | $0.0375 | $0.0810 | – | – | – | 4–15 s |

US dollars per second of video, audio included. From [`/v1/models`](https://loopling.ai/v1/models), read on January 1, 2027.
<!-- prices:end -->

Billed per delivered second, rounded up to the cent once per clip. A failed generation costs nothing. Credit never expires.

### One clip

**From your agent:** the [video and image generation MCP server](https://github.com/loopling-ai/video-generation-mcp) for Claude, Claude Code, Codex, Cursor and Gemini CLI. Sign in with your browser, no API key.

**From your code:**

```bash
curl https://loopling.ai/v1/video/generations \
  -H "Authorization: Bearer $LOOPLING_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "seedance-2.5",
    "prompt": "A paper lantern drifting over a night harbour, slow dolly in",
    "aspect_ratio": "16:9",
    "resolution": "1080p",
    "duration": 5
  }'
```

The answer is `202` with a `vgen_…` id. Poll `GET /v1/video/generations/{id}` until it reads `succeeded`, then download the MP4. A key needs one completed top-up: [Quickstart](https://loopling.ai/developers/docs/quickstart).

Keep the code you have. Code for the Sora API, OpenRouter, Replicate, fal or the Seedance API runs here with its address and key changed, and from Sora the model too: [openai-compatible-video-api](https://github.com/loopling-ai/openai-compatible-video-api).

### Repositories

| Repository | What it is |
| --- | --- |
| [ai-film-generator-api](https://github.com/loopling-ai/ai-film-generator-api) | loopling 1.1: your script or a brief in, the finished film back |
| [script-to-film](https://github.com/loopling-ai/script-to-film) | A script file in, the finished film out: a skill for your agent, and a command for your terminal |
| [ai-short-drama-maker](https://github.com/loopling-ai/ai-short-drama-maker) | A vertical series from one file, with the same characters in every episode |
| [video-generation-mcp](https://github.com/loopling-ai/video-generation-mcp) | Clips, images and whole films from Claude, Claude Code, Codex, Cursor or Gemini CLI, with no API key |
| [seedance-2.6-api](https://github.com/loopling-ai/seedance-2.6-api) | Seedance 2.6 and 2.6 Flash: text, frames or references to video, up to 4K, extend and edit |
| [seedance-3.0-api](https://github.com/loopling-ai/seedance-3.0-api) | Seedance 3.0: what is known, and the request that will call it. Not out yet |
| [seedance-api](https://github.com/loopling-ai/seedance-api) | Every Seedance model from 2.0 to 2.6 on one key: which to pick, and the price per second of each |
| [seedance-2.5-api](https://github.com/loopling-ai/seedance-2.5-api) | Seedance 2.5 and 2.5 Flash: text, frames or references to video, up to 30 s and 4K |
| [seedance-2.0-api](https://github.com/loopling-ai/seedance-2.0-api) | Seedance 2.0, 2.0 Fast and 2.0 Mini, the lowest price per second of the family: up to 15 s, and 4K on 2.0 |
| [wan-3.0-api](https://github.com/loopling-ai/wan-3.0-api) | Wan 3.0: up to 15 s at 720p or 1080p, from text, a first frame, a first and a last, or up to 20 references |
| [happywan-api](https://github.com/loopling-ai/happywan-api) | HappyWan: up to 45 s, 70 references, edit in words |
| [magi-2-api](https://github.com/loopling-ai/magi-2-api) | MAGI-2.5 and MAGI-2: 1080p with sound, from text or up to 70 references |
| [kling-4.5-api](https://github.com/loopling-ai/kling-4.5-api) | Kling 4.5: one take up to 45 s with sound, from text or frames |
| [kling-4.0-api](https://github.com/loopling-ai/kling-4.0-api) | Kling 4.0: up to 30 s at 720p or 1080p, from text, frames or up to 15 references |
| [muse-video-2-api](https://github.com/loopling-ai/muse-video-2-api) | Muse Video 2: from text, a first frame or up to 20 reference images, with sound |
| [pixverse-v7-api](https://github.com/loopling-ai/pixverse-v7-api) | PixVerse V7: up to 60 s and 2K, from text, a first frame or up to 40 references |
| [openai-compatible-video-api](https://github.com/loopling-ai/openai-compatible-video-api) | Keep code written for the Sora API, OpenRouter, Replicate or fal: change the address and the key |
| [comfyui-loopling-video](https://github.com/loopling-ai/comfyui-loopling-video) | ComfyUI nodes for every video model above |
| [nano-banana-3-api](https://github.com/loopling-ai/nano-banana-3-api) | Nano Banana 3: Google's image model, from a prompt or up to 14 images, one image at 1K, 2K or 4K |
| [seedream-api](https://github.com/loopling-ai/seedream-api) | Seedream 5.5, 5.0 Pro and 5.0 Flash: ByteDance's image models, from a prompt or up to 10 images, up to 3840 × 2160 |
| [ace-music-api](https://github.com/loopling-ai/ace-music-api) | ACE Music v1 and v1.1 Preview: two songs an order from a style and your lyrics, v1.1 from a score of your own too, as MP3, WAV and MIDI |
| [loopling-plugins](https://github.com/loopling-ai/loopling-plugins) | loopling inside other apps: Hermes Agent, OhMyGame, and any app that takes a remote MCP server |

Each model repository has the price per second, per image or per song, what the model takes, and a quickstart in curl, Python and Node.

loopling is an independent API provider, not affiliated with the models' makers.
