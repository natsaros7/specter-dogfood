# v260 UI brief citations — Requirements

Status: In progress

Tracker: the card "docs/ui brief: library citations still point at specter_run.py" (found during specter#604). Branch
`story/ui-brief-citations/integration`. Size S.

## Why

Verified on the spec station's checkout of `main` on 2026-12-17 (VERSION 0.14.0; the checkout's git metadata was not
readable, so no sha):

- Since v255 (specter#620) `orchestrator/specter_run.py` is the CLI only: it defines `main`
  (`orchestrator/specter_run.py#main`) and imports `Journal`, `preconditions`, `ready_tasks` and `touches` from `core`
  (the `from core import` line of `orchestrator/specter_run.py`).
- The library symbols the brief cites are defined in `orchestrator/core.py`, each exactly once in `orchestrator/*.py`:
  `orchestrator/core.py#box_cmd`, `orchestrator/core.py#Journal` (its method `write`), `orchestrator/core.py#preconditions`,
  `orchestrator/core.py#ready_tasks`, orchestrator/core.py#RENDER_ON, `orchestrator/core.py#run_role`,
  `orchestrator/core.py#task_items`, `orchestrator/core.py#touches`, `orchestrator/core.py#stop_requested`.
  Checked with `grep -nE "^(def|class) <s>\b|^<s> =" orchestrator/*.py` per symbol: each hit only `core.py`.
- `docs/ui/SPECTER_UI_BRIEF.md` still cites them as `specter_run.py` + `#<symbol>`. In the brief at the base (plain text, the
  brief is the file this feature edits): line 46 `run_role`; line 66 `task_items`, `#ready_tasks`, `#touches`; line 82
  `Journal.write`; line 90 `run_role`; line 114 `preconditions`; line 167 `ready_tasks`; line 192 `#stop_requested` and
  `#run_role` (shorthand after `specter_run.py#main`); line 209 `box_cmd`; line 212 a bare `#box_cmd` in a new table
  row; line 262 `RENDER_ON`. Lines 34 and 192 cite `specter_run.py#main`, which is right. Lines 179 and 184 name
  `specter_run.py` as the command to run, not a citation, and are right.
- No gate resolves the brief's citations: G4 runs `spec_lint.py --cites` on `.specs/` only (`tests/gates.sh`, the
  `gate G4` line), so the rot went unnoticed.
- The rot is wider than the card names. A script that resolved every `<file>.py` + `#<symbol>` in the brief against
  `orchestrator/` and `kit/scripts/` found about 35 more stale citations: task.py#… symbols that moved into the
  station mixins (for example `TaskRun.push` is now `Publish.push` in `publish.py`, `ROUNDS` is in `dispatch.py`,
  `read_stdout` in `stream.py`), board_view.py#CSS and `#ICONS` (now `board_style.py`), symbols that no longer exist
  anywhere (`GATE_OUT_MAX`, `DIFF_MAX`, board_view.py#topbar, `#graph`), and a `questmap.py` that is not in the repo.
  Whether this story fixes those is Q1 in design.md.

## User story

As someone building a UI on specter's orchestrator from the brief, I want each source citation in it to name the file
that defines the symbol today, so that I can open the code it describes without hunting for it.

## Requirements

| ID | Requirement | Acceptance |
|---|---|---|
| [REQ-UIB-01] | **Library citations name core.py.** Every citation of a library symbol in the brief that names `specter_run.py` (written out or as `#<symbol>` shorthand after it) names `core.py` instead: `box_cmd`, `Journal.write`, `preconditions`, `ready_tasks`, `RENDER_ON`, `run_role`, `stop_requested`, `task_items`, `touches`. | The check in design.md Tests prints no `specter_run.py` citation other than `#main`, and for each of these symbols finds its definition in `orchestrator/core.py`. |
| [REQ-UIB-02] | **The CLI citations stay.** `specter_run.py#main` (two places) and the `specter_run.py plan`/`task`/`board` command lines stay as they are. | `grep -c 'specter_run.py#main' docs/ui/SPECTER_UI_BRIEF.md` prints 2; the command rows are unchanged in the diff. |
| [REQ-UIB-03] | **Shorthand stays unambiguous.** A `#<symbol>` shorthand refers to the file named last before it in the same table cell or sentence; where the file changes, the citation names it (the bare `#box_cmd` in the Box row becomes `core.py#box_cmd`; line 192 becomes `specter_run.py#main`, `core.py#stop_requested`, `#run_role`). | Read in the diff: no shorthand follows a citation of a different file than the one that defines it. |
| [REQ-UIB-04] | **Only the brief changes.** The story's diff touches `docs/ui/SPECTER_UI_BRIEF.md` and this feature's spec files, nothing else; no wording other than the citations changes. | `git diff --name-only` of the story; a word diff of the brief shows only citation tokens. |
| [REQ-UIB-05] | **Gates green.** G1 to G4 and G6 pass at the story PR's head. | `sh tests/gates.sh --docker` exits 0. |

## Out of scope

- Any change to the orchestrator code or behaviour.
- Adding the brief's citations to a gate (for example a `--cites` run over `docs/`): a separate card, if wanted.
- The stale citations that do not name `specter_run.py`, unless Q1 in design.md is decided b or c.

## Open decisions

- DECISION Q1 (design.md): fix only the `specter_run.py` citations, or the brief's other stale citations too — the maintainer.
