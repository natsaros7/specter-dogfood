# v266 Broken relative links in two docs pages — Requirements

Status: In progress

Tracker: the maintainer's picked card ("docs: broken relative links in the sprint-2 trial report and the factory-v2 UI
brief"). Branch `docs/v266-relative-links`, one story PR into `main`. Size S (two files, nine links, docs only).

## Why

Verified on the working tree handed to the spec station, 2026-12-18 (git was not readable there, so no sha; the lines are
pinned to that tree and this feature rewrites them):

- `docs/retro/sprint-2/inputs/trial-report.md` (line 3 at the base, rewritten by this feature) links
  `2026-11-29-acme-orchestrator.md` and `2026-11-29-acme-orchestrator-run2.md` relative to its own folder. Neither file is
  in `docs/retro/sprint-2/inputs/` (`ls` of that folder lists 29 files, none of them evals). Both are in `docs/evals/`
  (`ls docs/evals/`), so the working relative target is `../../../evals/<name>.md`.
- `docs/design/factory-v2/SPECTER_UI_BRIEF.md` (lines 323, 377 and 381 at the base, rewritten by this feature) embeds seven
  images as `img/<name>.png`: `board-running-dark`, `board-escalated-light`, `quest-map-dark`, `quest-map-light`,
  `quest-game-dark`, `quest-side-dark`, `quest-m-map`. `docs/design/factory-v2/` has no `img/` folder (`ls` lists four
  `.dc.html` files, `README.md` and the brief). All seven are in `docs/ui/img/` (`ls docs/ui/img/` lists exactly these
  seven), so the working relative target is `../../ui/img/<name>.png`.
- How the whole set was found: a script read every `](target)` in both files, skipped `scheme:` and `#anchor` targets,
  joined each to the file's folder and tested it on disk. It reported exactly these nine as missing and no other relative
  link in either file; both files have no other relative links.
- `docs/ui/SPECTER_UI_BRIEF.md` links the same seven images as `img/<name>.png`, which resolve there (lines 270, 320 and
  324 of that file). Moving or copying the images would break that page or duplicate binaries, so the links are what change.

GitHub renders the nine links as 404s, and the brief's seven screenshots don't show.

## User story

As a reader of specter's docs on GitHub, I want the trial report's eval links and the factory-v2 brief's screenshots to
open, so that I can follow the evidence and see the UI the brief describes.

## Requirements

| ID | Requirement | Acceptance |
|---|---|---|
| [REQ-V266-01] | **The trial report's two eval links open.** In `docs/retro/sprint-2/inputs/trial-report.md` the links to `2026-11-29-acme-orchestrator.md` and `2026-11-29-acme-orchestrator-run2.md` SHALL point to `../../../evals/2026-11-29-acme-orchestrator.md` and `../../../evals/2026-11-29-acme-orchestrator-run2.md`; link texts stay `R1 run 1` and `run 2`. | The link check in design.md § Tests prints no MISSING line for this file; `git ls-files` lists both targets. |
| [REQ-V266-02] | **The factory-v2 brief's seven images show.** In `docs/design/factory-v2/SPECTER_UI_BRIEF.md` each of the seven `img/<name>.png` targets SHALL become `../../ui/img/<name>.png`, with its alt text and table layout unchanged. | The link check prints no MISSING line for this file; `git ls-files docs/ui/img/` lists all seven targets. |
| [REQ-V266-03] | **Nothing else changes.** The story's diff SHALL touch only the two docs files above (only the nine link targets in them) and this feature's folder: no code, kit, tests, other docs, images or other specs. | `git diff --stat main...HEAD` lists only those paths; a word diff of the two docs files shows only the nine targets changed; `sh tests/gates.sh --docker` exits 0. |

## Out of scope

- A link checker in `hygiene.py` or a gate, so this cannot recur: a follow-up for the next goal brainstorm (the card says
  nothing else changes).
- Broken links in any other docs page.
- Moving, copying or renaming the images or the evals.
- Adding this feature to the `.specs/README.md` router.

## Open decisions

- None. The card fixes the scope, and the target paths follow from where the files already are.
