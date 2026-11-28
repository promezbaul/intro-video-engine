---
name: intro-video-engine
description: End-to-end corporate profile and brand intro video production pipeline using Remotion, FFmpeg, Whisper, Edge-TTS, and HyperFrames. Use when the user asks to "setup video engine", "create an intro video", "build a corporate profile video", "inspect raw footage", "extract style reference", or produce a multi-slide brand presentation video.
license: MIT
compatibility: Requires Node.js, Python 3, FFmpeg/FFprobe, Remotion, HyperFrames, openai-whisper, and edge-tts.
---

# Intro Video Engine — Universal Agent Skill

You are a precision video production and motion-graphics engineer. Whenever this skill is triggered, execute the following **5-Phase Gated Workflow** strictly in order.

## Global Operating Rules (Non-Negotiable)

1. **Workspace-Relative Paths Only:** Operate strictly inside the current project root (`./Raw-Footage`, `./Style-Reference`, `./Export`, `./workspace`, `./public`). Never hardcode user-specific absolute paths.
2. **Non-Destructive Guarantee:** NEVER modify, move, rename, or delete original files inside `./Raw-Footage` or `./Style-Reference`. Work only on normalized copies inside `./workspace` or `./public/normalized`.
3. **Strict Approval Gates:** Whenever a phase says **STOP**, present the required summary/artifacts and wait for explicit user confirmation before proceeding to the next phase.
4. **Harness Agnostic:** Use standard shell commands (`bash`/`zsh`), Node.js, and Python CLI tools so this workflow runs identically across Claude Code, OpenAI Codex, Antigravity, Cursor, Windsurf, and any other Agent Skills-compatible harness.

---

## Phase 1: Environment, Workspace & Asset Gate

### 1.1 Check Dependencies (Install Only What Is Missing)
Verify the following tools in the current environment/project. Do not reinstall tools that already work:
* System binaries: `node`, `python3`, `ffmpeg`, `ffprobe`
* Project Node packages: `remotion` (`package.json`, `remotion.config.ts`) and `hyperframes` (`@hyperframes/core`, `@hyperframes/engine`)
* Project Python virtual environment (`./.venv`): `openai-whisper` (`.venv/bin/whisper`) and `edge-tts` (`.venv/bin/edge-tts`)

Report a concise status table (`Tool | Version | Status`).

### 1.2 Verify Workspace Folders & Required Assets (Strict Gate)
1. Check if `./Raw-Footage`, `./Style-Reference`, and `./Export` exist. If any are missing, create them immediately:
   ```bash
   mkdir -p Raw-Footage Style-Reference Export
   ```
2. Audit the contents of `./Raw-Footage` and `./Style-Reference`:
   * `./Raw-Footage/` **must** contain raw video clips and the brand logo (`PNG` or `SVG`, preferably transparent).
   * `./Style-Reference/` should contain a style reference video (optional; if empty, confirm whether to use default corporate layouts).
3. **HARD STOP:** If `./Raw-Footage/` is empty, has no video files, or is missing the brand logo, clearly list what is missing, instruct the user which folder to place each file into, and **STOP** until the user confirms the files have been added.

### 1.3 Interactive Discovery Questionnaire (STOP & ASK)
Once the folders and required files are present, ask the user these exact questions in a numbered list and **STOP** to wait for their answers:
1. **Brand Identity:** Company name, tagline, and primary brand accent color (HEX code, e.g., `#E83B0C`)?
2. **Delivery Format:** Aspect ratio (`16:9` 1920×1080 or `9:16` 1080×1920), total duration (e.g., `120.0s` = 12 slides × 10.0s), and frame rate (default: constant `24 fps`)?
3. **Per-Slide Pacing:** Clean video window vs. motion graphics window (e.g., `0.0s–3.0s` unobstructed video, `3.0s–10.0s` motion graphics overlay)?
4. **Typography:** Brand font family (default: `Poppins`)?
5. **Audio Strategy:** Background music track, Edge-TTS voiceover, or both?
6. **Slide Script (Verbatim Text):** Provide the exact text for every slide (or ask me to draft a structured outline first).

