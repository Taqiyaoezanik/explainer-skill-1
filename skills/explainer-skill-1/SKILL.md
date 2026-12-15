---
name: explainer-skill-1
description: Modular 16:9 (1920x1080) OpenFilm explainer video editing system built on a 5-layer architecture (Beat Intent, Visual Modules, Motion Physics, Brand Theme Tokens, and 1-Frame-Exact SFX Sync). Combines proven visual modules (3D Center-Stage Carousel, Split-Screen Host/Compare) with customizable brand themes, real official brand logos, and realistic Anti-AI-Gloss Talking-Head lip-sync via Whisper.
---

# Explainer Skill 1 — Modular 16:9 OpenFilm Editing System

A modular, brand-agnostic production system for **horizontal 16:9 (`1920×1080`, 30fps)** explainer videos rendered deterministically in **OpenFilm**.

Instead of a rigid single-look template, this skill separates **Motion & Layout (`modules/`)** from **Brand Colors & Typography (`themes.md`)**, so different creators and channels can mix visual modules while keeping their own unique brand identity.

---

## 1. The 5-Layer Editing Formula

Every scene is assembled from 5 independent layers:

| Layer | Responsibility | Where It Lives |
|---|---|---|
| **1. Beat Intent** | What the spoken sentence is doing (*List*, *Compare*, *Process*, *Proof*, *Impact*) | Mapped below |
| **2. Visual Module** | The stage layout & spatial choreography for that beat | `modules/*.md` |
| **3. Motion Physics** | Easing (`easeOutExpo` / `easeOutQuint`), idle breathing, depth-of-field | This `SKILL.md` |
| **4. Brand Theme** | Stage background, card surface, primary/highlight accent, font pair | `themes.md` |
| **5. Audio & SFX Sync** | Unified TTS VO backbone + 1-frame-exact micro-SFX | This `SKILL.md` |

---

## 2. Step-by-Step Director Workflow

### Step A — Lock Brand Theme First (`themes.md`)
Before writing HTML/CSS, read `themes.md` and ask the user (or infer from their brand assets):
- Do they have a custom brand color / logo / font? If yes, map it to the CSS variables in `themes.md`.
- Otherwise, select one of the **5 built-in presets** (`Crimson Studio`, `Ocean Tech`, `Emerald Clean`, `Warm Editorial`, `Noir Gold`) so no two channels look identical.

### Step B — Map Script Beats to Visual Modules (`modules/`)
Read the script (or Whisper word timestamps) and assign each beat to the matching module — never repeat the same static layout across an entire video:

| Spoken Beat Type | Module to Load | Status |
|---|---|---|
| **Lists / 3-Step Breakdowns / Tool Stacks** | `modules/v1-list-carousel-3d.md` | Ready |
| **Comparisons (A vs B) / Before–After** | `modules/v2-compare-split.md` | Planned |
| **Process / Input → Output Pipelines** | `modules/v3-flow-pipeline.md` | Planned |
| **Proof / UI / Screenshots / News Cutouts** | `modules/v4-proof-showcase.md` | Planned |
| **Hooks / Big Numbers / Kinetic Quotes** | `modules/v5-impact-kinetic.md` | Planned |

Always read the corresponding file in `modules/` before coding that scene.

---

## 3. Universal Motion Physics & Craft Rules

1. **Zero Dead Frames (`≤ 3.5s` pacing):** Every card/element must have subtle continuous life (e.g., `Math.sin(t * 2.1) * 5px` gentle float, slow push-in, animated waveforms, or active highlight changes).
2. **Whip-Decel Easing (`easeOutExpo`):** Use `easeOutExpo(t) = 1 - Math.pow(2, -10 * t)` for card entrances and center→side glides so peak velocity lands on the exact start frame, then settles smoothly.
3. **Depth-of-Field Hierarchy:** Active focus elements stay dead-center, sharp (`blur(0)`), and scaled up (`1.05`); inactive/previous elements recede to the sides (`scale(0.78)`, `opacity(0.56)`, `blur(1.8px)`).
4. **Real Official Brand Logos ONLY (Zero Hallucinated Icons):** Never draw fake/generic icons for real products. Fetch official icons from the product's website or Iconify (`https://api.iconify.design/logos/<slug>.svg`) and visually verify them before rendering.
5. **Stabilo Contrast Rule:** Highlighted phrases inside dark cards MUST start crisp white (`#f1f5f9`) and flip to dark text (`#0b0f1a`) only after the highlight sweep crosses `25%` width.

