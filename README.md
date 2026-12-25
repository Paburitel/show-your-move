# showyourmove.app

Website of the Show Your Move app, served by GitHub Pages at https://showyourmove.app

- `index.html`, `pl/index.html`: landing page (English, Polish). They are generated from the Claude design canvas "Show Your Move landing page" (https://claude.ai/artifact/GYzZhBvJmHD2qZPBPhtapR), so an edit made only here is lost at the next rebuild. Change the text or layout on the canvas, or ask the landing-page chat to carry a hand edit into the build (as was done for the language redirect and the Polish privacy link).
- `privacy/index.html` and `privacy-policy.html`: privacy policy; `privacy/pl/index.html`: the Polish one. The sources are `docs/privacy-policy.md` and `docs/privacy-policy-pl.md` in the app repository; build with `python3 tools/store/policy_html.py` (output in `docs/site/`).
- `p/`: the template pack page (`/p/<CODE>`, via `404.html`); English, or Polish for a browser set to Polish.
- A browser set to Polish opening `/` goes to `/pl/`, unless its visitor picked English with the language link.
- `partners/`, `pl/partners/`, `ru/partners/`: the page for partners about template packs (English, Polish, Russian); images and link previews in `partners/img/`. The three pages share their styles and markup: change all three.
- `landing/`: redirects from the old preview address.
