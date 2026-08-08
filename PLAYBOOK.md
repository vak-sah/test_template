# PLAYBOOK

**Read when:** session start, and before re-deriving anything.
**Changes:** whenever something is learned. Append, rarely delete.

What this project learned the hard way: environment quirks, manual steps, solved problems, dead
ends. It starts empty and fills as the work happens. An entry earns its place by saving someone
from re-deriving something — if it's a fact about how the template works rather than something
this project discovered, it belongs in `README.md` or a docstring instead.

Not paths (notebook config cell), not layout or pipeline (`README.md`), not status (`STATE.md`).
If the user corrects the same thing twice, it belongs here.

## Manual one-time setup
<!-- exact path, exact filename, exact format. once done, never asked again.
     only things no cell can do — the config cell already makes the Drive folders, and CI
     already strips notebook output. -->
- **`THINGIVERSE_TOKEN`** in Colab Secrets (key icon in the left sidebar → *Add new secret*,
  name it exactly that, toggle notebook access on). The token is free from
  thingiverse.com/developers → create an app. Never pasted into a cell, never in the repo.
  Printables needs no credential. Instagram will need one when that source is added.

## Reference notes
<!-- what we take from each reference, and what we deliberately don't. written once, on first
     read. if a reference could not actually be reached, say so here — never let notes written
     from prior familiarity look like a live read. -->
- None given at onboarding. Nothing here was read from a live source.

## Conventions
<!-- naming, ordering, anything a second person would otherwise guess at -->
- _none yet_

## Gotchas
<!-- surprises that cost time once and shouldn't cost it twice -->
- **Most scraped models cannot legally be sold as prints.** Thingiverse and Printables are
  mostly Creative Commons, and the common variants forbid commercial use. The licence field is
  captured on the first scrape and filtered on for exactly this reason — the catalog is not a
  free-for-all, and a part with no licence recorded is not sellable by default.
- **Instagram blocks scraping** and its terms forbid it. Expect it to need a logged-in session
  or a paid third-party API, and expect it to break. That is why it is last in the queue rather
  than first — the catalog format is proven on the reliable sources before it arrives.

## Known-bad approaches
<!-- tried, failed, don't retry. if the fix is already applied, point at where it lives. -->
- _none yet_
