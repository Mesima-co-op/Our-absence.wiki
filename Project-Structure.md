# Project Structure

Reorganized in October 2026 (branch `chore/organize-project`). Files were moved with Unity's AssetDatabase, so all references and GUIDs were kept.

```
Assets/
├── AddressableAssetsData/     Addressables settings (items load through the "InventoryItems" label)
├── Audio/                     Sound effects and music
├── Data/                      ScriptableObject data (no code)
│   ├── AI/Personalities/      Enemy personalities (Aggressive, Berserker, Goul_Willy, ...)
│   └── Items/                 Item definitions (InventoryItem assets)
├── Effects/                   Particle and light prefabs (Fire, Lightning, ...)
├── Materials/
├── Objects/                   Game prefabs and models
│   ├── Characters/            Player (Paladin), enemies (Knight, Goul Willy, Zombie), examples
│   ├── Examples/              Enemy1patrol prefab
│   ├── Items/                 Weapons, armour, potions, magic items
│   └── environment/           Campfire, GlobalVars, terrain example, CrackedTree*, HDRP_Oak_Tree*
├── Plugins/                   THOR_Thunderstorm (weather)
├── Resources/                 Loaded by name at runtime: fonts, UI sprites, UI documents (Resources/UI)
├── Scenes/
│   ├── Menus/StartMenu.unity
│   ├── World/                 TheDescent.unity + its terrain, sky and NavMesh
│   ├── Game.unity             Original test map (+ Game/ NavMesh, Data/ terrain data)
│   ├── Testing/               FeatureTestLab.unity (+ its NavMesh and materials)
│   └── Sandbox/               TestTerrain, Testing
├── Scripts/                   All game code (see below)
├── Settings/
│   ├── Crest/                 Ocean simulation settings
│   ├── Input/                 PlayerInputs.inputactions
│   └── Rendering/             URP assets, renderers, global settings
├── ThirdParty/                Bought or downloaded packs we don't edit
│   ├── BIG_Environment_Pack/  Trees, rocks, ruins, terrain layers (used by The Descent)
│   └── Crest/                 Crest Ocean 4.22.3
├── UI/                        UXML/USS, UI prefabs, UI Toolkit panel settings (UI/Toolkit)
└── animations/                Animator controllers and animation clips
```
\* CrackedTree, HDRP_Oak_Tree and the SampleScene assets stayed in their old folders because they contain files committed before Git LFS; see [[Known Issues|Known-Issues]].

## Scripts
```
Scripts/
├── AI/
│   ├── HTN/        EnemyAI_HTN, HTNPlanner, HTNDomain, WorldState, EnemyPersonality (current AI)
│   └── Legacy/     EnemyAI, BasicEnemyAI (old state machines, unused)
├── Animation/      AnimationManager + controllers, DrawAndUndrawWeapons, OnFinish
├── Combat/         HealthSystem, WeaponDamageSystem (player weapons), WeaponHitbox (enemy weapons),
│                   DamageSystem, AttackSystem
├── Inventory/      InventoryItem (definition), ItemDataInstance, ItemsManager, PickUpItem
├── NPC/            NPCSystem (dialogue + mission conditions)
├── Player/         Player_controller, SimpleLockOn
│   ├── Camera/     CameraFollow, EnemyLockOn
│   └── Legacy/     DefMovement (unused)
├── Rendering/      Pixelate effect
├── Saving/         SaveSlots, SaveAndLoad, SavePlayerData, SceneManager (pickable-item state)
├── Testing/        FeatureTestHelper (Feature Test Lab panel + hotkeys)
├── UI/             StartMenuController, MainMenuController (in-game menu), EquipmentControl
├── World/          SceneLoader (loading screen), SceneDoor (doorways), ObjectsState (global UI state), FollowObject, WorldStart
└── Editor/
    ├── Tools/      StartMenuSceneBuilder, FeatureTestSceneBuilder, ItemAddressablesSync, MissingComponentsFinder, GameViewExtensions
    └── World/      TheDescentGenerator, TheDescentPopulator
```

## Conventions
- **New gameplay code** goes into the feature folder it belongs to; editor-only code goes under `Scripts/Editor/`.
- **New data** (items, personalities, later missions) goes into `Assets/Data/<Kind>/`.
- **Third-party packs** go into `Assets/ThirdParty/<Pack>/` and are not edited. Copy what you change into our folders.
- **Never move files in Explorer or Finder.** Move them inside Unity (or with git *and* their `.meta` files), or references break.
- `Scripts/Saving/SceneManager.cs` is **our** class (pickable-item state), not Unity's. In code that needs Unity's, write `UnityEngine.SceneManagement.SceneManager` in full.
