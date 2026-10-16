# NPC Dialogue

`Scripts/NPC/NPCSystem.cs`. Example: `Objects/Characters/Examples/NPC.prefab` (also placed in `Game.unity`).

## How it works
- Walk within **Interaction Radius** (3 m) and press **E** to start talking; press **E** again for the next line.
- Lines are typed out letter by letter (`letterDelay`, then `lineDelay`); pressing **E** while a line is typing shows it in full.
- Walking away ends the conversation, and the **exit line** ("Goodbye.") is typed out.
- UI: a uGUI `dialoguePanel` with a `Text` (`dialogueText`), assigned on the component.

## Dialogue lines
Each `DialogueLine` has:

| Field | Meaning |
|---|---|
| `text` | The line |
| `letterDelay`, `lineDelay` | Typing speed and pause after the line |
| `useMissionCondition` | Only show this line depending on a mission |
| `missionId` | Which mission |
| `showIfCompleted` | Show when the mission **is** done (true) or **isn't** done yet (false) |

Complete a mission from any script:
```csharp
NPCSystem.CompleteMission("m_marens_cure");
```

## Limitations (planned work)
- Completed missions are kept in a **static set that is not saved**: they reset when the game restarts. The plan is to move them into per-slot **world flags**; see [[Missions and Progression|Missions-and-Progression]].
- Uses the old `Input.GetKeyDown(KeyCode.E)` instead of the Input System's `Interact` action.
- Finds the player with `GameObject.Find("Player")`.
- No choices or branching yet.
