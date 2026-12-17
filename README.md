# explainer-skill-1

A modular **OpenFilm** video creation & editing skill (`9:16` vertical & `16:9` horizontal, 30fps) for AI-assisted explainers and tech/editorial videos. Combine **high-retention scriptwriting**, **realistic AI Talking-Head generation (`gflow`) + filmic color grading**, **pluggable subtitle engines** (`subtitle-kinetiq-1`, zero-jitter 2x Canvas `negative-kinetiq`), **composable visual modules** (`v1-list-carousel-3d`, `v4-editorial-proof`), and **zero-ducking 1-frame SFX sync** in any sequence you want.

---

## 0. High-Retention Scriptwriting (`scriptwriting`)

Start with a calm, credible, TTS-ready spoken script before generating footage or visuals:
- **Zero fluff at second `0.0`:** Drop straight into a relatable scenario with concrete stakes (never *"Halo guys..."*).
- **7-Part Narrative Arc:** Hook + Concrete Stakes → Credibility Anchor → Retention Lock (Open Loop / Roadmap) → Operational Steps → Guardrails → Optional Soft-Sell Bridge → Protection-Based Share CTA.
- **TTS & Subtitle Rhythm:** Short 5–12 word sentences with clean breath pauses ready for `gflow voice tts` + kinetic subtitles.

📖 Full guide & QA checklist: **[`skills/explainer-skill-1/modules/scriptwriting.md`](skills/explainer-skill-1/modules/scriptwriting.md)**

---

## 1. Realistic Talking-Head Generation (`gflow`) + Filmic Color Grading

