# Pass list: task 8, fixture builders `pr_text` and `profile` (Move, tests)

Every check traces to [REQ-V110-11] (moves change no observable behaviour) unless another REQ is named.

1. `tests/lib.sh` defines two shell functions named `pr_text` and `profile` (design, Module map › Selftests: "`tests/lib.sh`: … `pr_text` and `profile` (task 8)"). Neither is defined in any `tests/sections/*.sh` file.
2. The diff removes eight inline PR-text fixture writers (heredoc or `printf`/`echo` blocks that write a PR body file) from `tests/sections/*.sh`, and each one is replaced by a call to `pr_text`. No inline PR-text writer of that kind is left in `tests/sections/*.sh`.
3. The diff removes six inline profile fixture writers from `tests/sections/*.sh`, and each one is replaced by a call to `profile`. No inline profile writer of that kind is left in `tests/sections/*.sh`.
4. For each of the fourteen replaced writers, the bytes `pr_text`/`profile` write with the call's arguments equal the bytes the removed block wrote, to the same path. That covers the same lines in the same order, the same trailing newline and the same handling of `$`, backticks and quotes (quoted vs unquoted heredoc). This can be read from the diff by comparing the removed block with the function body and the call's arguments.
5. Every one-letter shell function that was defined more than once across `tests/lib.sh` and `tests/sections/*.sh` is renamed. After the change, no one-letter function name is defined more than once in those files.
6. Each renamed helper's new name is not one letter long. It does not collide with any other function defined in `tests/lib.sh` or `tests/sections/*.sh`, or with `pr_text`, `profile`, `gitq`, `sect` or `fail`.
7. Every call site of a renamed helper calls the new name whose body is byte-identical to the definition that was in effect at that point in the old run order. A section that used a later redefinition still gets that body, and one that used an earlier one still gets the earlier body. No call to an old one-letter name is left without a definition.
8. Apart from the fixture-writer replacements (checks 2 and 3) and the helper renames (checks 5 to 7), no line of any section body changes. No assertion, `fail` call, expected string, grep pattern, command under test or exit-code check is added, removed or altered. The number of `fail` calls in each section is the same before and after.
9. No new call site uses the `NAME=value… func` shape with `pr_text`, `profile` or a renamed helper ([REQ-V110-14]). Inputs reach them as arguments, or through `( export NAME=value; func )` where an environment value is needed.
10. `tests/selftest.sh`, `tests/sections.order`, the `DEPS` list and the `SELFTEST_ONLY` handling are unchanged in the diff. No section file is added, removed or renamed, and no section moves between files. The order check passes, so the section-id list in run order and its sorted form are the same as before.
11. The diff touches only `tests/lib.sh` and `tests/sections/*.sh` (task 8's Touches), with two possible exceptions:
    - the task-8 checkbox in `.specs/features/v110-quality/tasks.md`;
    - if G1's hygiene ratchet requires it, lowering in `.specs/spec-kit.json` the pins of files this diff shrinks. Pins may only go down ([REQ-V110-13]).

    No file under `kit/`, `orchestrator/`, `examples/`, `tests/gates.sh` or `tests/prop.py` changes, and nothing else in `.specs/` changes.
12. G3 (`sh tests/gates.sh --only G3`) is green at the reviewed head. That includes every selftest section, the `tests/sections.order` check and the property tests with the seed printed. G1 is green at the same head, so hygiene's size budgets and its `VAR=x func` lint pass on `tests/lib.sh` and the edited section files ([REQ-V110-13], [REQ-V110-14]).
