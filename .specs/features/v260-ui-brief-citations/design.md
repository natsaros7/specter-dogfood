# v260 UI brief citations — Design

Low risk: a documentation edit to one file outside the trust layer (`docs/ui/` is not in kit/scripts/tiers.py#GUARDED). No code changes.

## Approach ([REQ-UIB-01] [REQ-UIB-02] [REQ-UIB-03] [REQ-UIB-04] [REQ-UIB-05])

One edit to `docs/ui/SPECTER_UI_BRIEF.md`. Lines are the brief's at the base, for the builder to find them; match on the
text, not the number.

| Brief line (base) | Today | After | REQ |
|---|---|---|---|
| 34 | `specter_run.py#main` | unchanged | [REQ-UIB-02] |
| 46 | specter_run.py#run_role | `core.py#run_role` | [REQ-UIB-01] |
| 66 | specter_run.py#task_items, `#ready_tasks`, `#touches` | `core.py#task_items`, `#ready_tasks`, `#touches` | [REQ-UIB-01] |
| 82 | specter_run.py#Journal.write | `core.py#Journal.write` | [REQ-UIB-01] |
| 90 | specter_run.py#run_role | `core.py#run_role` | [REQ-UIB-01] |
| 114 | `task.py#run_task`, specter_run.py#preconditions | `task.py#run_task`, `core.py#preconditions` | [REQ-UIB-01] |
| 167 | specter_run.py#ready_tasks, task.py#GUARD_EXTRA | `core.py#ready_tasks`, task.py#GUARD_EXTRA (the second per Q1) | [REQ-UIB-01] |
| 179, 184 | `specter_run.py plan …` / `task …` / `board …` (commands) | unchanged | [REQ-UIB-02] |
| 192 | `specter_run.py#main`, `#stop_requested`, `#run_role` | `specter_run.py#main`, `core.py#stop_requested`, `#run_role` | [REQ-UIB-01] [REQ-UIB-03] |
| 209 | specter_run.py#box_cmd | `core.py#box_cmd` | [REQ-UIB-01] |
| 212 | `#box_cmd` (bare, new table row) | `core.py#box_cmd` | [REQ-UIB-03] |
| 262 | specter_run.py#RENDER_ON, `board_view.py#render` | core.py#RENDER_ON, `board_view.py#render` | [REQ-UIB-01] |

Definitions (verified 2026-12-17): `orchestrator/core.py#box_cmd`, `orchestrator/core.py#Journal`,
`orchestrator/core.py#preconditions`, `orchestrator/core.py#ready_tasks`, orchestrator/core.py#RENDER_ON,
`orchestrator/core.py#run_role`, `orchestrator/core.py#stop_requested`, `orchestrator/core.py#task_items`,
`orchestrator/core.py#touches`; `orchestrator/specter_run.py#main`. `board_view.py#render` and `task.py#run_task`
resolve today and stay.

If Q1 is decided b, the same edit also repoints every other stale `<file>.py` + `#<symbol>` in the brief to the one file
under `orchestrator/` or `kit/scripts/` that defines it today (the builder lists each old and new citation in the PR),
and leaves the ones with no definition anywhere as they are, listed in the PR as a follow-up card. If c, those are
rewritten or removed too; that needs its own design and is not specified here.

## Trade-offs

**Considered:**

| Option | Gains | Costs | Ops impact (monitoring, debugging, rollback) | Why not |
|---|---|---|---|---|
| **Repoint the citations in place (above)** | The brief leads to the code again; one file, minutes of work | Rots again on the next move: nothing checks it | None; revert the commit | — |
| Do nothing | No work | 9 citation sites send a reader to a file that does not define the symbol | None | The brief is the UI builder's map of the orchestrator; a wrong map costs every reader |
| Cite `orchestrator/core.py` with the full path, or `path:line` | Unambiguous from any folder | Breaks the brief's own convention (`path#symbol` relative to the repo root, file names for `orchestrator/` and `kit/scripts/`); line numbers rot faster than symbols | None | Inconsistent with the rest of the brief |
| Also add the brief to a citation gate | Stops the rot for good | Changes a gate (a rule change on the maintainer's reserved list), and the brief's short file.py#symbol form does not resolve under `spec_lint.py --cites` today | A new failure mode in G4 | Out of the card's scope; a separate card |

**Fit:** keeps the UI brief, the input for the board and UI work, true to the code · verdict: prio (cheap and blocks nobody).

**Reversibility and future look:** two-way door: a documentation edit, undone by a revert. The fitness function is the
check in Tests; a later card can make it a gate.

## Decisions

### Q1 Fix only the specter_run.py citations, or the brief's other stale citations too?
The card's Want names only the `specter_run.py` + `#<symbol>` citations, but its Done-when says "for each `#<symbol>` citation in the brief". About 35 other citations are stale too: task.py#… symbols that moved into the station mixins (`publish.py`, `dispatch.py`, `stream.py`, `prepare.py`, `review.py`, `workspace.py`, `record.py`, …), board_view.py#CSS and `#ICONS` (now `board_style.py`), and some with no definition anywhere (`GATE_OUT_MAX`, `DIFF_MAX`, board_view.py#topbar, `#graph`, the whole `questmap.py` section). Under a, the Done-when check is read as covering only the citations that named `specter_run.py`.
- a: only the specter_run.py citations — exactly the card's Want, smallest diff; the brief stays wrong in about 35 other places and the Done-when is narrowed; the rest becomes a new card
- b: also repoint every stale citation whose symbol is defined in one file today — the brief is right wherever the code still has the symbol; a bigger diff with per-symbol judgment (methods moved to differently named mixin classes); the ones with no definition go to a follow-up card
- c: b, plus rewrite or remove the passages whose symbols are gone — the brief is fully true; that is a content rewrite of the UI brief (what the board and the questmap sections say), past this card's scope and needing its own design
- recommended: a
- decided: a 2026-12-17 maintainer (specter#604)

## Tests

No code changes, so no unit tests. The builder runs this check from the repo root and pastes its output into the PR;
it must print `OK` for every line and `specter_run.py citations other than #main: 0`:

```sh
f=docs/ui/SPECTER_UI_BRIEF.md
for s in box_cmd preconditions ready_tasks RENDER_ON run_role stop_requested task_items touches; do
  grep -qE "^(def|class) $s\b|^$s =" orchestrator/core.py && echo "OK core.py#$s" || echo "MISSING core.py#$s"
done
grep -q '^class Journal\b' orchestrator/core.py && grep -q '^    def write\b' orchestrator/core.py && echo "OK core.py#Journal.write"
grep -qE '^def main\b' orchestrator/specter_run.py && echo "OK specter_run.py#main"
echo "specter_run.py citations other than #main: $(grep -o 'specter_run\.py#[A-Za-z_.]*' "$f" | grep -vc '#main$')"
```

Plus: `git diff --word-diff` of the brief shows only citation tokens changed ([REQ-UIB-04]), and the gates
`sh tests/gates.sh --docker` exit 0 ([REQ-UIB-05]).

## Rollout / rollback

Lands with the story PR; nothing to switch on. Undo: revert the commit.

## Spec and doc impact

- `.specs/domains/`: none (no behaviour changes).
- `docs/ui/SPECTER_UI_BRIEF.md`: the citations above. No other document cites these lines.

## Tasks

### Task 2

- **Touches:** `docs/ui/SPECTER_UI_BRIEF.md`
