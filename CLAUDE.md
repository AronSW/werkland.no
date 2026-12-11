# werkland.no

## Goal
Hub page for werkland.no on GitHub Pages, linking to aron, morgan and hannah.werkland.no (each its own repo): https://www.werkland.no (also reachable at https://aronsw.github.io/werkland.no/).

## Context
- Plain static HTML/CSS, no build step, so it can be copied to any web server later (self-hosting is a possible future move).
- `site/` is exactly what gets published. `site/CNAME` holds the custom domain, www.werkland.no.
- Deployed by `.github/workflows/pages.yml` on pushes to `main` that touch `site/`.
- Aron's portfolio/CV site moved to AronSW/aron.werkland (aron.werkland.no) on 2026-12-11.

## How to run
Preview locally: `python3 -m http.server -d site 8000`, then open http://localhost:8000.

## Layout
- `site/` — the published website (index.html, style.css, 404.html, CNAME)

## Conventions
- Keep it dependency-free: no frameworks, trackers or external fonts unless asked.
- Relative links only, so the site works under /werkland.no/ on github.io, on the custom domain, and on any other host.
