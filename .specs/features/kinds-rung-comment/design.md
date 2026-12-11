# kinds-rung-comment The KINDS comment says what the rung does today — Design

Low risk: one comment changes and the code does not. But `orchestrator/*` is a guarded path for the factory
(`orchestrator/workspace.py:20`, `GUARD_EXTRA`), so the delivery route is a decision (Q1).

## Approach ([REQ-KRC-01] [REQ-KRC-02])

| Where | What |
|---|---|
| `orchestrator/escalation.py` (the comment above `KINDS`, line 15) | Replace "rung that should decide it: #343's ladder, recorded only, no routing yet" with what is true today ([REQ-KRC-01]). Line 16, the evidence comment, stays as it is. No other line changes ([REQ-KRC-02]). |

- **Touches:** `orchestrator/escalation.py`

Target wording. The builder uses this text unless a gate needs another line break. It is two comment lines that each
fit the file's line length:

```python
# kind -> (category, next action, evidence file, rung that decides it: #343's ladder). route.py dispatches the build, inspection or
# operations manager seat for its rung (platform on, container runtime only); the board and maintainer rungs hold it for a person.
```

Each claim and where it is true:

| Claim in the comment | True at |
|---|---|
| route.py dispatches a seat for the three manager rungs | `orchestrator/route.py:17` (`SEATS`), `orchestrator/route.py#Route` (`Route.consult`) |
| only with the platform on, in the container runtime | `orchestrator/route.py:95` (`Route.routable`) |
| the board and maintainer rungs hold the halt for a person | not in `SEATS`; `orchestrator/README.md:63` ("`board` and `maintainer` post held at that rung") |

`Route.routable` has more conditions (claimed, worktrees set up, nothing pushed). The comment leaves them to
`route.py` and the README, so that it doesn't become a second copy that drifts.

## Trade-offs

**Considered:**

| Option | Gains | Costs | Ops impact (monitoring, debugging, rollback) | Why not |
|---|---|---|---|---|
| **Rewrite the comment to say what the rung does and point at route.py (above)** | A reader sees right away that routing exists and where it lives | Two comment lines; a later routing change has to update them | None at runtime; rollback is a revert of one comment | — |
| Do nothing | No diff | The comment keeps saying "no routing yet", which sends readers and agents after a feature they think is missing (the inventory already reported it, specter#538) | None | The card exists because the false line misleads |
| Drop the rung clause and just write "see route.py" | Can't drift | The reader loses what the fourth field means | None | The field's meaning belongs next to the data |
| List every `Route.routable` condition in the comment | Complete | A second copy of the README's rules that will drift | None | Drift risk is worth more than the extra detail |

**Fit:** keeps the factory's code truthful about itself, so the inventory finds nothing here · verdict: nice

**Reversibility and future look:** two-way door, a revert of one comment. Nothing checks comment text; the `grep` in
[REQ-KRC-01] is the acceptance check, not a standing fitness function.

## Decisions

### Q1 How is this guarded change to orchestrator/escalation.py delivered?
`orchestrator/*` is in `GUARD_EXTRA` (`orchestrator/workspace.py:20`). A factory build that touches it halts in
`orchestrator/build.py:80` as `guarded-task` when the task's Touches declare the path (`tripwire` when they don't), and
that halt goes to the maintainer rung. The card was picked for the v210 live proof (specter#475), whose intent we
can't read from here.
- a: By hand on a deep session, as v180 did for `orchestrator/*` — the change lands; the factory only runs the spec station and the gates around it
- b: Through the factory, Touches declared — the build halts as `guarded-task` on purpose, which proves the guard live; then the change is delivered by hand anyway (two runs)
- c: Widen the guard so the factory may edit comment-only orchestrator diffs — a change to the trust layer and an ADR for a two-line comment; out of proportion
- recommended: a

## Tests

- No new test: the change is a comment. [REQ-KRC-01]: `grep -n "no routing" orchestrator/escalation.py` exits 1 (no match),
  and the inspector checks each claim against the table above.
- [REQ-KRC-02]: `git diff --stat` on the story branch shows only `orchestrator/escalation.py` and this feature folder, and
  `git diff -U0 -- orchestrator/escalation.py` shows only lines that start with `#`. `sh tests/gates.sh --docker`: G1
  (syntax, `hygiene.py`), G2, G3, G4 (specs, org check) and G6 (orchestrator selftest) each exit 0.

## Rollout / rollback

No flag, no config. It ships when the story PR merges; to undo, revert the commit.

## Spec and doc impact

- `.specs/domains/`: none; no domain spec quotes this comment.
- `orchestrator/README.md` "Routing by rung" already says what is true; it does not change.
- External docs: none.
