# Known Issues

## Repository
- **About 186 binaries committed before Git LFS** (in `Objects/environment/CrackedTree`, `Objects/environment/HDRP_Oak_Tree`, `Scenes/SampleScene*`). Git LFS reports *"should have been a pointer, but wasn't"*, and they can show up as modified with no real change. **Don't commit them** (that would upload about 323 MB to LFS). The proper fix is a one-time `git lfs migrate import` across history, which rewrites history and needs a force-push, so the team has to decide on it together. They are also why those folders weren't moved into `ThirdParty/`.
- Some asset-pack **materials get re-saved by Unity** when loaded (format upgrade only, for example `Statue_01.mat`, `MoosRock_02.mat`). Either commit the upgrade once in its own commit, or discard it.
- Two prefabs in the third-party packs have **missing scripts** (pre-existing).

## Gameplay
- **Respawn** happens at the last save position (or the scene's spawn), not at a bonfire. Bonfires are planned ([[Development Roadmap|Development-Roadmap]]).
- `AnimationManager.currentAnimation` is never updated, so the roll speed change and the "is dodging" checks never trigger.
- No stamina, blocking or parrying yet.
- Armour and potions have no effect yet.
- NPC mission completion isn't saved ([[NPC Dialogue|NPC-Dialogue]]).
- Several actions have no gamepad binding ([[Controls|Controls]]).

## Editor and tech
- The console warns *"Cannot find matching control scheme for Player / CameraTaerget"*. Two `PlayerInput` components pair with the same devices; it's harmless but noisy.
- The project renders with the **built-in pipeline** although URP and Crest URP settings are installed. Decide on one before content production ramps up.
- **Generate The Descent overwrites the scene.** Keep hand-made content elsewhere ([[World Generator|World-Generator]]).
- The `Aggressive` enemy personality asset is missing from `Data/AI/Personalities` (6 of the 7 listed presets exist). Recreate it with **Tools → HTN Enemy AI → Create Personality Presets**.
- `Dry_Tree_02` to `Dry_Tree_06` in the BIG pack have missing textures (they render white); the generator skips them.
