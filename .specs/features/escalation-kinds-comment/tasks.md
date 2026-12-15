# escalation-kinds-comment The KINDS comment names today's routing — Tasks

Deploy impact: none

- [ ] 1 **Rewrite the KINDS comment.** Replace the first comment line above `KINDS` (with four lines) in `orchestrator/escalation.py` with the exact text in design.md "Approach". Touches only comment lines; `orchestrator/*` is guarded, so a person delivers this task by hand. Gate: `rg "no routing yet" orchestrator/` prints nothing — [REQ-KCM-01]
- [ ] 2 **Gate green.** Confirm `git diff` changes only comment lines of one file, then run `sh tests/gates.sh --docker` (G1 to G4 and G6) and report its exit code · after: 1 — [REQ-KCM-02]
- [ ] 3 **Story PR.** Open the story PR with `### Behaviour`, `### Where to look`, `### Gates` and `### Review` blocks and `Deploy impact: none`; close out Status per sync.md · after: 1, 2 — [REQ-KCM-01] [REQ-KCM-02]
