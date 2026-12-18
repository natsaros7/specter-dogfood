# v281 Halt docs: two kit docs say what the orchestrator does with a halt — Requirements

Status: In progress

Tracker: none (a maintainer-picked card). Branch `spec/v281-halt-docs`. Size S: two sentences in two kit docs, no code.

## Why

Read in this tree on 2026-12-18 (git metadata was not readable in the planner's sandbox, so no sha is pinned).

- `kit/docs/pipeline.md` (line 28 before this feature) says: "Today the orchestrator still stops every halt for the human." Found with
  `grep -rn "every halt" --include=*.md .`.
- `kit/docs/model-routing.md` (line 31 before this feature) ends rule 3 with the same sentence. The same grep found it. Rule 3 already says a failed
  deep round goes to the Build manager (`kit/docs/model-routing.md` (lines 29-30 before this feature)), so the last sentence contradicts the rule it ends.
- What the code does since v280:
  - every halt kind has a rung in `orchestrator/escalation.py:20` (`KINDS`), read by `orchestrator/escalation.py#rung`: red gates
    go to the build manager, review blockers to the inspection manager, infra faults and unexpected states to the
    operations manager, a `decision` to the Board, a tripwire or `guarded-task` to the maintainer;
  - `orchestrator/route.py#routable` consults the seat of a manager rung only when there is a platform, the runtime is
    `container`, the task is claimed and nothing was pushed in this run, and never for a factory defect;
  - `orchestrator/route.py#route` returns the seat's call (release, Board or maintainer); a seat with no valid answer leaves
    the halt at its rung (`orchestrator/route.py#consult`, `NOTE_INVALID` and `NOTE_FAILED`: "it stays at this rung for a
    human");
  - a story hold asks its seat on the same terms (`orchestrator/organize.py:258`), and a factory defect is filed as its own
    issue (`orchestrator/organize.py:273-276`, `orchestrator/escalate.py:89` and `orchestrator/escalate.py:97`).
- `docs/how-it-works.md:45` already says this in prose, and `orchestrator/README.md:8` says the halt stops for a human
  outside platform runs in the container runtime. The two kit docs are the only places still saying "every halt".

## User story

As someone reading the kit docs in a project that installed specter, I want the "today" note on escalation to say what
the orchestrator actually does, so that I do not wait for a human call the code no longer asks for, or expect a seat
where the code still stops.

## Requirements

| ID | Requirement | Acceptance |
|---|---|---|
| [REQ-KHD-01] | **pipeline.md says where a halt goes today.** `kit/docs/pipeline.md`'s note under "When the human enters" says, in one or two sentences, that a halt goes to the manager seat of its rung in a platform run in the container runtime, waits at its rung elsewhere, and that a factory defect asks no seat and is filed as its own issue. | The line reads as design.md gives it; `grep -n "every halt" kit/docs/pipeline.md` prints nothing. |
| [REQ-KHD-02] | **model-routing.md rule 3 ends true.** The last sentence of rule 3 in `kit/docs/model-routing.md` says, in one sentence, when the Build manager's seat answers and where the halt waits otherwise. | The line reads as design.md gives it; `grep -n "every halt" kit/docs/model-routing.md` prints nothing. |
| [REQ-KHD-03] | **No ladder repeated, nothing else changes.** Neither sentence restates the full ladder or names an `orchestrator/` path, and no other file changes. | The diff touches only the two lines; `sh tests/gates.sh --only G4` (the org check's "not installed" rule) exits 0. |

## Out of scope

- The installed copies under `.specs/kit/docs/` in this repo: they are the run's copy of `kit/`, refreshed from it, not
  edited by hand.
- `orchestrator/README.md:8` and `docs/how-it-works.md`: already true.
- `kit/docs/model-routing.md` (line 42 before this feature) ("Today the orchestrator still runs the Inspector on deep for every task"): another
  claim, another card.
- Any code change, and the `CHANGELOG.md` entry, which the release routine writes.

## Open decisions

- None. The wording choices are two-way doors, settled in design.md's Decisions block.
