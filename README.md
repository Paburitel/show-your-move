# showyourmove.app

Website of the Show Your Move app, served by GitHub Pages at https://showyourmove.app

- `index.html`, `pl/index.html`, `uk/index.html`, `be/index.html`: landing page (English, Polish, Ukrainian, Belarusian). A browser set to Polish, Ukrainian or Belarusian is sent to its page from the root until the visitor picks a language. They are generated from the Claude design canvas "Show Your Move landing page" (https://claude.ai/artifact/GYzZhBvJmHD2qZPBPhtapR), so an edit made only here is lost at the next rebuild. Change the text or layout on the canvas, or ask the landing-page chat to carry a hand edit into the build (as was done for the language redirect and the Polish privacy link).
- `privacy/index.html` and `privacy-policy.html`: privacy policy; `privacy/pl/index.html`: the Polish one. The sources are `docs/privacy-policy.md` and `docs/privacy-policy-pl.md` in the app repository; build with `python3 tools/store/policy_html.py` (output in `docs/site/`).
- `p/`: the template pack page (`/p/<CODE>`, via `404.html`); English, or Polish for a browser set to Polish.
- A browser set to Polish opening `/` goes to `/pl/`, unless its visitor picked English with the language link.
- `partners/`, `pl/partners/`, `uk/partners/`, `be/partners/`, `ru/partners/`: the page for partners about template packs (English, Polish, Ukrainian, Belarusian, Russian); images and link previews (`og-<lang>.jpg`) in `partners/img/`. The five pages share their styles and markup: change all five, and keep their language links and hreflang lists in step. The Russian page is reached only by its direct link: the other pages, their hreflang lists and the sitemap leave it out. Their "About the app" link goes to the landing page in the same language, or to the English one where there is none (Russian).
- `landing/`: redirects from the old preview address.
