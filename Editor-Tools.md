# Editor Tools

Custom menus in the Unity editor.

## Our Absence
| Menu | Script | What it does |
|---|---|---|
| **World → Generate The Descent** | `Editor/World/TheDescentGenerator.cs` | Rebuilds `TheDescent.unity` (terrain, trees, grass, landmarks, lighting), then populates it. **Overwrites the scene.** |
| **World → Populate The Descent (player, UI, enemies)** | `Editor/World/TheDescentPopulator.cs` | Re-copies the player and UI from `Game.unity`, rebakes the encounter NavMeshes and re-places the enemies |
| **UI → Build Start Menu Scene** | `Editor/Tools/StartMenuSceneBuilder.cs` | Rebuilds `Scenes/Menus/StartMenu.unity` and the overlay panel settings, and puts StartMenu first in the build |
| **Testing → Build Animation Test Ground** | `Editor/Tools/AnimationTestGroundBuilder.cs` | Rebuilds `Scenes/Testing/AnimationTestGround.unity`: every player animation looping side by side, with moveset rows tunable live; see [[Animation Test Ground|Animation-Test-Ground]] |
| **Testing → Build Feature Test Lab** | `Editor/Tools/FeatureTestSceneBuilder.cs` | Rebuilds `Scenes/Testing/FeatureTestLab.unity`; see [[Feature Test Lab|Feature-Test-Lab]] |
| **Player → Set Up Stats And Stamina** | `Editor/Tools/StatsSetupTool.cs` | Adds `CharacterStats` and `StaminaSystem` to Player_Base and sets each moveset's stamina cost (only that field). Safe to re-run; see [[Stats and Stamina|Stats-and-Stamina]] |
| **Characters → Build Player Base Character** | `Editor/Tools/PlayerCharacterBuilder.cs` | Rebuilds `Player_Base.prefab`, the Quaternius materials and the clothing items, then calibrates; see [[Player Character and Clothing|Player-Character-and-Clothing]] |
| **Combat → Set Up Weapons And Attacks** | `Editor/Tools/CombatSetupTool.cs` | Grip points on every weapon prefab, back sockets and grounded feet on Player_Base, masked one-hand attack layers and normal armed movement in PlayerAnimator, then recalibrates. Safe to re-run |
| **Combat → Build Weapons And Movesets** | `Editor/Tools/WeaponsAndMovesetsBuilder.cs` | Imports the Quaternius combat clips, measures hit windows, calibrates blade grips, writes `Data/Combat/Moveset_*`, rebuilds the per-hand combo layers, builds the Dragon Tail Sword and Rusty Curved Dagger (prefabs, items, icons) and adds PlayerCombat to Player_Base. Overwrites the movesets. See [[Combat Movesets and Weapons|Combat-Movesets-and-Weapons]] |
| **Effects → Build Combat And Movement FX** | `Editor/Tools/EffectsBuilder.cs` | Regenerates the hit, blood, swoosh and dust effects and `Resources/FX/FXLibrary`, and adds `MovementFX` to Player_Base and Enemy.prefab; see [[Combat and Movement Effects|Combat-and-Movement-Effects]] |
| **Characters → Use Player_Base In Open Scene** | `Editor/Tools/PlayerSwapTool.cs` | Replaces the scene's Player with Player_Base and re-points everything that referenced it |
| **Animation → Calibrate Player Locomotion** | `Editor/Tools/PlayerLocomotionCalibrator.cs` | Measures the walk/run clips on each player prefab and sets `LocomotionSync` and the move speeds |
| **Items → Register All Items For Saving (Addressables)** | `Editor/Tools/ItemAddressablesSync.cs` | Adds every `InventoryItem` to the `InventoryItems` Addressables label. Run it after creating items. |

## Other
| Menu | Script | What it does |
|---|---|---|
| **Tools → Items → Check for Duplicate IDs** | `Inventory/ItemsManager.cs` | Lists items that share an ItemID |
| **Tools → HTN Enemy AI → Create Personality Presets** | `AI/HTN/PersonalityPresetGenerator.cs` | Creates the 6 preset personalities in `Data/AI/Personalities/` |
| **Create → HTN Enemy AI → Personality** | `AI/HTN/EnemyPersonality.cs` | New personality asset |
| **Create → Item → create new Item** | `Inventory/InventoryItem.cs` | New item definition |
| **Create → Item → Outfit Piece** | `Player/Outfit/OutfitPiece.cs` | New wearable clothing piece |
| Missing components finder | `Editor/Tools/MissingComponentsFinder.cs` | Finds GameObjects with missing scripts |
| Game view extensions | `Editor/Tools/GameViewExtensions.cs` | Game view helpers |

## Driving the editor from Claude
The project includes **MCP for Unity**, so Claude can open scenes, run these menus, enter Play mode, read the console and take screenshots. See [[Claude and the Unity MCP|Claude-Unity-MCP]].
