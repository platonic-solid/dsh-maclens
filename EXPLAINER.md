# What is this? — dsh-maclens

**In one sentence:** it gives DeepSeek Harness **eyes** — Apple's own
on-device Vision framework, turned into five local tools so the assistant can
read text out of pictures, recognise what an image is, find faces and parse a
document page — all offline, with no API key.

## The idea, in everyday terms

Your Mac can already find text in a photo (Live Text), recognise what's in a
photo (Photos search), and spot faces. Apple gives developers a toolkit called
**Vision** to do exactly that, using the chip's Neural Engine.

This plugin bridges that toolkit into DeepSeek Harness as five tools the model
can call. The model itself only sees text, so before this it couldn't "look" at
a screenshot at all; now it can ask one of these tools and get back a compact
JSON description.

![Apple Vision, bridged into DeepSeek Harness](docs/diagram-pipeline.svg)

## The five tools

| Tool | In plain words |
| --- | --- |
| `maclens_ocr` | "Read all the text in this image" — every line, with confidence and a box |
| `maclens_classify` | "What kind of image is this?" — top categories (document, chart, photo, …) with confidence |
| `maclens_faces` | "Are there people in this image?" — face boxes and a count |
| `maclens_document` | "Parse this page" — text plus left/right column layout |
| `maclens_describe` | "Give me everything at once" — text + labels + faces + layout |

All five take an absolute local image path; OCR-family tools also accept
`languages` (default `zh-Hans,en-US`), `maxLines`, and `slice` (for tall
screenshots — they get split into overlapping strips so small text survives).

## What it looks like when it runs

![maclens CLI classify and OCR output](docs/screenshot-ocr.png)

*(Real output from `bin/maclens classify` and `bin/maclens ocr` on a screenshot
from the KATLab project.)*

## Why you'd choose this instead of a vision-language model

- **Private:** every pixel stays on your Mac — no network, no upload, no telemetry.
- **Fast and free:** sub-second OCR on typical screenshots, on the Neural Engine.
- **Deterministic:** you get exact text, exact boxes, exact labels — not prose.
- **Languages:** zh-Hans + 30+ recognition languages out of the box.

**What it is not:** a VLM. Vision transcribes, classifies and detects — it
does **not** narrate "what this image is about". For open-ended understanding,
pair it with a vision-language model. For fast, private, exact OCR/detection,
use maclens.

## Install

```sh
# from npm — includes the prebuilt binary, no build step:
dsh plugin --profile desktop add dsh-maclens

# from a git checkout — build the Swift bridge first:
cd dsh-maclens && bash scripts/build.sh
dsh plugin --profile desktop add ./dsh-maclens
```

Then restart DSH and just ask the model: *"OCR this screenshot: /path/shot.png"*.

Raw CLI (useful outside dsh):

```sh
bin/maclens ocr --image /path/img.png
bin/maclens classify --image /path/img.png --top 3
bin/maclens faces --image /path/img.png
bin/maclens document --image /path/img.png --slice
bin/maclens describe --image /path/img.png --slice --top 2
```

## Limits, honestly

- **CV toolkit only** — no captioning, no reasoning about the image.
- **macOS only** (Vision is an Apple framework); needs macOS 14+ with Xcode
  Command Line Tools for building from source.
- The plugin requires an **absolute** local image path.
- OCR output is JSON (`lines[]` with normalized `bbox`, origin top-left);
  failures are `{"error": "..."}` with exit code 1 (runtime) or 2 (usage).
- The Swift CLI is spawned per call — no daemon, no ports.

For the precise agent-facing contract see [`AGENTS.md`](AGENTS.md); for the
human README see [`README.md`](README.md).
