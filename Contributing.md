# Contributing

## Branches
| Branch | Purpose |
|---|---|
| `main` | Stable. Only merges from `dev`. |
| `dev` | Integration branch. Every feature merges here through a PR. |
| `feature/<name>` | New features (for example `feature/bonfires`) |
| `fix/<name>`, `chore/<name>` | Bug fixes, cleanup |

Branches open as of October 2026, stacked in this order; merge them in this order:
1. `feature/world-map`: The Descent map, player and enemies in it
2. `feature/start-menu-saves`: start menu, loading screen, save slots (built on 1)
3. `chore/organize-project`: folder reorganization and the wiki (built on 2)

> The reorganization moved many folders. **Merge or rebase open branches soon after it lands.** Git usually follows renamed files, but new files added to old folder paths in other branches will need to be moved by hand after merging.

## Unity rules
- **Always commit `.meta` files** together with their assets.
- **Move or rename assets inside Unity**, never in Explorer, or references break.
- **Scenes are hard to merge.** Coordinate who edits which scene. Prefer prefabs, and additive scenes for new regions.
- `TheDescent.unity` is **generated**: change the generator or populator instead of hand-editing it.
- Don't commit `Library/`, `Temp/`, `Logs/`, `obj/`, or `Assets/Screenshots/` (MCP screenshots).

## Git LFS
- Run `git lfs install` once. `.fbx`, `.png`, `.psd`, `.wav` and `.mp4` go to LFS automatically (`.gitattributes`).
- Don't commit the old non-LFS binaries that show as modified (see [[Known Issues|Known-Issues]]).

## Commits and PRs
- Small, focused commits with a clear message (what changed and why).
- Before a PR: the project compiles with no errors, the scenes you touched open without missing scripts, and you've played through your change.
- Update this wiki when you add or change a feature.
