# Getting Started

## Requirements
- **Unity 2022.3.62f1** (install through Unity Hub). Unity 6 is **not** used: an upgrade was evaluated and dropped.
- **Git** and **Git LFS** (`git lfs install` once per machine). Large binaries (`.fbx`, `.png`, `.psd`, `.wav`, `.mp4`) are stored in LFS.
- Optional: **uv** (Python tool runner) if you want Claude connected to the editor; see [[Claude and the Unity MCP|Claude-Unity-MCP]].

## Clone and open
```bash
git clone https://github.com/Mesima-co-op/Our-absence.git
cd Our-absence
git lfs pull
```
Open the folder **`unity files OUR ABSENCE`** in Unity Hub with 2022.3.62f1. The first import takes a while (about 2.5 GB of assets).

## Which scene to press Play in

| Scene | Path | Use it for |
|---|---|---|
| **StartMenu** | `Assets/Scenes/Menus/StartMenu.unity` | The real game flow: title → new game or continue → loading screen |
| **TheDescent** | `Assets/Scenes/World/TheDescent.unity` | The main world map, playable directly (uses save slot 1) |
| **Game** | `Assets/Scenes/Game.unity` | Original test map (shore, ocean, graves); the planned prologue |
| Sandbox | `Assets/Scenes/Sandbox/`, `Assets/Scenes/SampleScene.unity` | Experiments, not in the build |

Build order (File → Build Settings): `StartMenu` (0), `Game` (1), `TheDescent` (3).

## Before making a standalone build
Build the Addressables content once: **Window → Asset Management → Addressables → Groups → Build → New Build → Default Build Script**. Items are loaded through Addressables; without this step the built game has no items.

## Where things are
See [[Project Structure|Project-Structure]] for the folder layout and [[Editor Tools|Editor-Tools]] for the custom menus under **Our Absence**.
