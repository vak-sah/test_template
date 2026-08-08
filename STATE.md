# STATE

**Read when:** first thing, every session. **Changes:** when the project moves.
Where this project is. Detail lives in `git log`; structure lives in `README.md`.

## 1. Goal
<!-- Written once, during onboarding. One paragraph: what MVP means here and what it's for.
     The queue below is re-ordered freely; this is the part that stays fixed. -->

A shop selling 3D-printed parts, where the catalog is scraped rather than typed. The Colab
command center is the catalog builder: scrape public 3D-model sources, dedupe, download images,
and enrich each part into one `catalog.json` the storefront reads. A static storefront lives in
this same repo and is served free on GitHub Pages — no paid domain, no server, nothing running
between visits. MVP is a live `github.io` page listing real scraped parts with images, titles,
descriptions and prices, plus an admin view where the owner can change what's listed and what
it costs without touching code. Thingiverse and Printables come first because their metadata is
structured and their pages are scrape-friendly; Instagram is a later source, added once the
catalog format has stopped moving.

References:
- none given at onboarding

## 2. Done
<!-- EVERY merged step, oldest first, numbered, one line each. complete but brief.
     scan this to spot anything missed. detail lives in git log. -->
1. _nothing yet_

## 3. In progress
<!-- at most one. branch name + where it stopped -->
- none

## 4. Next
<!-- ordered queue to MVP, one line each. re-order freely as the user redirects.
     Features, not setup — the notebook, src/, tests/ and CI are already in place. -->
1. Scrape one Thingiverse listing into raw records — id, title, images, tags, license — saved to Drive and printed as a table.
2. Add Printables as a second source behind the same record shape.
3. Normalize and dedupe both sources into one catalog schema; write `catalog.json`.
4. Keep only models whose licence allows selling prints; park the rest with their licence recorded.
5. Download part images and resize them to web sizes.
6. Enrich each part with what a shop needs: display title, description, category, price.
7. Generate the static storefront from `catalog.json` — grid plus a page per part — previewed in the notebook.
8. Publish it to GitHub Pages so the site is live at a `github.io` URL.
9. Admin view: change title, price and visibility, and write the edits back to `catalog.json`.
10. Add Instagram as a third source, once the catalog format has settled.

## 5. Optional / later
<!-- would step the project up, not blocking MVP -->
- Checkout and payments — MVP lists and prices parts, it does not take money.
- Search and filters over the catalog.
- Scheduled re-scrape to keep the catalog fresh.

## 6. Parked / dropped
<!-- with reason, so it isn't re-proposed -->
- none
