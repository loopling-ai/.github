## loopling

Video models by API, billed by the second. One key, one endpoint, every model below.
And [Studio 1](https://loopling.ai/studio-1), which takes one brief and returns the finished film.

[Get a key](https://loopling.ai/developers/keys) · [Docs](https://loopling.ai/developers/docs) · [Prices](https://loopling.ai/developers/pricing) · [Models as JSON](https://loopling.ai/v1/models) · [llms.txt](https://loopling.ai/llms.txt)

### Every model, per second

<!-- prices:start table models=all -->
| Model | `model` | 480p | 720p | 1080p | 4K | Length |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| Seedance 2.5 | `seedance-2.5` | $0.0791 | $0.1779 | $0.4378 | $0.7035 | 4–30 s |
| Seedance 2.5 Flash | `seedance-2.5-flash` | $0.0517 | $0.1164 | – | – | 4–30 s |
| Seedance 2.0 | `seedance-2.0` | $0.0541 | $0.1164 | $0.2881 | – | 4–15 s |
| Seedance 2.0 Fast | `seedance-2.0-fast` | $0.0433 | $0.0931 | – | – | 4–15 s |
| Seedance 2.0 Mini | `seedance-2.0-mini` | $0.0270 | $0.0582 | – | – | 4–15 s |
| MAGI-2 | `magi-2` | – | – | $0.0616 | – | 4–30 s |
| HappyWan | `happywan` | $0.0385 | $0.0770 | $0.1540 | – | 2–45 s |
| Kling 4.5 | `kling-4.5` | $0.0377 | – | $0.1516 | – | 3–45 s |

US dollars per second of video, pay as you go, audio included. From [`/v1/models`](https://loopling.ai/v1/models), read on December 16, 2026.
<!-- prices:end -->

Billed per delivered second, rounded up to the cent once per clip. A failed generation costs nothing. Credit never expires.

### One call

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

### Repositories

| Repository | What it is |
| --- | --- |
| [seedance-2.5-api](https://github.com/loopling-ai/seedance-2.5-api) | Seedance 2.5, 2.5 Flash and 2.0 by API: curl, Python and Node |
| [kling-4.5-api](https://github.com/loopling-ai/kling-4.5-api) | Kling 4.5: one take up to 45 s, from text or frames |
| [magi-2-api](https://github.com/loopling-ai/magi-2-api) | MAGI-2: 1080p with sound, from text or references |
| [happywan-api](https://github.com/loopling-ai/happywan-api) | HappyWan: up to 45 s, 70 references, edit in words |
| [ai-film-generator-api](https://github.com/loopling-ai/ai-film-generator-api) | Studio 1: one brief in, the finished film back |
| [comfyui-loopling-video](https://github.com/loopling-ai/comfyui-loopling-video) | ComfyUI nodes for Seedance, HappyWan and MAGI-2 |

loopling is an independent API provider, not affiliated with the models' makers.
