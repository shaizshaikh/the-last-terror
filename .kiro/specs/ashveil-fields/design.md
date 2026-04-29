# Design Document: Ashveil Fields

## Overview

Ashveil Fields is implemented as a phase-driven audio game level using NVGT's built-in audio, UI, and game systems. The architecture separates concerns into distinct managers: Level_Manager for phase progression, Combat_System for damage and abilities, Movement_System for player navigation, and Audio_System for 3D spatial sound. The design emphasizes audio-first gameplay where all information is conveyed through sound positioning, intensity, and timing.

The level uses a state machine pattern for phase management, with each of the 10 phases representing a distinct state with entry actions, update logic, and exit conditions. Player movement leverages NVGT's basic_character_controller for physics-based navigation with 3D positioning. Combat uses a cone-based targeting system where Dark Volt fires in the player's facing direction. All audio uses NVGT's sound class with set_position for 3D spatial audio.

Key design decisions:
- **Phase-based progression** rather than open exploration ensures narrative pacing
- **3D spatial audio** as the primary information channel for navigation and combat
- **Cone-based targeting** for Dark Volt provides accessible aiming without visual precision
- **JSON serialization** for save files enables human-readable debugging
- **Cooldown-based combat** prevents button mashing and encourages tactical timing

## Architecture

### System Components

```
┌─────────────────────────────────────────────────────────────┐
│                        Game Engine (NVGT)                    │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐            │
│  │   Audio    │  │     UI     │  │  Input     │            │
│  │  (sound)   │  │  (menu)    │  │ (keyboard) │            │
│  └────────────┘  └────────────┘  └────────────┘            │
└─────────────────────────────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
┌───────▼────────┐  ┌──────▼───────┐  ┌────────▼────────┐
│ Level_Manager  │  │ Save_System  │  │ Settings_Manager│
│                │  │              │  │                 │
│ - Phase state  │  │ - JSON I/O   │  │ - Config file   │
│ - Transitions  │  │ - Game state │  │ - Volume levels │
└───────┬────────┘  └──────────────┘  └─────────────────┘
        │
        ├──────────────┬──────────────┬──────────────┐
        │              │              │              │
┌───────▼────────┐ ┌──▼──────────┐ ┌─▼────────────┐ ┌▼──────────┐
│ Movement_System│ │Combat_System│ │ Audio_System │ │Tutorial   │
│                │ │             │ │              │ │_System    │
│ - Position     │ │ - Dark Volt │ │ - 3D spatial │ │           │
│ - Rotation     │ │ - Health    │ │ - Ambience   │ │ - Messages│
│ - Controller   │ │ - Enemies   │ │ - Effects    │ │ - State   │
└────────────────┘ └─────────────┘ └──────────────┘ └───────────┘
```

### Data Flow

1. **Input → Movement**: Keyboard input updates Movement_System, which modifies player position/rotation
2. **Movement → Audio**: Position changes update Audio_System for spatial sound calculations
3. **Input → Combat**: Attack key triggers Combat_System to fire Dark Volt
4. **Combat → Audio**: Combat events trigger sound effects positioned in 3D space
5. **Phase Logic → All Systems**: Level_Manager coordinates phase transitions across all systems

### Phase State Machine

Each phase is a state with:
- **Entry**: Spawn enemies, play dialogue, adjust ambient audio
- **Update**: Check completion conditions (enemies defeated, key collected)
- **Exit**: Clean up phase-specific resources, prepare next phase

Phases are sequential and cannot be skipped except through save/load.

## Components and Interfaces

### Level_Manager

**Responsibilities:**
- Maintain current phase (1-10)
- Execute phase-specific logic
- Coordinate transitions between phases
- Trigger dialogue at appropriate times

**Interface:**
```
class Level_Manager {
  int current_phase;
  bool phase_complete;
  
  void initialize();
  void update(float delta_time);
  void transition_to_phase(int phase_number);
  void check_phase_completion();
  void trigger_dialogue(string dialogue_id);
}
```

**Phase Definitions:**
- Phase 1: Awakening (dialogue only)
- Phase 2: Ambient introduction (audio loop starts)
- Phase 3: First Driftsoul (tutorial)
- Phase 4: Multiple Driftsouls (2-3 enemies)
- Phase 5: Exploration (movement with ambient shifts)
- Phase 6: Pre-boss tension (audio changes)
- Phase 7: Grothael boss fight
- Phase 8: Post-boss silence
- Phase 9: Ashen Key collection
- Phase 10: Transition (level end)

