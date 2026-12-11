# werkland.no

**Status:** started 2026-12-11. Starter site with placeholder content; domain not yet pointed at GitHub.

## What it is
Personal website at **werkland.no**, plain static HTML/CSS in `site/`, deployed to GitHub Pages by
`.github/workflows/pages.yml`.

## How to use it
- Edit `site/index.html` and `site/style.css`. Preview with `python3 -m http.server -d site 8000`.
- Merge to `main` and the workflow publishes `site/`.
- To self-host later, copy the contents of `site/` to the web server's document root (CNAME can be dropped).

## One-time setup
1. **Repository → Settings → Pages → Source:** GitHub Actions.
2. **Custom domain:** `werkland.no` (also in `site/CNAME`). Tick **Enforce HTTPS** once the certificate is issued.
3. **DNS at the registrar** for werkland.no:

   | Type  | Host  | Value                 |
   |-------|-------|-----------------------|
   | A     | @     | 185.199.108.153       |
   | A     | @     | 185.199.109.153       |
   | A     | @     | 185.199.110.153       |
   | A     | @     | 185.199.111.153       |
   | AAAA  | @     | 2606:50c0:8000::153   |
   | AAAA  | @     | 2606:50c0:8001::153   |
   | AAAA  | @     | 2606:50c0:8002::153   |
   | AAAA  | @     | 2606:50c0:8003::153   |
   | CNAME | www   | aronsw.github.io.     |

   Remove any existing A/AAAA records on `@` (e.g. the registrar's parking page). AAAA records are optional.
4. Optional: verify the domain under **GitHub → Settings (profile) → Pages** to stop anyone else claiming it.
