# escalation-kinds-comment The KINDS comment names today's routing — Requirements

Status: In progress

Tracker: specter#538 (item 1), re-filed for the v260 live proof (specter#604). Branch `docs/escalation-kinds-comment`. Size S.

## Why

Verified on the task base 2026-12-15:

- `orchestrator/escalation.py:15`: the comment above `KINDS` reads "rung that should decide it: #343's ladder, recorded only,
  no routing yet". Checked by reading lines 1-40 of the file.
- `orchestrator/route.py:17`: `SEATS` maps `escalation.BUILD`, `escalation.INSPECTION` and `escalation.OPERATIONS` to the
  `build-manager`, `inspection-manager` and `operations-manager` seats. `BOARD` and `MAINTAINER` have no seat.
- `orchestrator/route.py#routable`: a halt goes to a seat only when its rung is in `SEATS`, the platform is on, the runtime is
  `container`, the task is claimed, the worktrees are set up and nothing was pushed in this run.
- `orchestrator/escalation.py#rung`: the rung that the fourth field of each `KINDS` row holds is what `route.py` reads.
- `orchestrator/README.md:47` ("Routing by rung (v180, `route.py`)") describes the same routing. Every other halt, `decision`
  (board), `tripwire` and `guarded-task` (maintainer) among them, stays held for a person.

So the comment says routing does not exist, but it has run since v180. Anyone who reads `escalation.py` on its own gets it wrong.

## User story

As a maintainer reading `escalation.py`, I want the `KINDS` comment to say what the rung is used for today, so that I don't
have to open `route.py` to find out that the rung decides who answers a halt.

## Requirements

| ID | Requirement | Acceptance |
|---|---|---|
| [REQ-KCM-01] | **The comment states today's routing.** The comment above `KINDS` in `orchestrator/escalation.py` says that `route.py` dispatches the build, inspection or operations manager seat for those rungs (only with the platform on and the container runtime), and that the board and maintainer rungs hold the halt for a person. It no longer says "no routing yet". | Reading the comment next to `orchestrator/route.py` (`SEATS`, `routable`) shows no contradiction; `rg "no routing yet" orchestrator/` returns nothing. |
| [REQ-KCM-02] | **Nothing else changes.** Only comment lines in `orchestrator/escalation.py` change; no code, string constant or other file changes. | `git diff --stat` shows one file; every changed line starts with `#` after leading spaces; `sh tests/gates.sh --docker` (G1 to G4 and G6) exits 0. |

## Out of scope

- The `SEAT` string at `orchestrator/escalation.py:10` (" (until the seat exists: the session acting in it)"). It is printed in
  every brief, so changing it would change behaviour. It goes on the follow-up list for the next goal brainstorm.
- The other items of specter#538.

## Open decisions

- None. The comment's exact wording is fixed in `design.md`.
