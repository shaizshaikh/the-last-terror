# Requirements Document: Ashveil Fields

## Introduction

Ashveil Fields is the first level of Nekroval, a narrative audio game where the player controls Navase Duskwraith, an arrogant necromancer trapped in the dimension of the dead. This level introduces core gameplay mechanics through 10 distinct phases, teaching combat, exploration, and progression systems while establishing the game's dark atmosphere and narrative tone. The level culminates in a boss fight against Grothael the Hollow and rewards the player with the Ashen Key, which strengthens their Dark Volt ability.

## Glossary

- **Game_Engine**: The NVGT (NonVisual Gaming Toolkit) engine that provides audio, UI, and game systems
- **Level_Manager**: The system responsible for managing the 10 phases of Ashveil Fields
- **Player_Character**: Navase Duskwraith, controlled by the player through keyboard input
- **Dark_Volt**: The player's primary combat ability, a weak and flickering energy attack that grows stronger with each key
- **Driftsoul**: Basic enemy type encountered in Ashveil Fields, characterized by distant breathing sounds
- **Grothael**: The boss enemy of Ashveil Fields, known as "the Hollow"
- **Ashen_Key**: The collectible item that completes the level and strengthens Dark Volt
- **Audio_System**: The 3D spatial audio system that provides environmental and combat sounds
- **Combat_System**: The system managing targeting, cooldowns, and damage for Dark Volt
- **Movement_System**: The system handling player navigation through the Fields
- **Ambient_Layer**: Background audio that creates atmosphere and provides spatial information
- **Phase**: A distinct segment of the level with specific gameplay objectives
- **Save_System**: The system for persisting player progress and game state
- **Tutorial_System**: The system for teaching mechanics during the first enemy encounter

## Requirements

### Requirement 1: Level Phase Management

**User Story:** As a player, I want to progress through distinct phases of Ashveil Fields, so that I experience a structured narrative and gameplay arc.

#### Acceptance Criteria

1. THE Level_Manager SHALL implement exactly 10 sequential phases
2. WHEN a phase completes its objectives, THE Level_Manager SHALL transition to the next phase
3. WHEN Phase 1 begins, THE Level_Manager SHALL play Navase's awakening dialogue
4. WHEN Phase 10 completes, THE Level_Manager SHALL trigger the level end sequence
5. THE Level_Manager SHALL maintain the current phase state throughout gameplay

### Requirement 2: Player Movement and Navigation

**User Story:** As a player, I want to move through Ashveil Fields using arrow keys, so that I can explore the environment and position myself during combat.

#### Acceptance Criteria

1. WHEN the player presses the up arrow key, THE Movement_System SHALL move the Player_Character forward in the facing direction
2. WHEN the player presses the down arrow key, THE Movement_System SHALL move the Player_Character backward
3. WHEN the player presses the left arrow key, THE Movement_System SHALL rotate the Player_Character counterclockwise
4. WHEN the player presses the right arrow key, THE Movement_System SHALL rotate the Player_Character clockwise
5. THE Movement_System SHALL update the Player_Character position in 3D space with X, Y, and Z coordinates
6. THE Movement_System SHALL provide position data to the Audio_System for spatial audio calculations
7. WHEN the Player_Character moves, THE Movement_System SHALL update distance traveled for step cycle calculations

### Requirement 3: Spatial Audio Environment

**User Story:** As a player, I want to hear 3D spatial audio, so that I can understand my position and orientation in Ashveil Fields through sound alone.

#### Acceptance Criteria

1. THE Audio_System SHALL use 3D spatial positioning for all environmental and combat sounds
2. WHEN Phase 2 begins, THE Audio_System SHALL play the Ashveil Fields ambient audio loop
3. THE Ambient_Layer SHALL include hollow wind sounds, ash particle sounds, and distant atmospheric effects
4. WHEN the Player_Character moves to different areas, THE Audio_System SHALL adjust ambient sound characteristics
5. THE Audio_System SHALL calculate sound panning and volume based on Player_Character position and rotation
6. WHEN Phase 6 begins, THE Audio_System SHALL reduce wind volume and stop whisper sounds
7. WHEN Phase 8 completes, THE Audio_System SHALL create total silence for 2 seconds

### Requirement 4: Dark Volt Combat Ability

**User Story:** As a player, I want to use Dark Volt to attack enemies, so that I can defeat Driftsouls and progress through the level.

#### Acceptance Criteria

