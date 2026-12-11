# werkland.no

**Status:** started 2026-12-11. Starter site with placeholder content, served from GitHub Pages at
https://aronsw.github.io/werkland.no/. The custom domain (aron.werkland.no) is not connected yet.

## What it is
Personal website, plain static HTML/CSS in `site/`, deployed to GitHub Pages by `.github/workflows/pages.yml`.
No build step, so it can be copied to any web server later.

## How to use it
- Edit `site/index.html` and `site/style.css`. Preview with `python3 -m http.server -d site 8000`.
- Merge to `main` and the workflow publishes `site/`.
- To self-host later, copy the contents of `site/` to the web server's document root.

## One-time setup
1. **Settings → Pages → Build and deployment → Source:** GitHub Actions.
2. Merge to `main` (or run the workflow by hand). The site appears at https://aronsw.github.io/werkland.no/.

## Connecting aron.werkland.no (later)
1. At the registrar for werkland.no, add one record:

   | Type  | Host | Value              |
   |-------|------|--------------------|
   | CNAME | aron | aronsw.github.io.  |

2. Add `site/CNAME` containing `aron.werkland.no` and merge, or enter the domain under **Settings → Pages → Custom domain**.
3. Tick **Enforce HTTPS** once GitHub has issued the certificate (usually within an hour of DNS resolving).
4. Optional: verify `werkland.no` under **GitHub → Settings (profile) → Pages → Verified domains**, so nobody else can claim its subdomains on GitHub Pages.
