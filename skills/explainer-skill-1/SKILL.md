---
name: explainer-skill-1
description: Horizontal 16:9 (1920x1080) explainer video production style in OpenFilm featuring Obsidian Dark Liquid-Glass Bento cards in a 3D Center-Stage Carousel over a Bright Studio White backdrop, big red-accent Space Grotesk headers, real official brand logos (non-hallucinated), 1-frame-exact easeOutExpo SFX sync, and realistic Anti-AI-Gloss Talking-Head lip-synced via Whisper to a single unified TTS voiceover.
---

# Explainer Skill 1 — 16:9 Obsidian Liquid-Glass 3D Carousel (`explainer-skill-1`)

End-to-end production SOP for **horizontal 16:9 (`1920×1080`, 30fps)** tech & creator explainer videos rendered deterministically in **OpenFilm**, pairing high-contrast **Obsidian Dark Liquid-Glass** cards over a **Bright Studio White** stage with realistic, non-glossy AI Talking-Head clips.

---

## 1. Signature Visual Grammar

1. **Bright Studio White Stage + Obsidian Liquid-Glass Cards (High Contrast):**
   - **Backdrop:** `radial-gradient(ellipse at 50% 34%, #ffffff 0%, #f1f3f8 58%, #dce2ed 100%)` + subtle `64px` architectural grid (`rgba(15,23,42,0.038)`) + centered color-shifting blurred ambient orb (`filter: blur(110px)`, `opacity: 0.28`).
   - **Hero Cards (`680×520px`, `border-radius: 34px`):**
     - Dark frosted obsidian glass (`linear-gradient(155deg, rgba(24,30,48,0.90), rgba(11,14,24,0.96))`), luminous top specular rim (`inset 0 1.5px 0 rgba(255,255,255,0.28)`), animated diagonal glass sheen sweep on focus.
     - **2 sleek Bento sub-tiles** inside each card (avoid generic white SaaS cards or plain checkmark bullet lists).
     - Dark monospace command/status footer strip at the bottom of the card.
2. **Big Red-Accent Editorial Header (Top Center, `top: 44px`):**
   - Crimson eyebrow pill (`#dc2626`, uppercase `18px` ExtraBold).
   - Large bold headline in **`Space Grotesk`** (`68px`, `-0.04em` tracking) with crimson (`#dc2626`) keyword accent.
   - 3-dot expanding progress indicator underneath (`64px` active colored pill vs `24px` slate dot).
   - Position centered cards at `top: 55%` (`margin-top: -260px`) for clean breathing room below the header and above bottom subtitles.
3. **Center-Stage 3D Carousel Choreography (`perspective: 1700px`):**
   - **Card 1:** Enters **CENTER** (`x: 0, scale: 1.05, rotY: 0deg`) → when Card 2 enters, glides smoothly **LEFT** (`x: -610px, scale: 0.78, rotY: +14deg, opacity: 0.56, blur: 1.8px`).
   - **Card 2:** Enters **CENTER** → when Card 3 enters, glides smoothly **RIGHT** (`x: +610px, scale: 0.78, rotY: -14deg, opacity: 0.56, blur: 1.8px`).
   - **Card 3:** Enters **CENTER** and **STAYS CENTER** (`z-index: 18`), flanked symmetrically by Card 1 (left) and Card 2 (right).
   - Add subtle continuous breathing float (`Math.sin(t * 2.1) * 5px`) so cards never feel frozen.
4. **Gold Stabilo Highlight Sweep (Dark Card Contrast Rule):**
   - Highlighted text inside dark cards MUST start as crisp white (`#f1f5f9`) and switch to dark obsidian (`#0b0f1a`) only after the gold sweep (`#ffd447 → #fbbf24`) passes `25%` width — never show dark text on dark glass before the sweep arrives.
5. **Real Official Brand Logos ONLY (Zero Hallucinated Icons):**
   - Never fabricate or draw generic icons for real software/products. Download official icons directly from the product's website or Iconify official brand sets (`https://api.iconify.design/logos/<slug>.svg`) and visually verify them before rendering.
   - Mount logos inside `84×84px` obsidian squircle frames (`border-radius: 22px`, `border: 1.5px solid rgba(255,255,255,0.22)`).

---

## 2. 1-Frame-Exact SFX Sync & Audio Policy

