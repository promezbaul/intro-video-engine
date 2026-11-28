# Intro Video Engine 🎬

An open Agent Skill for producing broadcast-quality corporate profile and brand intro videos using **Remotion**, **FFmpeg**, **HyperFrames**, **Whisper**, and **Edge-TTS**.

Works seamlessly across **Claude Code**, **OpenAI Codex**, **Antigravity**, **Cursor**, **Windsurf**, and any harness supporting the [Agent Skills](https://agentskills.io) standard.

## Install via `skills.sh`

```bash
npx skills add https://github.com/promezbaul/intro-video-engine
```

## What It Does

Enforces a **5-Phase Gated Production Pipeline** so your AI coding agent never guesses, overwrites source files, or skips quality checks:

1. **Environment & Folder Gate:** Verifies dependencies (`node`, `python3`, `ffmpeg`, `remotion`, `hyperframes`, `whisper`, `edge-tts`), scaffolds `Raw-Footage/`, `Style-Reference/`, and `Export/`, and stops if required clips or the brand logo are missing.
2. **Read-Only Inspection & Style Extraction:** Probes every clip with `ffprobe` (resolution, FPS, duration, handles) and extracts a reusable `style.json` from your reference video.
3. **Frame-Accurate Editing Plan:** Calculates exact cross-dissolve handle math (e.g., 2,880 frames @ 24 fps) and enforces distinct clips on multi-panel layouts.
4. **Normalization & Static Proof Gate:** Normalizes footage to constant FPS, builds a 540p base cut preview + `4×3` proof sheet, and enforces sequential numbering and readable font floors before full rendering.
5. **Full Composite, `-14 LUFS` Audio Mix & Dual Export:** Renders the full motion composite, mixes music + SFX normalized to `-14 LUFS`, tags explicit `BT.709` VUI metadata, and exports both a **High-Bitrate Master** and a **< 25 MB Web/WhatsApp** MP4.

## Usage

Inside any project folder, prompt your agent:

> `Use the intro-video-engine skill to create our brand intro video.`

The agent will check your tools and folders, ask you 6 quick discovery questions, and guide you through each approval gate.

## License

MIT