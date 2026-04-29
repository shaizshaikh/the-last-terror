# Simplified Design: Ashveil Fields (Hero's Call Inspired)

## Research Summary: Hero's Call

Based on research of Hero's Call, a successful audio RPG by Out of Sight Games, the game features:

**Core Mechanics:**
- **Turn-based combat** (not real-time) - player selects actions from menu, then action executes
- **Experience and leveling** - defeat enemies to gain XP, level up to improve stats and gain skills
- **Character classes** - Warrior, Mage, Thief, Ranger with unique skills
- **Party system** - player + AI companions who assist in combat
- **Equipment system** - weapons and armor with stats, weight affects performance
- **Quest system** - main story + side quests for XP and gold
- **Random encounters** - enemies appear randomly while exploring
- **3D audio combat** - hear characters sprint toward enemies, projectiles travel through soundscape
- **Cinematic replay** - replay combat without menus to hear it in "real-time"
- **Scaling difficulty** - enemies scale with player level

**Navigation:**
- First-person perspective with audio radar
- Proximity tones for walls/obstacles
- Door and object detection sounds
- Beacon system for guided navigation to key locations
- Fast travel to return to town

**Key Simplifications vs Real-Time:**
- No precise aiming or timing required
- Menu-driven combat (select target, select action)
- Turn-based means accessible to all skill levels
- Can take time to think about strategy

## Simplified Ashveil Fields Design

### Core Changes from Original Design

**FROM:** Real-time movement + cone-based targeting + spatial positioning combat
**TO:** Turn-based menu combat + exploration phases + random encounters

