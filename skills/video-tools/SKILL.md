---
name: video-tools
description: Toolchain playbook for making videos with HyperFrames (HTML→MP4) — CLI commands, preview start/stop, check/snapshot loop, render, HeyGen music/SFX, ffmpeg recipes (redaction, crop, WhatsApp export), portrait sibling project, generator scripts, and workflow gotchas. Use whenever the user asks to make, edit, preview, render or export a video, launch video, motion graphic or promo. Covers tools only; story, style and content come from the user's prompt.
---

# Video tools (HyperFrames workflow)

Scope: **how to drive the tools**. Story, style, pacing, copy and look always come from the user's prompt; do not import them from here or from previous videos.

The companion HyperFrames skills are bundled alongside this skill (`/hyperframes`, `/hyperframes-cli`, `/hyperframes-registry`, `/media-use`, `/reverse-any-video`, `/style-sampling`). Load `/hyperframes` for the composition contract. This skill adds practical CLI workflows, verification loops, and ffmpeg recipes.

## 1. Required tools

| Tool | Use | Notes |
|---|---|---|
| `npx -y hyperframes@<ver>` | scaffold, preview, check, snapshot, render, audio analysis, media | Pin one exact version per project (e.g. `0.9.37`) in `package.json` scripts. |
| `heygen` CLI (optional) | Music/SFX catalog behind `media-use resolve --provider heygen` | Needs `npx hyperframes auth login` (user runs it). Check: `npx hyperframes auth status`. |
| `ffmpeg` / `ffprobe` | Image edits, redaction, crop, scaling, WhatsApp export | Prefer `ffmpeg` filters so workflows stay portable without ImageMagick or Python PIL. |
| `python3` | Small generator scripts (string templating), JSON parsing | Stdlib only. |

Prefix HyperFrames calls with `HYPERFRAMES_NO_TELEMETRY=1 DO_NOT_TRACK=1` to disable telemetry, and skip the usage beacon (`hyperframes events`).

## 2. Project setup

```bash
cd <projects-dir> && HYPERFRAMES_NO_TELEMETRY=1 DO_NOT_TRACK=1 npx -y hyperframes@0.9.37 init <name>
```
- Root: `index.html`. Scenes: `compositions/<id>.html` as `<template>`. The host id, `data-composition-id` and `window.__timelines["<id>"]` key must be identical.
- Timed elements: `class="clip"` + `data-start` + `data-duration`. Each scene builds one paused GSAP timeline.
- Use `fromTo` (never `from`). Put initial hidden states in CSS. When an element starts hidden, the `fromTo` destination **must state `opacity: 1`**, or `check` fails with `gsap_cold_seek_hidden_fromto_missing_reveal`.
- Every `<audio>` needs an `id` and a `data-duration`. With `data-playback-rate` > 1, divide the duration by the rate.
- Assets go in `assets/...` (screens, audio, fonts). Paths are relative: `assets/...`.
- Keep `SPEC.md` / `REVIEW.md` in the project for decisions and deliberately ignored warnings.

### Second aspect ratio (e.g. portrait next to landscape)
`check` and `snapshot` only read `index.html`, so make a **sibling project** (`<name>-portrait/`):
- Copy `index.html`, `compositions/`, `package.json`, `hyperframes.json` and `meta.json`.
- Symlink the assets: `ln -s ../<name>/assets assets`.
- Set `data-width`/`data-height` on **every** scene root as well as the index. A stale 1920×1080 on one scene renders it half-filled.
- The user may edit the sibling in Studio, which adds `data-hf-id` attributes and can remove or hide elements. Preserve those edits; patch only what you change.

### Repeated or two-variant markup → generator script
When the same scene must exist in both projects, or holds many similar blocks (forms, tables, cards), write `tools/build_<scene>.py`. It should emit the scene HTML for both projects from one source, using per-target coordinates. Edit the script, run it, then `check` and `snapshot`. Never hand-edit the generated files.

## 3. Preview (Studio)

Start one preview per project, each on its own port:
```bash
cd <project> && HYPERFRAMES_NO_TELEMETRY=1 DO_NOT_TRACK=1 npx -y hyperframes@0.9.37 preview --port 3002
```
- The command backgrounds itself and exits; it prints `Studio http://localhost:<port>/#project/<name>` and a log path. `--background` and `--status` also exist.
- Stop: `npx hyperframes preview "<abs project path>" --stop`. Fallback: `lsof -ti :3002 :3003 | xargs kill`.
- Studio reloads automatically on file changes.

## 4. Verify loop (after every edit)

