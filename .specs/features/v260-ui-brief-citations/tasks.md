# v260 UI brief citations — Tasks

Deploy impact: none

- [x] 1 **DECISION: scope of the citation fix.** DECISION Q1 in design.md: a) only the `specter_run.py` citations (the card's Want, smallest diff, about 35 other stale citations stay for a new card); b) also every other stale citation whose symbol is defined in one file today (brief right wherever the code has the symbol, bigger diff, per-symbol judgment); c) b plus rewriting the passages whose symbols are gone (fully true brief, a content rewrite past the card). Recommended: a. Record the pick as `- decided:` on Q1 — [REQ-UIB-01] [REQ-UIB-04]
- [x] 2 **Repoint the brief's citations.** Edit `docs/ui/SPECTER_UI_BRIEF.md` per the table in design.md Approach (and the Q1 b paragraph if decided b); change no other wording · after: 1 — [REQ-UIB-01] [REQ-UIB-02] [REQ-UIB-03] [REQ-UIB-04]
  Touches: `docs/ui/SPECTER_UI_BRIEF.md`.
  Gate: the check in design.md Tests prints only `OK` lines and `specter_run.py citations other than #main: 0`; then `sh tests/gates.sh --docker` exits 0.
- [x] 3 **Gates green.** Run `sh tests/gates.sh --docker` at the head; record the exit code and the Tests check output · after: 2 — [REQ-UIB-05]
  Gates: `sh tests/gates.sh --docker` at 3402e77 (task 3's round-0 head: the story tip 622bbd0 plus its pass list): rc 0, 5 passed (run by the orchestrator, run 20261217T211714-4493). Recorded at the board rung (the session, on the maintainer's delegation): the Builder may not edit tasks.md and its box has no Docker (dogfood escalation, natsaros7/specter#661).
  Tests check at 622bbd0:

  ```text
  OK core.py#box_cmd
  OK core.py#preconditions
  OK core.py#ready_tasks
  OK core.py#RENDER_ON
  OK core.py#run_role
  OK core.py#stop_requested
  OK core.py#task_items
  OK core.py#touches
  OK core.py#Journal.write
  OK specter_run.py#main
  specter_run.py citations other than #main: 0
  ```
- [ ] 4 **Story PR.** The story PR into `main`: `### Behaviour`, `### Where to look`, `### Gates` and `### Review` blocks, the Tests check output, and `Deploy impact: none`; close the feature out in requirements.md · after: 1, 2, 3 — [REQ-UIB-04] [REQ-UIB-05]
