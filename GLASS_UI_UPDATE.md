# Soft Glass / Lavender UI Update (Image-matched)

## What changed
- **Primary visual layer:** `frontend/css/rx-reference-theme.css` rewritten to match the provided soft-glass dashboard image:
  - Lavender / soft purple page background with subtle radial highlights
  - Glassmorphism cards (blur, soft white borders, large radius ~22px)
  - Violet/indigo accent buttons and active sidebar states
  - Colored icon chips on KPI cards (blue / red / orange / green)
  - Soft shadows and hover lift on cards
  - Consistent form, table, modal, and badge styling
- **Conflict removed:** Inline mint/green theme block (`rx-light-green-dashboard-theme`) deleted from `dashboard.html` so it no longer fights the lavender look.
- **All pages** now load `rx-reference-theme.css?v=20261228-glass-1` last.
- **Dark mode** still supported via `html.rx-dark-shell`.

## How to verify
1. Open `frontend/dashboard.html` (logged-in session).
2. Confirm light mode: soft purple-grey canvas, white glass cards, violet accents.
3. Toggle theme to dark if available — dark shell styles still apply.
4. Check mobile menu (hamburger) still opens sidebar.

## Not changed
- HTML structure, IDs, event handlers, JS logic, database, Supabase config.
- Business logic and data bindings remain intact.

## Optional cleanup
After visual QA, old CSS files that are no longer the primary look can stay for rollback:
`recountix-2027.css`, `boltise-dark.css`, `dashboard-mordern.css`, etc.