1. WHEN the player presses the attack key, THE Combat_System SHALL fire Dark Volt in the Player_Character facing direction
2. THE Combat_System SHALL implement a cooldown period of 1.5 seconds between Dark Volt uses
3. WHEN Dark Volt is fired, THE Audio_System SHALL play a weak, flickering energy sound
4. WHEN Dark Volt hits a Driftsoul, THE Combat_System SHALL deal damage and remove the enemy if health reaches zero
5. THE Combat_System SHALL prevent Dark Volt firing during the cooldown period
6. WHEN Dark Volt is on cooldown, THE Audio_System SHALL play a recharge sound effect
7. THE Combat_System SHALL calculate hit detection based on Player_Character facing direction and enemy position within a 45-degree cone

### Requirement 5: Enemy Behavior and Combat

**User Story:** As a player, I want to encounter and fight Driftsouls, so that I learn the combat system and face increasing challenge.

#### Acceptance Criteria

1. WHEN Phase 3 begins, THE Level_Manager SHALL spawn exactly 1 Driftsoul at a distance of 10 units from the Player_Character
2. WHEN Phase 4 begins, THE Level_Manager SHALL spawn 2-3 Driftsouls simultaneously
3. WHEN a Driftsoul is active, THE Audio_System SHALL play distant breathing sounds that increase in volume as the enemy approaches
4. WHEN a Driftsoul reaches the Player_Character position, THE Combat_System SHALL deal damage to the Player_Character
5. WHEN all Driftsouls in a phase are defeated, THE Level_Manager SHALL transition to the next phase
6. THE Combat_System SHALL track individual Driftsoul health values
7. WHEN a Driftsoul is defeated, THE Audio_System SHALL play a dissipation sound effect

### Requirement 6: Boss Fight - Grothael the Hollow

**User Story:** As a player, I want to fight Grothael the Hollow, so that I face a challenging encounter that requires timing and positioning.

#### Acceptance Criteria

1. WHEN Phase 7 begins, THE Level_Manager SHALL spawn Grothael at coordinates determined by the level design
2. WHEN Grothael spawns, THE Audio_System SHALL play heavy, slow footstep sounds
3. THE Combat_System SHALL implement Grothael with 5 times the health of a Driftsoul
4. WHEN Grothael attacks, THE Combat_System SHALL require the Player_Character to be within 3 units
5. THE Combat_System SHALL implement a 3-second attack telegraph period before Grothael deals damage
6. WHEN the Player_Character is hit by Grothael, THE Combat_System SHALL deal 50 damage points
7. WHEN Grothael health reaches zero, THE Level_Manager SHALL transition to Phase 8
8. THE Audio_System SHALL play distinct audio cues for Grothael's attack telegraph

### Requirement 7: Ashen Key Collection and Power Progression

**User Story:** As a player, I want to collect the Ashen Key, so that I complete the level and strengthen my Dark Volt ability.

#### Acceptance Criteria

1. WHEN Phase 9 begins, THE Level_Manager SHALL spawn the Ashen_Key at Grothael's defeat location
2. WHEN the Player_Character moves within 2 units of the Ashen_Key, THE Audio_System SHALL play a quiet hum sound
3. WHEN the Player_Character collects the Ashen_Key, THE Combat_System SHALL increase Dark Volt damage by 50 percent
4. WHEN the Ashen_Key is collected, THE Audio_System SHALL change Dark Volt sound to be fuller and darker
5. WHEN the Ashen_Key is collected, THE Level_Manager SHALL play Navase's post-key dialogue
6. THE Level_Manager SHALL mark the Ashen_Key as collected in the game state

### Requirement 8: Narrative Dialogue System

**User Story:** As a player, I want to hear Navase's dialogue, so that I understand his character and the story context.

#### Acceptance Criteria

1. WHEN Phase 1 begins, THE Level_Manager SHALL play Navase's awakening dialogue through text-to-speech
2. WHEN Phase 4 completes, THE Level_Manager SHALL play Navase's arrogant commentary
3. WHEN Phase 6 begins, THE Level_Manager SHALL play Navase's pre-boss dialogue
4. WHEN Phase 9 begins, THE Level_Manager SHALL play Navase's post-key dialogue
5. WHEN Phase 10 begins, THE Level_Manager SHALL play Navase's transition dialogue
6. THE Level_Manager SHALL prevent dialogue overlap by queuing sequential dialogue lines
7. THE Level_Manager SHALL allow players to skip dialogue by pressing the space key

### Requirement 9: Save and Load System

**User Story:** As a player, I want to save and load my progress, so that I can continue playing from where I left off.

#### Acceptance Criteria

1. WHEN the player presses the save key, THE Save_System SHALL persist the current phase number to the SQLite3 database
2. WHEN the player presses the save key, THE Save_System SHALL persist Player_Character position and rotation to the database
3. WHEN the player presses the save key, THE Save_System SHALL persist Dark Volt damage level to the database
4. WHEN the player presses the save key, THE Save_System SHALL persist Ashen_Key collection status to the database
5. WHEN the player selects load from the menu, THE Save_System SHALL restore all persisted game state from the database
6. THE Save_System SHALL support multiple save slots (minimum 3 slots)
7. WHEN no save exists in a slot, THE Save_System SHALL start a new game from Phase 1

