# werkland.no

## Goal
Personal website for Aron on GitHub Pages: https://aronsw.github.io/werkland.no/ for now, later https://aron.werkland.no.

## Context
- Plain static HTML/CSS, no build step, so it can be copied to any web server later (self-hosting is a possible future move).
- `site/` is exactly what gets published. No `site/CNAME` yet: the domain is connected later (see README).
- Deployed by `.github/workflows/pages.yml` on pushes to `main` that touch `site/`.
- Text marked `TODO` in `site/index.html` is placeholder content waiting for Aron's real bio and links.

## How to run
Preview locally: `python3 -m http.server -d site 8000`, then open http://localhost:8000.

## Layout
- `site/` — the published website (index.html, style.css, 404.html, CNAME)

## Conventions
- Keep it dependency-free: no frameworks, trackers or external fonts unless asked.
- Relative links only, so the site works under /werkland.no/ on github.io, on the custom domain, and on any other host.
