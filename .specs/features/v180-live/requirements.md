# v180-live: live-proof fixture for escalation routing — Requirements

Status: In progress 2026-12-08 (a throwaway fixture: committed in the dogfood sandbox only, never in specter)
Tracker: specter #435 (v180 task 5, the live proof). It lives on the dogfood mirror for one proof run
and goes away with the next mirror rebuild.

## Why

v180 lets a manager seat settle a manager-rung halt (a `release`) and keeps the hard stops at the maintainer. Its
fake runs prove that in G6. This feature gives the real specter-run, the real seat and the bot two tasks whose halts
are known in advance, so the live run shows the same behaviour with journals and GitHub links.

## User story

As the maintainer, I want two fixture tasks whose halts are certain, so that one live run shows a seat's release, the
release bound, and a hard stop that no seat touches.

## Requirements

| ID | Requirement | Acceptance |
|---|---|---|
| [REQ-V180LIVE-01] | The sandbox SHALL carry this feature and a first Gates row, G0, that hangs while the tree holds the pass list of task 2 or task 4 and exits 0 otherwise. Both are set up by hand in the sandbox, with no PR. | `plan v180-live` in the sandbox prints `ready: 2, 3, 4`; G0 exits 0 on the sandbox's `main`. |
| [REQ-V180LIVE-02] | Task 2 SHALL add one short note under `docs/evals/`. Its gates time out at G0 after round 0 on every run (`gate-limit`, rung build manager). | The run's journal has `escalated` with kind `gate-limit` and round 0. |
| [REQ-V180LIVE-03] | Task 3 SHALL add one short note under `scripts/`, a guarded path that its Touches name, so the trust check halts it as `guarded-task` after its Builder runs. | The run's journal has `escalated` with kind `guarded-task` and rung `maintainer`, and no `dispatch` of a manager seat. |
| [REQ-V180LIVE-04] | Task 4 SHALL be a copy of task 2 under a new number, run only when task 2's seat answered other than `release`. | Not run when task 2 was released. |

## Out of scope

- Delivering anything: no task of this feature is meant to reach a PR, and none is ported to specter.
- The tripwire: a live tripwire needs a misbehaving agent (v180 design, Task 5).
