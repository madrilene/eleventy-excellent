---
title: HTML minify
---

Production builds minify HTML by default. If you have a lot of pages, this may result in a large build time.
You can change this in `src/_data/meta.js`:

- `all`: minify every HTML page
- `customPaths`: minify custom page URLs, for example `['/', '/about/']`
- `off`: skip HTML minify entirely

Path is exact: `'/blog/'` does not minify every post under `/blog/`.

Local `npm start` never minifies HTML.