Before editing, generate documentary-realistic, non-glossy Talking-Head clips (zero camera, zero mic, zero plastic AI skin) using Google Flow via [**`gflow-cli`**](https://github.com/ffroliva/gflow-cli) + unified TTS lip-sync + filmic grading:

1. **Character & Multi-Angle Identity (`0` credits):**
   - Disable Flow's new Agent Mode in Flow Settings once per account so the classic composer is active.
   - Register your character once with `gflow character create`, then pass **4 real multi-angle `--ref` photos** (`open-mouth`, `smile/teeth`, `left-profile`, `right-profile`) + optional **cropped outfit `--ref`** (`≤ 7` refs total).
2. **Anti-AI-Gloss Prompt Locks (`omni-1.2-flash`, `4–10s`, `720p`):**
   - Lock `50mm natural perspective`, `flat diffused natural overcast daylight`, `matte dry natural skin texture`, `real skin pores`, `real teeth`, `zero beautification`, `strictly no on-screen text/watermark/equipment`.
   - **Hard-ban words:** never write `camera`, `tripod`, `HDR`, `cinematic gloss`, `oily`, or `beauty filter`.
3. **Smart Lip-Sync (Still vs. Walking):**
   - Synthesize **1 continuous TTS voiceover** (e.g. Gemini TTS `Schedar`, `1.00×` natural for 15–45s vlogs or `1.15×` for 60–95s explainers).
   - **Standing-still shots:** word-level piecewise Whisper lip-sync (trimming initial Omni inhale).
   - **Walking / moving-background shots:** 2–3 smooth clause-level anchors (`silencedetect`, uniform speed `~1.15×–1.28×`) so strides & bokeh never stutter.
4. **Filmic Color Grading + Optical Vignette (`ffmpeg`):**
   - Apply subtle teal-slate shadow / warm-skin balance + contrast + optical vignette (`vignette=angle=PI/5.2`) at `30fps`.

📖 Full step-by-step commands & filtergraph: **[`skills/explainer-skill-1/modules/gflow-talking-head.md`](skills/explainer-skill-1/modules/gflow-talking-head.md)**

---

## 2. Subtitle Preview — `subtitle-kinetiq-1`

![subtitle-kinetiq-1 preview](examples/subtitle-kinetiq-1-preview.gif)

▶ **[Watch / Download Full 1080×1920 HD Demo with Audio (`examples/subtitle-kinetiq-1-demo.mp4`)](examples/subtitle-kinetiq-1-demo.mp4)**

*100% Talking-Head (`gflow` multi-location: mountain → city walking → riverbank) with filmic color grading, cinematic radial vignette, Soft Float-Up Blur-In kinetic typography, `Instrument Serif` gold hero numbers (`25K`), crimson pills & headroom ribbon, dim-blur closing emphasis, and `snapZoom`.*

📖 Full spec: **[`skills/explainer-skill-1/subtitles/kinetiq-1.md`](skills/explainer-skill-1/subtitles/kinetiq-1.md)**

---

## 2B. Subtitle Preview — `negative-kinetiq`

![negative-kinetiq preview](examples/negative-kinetiq-preview.gif)

▶ **[Watch / Download Full 1920×1080 HD Demo with Audio (`examples/negative-kinetiq-demo.mp4`)](examples/negative-kinetiq-demo.mp4)**

*Full-color 16:9 Talking-Head (`gflow` locked room, 1 camera direction per shot: smooth zoom-out → pan-right → return center) with **negative-tone (`mix-blend-mode: difference`)** `Inter` 500 per-letter typing + `Instrument Serif` italic accents rendered via a **zero-jitter 2x Offscreen Canvas** engine and zero-ducking `laptop_typing` + `click_enter` SFX.*

📖 Full spec: **[`skills/explainer-skill-1/subtitles/negative-kinetiq.md`](skills/explainer-skill-1/subtitles/negative-kinetiq.md)**

---

## 3. Visual Preview — `v1-list-carousel-3d`

![v1-list-carousel-3d preview](examples/v1-carousel-3d-preview.gif)

▶ **[Watch / Download Full 1080p HD Demo with Audio (`examples/v1-carousel-3d-demo.mp4`)](examples/v1-carousel-3d-demo.mp4)**

*Obsidian Liquid-Glass Bento cards in a 3D Center-Stage Carousel (`Center → Left`, `Center → Right`, `Stay Center`) over a Bright Studio White stage, with real official brand logos and 1-frame-exact `easeOutExpo` SFX sync.*

📖 Full spec: **[`skills/explainer-skill-1/modules/v1-list-carousel-3d.md`](skills/explainer-skill-1/modules/v1-list-carousel-3d.md)**

---

## 3B. Visual Preview — `v4-editorial-proof`

![v4-editorial-proof preview](examples/v4-editorial-proof-preview.gif)

▶ **[Watch / Download Full 1920×1080 HD Demo with Audio (`examples/v4-editorial-proof-demo.mp4`)](examples/v4-editorial-proof-demo.mp4)**

*Warm editorial magazine-paper (`#F5F0E6 → #E2D9C9`) proof showcase for real tweets, benchmark tables, and document citations — featuring non-stop `easeOutExpo` zoom & creep (zero dead frames), single-focal-point macro pans, and 1-pixel ruler-verified yellow multiply stabilos.*

📖 Full spec: **[`skills/explainer-skill-1/modules/v4-editorial-proof.md`](skills/explainer-skill-1/modules/v4-editorial-proof.md)**

---

## Composable Architecture (Mix Any Sequence!)

Every layer is independent — run **100% Talking-Head + any subtitle style (`subtitle-kinetiq-1` or `negative-kinetiq`)**, or **freely combine** Talking-Head, subtitles, and visual modules (`v1-list-carousel-3d`, `v4-editorial-proof`, etc.) in whatever order fits your script:

```text
skills/explainer-skill-1/
├── SKILL.md                        # Director: 5-layer contract, sequence composer, SFX sync, QA
├── themes.md                       # Brand Theme Tokens (CSS variables + 5 presets + Custom Brand)
├── assets/sfx/                     # Bundled CC0 SFX (from wyzowl/sfx-kit) with exact sync points
├── subtitles/
│   ├── kinetiq-1.md                # Ready: Kinetiq-1 editorial kinetic typography + vignette
│   └── negative-kinetiq.md         # Ready: Negative-tone difference-blended 2x Canvas per-letter typing
└── modules/
    ├── scriptwriting.md            # Ready: High-retention VO scriptwriting & 7-part narrative arc
    ├── gflow-talking-head.md       # Ready: Realistic gflow generation + Smart Lip-Sync + Color Grading
    ├── v1-list-carousel-3d.md      # Ready: Obsidian Liquid-Glass 3D Center-Stage Carousel
    └── v4-editorial-proof.md       # Ready: Warm Paper Tweet/Benchmark Proof + 1-Pixel Yellow Stabilos
```

### Modules & Subtitles Roadmap
- **Core Production:**
  - ✅ **`scriptwriting`** — High-retention VO scriptwriting (7-part arc, TTS rhythm, copy-paste phrases, protection-based CTA)
  - ✅ **`gflow-talking-head`** — Realistic `gflow` Talking-Head + wardrobe lock + Smart Still-vs-Walking Lip-Sync + Filmic Color Grading
- **Pluggable Subtitles (`subtitles/`):**
  - ✅ **`subtitle-kinetiq-1`** — Mixed-scale center-chest kinetic typography, gold hero numbers, crimson ribbon, dim-blur closing
  - ✅ **`negative-kinetiq`** — Negative-tone (`mix-blend-mode: difference`) per-letter typing + italic serif accents via zero-jitter 2x Canvas + `laptop_typing` & `click_enter` SFX
  - 🔜 **`subtitle-cinema-clean`** — Minimalist movie-style lower-third subtitles for film series & trailers
  - 🔜 **`subtitle-karaoke-pop`** — Fast word-by-word active-highlight captions
- **Visual Modules (`modules/`):**
  - ✅ **`v1-list-carousel-3d`** — 3D Center-Stage Carousel (`Center → Left`, `Center → Right`, `Stay Center`) with real official logos & 1-frame `easeOutExpo` SFX sync
  - 🔜 **`v2-compare-split`** — High-craft comparison / before-after module
  - 🔜 **`v3-flow-pipeline`** — Animated input → process → output pipeline
  - ✅ **`v4-editorial-proof`** — Warm editorial paper tweet/benchmark table proof with non-stop `easeOutExpo` zoom & 1-pixel yellow multiply stabilos
  - 🔜 **`v5-impact-kinetic`** — High-impact kinetic typography & big-number callouts

## Install

```bash
npx skills add Taqiyaoezanik/explainer-skill-1
```

Or copy `skills/explainer-skill-1/` into your agent's skills directory (`~/.agents/skills/explainer-skill-1/`).

## Requirements

- [OpenFilm](https://openfilm.dev) (`npx -y openfilm@latest`)
- `ffmpeg` / `ffprobe`
- Local Whisper (`whisper-ctranslate2`) for word-level timestamps & lip-sync
- Optional: [`gflow-cli`](https://github.com/ffroliva/gflow-cli) (Google Flow CLI) + ElevenLabs (`eleven_v4`) / Gemini TTS for no-camera Talking-Head & VO generation

## License

MIT
