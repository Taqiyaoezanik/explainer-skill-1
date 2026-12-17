# Visual Module: `v4-editorial-proof`

Warm editorial magazine-paper proof showcase designed for **real tweets, benchmark tables, press releases, and document citations** (`16:9` horizontal or `9:16` vertical). Combines **non-stop `easeOutExpo` camera choreography**, **single-focal-point macro zooms**, and **1-pixel ruler-verified yellow multiply stabilo sweeps**.

---

## 1. Visual Grammar & Warm Paper Stage

- **Backdrop (Eye-Friendly Warm Editorial Cream Paper — never glaring `#FFFFFF`):**
  ```css
  background: radial-gradient(ellipse at 50% 45%, #F5F0E6 0%, #EDE6DA 68%, #E2D9C9 100%);
  ```
- **2x Retina Proof Capture (Zero Fake Mockups):**
  - Capture real tweets via Playwright + Chrome (`device_scale_factor=2`) from `https://platform.twitter.com/embed/Tweet.html?id=<TWEET_ID>&theme=light&dnt=true`, screenshotting the `<article>` element.
  - Frame the screenshot in a clean centered card (`border-radius: 18px`, `box-shadow: 0 34px 85px rgba(0,0,0,0.12)`, `border: 1px solid rgba(0,0,0,0.07)`).
- **1-Pixel Ruler Verification Gate (MANDATORY before rendering):**
  - Resize the screenshot to its exact CSS display width (e.g. `660px`), draw horizontal red ruler lines every `20px` (`dm_ruler.jpg`), and visually read the exact `top`, `height`, `left`, and `width` of every quote line and benchmark table row before placing stabilos.
- **Yellow Multiply Stabilo Style:**
  ```css
  .stabilo {
    position: absolute;
    border-radius: 4px;
    background: rgba(255, 222, 46, 0.56);
    mix-blend-mode: multiply;
    z-index: 3;
    width: 0px;
  }
  ```
  - Animate `width` with **`easeOutExpo`** over `1.25s–1.35s` (fast initial sweep → smooth deceleration from midpoint to end) so text stays crisp black right through the yellow ink.

---

## 2. 3-Phase Single-Focal-Point Choreography (NEVER Static!)

Every frame has continuous subtle life (`aliveCreep = dt * 0.011`) so the camera **never freezes dead** between beats:

1. **Phase 1 — Centered Context Entry (`0.0s → 3.7s`):**
   - Small sans lead-in + per-letter typing title (`Inter` 600, `-0.04em`) appear directly above the centered proof card while the card enters with `easeOutExpo` (`scale 0.94 → 1.00`) + continuous creep.
2. **Phase 2 — Macro Quote Zoom + Stabilo #1 (`3.7s → 8.0s`):**
   - Header fades cleanly up and out.
   - Card smoothly zooms (`easeOutExpo` over `1.25s`, `+0.36` scale + vertical focus shift) directly onto the key claim sentence while Yellow Stabilo #1 sweeps across it.
3. **Phase 3 — Benchmark Table Pan + Multi-Row Stabilos (`8.0s → 18.0s`):**
   - Card smoothly pans down (`easeOutExpo` over `1.35s`) onto the official benchmark/data table (still creeping `+0.011/s` continuously).
   - Sequential Yellow Stabilos (#2, #3, ...) sweep across each cited row right on the exact Whisper spoken timestamp (e.g., `CWE-Bench v2` → `WebExploitBench v1.2`).

---

## 3. Micro-SFX Sync

- **Per-Letter Typing Header:** `assets/sfx/laptop_typing_norm.wav` (`gain = 0.25`)
- **Camera Macro Zoom / Table Pan:** `assets/sfx/whoosh-fast-medium.mp3` (`gain = 0.22`)
- **Each Yellow Stabilo Sweep:** `assets/sfx/stabilo.mp3` (`gain = 0.30`, aligned to exact sweep start)

---

## 4. OpenFilm & Low-RAM Contract

- Use `translate3d(0, sy, 0) scale3d(sc, sc, 1)` on the 2x Retina `<img>` card wrapper for zero-jitter sub-pixel scaling at normal `1080p --workers 1` (safe for 4–6 GB RAM machines).
- Expose deterministic `window.film = { duration, width, height, frame(t) { render(t); } }`.
