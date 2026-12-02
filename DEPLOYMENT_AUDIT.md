# Production Deployment Audit (`portfolio-deploy/`)

**Audit Date:** December 2, 2026  
**Package Location:** `/Users/tanishqagrawal/Downloads/soham/portfolio-deploy/`  
**Production Build Status:** `npx tsc -b && npx vite build --outDir portfolio-deploy --emptyOutDir` — **PASSED (0 errors)**

---

## 1. Package Summary

- **Total Files:** 86 files (including `DEPLOYMENT_README.md` and `DEPLOYMENT_AUDIT.md`)
- **Total Folder Size:** ~11.0 MB
- **Original Project & `dist/`:** Untouched

---

## 2. Files Included

| Category | Count | Details |
| :--- | :--- | :--- |
| **Entry & Icons** | 2 | `index.html`, `favicon.svg` |
| **Compiled JS & CSS** | 5 | `index-*.js`, `three-*.js`, `motion-*.js`, `vendor-*.js`, `index-*.css` |
| **Hosting Configs** | 4 | `.nojekyll`, `vercel.json`, `netlify.toml`, `_redirects` |
| **Playable Prototype** | 1 | `experience/fallen-gate.html` |
| **3D Model & PBR Maps** | 5 | `assets/models/fallen-hunter.fbx` (793 KB) + 4 `character-uv-*.webp` maps |
| **16-Frame Sprite Strips** | 10 | `assets/sprites/{idle,walk,run,jump,attack}-{1,2}.webp` |
| **Character, Weapon & UI** | 11 | `soham-portrait.webp`, `main-character.webp`, `character-hero-cutout.webp`, `character-turnaround*.webp`, `character-breakdown*.webp`, `character-lineart.webp`, `oathfang-sheet*.webp`, `revolver-blade-sheet.webp`, `ui-sheet-1.webp`, `ui-sheet-2*.webp`, `ui-sheet-3.webp` |
| **5 Eldoria Realms** | 30 | `level-{1..5}-{moodboard,map,assets}.webp` + `-thumb.webp` |
| **Unreal PBR Swatches** | 10 | 10 `t-*-bc.webp` surface material maps |
| **Deployment Docs** | 2 | `DEPLOYMENT_README.md`, `DEPLOYMENT_AUDIT.md` |

---

## 3. Files Excluded (Not Copied to `portfolio-deploy/`)

- `node_modules/`, `.git/`, `src/`, `docs/`
- All `.blend` and `.blend1` source files (`new_assets/main charcter game  .blend`, `Game aaset/**/*.blend*`)
- Heavy 34–35 MB `.fbx` & 40 MB `.glb`/`.obj` files (`Running (1).fbx`, `Walking (2).fbx`, `maximo rigg .fbx`, `gmae level 1 3nd varient .*`)
- `.docx` documents (`gdd doc for portfolio .docx`, `level and game asset map .docx`), `Inspiration.mov`, `tree.txt`
- 12 unused files from `public/` (~959 KB) not referenced at runtime (`soham-portrait-thumb.webp`, `character-color*.webp`, `character-lineart-thumb.webp`, `main-character-cutout.webp`, `sprite-sheet-{1,2}*.webp`, `ui-sheet-{1,3}-thumb.webp`, `revolver-blade-sheet-thumb.webp`).

---

## 4. Independent Runtime Test Results (`http://localhost:4173/`)

Served `portfolio-deploy/` via an isolated Python static SPA HTTP server and verified in Chrome DevTools:

| Check | Result | Status |
| :--- | :--- | :--- |
| Homepage (`/`) & 17 images | `brokenImgs: []`, `overflowX: false` | **PASS** |
| Direct nested route & browser refresh (`/projects/the-fallen-hunter`) | Title & all images loaded after `reload` | **PASS** |
| 360° 3D Character Viewer (`/animation`) | `viewerCanvas: true`, `viewerOverlay: null` (`fallen-hunter.fbx` + PBR maps loaded) | **PASS** |
| 16-Frame Sprite Player (`/animation`) | `STATE: ATTACK (16F) FRAME 04 / 16` rendered cleanly | **PASS** |
| Environments (`/environments`) | Switched to `Eclipse Arena`, `brokenImgs: []` | **PASS** |
| Playable Game (`/experience/the-fallen-hunter`) | `iframeMounted: true`, `innerCanvas: true` (`fallen-gate.html`) | **PASS** |
| Mobile (`390×844`) | `overflowX: false` | **PASS** |
| Browser Console | `<no console messages found>` (0 errors) | **PASS** |

---

## 5. Known Attention Items
- Google Fonts and `three.min.js` inside `experience/fallen-gate.html` load from public CDNs (`fonts.googleapis.com`, `cdnjs.cloudflare.com`), so an active internet connection is needed for those external resources.
- No `.mp3` music file was supplied in the source project; audio uses procedural Web Audio synthesis.
