# Implementation Plan: Ashveil Fields

## Overview

This document outlines the step-by-step implementation plan for Ashveil Fields Level 1. The plan is organized into phases that build incrementally on existing code (`demo_game.nvgt`, `menu_test_final.nvgt`, `build_pack.nvgt`) and follows a bottom-up approach: core systems first, then gameplay features, then polish.

## Implementation Phases

### Phase 1: Core Infrastructure (Foundation)
**Goal:** Set up the basic game structure and core systems that everything else depends on.

#### Task 1.1: Project Structure Setup
- Create `ashveil_fields.nvgt` as main game file
- Create `lib/` folder for reusable classes
- Create `data/` folder for game data (dialogue, phase configs)
- Set up pack file structure for all audio assets

**Files Created:**
- `ashveil_fields.nvgt`
- `lib/vector3.nvgt` (3D vector math utilities)
- `lib/game_state.nvgt` (game state data structure)
- `data/dialogue.json` (all Navase dialogue lines)
- `data/phases.json` (phase configuration data)

**Acceptance:** Project structure exists, files compile without errors

#### Task 1.2: Vector3 Math Library
- Implement vector3 class with x, y, z properties
- Add vector operations: add, subtract, multiply, normalize
- Add distance calculation
- Add angle_between calculation for cone targeting
- Add forward_vector_from_yaw for movement

**Files Modified:**
- `lib/vector3.nvgt`

**Acceptance:** Vector math operations work correctly, unit tests pass

#### Task 1.3: Game State Management
- Create game_state class to hold all game data
- Implement player state (position, yaw, health, dark_volt_damage)
- Implement phase state (current_phase, phase_complete)
- Implement key collection state (ashen_key_collected)

**Files Modified:**
- `lib/game_state.nvgt`

**Acceptance:** Game state can be created, modified, and accessed

---

### Phase 2: Movement System
**Goal:** Get player movement working with 3D positioning and rotation.

#### Task 2.1: Basic Character Controller Integration
- Integrate NVGT's basic_character_controller
- Implement forward/backward movement with arrow keys
- Implement left/right rotation with arrow keys
- Calculate delta_time for frame-independent movement

**Files Modified:**
- `lib/movement_system.nvgt`
- `ashveil_fields.nvgt`

**Acceptance:** Player can move and rotate smoothly, position updates correctly

#### Task 2.2: Movement Audio Feedback
- Add footstep sound cycling based on distance traveled
- Use existing `sfx/footsteps/grave.ogg` from demo
- Calculate step cycle (play sound every 2 units traveled)

**Files Modified:**
- `lib/movement_system.nvgt`

**Acceptance:** Footsteps play at regular intervals during movement

---

### Phase 3: Audio System
**Goal:** Implement 3D spatial audio for all game sounds.

#### Task 3.1: Audio System Core
- Create audio_system class
- Implement 3D sound positioning using sound.set_position
- Set up listener position/rotation updates
- Implement sound channel management (16 channel limit)

**Files Modified:**
- `lib/audio_system.nvgt`

**Acceptance:** Sounds play in 3D space with correct panning and volume

#### Task 3.2: Ambient Audio Layer
- Create ambient audio loop for Ashveil Fields
- Implement ambient volume control
- Add ambient audio variations for different areas
- Implement wind and ash particle sounds

**Files Modified:**
- `lib/audio_system.nvgt`
- `sfx/ambient/ashveil_wind.ogg` (placeholder or generated)

**Acceptance:** Ambient audio plays continuously, adjusts with player position

#### Task 3.3: Audio Pack Integration
- Update `build_pack.nvgt` to include all Ashveil Fields sounds
- Integrate pack loading into audio_system
- Add fallback for development (load from files) vs distribution (embedded pack)

**Files Modified:**
- `build_pack.nvgt`
- `lib/audio_system.nvgt`

**Acceptance:** All sounds load from pack file, embedded pack works when compiled

---

### Phase 4: Combat System - Dark Volt
**Goal:** Implement the player's primary attack ability.

