# Pass list — v266 Task 2: Fix the factory-v2 brief's image links

Scope: `docs/design/factory-v2/SPECTER_UI_BRIEF.md` only ([REQ-V266-02] [REQ-V266-03]).

1. **Diff scope.** The task's diff changes `docs/design/factory-v2/SPECTER_UI_BRIEF.md` and, at most, files under
   `.specs/features/v266-docs-relative-links/` (for example the task checkbox in `tasks.md`). It adds, deletes, renames or
   modifies no other path. In particular there is nothing under `docs/ui/`, no `*.png` and no code, kit or test file.
   — [REQ-V266-03]
2. **Line 323 holds both board images.** The line that held `img/board-running-dark.png` and `img/board-escalated-light.png`
   (line 323 at the base) now holds `](../../ui/img/board-running-dark.png)` and `](../../ui/img/board-escalated-light.png)`.
   — [REQ-V266-02]
3. **Line 377 holds both map images.** The line that held `img/quest-map-dark.png` and `img/quest-map-light.png` (line 377
   at the base) now holds `](../../ui/img/quest-map-dark.png)` and `](../../ui/img/quest-map-light.png)`. — [REQ-V266-02]
4. **Line 381 holds the other three images.** The line that held `img/quest-game-dark.png`, `img/quest-side-dark.png` and
   `img/quest-m-map.png` (line 381 at the base) now holds `](../../ui/img/quest-game-dark.png)`,
   `](../../ui/img/quest-side-dark.png)` and `](../../ui/img/quest-m-map.png)`. — [REQ-V266-02]
5. **No old target is left.** At the head, the file has no link target that starts with `img/`: no `](img/` anywhere in it.
   — [REQ-V266-02]
6. **Only the targets change.** The diff changes exactly the three lines above: no lines are added or removed and no other
   line changes. On each changed line, the text with the seven targets taken out is byte-identical to the base. That
   covers the alt text inside `![...]`, the table pipes and cell order, the spacing and any surrounding prose.
   — [REQ-V266-02] [REQ-V266-03]
7. **Each target is the exact name.** Each new target is `../../ui/img/` followed by the same `<name>.png` as its old
   target, in the same position on the line. No image is swapped, dropped or duplicated, and there is no `./`, absolute
   path, URL or `#fragment`. — [REQ-V266-02]
8. **The targets exist and stay put.** All seven files `docs/ui/img/{board-running-dark,board-escalated-light,quest-map-dark,quest-map-light,quest-game-dark,quest-side-dark,quest-m-map}.png`
   are tracked at the base, and the diff does not delete, rename or modify any of them. With the file's folder
   `docs/design/factory-v2/`, each new target resolves to one of those files. — [REQ-V266-02] [REQ-V266-03]
9. **Other links are untouched.** No other link in the file changes, including `scheme:` and `#anchor` links.
   `docs/ui/SPECTER_UI_BRIEF.md` is not in the diff, so its `img/<name>.png` links at its lines 270, 320 and 324 still
   resolve. — [REQ-V266-03]
10. **Gates.** The Organizer's gates line for the head shows rc 0 (`sh tests/gates.sh --docker` / `gates.py` green).
    — [REQ-V266-03]
