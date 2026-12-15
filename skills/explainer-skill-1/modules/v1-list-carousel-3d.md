# Visual Module V1 — 3D Center-Stage Carousel (`v1-list-carousel-3d`)

**Best for:** Lists, 3-step workflows, tool stacks, pros/cons breakdowns, or any sequential 3-point explanation.

---

## 1. Spatial Layout & Structure (`1920×1080`)

- **Stage:** Bright or dark themed stage (`var(--bg-stage)`) + `64px` subtle grid + centered blurred ambient orb (`filter: blur(110px)`, `opacity: 0.28`) that shifts color to match the active card (`--accent-secondary` → `--accent-primary` → `--accent-tertiary`).
- **Header (`top: 44px`, centered):**
  - Eyebrow pill (`background: var(--accent-primary)`, uppercase `18px` ExtraBold).
  - Big bold display headline (`font-family: var(--font-display)`, `68px`, `-0.04em` tracking) with `var(--accent-primary)` keyword accent.
  - 3-dot expanding progress bar (`64px` active colored pill vs `24px` inactive dot).
- **3D Carousel Container:** `perspective: 1700px; transform-style: preserve-3d;`
- **Hero Card Geometry (`680×520px`, centered at `top: 55%`, `margin-top: -260px`):**
  - Liquid-glass obsidian surface (`var(--card-bg)`), `border-radius: 34px`, top specular rim (`inset 0 1.5px 0 rgba(255,255,255,0.28)`), diagonal animated glass sheen sweep.
  - **Header row:** `84×84px` obsidian squircle (`border-radius: 22px`) holding the **real official brand logo** + `50px` title + mono subtitle + `01 / 03` pill.
  - **Body:** 2 sleek **Bento sub-tiles** (`grid-template-columns: 1fr 1fr; gap: 16px`) — never plain bullet lists.
  - **Footer:** Dark monospace command/status strip (`background: rgba(3,5,10,0.74)`).

---

## 2. Exact Choreography (`Center → Left`, `Center → Right`, `Stay Center`)

Given 3 beat timestamps `t1`, `t2`, `t3` and `easeOutExpo(x) = x === 1 ? 1 : 1 - Math.pow(2, -10 * x)`:

- **Card 1 (`t >= t1`):**
  - Enters **CENTER** (`x: 0, y: 52→0, scale: 0.90→1.05, blur: 14→0px`).
  - At `t2`: glides smoothly **LEFT** (`x: 0→-610px, scale: 1.05→0.78, rotateY: 0→+14deg, opacity: 1→0.56, blur: 0→1.8px`, `z-index: 6`).
- **Card 2 (`t >= t2`):**
  - Enters **CENTER** (`x: 0, y: 65→0, scale: 0.88→1.05, blur: 14→0px`, `z-index: 16`).
  - At `t3`: glides smoothly **RIGHT** (`x: 0→+610px, scale: 1.05→0.78, rotateY: 0→-14deg, opacity: 1→0.56, blur: 0→1.8px`, `z-index: 7`).
- **Card 3 (`t >= t3`):**
  - Enters **CENTER** (`x: 0, y: 65→0, scale: 0.88→1.05, blur: 14→0px`, `z-index: 18`) and **STAYS CENTER**, flanked symmetrically by Card 1 (left) and Card 2 (right).
- **Idle Breathing:** Add `Math.sin(t * 2.1 + phase) * 5` px vertical float to all 3 cards so nothing feels static.
- **Glass Sheen:** Sweep a skewed `240px` translucent highlight across each card `0.12s` after it enters center.

---

## 3. SFX Sync Map

- `t1` → `popup.mp3` (`#t=0,0.36`, volume `0.46`)
- `t2` → `whoosh.mp3` (`#t=0,0.28`, volume `0.50`)
- `t3` → `whoosh.mp3` (`#t=0,0.28`, volume `0.50`)
- Key phrase highlight → `stabilo.mp3` (`#t=0,0.44`, volume `0.48`, fired `0.03s` before sweep start)