#### Task 4.1: Dark Volt Firing Mechanic
- Implement Dark Volt firing on attack key press
- Calculate firing direction from player yaw
- Add cooldown timer (1.5 seconds)
- Play Dark Volt sound effect

**Files Modified:**
- `lib/combat_system.nvgt`
- `ashveil_fields.nvgt`

**Acceptance:** Dark Volt fires in facing direction, cooldown prevents rapid firing

#### Task 4.2: Cone-Based Hit Detection
- Implement cone targeting algorithm (45-degree cone, 15 unit range)
- Calculate angle between forward vector and enemy vector
- Check distance to enemy
- Return hit/miss result

**Files Modified:**
- `lib/combat_system.nvgt`

**Acceptance:** Hit detection works correctly for enemies in cone, misses outside cone

#### Task 4.3: Dark Volt Audio Feedback
- Add weak/flickering sound for initial Dark Volt
- Add recharge sound when cooldown completes
- Add ready indicator sound

**Files Modified:**
- `lib/combat_system.nvgt`
- `lib/audio_system.nvgt`

**Acceptance:** All Dark Volt audio cues play at correct times

---

### Phase 5: Enemy System
**Goal:** Implement enemy spawning, behavior, and combat.

#### Task 5.1: Enemy Base Class
- Create enemy class with position, health, type
- Implement enemy movement toward player
- Add enemy audio (breathing sounds)
- Implement enemy removal on death

**Files Modified:**
- `lib/enemy.nvgt`

**Acceptance:** Enemies can be spawned, move toward player, play sounds

#### Task 5.2: Driftsoul Implementation
- Set Driftsoul stats (20 health, 3 units/sec speed, 2 unit attack range)
- Implement breathing sound that increases with proximity
- Implement attack behavior (20 damage on contact)
- Add dissipation sound on death

**Files Modified:**
- `lib/enemy.nvgt`

**Acceptance:** Driftsouls behave correctly, audio works, damage player on contact

#### Task 5.3: Grothael Boss Implementation
- Set Grothael stats (100 health, 1.5 units/sec speed, 3 unit attack range)
- Implement heavy footstep sounds
- Implement attack telegraph (3 second delay, 50 damage)
- Add telegraph audio cue

**Files Modified:**
- `lib/enemy.nvgt`

**Acceptance:** Grothael behaves correctly, telegraph system works, audio plays

---

### Phase 6: Phase Management System
**Goal:** Implement the 10-phase progression system.

#### Task 6.1: Level Manager Core
- Create level_manager class
- Implement phase state machine (1-10)
- Add phase transition logic
- Implement phase completion checking

**Files Modified:**
- `lib/level_manager.nvgt`

**Acceptance:** Phases transition correctly, state is maintained

#### Task 6.2: Phase-Specific Logic
- Implement Phase 1: Awakening dialogue
- Implement Phase 2: Ambient audio start
- Implement Phase 3: First Driftsoul spawn + tutorial
- Implement Phase 4: Multiple Driftsouls (2-3)
- Implement Phase 5: Exploration period
- Implement Phase 6: Pre-boss audio changes
- Implement Phase 7: Grothael boss fight
- Implement Phase 8: Post-boss silence
- Implement Phase 9: Ashen Key spawn and collection
- Implement Phase 10: Transition sequence

**Files Modified:**
- `lib/level_manager.nvgt`
- `data/phases.json`

**Acceptance:** All 10 phases work correctly with proper transitions

---

### Phase 7: Dialogue System
**Goal:** Implement Navase's dialogue delivery.

#### Task 7.1: Dialogue Manager
- Create dialogue_manager class
- Load dialogue from `data/dialogue.json`
- Implement text-to-speech using screen_reader_speak
- Add dialogue queuing to prevent overlap
- Implement skip functionality (space key)

**Files Modified:**
- `lib/dialogue_manager.nvgt`
- `data/dialogue.json`

**Acceptance:** Dialogue plays at correct times, can be skipped, doesn't overlap

