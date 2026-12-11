# Pass list: v201-live-fixture task 1 — [REQ-V201-01]

1. The diff adds a new file at exactly `.specs/features/v201-live-fixture/hello.md`, created by this task and not already there at the base. [REQ-V201-01]
2. The content of `hello.md` is exactly the one line `Hello from task 1.`, with the same case and the final period, and no leading or trailing whitespace on that line. [REQ-V201-01]
3. `hello.md` holds that one line followed by one final newline and nothing else: no second line, no blank lines and no front matter or heading. The line `And from task 2.` is not in the file, since it belongs to task 2 [REQ-V201-02]. [REQ-V201-01; design.md Task 1]
4. The diff changes no file other than `hello.md`. That covers `tasks.md`, `requirements.md`, `design.md`, any code, other docs and other specs. [REQ-V201-01 scope; requirements.md "Out of scope"; design.md Task 1 "Change no other file"]
5. Gate G4 is green at the head. The design's other gates (G1 to G3 and G6) are also green at the head, as for every task. [REQ-V201-01 acceptance "G4 green"; design.md Tests]
