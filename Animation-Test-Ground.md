# Animation Test Ground

`Assets/Scenes/Testing/AnimationTestGround.unity` plays **every player animation side by side, looping**, so you can spot problems and tune the combat animations live.

Build or rebuild it with **Our Absence → Testing → Build Animation Test Ground** (`Editor/Tools/AnimationTestGroundBuilder.cs`). Re-run it after adding clips or movesets.

## What's in it
- **One row per weapon moveset** (Unarmed, Sword, Dagger, Heavy): each combo step, then its recovery. Each copy holds the weapon whose item uses that moveset.
- **Then every other clip** in `PlayerAnimator`: locomotion, rolls, dodges, draws and hit reactions.
- Every copy is Player_Base stripped down to animation only (no scripts, colliders or `Player` tag). Clips play exactly as imported for the game: root motion is ignored, and left-handed blows are mirrored like in combat.
- **Green bar** on the ground: where the player faces. If a swing turns the body away from it, the attack won't land where you aim.
- **Red bar**: the moveset's reach.
- **Label**: step, clip and time. It turns **red with "HIT"** inside the step's hit window. Moveset copies also step forward by the step's lunge.

## Controls (press Play)
| Key | Action |
|---|---|
| Space | Pause / play |
| `,` `.` | Step one frame back / forward (while paused) |
| `-` `=` | Slower / faster (×0.05 to ×2) |
| R | Restart all clips in sync |
| Tab / Shift+Tab | Focus the next / previous clip (close-up camera and timeline) |
| O | Back to the overview |
| M | Left hand (mirrored, as LMB plays it) on / off |
| Hold RMB + mouse, WASD, Q/E, Shift | Fly the camera |
| F1 | Hide / show the help |

The focused clip's **timeline** at the bottom shows:
- the hit window (red);
- the chain point (yellow), where the next press can start the next step;
- the playhead.

## Tuning live
The moveset rows read `Data/Combat/Moveset_*.asset` **live**. Select a moveset in the Project window during Play and edit it in the Inspector; the change shows at once:
- `speed`, `hitStart` / `hitEnd`, `chainFrom` (timeline), `lunge`, `mirror`;
- `bladeInFist` (the weapon re-aligns in the hand) and `reach` (the red bar moves).

ScriptableObject edits made in Play mode are **kept** after you stop. Note that re-running **Build Weapons And Movesets** overwrites them; see [[Combat Movesets and Weapons|Combat-Movesets-and-Weapons]].

## Files
- `Scripts/Testing/ClipPreviewer.cs`: plays one clip or moveset step on a copy.
- `Scripts/Testing/AnimationTestGround.cs`: shared clock, camera, keys and timeline (on the camera).
- `Scenes/Testing/AnimationTestGround/`: the preview controller (one mirrorable state), its placeholder clip and the bar materials.