#### Task 7.2: Phase-Specific Dialogue Integration
- Add Phase 1 awakening dialogue
- Add Phase 4 post-swarm commentary
- Add Phase 6 pre-boss dialogue
- Add Phase 9 post-key dialogue
- Add Phase 10 transition dialogue

**Files Modified:**
- `lib/level_manager.nvgt`
- `data/dialogue.json`

**Acceptance:** All dialogue triggers at correct phase moments

---

### Phase 8: Tutorial System
**Goal:** Teach players the combat mechanics during Phase 3.

#### Task 8.1: Tutorial Manager
- Create tutorial_system class
- Implement tutorial message display
- Track tutorial completion state
- Add settings integration for tutorial disable

**Files Modified:**
- `lib/tutorial_system.nvgt`

**Acceptance:** Tutorial messages display correctly, can be disabled

#### Task 8.2: Phase 3 Tutorial Integration
- Add attack key explanation message
- Add first Dark Volt confirmation message
- Add first kill success message
- Disable tutorials after Phase 3

**Files Modified:**
- `lib/tutorial_system.nvgt`
- `lib/level_manager.nvgt`

**Acceptance:** Tutorial guides player through first combat, then disables

---

### Phase 9: Player Health and Death
**Goal:** Implement health system and death handling.

#### Task 9.1: Health System
- Add player health tracking (100 starting health)
- Implement damage application from enemies
- Add damage audio feedback (intensity proportional to damage)
- Implement status key for health check

**Files Modified:**
- `lib/combat_system.nvgt`
- `lib/game_state.nvgt`

**Acceptance:** Health decreases on damage, audio feedback works, status key reports health

#### Task 9.2: Death System
- Implement death trigger at zero health
- Add death sound effect
- Create game over menu (retry, quit options)
- Implement retry functionality (restart from Phase 1)

**Files Modified:**
- `lib/combat_system.nvgt`
- `lib/level_manager.nvgt`

**Acceptance:** Death triggers correctly, game over menu works, retry restarts level

---

### Phase 10: Save/Load System
**Goal:** Implement game state persistence using SQLite3.

#### Task 10.1: Database Setup
- Create save_system class
- Initialize SQLite3 database connection
- Create saves table schema
- Create settings table schema

**Files Modified:**
- `lib/save_system.nvgt`

**Acceptance:** Database initializes correctly, tables created

#### Task 10.2: Save Functionality
- Implement save_game method (persist all game state)
- Support multiple save slots (3 minimum)
- Add timestamp and playtime tracking
- Implement atomic transactions

**Files Modified:**
- `lib/save_system.nvgt`

**Acceptance:** Game state saves correctly to database, multiple slots work

#### Task 10.3: Load Functionality
- Implement load_game method (restore all game state)
- Add save existence checking
- Implement save metadata display (timestamp, playtime)
- Add error handling for corrupted saves

**Files Modified:**
- `lib/save_system.nvgt`

**Acceptance:** Game state loads correctly, error handling works

#### Task 10.4: Save/Load UI Integration
- Add save option to pause menu
- Add load option to main menu
- Display save slot information
- Implement save slot selection

**Files Modified:**
- `ashveil_fields.nvgt`
- `lib/level_manager.nvgt`

**Acceptance:** Save/load accessible from menus, UI displays save info

---

### Phase 11: Settings System
**Goal:** Implement game settings and configuration.

#### Task 11.1: Settings Manager
- Create settings_manager class
- Load settings from database
- Implement volume controls (master, dialogue, effects)
- Add tutorial enable/disable setting

**Files Modified:**
- `lib/settings_manager.nvgt`

**Acceptance:** Settings load and save correctly

#### Task 11.2: Settings Menu
- Create settings menu UI using menu.nvgt
- Add volume sliders (or increment/decrement controls)
- Add tutorial toggle
- Add reset to defaults option
- Integrate with main menu and pause menu

**Files Modified:**
- `lib/settings_manager.nvgt`
- `ashveil_fields.nvgt`

