# Pass list: v281-halt-docs, task 1

Every backticked `path:line` below resolves from the repository root, at the base and after the task: each replacement keeps
its line, so neither file's line count changes. A bad citation would put the work dir's checkout folder in front of the path,
for example base/kit/docs/pipeline.md:28; none below does.

1. [REQ-KHD-01] In `kit/docs/pipeline.md:28`, the line `Today the orchestrator still stops every halt for the human.` is
   replaced, as the whole line, by exactly design.md's text, word for word and on one line:
   `Today, in a platform run in the container runtime, the orchestrator asks the seat of a halt's manager rung for one call (release, Board or Maintainer); elsewhere, or when the seat gives no valid answer, the halt waits at its rung for a person. A factory defect asks no seat: it is filed as its own issue.`
2. [REQ-KHD-01] The new pipeline.md line stays at line 28, under the "When the human enters" heading, directly after the
   ladder line at `kit/docs/pipeline.md:27`, with the blank line and the "Spec approval" bullet after it unchanged.
3. [REQ-KHD-02] In `kit/docs/model-routing.md:31`, only the sentence `Today the orchestrator still stops every halt for the human.`
   is replaced, by exactly:
   `Today that seat answers only in a platform run in the container runtime; elsewhere the halt waits at the Build manager's rung for a person.`
   The line's first part, `   (two fix rounds per task, [review-loop.md](review-loop.md) step 4).` with its three-space indent, stays byte for byte,
   followed by one space and the new sentence.
4. [REQ-KHD-02] (Decision Q1 a) The model-routing sentence says nothing about a factory defect; rule 3's lines
   `kit/docs/model-routing.md:29-30` and rule 4 at `kit/docs/model-routing.md:32` are unchanged.
5. [REQ-KHD-01] [REQ-KHD-02] After the diff, no file under `kit/docs/` contains the string "every halt"; the base held it only
   at `kit/docs/pipeline.md:28` and `kit/docs/model-routing.md:31`.
6. [REQ-KHD-01] [REQ-KHD-02] (Decision Q2 a) Each new sentence names the runtime condition, "a platform run in the container
   runtime", which matches the code's condition at `orchestrator/route.py:98` (`self.plat` and `runtime == "container"`);
   and each names where the halt waits otherwise ("waits at its rung" / "waits at the Build manager's rung"), which matches
   the fixed notes at `orchestrator/route.py:22-23`.
7. [REQ-KHD-03] Neither new sentence contains the string `orchestrator/`, so the org check's rule at `tests/org_check.py:145`
   (a kit paragraph naming `orchestrator/` must say "not installed") raises no line for either file; G4 is green in the
   orchestrator's Gates run at the head.
8. [REQ-KHD-03] Neither new sentence restates the ladder: no list of station, manager, Board and Maintainer rungs and no
   per-kind mapping like the one at `orchestrator/escalation.py:20-35`; the pipeline line names only the three calls
   "(release, Board or Maintainer)" the design gives.
9. [REQ-KHD-03] The diff touches exactly two lines: `kit/docs/pipeline.md:28` and `kit/docs/model-routing.md:31`. No other line
   in either file changes (including the separate "deep for every task" claim at `kit/docs/model-routing.md:42`), and no other
   file changes: not the installed copies under `.specs/kit/docs/`, not `docs/how-it-works.md`, not `orchestrator/README.md`,
   not `CHANGELOG.md`, and no code.
10. [REQ-KHD-03] The full Gates the orchestrator runs (`gates.py`) are green at the task's head.
