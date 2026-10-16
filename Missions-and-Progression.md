# Missions and Progression

> **Status:** design proposal. The NPC dialogue system already supports mission conditions (`NPCSystem.CompleteMission(id)`, `useMissionCondition`); persistence and a journal are planned.

## Progression in one picture

```mermaid
flowchart LR
    A[Prologue: Gallows Shore] --> B[Shrine of the Six]
    B --> C[Withered Wood<br/>Rootmother]
    C --> D[Field of the Fallen<br/>Captain Varek]
    C -. Maren's Cure .-> E[Barrows<br/>Willy]
    D -. Warden's Banner .-> F[Citadel<br/>Warden-King]
    D --> G[Narrowing]
    G -. 3 Embers .-> H[Archive<br/>Cartographer]
    G --> I[Ember Hollow]
    I -. 5 Embers .-> J[Pale Spire<br/>Blinded Saint]
    I -. 6 Embers .-> K[Last Hearth<br/>The Absence]
```

**Expected order:** Wood → Field → (Barrows / Citadel in either order) → Archive → Spire → Last Hearth.
The Rootmother and Varek are on the main path; the other four Embers sit behind gates the player opens through missions and Ember count. This gives some freedom in the middle of the game while keeping the start and the end linear.

## Main quest: *Rekindle the Six*
Given by **Aldren** at the Shrine of the Six. Objective: return the six Embers to their pedestals. The quest log updates after each one, and Aldren's dialogue changes (see [[Story Outline|Story-Outline]]).

## Missions

| ID | Mission | Giver | Where | Objective | Reward / unlocks |
|---|---|---|---|---|---|
| `m_rusted_oath` | **The Rusted Oath** | (tutorial) | Gallows Shore | Take the Rusty Sword, defeat the Hangman | Cliff path to the Shrine |
| `m_marens_cure` | **Maren's Cure** | Sister Maren | Withered Wood | Bring back 3 *Blight Samples* from the Rootmother's roots | **Barrows gate**, Plague Mask (slows rot damage) |
| `m_wardens_banner` | **The Warden's Banner** | The Deserter | Field of the Fallen | Recover Kael's banner from Varek's arena and return it | **Citadel gate**: the guards stand down |
| `m_gravediggers_count` | **The Gravedigger's Count** | Odo | Barrows | Light 5 grave lanterns | Bonfire in the Barrows, *Lantern of Rest* (light source) |
| `m_keys_of_the_bound` | **Keys of the Bound** | Prisoners | Hollow Citadel | Free 3 prisoners | Citadel shortcuts; one prisoner becomes a smith in the Shrine (upgrades) |
| `m_apprentices_map` | **The Apprentice's Map** | Ilse | Narrowing → Archive | Collect 4 map fragments | Reveals the Spire route on the map; Ilse sells maps |
| `m_keepers_confession` | **The Keeper's Confession** | Aldren | Shrine | Bring Aldren the Saint's broken halo | Aldren tells the truth about the gods (needed for the third ending) |

## Ember gates

| Gate | Embers needed |
|---|---|
| Sunken Archive | 3 |
| The Pale Spire | 5 |
| The Last Hearth | 6 |

## Tech design: how it should work in code

| Piece | Plan |
|---|---|
| **World flags** | One saved set of strings per save slot (for example `boss.rootmother.defeated`, `mission.m_marens_cure.done`, `ember.growth`). Stored next to the other files in `saves/slot_N/` as `world_state.babczyk`. Replaces today's static, unsaved `NPCSystem.completedMissions`. |
| **Mission data** | A `MissionDefinition` ScriptableObject in `Assets/Data/Missions/`: id, title, giver, objectives (counters), reward item, flags to set. |
| **Mission log** | Runtime list of active and completed missions; a **Journal** tab in the in-game menu (the menu already has a Settings slot to reuse). |
| **Gate** | A `Gate` component with a list of conditions (`flag set`, `item owned`, `embers ≥ N`); it opens, animates and saves its state. |
| **Dialogue** | Keep `NPCSystem`; its `missionId` conditions read from world flags. Add "start mission" and "complete mission" actions to dialogue lines. |
| **Ember items** | `InventoryItem` assets with a new `KeyItem` category; the Shrine pedestals read them. |

See [[Development Roadmap|Development-Roadmap]] for the order these get built in.