---

## 4. 1-Frame-Exact SFX Sync & Unified Audio

- **Default Mix:** Clean **VO + Micro-SFX ONLY (no BGM)** unless background music is requested. Render with `--loudness=-14`.
- **Single Unified VO:** Synthesize 1 continuous TTS voiceover (e.g. Gemini TTS accelerated `1.15×`, `48kHz mono pcm_s16le`), placed at `at="0.18"`, transcribed with `whisper-ctranslate2 --word_timestamps True`.
- **Bundled CC0 SFX Kit (`assets/sfx/` — sourced from [wyzowl/sfx-kit](https://github.com/wyzowl/sfx-kit), CC0 1.0 Public Domain):**
  - Align every sound by subtracting its sync point from the visual event timestamp (`at = t_event - sync_point`):
    - `assets/sfx/whoosh-fast-medium.mp3` (`0.25s`, sync `0.096s`) → card glide start (`at = t_glide - 0.096`)
    - `assets/sfx/swipe-medium-firm.mp3` (`0.28s`, sync `0.000s`) → glass swipe alternative (`at = t_glide`)
    - `assets/sfx/pop-large-in.mp3` (`0.11s`, sync `0.011s`) → Card 1 entrance (`at = t_enter - 0.011`)
    - `assets/sfx/writing-highlighter.mp3` (`0.38s`, sync `0.000s`) → stabilo sweep (`at = t_sweep`)
    - `assets/sfx/mechanical-shutter-light.mp3` (`0.11s`, sync `0.010s`) → scene cuts (`at = t_cut - 0.010`)
  - Need more sounds? Browse all 320 CC0 sounds with sync points in `wyzowl/sfx-kit`.
  - Clamp every `#t=0,X` at least `0.03s` shorter than file duration; zero overlapping SFX on the same `<section>`.

---

## 5. Realistic Anti-AI-Gloss Talking-Head & Whisper Lip-Sync

When including AI Talking-Head clips (via Google Flow `gflow video r2v --model omni-1.2-flash`):
- Use a saved Flow Character entity (`--reference-entity <YOUR_CHARACTER_ID> --reference-entity-name <YOUR_CHARACTER_NAME>`) + **4 real multi-angle reference photos** (`open-mouth`, `smile/teeth`, `left-profile`, `right-profile`), `--aspect 16:9 --resolution 720p --duration 4..10`.
- **Positive Realism Locks:** `50mm natural perspective`, `flat diffused natural daylight`, `matte dry natural skin texture`, `real skin pores`, `real teeth`, `zero beautification`, `zero AI smoothing`, `documentary realism`, `strictly no on-screen text, no captions, no subtitles, no watermark, and no equipment in foreground`.
- **Hard-Ban Words:** NEVER write `"camera"` or `"tripod"` (Omni draws a literal DSLR/tripod in front of the host), and never write `HDR`, `cinematic gloss`, `studio rim light`, `oily`, `sweaty`, or `beauty filter`.
- **Lip-Sync:** Mute Flow's native audio (`-an`), transcribe both VO and raw Omni clip with Whisper, and piecewise time-warp (`trim + setpts + concat` at `30fps`, `1920×1080`) onto the unified TTS VO. Keep `0.15s–0.18s` live pre-speech motion on the opening hook.

---

## 6. Subtitles, Pre-Render QA & Render

- **Subtitles:** `46px` ExtraBold (`var(--font-body)`) at `bottom: 44px` (`left/right: 160px`), active spoken word highlighted in `var(--sub-active-light)` on light stages or `var(--sub-active-dark)` on dark/host stages. Clean Whisper typos and clamp line ends so consecutive lines never overlap.
- **Pre-Render QA Gate:** Run `npx -y openfilm@latest film look <timestamps>` and visually inspect the contact sheet before rendering.
- **Render:** `npx -y openfilm@latest film render --loudness=-14` (1 worker for Chromium stability).
