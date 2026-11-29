# Catalogue Sorting

## Goal
Make catalogue ordering clearer and more useful without inventing listing dates or buyer-interest metrics.

## Changes
- Label the existing catalogue-order choice as “Newest first” and make clear it follows the current catalogue order, since individual listing dates are unavailable.
- Preserve price low-to-high, price high-to-low, and bedroom sorting.
- Do not add a “Popular” sort until real engagement data is available; keep the existing featured/catalogue ordering rather than implying unmeasured popularity.
- Keep sorting shareable through the existing URL search parameter and preserve pagination reset behavior.

## Technical details
- Update only the catalogue route’s sort choices and ordering logic; do not change listing data or add tracking/storage.
- Verify the rendered order and URL state in the browser for newest/current order and both price directions.