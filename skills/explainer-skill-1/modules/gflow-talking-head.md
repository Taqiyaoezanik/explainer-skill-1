# Core Module: Realistic Talking-Head Generation (`gflow`) + Smart Lip-Sync + Filmic Color Grading

Generate documentary-realistic, non-glossy AI Talking-Head clips (no camera, no mic, no plastic AI skin) via Google Flow using [**`gflow-cli`**](https://github.com/ffroliva/gflow-cli) (`gflow video r2v --model omni-1.2-flash`), lock lip-sync to a single unified TTS voiceover, and apply a clean filmic color grade + optical vignette. Works for both **9:16 vertical** and **16:9 horizontal** compositions.

---

## 1. Character Identity & Wardrobe Setup (0 Video Credits)

1. **Disable Flow Agent Mode once per account:** Open Google Flow Settings (`Settings` / `Setelan`) and toggle **OFF** the new Agent Mode so the classic media composer is active. Flow persists this across reloads.
2. **Create a Reusable Flow Character Entity (`0` credits):**
   ```bash
   gflow character create \
     --project <YOUR_PROJECT_ID> \
     --name <YOUR_CHARACTER_NAME> \
     --image /path/to/front_neutral.jpg \
     --body-image /path/to/medium_body.jpg \
     --voice Schedar
   ```
3. **Prepare 4 Multi-Angle Real Reference Photos** (for natural mouth, teeth, and head-turn realism):
   - `open_mouth.jpg` (speaking / open mouth)
   - `natural_smile.jpg` (natural smile showing real teeth)
   - `left_profile.jpg` (left side profile)
   - `right_profile.jpg` (right side profile)
4. **Optional Custom Wardrobe Lock (5th `--ref`):**
   Crop an outfit photo cleanly so only the subject and outfit appear (no extra people on the edges) and pass it as an extra `--ref` (`omni-1.2-flash` accepts up to **7 references** total).

---

## 2. Anti-AI-Gloss Prompt Locks (Non-Negotiable)

- **Mandatory Positive Locks:**
  - `Unedited vertical 9:16 [or horizontal 16:9] medium waist-up shot with natural 50mm perspective and zero wide-angle distortion.`
  - `Generous 30% open headroom above the top of the head so the face sits cleanly in the upper-middle of the frame.`
  - `flat diffused natural overcast daylight` (clean, neutral base that grades beautifully).
  - `Preserve exact real face, real skin pores, and real teeth of @<YOUR_CHARACTER_NAME> with zero beautification and zero AI smoothing, matte dry natural skin texture, documentary realism.`
  - `Pure clean footage with strictly no on-screen text, no captions, no subtitles, no watermark, and no equipment in foreground.`
- **Hard-Ban Words (NEVER include in prompts):**
  - `camera`, `tripod` (Omni 1.2 Flash literally renders a DSLR on a tripod in front of the host!)
  - `HDR`, `cinematic lighting`, `cinematic gloss`, `studio rim light`, `dramatic contrast`, `glossy`, `oily`, `sweaty`, `beauty filter`, `airbrushed`.

### `gflow` CLI Invocation
```bash
xvfb-run -a gflow video r2v "<PROMPT>" \
  --project <YOUR_PROJECT_ID> \
  --model omni-1.2-flash \
  --aspect 9:16 \
  --duration 8 \
  --resolution 720p \
  --reference-entity <YOUR_CHARACTER_ENTITY_ID> \
  --reference-entity-name <YOUR_CHARACTER_NAME> \
  --ref /path/to/open_mouth.jpg \
  --ref /path/to/natural_smile.jpg \
  --ref /path/to/left_profile.jpg \
  --ref /path/to/right_profile.jpg \
  --ref /path/to/outfit_ref.jpg \
  --out-file assets/th1_raw.mp4 --json
```
- Keep `--duration` between **`4` and `10` seconds** per clip for the sharpest facial consistency and tightest lip-sync.
- Never blindly auto-retry on `TransportTimeoutError` (`charged: maybe`) — check your Flow project or `gflow credits` first.

---

## 3. Unified TTS Voiceover & Smart Lip-Sync (Still vs. Walking)

Never mix raw Flow room-reverb audio across clips — synthesize **1 continuous TTS voiceover** (e.g. Gemini TTS `Schedar` at **`1.00×`** natural speed for 15–45s vlogs/stories, or **`1.15×`** for dense 60–95s explainers), placed at `at="0.18"` in `film.html`.

Run both **Whisper word timestamps** (`whisper-ctranslate2 --model small --word_timestamps True --output_format json`) and **`ffmpeg silencedetect`** (`silencedetect=n=-30dB:d=0.15`) on the master VO and every raw Omni clip:

| Shot Type | Lip-Sync Strategy | Why |
|---|---|---|
| **Standing-Still Shot** (mountain, studio, riverbank) | **Word-level piecewise anchors** `(omni_t, target_local_t)` + trim any initial Omni inhale silence before word 1 | Locks every syllable dead-on to VO without late-start-then-rush drift |
| **Walking / Moving-Background Shot** (city sidewalk, tracking) | **2–3 smooth clause-level anchors** aligned to `silencedetect` clause starts/ends (uniform speed `~1.15×–1.28×`) | Prevents walking strides & moving background bokeh from stuttering |

---

## 4. Filmic Color Grading + Optical Vignette (`ffmpeg`)

Bake this clean, realistic film grade into every muted (`-an`) `30fps` talking-head clip (`1080×1920` for 9:16, or `1920×1080` for 16:9):

```text
scale=1080:1920:flags=lanczos,
eq=contrast=1.10:brightness=-0.02:saturation=1.14:gamma=0.97,
colorbalance=rs=-0.035:gs=0.01:bs=0.045:rm=0.02:gm=0.00:bm=-0.02:rh=0.035:gh=0.01:bh=-0.03,
unsharp=5:5:0.35:5:5:0.0,
vignette=angle=PI/5.2
```

- **Encode flags (OpenFilm-safe):** `-c:v libx264 -profile:v main -level 4.0 -g 15 -crf 17 -pix_fmt yuv420p -movflags +faststart`.
- **Dynamic Split (`a/b`):** Split steady clips into `_a.mp4` (steady) and `_b.mp4` (Expo-Out `snapZoom` `1.0 → 1.11`, `cubic-bezier(0.16, 1, 0.3, 1)`, `transform-origin: 50% 42%`).
- **Duration Clamp Guardrail:** Always check exact durations via `ffprobe` and clamp every `#t=0,X` in `film.html` slightly inside the actual file duration so Chromium never throws a decode error.
