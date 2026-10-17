# Inventory and Equipment

## Items
- **Definitions** are `InventoryItem` ScriptableObjects in `Assets/Data/Items/` (create with **Create → Item → create new Item**): name, `ItemType`, category, **ItemID**, icon, the world prefab (`objectRef`), stacking and durability, and for weapons the **Moveset** (how it fights; see [[Combat Movesets and Weapons|Combat-Movesets-and-Weapons]]).
- **Instances** in the world or inventory are `ItemDataInstance` components (quantity, durability, equipped slot, favourite, enchantment, `damageModifier`).
- **Loading:** `ItemsManager` loads all definitions through **Addressables** with the label **`InventoryItems`**.

> ⚠️ **Every new item must be registered for Addressables**, or it can't be saved or restored. Run **Our Absence → Items → Register All Items For Saving (Addressables)** after adding items. (Item IDs must also be unique: **Tools → Items → Check for Duplicate IDs**.)

### Item types and categories
`ItemType`: LightWeapon, HeavyWeapon, Bow, Crossbow, Helmet, Chestplate, Leggings, Gauntlets, Arrows, Bolts, MagicItem, QuickItem, Potion, Boots.

Armour items can have a **Wearable** (`OutfitPiece`): equipping them dresses the player. See [[Player Character and Clothing|Player-Character-and-Clothing]].
Inventory tabs: Weapons, Armor, Ammunition, Magic Items, Quick Items, Miscellaneous.

### Current items
| ID | Item | Prefab |
|---|---|---|
| 1 | Simple short sword | `Objects/Items/Weapons/GameObjects/ShortSword1` |
| 2 | Rusty Sword | `Objects/Items/Weapons/GameObjects/RustyShortSword` (starter weapon in The Descent) |
| 3 | Dragon Tail Sword (heavy, Heavy moveset) | `Objects/Items/Weapons/GameObjects/DragonTailSword` |
| 4 | Rusty Curved Dagger (light, Dagger moveset) | `Objects/Items/Weapons/GameObjects/RustyCurvedDagger` |
| 101–104 | Peasant Shirt, Sleeves, Trousers, Shoes | Clothing, `Data/Items/Clothing/` |
| 105–109 | Ranger Hood, Tunic, Bracers, Trousers, Boots | Clothing, `Data/Items/Clothing/` |

## Picking up
World items are tagged `PickableItem` and have `PickUpItem` + `ItemDataInstance`. Walk close and press **E**: the item goes into the inventory, the world object is deactivated, and the pick-up hand rig animation plays. Picked-up items stay gone after saving and loading (see [[Save System|Save-System]]).

## In-game menu (I / Esc)
Built with UI Toolkit (`UI/MainMenuVisualTree.uxml`, `MainMenuController`).
- **Inventory:** categories on the left, items on the right. Item options: **Quick Equip**, **Unequip**, **Drop** (spawns the item in front of the player), **Info**.
- **Equipment:** slots **LW1, RW1** (weapons), **Helmet, Chestplate, Leggings, GauntletsL, GauntletsR, Boots** (armour), **MagicItem1, MagicItem2**. Click a slot to equip, replace, unequip or show info. `EquipmentControl.OnEquipmentChanged` fires on every equip and unequip (including when a save is loaded).
- **Settings:** placeholder.
- **Save & Quit:** saves and returns to the start menu.

## Not done yet
- Armour has no stats; equipment doesn't change damage or defence yet (clothing is visual only).
- Clothing items have no world pickup model, so they come from **G** in the test lab for now.
- Potions and quick items can be equipped but have no use action.
- Quest and key items (`QuestItems` category) exist in the enum but aren't used; planned for the Embers ([[Missions and Progression|Missions-and-Progression]]).
