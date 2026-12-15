# Amend. Web Template

A lean, zero-dependency static site template inspired by Swiss typography and GNOME / Cutefish surfaces. Designed for instant first paint, high contrast, full-width breathing room, and native light/dark mode.

## Quick Start

1. **Add a new page to this site:** Copy `TEMPLATE.html` to `your-page.html` and edit the `<main>` sections.
2. **Reuse on a brand-new project:** Copy `TEMPLATE.html`, `styles.css`, and `assets/favicon.svg` (plus `assets/logo-wordmark.svg` if needed).
3. **Preview locally:**
   ```bash
   python3 -m http.server 8000
   ```

## Design Tokens (`styles.css`)

All colors, radii, and spacing live in `:root` (light default) and `html[data-theme="dark"]`:

| Token | Light | Dark | Role |
| :--- | :--- | :--- | :--- |
| `--bg` | `#ffffff` | `#0f0f12` | Page canvas |
| `--surface` | `#f4f4f6` | `#18181d` | Subtle panels, buttons, nav pills |
| `--surface-card` | `#fafafa` | `#16161b` | Project & archive cards |
| `--ink` | `#0a0a0a` | `#f7f7f9` | Primary headings & bold ink |
| `--ink-body` | `#18181b` | `#e4e4e9` | Body copy (`weight: 500`) |
| `--muted` | `#4a4a52` | `#a1a1ad` | Secondary labels & metadata |
| `--line` | `#e4e4e8` | `#272730` | Hairline borders |
| `--px-green` | `#2ec225` | `#2ec225` | Primary brand accent (dot & icon tile) |

Secondary pixel accents (`--px-cyan`, `--px-purple`, `--px-yellow`, `--px-red`) are used sparingly on `.px` 8×8px section markers.

## Layout Primitives

- **`.wrap`** — Full-width fluid container (`max-width: 1680px`, responsive side padding `clamp(24px, 4.5vw, 72px)`).
- **`.page-head`** — Clean subpage header with `.page-kicker`, `.page-title`, and `.page-sub`.
- **`.section`** — Hairline-divided 2-column Swiss row (left `.section-label`, right `.section-body` with `.lede`).
- **`.prose-grid`** — 2-column balanced text flow on wide screens, 1-column on mobile.
- **`.projects-grid` + `.project-card`** — 2-column rounded cards with `.project-head`, `.badges` (`.badge`, `.badge-live`), and `.project-foot`.
- **`.belief-list`** — 3-column highlighted summary tiles.
- **`.link-list`** — Rounded full-width action rows with right arrow hover nudge.
- **`.btn` / `.btn-primary` / `.btn-sm`** — Pill-rounded tactile buttons.

## Dark Mode & Brand Assets

- **Zero-FOUC dark mode:** A 1-line inline `<script>` in `<head>` reads `localStorage.getItem('amend-theme')` before first paint, and `#theme-toggle` toggles `data-theme="dark"` on `<html>`.
- **Inline SVG logo & icon:** Both the **Kintsugi Grid** icon (`assets/favicon.svg`) and **Single-Accent Dot** wordmark (`assets/logo-wordmark.svg`) use `currentColor`, so they adapt automatically to light/dark mode with zero extra image requests.
