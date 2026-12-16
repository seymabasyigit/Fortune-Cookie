# Little Luck

Interactive 3D fortune-cookie site (single page, three.js r152). Pick a cookie from the bowl, break it, read the fortune and share it.

## Run locally
Browsers block loading models from `file://`, so serve the folder:

    python3 -m http.server 8000
    # open http://localhost:8000

## Deploy with GitHub Pages
Push to GitHub, then Settings > Pages > Deploy from branch > `main` / root. The site is plain static files (`index.html`, `assets/`, `vendor/`), no build step.

## Structure
- `index.html` – the whole app (styles, scene, audio, logic)
- `assets/` – bowl, cookie and koi assets (GLB / PNG)
- `vendor/three.min.js` – three.js r152 (MIT)

A single self-contained HTML build (assets embedded) is also possible; see the project owner.
