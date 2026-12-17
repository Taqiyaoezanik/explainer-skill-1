# Subtitle Module: `negative-kinetiq`

Minimalist **negative-tone (`mix-blend-mode: difference`)** editorial kinetic typography overlay with **per-letter typing reveals**, **zero-jitter 2x Canvas sub-pixel zoom**, and **tactile `laptop_typing` + `click_enter` SFX**. Built for full-color Talking-Head scenes (both `16:9` horizontal & `9:16` vertical) and moody dark B-roll cutaways.

---

## 1. Visual Grammar & Zero-Jitter 2x Canvas Engine

- **Why 2x Offscreen Canvas instead of live DOM text scaling?**
  - Headless Chromium (Skia) re-hints live DOM fonts at every fractional scale step, causing visible text shimmer (*"gemeter"*) during slow continuous zooms.
  - **`negative-kinetiq` solves this at normal 1080p (`--workers 1`, low RAM):** render each word/character ONCE to a **2x offscreen `<canvas>` sprite**, then composite onto the main `<canvas>` using `ctx.drawImage()` with `ctx.imageSmoothingEnabled = true; ctx.imageSmoothingQuality = "high"` under a smooth continuous scale transform (`sc = 1.0 ± dt * 0.022`).
- **Negative-Tone Blend (`film.html`):**
  - Mount the canvas overlay inside a dedicated `<iframe src="overlay_text.html" style="mix-blend-mode: difference">`.
  - Draw text in soft off-white (`#F4F4F4` main, `#E4E4E4` lead-in) on a transparent canvas — wherever glyphs cross warm skin, clothing, or curtains, they automatically invert with natural negative-tone contrast (zero ugly black stroke or neon box).
- **Font Pairing:**
  - **Small Lead-In:** `Inter` `400`, `32px`, tight `-0.01em` tracking, centered directly above the hero line.
  - **Per-Letter Typing Words:** `Inter` `500`, `86px`, tight `-0.042em` tracking — characters pop in sequentially (`easeOutQuint` over `0.16s`, `10px` soft float-up) synced exactly to spoken word `start → end`.
  - **Accent / Punch Words:** `Instrument Serif` `italic 400`, `108px`, `-0.02em` tracking — pops in whole on the exact Enter/punch beat.
- **2 Spatial Layouts (Match Camera Direction):**
  1. **Center-Chest Stacked (`x: 50%, y: 56%`):** Pairs with 1-direction smooth camera zoom-out or push-in.
  2. **Left-Aligned Side Lockup (`x: 145px, y: 53%`):** Pairs with smooth camera pan-right (`translate: 0 → 225px, scale: 1.05 → 1.26`), gliding gently alongside the host.
- **Clean Vignette Only:** Pair with a standard subtle vignette (`radial-gradient(ellipse at 50% 45%, rgba(0,0,0,0) 52%, rgba(0,0,0,0.42) 100%)`) — no heavy black spotlight circles or decorative clutter.

---

## 2. Tactile Typing + Enter SFX (Zero-Ducking Rule)

Uses the bundled normalized SFX in `assets/sfx/`:
- **Per-Letter Typing Words:** `assets/sfx/laptop_typing_norm.wav` (`gain = 0.25`) trimmed to exact phrase duration.
- **Punch / Italic Serif Words:** `assets/sfx/click_enter_norm.wav` (`gain = 0.28`, `#t=0,0.18`).
- **Clean Opening Rule:** Place **ZERO SFX in `0.00–0.85s`** so the video opens cleanly on pure voice.
- **Zero VO Ducking:** Never let a single `--loudness -14` limiter mix full-scale `0 dBFS` SFX spikes against `-22 LUFS` VO (it pumps/ducks the voice). Always normalize VO alone to `-14 LUFS` first, then sum SFX at `0.25–0.28` gain (`normalize=0`) with a transparent `-1.0 dBFS` ceiling.

---

## 3. OpenFilm Contract

- Expose `window.film = { duration, width, height, frame(t) { render(t); } }` and wait for `document.fonts.ready` before populating the 2x sprite cache.
- Render at `1920×1080` (or `1080×1920`), `30fps`, `--workers 1` for safe memory usage on 4–6 GB RAM machines.
