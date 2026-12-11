# kinds-rung-comment The KINDS comment says what the rung does today — Tasks

Deploy impact: none

- [ ] 1 **DECISION: how the guarded edit is delivered.** Record design.md Q1 (`orchestrator/*` is guarded, `orchestrator/workspace.py:20`). Options: a) by hand on a deep session (the change lands in one run; the factory only runs the spec and the gates); b) through the factory with Touches declared (the build halts as `guarded-task` on purpose, which proves the guard live for specter#475, then the change is made by hand: two runs); c) widen the guard for comment-only diffs (a trust-layer change and an ADR, out of proportion). Recommendation: a — [REQ-KRC-02]
- [ ] 2 **Rewrite the KINDS comment.** Replace the comment above `KINDS` in `orchestrator/escalation.py` (line 15 at the base) with design.md's target wording; change no other line · after: 1 — [REQ-KRC-01] [REQ-KRC-02]
  Touches: `orchestrator/escalation.py`
  Verify: `grep -n "no routing" orchestrator/escalation.py` exits 1; `git diff -U0 -- orchestrator/escalation.py` shows only `#` lines
- [ ] 3 **Gate green.** Run `sh tests/gates.sh --docker`; G1 to G4 and G6 each exit 0, no test edited · after: 2 — [REQ-KRC-02]
- [ ] 4 **Story PR.** Open the story PR `story/kinds-rung-comment/integration` → `main` with the `### Behaviour`, `### Where to look`, `### Gates` and `### Review` blocks and `Deploy impact: none`, and close out requirements.md's Status · after: 1, 2, 3 — [REQ-KRC-01] [REQ-KRC-02]
