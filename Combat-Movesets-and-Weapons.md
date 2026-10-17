# Combat Movesets and Weapons

Each weapon fights in its own style. Repeated presses chain a **combo** whose animations, timing, damage, reach and grip are matched to the weapon.

## Controls
- **LMB** = left hand (LW1), **RMB** = right hand (RW1).
- The first press draws the weapon from the back **and swings** as soon as it is in hand. Keep pressing to chain the next step: a press during a swing is buffered (0.45 s) and plays once the swing's chain point is reached.
- **Moving cancels the recovery** at the end of a combo.
- With no weapon in that hand, the player punches (unarmed moveset).
- Attacks go **where the player faces**: the player is not turned toward enemies. Lock on (middle mouse) to face a target.
- Light attacks barely step forward (punches 5–8 cm, sword cuts 12–20 cm, heavy blows 20–30 cm). The lunge stops 0.75 m from the enemy ahead.

## Movesets (`Assets/Data/Combat/Moveset_*.asset`)
| Moveset | Used by | Combo | Reach / arc |
|---|---|---|---|
| Unarmed | bare hands | Jab, cross (loops) | 0.95 m / 70° |
| Sword | Short Sword (1), Rusty Sword (2) | Sword Regular A, B, C | 1.5 m / 70° |
| Dagger | Rusty Curved Dagger (4) | Fast slash, slash, straight stab (reverse grip) | 1.15 m / 70° |
| Heavy | Dragon Tail Sword (3) | 4-hit heavy combo; the last hit does ×1.8 | 1.85 m / 85° |

Each **step** has:

| Field | Meaning |
|---|---|
| `clip` / `recovery` | The attack animation (right-handed; mirrored for the left hand) and an optional recovery played when the combo ends there |
| `speed` | Playback speed |
| `damage` | Multiplier on the weapon's base damage |
| `hitStart` / `hitEnd` | Part of the clip (0–1) in which the swing can hit. The builder measures it: the hand must be in front of the body and moving fast. |
| `chainFrom` | From this point the next buffered press starts the next step |
| `lunge` | Metres stepped forward during the swing. The lunge stops 0.75 m from the enemy. |
| `mirror` | The clip strikes with the left hand (like the jab). It is mirrored so the blow comes from the hand that attacks; otherwise that hand's layer masks the punch out. Set by the builder. |

Moveset-wide fields:
- `bladeInFist`: how the blade points out of the fist, calibrated so the blade sweeps the space in front of the player.
- `reach` and `arc`: the size of the swing.
- `inputBuffer`: how long a press is remembered.
- `staminaPerAttack`: stamina per attack × the step's damage (unarmed 8, sword 14, dagger 9, heavy 22). Out of stamina, presses do nothing and the combo ends; see [[Stats and Stamina|Stats-and-Stamina]].

To give a new weapon a style, set **Moveset** on its `InventoryItem`.

## How it works
- **Animations:** Quaternius **Universal Animation Library 1 + 2** (CC0, `Assets/ThirdParty/Quaternius/UniversalAnimationLibrary`), the **root-motion** (`_RM`) files. They're imported as humanoid on the player's avatar:
  - root rotation is **based on the body orientation** and left as root motion, which is ignored. The pose is stored relative to where the body faces, so every swing faces where the player faces while the torso still twists through the cut. The library's combos otherwise spin the character between steps (Sword_Regular_A ends facing away);
  - XZ movement is left as root motion too (PlayerCombat does its own small lunge);
  - Y is based on the feet, so crouched attacks stay grounded.
- **`PlayerCombat`** (`Scripts/Combat/PlayerCombat.cs`, on Player_Base):
  - Each hand attacks on its own masked layer (`AttackRight_layer` / `AttackLeft_layer`, left mirrored). The states are `Hit1–4` and `Rec1–4`, with placeholder clips in `animations/CombatSlots` that an `AnimatorOverrideController` swaps per hand when the equipment changes.
  - **Per-step mirror:** the attack states mirror through the `attackMirrorR` / `attackMirrorL` parameters (left hand mirrored, left-handed blows mirrored back).
  - **Draw:** `Combat_layer` uses `Mask_Draw` (arms and head only), so drawing doesn't twist the body. The draw clips are shared with the enemies, who use their root motion, so their import is left alone.
  - **Hit reactions:** a hit of 8+ damage interrupts the combo and plays a hit animation (`HitReact_layer`).
  - **Layer weights:** the overlay layers (attacks, hit reactions, draw) have weight only while they play something. They fade in and out (`Blend In` / `Blend Out`). ⚠️ A humanoid override layer resting in an empty state at full weight **freezes every bone except the hips**, so never leave such a layer at weight 1.
- **Hits:** during a step's hit window, an enemy (tagged `Enemy`) is hit if it is inside the moveset's **reach and arc**, or if the **blade touches it** (trigger contact plus a box swept along the blade between frames). Each enemy is hit at most once per step.
  - Damage = weapon `baseDamage` × item `damageModifier` × step `damage`.
  - Fists do 8 × step damage.

## Weapons
| ID | Item | Type | Base damage | Prefab |
|---|---|---|---|---|
| 3 | Dragon Tail Sword | Heavy weapon | 30 | `Objects/Items/Weapons/GameObjects/DragonTailSword` |
| 4 | Rusty Curved Dagger | Light weapon | 14 | `Objects/Items/Weapons/GameObjects/RustyCurvedDagger` |

The builder straightens each model so the blade runs along +Y with the handle at the origin, adds a `Grip`, a box collider and pickup components, and renders an inventory icon.

## Rebuilding / tuning
- To see and tune every step live, use the [[Animation Test Ground|Animation-Test-Ground]].
- Tune values by hand in the moveset assets. They take effect in Play mode at the next equip.
- **Our Absence → Combat → Build Weapons And Movesets** (`Editor/Tools/WeaponsAndMovesetsBuilder.cs`) rebuilds everything: clip import settings, measured hit windows, blade calibration, the animator layers, the weapon prefabs, items and icons, and PlayerCombat on Player_Base. It **overwrites** the moveset assets.

## Known limits
- The Dragon Tail Sword has no texture (retinted material) and both new models are high-poly (115k and 61k vertices).
- Test it in the [[Feature Test Lab|Feature-Test-Lab]] weapon rack.
