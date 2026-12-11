# werkland.no

**Status:** started 2026-12-11. Hub page linking to aron, morgan and hannah.werkland.no, served from GitHub Pages at
https://aronsw.github.io/werkland.no/. Custom domain: https://www.werkland.no (`site/CNAME`).

## What it is
Front page for werkland.no that points to the subdomain sites, plain static HTML/CSS in `site/`, deployed to GitHub Pages by `.github/workflows/pages.yml`.
No build step, so it can be copied to any web server later.

## How to use it
- Edit `site/index.html` and `site/style.css`. Preview with `python3 -m http.server -d site 8000`.
- Merge to `main` and the workflow publishes `site/`.
- To self-host later, copy the contents of `site/` to the web server's document root.

## One-time setup
1. **Settings → Pages → Build and deployment → Source:** GitHub Actions.
2. Merge to `main` (or run the workflow by hand). The site appears at https://aronsw.github.io/werkland.no/.

## Custom domain www.werkland.no
1. At the registrar for werkland.no: CNAME `www` → `aronsw.github.io`.
2. `site/CNAME` contains `www.werkland.no`. Also enter it under **Settings → Pages → Custom domain**, since deploys from GitHub Actions don't read the file.
3. Tick **Enforce HTTPS** once GitHub has issued the certificate (usually within an hour of DNS resolving).
4. Optional: point the bare `werkland.no` at GitHub Pages with A records (185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153) and GitHub redirects it to www.
5. Optional: verify `werkland.no` under **GitHub → Settings (profile) → Pages → Verified domains**, so nobody else can claim its subdomains on GitHub Pages.

The sites for aron, morgan and hannah.werkland.no live in their own repositories.