### Movement_System

**Responsibilities:**
- Process arrow key input
- Update player position using basic_character_controller
- Calculate facing direction for combat
- Track distance traveled for step cycles

**Interface:**
```
class Movement_System {
  vector position;
  float yaw;
  basic_character_controller controller;
  
  void initialize(vector start_pos);
  void update(float delta_time);
  void process_input();
  vector get_position();
  float get_yaw();
  vector get_forward_vector();
}
```

**Movement Parameters:**
- Walk speed: 5 units/second
- Rotation speed: 90 degrees/second
- No jumping or crouching in Ashveil Fields
- Right-handed coordinate system (Z-forward, X-right, Y-up)

### Combat_System

**Responsibilities:**
- Fire Dark Volt with cooldown management
- Track player and enemy health
- Calculate hit detection using cone targeting
- Manage enemy spawning and behavior

**Interface:**
```
class Combat_System {
  float player_health;
  float dark_volt_damage;
  float dark_volt_cooldown;
  Enemy[] active_enemies;
  
  void initialize();
  void update(float delta_time);
  void fire_dark_volt(vector position, vector direction);
  bool check_hit(vector origin, vector direction, Enemy target);
  void spawn_enemy(string type, vector position);
  void damage_player(float amount);
}
```

**Combat Parameters:**
- Dark Volt cooldown: 1.5 seconds
- Dark Volt base damage: 20 points
- Dark Volt range: 15 units
- Dark Volt cone angle: 45 degrees
- Player starting health: 100 points
- Driftsoul health: 20 points
- Grothael health: 100 points
- Driftsoul damage: 20 points
- Grothael damage: 50 points

**Hit Detection Algorithm:**
```
1. Calculate vector from player to enemy
2. Calculate angle between forward vector and enemy vector
3. If angle <= 22.5 degrees (half of 45-degree cone):
   a. Calculate distance to enemy
   b. If distance <= 15 units:
      - Hit detected, apply damage
```

### Audio_System

**Responsibilities:**
- Play 3D spatial audio using sound.set_position
- Manage ambient audio layers
- Trigger combat and UI sound effects
- Adjust audio based on phase and events

**Interface:**
```
class Audio_System {
  sound ambient_loop;
  sound[] active_sounds;
  vector listener_position;
  float listener_rotation;
  
  void initialize();
  void update(vector player_pos, float player_yaw);
  void play_sound_3d(string filename, vector position);
  void play_sound_2d(string filename);
  void set_ambient_volume(float volume);
  void stop_all_sounds();
}
```

**Audio Positioning:**
- Uses sound.set_position with player as listener
- Pan step: 0.1 (moderate stereo separation)
- Volume step: 0.05 (gradual distance falloff)
- All positions in world coordinates

**Sound Categories:**
- Ambient: Looping environmental audio
- Effects: One-shot sounds (Dark Volt, footsteps, damage)
- Dialogue: Text-to-speech with screen_reader_speak
- UI: Menu navigation and selection sounds

### Enemy Class

**Responsibilities:**
- Track enemy position and health
- Move toward player
- Trigger attack when in range

**Interface:**
```
class Enemy {
  string type;
  vector position;
  float health;
  float move_speed;
  sound breathing_sound;
  
  void initialize(string enemy_type, vector spawn_pos);
  void update(float delta_time, vector player_pos);
  void take_damage(float amount);
  bool is_alive();
}
```

**Enemy Types:**

*Driftsoul:*
- Health: 20 points
- Move speed: 3 units/second
- Attack range: 2 units
- Audio: Distant breathing that increases in volume as it approaches

*Grothael:*
- Health: 100 points
- Move speed: 1.5 units/second
- Attack range: 3 units
- Attack telegraph: 3 seconds
- Audio: Heavy slow footsteps, attack telegraph sound

### Save_System

**Responsibilities:**
- Persist game state to SQLite3 database
- Load game state from SQLite3 database
- Manage multiple save slots
- Track save metadata (timestamp, playtime)

**Interface:**
```
class Save_System {
  sqlite@ db;
  
  void initialize();
  void save_game(int slot_number);
  bool load_game(int slot_number);
  bool save_exists(int slot_number);
  SaveInfo[] list_saves();
  void delete_save(int slot_number);
}
```

