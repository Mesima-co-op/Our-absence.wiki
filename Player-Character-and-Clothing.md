# Player Character and Clothing

The player is a naked, dressable human (**Player_Base**). Clothing is worn piece by piece from the **Equipment** menu, and the walk/run animations are synced to how fast the player really moves.

## The character
| | |
|---|---|
| Prefab | `Objects/Characters/Player/Player_Base.prefab` |
| Model | Quaternius *Universal Base Characters*: `Superhero_Male_FullBody` (CC0), about 1.9 m tall, scale 1 |
| Rig | Humanoid; it plays the same `PlayerAnimator` clips as the Paladin did |
| Components | Everything the Paladin player had: `Player_controller`, `PlayerInput`, `AnimationManager`, `HealthSystem`, `LocomotionSync`, `EnemyLockOn`, `SavePlayerData`, `DrawAndUndrawWeapons`, `RigBuilder` (pick-up hand IK), plus `CharacterOutfit` |
| Weapons | Held by `WeaponSocket_L` / `WeaponSocket_R` in the hands and placed by each weapon's `Grip` point. Sheathed on `BackSocket_L` / `BackSocket_R` (upper chest). See [[Player and Combat|Player-and-Combat]]. |
| Feet | CharacterController center 0.963, so the soles touch the ground (within about 1 cm when idle or walking) |
| Hair | `Hair_SimpleParted` (dark brown), hidden by hoods |

Every scene uses Player_Base. The Paladin prefab (scaled ×1.7, about 3 m) still exists but is unused. Enemies, swords and the camera were resized to match the new body.

## Wearing clothes
Clothing goes into the existing armour slots:

| Equipment slot | Outfit slot | Peasant set | Ranger set |
|---|---|---|---|
| Helmet | Head | — | Ranger Hood (105) |
| Chestplate | Body | Peasant Shirt (101) | Ranger Tunic + pauldron (106) |
| GauntletsL / GauntletsR | Arms | Peasant Sleeves (102) | Ranger Bracers (107) |
| Leggings | Legs | Peasant Trousers (103) | Ranger Trousers (108) |
| Boots | Feet | Peasant Shoes (104) | Ranger Boots (109) |

Numbers are item IDs. **Boots** is a new `ItemType`.

**In game:** get the items, open the menu (**I**), go to **Equipment**, click a slot and equip. Unequip takes the piece off. Equipped clothes are saved and come back on load.

**In the [[Feature Test Lab|Feature-Test-Lab]]:** **G** gives every item, and **O** cycles naked → Peasant → Ranger. **O** is a quick look only: it doesn't change the Equipment menu.

### How it works
- **`OutfitPiece`** (`Scripts/Player/Outfit/OutfitPiece.cs`, assets in `Data/Outfits/`) is one wearable piece: its slot, its model(s), and which body regions it may hide.
- **`InventoryItem.Wearable`** links an armour item to its `OutfitPiece` (items in `Data/Items/Clothing/`).
- **`EquipmentControl.OnEquipmentChanged`** is a new event that fires on every equip and unequip, including when a save is loaded.
- **`CharacterOutfit`** (on the player) listens to that event. It copies the piece's skinned meshes onto the player and binds them to the player's bones by name. It then hides the naked skin underneath.
- **Hiding skin:** a body vertex counts as covered when a clothing triangle lies right over it (within 6 cm, measured in the bind pose). A body triangle is removed only when all three corners are covered, and covered skin is pulled 2 cm inward, so the edges of sleeves and collars slope under the cloth with no gaps. So 3/4 trousers show the calves, and a sleeveless tunic shows the arms, with no skin poking through.
- **No culling holes:** clothing, body, eyes and hair recalculate their bounds from the animated bones (`updateWhenOffscreen`), so a piece never disappears mid-roll while the skin under it is hidden. The piece's `hides` regions limit what it may hide; a hood never hides the face. The first time a piece is worn this takes about 0.3 s, then it's cached.

### Adding new clothing
1. Import an FBX rigged to the Quaternius base skeleton. The Quaternius *Modular Character Outfits* packs work as they are. Turn on **Read/Write**.
2. **Create → Item → Outfit Piece**: set the slot, drag in the model(s), and pick `hides`. Defaults per slot are in `OutfitPiece.DefaultHides`.
3. **Create → Item → create new Item**: set Category **Armor**, the matching sub type (Helmet / Chestplate / Gauntlets / Leggings / Boots), a unique ID and an icon. Then drag the Outfit Piece into **Wearable**.
4. Run **Our Absence → Items → Register All Items For Saving**.

To add a whole Quaternius set the way Peasant and Ranger were added, add rows to the `Clothing` table in `PlayerCharacterBuilder.cs` and re-run the builder. It also renders the icons.

## Animation sync (no foot sliding)
`Scripts/Animation/LocomotionSync.cs` keeps the legs matched to the real movement:
- The Animator's `speed`, `Horizontal` and `Vertical` come from the CharacterController's **actual velocity**, not the stick. Walking into a wall stops the legs, and starts and stops follow the acceleration.
- The locomotion states play faster or slower (`moveAnimSpeed`) so the planted foot covers the same ground as the body. Measured: the planted foot drifts 0.02 m/s when walking (it effectively stays put) and about 0.3 m/s when running (7%).
- Rolls and dodges move by their animation (root motion), so they travel the distance the animation shows. Walking and running are moved by code.

| `Player_controller` setting | Player_Base | Notes |
|---|---|---|
| `speed` | 1.8 m/s | Walking |
| `runSpeed` | 4.2 m/s | Holding Run (0 = twice the walk speed) |
| `acceleration` | 14 m/s² | Higher = snappier starts and stops |

The clip speeds in `LocomotionSync` are measured, not typed: **Our Absence → Animation → Calibrate Player Locomotion** samples each walk/run clip on each player prefab. It writes the numbers, adds `moveAnimSpeed` to the animator, and sets the speeds above. Re-run it after changing locomotion clips or the player model.

## Editor tools
| Menu | What it does |
|---|---|
| **Our Absence → Characters → Build Player Base Character** | Rebuilds the materials, `Player_Base.prefab`, the 9 clothing pieces and items (with icons), registers them for saving, then calibrates. Safe to re-run. |
| **Our Absence → Characters → Use Player_Base In Open Scene** | Replaces the scene's `Player` with Player_Base at the same spot. Re-points enemies, camera, HUD and globals to it, and scales the camera's follow height. Undoable; save the scene afterwards. |
| **Our Absence → Animation → Calibrate Player Locomotion** | See above |

## Scenes
- **FeatureTestLab** uses Player_Base; the lab builder swaps it in automatically.
- **Game** and **The Descent** use Player_Base too (switched with **Use Player_Base In Open Scene**). Re-running **Populate The Descent** copies the player from Game, which is Player_Base.

## Assets and licence
`Assets/ThirdParty/Quaternius/`: *Universal Base Characters* and *Modular Character Outfits – Fantasy* by Quaternius (CC0; the licence files are in the folder). Only the Unity FBX files, their textures, and generated `_MetallicSmoothness` maps for the Standard shader were imported. The female body and outfits are included too but not built into a prefab yet.
