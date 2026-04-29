# Simplified Implementation Plan: Ashveil Fields (Turn-Based)

## Overview

This plan implements Ashveil Fields as a turn-based audio RPG inspired by Hero's Call. We'll build incrementally, testing each component before moving to the next. Estimated total time: 20-25 hours.

## Phase 1: Core Combat Prototype (4-5 hours)

**Goal:** Get basic turn-based combat working with menu system and audio feedback.

### Task 1.1: Project Setup
**Time:** 30 minutes

Create basic project structure:
```
ashveil_fields.nvgt          # Main game file
lib/
  combat.nvgt                # Combat system
  player.nvgt                # Player stats and data
  enemy.nvgt                 # Enemy data and AI
  audio.nvgt                 # Audio system wrapper
data/
  enemies.json               # Enemy definitions
  skills.json                # Skill definitions
```

**Acceptance:** Files created, project compiles

### Task 1.2: Player Stats System
**Time:** 1 hour

Create player class with:
- Stats: HP, MP, Attack, Defense, Speed, Level, XP
- Methods: take_damage(), heal(), use_mp(), gain_xp(), level_up()
- Starting values: HP=100, MP=50, Attack=10, Defense=5, Speed=10, Level=1, XP=0

**Files:** `lib/player.nvgt`

**Acceptance:** Can create player, modify stats, level up works

### Task 1.3: Enemy System
**Time:** 1 hour

Create enemy class with:
- Stats: name, HP, Attack, Defense, Speed, XP_reward
- Load enemy data from JSON
- Enemy types: Driftsoul (HP=30, Attack=15, Defense=5, Speed=8, XP=25)

**Files:** `lib/enemy.nvgt`, `data/enemies.json`

**Acceptance:** Can spawn enemies with correct stats

### Task 1.4: Turn-Based Combat Core
**Time:** 2 hours

Implement combat loop:
1. Calculate turn order (player speed vs enemy speed)
2. Player turn: show menu (Attack/Defend/Flee)
3. Enemy turn: AI selects action
4. Apply damage calculations (Attack - Defense = Damage)
5. Check for victory/defeat
6. Award XP on victory

**Files:** `lib/combat.nvgt`, `ashveil_fields.nvgt`

**Acceptance:** Can fight and defeat 1 Driftsoul, gain XP

### Task 1.5: Basic Audio Integration
**Time:** 30 minutes

Add audio for:
- Menu navigation (reuse sfx/menu/menu-item.ogg)
- Menu selection (reuse sfx/menu/select-item.ogg)
- Attack sound (placeholder or simple sound)
- Damage sound (placeholder)
- Victory sound (placeholder)

**Files:** `lib/audio.nvgt`

**Acceptance:** Combat has audio feedback for all actions

---

## Phase 2: Skills and Combat Menu (3-4 hours)

**Goal:** Add Dark Volt skills and proper combat menu system.

### Task 2.1: Skills System
**Time:** 1.5 hours

Create skill class with:
- Properties: name, mp_cost, damage, description
- Load skills from JSON
- Skills: Dark Volt I (10 MP, 20 damage), Dark Volt II (15 MP, 35 damage)
- Player skill list (unlocked skills)

**Files:** `lib/skills.nvgt`, `data/skills.json`

**Acceptance:** Player can use skills in combat, MP is consumed

### Task 2.2: Combat Menu Enhancement
**Time:** 1.5 hours

Enhance combat menu using NVGT's menu system:
- Main menu: Attack / Defend / Item / Flee
- Attack submenu: List of available skills
- Target submenu (for multi-enemy fights)
- Show MP cost and current MP
- Disable skills if not enough MP

**Files:** `lib/combat.nvgt`

**Acceptance:** Menu navigation works, skills selectable, MP checked

### Task 2.3: Multi-Enemy Combat
**Time:** 1 hour

Support multiple enemies:
- Spawn 2-3 Driftsouls
- Target selection menu
- Each enemy takes turn
- Track which enemies are alive
- Victory when all enemies defeated

**Files:** `lib/combat.nvgt`

**Acceptance:** Can fight and defeat 2-3 enemies, target selection works

---

## Phase 3: Exploration and Movement (3-4 hours)

**Goal:** Implement exploration mode with waypoint-based movement.

### Task 3.1: Location System
**Time:** 1.5 hours

Create location/waypoint system:
- Define locations: Starting Point, Ash Plains, Hollow Grove, Forgotten Graves, Grothael's Domain
- Each location has: name, description, connections (north/south/east/west)
- Player can move between connected locations
- Screen reader announces location on arrival

