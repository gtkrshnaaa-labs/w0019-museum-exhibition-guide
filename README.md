# Museum Ostara of Modern and Ancient Art

Built and maintained by [gtkrshnaaa](https://github.com/gtkrshnaaa).

Design stock museum guide site with exhibition program, collection highlights, visitor info, and exhibition plan tray.

The product requirements live in [docs/prd.md](docs/prd.md). The site renders directly from `file://` with no build step and ships with an unprivileged nginx container and Playwright coverage.

## Design Direction

Bauhaus color-block museum identity with cobalt, vermilion, and mustard. Warm gallery white canvas with cobalt blue, vermilion, mustard, and ink blocks, Bricolage Grotesque display type, Public Sans body copy, flat color-block layouts, and thick geometric borders. All visual styling lives in a single bespoke `src/styles/site.css`.

## Features

- Catalog search and wing filters with empty state reset.
- Eight detail pages with facts, editorial sections, favorite toggle, and related items.
- Persistent visit plan drawer with quantity controls, clear, and completion feedback.
- Journal index and four full articles, plus 2 info pages.
- Eight 720px 8-bit PNG item renders authored in Three.js and screenshotted through headless Chromium.
- Accessibility: skip link, focus trap, focus restoration, live regions, and automated axe checks.
- Creator attribution in every footer and metadata block.

## Pages

| Route | Purpose |
| --- | --- |
| `index.html` | Home |
| `pages/exhibitions.html` | On view and upcoming |
| `pages/exhibitions/<slug>.html` | Detail pages |
| `pages/journal.html` | Journal index |
| `pages/journal/<slug>.html` | Journal articles |
| `pages/galleries.html` | Galleries |
| `pages/visit.html` | Visit |

## Local Preview

Open `index.html` directly in a browser, or serve over HTTP:

```bash
python3 -m http.server 4328 --bind 127.0.0.1
```

## Container Deployment

```bash
./scripts/sh/deploy.sh
```

Published on `http://127.0.0.1:4328` by default. Override with `HOST_PORT=4428 ./scripts/sh/deploy.sh`. Other commands: `./scripts/sh/redeploy.sh` and `./scripts/sh/teardown.sh`.

## Automated Tests

```bash
npm ci --ignore-scripts --no-audit --no-fund
npx playwright install chromium
npx playwright test --config tests/playwright.config.js
```

## 3D Item Renders

```bash
npm run render:items
```

The renderer is at `scripts/tools/render-items.js` with scene builders in `scripts/tools/renderer.js`.

## Architecture

```text
w0019-museum-exhibition-guide/
├── index.html
├── pages/
├── assets/images/items/
├── src/
│   ├── data/, state/, lib/, components/, pages/
│   ├── styles/site.css
│   └── main.js
├── scripts/sh/, scripts/tools/
├── docker/
├── tests/
├── docs/prd.md
├── tasks/
├── package.json, package-lock.json
├── LICENSE
└── README.md
```
