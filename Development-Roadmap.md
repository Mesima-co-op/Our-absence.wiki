# Development Roadmap

How to get from today's prototype to the world in [[World Map|World-Map]]. Each milestone ends with something playable.

## Where we are (October 2026)

| Area | State |
|---|---|
| Movement, roll, lock-on, sword attacks | ✅ working |
| Enemy AI (HTN planner, personalities) | ✅ working |
| Health, damage, death → reload | ✅ working |
| Inventory and equipment | ✅ working (no stats from armour yet) |
| Save slots, start menu, loading screen | ✅ working |
| World map: The Descent (5 areas) | ✅ terrain, props, enemies |
| Stamina, blocking, parry | ⬜ |
| Bonfires (checkpoints) | ⬜ (campfire-damage prototype on branch `add/campfire-damage`) |
| Bosses, gates, missions, world flags | ⬜ |

## Milestone 1: Core Souls loop
*Playable result: you can fight, rest at a bonfire, die and come back there.*
1. **Stamina:** a `StaminaSystem` on the player; attacks and rolls cost stamina; a HUD bar next to health.
2. **Block and parry:** a hold-to-block input, damage reduction in `HealthSystem.TakeDamage`, stamina drain.
3. **Bonfires:** rest = heal + save + set the respawn point + reset enemies. Death respawns at the last bonfire instead of the scene spawn.
4. **Fix** `AnimationManager.currentAnimation`, which is never updated (so roll speed and dodge checks never work).

## Milestone 2: Progression backbone
*Playable result: one mission opens one gate, and it stays open after loading.*
1. **World flags** saved per slot (`saves/slot_N/world_state.babczyk`).
2. **Gate** component (flag, item or Ember-count conditions) plus a fog-wall prefab.
3. **MissionDefinition** ScriptableObject, mission log, and a **Journal** tab in the in-game menu.
4. `NPCSystem` reads flags and can start or complete missions from dialogue.
5. **Key items** (`KeyItem` category) and the Ember pedestals at the Shrine.

## Milestone 3: First two bosses (vertical slice)
*Playable result: Prologue → Shrine → Wood → Rootmother → Field → Varek, with two Embers placed.*
1. **Boss framework:** arena trigger, fog walls, boss HUD bar, personality swap per phase, defeat flag and drop.
2. **The Hangman** (Gallows Shore, `Game.unity`), the tutorial boss.
3. **The Rootmother** (Withered Wood) and **Captain Varek** (Field of the Fallen).
4. Missions *The Rusted Oath*, *Maren's Cure* and *The Warden's Banner*.
5. NPCs: Aldren, Maren, the Deserter.

## Milestone 4: Branch regions
*Playable result: the full middle of the game.*
1. Region scenes for **the Barrows**, **the Hollow Citadel** and **the Sunken Archive**, entered from doorways in The Descent through `SceneLoader`.
2. Bosses: Willy, the Warden-King, the Cartographer.
3. Missions *The Gravedigger's Count*, *Keys of the Bound* and *The Apprentice's Map*.
4. Bonfire travel between lit bonfires.

## Milestone 5: Endgame
1. **The Pale Spire** with the Blinded Saint (THOR storm).
2. **The Last Hearth**: the Absence fight (mirror of the player's moveset).
3. Three endings, credits, and New Game+ (optional).

## Ongoing / tech debt
- Run `git lfs migrate` once to move the ~186 binaries that were committed before LFS (see [[Known Issues|Known-Issues]]).
- Retire legacy scripts in `Scripts/AI/Legacy`, `Scripts/Player/Legacy` and `AttackSystem` once nothing references them.
- Decide on the render pipeline: the project renders with the **built-in pipeline**, while URP and Crest settings are also installed.
- Audio pass: ambience per region and boss music.

## Branch workflow
Feature branches off `dev` (for example `feature/bonfires`); open a PR into `dev`; `main` only gets stable merges. See [[Contributing|Contributing]].