**Files:** `lib/exploration.nvgt`, `data/locations.json`

**Acceptance:** Can move between locations, descriptions are read

### Task 3.2: Random Encounters
**Time:** 1 hour

Implement encounter system:
- 10% chance per movement
- Spawn 1-3 Driftsouls based on location
- Transition from exploration to combat
- Return to exploration after combat

**Files:** `lib/exploration.nvgt`, `lib/combat.nvgt`

**Acceptance:** Random encounters trigger, combat works, return to exploration

### Task 3.3: Ambient Audio
**Time:** 1.5 hours

Add location-specific ambient audio:
- Ash Plains: wind sounds
- Hollow Grove: whispers, rustling
- Grothael's Domain: ominous rumble
- Ambient loops play continuously
- Fade between locations

**Files:** `lib/audio.nvgt`, `sfx/ambient/` (create placeholder sounds)

**Acceptance:** Each location has distinct ambient sound

---

## Phase 4: Equipment and Inventory (3-4 hours)

**Goal:** Add equipment system and inventory management.

### Task 4.1: Equipment System
**Time:** 2 hours

Create equipment system:
- Equipment slots: Main Hand, Off Hand, Head, Body, Hands, Feet
- Equipment stats: damage, defense, magic_power, weight, speed_modifier
- Load equipment from JSON
- Equip/unequip items
- Apply stat bonuses to player

**Files:** `lib/equipment.nvgt`, `data/equipment.json`

**Acceptance:** Can equip items, stats update correctly

### Task 4.2: Inventory System
**Time:** 1.5 hours

Create inventory:
- List of items (equipment, potions, quest items)
- Add/remove items
- Inventory menu (accessible from pause menu)
- Equipment menu (view/change equipped items)
- Item descriptions read by screen reader

**Files:** `lib/inventory.nvgt`

**Acceptance:** Can view inventory, equip/unequip items from menu

### Task 4.3: Loot and Containers
**Time:** 30 minutes

Add loot system:
- Containers at locations (graves, crates)
- Random loot based on player level
- Gold and equipment drops
- Audio cue when near container
- Interact to open and receive loot

**Files:** `lib/exploration.nvgt`, `lib/inventory.nvgt`

**Acceptance:** Can find and open containers, receive loot

---

## Phase 5: Leveling and Progression (2-3 hours)

**Goal:** Complete leveling system with skill unlocks.

### Task 5.1: Level Up System
**Time:** 1.5 hours

Implement level progression:
- XP thresholds: 100, 250, 450, 700, 1000, 1400, 1900, 2500, 3200
- On level up: HP +20, MP +10, Attack +3, Defense +2, Speed +1
- Level up announcement with audio
- Skill unlock notifications (Dark Volt II at level 3, etc.)

**Files:** `lib/player.nvgt`

**Acceptance:** Leveling works, stats increase, skills unlock

### Task 5.2: Skill Tree
**Time:** 1 hour

Add all skills:
- Dark Volt I, II, III
- Drain Life (attack + heal)
- Shadow Shield (defense buff)
- Necromantic Surge (damage buff)
- Skill requirements (level + prerequisites)

**Files:** `lib/skills.nvgt`, `data/skills.json`

**Acceptance:** All skills available at correct levels, effects work

---

## Phase 6: Boss Fight and Story Events (3-4 hours)

**Goal:** Implement Grothael boss fight and story progression.

### Task 6.1: Boss Enemy
**Time:** 1.5 hours

Create Grothael boss:
- Stats: HP=200, Attack=40/20, Defense=15, Speed=6, XP=200
- Special AI: Heavy attack every 3 turns with telegraph
- Telegraph: 1 turn warning, then heavy damage
- Boss-specific audio (footsteps, telegraph sound)

**Files:** `lib/enemy.nvgt`, `data/enemies.json`

**Acceptance:** Boss fight works, special attacks trigger correctly

### Task 6.2: Story Events and Phases
**Time:** 1.5 hours

