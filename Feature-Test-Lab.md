# Feature Test Lab

A flat, well-lit scene with **one station per feature**, for testing new work quickly without playing through The Descent.

- **Scene:** `Assets/Scenes/Testing/FeatureTestLab.unity`. Open it and press Play.
- **Rebuild:** **Our Absence → Testing → Build Feature Test Lab** (`Scripts/Editor/Tools/FeatureTestSceneBuilder.cs`). Rebuilding overwrites the scene, so add new stations in the builder, not by hand (see below).
- **Saves are isolated:** the lab plays in a hidden **test slot** (`saves/slot_99`), so testing never touches the real save slots or the start menu's Continue.

## Test panel and hotkeys
Shown in the top-right corner (`Scripts/Testing/FeatureTestHelper.cs`).

| Key | Action |
|---|---|
| **F1** | Show or hide the panel |
| **H** | Heal to full |
| **K** | Kill the player (tests death → loading screen → reload) |
| **G** | Give one of every item (then open the inventory with **I**) |
| **P** | Teleport back to the spawn |
| **M** | Complete the test mission (`test_mission`): the NPC's dialogue changes |
| **O** | Cycle outfits on the player: naked → Peasant → Ranger (a quick look; doesn't change the Equipment menu) |
| **L** | Level up: earns one level's experience and spends it on Vigor → Endurance → Strength → Agility in turn (the panel shows level, attributes, XP and stamina) |
| **F9** | Wipe the test save and reload the lab |

The normal game keys work too: **E** pick up and talk, **I/Esc** menu (including *Save & Quit*), **F5** save, mouse buttons to attack, **middle mouse** to lock on, **U** to sheathe. See [[Controls|Controls]].

## Stations

| Where (from spawn) | Station | What to test |
|---|---|---|
| Ahead left | **Weapons** | Short Sword, Rusty Sword, Dragon Tail Sword and Rusty Curved Dagger as pickups (**E**); equip them in LW1/RW1 (**I**); draw, then keep pressing LMB/RMB for each weapon's combo |
| Ahead | **Training dummies** | Two enemies with their AI off. **1000 HP** for lock-on and hit testing; **40 HP** dies in two sword hits and falls as a ragdoll |
| Ahead right | **Campfire** | Stand in it: 5 damage per second, with the HUD bar updating |
| Left (past the weapons) | **Wardrobe** sign | **G** gives the 9 clothing items; wear them from **I → Equipment** (Helmet, Chestplate, Gauntlets, Leggings, Boots), or press **O**. Details: [[Player Character and Clothing|Player-Character-and-Clothing]] |
| Left | **NPC dialogue** | **E** to talk. Line 2 changes after **M** completes the test mission. |
| Right | **One-way ledge** | Walk up the ramp behind the tower and drop off the 4 m front; you can't climb back |
| Behind | **Door to The Descent** | A `SceneDoor`: saves, then loads The Descent behind the loading screen |
| Far ahead | **Enemy personalities** | One live enemy per personality asset in `Data/AI/Personalities` (6 today). Each fights in its own style. |

## Adding a station for a new feature
1. In `FeatureTestSceneBuilder.cs`, add the station in `BuildStatic()` (no characters) or `BuildCharacters()` (enemies or NPCs), using the helpers `Group`, `Sign`, `Spawn` and `Box`.
2. Put it somewhere free: X between −70 and 70, Z between −70 and 70 (the ground is 160 m × 160 m).
3. If it needs a debug key, add it in `FeatureTestHelper.Update()` and list it in the panel text.
4. Run **Build Feature Test Lab**, test it, commit the builder and the rebuilt scene together.

## Notes
- The lab's player is **Player_Base** (the dressable character). The builder copies the player from Game.unity (Player_Base now). If that is ever the Paladin again, the builder swaps it with **Use Player_Base In Open Scene**.
- Hit a dummy to see the hit effects; run, roll or drop off the one-way ledge to see the dust ([[Combat and Movement Effects|Combat-and-Movement-Effects]]).
- The lab is in the **build settings** (needed for the death reload and the door). Remove it before a release build.
- Live enemies see you from about 10 m; the row is 48 m from the spawn, so they stay idle until you walk up.
- `Aggressive` is missing from `Data/AI/Personalities`. Run **Tools → HTN Enemy AI → Create Personality Presets** and rebuild the lab to add it.
