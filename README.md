# Video Skills (HyperFrames Plugin for Antigravity)

Antigravity plugin bundling the HyperFrames video creation workflow and companion skills for building, previewing, checking, and rendering HTML-to-MP4 videos.

## Included Skills

- `/video-tools` — Practical HyperFrames CLI workflow, preview/check/snapshot loop, audio sync, `ffmpeg` image & WhatsApp export recipes.
- `/hyperframes` — Core HyperFrames HTML-to-video render contract and animation workflow.
- `/hyperframes-cli` — CLI reference for scaffolding, preview, checks, timelines, and rendering.
- `/hyperframes-registry` — Ready-made HyperFrames blocks and components catalog.
- `/media-use` — Sourcing, generating, grading, and mixing music, SFX, images, and voiceover.
- `/reverse-any-video` — Rebuilding a reference video frame by frame as an editable HyperFrames project.
- `/style-sampling` — Producing a new episode in a reference explainer video style.

## Installation (Antigravity CLI)

### From GitHub
```bash
agy plugin install https://github.com/<owner>/<repo>
```

### From a Local Directory
```bash
git clone https://github.com/<owner>/<repo>.git
agy plugin install ./video-skills
```

### Verify Installation
```bash
agy plugin list
```

After installation, start a new `agy` session and invoke any skill with `/video-tools`, `/hyperframes`, etc.

## Prerequisites

Skills provide workflows and instructions; your machine still needs the underlying tools to render videos:

- **Node.js / `npx`** (for running `hyperframes`)
- **`ffmpeg` & `ffprobe`** (for image processing, redaction, and WhatsApp export)
- **`python3`** (optional, for scene generator scripts)
- **HeyGen CLI + HyperFrames Auth** (optional, for HeyGen music/SFX catalog: run `npx hyperframes auth login`)
