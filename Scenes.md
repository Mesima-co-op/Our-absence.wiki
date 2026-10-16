# Scenes

| Scene | In build | What it is |
|---|---|---|
| `Scenes/Menus/StartMenu.unity` | ✅ index 0 | Title screen. Built by **Our Absence → UI → Build Start Menu Scene**. |
| `Scenes/Game.unity` | ✅ index 1 | Original test map: ocean (Crest), shore, graves, gallows, campfires, NPC, one patrolling enemy. Planned to become the prologue *Gallows Shore*. |
| `Scenes/World/TheDescent.unity` | ✅ index 3 | Main world map; see [[World Generator|World-Generator]]. Generated, then populated with the player, HUD and enemies. |
| `Scenes/Testing/FeatureTestLab.unity` | ✅ (dev only) | [[Feature Test Lab|Feature-Test-Lab]]: one station per feature, debug hotkeys, isolated test save slot. |
| `Scenes/SampleScene.unity` | ❌ | Unity sample, kept for reference. |
| `Scenes/Sandbox/TestTerrain.unity`, `Testing.unity` | ❌ | Experiments. |

## What every gameplay scene needs
`TheDescentPopulator` copies these from `Game.unity`; a new region scene needs the same set.

| Object | Purpose |
|---|---|
| **Player** | Player_Base prefab (the dressable character, see [[Player Character and Clothing|Player-Character-and-Clothing]]) with `Player_controller`, `HealthSystem`, `SavePlayerData`, `EnemyLockOn`, `DrawAndUndrawWeapons`, `PlayerInput` |
| **Main Camera** + **CameraTaerget** | Cinemachine camera rig and `CameraFollow` |
| **EnemyTarget_Locator** | Lock-on helper |
| **GlobalVars** | `ObjectsState` (menu open or closed; found by name) + `SceneManager` (pickable-item saves) |
| **MainMenu** | In-game menu UI (inventory, equipment, Save & Quit) |
| **GameUI** | HUD (health bar; mirrors the player's `HealthSystem`) |
| **EventSystem** | UI input |

Names matter: code looks up `Player`, `GlobalVars` and `MainMenu` by name.
