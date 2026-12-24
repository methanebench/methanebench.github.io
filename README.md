# MethaneBench.github.io

The live site is currently a placeholder landing page (`index.html`).

The draft site lives in `_shell/`. Its layout is adapted from https://aurorachem.github.io/.
GitHub Pages builds with Jekyll by default, and Jekyll skips folders starting with `_`, so
`_shell/` is not published. Do not add a `.nojekyll` file until the shell is ready.

To preview the shell locally: `python3 -m http.server -d _shell 8000`

To go live: move the contents of `_shell/` to the repo root (replacing `index.html`).
Search for `PLACEHOLDER` to find content still to be filled in.

Logo: `images/fetch4-logo-web.png` and `images/fetch4-favicon.png` are the FETCH4 logo
(from the labeller's `static/fetch4_logo.png`), cropped and resized. They are a stand-in until
there is a MethaneBench logo. Copies live in both `images/` and `_shell/images/`.
