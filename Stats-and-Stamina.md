# Stats and Stamina

Stamina makes every action a choice: commit to a few blows, then back off, roll away or breathe. The stats system ties health, stamina and damage to **attributes**, so levels and upgrades can build on it.

Both components sit on `Player_Base`. Add them to a character with **Our Absence → Player → Set Up Stats And Stamina** (safe to re-run).

## Stamina (`Scripts/Combat/StaminaSystem.cs`)
| Action | Cost |
|---|---|
| Attack | The moveset's **Stamina Per Attack** × the step's damage multiplier (finishers cost more) |
| Roll / backstep | 20. A roll can't be re-triggered while one is playing. |
| Sprint | 12 per second. When empty, the player drops to a walk. |

Attack costs per moveset:

| Moveset | Stamina per attack | About how many from a full bar |
|---|---|---|
| Unarmed | 8 | 11 punches |
| Sword | 14 | 7 cuts |
| Dagger | 9 | 11 cuts |
| Heavy | 22 | 4 blows |

- **Regeneration:** 30 per second, starting 0.7 s after the last spend.
- **Spending:** an action needs some stamina left. Its full cost is then taken, down to 0.
- **Exhausted:** emptying the bar adds a 1.6 s pause before regeneration. Until a quarter of the bar is back, the player **can't attack, roll or sprint**. Mashing therefore forces a breather of about 2–3 s.
- **Combos:** a step that can't be paid for doesn't start, and the combo ends.
- **HUD:** the stamina bar sits under the health bar (`GameUI.uxml`: `StaminaBarMask` / `StaminaBarFill` / `StaminaLabel`). It is green normally, yellow while exhausted, and flashes red when an action is refused. The player's StaminaSystem finds the bar by itself; scenes need no setup.
- **API:**
  - `TrySpend(cost)` returns false (and flashes the bar) when too tired;
  - `Drain(perSecond)`, `Sprint()`, `Refill()`;
  - `CanAct`, `Exhausted`;
  - events `OnStaminaChanged(current, max)` and `OnTooTired`.
- Tune the delays, roll and sprint costs, and the recover point on the component. Tune attack costs in `Data/Combat/Moveset_*.asset`.

## Stats (`Scripts/Combat/CharacterStats.cs`)
Every attribute starts at **10**:

| Attribute | Raises | Default gain per point |
|---|---|---|
| **Vigor** | Max health | 100 + 10 |
| **Endurance** | Max stamina and regeneration | 100 + 5 stamina; 30 + 1 per second |
| **Strength** | Damage of every blow (weapons and fists) | +3% |
| **Agility** | Lowers stamina costs | −1.5% (at most −40%) |

- **Level** = 1 + points gained above the starting attributes.
- **Experience:**
  - `AddExperience(n)` earns it;
  - `LevelUp(attribute)` spends `ExperienceToNextLevel` (100, then ×1.12 per level) for +1 point and returns false without enough;
  - `Raise(attribute, n)` gives free points (rewards).
- When a maximum changes, health and stamina keep their share of the bar (`HealthSystem.SetMaxHealth`).
- `OnStatsChanged` fires on any change, for a future level-up screen or character sheet.
- **Saved** with the player save (`player_state` → `stats`). Older saves keep the defaults.
- All gains and level costs are fields on the component: balance in the Inspector, no code.
- Works on enemies too (without saving), for tougher variants later.

## Testing
In the [[Feature Test Lab|Feature-Test-Lab]], the panel shows stamina, level, attributes and XP:
- **L** levels up (one level's experience, spent on Vigor → Endurance → Strength → Agility in turn);
- **H** heals.

Mash LMB/RMB to watch the bar empty and the exhausted pause.

## Ideas for later
- Enemies with stamina (the HTN AI can check `CanAct`).
- A level-up screen at campfires that spends experience; experience from kills.
- Blocking and parries that spend stamina.