Implement story progression:
- Phase 1: Awakening (dialogue)
- Phase 2: First encounter (tutorial combat)
- Phase 3: Exploration (random encounters)
- Phase 4: Boss fight (triggered at Grothael's Domain)
- Phase 5: Ashen Key and power up
- Track phase progress in game state

**Files:** `lib/story.nvgt`, `data/dialogue.json`

**Acceptance:** Story progresses through phases, events trigger correctly

### Task 6.3: Dialogue System
**Time:** 1 hour

Add dialogue:
- Load dialogue from JSON
- Text-to-speech using screen_reader_speak
- Dialogue at key story moments
- Navase's personality (arrogant, sarcastic)
- Skip dialogue with space key

**Files:** `lib/dialogue.nvgt`, `data/dialogue.json`

**Acceptance:** Dialogue plays at correct times, can be skipped

---

## Phase 7: Ashen Key and Power Progression (1-2 hours)

**Goal:** Implement key collection and Dark Volt upgrade.

### Task 7.1: Ashen Key Item
**Time:** 30 minutes

Create Ashen Key:
- Spawns after Grothael defeat
- Quest item (can't be dropped)
- Triggers power upgrade when collected

**Files:** `lib/inventory.nvgt`, `lib/story.nvgt`

**Acceptance:** Key appears after boss, can be collected

### Task 7.2: Dark Volt Upgrade
**Time:** 1 hour

Implement power upgrade:
- Unlock Dark Volt III (20 MP, 50 damage)
- Increase all Dark Volt damage by 50%
- Change Dark Volt sound to darker/fuller version
- Navase dialogue about power increase

**Files:** `lib/skills.nvgt`, `lib/player.nvgt`, `lib/audio.nvgt`

**Acceptance:** Dark Volt becomes stronger, new skill unlocked, audio changes

---

## Phase 8: Save/Load System (2-3 hours)

**Goal:** Implement game state persistence.

### Task 8.1: Save System
**Time:** 1.5 hours

Create save system using SQLite3:
- Database schema: saves table (slot, level, xp, hp, mp, location, equipment, inventory, phase)
- Save game method (serialize all game state)
- 3 save slots
- Save from pause menu (S key)
- Auto-save after major events

**Files:** `lib/save_system.nvgt`

**Acceptance:** Can save game, data persists to database

### Task 8.2: Load System
**Time:** 1 hour

Create load system:
- Load game method (deserialize game state)
- Restore player stats, location, inventory, equipment
- Load from main menu or pause menu
- Check if save exists before loading

**Files:** `lib/save_system.nvgt`

**Acceptance:** Can load saved game, all state restored correctly

### Task 8.3: Save/Load UI
**Time:** 30 minutes

Add save/load menus:
- Save menu: select slot, confirm save
- Load menu: show save info (level, location, timestamp), select slot
- Display "Empty Slot" for unused slots

**Files:** `ashveil_fields.nvgt`

**Acceptance:** Save/load menus work, slot info displayed

---

## Phase 9: Menus and UI Polish (2-3 hours)

**Goal:** Complete all menus and UI elements.

### Task 9.1: Main Menu
**Time:** 1 hour

Create main menu:
- New Game (start Phase 1)
- Continue (load most recent save)
- Load Game (select save slot)
- Settings
- Exit
- Menu sounds (reuse sfx/menu/)

**Files:** `ashveil_fields.nvgt`

**Acceptance:** Main menu works, all options functional

### Task 9.2: Pause Menu
**Time:** 1 hour

Create pause menu (Escape key):
- Resume
- Character Status (stats, equipment, skills)
- Inventory
- Save Game
- Load Game
- Settings
- Exit to Main Menu
- Game pauses during menu

**Files:** `ashveil_fields.nvgt`

**Acceptance:** Pause menu works, game pauses correctly

### Task 9.3: Character Status Screen
**Time:** 1 hour

Create status screen:
- Display all stats (HP, MP, Attack, Defense, Speed, Level, XP)
- Show equipped items
- List learned skills
- XP progress to next level
- Screen reader announces all info

**Files:** `lib/ui.nvgt`

**Acceptance:** Status screen displays all info correctly

---

## Phase 10: Audio Polish and Pack System (2-3 hours)

**Goal:** Complete audio implementation and pack all assets.

### Task 10.1: 3D Combat Audio
**Time:** 1.5 hours

Enhance combat audio with 3D positioning:
- Position enemies in soundscape (left, center, right for 1-3 enemies)
- Dark Volt travels from player to enemy
- Enemy attacks travel from enemy to player
- Use sound.set_position for spatial audio
- Different sounds for different damage levels

**Files:** `lib/audio.nvgt`, `lib/combat.nvgt`

**Acceptance:** Combat audio is spatial, attacks travel through soundscape

### Task 10.2: Audio Asset Creation/Collection
**Time:** 1 hour

Gather or create all audio assets:
- Dark Volt sounds (I, II, III)
- Enemy sounds (breathing, attacks, death)
- Ambient loops (wind, whispers, rumble)
- UI sounds (already have menu sounds)
- Damage sounds (light, medium, heavy)
- Victory/defeat sounds

**Files:** `sfx/` folder structure

**Acceptance:** All required audio files present

### Task 10.3: Pack File System
**Time:** 30 minutes

Create pack file for distribution:
- Update build_pack.nvgt to include all game sounds
- Generate sounds.dat
- Add #pragma embed "sounds.dat" to main file
- Test embedded pack in compiled .exe

**Files:** `build_pack.nvgt`, `ashveil_fields.nvgt`

**Acceptance:** Compiled game runs with embedded sounds

---

## Phase 11: Settings and Configuration (1-2 hours)

**Goal:** Add settings menu and configuration.

### Task 11.1: Settings System
**Time:** 1 hour

Create settings:
- Master volume (0.0-1.0)
- Music volume (0.0-1.0)
- Effects volume (0.0-1.0)
- Speech rate (for screen reader)
- Save settings to database
- Load settings on startup

**Files:** `lib/settings.nvgt`

**Acceptance:** Settings save and load, affect audio correctly

### Task 11.2: Settings Menu
**Time:** 1 hour

Create settings menu:
- Volume sliders (or +/- controls)
- Speech rate adjustment
- Reset to defaults option
- Apply changes immediately
- Accessible from main menu and pause menu

**Files:** `ashveil_fields.nvgt`

**Acceptance:** Settings menu works, changes apply correctly

---

## Phase 12: Testing and Bug Fixes (3-4 hours)

**Goal:** Comprehensive testing and polish.

### Task 12.1: Playthrough Testing
**Time:** 2 hours

Complete full playthrough:
- Start new game
- Complete tutorial combat
- Explore and level up to level 5
- Defeat Grothael boss
- Collect Ashen Key
- Test save/load at each phase
- Test all menus and UI

**Acceptance:** Full playthrough works without crashes

### Task 12.2: Bug Fixes
**Time:** 1-2 hours

Fix any bugs discovered:
- Combat issues
- Menu navigation problems
- Audio glitches
- Save/load errors
- Balance issues

**Acceptance:** All critical bugs fixed

### Task 12.3: Balance Tuning
**Time:** 1 hour

Tune game balance:
- Adjust enemy stats if too easy/hard
- Adjust XP rewards for proper pacing
- Adjust equipment stats
- Adjust skill costs and damage
- Test boss difficulty

**Acceptance:** Game is balanced and fun

---

## Implementation Order Summary

1. **Phase 1:** Core Combat Prototype (4-5 hours)
2. **Phase 2:** Skills and Combat Menu (3-4 hours)
3. **Phase 3:** Exploration and Movement (3-4 hours)
4. **Phase 4:** Equipment and Inventory (3-4 hours)
5. **Phase 5:** Leveling and Progression (2-3 hours)
6. **Phase 6:** Boss Fight and Story Events (3-4 hours)
7. **Phase 7:** Ashen Key and Power Progression (1-2 hours)
8. **Phase 8:** Save/Load System (2-3 hours)
9. **Phase 9:** Menus and UI Polish (2-3 hours)
10. **Phase 10:** Audio Polish and Pack System (2-3 hours)
11. **Phase 11:** Settings and Configuration (1-2 hours)
12. **Phase 12:** Testing and Bug Fixes (3-4 hours)

**Total Estimated Time:** 29-41 hours (average ~35 hours)

*Note: This is more realistic than the initial 20-25 hour estimate, accounting for testing and polish.*

## Key Simplifications vs Original Plan

✅ **No real-time physics** - Turn-based means no collision detection or continuous movement
✅ **No cone targeting** - Menu-based target selection
✅ **No continuous AI** - Enemies only act on their turn
✅ **Simpler movement** - Waypoint-based instead of free 3D movement
✅ **Proven formula** - Turn-based RPG is well-understood
✅ **Reusable code** - Menu system from menu_test_final.nvgt

## Next Steps

1. ✅ Review this plan with user
2. Start Phase 1: Core Combat Prototype
3. Test after each phase
4. Iterate based on feedback
5. Build incrementally to working game

## Development Notes

- Test frequently (after each task)
- Keep code modular (separate files for each system)
- Use NVGT documentation as reference
- Reuse existing menu code where possible
- Focus on audio feedback for all actions
- Make it accessible (screen reader for all info)
