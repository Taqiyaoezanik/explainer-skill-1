# explainer-skill-1

An Agent Skill for producing **horizontal 16:9 (`1920×1080`, 30fps)** explainer videos in **OpenFilm** using:

- **Obsidian Dark Liquid-Glass Bento Cards** over a **Bright Studio White** stage
- **3D Center-Stage Carousel Choreography** (Card 1 Center → Left, Card 2 Center → Right, Card 3 stays Center with depth-of-field blur & gentle breathing motion)
- **Big Red-Accent `Space Grotesk` Editorial Headers**
- **Real Official Brand Logos** (non-hallucinated, fetched from official sites / Iconify)
- **1-Frame-Exact `easeOutExpo` SFX Sync** (`whoosh`, `popup`, `stabilo`, `shutter`)
- **Realistic Anti-AI-Gloss Talking-Head** (`gflow` / Google Flow `omni-1.2-flash`) lip-synced word-by-word via **Whisper** onto a single unified TTS voiceover

## Install

Using the `skills` CLI:

```bash
npx skills add Taqiyaoezanik/explainer-skill-1
```

Or copy `skills/explainer-skill-1/` directly into your agent's skills directory (`~/.agents/skills/explainer-skill-1/`).

## Requirements

- [OpenFilm](https://openfilm.dev) (`npx -y openfilm@latest`)
- `ffmpeg` / `ffprobe`
- Local Whisper (`whisper-ctranslate2`) for word-level timestamps & lip-sync
- Optional: `gflow` CLI (Google Flow) + Gemini TTS for no-camera Talking-Head & VO generation

## License

MIT
