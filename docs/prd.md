# Product Requirements Document: Vine & Velvet Floral Atelier

- Repository: `w0012-florist-bouquet-atelier`
- Concept: Florist studio and seasonal bouquet shop
- Owner: gtkrshnaaa
- Status: Implemented (v1)
- Design direction: Romantic editorial burgundy with layered botanical frames

## 1. Product Summary
Vine & Velvet is a design stock site for a small florist atelier. It presents seasonal bouquets, care notes, delivery practicalities, and a short studio journal.

## 2. Goals
- Present bouquets in small seasonal collections with clear palettes.
- Explain care, vase life, and delivery windows simply.
- Let visitors build an order tray and keep favourites locally.
- Keep the brand warm, editorial, and different from standard shop templates.

## 3. Non-Goals
- No user accounts, payments, or backend service in v1.
- No third-party booking, ticketing, or e-commerce API integrations.

## 4. Target Audience
Local gift buyers, hosts, and design-minded flower lovers who value seasonal stems and clear care advice.

## 5. Brand and Visual Direction
Romantic editorial burgundy with blush and cream canvases, high-contrast Bodoni Moda display type, Work Sans body copy, layered image frames, and soft ribbon details. This repository ships a bespoke `src/styles/site.css` with no shared stock template stylesheet.

## 6. Routes and Information Architecture
| Route | Purpose |
| --- | --- |
| `index.html` | Home with hero, featured items, story band, journal preview, and visit call to action |
| `pages/bouquets.html` | Studio bouquet list catalog with search, filters, and tray |
| `pages/bouquets/<slug>.html` | Eight detail pages with facts, notes, and related items |
| `pages/journal.html` | Journal index |
| `pages/journal/<slug>.html` | Four full journal articles |
| `pages/seasonal.html` | Seasonal Guide |
| `pages/delivery.html` | Delivery |

## 7. Content Model
- Catalog item: id, name, category, price, unit, badge, short copy, description, notes, story, four fact pairs (Flowers, Palette, Size, Vase life), three detail sections, tint, and Three.js model metadata.

## 8. MVP Features
- Home, catalog, eight detail pages, journal index and four articles, and 2 info pages.
- Live search, category filters, empty state reset, quick look modal with focus trap, favorites, and persistent flower order tray drawer.
- Eight procedural Three.js renders screenshotted through headless Chromium and optimized to 720px PNGs.
- Automated Playwright coverage and sealed 100/100 visual verification evidence.

## 9. Interaction and State
- Storage prefix: `florist-bouquet-atelier` for favorites and flower order tray state in localStorage.
- Modal and drawer trap focus, close on Escape, and restore focus on close.

## 10. Accessibility and Performance
- Semantic landmarks, skip link, visible focus rings, live status region, and zero automated axe violations.
- Images use intrinsic dimensions, lazy loading below the fold, and compressed optimized PNG renders.

## 11. Technical Constraints
- Static HTML, modular CSS, and classic deferred JavaScript through `window.VineVelvetApp`.
- Works from `file://` and from an unprivileged nginx container with dynamic 50% host resource caps.
- Pinned dependencies: `@axe-core/playwright` 4.14.1, `@playwright/test` 1.65.2, `three` 0.187.0.

## 12. Implementation Status
All PRD routes, data models, interactions, Three.js item renders, automated checks, and sealed verification evidence are implemented in v1. Verification package: `tests/verifications/tasks/task-002-florist-bouquet-atelier/VERIFICATION.md`.
