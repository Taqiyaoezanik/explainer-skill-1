# Subtitle Module: `subtitle-kinetiq-1`

High-retention editorial kinetic typography overlay designed for Talking-Head scenes (both 100% Talking-Head videos and Talking-Head segments mixed with Visual Modules like `v1-list-carousel-3d`).

---

## 1. Visual Grammar & CSS Tokens

- **Fonts:**
  - Body / Kinetic Words: `Plus Jakarta Sans` (`600, 700, 800, italic 800`)
  - Hero Numbers: `Instrument Serif` (`italic`)
- **Cinematic Radial Vignette (`.th-vignette`, always layered above Talking-Head):**
  ```css
  background:
    radial-gradient(circle at 50% 42%, rgba(0,0,0,0) 34%, rgba(5,7,12,0.58) 88%, rgba(3,5,9,0.78) 100%),
    linear-gradient(to bottom, rgba(4,6,10,0.28) 0%, rgba(0,0,0,0) 18%, rgba(0,0,0,0) 64%, rgba(4,6,10,0.52) 100%);
  ```
- **Entrance Physics (`Soft Float-Up Blur-In` — Quintic Ease-Out):**
  - `easeOutQuint(t) = 1 - Math.pow(1 - c, 5)` over `0.55s–0.62s`.
  - Animates `blur(18px → 0px)` + `translateY(24px → 0px)` + `scale(1.03 → 1.00)` + `smoothstep` opacity.
  - Smooth fade-out over the last `0.18s` of each chunk.
- **5 Signature Kinetic Patterns (Mix Freely Across Beats):**
  1. **Center-Chest Mixed-Scale Captions (`top: 58%`):** Small connector words (`42px`, `700`) paired with bold italic ALL-CAPS hero words (`74px`, `800`).
  2. **Accent Pills:**
     - **Gold Accent / Gold Pill** (`#ffd447`) for value, tech, or positive emphasis (`PERTAMA`, `AI`, `FILM SERIES`).
     - **Crimson Pill** (`#c81e1e`) for urgency, warning, or stakes (`ILANG`, `BATAS`, `HANGUS`).
  3. **Asymmetric Magazine Hero Number Lockup (`.mag-lockup`):** Right-aligned kicker + stacked uppercase label on the left, paired with a giant italic `Instrument Serif` gold number (`210px`, e.g. `25K`) on the right popping in on the exact spoken timestamp.
  4. **Headroom Crimson Ribbon (`.crimson-ribbon-wrap`, `top: 250px`):** Solid `#c81e1e` callout ribbon sliding into clean upper headroom above the host's head (never overlapping the face).
  5. **Dim-Blur Closing / Punchline Emphasis (`.dim-layer`):** Subtle `rgba(6, 9, 14, 0.44)` + `backdrop-filter: blur(4px)` backdrop over the host for the final thesis/CTA while bold italic ALL-CAPS + crimson pill float up at center.
- **Directional Whip-Blur Cut Pulse (`.whip-pulse`):** `0.11s` blur flash (`blur(18px)`) centered on each scene/location cut.
- **Zero Unicode Emojis:** Never render raw Unicode emojis (`🔥 ❌ ✅`); keep typography pure and editorial.

---

## 2. Bundled CC0 Micro-SFX Sync

Uses the bundled CC0 sounds in `assets/sfx/` (subtract sync point: `at = t_event - sync_point`, clamp `#t=0,X` below file duration, zero overlaps):
- **Scene / Location Cut (`whip-pulse`):** `assets/sfx/whoosh-fast-medium.mp3` (`sync 0.096s`)
- **`snapZoom` & Closing Punchline:** `assets/sfx/pop-large-in.mp3` (`sync 0.011s`)
- **Headroom Crimson Ribbon / Accent Hit:** `assets/sfx/mechanical-shutter-light.mp3` (`sync 0.010s`)

---

## 3. OpenFilm Overlay Contract

- Expose `window.film = { duration: <seconds>, frame(t) { updateAt(t); } }` (purely deterministic from `t`, no `requestAnimationFrame`).
- Sync every word's `at` timestamp to `whisper_word_start + 0.18` (matching `<audio src="assets/vo_full.wav" at="0.18">`).
- Visually verify with `npx -y openfilm@latest film look <timestamps>` before rendering with `npx -y openfilm@latest film render --loudness=-14`.
