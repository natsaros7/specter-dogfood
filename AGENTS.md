# specter: instructions for AI agents

You are inside **specter**, a spec-first workflow that any coding agent can follow.

## Whatever the user's first message is ("go", "hi", "what is this?"), follow [`GO.md`](GO.md).

Exception: "pick up and continue", "resume" or "continue" in this repo means work on specter itself. Read the pinned
GitHub plan issue (`gh issue list --state open`; its body is the current state and order) and the Working rules in
[`docs/retro/ledger.md`](docs/retro/ledger.md), then run the plan's next item. Skip GO.

It walks them through it: look at their project → propose → install on their yes → setup interview → done.
If they only want to understand the kit first, summarise `README.md` and `PHILOSOPHY.md` in under 10 lines, then
offer GO.

## Map of this repo

| Path | What |
|---|---|
| `GO.md` | The one-conversation flow: assess, install, set up |
| `README.md` / `PHILOSOPHY.md` | Human guide / the why |
| `install.sh` | One-command install, upgrade and uninstall (used by GO) |
| `kit/` | What gets copied into `<project>/.specs/kit/`: rules, playbooks, templates, scripts, docs |
| `kit/adapters/` | Thin per-agent extras (Claude skill and agents, Cursor rule) |
| `orchestrator/` | specter-run, slice 1 (not installed into projects): the task loop, its fakes and `selftest.sh` (G6); see its README |
| `examples/acme-shop/` | A worked example: a Java 21 / Spring Boot 4 shop and its full `.specs/` tree |
| `examples/cite-demo/` | A tiny fixture whose citations fail on purpose (README demo) |
| `tests/selftest.sh` | Lints the examples and dry-runs the installer |
| `tests/gates.sh` | Runs G1 to G4 and G6, `--docker` inside a container (use it where scanners slow the host), `--only G3` for one |
| `tests/acme-build.sh` | Optional G5: builds acme-shop with JDK 21 (`--docker`: Maven in a container) |
| `tests/live/` | Sandbox kit for the live GitHub recipes (`github/sandbox.sh`); run by hand, not by a gate |
| `.specs/` | Specter's own development specs, written with specter |

## Working on specter itself

Only when the user asks to change specter (not to install it). Spec non-trivial changes in `.specs/features/` first.
A change is mergeable only if every gate exits 0. Run them from the repo root; they are non-interactive and G1 to G4 and G6 need no
network or JDK, and the selftest works in a `mktemp` dir and leaves the tree untouched.

Normal way to run them: `sh tests/gates.sh --docker` (host security scanners make a bare run slow). Once per clone, enable the
pre-push hook that runs them: `git config core.hooksPath .githooks`. The hook unsets `SELFTEST_ONLY` and refuses a dirty tree; `SPECTER_SKIP_GATES=1` or `git push --no-verify` skips it.
The hook also exits 0 without gating when `python3 kit/scripts/gates.py --specs .specs --head <sha> --base <ref>` already passed HEAD's tree in full: every row of `.specs/steering/spec-rules.md` green and the tree unchanged, no `--file`, none of the `gates_partial_env` variables set, the same Gates table at HEAD, and a base that is an ancestor of HEAD (marker under `<git common dir>/specter/green/`). That run's G3 lane is Python 3.8.
A set `SELFTEST_ONLY` makes `gates.sh` print `G3 PARTIAL` and exit 1.

| # | Gate | Command |
|---|---|---|
| G1 | Shell syntax of every shell file, and `hygiene.py` | `sh tests/gates.sh --only G1` |
| G2 | Example specs lint and citations | `sh tests/gates.sh --only G2` |
| G3 | Selftest (installer idempotency, hook, citations, drift, report, uninstall) | `sh tests/gates.sh --only G3` |
| G4 | Specter's own specs, README, these rows, and the org check (`tests/org_check.py`: roster, cards, playbook owners, retired names, runner tiers, specter-only paths marked "not installed") | `sh tests/gates.sh --only G4` |
| G5 | Example build (optional; the one exception: `gates.sh` does not run it, so it keeps its own command; Maven runs in a container, never on the host; needs Docker and, on the first run, network, then offline; must run, not skip, when the diff touches `examples/acme-shop/` outside `.specs/`) | `sh tests/acme-build.sh --docker` |
| G6 | Orchestrator selftest | `sh tests/gates.sh --only G6` |

A release also refreshes `docs/overview/`: the deck, the roadmap, and any screenshot whose output changed.

Don't invent features of the kit. If these files don't answer something, say so.

<!-- specter:begin -->
## Spec-first workflow (specter)

This project keeps its specs in `.specs/`. Read `.specs/README.md` first. It is the router: open only the one file it points to.
If `.specs/steering/autonomy.md` has a Knowledge table, also read its `start` rows, and open the others on their trigger. When the user corrects you, add one dated line to the Memory row's file before the session ends. No autonomy.md: nothing changes.

**Before you change code**
- If `.specs/steering/project-profile.md` is missing or still lists `status: setup-incomplete`, the spec system is not set up yet. Offer to run `.specs/kit/playbooks/setup.md`, and do nothing else spec-related until the user answers.
- Adopted systems (`adopted:` in the profile): the project's `.specs/steering/spec-rules.md` wins where it differs from the kit.
- Use the size threshold in `.specs/steering/spec-rules.md` §1. A non-trivial change (multi-file, any contract/schema/boundary change, or over the LOC threshold) needs a feature spec **before** code: follow `.specs/kit/playbooks/new-feature.md`.
- Never assume an API, config key or feature exists. Verify it in code and cite `path:line`.
- If `.specs/steering/decisions.md` exists, don't reopen a settled decision. To change one, propose a new dated row that supersedes it.

**While you change code**
- Work one task from `tasks.md` at a time (`.specs/kit/playbooks/next-task.md`). Tick a task only when its code and tests are in and the project's gate is green.
- Do not make design decisions the spec left open. Stop and ask, or record an open question.

**Before you call it done**
- The spec ships in the same commit as the code: follow `.specs/kit/playbooks/sync.md`.
- If a spec statement becomes false and you can't fix it now, add a dated row to the Drift Register (`.specs/system/data-flows.md`). Don't leave the spec silently wrong.
- When the last task lands, close the feature out (`Status: Done <date> (<branch, commit or PR>)`, per `sync.md`) before reporting it finished.
- Run `python3 .specs/kit/scripts/spec_lint.py`. It must exit 0.
- State the change's deploy impact (`Deploy impact: none` or `<job or env>: <what changes>`). If it is not `none`, say the people who run CI/CD must hear before the merge.

**Asking the user**
Ask in chat and wait for the answer. Ask at most 5 questions per round. For each question, say what the answer changes and give your best guess as the default. Record each answer in `.specs/steering/project-profile.md` so nobody asks it again.
<!-- specter:end -->
