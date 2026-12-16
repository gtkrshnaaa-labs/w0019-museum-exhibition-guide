# Product Requirements Document: Museum Ostara of Modern and Ancient Art

- Repository: `w0019-museum-exhibition-guide`
- Concept: Museum exhibition guide and collection highlights
- Owner: gtkrshnaaa
- Status: Implemented (v1)
- Design direction: Bauhaus color-block museum identity with cobalt, vermilion, and mustard

## 1. Product Summary
Museum Ostara is a design stock museum guide site with an exhibition program, collection highlights, galleries guide, and a visit plan.

## 2. Goals
- Present exhibitions with clear wing, dates, curator, and room info.
- Help visitors plan a route through two floors.
- Share curatorial and visitor practical notes.
- Deliver a colorful Bauhaus-influenced museum identity unlike any other stock repo.

## 3. Non-Goals
- No user accounts, payments, or backend service in v1.
- No third-party booking, ticketing, or e-commerce API integrations.

## 4. Target Audience
Local and visiting museum-goers, students, families, and design enthusiasts.

## 5. Brand and Visual Direction
Warm gallery white canvas with cobalt blue, vermilion, mustard, and ink blocks, Bricolage Grotesque display type, Public Sans body copy, flat color-block layouts, and thick geometric borders. This repository ships a bespoke `src/styles/site.css` with no shared stock template stylesheet.

## 6. Routes and Information Architecture
| Route | Purpose |
| --- | --- |
| `index.html` | Home with hero, featured items, story band, journal preview, and visit call to action |
| `pages/exhibitions.html` | On view and upcoming catalog with search, filters, and plan |
| `pages/exhibitions/<slug>.html` | Eight detail pages with facts, notes, and related items |
| `pages/journal.html` | Journal index |
| `pages/journal/<slug>.html` | Four full journal articles |
| `pages/galleries.html` | Galleries |
| `pages/visit.html` | Visit |

## 7. Content Model
- Catalog item: id, name, category, price, unit, badge, short copy, description, notes, story, four fact pairs (Wing, Dates, Curator, Rooms), three detail sections, tint, and Three.js model metadata.

## 8. MVP Features
- Home, catalog, eight detail pages, journal index and four articles, and 2 info pages.
- Live search, category filters, empty state reset, quick look modal with focus trap, favorites, and persistent visit plan drawer.
- Eight procedural Three.js renders screenshotted through headless Chromium and optimized to 720px PNGs.
- Automated Playwright coverage and sealed 100/100 visual verification evidence.

## 9. Interaction and State
- Storage prefix: `museum-exhibition-guide` for favorites and visit plan state in localStorage.
- Modal and drawer trap focus, close on Escape, and restore focus on close.

## 10. Accessibility and Performance
- Semantic landmarks, skip link, visible focus rings, live status region, and zero automated axe violations.
- Images use intrinsic dimensions, lazy loading below the fold, and compressed optimized PNG renders.

## 11. Technical Constraints
- Static HTML, modular CSS, and classic deferred JavaScript through `window.MuseumOstaraApp`.
- Works from `file://` and from an unprivileged nginx container with dynamic 50% host resource caps.
- Pinned dependencies: `@axe-core/playwright` 4.14.1, `@playwright/test` 1.65.2, `three` 0.187.0.

## 12. Implementation Status
All PRD routes, data models, interactions, Three.js item renders, automated checks, and sealed verification evidence are implemented in v1. Verification package: `tests/verifications/tasks/task-002-museum-exhibition-guide/VERIFICATION.md`.
