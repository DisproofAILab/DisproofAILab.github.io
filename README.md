# Disproof AI Lab website

GitHub Pages serves the static homepage from the root of `main`. Organization project sites share the domain at `/<repo>/`.

## A0 redirects

Browsers visiting `/a0/` or any path below it navigate to the same path under `/A0-Artifacts/`. The separate `/try-a0` shortcut opens `/A0-Artifacts/try-your-own-paper/`. JavaScript preserves the query string and fragment.

GitHub Pages serves existing files first. The root alias, paper submission alias, and shortcut have static entry pages with a meta refresh for browsers that disable JavaScript. For other paths under `/a0/`, Pages returns the site's `404.html` with HTTP status 404, and its script hides the document before the body renders and forwards the browser. With JavaScript disabled, the fallback offers navigation links. Other missing paths display the error page.
