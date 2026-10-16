# World Map

> **Status:** design proposal. ✅ = exists in the project today, 🟡 = partly built, ⬜ = planned.

## Structure: a valley with sealed branches

The world is a **large map split into sections**. Its spine is **The Descent** (✅, `Assets/Scenes/World/TheDescent.unity`): a one-way valley sinking from the Shrine of the Six to the Ember Hollow. Side regions branch off the valley behind **gates**. Each gate is opened by a **boss**, a **mission**, or by carrying enough **Embers**.

- **Free roaming inside a section**, but **no climbing back** between sections: the two ledges in The Descent can be dropped down and never climbed. This keeps *"the path cannot be turned back"* true.
- **Bonfires** are the only way back up: resting at a lit bonfire lets you travel between lit bonfires (planned).
- Each branch region is its **own scene**, loaded through the [[loading screen|Start-Menu-and-Loading-Screen]] at a doorway. This keeps memory and build times sane.

## Map

```mermaid
flowchart TD
    SHORE["⛓ The Gallows Shore<br/>(Prologue · Game.unity) ✅🟡"] -->|climb the cliff path| SHRINE
    SHRINE["🔥 Shrine of the Six<br/>(Hub · bonfire) ✅"] --> WOOD
    WOOD["🌲 The Withered Wood<br/>Boss: The Rootmother ✅🟡"] -->|ledge, one-way| FIELD
    WOOD -.->|"Gate: Maren's Cure (mission)"| BARROWS
    FIELD["⚔ Field of the Fallen<br/>Boss: Captain Varek ✅🟡"] --> NARROW
    FIELD -.->|"Gate: Warden's Banner (mission)"| CITADEL
    NARROW["🪨 The Narrowing ✅"] -->|ledge, one-way| HOLLOW
    NARROW -.->|"Gate: 3 Embers"| ARCHIVE
    BARROWS["⚰ The Barrows<br/>Boss: Willy, the First Hollowed ⬜"]
    CITADEL["🏰 The Hollow Citadel<br/>Boss: The Warden-King ⬜"]
    ARCHIVE["📜 The Sunken Archive<br/>Boss: The Cartographer ⬜"]
    HOLLOW["🕯 The Ember Hollow<br/>(the last light) ✅"] -.->|"Gate: 5 Embers"| SPIRE
    SPIRE["☀ The Pale Spire<br/>Boss: The Blinded Saint ⬜"]
    HOLLOW -.->|"Gate: all 6 Embers"| HEARTH
    HEARTH["🌑 The Last Hearth<br/>Final boss: The Absence ⬜"]
```

## Sections at a glance

| # | Section | Scene | Status | Unlocked by | Boss | Reward |
|---|---|---|---|---|---|---|
| 0 | The Gallows Shore | `Game.unity` | 🟡 test map: shore, graves, gallows, ocean | New game | The Hangman (tutorial) | Rusty Sword |
| 1 | Shrine of the Six | `TheDescent.unity` | ✅ | Leaving the shore | none (hub) | first bonfire |
| 2 | The Withered Wood | `TheDescent.unity` | ✅ terrain, enemies; boss ⬜ | Shrine | The Rootmother | Ember of Growth |
| 3 | Field of the Fallen | `TheDescent.unity` | ✅ graveyard, ruined church; boss ⬜ | Wood (ledge) | Captain Varek | Ember of Steel |
| 4 | The Narrowing | `TheDescent.unity` | ✅ | Field | none (gauntlet) | none |
| 5 | The Ember Hollow | `TheDescent.unity` | ✅ | Narrowing (ledge) | none | The Last Light (view of the goal) |
| 6 | The Barrows | new scene | ⬜ | Mission *Maren's Cure* | Willy, the First Hollowed | Ember of Rest |
| 7 | The Hollow Citadel | new scene | ⬜ | Mission *The Warden's Banner* | The Warden-King | Ember of Stone |
| 8 | The Sunken Archive | new scene | ⬜ | 3 Embers | The Cartographer | Ember of Seeking |
| 9 | The Pale Spire | new scene | ⬜ | 5 Embers | The Blinded Saint | Ember of Light |
| 10 | The Last Hearth | new scene | ⬜ | all 6 Embers | The Absence | ending |

The Ember Hollow is reachable early on purpose: the player *sees* the last light at the bottom of the valley long before they can do anything with it.

## Gate types

| Gate | Opens when | Example |
|---|---|---|
| **Fog wall** | The region's boss is defeated (closes behind you when the fight starts) | Every boss arena |
| **Mission gate** | A mission is completed (an NPC opens it, or you get a key item) | Barrows, Citadel |
| **Ember gate** | You carry N Embers | Archive (3), Spire (5), Last Hearth (6) |
| **One-way ledge** | Always; it just can't be climbed back | The Descent's two drops |
| **Shortcut** | Opened from the far side (a door or lift) | Planned in each region, Souls-style |

See [[Missions and Progression|Missions-and-Progression]] for the mission list and the order players are expected to take.
