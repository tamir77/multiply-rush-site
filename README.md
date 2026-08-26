# Multiply Rush — website

Static marketing, support, and privacy pages for the Multiply Rush iOS app, served by
GitHub Pages.

| Page | URL |
|---|---|
| Landing | https://tamir77.github.io/multiply-rush-site/ |
| Privacy Policy | https://tamir77.github.io/multiply-rush-site/privacy |
| Support | https://tamir77.github.io/multiply-rush-site/support |

The privacy and support URLs are the ones registered in App Store Connect, so they must stay
reachable at these exact addresses.

## What is in this repository

Only the built output: pre-rendered HTML plus hashed CSS/JS under `_next/`. There is no build
step and no dependencies — GitHub Pages serves these files directly.

`.nojekyll` is required. Without it, Jekyll would refuse to publish `_next/` because the
directory name starts with an underscore, and every page would load unstyled.

## Regenerating after a source change

The source is a Next.js 16 project (`vinext` on Vite) kept outside this repository, in
`multiply-rush-website.zip`. To rebuild:

1. Build with Node 22 or newer — `vinext` requires it:
   ```
   npm install && npm run build && npm run start
   ```
2. Two settings must be in place for the site to work under the `/multiply-rush-site/`
   subpath. Both are already applied in the source zip:
   - `next.config.ts` — `basePath: '/multiply-rush-site'`
   - `vite.config.ts` — `base: '/multiply-rush-site/'`

   `basePath` does not rewrite hand-written `<a href>` and `<img src>` attributes; only
   `next/link` and `next/image` are rewritten. The links in `app/components.tsx`,
   `app/page.tsx`, and `app/layout.tsx` therefore carry the prefix literally.
3. Capture the three rendered pages from the running production server:
   ```
   curl -sf http://127.0.0.1:3000/multiply-rush-site/         -o index.html
   curl -sf http://127.0.0.1:3000/multiply-rush-site/privacy  -o privacy/index.html
   curl -sf http://127.0.0.1:3000/multiply-rush-site/support  -o support/index.html
   ```
   Use `127.0.0.1` rather than `localhost` if a dev server is also running — it binds IPv6
   on the same port and would serve unbundled dev asset paths.
4. Copy `dist/client/multiply-rush-site/_next` to `_next/`, and `app-icon.png`, `og.png`,
   `favicon.svg` from `dist/client/` to the repository root.
5. Commit and push. GitHub Pages redeploys on push to `main`.
