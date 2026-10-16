# Start Menu and Loading Screen

## Start menu
Scene `Assets/Scenes/Menus/StartMenu.unity` (first in the build). Controller: `Scripts/UI/StartMenuController.cs`. Layout: `Resources/UI/StartMenu.uxml`; style: `Resources/UI/OurAbsenceUI.uss`.

| Button | What it does |
|---|---|
| **Continue** | Loads the most recently saved slot into the scene it was saved in. Shows that area and its play time. Disabled when there are no saves. |
| **New Game** | First time: starts straight away in slot 1. Otherwise opens the slot picker; picking a used slot asks for confirmation before overwriting it. New games start in the scene set in **New Game Scene** on the controller (default `TheDescent`). |
| **Load Game** | Slot list with area, play time and last-saved date. Click to load; **Delete** removes a slot (with confirmation). |
| **Quit** | Quits (or stops Play mode in the editor). |

- **Esc** closes the confirmation box and the slot panel.
- The look reuses the game's own UI art: the `background_menu_AI_001` backdrop, frame and rust-fill buttons, and the WashingtonText blackletter font.
- Rebuild the scene any time with **Our Absence → UI → Build Start Menu Scene**. It also creates the overlay panel settings and puts StartMenu first in the build.

## Loading screen
`Scripts/World/SceneLoader.cs`. Use it for **every** scene change:

```csharp
SceneLoader.Load("TheDescent");                 // or SceneLoader.StartMenuScene
```

What it does:
1. Fades in over everything (a separate UI panel, sorting order 1000, in `Resources/UI/OverlayPanelSettings.asset`).
2. Shows a random **lore line**, the **area name** and a **progress bar**, with an ember pulsing in the dark.
3. Loads the scene asynchronously.
4. Waits until the save data (item definitions, inventory) is restored, up to 6 s.
5. Stays up at least 1.6 s (enough to read the line), then fades out.

- Area names come from `SceneLoader.DisplayName(scene)`. Add new regions there (`"TheDescent" → "The Descent"`).
- Lore lines are in `SceneLoader.LoreLines`.
- Used by: New Game, Continue, Load, **Save & Quit**, and the reload after the player dies.
- **Scene doors:** put a `SceneDoor` (`Scripts/World/SceneDoor.cs`) on a trigger collider and type the target scene name. When the player walks in, the game saves and the scene loads behind the loading screen. Use it for region entrances.
- A scene must be in the **build settings** to be loaded; otherwise `SceneLoader` logs an error and does nothing.
