# v201 Live fixture for integration-branch publishing — Requirements

Status: In progress
Tracker: specter#468 (v200 task 8). Branch `orch/v201-live-fixture/integration`. Size S: two one-line tasks, the second
after the first, run by specter-run on the dogfood mirror only. This feature exists in the sandbox, never in specter.

## Why

v200 (specter#368) sends every task PR to the story's integration branch and merges it there at the bar. Its live proof
needs a dependant task that becomes ready only from its prerequisite's merged tick, so this fixture has two tasks and the
second names `after: 1`.

## User story

As specter's maintainer, I want two tiny dependent tasks on the mirror, so that one live run shows a task PR merged into
the integration branch and its dependant made ready by that merge.

## Requirements

| ID | Requirement | Acceptance |
|---|---|---|
| [REQ-V201-01] | `.specs/features/v201-live-fixture/hello.md` SHALL exist and hold exactly the line `Hello from task 1.` | The file's content is that one line; G4 green. |
| [REQ-V201-02] | `hello.md` SHALL hold a second line `And from task 2.` below the first, with the first unchanged. | The file's content is the two lines in that order; G4 green. |

## Out of scope

- Any other file. Neither task changes code, docs or another spec.

## Open decisions

- None.