### Requirement 10: Player Health and Death

**User Story:** As a player, I want to have health that decreases when hit, so that combat has meaningful consequences.

#### Acceptance Criteria

1. THE Combat_System SHALL initialize Player_Character health to 100 points at level start
2. WHEN the Player_Character is hit by a Driftsoul, THE Combat_System SHALL reduce health by 20 points
3. WHEN the Player_Character is hit by Grothael, THE Combat_System SHALL reduce health by 50 points
4. WHEN Player_Character health reaches zero, THE Level_Manager SHALL trigger the death sequence
5. WHEN the death sequence triggers, THE Audio_System SHALL play a death sound effect
6. WHEN the death sequence completes, THE Level_Manager SHALL display a game over menu with retry and quit options
7. THE Combat_System SHALL display current health value through audio cues when the player presses the status key

### Requirement 11: Tutorial System

**User Story:** As a player, I want to receive tutorial instructions during the first enemy encounter, so that I understand how to use Dark Volt.

#### Acceptance Criteria

1. WHEN Phase 3 begins, THE Tutorial_System SHALL play an instruction message explaining the attack key
2. WHEN the player first fires Dark Volt, THE Tutorial_System SHALL play a confirmation message
3. WHEN the first Driftsoul is defeated, THE Tutorial_System SHALL play a success message
4. THE Tutorial_System SHALL disable all tutorial messages after Phase 3 completes
5. THE Tutorial_System SHALL allow players to disable tutorials through the settings menu

### Requirement 12: Main Menu Integration

**User Story:** As a player, I want to access Ashveil Fields from the main menu, so that I can start or continue my game.

#### Acceptance Criteria

1. WHEN the player selects "New Game" from the main menu, THE Level_Manager SHALL start Ashveil Fields from Phase 1
2. WHEN the player selects "Continue Game" from the main menu, THE Save_System SHALL load the most recent save file
3. WHEN the player selects "Load Game" from the main menu, THE Save_System SHALL display available save files
4. WHEN the player presses the escape key during gameplay, THE Level_Manager SHALL pause the game and display the pause menu
5. THE Level_Manager SHALL provide menu options for Save, Load, Settings, and Exit to Main Menu

### Requirement 13: Audio Accessibility

**User Story:** As a player, I want audio cues for all game events, so that I can play the game without visual information.

#### Acceptance Criteria

1. WHEN any menu item is focused, THE Audio_System SHALL play a navigation sound
2. WHEN any menu item is selected, THE Audio_System SHALL play a selection sound
3. WHEN the Player_Character takes damage, THE Audio_System SHALL play a damage sound with intensity proportional to damage amount
4. WHEN Dark Volt is ready to fire, THE Audio_System SHALL play a ready indicator sound
5. WHEN an enemy is within 5 units, THE Audio_System SHALL increase the volume of enemy breathing sounds
6. THE Audio_System SHALL provide distinct audio signatures for each enemy type
7. THE Audio_System SHALL use stereo panning to indicate enemy direction relative to Player_Character facing

### Requirement 14: Performance and Resource Management

**User Story:** As a developer, I want efficient resource management, so that the game runs smoothly on target hardware.

#### Acceptance Criteria

1. THE Game_Engine SHALL preload all Ashveil Fields audio files during level initialization
2. THE Audio_System SHALL limit simultaneous playing sounds to 16 channels
3. WHEN a sound channel is needed and all channels are in use, THE Audio_System SHALL stop the lowest priority sound
4. THE Level_Manager SHALL unload Phase 1-6 audio assets when Phase 7 begins
5. THE Game_Engine SHALL maintain a frame rate of at least 60 updates per second
6. THE Movement_System SHALL calculate delta time for frame-independent movement
7. THE Combat_System SHALL use spatial partitioning for efficient enemy distance calculations

### Requirement 15: Settings and Configuration

**User Story:** As a player, I want to adjust game settings, so that I can customize my experience.

#### Acceptance Criteria

1. THE Game_Engine SHALL provide a settings menu accessible from the main menu and pause menu
2. WHEN the player adjusts master volume, THE Audio_System SHALL apply the change to all audio channels
3. WHEN the player adjusts dialogue volume, THE Audio_System SHALL apply the change only to dialogue sounds
4. WHEN the player adjusts effects volume, THE Audio_System SHALL apply the change to combat and environmental sounds
5. THE Game_Engine SHALL persist all settings changes to a configuration file
6. THE Game_Engine SHALL load settings from the configuration file on startup
7. THE Game_Engine SHALL provide a "Reset to Defaults" option that restores all settings to initial values
