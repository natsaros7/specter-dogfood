# Pass list: v201-live-fixture task 2

Task: append the line `And from task 2.` to `hello.md`, below task 1's line, [REQ-V201-02].

1. The diff changes exactly one file, `.specs/features/v201-live-fixture/hello.md`, and touches no other path. This
   includes code, other docs, other specs, and this feature's `requirements.md`, `design.md` and `tasks.md` other than
   the task 2 tick described in check 6. [REQ-V201-02]; requirements "Out of scope"; design "Task 2: Touches".
2. At the head, `hello.md` holds exactly two lines, in this order: `Hello from task 1.` then `And from task 2.`. There is
   nothing before, between or after them: no blank lines, no heading, no extra text. [REQ-V201-02] acceptance.
3. The first line `Hello from task 1.` stays byte-for-byte unchanged: the diff has no `-` line for it, it keeps the same
   spelling, case and trailing period, and gains no trailing whitespace. [REQ-V201-02] ("with the first unchanged").
4. The added line is exactly `And from task 2.`: capital `A`, the trailing period, no leading or trailing whitespace,
   no list marker and no quotes. [REQ-V201-02].
5. The file ends with a single final newline after `And from task 2.`. The diff does not show
   `\ No newline at end of file` for the new content and does not add a trailing blank line. [REQ-V201-02]; design
   "Task 2" ("with a final newline").
6. If `tasks.md` changes, the only change is ticking task 2 (`- [ ] 2` becomes `- [x] 2`), with the rest of the line
   and task 1's line unchanged. Under `.specs/kit/playbooks/sync.md`, `requirements.md` and `design.md` need no update
   because the behaviour matches the spec as written. [REQ-V201-02]; sync playbook.
7. The gates the orchestrator runs (G1 to G4 and G6) are green at the head, with G4 specifically green.
   [REQ-V201-02] acceptance ("G4 green"); design "Tests".