```bash
npx -y hyperframes@0.9.37 check 2>&1 | grep -E "error\(s\)|✗|⚠"
npx -y hyperframes@0.9.37 snapshot --at 1.5,4.6,7.3 >/dev/null 2>&1
ls -td <project>/.hyperframes/artifacts/snapshots/*/ | head -1   # PNGs: frame-NN-at-<t>s.png
```
- `check --json` prints several JSON documents, so do not pipe it into `json.load`. Grep the text output instead.
- **Read the snapshot PNGs** at the edited moments before reporting. A passing check is not a visual check.
- Warnings that are usually fine to keep (note them in REVIEW.md):
  - `line_unread` on texture or handwriting, or on clip-path wipes;
  - `contrast` measured mid-fade;
  - `text_below_floor` on small printed texture. Mark such texture with `data-layout-ignore`.

## 5. Audio (music + SFX)

```bash
npx -y hyperframes@0.9.37 media-use resolve --type bgm --intent "<mood, instruments, bpm, no vocals>" --provider heygen --project . --json
npx -y hyperframes@0.9.37 media-use resolve --type sfx --intent "<sound>" --project . --json
npx -y hyperframes@0.9.37 audio .media/audio/bgm/<file>.wav --json   # peaks/energy over time
npx -y hyperframes@0.9.37 beats .media/audio/bgm/<file>.wav --json   # beat grid
```
- `--analyze` is not valid for bgm. Catalog tracks are at most about 31 s, so plan the film length around the track.
- Sync a musical hit to a visual cut: `bgm data-start = cut_time − hit_offset_in_file`.
- Place SFX so their peak lands about one frame after the visual: `data-start = event − peak_offset`. Get the peak offset from `audio --json`.
- When scene timings change, move the matching SFX `data-start` values in **both** projects' `index.html`.

## 6. Screenshots & images (ffmpeg)

- If pasted images land in an unreadable temp path, ask the user to save the file (e.g. to `<project>/assets/screens/<name>.png`) and share the path.
- Probe the size: `ffprobe -v error -show_entries stream=width,height -of csv=p=0 in.png`.
- Find coordinates on a 3× gridded copy:
  `ffmpeg -i in.png -vf "scale=iw*3:ih*3:flags=neighbor,drawgrid=w=30:h=30:t=1:c=red@0.5" grid.png`
- Crop a phone frame and upscale to the device screen size (e.g. 2× of 420×888):
  `ffmpeg -i in.png -vf "crop=W:H:X:Y,scale=840:1776:flags=lanczos" out.png`
- Redact sensitive info (names, IDs, emails): crop the region, blur it, overlay it back. The boxblur chroma radius must be smaller than half the crop height (`boxblur=8:3:4:3` for small boxes):
  `ffmpeg -i in.png -filter_complex "[0]split[a][b];[b]crop=w:h:x:y,boxblur=8:3:4:3[n];[a][n]overlay=x:y" out-redacted.png`
  Move unredacted originals outside the project (e.g. `../<name>-originals/`).
- Replace text in a screenshot: blur the old text with ffmpeg, then overlay crisp HTML text at the measured coordinates. Sample the background colour so the patch matches:
  `ffmpeg -i img.png -vf "crop=1:1:X:Y,format=rgb24" -f rawvideo - | xxd -p`
- Verify the placement by drawing guide boxes with `drawbox` on a scaled copy and reading it.

## 7. Render & export

```bash
npx -y hyperframes@0.9.37 render --fps 30 --quality delivery -o renders/<name>.mp4
```
WhatsApp recompresses anything sent as a video. Export at 30 fps, and tell the user to send it **as a Document** for full quality:
```bash
ffmpeg -i in.mp4 -vf "fps=30" -c:v libx264 -profile:v high -preset slow -crf 18 -maxrate 8M -bufsize 16M \
  -pix_fmt yuv420p -c:a aac -b:a 128k -ar 44100 -movflags +faststart out-WA.mp4
```
For a smaller file, add `scale=-2:720` (landscape) or `scale=720:-2` (portrait) to `-vf`.

## 8. Shell & git gotchas

- **zsh**: `$VAR[...]` is treated as array subscripting and `$1:x` as a modifier. Use `${1}` and quote variables carefully.
- Shell `cd` resets between tool calls, so chain `cd <dir> && ...` inside the same command.
- Keep raw/unredacted media and rendered exports out of git; only commit or push video projects if the user explicitly asks.

## 9. Hand-off message

Report to the user:
- the preview URLs;
- what changed, with timestamps;
- the `check` result (errors and warnings);
- which snapshots you looked at;
- known trade-offs (e.g. low-resolution source images, timing constraints from the music);
- the render command, if they want to export themselves.
