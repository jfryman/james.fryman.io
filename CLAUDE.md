# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Personal website for James Fryman — a Hugo static site with a custom "terminal" theme featuring a vim-inspired splash page with interactive command input, QBasic-style menubar, and switchable color themes (Green Screen, QBasic, Solarized Dark/Light).

## Development Commands

```bash
# Local dev server (includes draft content)
hugo server -D
# Then open http://localhost:1313

# Production build
hugo --minify

# Build resume in all formats (requires yq, pandoc, xelatex)
bash scripts/build-resume-formats.sh
```

## Deployment

Push to `main` triggers GitHub Actions (`.github/workflows/hugo.yml`) which builds and deploys to GitHub Pages. CI installs Hugo 0.140.2 (extended), pandoc, texlive-xetex, and yq.

## Architecture

### Theme: `themes/terminal/`

All layout and design lives in the custom `terminal` theme (not a git submodule — it's committed directly):

- `layouts/index.html` — Homepage: vim splash page with ASCII art logo, `:command` input, QBasic menubar, theme switcher, and all associated CSS/JS inline in a single file
- `layouts/_default/baseof.html` — Base template: loads JetBrains Mono font, `/css/style.css`, `/js/theme-switcher.js`
- `layouts/resume/single.html` — Resume page (rendered from `content/resume.md`)
- `layouts/contact/single.html`, `layouts/projects/` — Section-specific layouts

### Content & Data

- `content/resume.md` — Resume content (rendered as HTML page)
- `data/resume.yaml` — Structured resume data, source of truth for multi-format resume builds
- `scripts/build-resume-formats.sh` — Generates `static/jamesfryman-resume.{json,xml,md,pdf,yaml}` from `data/resume.yaml`

### Styling

- `static/css/style.css` — Global styles
- Homepage CSS is inline in `themes/terminal/layouts/index.html` (theme variables, menubar, vim splash, help menu, responsive styles)
- Theme colors use CSS custom properties (`--bg`, `--text`, `--menubar-bg`, etc.) set via `body[data-theme="..."]`

### Config

- `hugo.toml` — Site config. Custom output formats defined for resume (JSON, XML, Markdown) but page outputs are HTML-only
- `CNAME` — Custom domain: `james.fryman.io`
