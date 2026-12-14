# $DUK — DUK WORLD

Single-file site: `index.html` contains everything (3D model, video, images, code).

## Edit your links
Open **config.js** and fill CA, X_URL, IG_URL, TG_URL, BUY_URL. Do not edit index.html.

## Deploy
- GitHub Pages / Vercel / Netlify: upload `index.html` + `config.js` to the ROOT of the repo/project.
- Do not open index.html by double-click (file://). Use a host, or locally: `python3 -m http.server` → http://localhost:8000

## Notes
- Needs internet for Three.js (cdnjs / jsdelivr) and Google Fonts.
- If something fails, a yellow error box appears at the bottom of the page with the reason.
