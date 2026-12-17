# LITHOTRIPSY LOG — rectrixcaedere

Work log for `lithotripsy/*` branches. One entry per unit of work, newest first.

## 2026-12-17
- **Setting:** med, nausea
- **Task:** Mark the Ashfall Britannia homepage card as retired, matching Sky Is The Limit and Pacts & Power.
- **Branch:** `lithotripsy/retire-ashfall-card` (pushed)
- **Backup tag:** `lithotripsy-backup-20261217-1500`
- **Changed:** `index.html`: `flag:'retired'` on Ashfall Britannia. Details in `HANDOFF.md`.
- **Queued for Taylor:** Taylor approved the merge (fast-forward to `main`). Still open: decide whether the roll-sync extension and the Ashfall landing and archive pages should also say the campaign is over.

## 2026-12-14
- **Setting:** med
- **Task:** Mark the Sky Is The Limit and Pacts & Power homepage cards as retired.
- **Branch:** `lithotripsy/retired-campaign-cards`
- **Backup tag:** `lithotripsy-backup-20261214-2150`
- **Changed:** `index.html`: `flag:'retired'` on both campaigns, "Laid to Rest" ribbon and caption, aria-label suffix, `finale` flag removed. Details in `HANDOFF.md`.
- **Queued for Taylor:** Nothing. Taylor approved the merge (fast-forward to `main`).

## 2026-10-13
- **Task:** Apply the SKITL session-note layout to every campaign; POV journal collapsed by default with a visible expand control.
- **Branch:** `lithotripsy/session-layout-sitewide` (pushed)
- **Backup tag:** `lithotripsy-backup-20261013-1230`
- **Changed:** New shared `assets/session-layout.css` and `assets/session-layout.js`; all four `session.html` pages rebuilt as data adapters over it; new `tests/session-layout.test.mjs`. Details in `HANDOFF.md`.
- **Queued for Taylor:** Nothing. Taylor approved the merge (fast-forward to `main` at `4752fc0`, live) and ruled that WtFF quotes keep player first names.
