# explainer-skill-1

A modular **16:9 (`1920×1080`, 30fps)** OpenFilm explainer video editing skill built on a **5-layer architecture** — separating **Visual Modules** from **Brand Theme Tokens** so multiple creators and channels can mix visual styles without looking identical.

## Visual Preview — `v1-list-carousel-3d`

![v1-list-carousel-3d preview](examples/v1-carousel-3d-preview.gif)

▶ **[Watch / Download Full 1080p HD Demo with Audio (`examples/v1-carousel-3d-demo.mp4`)](examples/v1-carousel-3d-demo.mp4)**

*Obsidian Liquid-Glass Bento cards in a 3D Center-Stage Carousel (`Center → Left`, `Center → Right`, `Stay Center`) over a Bright Studio White stage, with real official brand logos and 1-frame-exact `easeOutExpo` SFX sync.*

## Architecture

```text
skills/explainer-skill-1/
├── SKILL.md                      # Director: 5-layer contract, beat mapping, motion physics, SFX sync, QA
├── themes.md                     # Brand Theme Tokens (CSS variables + 5 presets + Custom Brand auto-adapt)
├── assets/sfx/                   # Bundled CC0 SFX (from wyzowl/sfx-kit) with exact sync points
└── modules/
    └── v1-list-carousel-3d.md    # Ready: Obsidian Liquid-Glass 3D Center-Stage Carousel
```

### Visual Modules Roadmap
- ✅ **`v1-list-carousel-3d`** — 3D Center-Stage Carousel (`Center → Left`, `Center → Right`, `Stay Center`) with real official logos & 1-frame `easeOutExpo` SFX sync
- 🔜 **`v2-compare-split`** — High-craft comparison / before-after module (in design)
- 🔜 **`v3-flow-pipeline`** — Animated input → process → output pipeline
- 🔜 **`v4-proof-showcase`** — 3D tilted UI / screenshot / editorial proof showcase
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
- Optional: `gflow` CLI (Google Flow) + Gemini TTS for no-camera Talking-Head & VO generation

## License

MIT
