# Controls

Defined in `Assets/Settings/Input/Player/PlayerInputs.inputactions` (Unity Input System, action map **Player**).

| Action | Keyboard / Mouse | Gamepad | Input action |
|---|---|---|---|
| Move | W A S D / arrow keys | Left stick | `Move` |
| Look / camera | Mouse | Right stick | `Look` |
| Run | Hold **Space** | none | `Run` |
| Roll / dodge | Press **Space** (standing still = backstep) | none | `Roll` |
| Attack (left weapon) | Left mouse button | Right trigger | `Fire` |
| Attack (right weapon) | Right mouse button | none | `SecFire` |
| Lock on / off | Middle mouse button | none | `LockOn` |
| Interact / pick up | **E** | none | `Interact` |
| Sheathe weapons | **U** | none | `UndrawWeapon` |
| Inventory / menu | **I** or **Esc** | none | hard-coded in `Player_controller` |
| Quick save | **F5** | none | hard-coded in `SavePlayerData` |

With a weapon equipped, the first attack press **draws** it; the following presses attack.

## Notes
- Several gameplay actions have no gamepad binding yet. Adding them in the `.inputactions` asset is enough; the code reads actions by name.
- `Run` and `Roll` share Space: tap to roll, hold to run.
- Start menu: mouse, arrow keys or gamepad navigation; **Esc** closes panels.
