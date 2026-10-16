# Combat and Movement Effects

Hits produce sparks, blood, a few freeze frames and a camera kick. Running, rolling and landing kick up dust. Nothing has to be set up in a scene: the effects load themselves from `Resources/FX/FXLibrary`.

## What you see
| When | Effect |
|---|---|
| Your weapon hits an enemy | Sparks, embers, a flash and an orange light at the blade; a dark blood spray along the blow; **hit stop** (time almost freezes for 0.055 s); a small camera kick |
| An enemy's weapon hits you | The same, with a longer freeze (0.09 s) and a stronger camera kick |
| Swinging a held weapon | A fading **swoosh** along the blade while the attack animation plays |
| A character dies | A burst of dust where it falls |
| Walking or running | A dust puff under each foot as it lands, bigger the faster you go (from 1.2 m/s) |
| Starting a roll or dodge | A burst of dust kicked back |
| Landing from a fall (0.3 s or more in the air) | A ring of dust and a camera bump, scaled by the fall speed |

Sparks and the flash run on unscaled time, so they burst out during the hit stop.

## How it works
| Script | Role |
|---|---|
| `Scripts/Effects/CombatFeedback.cs` | `CombatFeedback.Hit(point, direction, victimIsPlayer)` plays sparks + blood + hit stop + camera kick. Called by `WeaponDamageSystem` (player weapons) and `WeaponHitbox` (enemy weapons). `CombatFeedback.Death(position)` is called by `HealthSystem.Death`. The camera kick is a Cinemachine impulse; listeners are added to the virtual cameras automatically. Hit stop never stacks, respects other time-scale changes, and always restores time to 1. |
| `Scripts/Effects/WeaponTrail.cs` | Added to a held weapon by `WeaponDamageSystem`. It finds the blade from the weapon's meshes (from the grip to the far end of the longest axis) and draws a world-space ribbon while the wielder attacks. |
| `Scripts/Effects/MovementFX.cs` | On **Player_Base** and **Enemy.prefab**. Watches the humanoid feet for footsteps, `LocomotionSync` for rolls, and air time for landings. |
| `Scripts/Effects/FX.cs` | `FX.Play(prefab, position, forward, scale)`: pooled one-shot particle effects. |
| `Scripts/Effects/FXLibrary.cs` | The asset that holds every effect prefab and the feel settings. |

## Tuning
Select **Assets/Resources/FX/FXLibrary**:

| Field | Default | Meaning |
|---|---|---|
| `hitStopDealt` | 0.055 s | Freeze when you land a hit |
| `hitStopTaken` | 0.09 s | Freeze when you are hit |
| `hitStopTimeScale` | 0.03 | How slow time runs during the freeze |
| `shakeDealt` / `shakeTaken` / `shakeLand` | 0.12 / 0.3 / 0.15 | Camera kick strengths |
| `weaponTrailColor` | warm white → orange | Swoosh colour and fade over its 0.14 s life |

The effect prefabs are in `Assets/Effects/Combat`: `FX_HitSparks`, `FX_BloodSpray`, `FX_FootstepDust`, `FX_RollDust`, `FX_LandDust` and `FX_DeathDust`. Their materials use the legacy particle shaders, and their textures are generated.

**Our Absence → Effects → Build Combat And Movement FX** (`Editor/Tools/EffectsBuilder.cs`) regenerates all of it and adds `MovementFX` to Player_Base and Enemy.prefab. It overwrites the prefabs, so put lasting changes into the numbers in `EffectsBuilder.cs`, or stop re-running it once you hand-tune them.

`MovementFX` fields (per character): `minStepSpeed`, `fullStepSpeed`, `stepLift`, `minAirTime`, `hardLandingSpeed` and `shakeOnLanding` (the player only).

## Using it from code
```csharp
CombatFeedback.Hit(contactPoint, attackerToVictim, victimIsPlayer: false); // full hit feedback
FX.Play(FXLibrary.Instance.landDust, position);                         // a single effect
CombatFeedback.HitStop(0.1f, 0.05f);                                     // only the freeze
```
