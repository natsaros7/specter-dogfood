# v201 Live fixture for integration-branch publishing — Design

## Approach ([REQ-V201-01] [REQ-V201-02])

Two one-line edits to one new file in this feature's own folder (docs tier, `.specs/features/*`), so the gates, the
review and the bar are exercised and nothing else in the repo moves.

## Tasks

### Task 1: the first line

- **Touches:** `.specs/features/v201-live-fixture/hello.md` (new).
- Create the file with exactly one line, `Hello from task 1.`, and a final newline. Change no other file.

### Task 2: the second line

- **Touches:** `.specs/features/v201-live-fixture/hello.md`.
- Append the line `And from task 2.` below task 1's line, with a final newline. Keep the first line as it is. Change no
  other file.

## Trade-offs

| Option | Pros | Cons | Ops impact |
|---|---|---|---|
| One new file in the feature folder (chosen) | touches no shared file; trivially checked | proves nothing about code changes | none |
| A real backlog item | real work | cost and review time; a halt hides the publishing path under test | longer run |

## Tests

G1 to G4 and G6, as for every task. The acceptance column is checked by reading `hello.md`.

## Rollout / rollback

The mirror is rebuilt from specter on each run; nothing here reaches specter.
