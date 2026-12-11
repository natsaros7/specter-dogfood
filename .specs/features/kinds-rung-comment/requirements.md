# kinds-rung-comment The KINDS comment says what the rung does today — Requirements

Status: In progress

Tracker: specter#538 (item 1), picked for the v210 live proof (specter#475). Story branch
`story/kinds-rung-comment/integration`. Size S: one comment in one file, plus the gates.

## Why

Verified on the default branch on 2026-12-11 (the task worktree; the factory runs it outside git, so no sha is shown here):

- `orchestrator/escalation` (line 15 at the 2026-12-11 base, changed by this feature) is the comment above `KINDS`. It reads "kind -> (category, next action, evidence file,
  rung that should decide it: #343's ladder, recorded only, no routing yet)". The words "recorded only, no routing yet"
  are no longer true.
- `orchestrator/route.py:17` maps the three manager rungs to their seats (`SEATS`: build manager, inspection manager,
  operations manager). `orchestrator/route.py#Route` dispatches that seat once for a halt whose rung is in `SEATS`, and
  `Route.routable` (`orchestrator/route.py:95`) allows that only with the platform on, the container runtime, the task
  claimed, the worktrees set up and nothing pushed in this run.
- `orchestrator/escalation` (line 9 at the 2026-12-11 base) defines the five rungs. `board` (kind `decision`) and `maintainer` (kinds `tripwire`
  and `guarded-task`) have no seat in `SEATS`, so they are posted held for a person. `orchestrator/README.md:42`
  ("Routing by rung (v180, `route.py`)") and its table at `orchestrator/README.md:67` say the same thing.
- `orchestrator/escalation.py#rung` is still how every caller gets a kind's rung: `orchestrator/escalate.py:22` (the
  journal line), `orchestrator/route.py:108`, `orchestrator/route.py:143` and `orchestrator/route.py:159`.
- How it was checked: `grep -rn "no routing"` over `*.py` and `*.md` outside `.specs/features/` finds only
  that comment (line 15 of `orchestrator/escalation`). `grep -rn "escalation.rung\|rung("` over `orchestrator/*.py` lists the callers above.

## User story

As a maintainer or agent reading `orchestrator/escalation.py`, I want the comment above `KINDS` to say what the rung
does today, so that I don't think halts are never routed and don't go looking for routing code that "doesn't exist yet".

## Requirements

| ID | Requirement | Acceptance |
|---|---|---|
| [REQ-KRC-01] | **The comment says what the rung does today.** The comment above `KINDS` in `orchestrator/escalation.py` no longer says "recorded only" or "no routing yet". It says that the fourth field is the rung that decides the kind, that `route.py` dispatches the build, inspection or operations manager seat for those three rungs (only with the platform on, in the container runtime), and that the board and maintainer rungs hold the halt for a person. | `grep -n "no routing" orchestrator/escalation.py` finds nothing. A reviewer checks each claim in the new comment against `orchestrator/route.py#Route` (`SEATS`, `Route.routable`) and the "Routing by rung" table in `orchestrator/README.md`. |
| [REQ-KRC-02] | **Nothing else changes.** Only comment lines in `orchestrator/escalation.py` change: no code, data or string literal, and no other file outside this feature folder. | The story diff outside `.specs/features/kinds-rung-comment/` is comment lines of `orchestrator/escalation.py` only. `sh tests/gates.sh --docker` runs G1 to G4 and G6, each exits 0, with no test edited. |

## Out of scope

- The brief's `SEAT` suffix (`orchestrator/escalation`, line 10 at the base, " (until the seat exists: the session acting in it)"):
  it is user-facing output, and changing it changes behaviour. Follow-up for the next goal brainstorm.
- Any change to `orchestrator/README.md`, `route.py` or the rung map itself.
- The other items of specter#538.

## Open decisions

- DECISION: how this guarded change is delivered (by hand, or through the factory as the v210 live proof). Recorded as
  `design.md` Q1 and task 1. Owner: the maintainer.