**Benefits:**
- Much simpler to implement (no physics, no real-time collision)
- More accessible (no timing/aiming skills needed)
- Easier to balance (turn-based math is predictable)
- Proven formula (Hero's Call, classic RPGs)
- Better for narrative pacing (can control when combat happens)

### Game Structure

#### 1. Exploration Mode
- Player navigates Ashveil Fields using arrow keys
- Simple grid-based or waypoint-based movement
- Audio cues for location (wind, ash sounds, footsteps)
- Random encounter chance while moving
- Can trigger story events at specific locations

#### 2. Combat Mode (Turn-Based)
- Triggered by random encounters or story events
- Menu-driven: Select action → Select target → Execute
- Actions: Attack (Dark Volt), Defend, Use Item, Flee
- Turn order based on speed stat
- 3D audio: hear attacks travel from character to enemy
- Experience and loot rewards after victory

#### 3. Town/Hub Mode
- Safe area (no random encounters)
- Visit shops to buy equipment
- Talk to NPCs for quests and story
- Save game at inn or checkpoint
- Manage inventory and equipment

### Simplified Phase Structure

**Phase 1: Awakening**
- Navase wakes up, dialogue plays
- Tutorial: movement controls explained
- Navigate to first waypoint

**Phase 2: First Encounter (Tutorial Combat)**
- Scripted encounter with 1 Driftsoul
- Tutorial: combat menu explained
- Learn Dark Volt attack
- Victory → gain XP and level up

**Phase 3: Exploration**
- Free exploration of Ashveil Fields
- Random encounters with 1-3 Driftsouls
- Find equipment in containers
- Navase commentary at key locations

**Phase 4: Boss Encounter**
- Reach boss location (triggered by story progress or level requirement)
- Dialogue: pre-boss tension
- Boss fight: Grothael the Hollow (turn-based)
- Victory → Ashen Key obtained

**Phase 5: Power Up & Transition**
- Dark Volt upgraded (more damage, new sound)
- Navase dialogue
- Transition to next level (or end demo here)

### Character System

#### Player Stats
- **Health (HP):** 100 starting, increases per level
- **Mana (MP):** 50 starting, used for Dark Volt
- **Attack:** Affects Dark Volt damage
- **Defense:** Reduces damage taken
- **Speed:** Determines turn order in combat
- **Level:** 1-10 for Ashveil Fields
- **Experience (XP):** Gain from combat, level up at thresholds

#### Leveling System
```
Level 1: 0 XP
Level 2: 100 XP
Level 3: 250 XP
Level 4: 450 XP
Level 5: 700 XP (recommended for boss)
Level 6+: 1000, 1400, 1900, 2500, 3200 XP
```

**On Level Up:**
- HP +20
- MP +10
- Attack +3
- Defense +2
- Speed +1
- Player chooses 1 skill point to spend

#### Skills (Simplified Skill Tree)
- **Dark Volt I:** Basic attack (10 MP, 20 damage)
- **Dark Volt II:** Stronger attack (15 MP, 35 damage) - requires level 3
- **Dark Volt III:** Powerful attack (20 MP, 50 damage) - requires level 5 + Ashen Key
- **Drain Life:** Attack that heals (15 MP, 15 damage, heal 10 HP) - requires level 4
- **Shadow Shield:** Reduce damage for 3 turns (10 MP, -50% damage) - requires level 3
- **Necromantic Surge:** Boost next attack (5 MP, +100% damage) - requires level 4

### Equipment System

#### Weapon Slots
- **Main Hand:** Staff, Wand, Dagger
- **Off Hand:** Tome, Orb, Shield (if using dagger)

#### Armor Slots
- **Head:** Hood, Circlet
- **Body:** Robe, Light Armor
- **Hands:** Gloves
- **Feet:** Boots

#### Equipment Stats
- **Damage:** Weapon damage bonus
- **Defense:** Armor protection
- **Magic Power:** Increases spell damage
- **Weight:** Heavy equipment slows speed

#### Example Equipment Progression
**Starting Gear:**
- Worn Staff (Damage +5)
- Tattered Robe (Defense +3)

**Mid-Game Gear (Level 3-4):**
- Ash-Wood Staff (Damage +12, Magic Power +5)
- Traveler's Robe (Defense +8)
- Leather Gloves (Defense +2)

**Boss-Ready Gear (Level 5):**
- Necromancer's Staff (Damage +20, Magic Power +10)
- Reinforced Robe (Defense +15)
- Enchanted Gloves (Defense +5, Magic Power +3)

**Post-Key Gear:**
- Ashen Staff (Damage +30, Magic Power +15, Dark Volt +50%)
- Shadow Robe (Defense +20, Speed +5)

### Combat System (Turn-Based)

#### Combat Flow
1. **Encounter Start**
   - Screen reader announces: "Combat! 2 Driftsouls appear!"
   - 3D audio: enemy breathing sounds positioned left and right
   - Turn order calculated (player speed vs enemy speed)

2. **Player Turn**
   - Menu: Attack / Defend / Item / Flee
   - If Attack: Select skill (Dark Volt I, II, III, etc.)
   - If multi-enemy: Select target (Enemy 1, Enemy 2, etc.)
   - Action executes with 3D audio

3. **Enemy Turn**
   - Enemy AI selects action
   - Attack animation plays (breathing gets closer, impact sound)
   - Damage applied to player

4. **Repeat** until victory or defeat

#### Combat Audio Design
- **Player attacks:** Hear Dark Volt energy charge → travel through space → impact
- **Enemy attacks:** Hear enemy movement → approach → strike
- **Damage feedback:** Different sounds for light/medium/heavy damage
- **Victory:** Dissipation sound, XP gain announcement
- **Defeat:** Death sound, game over menu

#### Enemy Types

**Driftsoul (Basic Enemy)**
- HP: 30
- Attack: 15 damage
- Defense: 5
- Speed: 8
- XP Reward: 25
- Audio: Distant breathing, whisper sounds

**Driftsoul Swarm (2-3 enemies)**
- Same stats as Driftsoul
- Appears at higher encounter rates
- XP Reward: 25 each

**Grothael the Hollow (Boss)**
- HP: 200
- Attack: 40 damage (heavy attack), 20 damage (quick attack)
- Defense: 15
- Speed: 6 (slow but powerful)
- XP Reward: 200
- Audio: Heavy footsteps, ground rumble, telegraph sounds
- Special: Every 3 turns, uses heavy attack with 1-turn telegraph

### Exploration System

#### Movement
- Arrow keys: Move forward/back, turn left/right
- Space: Check current location (screen reader describes area)
- E key: Interact with objects/containers
- M key: Open map/beacon menu
- Escape: Pause menu

#### Random Encounters
- Encounter chance: 10% per step
- Increases with distance from town
- Can be avoided by using items or skills (future feature)
- Encounter rate decreases after clearing area multiple times

#### Locations in Ashveil Fields
1. **Starting Point:** Where Navase awakens
2. **Ash Plains:** Open area, light encounters
3. **Hollow Grove:** Dense area, more encounters
4. **Forgotten Graves:** Containers with loot
5. **Grothael's Domain:** Boss arena (no random encounters)

#### Containers and Loot
- Containers: Graves, crates, skeletons
- Loot: Gold, equipment, potions
- Audio cue when near container
- Random loot based on player level

### Save System (Simplified)

#### Save Points
- Save at any time outside combat (press S key)
- Auto-save after major events (level up, boss defeat)
- 3 save slots available

#### Save Data
- Player level, XP, HP, MP
- Current location
- Equipment and inventory
- Skills unlocked
- Story progress (phase number)
- Ashen Key status

### UI and Menus

#### Main Menu
- New Game
- Continue (load most recent save)
- Load Game (select save slot)
- Settings
- Exit

#### Pause Menu (During Gameplay)
- Resume
- Character Status (stats, equipment, skills)
- Inventory
- Save Game
- Load Game
- Settings
- Exit to Main Menu

#### Combat Menu
- Attack → [Skill List] → [Target List]
- Defend (reduce damage this turn)
- Item → [Item List]
- Flee (chance to escape, not available in boss fights)

#### Character Status Screen
- Screen reader announces all stats
- Equipment slots with current gear
- Skills learned
- Current XP / XP to next level

### Implementation Simplifications

**Compared to Original Design:**
- ✅ No real-time physics or collision detection
- ✅ No cone-based hit detection calculations
- ✅ No continuous enemy AI pathfinding
- ✅ No frame-rate dependent movement
- ✅ No spatial partitioning needed
- ✅ Simple turn-based math (damage - defense = result)
- ✅ Menu-driven UI (reuse menu_test_final.nvgt approach)
- ✅ Grid or waypoint movement (simpler than free movement)

**What We Keep:**
- ✅ 3D spatial audio for combat and environment
- ✅ Narrative dialogue system
- ✅ Phase-based story progression
- ✅ Equipment and leveling
- ✅ Save/load system
- ✅ Pack file for audio assets

### Estimated Complexity Reduction

**Original Design:** ~40-50 hours implementation
**Simplified Design:** ~20-25 hours implementation

**Why Simpler:**
- Turn-based combat is menu-driven (no real-time calculations)
- Grid/waypoint movement vs free 3D movement
- Random encounters vs continuous enemy spawning/AI
- Simpler hit detection (menu selection vs cone targeting)
- No need for physics engine or collision system
- Proven, well-understood RPG formula

## Next Steps

1. Confirm this simplified approach with user
2. Update requirements document for turn-based system
3. Create simplified implementation plan
4. Begin with Phase 1: Core turn-based combat prototype
5. Iterate and expand from working foundation

## References

Content rephrased for compliance with licensing restrictions:

Hero's Call demonstrates that turn-based audio RPGs can be highly successful. The game features menu-driven combat where players select actions and targets, with 3D audio providing spatial feedback. Characters gain experience from defeating enemies, level up to improve stats, and can equip various weapons and armor. The navigation system uses audio radar with proximity tones and beacon-guided pathfinding. Combat includes a cinematic replay feature that presents the battle without menu interruptions.

Source: [A Review of A Hero's Call](https://www.afb.org/aw/19/3/15113)
