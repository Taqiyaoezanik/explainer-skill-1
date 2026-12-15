# Brand Theme Tokens (`themes.md`)

All visual modules in `modules/` MUST read colors and fonts from CSS custom properties (`:root`) instead of hardcoding brand colors. This allows any creator or channel to use the same motion choreography with a distinct brand identity.

---

## 1. Required CSS Token Contract

Define these tokens in `:root` at the top of `overlay.html`:

```css
:root {
  /* Stage & Surfaces */
  --bg-stage: radial-gradient(ellipse at 50% 34%, #ffffff 0%, #f1f3f8 58%, #dce2ed 100%);
  --grid-line: rgba(15, 23, 42, 0.038);
  --card-bg: linear-gradient(155deg, rgba(24, 30, 48, 0.90) 0%, rgba(11, 14, 24, 0.96) 100%);
  --card-border: rgba(255, 255, 255, 0.16);
  --card-text: #f8fafc;
  --card-muted: rgba(203, 213, 225, 0.74);

  /* Brand Accents */
  --accent-primary: #dc2626;      /* Eyebrow pill, header keyword, active dot */
  --accent-secondary: #2563eb;    /* Secondary step/card rim & glow */
  --accent-tertiary: #059669;     /* Success / final card rim & glow */
  --accent-highlight: #ffd447;    /* Gold stabilo sweep & dark-stage active word */

  /* Typography */
  --font-display: 'Space Grotesk', system-ui, sans-serif;
  --font-body: 'Plus Jakarta Sans', system-ui, sans-serif;
  --font-mono: 'JetBrains Mono', monospace;

  /* Subtitles */
  --sub-text-light: #334155;
  --sub-active-light: var(--accent-primary);
  --sub-text-dark: rgba(255, 255, 255, 0.92);
  --sub-active-dark: var(--accent-highlight);
}
```

---

## 2. Built-In Brand Presets

Choose one preset if the user does not supply custom brand colors:

| Preset | Best For | `--bg-stage` Base | `--accent-primary` | `--accent-highlight` | Display Font |
|---|---|---|---|---|---|
| **1. Crimson Studio** *(default)* | Tech, AI, Creator Explainers | Bright Studio White (`#ffffff → #dce2ed`) | `#dc2626` (Crimson) | `#ffd447` (Gold) | `Space Grotesk` |
| **2. Ocean Tech** | SaaS, DevTools, Fintech | Cool Ice White (`#f8fbff → #dbeafe`) | `#2563eb` (Cobalt) | `#38bdf8` (Sky) | `Space Grotesk` |
| **3. Emerald Clean** | Health, Finance, Productivity | Crisp Mint White (`#f7fef9 → #d1fae5`) | `#059669` (Emerald) | `#fde047` (Yellow) | `Plus Jakarta Sans` |
| **4. Warm Editorial** | Essays, History, Business | Warm Cream Paper (`#faf8f4 → #e7e2d8`) | `#b91c1c` (Editorial Red) | `#f59e0b` (Amber) | `Instrument Serif` + `Plus Jakarta Sans` |
| **5. Noir Gold** | Luxury, Crypto, Deep Tech | Deep Obsidian (`#111827 → #03050a`) | `#f59e0b` (Amber Gold) | `#ffd447` (Gold) | `Space Grotesk` |

---

## 3. Custom Brand Auto-Adapt Rule

When a user provides their own brand color (HEX), logo, or website:
1. Set `--accent-primary` to their main brand color.
2. Keep `--card-bg` high-contrast against `--bg-stage` (dark obsidian cards on light stages, or crisp light/elevated glass cards on dark stages).
3. Ensure subtitle contrast ratio stays `≥ 7:1` against the active stage background.
