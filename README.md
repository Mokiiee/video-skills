# Video Skills (HyperFrames Plugin for Antigravity)

An Antigravity plugin bundling the HyperFrames HTML-to-MP4 video creation workflow and companion skills for building, previewing, checking, and rendering videos, motion graphics, and promos.

## Included Skills

| Skill | Purpose |
| --- | --- |
| `/video-tools` | Practical HyperFrames CLI workflow, preview/check/snapshot loop, audio sync, `ffmpeg` image & WhatsApp export recipes |
| `/hyperframes` | Core HyperFrames HTML-to-video render contract and animation workflow |
| `/hyperframes-cli` | CLI reference for scaffolding, preview, checks, timelines, and rendering |
| `/hyperframes-registry` | Ready-made HyperFrames blocks and components catalog |
| `/media-use` | Sourcing, generating, grading, and mixing music, SFX, images, and voiceover |
| `/reverse-any-video` | Rebuilding a reference video frame by frame as an editable HyperFrames project |
| `/style-sampling` | Producing a new episode in a reference explainer video style |

---

## Installation (Antigravity CLI)

Make sure [Antigravity CLI (`agy`)](https://antigravity.google) is already installed and signed in (`agy login`).

### Quick Install (macOS & Windows)

Run this single command in your terminal (macOS Terminal / zsh or Windows PowerShell):

```bash
agy plugin install https://github.com/Mokiiee/video-skills
```

Verify the plugin is installed and enabled:

```bash
agy plugin list
```

You should see `video-skills (enabled, 1.0.0)` with `7 skills`.

---

### Full Setup — macOS

1. **Install prerequisites** (via [Homebrew](https://brew.sh)):

   ```bash
   brew install node ffmpeg
   ```

   *(macOS already includes `python3` via Xcode Command Line Tools if you need scene generator scripts.)*

2. **Install the plugin:**

   ```bash
   agy plugin install https://github.com/Mokiiee/video-skills
   ```

   <details>
   <summary>Alternative: install from a local clone</summary>

   ```bash
   git clone https://github.com/Mokiiee/video-skills.git
   agy plugin install ./video-skills
   ```

   </details>

3. **Optional — HeyGen music/SFX support:**

   If you want to use HeyGen's music/SFX catalog via `media-use`:

   ```bash
   npx hyperframes auth login
   npx hyperframes auth status
   ```

---

### Full Setup — Windows (PowerShell)

1. **Install prerequisites** (via `winget` in PowerShell):

   ```powershell
   winget install OpenJS.NodeJS.LTS
   winget install Gyan.FFmpeg
   ```

   *(Optional, for scene generator scripts: `winget install Python.Python.3.12`.)*

   **Close and reopen PowerShell** so `node`, `npx`, `ffmpeg`, and `ffprobe` are available on your `PATH`. Verify with:

   ```powershell
   node -v
   ffmpeg -version
   ```

2. **Install the plugin:**

   ```powershell
   agy plugin install https://github.com/Mokiiee/video-skills
   ```

   <details>
   <summary>Alternative: install from a local clone</summary>

   ```powershell
   git clone https://github.com/Mokiiee/video-skills.git
   agy plugin install .\video-skills
   ```

   </details>

3. **Optional — HeyGen music/SFX support:**

   If you want to use HeyGen's music/SFX catalog via `media-use`:

   ```powershell
   npx hyperframes auth login
   npx hyperframes auth status
   ```

---

## Usage

Open a new `agy` session and either describe the video you want in natural language or invoke a skill directly:

```text
/video-tools
/hyperframes
/reverse-any-video
```

### Managing the Plugin

```bash
# List installed plugins
agy plugin list

# Reinstall / update to the latest version from GitHub
agy plugin uninstall video-skills
agy plugin install https://github.com/Mokiiee/video-skills

# Disable or remove
agy plugin disable video-skills
agy plugin uninstall video-skills
```

---

## Credits & Licenses

This plugin is distributed under the **Apache License 2.0** — see [LICENSE](./LICENSE) for the full license text.

### Third-Party Components

- **HyperFrames Core Skills** (`skills/hyperframes`, `skills/hyperframes-cli`, `skills/hyperframes-registry`, `skills/media-use`, `skills/reverse-any-video`, `skills/style-sampling`)
  - Upstream: [HeyGen / HyperFrames](https://github.com/heygen-com/hyperframes) (`https://hyperframes.heygen.com`)
  - License: **Apache License 2.0**
  - Included unmodified from the upstream HyperFrames skill distribution.
- **Bundled Fonts** (inside `skills/hyperframes/assets/frame-presets/code-editorial/fonts/`)
  - **Inter**, **EB Garamond**, and **JetBrains Mono**
  - License: **SIL Open Font License 1.1 (OFL-1.1)**
- **`video-tools` Skill** (`skills/video-tools/SKILL.md`)
  - Custom HyperFrames toolchain & `ffmpeg` workflow playbook authored for this plugin, licensed under **Apache License 2.0**.
