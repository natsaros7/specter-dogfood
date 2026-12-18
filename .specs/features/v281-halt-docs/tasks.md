# v281 Halt docs — Tasks

Deploy impact: none

- [x] 1 **Two kit docs say where a halt goes today.** Replace the "every halt" sentence in `kit/docs/pipeline.md` (line 28 before this feature) and `kit/docs/model-routing.md` (line 31 before this feature) with design.md's text — [REQ-KHD-01] [REQ-KHD-02] [REQ-KHD-03]
  Goal: a reader of the installed kit learns when a halt reaches a manager seat and when it waits for a person
  Read: design.md Approach (the exact text for both lines) and Decisions Q1, Q2; `orchestrator/route.py#routable`
  Do: replace only those two sentences, word for word; touch nothing else in either file
  Verify: `grep -rn "every halt" kit/docs` prints nothing; `sh tests/gates.sh --only G4` exits 0; then the full Gates
- [ ] 2 **Story PR.** The story PR from the integration branch to `main`, its section 1 from the planner's report, `Deploy impact: none` · after: 1 — [REQ-KHD-03]
