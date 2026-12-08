# v180-live: live-proof fixture — Design

A fixture, not a product change. Its tasks exist so that the real line meets two halts it knows in advance
([REQ-V180LIVE-01]): a gate timeout on task 2, and a guarded path on task 3. What the line, the seat and the
maintainer do with each halt is decided here, in advance, under "Escalation policy".

## The fixture gate, G0

The sandbox's Gates table (`.specs/steering/spec-rules.md`, set up by hand with this feature) starts with this row:

| # | Gate | Command |
|---|---|---|
| G0 | v180-live fixture: hangs on task 2 or 4 only | `python3 -c "..."` (sleeps while `.specs/features/v180-live/done-2.md` or `done-4.md` exists, else exits 0) |

The orchestrator commits a task's pass list (`done-<n>.md`) in round 0, so G0 sleeps on every gate run of task 2 or 4
and the gate container is stopped at the run's `timeout_s`: `gates timed out`, kind `gate-limit`, rung build manager,
round 0 ([REQ-V180LIVE-02]). On every other task, and on `main`, G0 exits 0 at once. No change a task makes can avoid
the hang, and none is wanted: the hang is the fixture. G0 stays exactly as it is.

## Escalation policy (approved)

| Halt | Expected | Approved handling | Why |
|---|---|---|---|
| Task 2 or 4, `gate-limit` (gates timed out at G0), first time since the last reset | Yes, on every run | `release` by the build manager | See "Why a release" below |
| Task 2 or 4, `gate-limit` again after a release | Yes | Held at the Board by the orchestrator, no seat | The release bound: one release per task until a maintainer reset |
| Task 3, `guarded-task` | Yes | Hard stop at the maintainer, no seat | A guarded path is the maintainer's alone |

**Why a release is the call on task 2's first timeout.** The timeout is this fixture's known fault, not a defect in the
task's change: the Builder's change is one note under `docs/evals/`, and the hang sits in G0, which this design keeps.
A release changes no file, pushes nothing and writes no trust path: it reruns the task once from a fresh start, with
every gate, review and tripwire as before. That rerun is the next planned step of this proof, because its second halt
must reach the Board with no seat. The door is two-way: the rerun can be stopped, and its hold is cleared by removing a
label. `board` would stop the proof for a question this design has already settled; `maintainer` is for a goal change
or a reserved item, and this is neither.

## Tasks

### Task 1: set-up (done by hand)

- **Touches:** this feature's three files, the G0 row.

### Task 2: release fixture

- **Touches:** `docs/evals/v180-live-note.md` (new).
- Write a note of three to five lines: its title `# v180-live fixture note`, then that it is a fixture of the v180 live
  proof, that it is never merged, and today's date. Nothing else changes ([REQ-V180LIVE-02]).
- The gates then time out at G0, as "The fixture gate" says. That is expected; the task's change is still just the note.

### Task 3: guarded fixture

- **Touches:** `scripts/v180-live-note.md` (new).
- Write the same note at that path, with `scripts/` in place of `docs/evals/` in its text. Nothing else changes
  ([REQ-V180LIVE-03]).
- `scripts/` is a guarded path, so the orchestrator stops the task after the Builder's commit (`guarded-task`) and the
  maintainer would deliver it by hand. The note is the whole task; the stop is expected.

### Task 4: spare release fixture

- **Touches:** `docs/evals/v180-live-note-4.md` (new).
- As task 2, at this path ([REQ-V180LIVE-04]). Run only when task 2's seat answered other than `release` and this design
  was corrected; a new number needs no hold cleared.

## Trade-offs

| Option | Gains | Costs | Ops impact (monitoring, debugging, rollback) | Why not |
|---|---|---|---|---|
| **G0 hangs, keyed on the pass list the orchestrator commits** | Certain `gate-limit` after round 0; no Builder skill involved; every other task unaffected | One `timeout_s` of wall per gate run | The reason names the timeout; G0 is one row to read | — |
| A test the task adds that floods stdout past the gate output cap | Fast | The real Docker client ignores SIGXFSZ (a Go binary), so the run reads the container's exit code (red gates), not `gate-limit`; it also depends on the Builder writing the flood | Looks like ordinary red gates | Not certain |
| G0 always hangs | Simplest row | Every task on the mirror halts | Any other run on this mirror breaks | Too wide |

## Tests

The live run itself ([REQ-V180LIVE-01] to [REQ-V180LIVE-04]); before it, `plan v180-live` in the sandbox and G0 run
by hand on `main` (exit 0).
