# Save System

Code: `Assets/Scripts/Saving/`.

## Save slots
There are **3 slots**. Each slot is a folder:

```
<persistentDataPath>/saves/slot_0/   (shown as "Slot 1")
    meta.json                  scene, last saved (UTC), play time: what the start menu shows
    player_state.babczyk       inventory (+ equipped slots) and the player's position
    scene_<SceneName>.babczyk  which pickable items are still in that scene, and where
```
On Windows, `persistentDataPath` is `%USERPROFILE%\AppData\LocalLow\DefaultCompany\unity files OUR ABSENCE`.

- The active slot is chosen in the start menu (`SaveSlots.BeginSession`). Pressing Play directly in a gameplay scene uses **slot 1**.
- The [[Feature Test Lab|Feature-Test-Lab]] uses a hidden **test slot** (`slot_99`, `SaveSlots.TestSlot`) that the start menu never lists, so testing can't overwrite real progress.
- Saves from before slots existed (files directly in `persistentDataPath`) are **moved into slot 1 automatically** on first launch.

## When the game saves
All of these call `GameSave.SaveGame()`, which saves the player, the scene's items and the slot's `meta.json` together:

| Trigger | Where |
|---|---|
| Autosave every 5 minutes | `SavePlayerData.autoSaveInterval` |
| **F5** | `SavePlayerData` |
| **Save & Quit** in the in-game menu | `MainMenuController` |
| Quitting the game | `SavePlayerData.OnApplicationQuit` |

The game does **not** save while the player is dead, or before the save has been fully restored (otherwise an empty inventory could overwrite a real one).

## What is restored on load
1. **Position:** only if the save was made in the same scene (`player_state.scene`); otherwise the player starts at the scene's spawn.
2. **Inventory and equipment:** after all scripts have started (one frame later). That ordering matters: restoring earlier got wiped by the inventory UI's own setup.
3. **Stats:** attributes and experience (`stats`); older saves keep the defaults. See [[Stats and Stamina|Stats-and-Stamina]].
4. **Pickable items:** the saved list replaces the items placed in the scene, so picked-up items stay gone and dropped items reappear where they were left.

## Safety
- Files are written to `*.tmp` first and then swapped in, so a crash mid-save can't corrupt a slot.
- Loading a missing or broken file returns nothing (new game) rather than crashing.

## API cheat sheet
```csharp
GameSave.SaveGame();                          // save everything now (current slot)
SaveSlots.CreateNew(slot, "TheDescent");      // wipe a slot and start a new game in it
SaveSlots.BeginSession(slot);                 // make a slot active (before loading its scene)
SaveSlots.MostRecentSlot();                   // -1 if no saves
SaveSlots.GetMeta(slot);                      // scene, savedAtUtc, playTimeSeconds
SaveSlots.Delete(slot);
SaveAndLoad.Save(path, data) / Load<T>(path); // JSON (Newtonsoft), atomic write
```

## Requirements for a scene to be saveable
- The Player has `SavePlayerData` with **Use Save And Load System** ticked and `mainMenuController` assigned.
- **GlobalVars** has the `SceneManager` component (pickable-item state).
- Items are registered in Addressables (see [[Inventory and Equipment|Inventory-and-Equipment]]).

## Planned
World flags (bosses, missions, gates) saved per slot: see [[Missions and Progression|Missions-and-Progression]].
