# Parsa Darban — Bilingual Website V1.0

English is the default (`index.html`); Persian is at `fa/index.html`. Both pages share the same color-theme preference on the same origin. All images are embedded.

## Deploy on GitHub Pages
Extract this ZIP and upload its contents (including the `fa` folder and `.nojekyll`) to the root of your GitHub Pages repository. In Settings → Pages, select Deploy from a branch, main, / (root). The two languages use relative links and work with a GitHub Pages project subpath or a custom domain. No build is required.

## Local preview
Run `python -m http.server 8000` inside this folder and open `http://localhost:8000/`. The separate bilingual preview HTML is only for local viewing, not deployment.

Persian typography: Estedad (Google Fonts), with system font fallbacks. Internet access is needed for the hosted font to load.
