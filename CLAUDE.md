# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository overview

This repository contains a single self-contained file: `mediakit2026` — a static HTML media kit for **Coach Caio** (Caio Amorim), an indoor cycling coach and content creator based in Brazil. The file has no `.html` extension but is a valid HTML document. There is no build system, package manager, or external tooling.

## Development workflow

To preview changes, serve the file locally with any static HTTP server:

```bash
python3 -m http.server 8080
# then open http://localhost:8080/mediakit2026
```

Alternatively open the file directly in a browser (`file:///…/mediakit2026`), though a local server avoids any file-protocol restrictions.

There are no build, lint, or test commands — all code is authored directly in the single file.

## File architecture

`mediakit2026` is structured in three inline blocks inside one HTML document:

1. **`<style>` (lines ~12–1559)** — All CSS, including design tokens, component styles, and responsive breakpoints (768 px tablet, 480 px mobile).
2. **HTML body (lines ~1560–2244)** — Sequential sections rendered top-to-bottom; no JavaScript framework or templating.
3. **`<script>` (lines ~2246–2313)** — Vanilla JS for runtime effects, placed before `</body>`.

### Page sections (in order)

| Comment anchor | `sec-tag` label | Content |
|---|---|---|
| `<!-- NAV -->` | — | Fixed navigation with brand identity |
| `<!-- HERO -->` | — | Full-viewport hero with animated KPI strip |
| `<!-- BIO -->` | 01 — Quem é | Creator bio, social card, platform data |
| `<!-- REELS -->` | 02 — Poder dos reels | Top reel performance cards |
| `<!-- METRICS -->` | 03 — Métricas verificadas | Reach stats, bar charts |
| `<!-- AUDIENCE -->` | 04 — Audiência | Demographic audience cards |
| `<!-- COMBINED POWER -->` | — | Cross-platform aggregated stats |
| `<!-- TIKTOK -->` | — | TikTok top videos |
| `<!-- POSITIONING -->` | — | Brand positioning (Onlyness + Sparkline) |
| `<!-- PARTNERSHIPS -->` | — | Pricing tiers (Hormozi Grand Slam structure) |
| `<!-- CTA -->` | — | Call-to-action |
| `<!-- FOOTER -->` | — | Footer with credits |
| WhatsApp float | — | Fixed bottom-right CTA button |

## Design system

All visual tokens live in `:root` CSS custom properties:

- **Colors**: `--c-black` (bg), `--c-white` / `--c-white-dim` / `--c-white-faint` (text), `--c-lime` `#CAFF00` (primary accent), `--c-red` `#FF3131` (secondary accent). Platform-specific: `--c-tiktok`, `--c-total` (amber, for cross-platform totals).
- **Typography**: `--f-display` (Barlow Condensed — headings), `--f-body` (Barlow — body copy), `--f-mono` (JetBrains Mono — labels, tags, stats).
- **Spacing**: `--space-xs` through `--space-2xl`, most using `clamp()` for fluid scaling.
- **Easing**: `--ease-out` and `--ease-spring` reused across transitions.

## JavaScript animation patterns

Four IntersectionObserver-driven patterns, all in the single `<script>` block:

- **Scroll reveal**: Elements with `[data-reveal]` start hidden (`opacity:0; transform:translateY(28px)`); the observer adds class `.in` on intersection. Variants: `[data-reveal="left"]` and `[data-reveal="scale"]`. Stagger via `[data-delay="1"–"5"]`.
- **Counter animation**: Elements with `[data-count="<number>"]` and optional `[data-sfx="<suffix>"]` count up with an easeOut cubic curve over 2 s on first intersection.
- **Bar animation**: Elements with `[data-bar]` receive class `.in` at 30% intersection to trigger CSS width transitions.
- **Parallax**: The `.hero-title` translates at `scrollY * 0.1` each animation frame.

The custom cursor (`.cur-ring` / `.cur-dot`) is implemented but **disabled** via `display:none !important` in CSS — leave those rules in place.

## Content language

All user-facing text is in **Brazilian Portuguese**. Keep any new copy consistent with the existing register (direct, aspirational, fitness/creator space vocabulary).

## Images and assets

All images (logo, profile photo, reel thumbnails) are embedded as `data:image/…;base64,…` URI strings directly in the HTML. To update an image, replace the entire base64 string in-place.
