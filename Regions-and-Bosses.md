# Regions and Bosses

> **Status:** design proposal. "Uses" lists assets already in the project that fit each region.

---

### 0 · The Gallows Shore (Prologue)
*A grey shore where the zealots of the First Light hanged "heretics". The player wakes beneath the gallows.*
- **Scene:** `Assets/Scenes/Game.unity` (ocean, graves, gallows, campfires already exist).
- **Teaches:** movement, rolling, picking up and drawing a weapon, lock-on, the first Hollowed.
- **Boss: The Hangman.** Slow and heavily telegraphed; a tutorial boss. Defeat → the cliff path to the Shrine opens.
- **Uses:** Paladin (player), RustyShortSword pickup, Enemy prefab (ghoul), gallows, NPC prefab.

### 1 · Shrine of the Six (Hub)
*Six statues around a dying bonfire at the top of the valley. Aldren, the Last Keeper, waits here.*
- **Scene:** `TheDescent.unity` (exists).
- **Function:** first bonfire, the Ember pedestals, main-quest giver, later the bonfire-travel hub.

### 2 · The Withered Wood: Mireth's shadow (rot)
*A forest that grew until it choked itself. The trees are dead but the roots still move.*
- **Enemies:** Hollowed (ghoul), plague-ridden (zombie model).
- **Boss: The Rootmother.** A mass of roots wearing Mireth's harvest crown.
  - Phase 1: root slams in lines and spore clouds that are safe to roll through.
  - Phase 2 (<50%): she rips out the arena's trees, which shrinks your cover.
- **Ember of Growth.**

### 3 · Field of the Fallen: Kael's shadow (war)
*The last battlefield of the Warden's army: endless graves, a ruined church, banners still standing.*
- **Enemies:** fallen soldiers (Knight model), archers (needs ranged AI).
- **Boss: Captain Varek, the Unyielding.** A knight duel with the Knight model.
  - Phase 1: Skirmisher-style footwork.
  - Phase 2: Berserker personality, and he plants the Warden's banner, which buffs him.
- **Ember of Steel.**

### 4 · The Narrowing
*A gorge that closes in. No boss: a gauntlet of enemies on narrow ledges, ending in a one-way drop.*

### 5 · The Ember Hollow
*The bottom of the valley. One warm light in the dark: the Last Light. A statue keeps watch.*
- **Function:** the visible goal. Later, the doorway to the Pale Spire and the Last Hearth.

### 6 · The Barrows: Ithil's shadow (undeath)
*Burial mounds where the dead dig themselves out. Lantern light keeps them down.*
- **Mechanic:** lit grave lanterns stop nearby Hollowed from rising; you light them as you go.
- **Boss: Willy, the First Hollowed.** The first man who refused to stay dead.
  - Uses the Goul Willy model and personality (`Data/AI/Personalities/Personality_Goul_Willy`).
  - Calls lesser Hollowed out of the ground; lit lanterns stop them.
- **Ember of Rest.**

### 7 · The Hollow Citadel: Ossan's shadow (tyranny)
*A fortress built to protect a city, which then walled the city in.*
- **Mechanic:** prisoners behind locked gates; freeing them opens shortcuts.
- **Boss: The Warden-King.** Armoured and slow, with a shield wall. The arena walls close in during the fight.
- **Ember of Stone.**

### 8 · The Sunken Archive: Vael's shadow (madness)
*A flooded library of every place the Wanderer's followers discovered, and of the things they made there.*
- **Uses:** Crest ocean and water (already in the project) for the flooded halls.
- **Boss: The Cartographer.** He mapped himself into a monster; the arena layout rearranges between phases.
- **Ember of Seeking.**

### 9 · The Pale Spire: Veyra's shadow (zealotry)
*A tower of white stone rising out of the Ember Hollow, the only place with too much light.*
- **Uses:** THOR Thunderstorm (`Assets/Plugins/THOR_Thunderstorm`) for lightning on the climb.
- **Boss: The Blinded Saint.** Aldren's master. Blinding flashes force you to fight by sound and timing.
- **Ember of Light.**

### 10 · The Last Hearth: the ending
*Under the Hollow: the edge of the void, the "pleasant echo of nothingness" from the first lore line.*
- **Final boss: The Absence.** Shapeless at first; then it takes the player's own form, using the player's own moveset (the Paladin animator).
- See [[Story Outline|Story-Outline]] for the endings.

---

## Boss framework (shared by all bosses)

Planned in code; see [[Development Roadmap|Development-Roadmap]]:
- **Boss arena:** a trigger volume, fog walls that close on entry, and a boss health bar on the HUD.
- **Phases:** health thresholds swap the boss's `EnemyPersonality` and unlock new attacks.
- **On defeat:** set a world flag (`boss.<id>.defeated`), drop the Ember, open the fog walls, light a bonfire.
- **On player death:** the boss resets and you respawn at the last bonfire.