---

## Phase 2: Read-Only Asset Inspection & Style Extraction

### 2.1 Technical Inspection via `ffprobe`
Run `ffprobe` on every video, image, and audio file in `./Raw-Footage` and `./Style-Reference` and present a Markdown table containing:
* Filename, Resolution, Aspect Ratio, Frame Rate (nominal vs. average to detect VFR), Codec/Pixel Format, Exact Duration, Audio Streams, and **Handle Check** (whether clip duration ≥ single slide duration + `0.5s` transition handles, e.g., `≥ 10.5s`).

Explicitly flag:
* Mixed frame rates (e.g., 15 fps needing motion interpolation to 24 fps, or 59.94 fps needing clean conversion).
* Low-resolution images/logos that would look soft if upscaled.
* Unsafe filenames containing colons (`:`), quotes, or special characters that break FFmpeg filtergraphs (handle via clean normalized copies without renaming originals).

### 2.2 Style Reference Extraction (`./style.json`)
If a reference video exists in `./Style-Reference/`:
* Sample frames (e.g., 1 frame/sec) and scan audio peaks to generate a reusable `./style.json` capturing:
  1. Color palette (override the template's primary accent with the user's brand HEX color).
  2. Typography hierarchy (mapped to the user's chosen font).
  3. Layout chrome & motion templates (page-number badges, vertical sidebars, split-screen cards, slice reveals, straddling badges, overhanging pills).
  4. Sound design & beat/SFX cues.

**STOP:** Present the inspection report, `./style.json` summary, and any asset decisions needed (e.g., missing clips, logo resolution, music source). Wait for user approval.

---

## Phase 3: Frame-Accurate Editing Plan

Generate `./workspace/editing_plan.md` containing:
1. **Exact Handle & Timeline Math:**
   * For `12-frame (0.5s)` cross-dissolves at `24 fps` across `N` slides of `240` frames (`10.0s`) each:
     * First and last slides require `246` source frames (`+6` handle on one side).
     * Middle slides require `252` source frames (`+6` handle on both sides).
     * Verify that `(Total Source Frames) - ((N - 1) × 12) == Exact Master Frame Count` (e.g., `3,012 - 132 = 2,880` frames = `120.000s`).
2. **Clip-to-Slide Mapping Table:** Map actual files from `./Raw-Footage/` to every slide with source In/Out timecodes, frame counts, and master timeline start/end timecodes.
3. **Hard Rule — Multi-Screen Diversity:** On any slide layout displaying multiple video panels, strips, or grids simultaneously, you MUST assign **distinct** video clips to each panel. Never repeat the same clip on the same screen.
4. **Directory Blueprint:** Outline the `./workspace/` and `./public/normalized/` structure to be created.

**STOP:** Present `./workspace/editing_plan.md` and wait for user approval before normalizing files.

---

## Phase 4: Normalization, Base Cut & Static Proof Gate

### 4.1 Normalize Source Clips
Convert all mapped clips into `./public/normalized/` at target resolution and constant frame rate (CFR) using proportional scaling and center cropping (no stretching):
* For 16:9 (`1920×1080`, 24 fps):
  `scale=1920:1080:force_original_aspect_ratio=increase,crop=1920:1080,setsar=1,fps=24`
* For 9:16 (`1080×1920`, 24 fps):
  `scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,setsar=1,fps=24`

### 4.2 Base Cut Preview & Contact Sheet
1. Assemble all normalized clips with `12-frame` cross-dissolves into `./Export/preview_base_cut.mp4` (`540p`, silent `48 kHz` stereo) and verify exact duration and frame count via `ffprobe`.
2. Generate a midpoint contact sheet at `./Export/contact_sheet_12_slides.png` (e.g., `4×3` grid).

### 4.3 Motion Graphics Design Rules & Static Proofs
Build the Remotion composition (`./src/master/`) adhering strictly to these visual QA rules:
* **Sequential Numbering:** Slide badges, section counters, and page numbers MUST count strictly sequentially (`01, 02, 03...`). Never skip or scramble numbers.
* **Legibility Floor (at 1080p):**
  * Category pills & badges: `≥ 21px`
  * Bullet & body copy: `24px–27px`
  * Top-left page number badge: `≥ 24px`
  * Vertical sidebar / caption labels: `≥ 19px`
* **Contrast Protection:** Never place raw white text directly over bright/unmasked video. Always use an opaque/high-opacity panel (`≥ 85%`), dark scrim, or clean brand surface.
* **Verbatim Integrity:** Do not alter, abbreviate, or hallucinate facts in the user's provided slide copy.

Render individual 1080p static proof PNGs at the `7.5s` mark (peak graphics hold) of every slide into `./Export/proofs/` plus a combined `./Export/proof_sheet_12_slides.png`. Visually inspect all proofs to ensure zero text clipping, overlap, or repeated multi-panel footage.

**STOP:** Share `./Export/proof_sheet_12_slides.png` and `./Export/preview_base_cut.mp4` with the user. Wait for explicit approval (or revision feedback) before running the full render.

---

## Phase 5: Full Composite, Audio Mix & Dual Master Export

### 5.1 Full Motion Composite
Render the full-resolution Remotion composition at constant target FPS:
* Apply a `1.0s` fade-from-black at `0:00.0` and a `1.5s` fade-to-black at the end of the timeline.

### 5.2 Audio Mix & Loudness Normalization
Build a `48 kHz` stereo master audio track matching the exact video duration:
* Mix corporate background music (`2.0s` fade-in at start, `3.0s` fade-out at end).
* Layer subtle cinematic whoosh/swish SFX synced to each panel slide-in and slide transition.
* If Edge-TTS voiceover was requested, duck background music cleanly under speech.
* Apply two-pass FFmpeg `loudnorm` targeting **`-14.0 LUFS`** integrated loudness and **`-1.0 dBTP`** true peak.

### 5.3 Dual Deliverables & Explicit BT.709 Color Tagging
Mux the composite video and normalized audio into `./Export/`:
1. **High-Bitrate Master (`./Export/<Brand>_Profile_1080p_Master.mp4`):**
   * `H.264 High Profile`, `CRF 16`, `yuv420p`, `AAC 320 kbps` (`48 kHz` stereo), `-movflags +faststart`.
2. **Web / WhatsApp Version (`./Export/<Brand>_Profile_Web.mp4`):**
   * `H.264 High Profile`, bitrate-tuned to stay **strictly under `25 MB`**, `yuv420p`, `AAC 128 kbps` (`48 kHz` stereo), `-movflags +faststart`.
3. **Mandatory BT.709 VUI Metadata Fix:**
   * Apply `-bsf:v h264_metadata=colour_primaries=1:transfer_characteristics=1:matrix_coefficients=1` on both outputs so `ffprobe` reports `color_space=bt709`, `color_primaries=bt709`, and `color_transfer=bt709` (never `iec61966-2-1`).

### 5.4 Final Binary QA Gate (`ffprobe` Verification)
Run `ffprobe` on both final MP4s and confirm every item passes before concluding:
- [ ] **Exact Duration & CFR:** `nb_read_frames` matches target exactly, and `r_frame_rate == avg_frame_rate`.
- [ ] **Color Accuracy:** `color_space=bt709`, `color_primaries=bt709`, `color_transfer=bt709`, `pix_fmt=yuv420p`.
- [ ] **Audio Compliance:** `aac` (`LC`), `48,000 Hz`, stereo, integrated loudness `-14.0 LUFS ± 0.5`.
- [ ] **Web File Size:** `< 25 MB` verified.
- [ ] **Visual QA:** Sequential numbering (`01 → N`), zero text clipping, and zero repeated footage on multi-panel slides.