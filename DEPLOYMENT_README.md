# Soham — Portfolio Production Deployment Package

This folder (`portfolio-deploy/`) is a **self-contained static production build** of the portfolio website. It contains only the compiled HTML/JS/CSS bundles, optimised WebP artwork, 16-frame sprite strips, the 793 KB Three.js character `.fbx` + PBR maps, the standalone `fallen-gate.html` Three.js playable prototype, and static hosting SPA fallback configurations.

---

## Contents

- `index.html` — Compiled application entry
- `favicon.svg` — Site icon
- `assets/` — Compiled JS/CSS chunks (`vendor`, `motion`, `three`, `index`), optimised WebP images, `sprites/`, `models/fallen-hunter.fbx`, `textures/`, `weapon/`, `levels/`, `ui/`, `character/`, `artist/`
- `experience/fallen-gate.html` — Standalone Three.js playable prototype
- `.nojekyll` — Disables Jekyll processing on GitHub Pages
- `vercel.json` — SPA fallback rewrite for Vercel
- `netlify.toml` & `_redirects` — SPA fallback rewrite for Netlify
- `DEPLOYMENT_AUDIT.md` — Exact inventory, excluded files, size & independent runtime test results

---

## Hosting Instructions

### Option 1: Netlify (Drag & Drop or Git)
1. **Drag & Drop:** Drag the entire `portfolio-deploy/` folder into Netlify Drop (`app.netlify.com/drop`).
2. **Git / CLI:** Push `portfolio-deploy/` to a repository and set **Publish directory** to `.` (or root of the repo). `netlify.toml` and `_redirects` automatically route all nested React Router URLs (`/about`, `/animation`, `/projects/the-fallen-hunter`, etc.) to `/index.html`.

### Option 2: Vercel
1. Push `portfolio-deploy/` to a GitHub repository (or run `vercel --prod` inside `portfolio-deploy/`).
2. Set **Framework Preset** to `Other` and **Build Command** to empty (already built), **Output Directory** to `.`.
3. `vercel.json` automatically handles SPA routing for all nested routes.

### Option 3: Cloudflare Pages / GitHub Pages / Nginx / Apache
- **Cloudflare Pages:** Upload `portfolio-deploy/` directly; Cloudflare Pages serves `/index.html` for unknown paths automatically when no 404.html is present.
- **GitHub Pages:** Enable Pages from the branch root (`.nojekyll` is included). Note: GitHub Pages does not support `200` SPA rewrites natively without a `404.html` redirect or hash routing.
- **Nginx:** Add `try_files $uri $uri/ /index.html;` inside `location /`.

---

## Updating & Regenerating This Folder

From the **original development project root** (not inside `portfolio-deploy/`):

```bash
npm install
npx tsc -b
npx vite build --outDir portfolio-deploy --emptyOutDir
```

*(Note: After rebuilding, re-add `.nojekyll`, `vercel.json`, `netlify.toml`, `_redirects`, and prune any unused files from `portfolio-deploy/assets/` if needed.)*

---

## Known Limitations
- **External Font & Three.js Prototype CDN:** Google Fonts (`Cormorant Garamond`, `Inter`, `JetBrains Mono`) and `three.min.js` inside `experience/fallen-gate.html` load from public CDNs (`fonts.googleapis.com` and `cdnjs.cloudflare.com`), requiring internet access.
- **Contact & Audio:** Contact uses `mailto:`, `tel:`, and `wa.me` links (no backend server required). Background audio uses procedural Web Audio synthesis unless a custom `.mp3` is added in the source project.
