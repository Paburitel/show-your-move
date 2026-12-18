# showyourmove.app

Website of the Show Your Move app, served by GitHub Pages at https://showyourmove.app

- `index.html`, `pl/index.html`: landing page (English, Polish), built from the Claude design canvas.
- `privacy/index.html` and `privacy-policy.html`: privacy policy; `privacy/pl/index.html`: the Polish one. The sources are `docs/privacy-policy.md` and `docs/privacy-policy-pl.md` in the app repository; build with `python3 tools/store/policy_html.py` (output in `docs/site/`).
- `p/`: the template pack page (`/p/<CODE>`, via `404.html`); English, or Polish for a browser set to Polish.
- A browser set to Polish opening `/` goes to `/pl/`, unless its visitor picked English with the language link.
- `landing/`: redirects from the old preview address.