**Acceptance:** Settings menu works, changes persist, reset works

#### Task 11.3: Volume Application
- Apply master volume to all audio channels
- Apply dialogue volume to dialogue sounds only
- Apply effects volume to combat and environmental sounds
- Update audio system to respect volume settings

**Files Modified:**
- `lib/audio_system.nvgt`
- `lib/settings_manager.nvgt`

**Acceptance:** Volume controls affect correct audio channels

---

### Phase 12: Main Menu Integration
**Goal:** Create main menu and integrate with gameplay.

#### Task 12.1: Main Menu
- Create main menu using menu.nvgt (reuse menu_test_final.nvgt approach)
- Add menu options: New Game, Continue, Load Game, Settings, Exit
- Integrate menu sounds from `sfx/menu/`
- Implement menu navigation

**Files Modified:**
- `ashveil_fields.nvgt`

**Acceptance:** Main menu displays, navigation works, sounds play

#### Task 12.2: Menu Flow Integration
- Implement New Game → start Phase 1
- Implement Continue → load most recent save
- Implement Load Game → display save slots
- Implement Settings → open settings menu
- Implement Exit → close game

**Files Modified:**
- `ashveil_fields.nvgt`

**Acceptance:** All menu options work correctly, flow is smooth

#### Task 12.3: Pause Menu
- Create pause menu (Save, Load, Settings, Resume, Exit to Main Menu)
- Implement pause on escape key
- Pause game logic during menu
- Resume game on menu close

**Files Modified:**
- `ashveil_fields.nvgt`
- `lib/level_manager.nvgt`

**Acceptance:** Pause menu works, game pauses correctly, resume works

---

### Phase 13: Ashen Key and Power Progression
**Goal:** Implement key collection and Dark Volt upgrade.

#### Task 13.1: Ashen Key Spawning
- Spawn Ashen Key at Grothael defeat location (Phase 9)
- Add proximity hum sound (2 unit range)
- Implement collection trigger

**Files Modified:**
- `lib/level_manager.nvgt`

**Acceptance:** Key spawns correctly, hum plays, collection works

#### Task 13.2: Dark Volt Upgrade
- Increase Dark Volt damage by 50% on key collection
- Change Dark Volt sound to fuller/darker version
- Update game state with key collection status

**Files Modified:**
- `lib/combat_system.nvgt`
- `lib/game_state.nvgt`

**Acceptance:** Dark Volt becomes stronger, sound changes, state updates

---

### Phase 14: Polish and Optimization
**Goal:** Optimize performance and add final polish.

#### Task 14.1: Performance Optimization
- Implement spatial partitioning for enemy distance calculations
- Optimize audio channel management
- Add frame rate monitoring (target 60 FPS)
- Implement delta time clamping

**Files Modified:**
- `lib/combat_system.nvgt`
- `lib/audio_system.nvgt`
- `ashveil_fields.nvgt`

**Acceptance:** Game runs at 60 FPS, no performance issues

#### Task 14.2: Audio Polish
- Add audio priority system for channel management
- Implement audio ducking (lower ambient during dialogue)
- Add reverb or environmental effects
- Fine-tune 3D audio parameters (pan_step, volume_step)

**Files Modified:**
- `lib/audio_system.nvgt`

**Acceptance:** Audio sounds polished, no channel exhaustion issues

#### Task 14.3: Error Handling
- Add error handling for all file operations
- Implement graceful degradation for missing audio files
- Add error messages for save/load failures
- Implement input validation throughout

**Files Modified:**
- All lib files

**Acceptance:** Game handles errors gracefully, no crashes

---

### Phase 15: Testing and Bug Fixes
**Goal:** Comprehensive testing and bug fixing.

#### Task 15.1: Unit Testing
- Write unit tests for vector math
- Write unit tests for hit detection
- Write unit tests for save/load round-trip
- Write unit tests for phase transitions

**Files Created:**
- `tests/test_vector3.nvgt`
- `tests/test_combat.nvgt`
- `tests/test_save_load.nvgt`
- `tests/test_phases.nvgt`

