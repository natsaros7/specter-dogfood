# escalation-kinds-comment The KINDS comment names today's routing — Design

Low risk: comments only. But the file is on a guarded path (`orchestrator/*` in `orchestrator/workspace.py:22` `GUARD_EXTRA`),
so the factory refuses to build it (`guarded-task`, `orchestrator/build.py:82`). A person delivers it on a branch and PR of their
own.

## Approach ([REQ-KCM-01] [REQ-KCM-02])

| Where | What |
|---|---|
| `orchestrator/escalation.py#KINDS` (the comment lines just above it) | Replace the first comment line with the text below. The second line (`# Evidence: ...`) stays as it is. [REQ-KCM-01] |
| Everything else | Unchanged. [REQ-KCM-02] |

The new comment, to be written exactly like this, four lines, each at most 140 characters as the file already allows:

```python
# kind -> (category, next action, evidence file, rung that decides it on #343's ladder). route.py (v180) reads the rung: for the
# build, inspection and operations manager rungs it dispatches that manager seat (route.SEATS) when Route.routable holds (platform
# on, container runtime, task claimed, nothing pushed); the board and maintainer rungs, and every halt it does not route, are held
# for a person.
```

The wording and the line breaks are fixed here, so the builder does not choose them.

## Trade-offs

**Considered:**

| Option | Gains | Costs | Ops impact (monitoring, debugging, rollback) | Why not |
|---|---|---|---|---|
| **Rewrite the comment to name route.py's use of the rung** | The file tells the truth by itself; it points to `route.SEATS` and `Route.routable` | Restates `route.py`, so the comment can go stale again if routing changes | None: no runtime effect; revert the commit to undo | — |
| Do nothing | No diff, no hand delivery | The comment keeps saying routing does not exist, which misleads anyone debugging a halt | None | The card asks for the fix, and a false comment in the escalation code costs debugging time |
| Delete the clause and only point at `route.py` ("see route.py for routing") | Cannot go stale on details | The reader still has to open another file to learn that the board and maintainer rungs never go to a seat | None | The card asks for the comment to say what the rung is used for |

**Fit:** keeps the escalation code's own description true · verdict: nice

**Reversibility and future look:** a two-way door: one comment, reverted with one commit. No check guards comment wording; the
README "Routing by rung" section remains the full reference.

## Decisions

### Q1 Who delivers the change, since orchestrator/* is guarded
`GUARD_EXTRA` in `orchestrator/workspace.py:22` guards `orchestrator/*`, so a factory build halts with `guarded-task`. That
halt's own next action (`orchestrator/escalation.py`, the `guarded-task` row) says to deliver by hand.
- a: by hand — a person applies the comment on their own branch and PR; follows the trust rule
- b: loosen the guard for comments — the factory could build it, but that changes the trust layer for a comment
- recommended: a
- decided: a 2026-12-15 planner (forced by the guard; option b is a trust-layer change, which is not in scope)

## Tests

- No new test: no behaviour changes. Existing tests must pass unedited.
- Check: `rg "no routing yet" orchestrator/` prints nothing.
- Check: `git diff` changes only comment lines of `orchestrator/escalation.py`.
- Gate: `sh tests/gates.sh --docker` exits 0 (G1 to G4 and G6).

## Rollout / rollback

No flag. It takes effect on merge; revert the commit to undo.

## Spec and doc impact

- None in `.specs/domains/`: `orchestrator/README.md` "Routing by rung" is already correct.
- External docs: none.
