# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

AEITA-CE website — the ITA Alumni Association of Ceará (Brazil). A static single-page website in Portuguese.

## Tech Stack

- Static HTML5 single-page site (`index.html` is the entire app)
- jQuery 1.9.1, Bootstrap 2.x, Font Awesome
- No build system, no package manager, no bundler — serve files directly
- Hash-based navigation: `#home`, `#about`, `#services`, `#contact`

## Development

Serve with any static file server:

```bash
python3 -m http.server 8000
```

No build, lint, or test commands exist.

## Architecture

- `index.html` — single entry point containing all four sections
- `js/custom.js` — main application logic (FlexSlider carousel, Waypoints sticky nav, ScrollTo smooth scrolling, FancyBox lightbox)
- `css/style.css` — primary custom styles
- `css/style-responsive.css` — responsive breakpoints (1200px, 979px, 767px, 480px, 320px)

## Style Conventions

- Primary accent color: `#00aed7`
- Fonts: "Open Sans" / "Open Sans Condensed" via Google Fonts CDN
- All content is in Brazilian Portuguese
