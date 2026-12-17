---
name: explainer-skill-1
description: Modular OpenFilm video creation & editing system (9:16 vertical & 16:9 horizontal, 30fps) combining high-retention scriptwriting, realistic Anti-AI-Gloss Talking-Head generation (gflow + Smart Still-vs-Walking Lip-Sync + Filmic Color Grading), pluggable subtitle engines (subtitle-kinetiq-1, zero-jitter 2x Canvas negative-kinetiq, and extensible), customizable Brand Theme Tokens, zero-ducking 1-frame-exact SFX sync, and composable Visual Modules (v1-list-carousel-3d, v4-editorial-proof, and extensible) that creators can mix in any sequence.
---

# Explainer Skill 1 — Modular OpenFilm Creation & Editing System

A modular, brand-agnostic production system for **9:16 vertical (`1080×1920`)** and **16:9 horizontal (`1920×1080`)** videos rendered deterministically at `30fps` in **OpenFilm**.

Creators can use **100% Talking-Head + any Subtitle Module**, or **freely mix & sequence** Talking-Head footage, Subtitle Modules (`subtitles/`), Visual Modules (`modules/`), and Brand Themes (`themes.md`) in any order.

---

## 1. Composable Layers

Every video is assembled from independent, pluggable layers:

| Layer | Responsibility | Where It Lives |
|---|---|---|
| **0. Scriptwriting** *(optional)* | Calm, high-retention VO script, 7-part architecture & beat mapping | `modules/scriptwriting.md` |
| **1. Talking-Head & Grading** *(optional)* | Realistic `gflow` generation, wardrobe lock, Smart Lip-Sync, filmic color grading & vignette | `modules/gflow-talking-head.md` |
| **1. Beat Intent & Sequence** | Freely choose the order of Talking-Head & Visual Modules across the script | Mapped below |
| **2. Visual Modules** | Stage layout & spatial choreography per beat | `modules/v*.md` |
| **3. Subtitle Style** | Pluggable typography, vignette, emphasis pills & captions | `subtitles/*.md` |
| **4. Brand Theme** | Stage background, card surface, primary/highlight accent, font pair | `themes.md` |
| **5. Audio & SFX Sync** | Unified TTS VO backbone + 1-frame-exact CC0 micro-SFX | `assets/sfx/` + this `SKILL.md` |

---

## 2. Step-by-Step Director Workflow

### Step 0 — Write High-Retention VO Script (`modules/scriptwriting.md`)
If starting from a topic or idea, read **`modules/scriptwriting.md`** to write a clean, TTS-ready spoken script (5–12 words/sentence, concrete stakes at second `0.0`, credibility anchor, operational steps, guardrails, and protection-based CTA).

### Step A — Footage & Grading (If Using AI Talking-Head)
Read **`modules/gflow-talking-head.md`** to generate non-glossy Talking-Head clips via `gflow`, run Smart Lip-Sync (word-level for standing shots vs. 2–3 clause-level smooth anchors for walking shots), and bake the filmic color grade + optical vignette.

### Step B — Pick Subtitle Style (`subtitles/`)
Choose which subtitle module to layer over Talking-Head / scenes:
- **`subtitles/kinetiq-1.md`** *(Ready)* — Mixed-scale center-chest kinetic typography (`Soft Float-Up Blur-In`), gold `Instrument Serif` hero numbers, crimson pills & headroom ribbon, dim-blur closing, radial vignette.
- **`subtitles/negative-kinetiq.md`** *(Ready)* — Negative-tone (`mix-blend-mode: difference`) per-letter typing (`Inter` 500 + `Instrument Serif` italic) rendered via 2x Offscreen Canvas for zero-jitter continuous slow zoom + tactile `laptop_typing` & `click_enter` SFX.
- Future subtitle modules (`cinema-clean`, `karaoke-pop`, etc.) plug into the same `window.film.frame(t)` contract.

### Step C — Lock Brand Theme (`themes.md`) & Map Sequence (`modules/`)
Read `themes.md` (custom brand or 5 built-in presets), then freely choose any sequence of Talking-Head and Visual Modules:

| Beat / Visual Type | Module to Load | Status |
|---|---|---|
| **High-Retention VO Scriptwriting** | `modules/scriptwriting.md` | Ready |
| **Realistic Talking-Head + Color Grade** | `modules/gflow-talking-head.md` | Ready |
| **Kinetiq Editorial Kinetic Subtitles** | `subtitles/kinetiq-1.md` | Ready |
| **Negative-Tone Per-Letter Typing Subtitles** | `subtitles/negative-kinetiq.md` | Ready |
| **Lists / 3-Step Breakdowns / Tool Stacks** | `modules/v1-list-carousel-3d.md` | Ready |
| **Comparisons (A vs B) / Before–After** | `modules/v2-compare-split.md` | Planned |
| **Process / Input → Output Pipelines** | `modules/v3-flow-pipeline.md` | Planned |
| **Proof / Tweet / Benchmark Table Showcase** | `modules/v4-editorial-proof.md` | Ready |
| **Hooks / Big Numbers / Kinetic Quotes** | `modules/v5-impact-kinetic.md` | Planned |

Always read the corresponding module file before coding that scene.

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