- **Default Audio:** Clean **VO + Micro-SFX ONLY (no BGM)** unless background music is explicitly requested. Normalize final render to **`-14 LUFS`**.
- **1-Frame-Exact Motion Curve (`easeOutExpo`):**
  - Use `easeOutExpo(t) = 1 - Math.pow(2, -10 * t)` for card entrances and center→side glides so peak visual velocity lands right at `t_start`.
  - Fire `whoosh.mp3` (instant attack peak) on the **exact frame** of Card 2 / Card 3 glide start.
  - Fire `popup.mp3` on Card 1 entrance.
  - Fire `stabilo.mp3` `~0.03s` before the stabilo highlight sweep starts.
  - Fire `shutter.mp3` `~0.04s` before scene cuts.
  - Clamp every `#t=0,X` at least `0.04s` shorter than actual SFX file duration; never overlap SFX on the same `<section>`.
- **Single Unified VO:** Synthesize 1 continuous TTS voiceover (e.g. Gemini TTS `Schedar` accelerated to `1.15×`, `48kHz mono pcm_s16le`), placed at `at="0.18"`, and transcribe locally with `whisper-ctranslate2 --word_timestamps True`.

---

## 3. Realistic Anti-AI-Gloss Talking-Head & Whisper Lip-Sync

1. **Generate 16:9 Talking-Head Clips (`gflow video r2v --model omni-1.2-flash`):**
   - Use a saved Google Flow Character entity (`--reference-entity <YOUR_CHARACTER_ID> --reference-entity-name <YOUR_CHARACTER_NAME>`) plus **4 real multi-angle reference photos** (`open-mouth`, `smile/teeth`, `left-profile`, `right-profile`), `--aspect 16:9 --resolution 720p --duration 4..10`.
   - **Mandatory Positive Realism Locks:**
     - `50mm natural perspective, zero wide-angle distortion`
     - `flat diffused natural daylight` in a clean modern minimalist room/desk
     - `preserve exact real face, real skin pores, and real teeth, zero beautification, zero AI smoothing, matte dry natural skin texture, documentary realism`
     - `strictly no on-screen text, no captions, no subtitles, no watermark, and no equipment in foreground`
   - **Hard-Ban Words (NEVER include in prompt):**
     - **NEVER write `"camera"` or `"tripod"`** — `Omni 1.2 Flash` will literally draw a DSLR/tripod in front of the host!
     - **NEVER write:** `HDR`, `cinematic lighting`, `cinematic gloss`, `studio rim light`, `dramatic contrast`, `glossy`, `oily`, `sweaty`, `beauty filter`.
2. **Piecewise Whisper Word-Level Lip-Sync (Zero Voice Timbre Jump):**
   - Mute Flow's native audio (`-an`) — never mix Flow's room-reverb audio with studio TTS.
   - Transcribe each generated `th*_omni.mp4` with Whisper (`--word_timestamps True`), match word-level `(omni_t, target_timeline_t)` anchor pairs, and piecewise time-warp via `ffmpeg` (`trim` + `setpts` + `concat`, `fps=30`, `1920×1080`, `-profile:v main -level 4.0 -g 15 -crf 18 -pix_fmt yuv420p -movflags +faststart`).
   - Keep `0.15s–0.18s` live pre-speech motion before word 1 (never a frozen frame).
3. **Split-Screen Talking-Head Positioning (OpenFilm Determinism):**
   - Pre-crop & pad via `ffmpeg` (`crop=960:1080:480:0,pad=1920:1080:0:0:color=0x070a14`) so the host sits dead-center in the left half with plain `class="cover"` (avoid CSS `translateX` on `<video>` in OpenFilm).

---

## 4. Clean Subtitles, Pre-Render QA & Delivery

- **Subtitles:** `Plus Jakarta Sans` ExtraBold `46px` at `bottom: 44px` (`left/right: 160px`).
  - Bright Studio White scenes: `#334155` text + `#dc2626` crimson active word.
  - Dark / Talking-Head scenes: `#ffffff` text with soft drop shadow + `#ffd447` gold active word.
  - Clean all Whisper transcription typos and clamp line ends so consecutive lines never overlap.
- **Pre-Render QA Gate:** Run `npx -y openfilm@latest film look <timestamps>` and visually inspect the contact sheet before rendering to verify zero text overlap, proper contrast, and exact framing.
- **Render:** `npx -y openfilm@latest film render --loudness=-14` (use 1 worker for Chromium stability).