**Database Schema:**
```sql
CREATE TABLE saves (
  slot_number INTEGER PRIMARY KEY,
  phase INTEGER NOT NULL,
  player_x REAL NOT NULL,
  player_y REAL NOT NULL,
  player_z REAL NOT NULL,
  player_yaw REAL NOT NULL,
  player_health REAL NOT NULL,
  dark_volt_damage REAL NOT NULL,
  ashen_key_collected INTEGER NOT NULL,
  timestamp TEXT NOT NULL,
  playtime_seconds INTEGER NOT NULL
);

CREATE TABLE settings (
  key TEXT PRIMARY KEY,
  value TEXT NOT NULL
);
```

**Benefits of SQLite3:**
- No JSON parsing/serialization code needed
- Multiple save slots with simple queries
- Atomic transactions prevent corruption
- Built-in type safety and constraints
- Easy to query save metadata for UI display
- Settings and saves in same database file

### Tutorial_System

**Responsibilities:**
- Display tutorial messages during Phase 3
- Track tutorial completion state
- Allow tutorial disabling

**Interface:**
```
class Tutorial_System {
  bool enabled;
  bool attack_explained;
  bool first_kill_achieved;
  
  void initialize();
  void show_attack_tutorial();
  void show_first_kill_message();
  void disable();
}
```

## Data Models

### Player State
```
{
  position: vector (x, y, z),
  yaw: float (0-360 degrees),
  health: float (0-100),
  dark_volt_damage: float,
  dark_volt_cooldown_remaining: float,
  ashen_key_collected: bool
}
```

### Enemy State
```
{
  type: string ("driftsoul" | "grothael"),
  position: vector (x, y, z),
  health: float,
  move_speed: float,
  attack_cooldown_remaining: float,
  breathing_sound: sound handle
}
```

### Phase State
```
{
  phase_number: int (1-10),
  phase_complete: bool,
  enemies_spawned: int,
  enemies_remaining: int,
  dialogue_played: bool
}
```

