# v266 Broken relative links in two docs pages — Tasks

Deploy impact: none

- [x] 1 **Fix the trial report's eval links.** Point both eval links on line 3 to `../../../evals/<name>.md`, per the design's Approach table — [REQ-V266-01] [REQ-V266-03]
  Touches: `docs/retro/sprint-2/inputs/trial-report.md`
- [ ] 2 **Fix the factory-v2 brief's image links.** Point the seven `img/<name>.png` targets on lines 323, 377, 381 to `../../ui/img/<name>.png`, alt text unchanged — [REQ-V266-02] [REQ-V266-03]
  Touches: `docs/design/factory-v2/SPECTER_UI_BRIEF.md`
- [ ] 3 **Story PR.** Run the design's link check (nine OK, no MISSING), `git ls-files` on the nine targets, the diff-scope check and `sh tests/gates.sh --docker` (exit 0); open the story PR with that output in Evidence and `Deploy impact: none` · after: 1, 2 — [REQ-V266-01] [REQ-V266-02] [REQ-V266-03]
