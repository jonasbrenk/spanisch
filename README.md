# Spanisch in Südamerika

Offline-capable Spanish learning app for South America. The site is a static PWA in the
repository root; no build step is required.

## GitHub Pages

GitHub Pages publishes the site directly from the `main` branch on every push.
It is available at `https://jonasbrenk.github.io/spanisch/`.

When `index.html` changes, raise `VERSION` in it and change the `CACHE` name in `sw.js`. Installed
apps only pick up a new version when `sw.js` itself has changed.