### Game Settings
```
{
  master_volume: float (0.0-1.0),
  dialogue_volume: float (0.0-1.0),
  effects_volume: float (0.0-1.0),
  tutorials_enabled: bool
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Property Reflection

After analyzing all acceptance criteria, I identified the following redundancies:

**Redundant Properties:**
1. Properties 4.2 and 4.5 both test cooldown behavior - 4.5 is redundant
2. Properties 9.1-9.5 all test save/load round-trip - can be combined into one comprehensive property
3. Property 9.6 tests multiple save slots - separate property needed
4. Properties 15.5 and 15.6 both test settings persistence - can be combined into one round-trip property
5. Properties 2.1 and 2.2 test forward/backward movement - can be combined into directional movement property
6. Properties 2.3 and 2.4 test left/right rotation - can be combined into rotation property
7. Properties 10.2 and 10.3 test damage from different enemies - can be combined into damage property

**Combined Properties:**
- Movement properties (2.1-2.4) → Directional movement and rotation properties
- Save/load properties (9.1-9.5) → Single round-trip property
- Multiple save slots (9.6) → Separate independence property
- Settings properties (15.5-15.6) → Single round-trip property
- Damage properties (10.2-10.3) → Single damage application property

This results in 51 total properties while maintaining complete coverage of testable requirements.

### Correctness Properties

Property 1: Phase Transition Progression
*For any* phase state where objectives are complete, transitioning to the next phase should increment the phase number by exactly 1
**Validates: Requirements 1.2**

Property 2: Phase State Persistence
*For any* game update cycle, if no phase transition occurs, the current phase number should remain unchanged
**Validates: Requirements 1.5**

Property 3: Forward Movement Direction
*For any* player position and yaw, moving forward should change position in the direction of the forward vector calculated from the yaw
**Validates: Requirements 2.1**

Property 4: Backward Movement Direction
*For any* player position and yaw, moving backward should change position in the opposite direction of the forward vector
**Validates: Requirements 2.2**

Property 5: Rotation Changes Yaw
*For any* player yaw, rotating left should decrease yaw and rotating right should increase yaw
**Validates: Requirements 2.3, 2.4**

Property 6: Audio Position Updates with Movement
*For any* player position change, the audio system's listener position should be updated to match the new player position
**Validates: Requirements 2.6**

Property 7: Distance Tracking Increases with Movement
*For any* player position change, the distance traveled should increase by an amount equal to or greater than the magnitude of the position change
**Validates: Requirements 2.7**

Property 8: Ambient Audio Adjusts with Position
*For any* significant player position change (greater than 5 units), at least one ambient audio property should change
**Validates: Requirements 3.4**

Property 9: Spatial Audio Panning
*For any* sound positioned to the left of the player's facing direction, the audio panning should be negative (left channel louder), and for sounds to the right, panning should be positive
**Validates: Requirements 3.5**

Property 10: Dark Volt Fires in Facing Direction
*For any* player position and yaw, firing Dark Volt should create a projectile traveling in the direction of the forward vector
**Validates: Requirements 4.1**

Property 11: Dark Volt Cooldown Enforcement
*For any* Dark Volt firing, attempting to fire again within 1.5 seconds should be prevented
**Validates: Requirements 4.2**

Property 12: Dark Volt Audio Feedback
*For any* Dark Volt firing, a Dark Volt sound effect should play
**Validates: Requirements 4.3**

Property 13: Hit Detection Reduces Enemy Health
*For any* Dark Volt hit on an enemy, the enemy's health should decrease by the Dark Volt damage amount
**Validates: Requirements 4.4**

Property 14: Enemy Removal at Zero Health
*For any* enemy with health less than or equal to zero, the enemy should be removed from the active enemies list
**Validates: Requirements 4.4**

Property 15: Cooldown Audio Feedback
*For any* Dark Volt cooldown period, a recharge sound should play when the cooldown completes
**Validates: Requirements 4.6**

Property 16: Cone-Based Hit Detection
*For any* player position, yaw, and enemy position, a hit should only be detected if the angle between the forward vector and the enemy vector is less than or equal to 22.5 degrees AND the distance is less than or equal to 15 units
**Validates: Requirements 4.7**

Property 17: Enemy Audio Volume Increases with Proximity
*For any* enemy and player position, as the distance between them decreases, the volume of the enemy's breathing sound should increase
**Validates: Requirements 5.3**

Property 18: Enemy Damage on Contact
*For any* enemy within attack range of the player, the player's health should decrease by the enemy's damage amount
**Validates: Requirements 5.4**

Property 19: Phase Completion on Enemy Defeat
*For any* phase with enemies, when all enemies are defeated, the phase should be marked as complete
**Validates: Requirements 5.5**

Property 20: Enemy Defeat Audio
*For any* enemy defeat, a dissipation sound effect should play
**Validates: Requirements 5.7**

Property 21: Grothael Attack Range Requirement
*For any* Grothael attack attempt, damage should only be dealt if the player is within 3 units of Grothael
**Validates: Requirements 6.4**

Property 22: Grothael Attack Telegraph Delay
*For any* Grothael attack, at least 3 seconds should elapse between the attack telegraph sound and damage being dealt
**Validates: Requirements 6.5**

Property 23: Grothael Damage Amount
*For any* successful Grothael attack, the player's health should decrease by exactly 50 points
**Validates: Requirements 6.6**

Property 24: Grothael Telegraph Audio
*For any* Grothael attack, a telegraph sound should play before damage is dealt
**Validates: Requirements 6.8**

Property 25: Ashen Key Proximity Audio
*For any* player position within 2 units of the Ashen Key, a quiet hum sound should be playing
**Validates: Requirements 7.2**

Property 26: Ashen Key Power Increase
*For any* Ashen Key collection, Dark Volt damage should increase by 50 percent of its previous value
**Validates: Requirements 7.3**

Property 27: Ashen Key Collection State
*For any* Ashen Key collection, the game state should have ashen_key_collected set to true
**Validates: Requirements 7.6**

Property 28: Dialogue Queuing Prevents Overlap
*For any* sequence of dialogue triggers, each dialogue should complete before the next begins
**Validates: Requirements 8.6**

Property 29: Dialogue Skip Functionality
*For any* playing dialogue, pressing the space key should stop the dialogue immediately
**Validates: Requirements 8.7**

Property 30: Save/Load Round Trip Preservation
*For any* game state and save slot number, saving to that slot then loading from that slot should produce an equivalent game state with the same phase, player position, player yaw, player health, Dark Volt damage, and Ashen Key collection status
**Validates: Requirements 9.1, 9.2, 9.3, 9.4, 9.5**

Property 31: Multiple Save Slot Independence
*For any* two different save slot numbers, saving different game states to each slot should preserve both states independently without interference
**Validates: Requirements 9.6**

Property 32: Damage Reduces Player Health
*For any* damage event, the player's health should decrease by the damage amount
**Validates: Requirements 10.2, 10.3**

Property 33: Death Trigger at Zero Health
*For any* player health value, when health reaches zero or below, the death sequence should trigger
**Validates: Requirements 10.4**

Property 34: Death Audio Feedback
*For any* death sequence trigger, a death sound effect should play
**Validates: Requirements 10.5**

Property 35: Status Audio Feedback
*For any* status key press, an audio cue indicating current health should play
**Validates: Requirements 10.7**

Property 36: Tutorial Disables After Phase 3
*For any* game state where the current phase is greater than 3, tutorial messages should not play
**Validates: Requirements 11.4**

Property 37: Tutorial Settings Disable
*For any* game state where tutorials are disabled in settings, tutorial messages should not play regardless of phase
**Validates: Requirements 11.5**

Property 38: Pause Functionality
*For any* gameplay state, pressing the escape key should pause the game and display the pause menu
**Validates: Requirements 12.4**

Property 39: Menu Navigation Audio
*For any* menu item focus change, a navigation sound should play
**Validates: Requirements 13.1**

Property 40: Menu Selection Audio
*For any* menu item selection, a selection sound should play
**Validates: Requirements 13.2**

Property 41: Damage Audio Intensity
*For any* damage event, the damage sound intensity should be proportional to the damage amount
**Validates: Requirements 13.3**

Property 42: Dark Volt Ready Audio
*For any* Dark Volt cooldown completion, a ready indicator sound should play
**Validates: Requirements 13.4**

Property 43: Enemy Proximity Audio Volume
*For any* enemy within 5 units of the player, the enemy breathing sound volume should be higher than when the enemy is farther than 5 units
**Validates: Requirements 13.5**

Property 44: Enemy Direction Panning
*For any* enemy position relative to the player, the enemy audio panning should indicate the direction (left/right) of the enemy
**Validates: Requirements 13.7**

Property 45: Audio Channel Limit
*For any* attempt to play more than 16 simultaneous sounds, the audio system should not crash and should manage channels appropriately
**Validates: Requirements 14.2**

Property 46: Channel Priority Management
*For any* sound playback when all channels are in use, the lowest priority sound should be stopped to make room for the new sound
**Validates: Requirements 14.3**

Property 47: Master Volume Affects All Audio
*For any* master volume change, all playing sounds should have their volume adjusted proportionally
**Validates: Requirements 15.2**

Property 48: Dialogue Volume Isolation
*For any* dialogue volume change, only dialogue sounds should have their volume adjusted, not effects or ambient sounds
**Validates: Requirements 15.3**

Property 49: Effects Volume Isolation
*For any* effects volume change, only combat and environmental sounds should have their volume adjusted, not dialogue sounds
**Validates: Requirements 15.4**

Property 50: Settings Persistence Round Trip
*For any* settings configuration, saving then loading settings should produce an equivalent configuration with the same master volume, dialogue volume, effects volume, and tutorials enabled state
**Validates: Requirements 15.5, 15.6**

Property 51: Settings Reset to Defaults
*For any* modified settings configuration, triggering reset to defaults should restore all settings to their initial values
**Validates: Requirements 15.7**

## Error Handling

### Input Validation

**Invalid Movement Input:**
- If delta_time is negative or excessively large (> 1.0 second), clamp to reasonable values (0.016-0.1)
- If position coordinates become NaN or infinite, reset to last valid position
- If yaw exceeds 360 or becomes negative, normalize to 0-360 range

**Invalid Combat Input:**
- If Dark Volt damage becomes negative, clamp to zero
- If enemy health becomes negative, set to zero before removal
- If player health becomes negative, clamp to zero and trigger death

**Invalid Audio Input:**
- If sound file fails to load, log error and continue without sound
- If 3D position calculation fails, fall back to 2D stereo playback
- If volume values exceed 0.0-1.0 range, clamp to valid range

### Save/Load Errors

**Save Failures:**
- If database connection fails, display error message and allow retry
- If disk is full, display error and preserve game state in memory
- If transaction fails, rollback and display error
- If file permissions prevent writing, display error with instructions

**Load Failures:**
- If database file is corrupted, display error and offer new game option
- If save slot doesn't exist, display error and return to menu
- If database schema is incompatible, attempt migration or start new game
- If data types are invalid, use default values and log warning

### Audio System Errors

**Channel Exhaustion:**
- When all 16 channels are in use, stop lowest priority sound
- Priority order: UI sounds (highest) > dialogue > combat effects > ambient (lowest)
- Log warning when channel exhaustion occurs frequently

**3D Audio Calculation Errors:**
- If listener position is invalid, use last valid position
- If sound position is invalid, play sound as 2D stereo
- If distance calculation overflows, clamp to maximum audible range

### Phase Transition Errors

**Invalid Phase Transitions:**
- If phase number exceeds 10, clamp to 10 and trigger level end
- If phase number becomes negative, reset to 1
- If phase objectives cannot be determined, log error and allow manual progression

**Enemy Spawn Errors:**
- If enemy spawn position is invalid, use fallback position (10 units in front of player)
- If enemy type is unrecognized, log error and skip spawn
- If maximum enemy count is exceeded, queue spawn for later

## Testing Strategy

### Dual Testing Approach

The testing strategy employs both unit tests and property-based tests to ensure comprehensive coverage:

**Unit Tests:**
- Specific examples of phase transitions (Phase 1 → 2, Phase 9 → 10)
- Edge cases (zero health, maximum cooldown, boundary positions)
- Error conditions (invalid save files, missing audio files)
- Integration points (menu to gameplay, save/load flow)

**Property-Based Tests:**
- Universal properties across all inputs (movement, combat, audio)
- Randomized testing with 100+ iterations per property
- Comprehensive input coverage through generators
- Validation of invariants and round-trip properties

### Property-Based Testing Configuration

**Framework:** Use fast-check for JavaScript/TypeScript or Hypothesis for Python (depending on implementation language choice)

**Test Configuration:**
- Minimum 100 iterations per property test
- Each test tagged with: **Feature: ashveil-fields, Property {number}: {property_text}**
- Generators for: positions (vector), yaw (0-360), health (0-100), damage (0-100), phase (1-10)

**Example Property Test Structure:**
```
test("Property 30: Save/Load Round Trip Preservation", () => {
  // Feature: ashveil-fields, Property 30: Save/Load Round Trip Preservation
  fc.assert(
    fc.property(
      fc.record({
        phase: fc.integer({min: 1, max: 10}),
        position: fc.record({x: fc.float(), y: fc.float(), z: fc.float()}),
        yaw: fc.float({min: 0, max: 360}),
        health: fc.float({min: 0, max: 100}),
        dark_volt_damage: fc.float({min: 20, max: 100}),
        ashen_key_collected: fc.boolean()
      }),
      (game_state) => {
        const saved = save_game(game_state);
        const loaded = load_game(saved);
        return deep_equal(game_state, loaded);
      }
    ),
    { numRuns: 100 }
  );
});
```

### Unit Test Focus Areas

**Phase-Specific Behaviors:**
- Phase 1: Awakening dialogue plays
- Phase 3: Tutorial messages appear
- Phase 7: Grothael spawns correctly
- Phase 9: Ashen Key appears at correct location
- Phase 10: Level end sequence triggers

**Edge Cases:**
- Empty save file handling
- Zero health death trigger
- Maximum cooldown boundary
- 360-degree yaw wraparound
- Maximum enemy count

**Integration Tests:**
- Main menu to gameplay flow
- Pause menu functionality
- Settings persistence across sessions
- Save/load during different phases
- Audio system initialization

### Test Data Generators

**Position Generator:**
```
generate_position() → vector {x: -100 to 100, y: 0, z: -100 to 100}
```

**Yaw Generator:**
```
generate_yaw() → float {0 to 360}
```

**Enemy Generator:**
```
generate_enemy(type) → Enemy {
  type: "driftsoul" | "grothael",
  position: generate_position(),
  health: type === "driftsoul" ? 20 : 100
}
```

**Game State Generator:**
```
generate_game_state() → {
  phase: 1 to 10,
  player_position: generate_position(),
  player_yaw: generate_yaw(),
  player_health: 0 to 100,
  dark_volt_damage: 20 to 100,
  ashen_key_collected: boolean
}
```

### Coverage Goals

- **Property Tests:** 51 properties with 100+ iterations each = 5100+ test cases
- **Unit Tests:** ~30 specific examples and edge cases
- **Integration Tests:** ~10 end-to-end flows
- **Total Coverage:** All 15 requirements with multiple test approaches

### Continuous Testing

- Run property tests on every commit
- Run full test suite before merging to main branch
- Monitor test execution time (target: < 30 seconds for full suite)
- Track property test failure rates to identify flaky tests
