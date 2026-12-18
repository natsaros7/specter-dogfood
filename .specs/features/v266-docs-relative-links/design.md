# v266 Broken relative links in two docs pages — Design

Low risk: docs only, nine link targets in two Markdown files. A light-tier builder can do it.

## Approach ([REQ-V266-01] [REQ-V266-02] [REQ-V266-03])

Rewrite each broken target as the relative path from the linking file's folder to where the file already lives. Change
nothing else on those lines.

| Where | Old target | New target | REQ |
|---|---|---|---|
| `docs/retro/sprint-2/inputs/trial-report.md`, line 3 | `2026-11-29-acme-orchestrator.md` | `../../../evals/2026-11-29-acme-orchestrator.md` | [REQ-V266-01] |
| same line | `2026-11-29-acme-orchestrator-run2.md` | `../../../evals/2026-11-29-acme-orchestrator-run2.md` | [REQ-V266-01] |
| `docs/design/factory-v2/SPECTER_UI_BRIEF.md`, line 323 | `img/board-running-dark.png` | `../../ui/img/board-running-dark.png` | [REQ-V266-02] |
| same line | `img/board-escalated-light.png` | `../../ui/img/board-escalated-light.png` | [REQ-V266-02] |
| line 377 | `img/quest-map-dark.png` | `../../ui/img/quest-map-dark.png` | [REQ-V266-02] |
| same line | `img/quest-map-light.png` | `../../ui/img/quest-map-light.png` | [REQ-V266-02] |
| line 381 | `img/quest-game-dark.png` | `../../ui/img/quest-game-dark.png` | [REQ-V266-02] |
| same line | `img/quest-side-dark.png` | `../../ui/img/quest-side-dark.png` | [REQ-V266-02] |
| same line | `img/quest-m-map.png` | `../../ui/img/quest-m-map.png` | [REQ-V266-02] |

Line numbers are the base tree's; find the line by its old target if they have moved. Paths: `docs/retro/sprint-2/inputs/`
up three folders is `docs/`; `docs/design/factory-v2/` up two is `docs/`.

## Trade-offs

**Considered:**

| Option | Gains | Costs | Ops impact (monitoring, debugging, rollback) | Why not |
|---|---|---|---|---|
| **Rewrite the nine targets (chosen)** | Nine one-token edits; no binaries move; `docs/ui/SPECTER_UI_BRIEF.md` keeps working | The factory-v2 brief depends on `docs/ui/img/` staying where it is | None; revert the commit to undo | — |
| Do nothing | No diff | Nine 404s on GitHub; seven screenshots missing from the brief | None | The card is the request to fix it |
| Copy the images into `docs/design/factory-v2/img/` and the evals next to the report | Original link text untouched | Seven duplicate PNGs and two duplicate evals that drift apart; adds files, against "nothing else changes" | Repo grows; two copies to keep in sync | Duplication, and outside the card's scope |
| Move `docs/ui/img/` to `docs/design/factory-v2/img/` | One home for the images | Breaks `docs/ui/SPECTER_UI_BRIEF.md` (lines 270, 320, 324) and possibly others | A second fix needed | Breaks working links |
| Absolute GitHub URLs | Work from anywhere | Pin a branch; break on forks and offline | URLs rot on a rename | Relative links are the repo's convention |

**Fit:** keeps the docs trustworthy for readers · verdict: nice

**Reversibility and future look:** two-way door; a revert restores the old text. A link checker in G1 would guard this; it
is a follow-up, not this story.

## Decisions

### Q1 How to repair the broken links
The card fixes the scope to these two files and says nothing else changes; the targets already exist elsewhere in `docs/`.
- a: Rewrite the targets to the existing files — nine edits, no files move
- b: Copy the files next to the links — duplicates binaries and evals, adds files outside the card
- recommended: a
- decided: a 2026-12-18 card (the card names the existing locations and limits the change to the two files)

## Tests

There is no link gate in the repo (`kit/scripts/hygiene.py` has no link check), so the builder runs this check from the repo
root and pastes its output in the PR's Evidence. It must print nine `OK` lines and no `MISSING`:

```bash
python3 -I - <<'EOF'
import os, re
for f in ["docs/retro/sprint-2/inputs/trial-report.md", "docs/design/factory-v2/SPECTER_UI_BRIEF.md"]:
    d = os.path.dirname(f)
    for n, line in enumerate(open(f), 1):
        for m in re.finditer(r"\]\(([^)\s]+)\)", line):
            t = m.group(1)
            if re.match(r"[a-z]+:|#", t):
                continue
            p = os.path.normpath(os.path.join(d, t.split("#")[0]))
            print(f, n, t, "OK" if os.path.exists(p) else "MISSING")
EOF
```

Then: `git ls-files` on each of the nine resolved paths lists each one (tracked, not just on disk); `git diff --stat
main...HEAD` lists only the two docs files and this feature's folder; `git diff --word-diff main...HEAD -- docs/` shows only
the nine targets; `sh tests/gates.sh --docker` exits 0.

## Rollout / rollback

Lands with the merge; no flag. Undo with `git revert` of the story commit.

## Spec and doc impact

- No `domains/` file changes; no external docs.
- No CHANGELOG entry (docs-only link repair, no user-facing kit change).

## Tasks

### Task 1
- **Touches:** `docs/retro/sprint-2/inputs/trial-report.md`

### Task 2
- **Touches:** `docs/design/factory-v2/SPECTER_UI_BRIEF.md`
