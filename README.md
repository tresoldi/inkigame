# inkigame

*Ingrid hoppar och poppar* — a small self-contained browser game.

The whole game is a single static file, [`web/index.html`](web/index.html), with
no external dependencies.

## Serving

The site is served from `web/` via GitHub Pages, deployed by
[`.github/workflows/pages.yml`](.github/workflows/pages.yml) on every push to
`main` that touches `web/`. The custom domain is set in
[`web/CNAME`](web/CNAME):

    https://inkigame.tresoldi.org

## Local preview

    python3 -m http.server -d web