**Acceptance:** All unit tests pass

#### Task 15.2: Integration Testing
- Test full playthrough from Phase 1 to Phase 10
- Test save/load at each phase
- Test death and retry
- Test settings persistence

**Acceptance:** Full playthrough works without issues

#### Task 15.3: Bug Fixing
- Fix any bugs discovered during testing
- Address edge cases
- Optimize problem areas

**Acceptance:** All known bugs fixed

---

## Implementation Order Summary

1. **Phase 1:** Core Infrastructure (project structure, vector math, game state)
2. **Phase 2:** Movement System (character controller, footsteps)
3. **Phase 3:** Audio System (3D spatial audio, ambient, pack integration)
4. **Phase 4:** Combat System - Dark Volt (firing, hit detection, audio)
5. **Phase 5:** Enemy System (base class, Driftsoul, Grothael)
6. **Phase 6:** Phase Management (level manager, 10 phases)
7. **Phase 7:** Dialogue System (dialogue manager, phase integration)
8. **Phase 8:** Tutorial System (tutorial manager, Phase 3 integration)
9. **Phase 9:** Health and Death (health system, death handling)
10. **Phase 10:** Save/Load System (database, save/load, UI)
11. **Phase 11:** Settings System (settings manager, menu, volume)
12. **Phase 12:** Main Menu (main menu, pause menu, flow)
13. **Phase 13:** Ashen Key (spawning, collection, upgrade)
14. **Phase 14:** Polish (optimization, audio polish, error handling)
15. **Phase 15:** Testing (unit tests, integration tests, bug fixes)

## Dependencies Between Phases

- **Phase 2** depends on **Phase 1** (needs vector math and game state)
- **Phase 3** depends on **Phase 1** (needs game state for listener position)
- **Phase 4** depends on **Phase 1, 2, 3** (needs movement for direction, audio for sounds)
- **Phase 5** depends on **Phase 1, 3, 4** (needs vector math, audio, combat system)
- **Phase 6** depends on **Phase 5** (needs enemies for phase objectives)
- **Phase 7** depends on **Phase 3, 6** (needs audio system and phase manager)
- **Phase 8** depends on **Phase 6** (needs phase manager for Phase 3 integration)
- **Phase 9** depends on **Phase 4, 5** (needs combat system and enemies)
- **Phase 10** depends on **Phase 1** (needs game state structure)
- **Phase 11** depends on **Phase 3** (needs audio system for volume controls)
- **Phase 12** depends on **Phase 6, 10, 11** (needs level manager, save system, settings)
- **Phase 13** depends on **Phase 4, 6** (needs combat system and phase manager)
- **Phase 14** depends on **all previous phases** (optimization and polish)
- **Phase 15** depends on **all previous phases** (testing everything)

## Estimated Timeline

- **Phase 1:** 2-3 hours
- **Phase 2:** 1-2 hours
- **Phase 3:** 3-4 hours
- **Phase 4:** 2-3 hours
- **Phase 5:** 4-5 hours
- **Phase 6:** 3-4 hours
- **Phase 7:** 2-3 hours
- **Phase 8:** 1-2 hours
- **Phase 9:** 2-3 hours
- **Phase 10:** 4-5 hours
- **Phase 11:** 2-3 hours
- **Phase 12:** 2-3 hours
- **Phase 13:** 1-2 hours
- **Phase 14:** 3-4 hours
- **Phase 15:** 4-6 hours

**Total Estimated Time:** 36-51 hours

## Next Steps

1. Review this implementation plan with the user
2. Confirm approach and priorities
3. Begin with Phase 1: Core Infrastructure
4. Implement incrementally, testing after each phase
5. Iterate based on feedback and testing results

## Notes

- Each phase builds on previous phases
- Testing should occur after each phase completion
- Audio assets may need to be created or sourced during implementation
- NVGT documentation should be referenced frequently
- Existing code (`demo_game.nvgt`, `menu_test_final.nvgt`) provides working examples to reference
