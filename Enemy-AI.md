# Enemy AI

Enemies use a **Hierarchical Task Network (HTN) planner**: `Scripts/AI/HTN/`. The full technical write-up is in `Scripts/AI/HTN/README.md`; this page is the overview.

## How it works
Every frame `EnemyAI_HTN`:
1. **Analyzes the player:** is the player approaching or retreating?
2. **Builds a `WorldState`:** distances, line of sight (vision cone + raycast), cooldowns, aggression and caution scores.
3. **Asks the `HTNPlanner`** for a goal: `Idle`, `Patrol`, `DetectPlayer` or `EliminateThreat`. `HTNDomain` breaks the goal into a short list of tasks.
4. **Executes the current task.** Tasks: `Idle`, `PatrolWaypoints`, `LookAtPlayer`, `Chase`, `Reposition`, `CirclePlayer`, `Retreat`, `AttackMelee`, `Prepare`, `CombatFootwork`, `DodgeBackward`, `Roll`. Attacks, dodges and rolls can't be interrupted.

## Movement
- Enemies move with **root motion** from their animations, applied through the `CharacterController` (so they collide with walls and the player).
- The `NavMeshAgent` is used **only for steering** (the path's next corner); it doesn't move the transform. Enemies therefore need a baked NavMesh where they fight.
- With patrol points assigned, the enemy walks between them and rests a random time at each.

## Personalities
All tuning lives in an **`EnemyPersonality`** ScriptableObject (`Assets/Data/AI/Personalities/`). Swap the asset to change behaviour without code.

| Preset | Aggression | Caution | Style |
|---|---|---|---|
| Aggressive | 0.80 | 0.10 | Closes fast, attacks freely |
| Cautious | 0.30 | 0.70 | Circles, waits for openings |
| Balanced | 0.55 | 0.30 | Default |
| Berserker | 1.00 | 0.00 | Non-stop attacks, no retreat |
| Skirmisher | 0.50 | 0.45 | Hit and run, heavy dodging |
| Coward | 0.10 | 0.90 | Flees on sight |
| Goul_Willy | n/a | n/a | Tuned for the ghoul enemy |

The other fields cover action weights, combat timing, speeds, ranges (melee 1.2 m, optimal 2.4 m, stop chasing 10 m; sized for the 2 m enemies and the 1.9 m player), detection (10 m, 45°), orbit and dodge cooldown. Create new presets with **Tools → HTN Enemy AI → Create Personality Presets**, or **Create → HTN Enemy AI → Personality**.

## Setting up an enemy
1. Start from `Objects/Examples/Enemy1patrol.prefab` (or `Objects/Characters/Examples/Enemy.prefab`).
2. Assign a **personality**. The **player** is found automatically (by `Player_controller`) if left empty.
3. Assign a weapon that has a `WeaponHitbox` (a trigger collider) to deal damage.
4. Make sure a **NavMesh** covers the area: a `NavMeshSurface`. The Descent bakes one volume per encounter.
5. Tag the enemy `Enemy` so the player can lock on and damage it, and give it a `HealthSystem`.

## Debugging
In the editor, each enemy shows `[Personality] Task / Plan` above its head (`OnGUI`), and selecting it draws its detection, combat and melee ranges as gizmos.

## Animator requirements
`BasicEnemyAnimator`: floats `Vertical`, `Horizontal`, `speed`; bool `isAttacking`; int `attackType` (1 or 2 selects the attack); triggers `roll`, `dodgeBackwards`; a `Target_layer` layer for combat strafing. `OnFinish` state behaviours reset `isAttacking` when an attack ends.

## Legacy
`Scripts/AI/Legacy/EnemyAI.cs` and `BasicEnemyAI.cs` are the old state-machine AIs, kept for reference and not used by the current prefabs.
