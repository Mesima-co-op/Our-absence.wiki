# Player and Combat

## Player controller
`Scripts/Player/Player_controller.cs`, on the player prefab (**Player_Base**, the dressable character, used in every scene; the older Paladin prefab is kept but unused) together with a `CharacterController`. See [[Player Character and Clothing|Player-Character-and-Clothing]] for the character, clothing and animation sync.

| Setting | Default | Notes |
|---|---|---|
| `speed` | 1.8 | Walk speed (m/s) |
| `runSpeed` | 4.2 | Run speed while holding Run (0 = ×2 walk) |
| `acceleration` | 14 | m/s² for starting and stopping |
| `rotateSpeed` | 3 | Turn speed toward the move direction (not used while locked on) |
| `gravity` | 9.81 | Applied while moving |
| `rangeOfItemDetection` | 2 | Radius for picking up items with **E** |

- Movement is camera-relative. The player can't move while an attack animation is playing.
- `LocomotionSync` drives the walk/run animation from the real velocity and scales its playback so the feet don't slide; rolls and dodges use root motion. Speeds are set by **Our Absence → Animation → Calibrate Player Locomotion**.
- Animations are driven by `AnimationManager` (`Scripts/Animation/PlayerAnimationControler.cs`) through the `PlayerAnimator` controller (`Horizontal`, `Vertical`, `speed`, `isAttackingLeft/Right`, `attackType`, `isWeaponDrawn`, `roll`, `dodgeBackwards`).

## Camera and lock-on
- `CameraFollow` (`Scripts/Player/Camera/`) smoothly follows `CameraTaerget`; the camera rig is a Cinemachine state-driven camera (`Main Camera (1).prefab`: follow distance 4.1 m, lock-on distance 5.9 m, sized for the 1.9 m player).
- `EnemyLockOn`: **middle mouse** locks onto an enemy within **10 m** and a **60°** cone (only objects tagged `Enemy` on the target layers). It shows the enemy's crosshair canvas, turns the player toward the target and switches the animator to its strafing layer. It unlocks when the target dies, leaves range or the button is pressed again.

## Weapons
- Equip a weapon in the **LW1 / RW1** equipment slots (see [[Inventory and Equipment|Inventory-and-Equipment]]).
- An equipped weapon rests **on the back**, diagonally, with its handle over the shoulder (`BackSocket_R` / `BackSocket_L` on the upper chest). Two weapons cross in an X.
- The first attack press **draws** it (`DrawAndUndrawWeapons`): the draw animation plays and the hand takes the weapon 0.3 s in (`drawGrabDelay`). Later presses attack. **U** puts both weapons back on the back. Unequipping removes the weapon; weapons restored from a save appear on the back.
- Held weapons are placed by their **grip** (`WeaponGrip`: a `Grip` child at the middle of the handle, +Z toward the tip). The pose comes from the hand's finger bones: blade out of the thumb side, edge toward the knuckles. The blade direction comes from the moveset (`bladeInFist`), so it points the way that weapon's animations swing it. To adjust how a weapon sits, move its `Grip` child in the prefab.
- Carried weapons' colliders are **triggers**, so they hit enemies without pushing them. A sheathed weapon's colliders are off, and it deals no damage (`WeaponDamageSystem.Sheathed`).
- **Attacks and combos:** each weapon has its own combo (moveset), with hit windows, lunge, soft aim and hit reactions. See [[Combat Movesets and Weapons|Combat-Movesets-and-Weapons]]. Armed movement uses the same idle/walk/run as unarmed. Each hand attacks on its own masked layer, so the other arm keeps following the body. LMB = left hand (LW1), RMB = right hand (RW1); without a weapon in that hand it's a punch.
- **Player weapon damage** (`Scripts/Combat/WeaponDamageSystem.cs`, on the weapon prefab):
  - only inside the combo step's hit window; anything in the swing's reach and arc, or touched by the blade, is hit;
  - each enemy is hit **once per step**;
  - damage = `baseDamage` × the item's `damageModifier` × the step's damage multiplier;
  - works when hitting ragdoll bones (it finds the enemy's `HealthSystem` on a parent).
- Swords are sized for the 1.9 m player (blades about 1 m).
- Hits make sparks, blood, a short hit stop and a camera kick, and swings leave a swoosh. See [[Combat and Movement Effects|Combat-and-Movement-Effects]].

## Stamina and stats
Attacks, rolls and sprinting cost **stamina**; an empty bar exhausts the player until a quarter is back. Attributes (Vigor, Endurance, Strength, Agility) set max health, max stamina, damage and costs, and level up with experience. See [[Stats and Stamina|Stats-and-Stamina]].

## Health, damage and death
`Scripts/Combat/HealthSystem.cs` is the **single source of truth** for health, on the player and on every enemy.

| Feature | Details |
|---|---|
| Health | `health` / `maxHealth` (100 by default); `TakeDamage`, `Heal`, `ChangeHealth(±)` |
| Events | `OnHealthChanged(current, max)`, `OnDeath` |
| Effects | Damage and heal over time: `AddDamageEffect(name, perSecond)`, `AddHealthEffect(...)` |
| UI | Optional: a UI Toolkit `HealthLabel` / `HealthBarMask`, or a uGUI slider |
| HUD mirroring | The HUD's own `HealthSystem` (on **GameUI**) mirrors the player's, so the health bar always shows the player's real health |
| Death | Runs once: disables the object's scripts, animator, NavMeshAgent and CharacterController, and tags it `Die`. Enemies fall as **ragdolls**: their bones are non-kinematic rigidbodies that take over when the animator turns off. |
| Player death | After `playerRespawnDelay` (4 s) the area reloads through the [[loading screen|Start-Menu-and-Loading-Screen]] at the last save. |

**Enemy weapons** use `WeaponHitbox` (`Scripts/Combat/`). The enemy AI opens the hitbox at the start of an attack and closes it at the end; it hits the player once per swing (default enemy damage: 10).

## Legacy combat code
`AttackSystem` and `DamageSystem` belong to the old boxing and contact-damage prototype and are not used by the current player or enemies. Keep them until the old prefabs that reference them are removed.
