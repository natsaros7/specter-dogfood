# Pass list — v260-ui-brief-citations, task 2 (Repoint the brief's citations)

Q1 is decided a (design.md, Decisions), so only the citations that name specter_run.py change.

Note on form: the brief's citations are quoted below as plain text, not in backticks. Its short file.py#symbol
form does not resolve from the repository root (design.md, Trade-offs, last row), and the old forms no longer resolve
at all. A bad citation such as specter_run.py#run_role is written here as plain text on purpose.

1. The diff touches only `docs/ui/SPECTER_UI_BRIEF.md`. No other file changes in this task's commit(s). [REQ-UIB-04]
2. Line 46 at the base: specter_run.py#run_role becomes core.py#run_role. [REQ-UIB-01]
3. Line 66 at the base: specter_run.py#task_items becomes core.py#task_items. The shorthand that follows, #ready_tasks
   and #touches, stays bare, because the file named last before it in that cell is now core.py. [REQ-UIB-01] [REQ-UIB-03]
4. Line 82 at the base: specter_run.py#Journal.write becomes core.py#Journal.write. [REQ-UIB-01]
5. Line 90 at the base: specter_run.py#run_role becomes core.py#run_role. [REQ-UIB-01]
6. Line 114 at the base: specter_run.py#preconditions becomes core.py#preconditions. The task.py#run_task citation
   before it stays as it is. [REQ-UIB-01]
7. Line 167 at the base: specter_run.py#ready_tasks becomes core.py#ready_tasks. The task.py#GUARD_EXTRA citation on
   the same line stays as it is: it does not name specter_run.py, and Q1 a leaves it out of scope. [REQ-UIB-01]
8. Line 192 at the base reads specter_run.py#main, core.py#stop_requested, #run_role after the edit. The first
   citation is unchanged, the second names core.py, and the bare #run_role follows core.py.
   [REQ-UIB-01] [REQ-UIB-02] [REQ-UIB-03]
9. Line 209 at the base: specter_run.py#box_cmd becomes core.py#box_cmd. [REQ-UIB-01]
10. Line 212 at the base: the bare #box_cmd in the Box table row becomes core.py#box_cmd. [REQ-UIB-03]
11. Line 262 at the base: specter_run.py#RENDER_ON becomes core.py#RENDER_ON. The board_view.py#render citation after
    it stays as it is. [REQ-UIB-01]
12. After the edit, the brief contains no specter_run.py + #symbol citation except specter_run.py#main. Decidable by
    reading the brief at the head: every match of specter_run.py# is followed by main. [REQ-UIB-01]
13. specter_run.py#main still appears exactly twice in the brief (base lines 34 and 192), and neither occurrence is a
    removed (-) line in the diff. [REQ-UIB-02]
14. The command lines at base lines 179 and 184 (specter_run.py plan …, task …, board …) are not touched by the diff.
    [REQ-UIB-02]
15. Every bare #symbol shorthand in the brief at the head follows, in the same table cell or sentence, a citation of
    the file that defines that symbol. In particular, no bare #symbol for a core.py symbol follows a specter_run.py
    citation. Read in the diff. [REQ-UIB-03]
16. A word diff of the brief changes only citation tokens. Each changed hunk swaps the file part of a citation
    (specter_run.py to core.py), or adds core.py in front of the bare #box_cmd. No prose, headings, table structure,
    punctuation outside the citation, or other citations change. [REQ-UIB-04]
17. No other stale citation in the brief is repointed. Examples are the task.py, board_view.py and questmap.py ones
    named in requirements.md Why, such as task.py#GUARD_EXTRA and board_view.py#CSS. Q1 is decided a, so any change to
    those is out of scope. [REQ-UIB-04]
18. The gates the orchestrator runs at the task head are green. [REQ-UIB-05]
