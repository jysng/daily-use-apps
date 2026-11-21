# 🧰 100 Utility Apps

100 small, dependency-free tools that run entirely in your browser: text tools, developer utilities, calculators, productivity timers, and design/media helpers.

- `index.html` is the searchable launcher
- `apps/<slug>.html` holds one self-contained app per file
- `assets/style.css` is the shared theme (follows your light/dark preference)
- `assets/apps.js` is the app registry the launcher reads

No build step. To run locally, start a server with `python3 -m http.server` and open http://localhost:8000.

## Publish on GitHub Pages
1. Push this folder to a GitHub repository.
2. Go to **Settings → Pages**, pick **Deploy from a branch**, then choose `main` / `(root)`.
