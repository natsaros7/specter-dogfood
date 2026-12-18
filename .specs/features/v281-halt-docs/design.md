# v281 Halt docs — Design

Docs only, low risk: two sentences in `kit/docs/`, which the installer copies into every project. No code, config, label or
gate changes. Not the trust layer.

## Approach ([REQ-KHD-01] [REQ-KHD-02] [REQ-KHD-03])

Replace one sentence in each file with the exact text below. The builder copies it as written; nothing else in either file
moves.

| Where | Today | After | REQ |
|---|---|---|---|
| `kit/docs/pipeline.md` (line 28 before this feature; the whole line) | `Today the orchestrator still stops every halt for the human.` | `Today, in a platform run in the container runtime, the orchestrator asks the seat of a halt's manager rung for one call (release, Board or Maintainer); elsewhere, or when the seat gives no valid answer, the halt waits at its rung for a person. A factory defect asks no seat: it is filed as its own issue.` | [REQ-KHD-01] |
| `kit/docs/model-routing.md` (line 31 before this feature; the sentence after `step 4).`; the line's first part stays) | `Today the orchestrator still stops every halt for the human.` | `Today that seat answers only in a platform run in the container runtime; elsewhere the halt waits at the Build manager's rung for a person.` | [REQ-KHD-02] |

Why each phrase is true, against the code:

| Phrase | Code |
|---|---|
| "a platform run in the container runtime" | `orchestrator/route.py#routable` (needs `self.plat` and `runtime == "container"`); story holds: `orchestrator/organize.py:258` |
| "the seat of a halt's manager rung" (a `decision` or a tripwire has no manager rung, so it asks no seat) | `orchestrator/route.py` `SEATS` (three managers) and `orchestrator/escalation.py:20` (`KINDS`) (the rung column) |
| "one call (release, Board or Maintainer)" | `orchestrator/route.py#consult` and `orchestrator/route.py#route` |
| "when the seat gives no valid answer, the halt waits at its rung" | `orchestrator/route.py#consult` (`NOTE_INVALID`, `NOTE_FAILED`) |
| "A factory defect asks no seat: it is filed as its own issue" | `orchestrator/route.py#routable` (`h.cause != escalation.FACTORY`); `orchestrator/escalate.py:89` and `orchestrator/escalate.py:97`; `orchestrator/organize.py:273-276` |
| model-routing: "that seat" is the Build manager's, which rule 3 names on line 30 | the cap halt is kind `gates` (`orchestrator/task.py:98`), rung build manager in `orchestrator/escalation.py:20` (`KINDS`) |

Neither new sentence names an `orchestrator/` path: `tests/org_check.py#check_installed` fails a kit paragraph that names
one without saying "not installed" ([REQ-KHD-03]). Neither lists the ladder: `kit/docs/pipeline.md` (line 27 before this feature) already names it and
links `kit/roles/README.md`.

## Trade-offs

**Considered:**

| Option | Gains | Costs | Ops impact (monitoring, debugging, rollback) | Why not |
|---|---|---|---|---|
| **Replace each sentence with the text above** | Both docs match the code and `docs/how-it-works.md:45`; one short diff | Two sentences to keep true when the runtime condition changes | None; revert the commit to undo | — |
| Do nothing | No work | The kit tells every installed project the opposite of what the code does; model-routing rule 3 contradicts itself | Readers wait for a human call that a seat already made | The card exists because the docs are wrong |
| Delete the two sentences | Nothing left to go stale | Loses the honest "today" caveat: outside the container runtime the halt still waits for a person, which the rest of the section does not say | None | Drops a true limit the reader needs |
| Restate the full ladder in each doc | Self-contained | Repeats `kit/roles/README.md` twice more; the card asks for one or two sentences | More places to fix on the next ladder change | Duplication |

**Fit:** keeps the kit's docs honest about the orchestrator, the stated aim of v280 · verdict: prio

**Reversibility and future look:** two-way door: a text change, reverted by one commit. When a seat answers outside the
container runtime, both sentences change again; `grep -rn "container runtime" kit/docs` finds them.

## Decisions

### Q1 Should model-routing.md also mention the factory defect?
The card names the factory-defect rule for both docs. Rule 3 is about a failed deep round, which halts with kind `gates` and
cause `correct stop` (`orchestrator/task.py:98`, `orchestrator/escalation.py:20` (`KINDS`)), never a factory defect.
- a: leave it out — the sentence stays true to the rule it ends; pipeline.md carries the general rule
- b: add it — matches the card word for word, but says something rule 3's halt never hits
- recommended: a
- decided: a 2026-12-18 planner (two-way door inside the card's scope)

### Q2 Name the runtime condition, or say "today a halt goes to its manager"?
`orchestrator/route.py#routable` consults a seat only in a platform run in the container runtime; elsewhere the halt still
waits for a person (`orchestrator/README.md:8` says the same).
- a: name the condition — longer by a clause, and true everywhere the kit is read
- b: drop it — shorter, but false for a host-runtime or local run
- recommended: a
- decided: a 2026-12-18 planner (two-way door; "says what the code does now" in the card)

## Tests

- `grep -rn "every halt" kit/docs` prints nothing.
- `grep -c "container runtime" kit/docs/pipeline.md kit/docs/model-routing.md` prints 1 for each file.
- `sh tests/gates.sh --only G4` exits 0: the org check has no "names orchestrator/ ... without not installed" line for either
  file, and the README and spec checks still pass.
- The task PR's diff touches exactly the two lines named above.

## Rollout / rollback

No flag. The new text ships in the next kit release through `install.sh`'s upgrade; revert the commit to undo.

## Spec and doc impact

- No `.specs/domains/` file: specter keeps none (`.specs/README.md`).
- `.specs/kit/docs/` here is the run's copy of `kit/`; it follows `kit/` and is not edited.
- External docs: none.

Deploy impact: none.

## Tasks

### Task 1
- **Touches:** `kit/docs/pipeline.md` (line 28), `kit/docs/model-routing.md` (line 31)
- **Acceptance:** both lines read as the Approach table gives them; `grep -rn "every halt" kit/docs` prints nothing.
- **Gate:** `sh tests/gates.sh --only G4`, then the full Gates through `gates.py`.

### Task 2
The story PR from the integration branch to `main`: no file edits, so no Touches bullet.
