# explainer-skill-1

A modular **16:9 (`1920×1080`, 30fps)** OpenFilm explainer video editing skill built on a **5-layer architecture** — separating **Visual Modules** from **Brand Theme Tokens** so multiple creators and channels can mix visual styles without looking identical.

## Architecture

```text
skills/explainer-skill-1/
├── SKILL.md                      # Director: 5-layer contract, beat mapping, motion physics, SFX sync, QA
├── themes.md                     # Brand Theme Tokens (CSS variables + 5 presets + Custom Brand auto-adapt)
└── modules/
    ├── v1-list-carousel-3d.md    # Ready: Obsidian Liquid-Glass 3D Center-Stage Carousel
    └── v2-compare-split.md       # Ready: Split-Screen Host + Live Comparison Panel
```

### Visual Modules Roadmap
- ✅ **`v1-list-carousel-3d`** — 3D Center-Stage Carousel (`Center → Left`, `Center → Right`, `Stay Center`) with real official logos & 1-frame `easeOutExpo` SFX sync
- ✅ **`v2-compare-split`** — Split-Screen Talking-Head + live before/after or audio-track comparison panel
- 🔜 **`v3-flow-pipeline`** — Animated input → process → output pipeline
- 🔜 **`v4-proof-showcase`** — 3D tilted UI / screenshot / editorial proof showcase with live scanner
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
