# Visual Module V2 — Split-Screen Host & Live Data (`v2-compare-split`)

**Best for:** Explaining a "secret mechanism", comparing A vs B (*Wrong/Muted ❌ vs Right/Active ✅*), or pairing live Talking-Head commentary with real-time visual proof.

---

## 1. Spatial Layout (`1920×1080`)

- **Left Half (`0 → 960px`):** Talking-Head video (or visual subject) framed dead-center at `x = 480px`.
  - Layer a seamless horizontal edge fade on the right boundary (`left: 0; width: 960px; background: linear-gradient(to right, rgba(0,0,0,0) 78%, #070a14 100%)`) so the video melts naturally into the dark right panel without a harsh vertical seam.
- **Right Half (`960 → 1920px`):** Deep obsidian panel (`radial-gradient(ellipse at 50% 30%, #111827 0%, #070a14 70%)`), padded `86px 76px 190px 64px` (keeping bottom clear for subtitles).
  - Top eyebrow badge (`var(--accent-highlight)`).
  - **Card A (Negative / Muted / Before):** Crimson tinted border (`rgba(239,68,68,0.65)`), status pill (`MUTED ✕` / `BEFORE`), live waveform bars that flatten to `8px` at the exact mute timestamp.
  - **Card B (Active / Solution / After):** Gold/brand tinted border (`var(--accent-highlight)`), status pill (`ACTIVE ✓` / `AFTER`), lively animated bars (`14 + Math.abs(Math.sin(t * 8.5 + i * 0.55)) * 46` px), plus an emerald confirmation badge popping in at the punchline.

---

## 2. OpenFilm Video Determinism Rule (Mandatory)

Never use CSS `transform: translateX(-480px)` on `<video>` elements inside OpenFilm (can cause seek mismatch or clipping in Chromium/ffmpeg compositing).

Instead, pre-crop & pad the Talking-Head clip to `1920×1080` with the host centered in the left half:
```bash
ffmpeg -y -i assets/th2_synced.mp4 \
  -vf "crop=960:1080:480:0,pad=1920:1080:0:0:color=0x070a14" \
  -an -c:v libx264 -profile:v main -level 4.0 -g 15 -crf 18 -pix_fmt yuv420p -movflags +faststart \
  assets/th2_left_16x9.mp4
```
Then place it in `film.html` with plain `class="cover"`.

---

## 3. SFX Sync Map

- Scene entry cut → `shutter.mp3` (`0.04s` before cut)
- Card A entrance → `popup.mp3`
- Mute / switch-off beat → `click.mp3` (`volume: 0.48`)
- Card B entrance → `popup.mp3`
- Confirmation badge / punchline → `stabilo.mp3`
