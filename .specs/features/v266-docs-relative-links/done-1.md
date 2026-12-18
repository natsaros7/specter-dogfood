# Pass list: v266 Task 1 (fix the trial report's eval links)

Scope: `docs/retro/sprint-2/inputs/trial-report.md` only. [REQ-V266-01] [REQ-V266-03]

1. In `docs/retro/sprint-2/inputs/trial-report.md`, the diff turns the link target `2026-11-29-acme-orchestrator.md` into
   `../../../evals/2026-11-29-acme-orchestrator.md`. It is the link whose text is `R1 run 1`, on line 3 at the base. [REQ-V266-01]
2. In the same file, the diff turns the link target `2026-11-29-acme-orchestrator-run2.md` into
   `../../../evals/2026-11-29-acme-orchestrator-run2.md`. It is the link whose text is `run 2`, on the same line. [REQ-V266-01]
3. The link texts `R1 run 1` and `run 2` are byte-for-byte the same before and after the diff. [REQ-V266-01]
4. Each new target, joined to `docs/retro/sprint-2/inputs/`, normalizes to `docs/evals/2026-11-29-acme-orchestrator.md`
   or `docs/evals/2026-11-29-acme-orchestrator-run2.md`. Both files exist at the base tree and are not added, moved
   or changed by the diff. Each target uses exactly three `../` segments, carries no `#anchor` and is not an absolute
   or `https:` URL. [REQ-V266-01] [REQ-V266-03]
5. On line 3, the only change is the two targets. Taken token by token, the old and new line differ only inside the two
   `](...)` targets: the surrounding prose, punctuation, whitespace and any other links stay the same. [REQ-V266-03]
6. No other line of `docs/retro/sprint-2/inputs/trial-report.md` changes, including the trailing newline and line endings. [REQ-V266-03]
7. The task's diff touches no file other than `docs/retro/sprint-2/inputs/trial-report.md`. Edits to
   `.specs/features/v266-docs-relative-links/` (for example ticking task 1 in `tasks.md`) are the only exception. In
   particular, the diff changes no file in `docs/evals/`, `docs/design/factory-v2/` (that file belongs to Task 2), code,
   kit, tests or other specs, and adds no new file. [REQ-V266-03]
8. The project's Gates (`gates.py` / `sh tests/gates.sh --docker`, run by the orchestrator) are green at the task's head. [REQ-V266-03]
