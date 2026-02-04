📜 LightfallRPG Changelog

All notable changes to this project are documented here.  
LightfallRPG follows **semantic versioning** with RPG-focused milestones.

---

## [1.0.0] — Initial Public Release
**Release type:** Major  
**Status:** Stable

### ✨ Core Systems
- Crystal-based region system with DORMANT → PARTIAL → FULL states
- Visual world changes tied to region state
- Persistent region data storage

### 👹 Guardians
- Region-bound guardian boss encounters
- Multi-phase boss logic
- Arena locking during combat
- Wipe mechanics if abandoned
- Boss bar UI
- Loot chest spawn on defeat
- Automatic region restoration on victory

### 🌑 Corruption System
- Automated corruption event loop
- Corruption target selection based on region state and faction control
- Multiple corruption event types
- Failure consequences (region decay, debuffs)
- Success rewards (stability recovery, quest progression)

### 📜 Quests
- Fully YAML-driven quest system
- Quest prerequisites and locking
- Multiple objective types:
  - Region restoration
  - Guardian defeat
  - Corruption defense
  - Exploration
  - Item collection
  - Region control
- Quest Journal GUI
- Claimable rewards + claim-all support
- NPC-based quest acceptance and turn-in

### 🧑 NPC Integration
- Citizens support
- NPC dialogue and quest-giving
- NPC shops that unlock based on region state
- NPC reactions to world progression

### ⚔ Factions & Region Control
- Player factions
- Region ownership and influence
- Contested regions
- Corruption prioritizes controlled regions
- Hooks for quests and events

### 🧠 Systems & Infrastructure
- Modular service-based architecture
- Optional dependency handling (Citizens, Vault)
- Reflection-safe integrations
- Hot-reload support for configs
- Admin commands and permissions
- Stability system foundation
- Season-ready architecture

---

## [Unreleased]
### 🔧 Planned
- Additional guardian variants
- Seasonal world progression
- Faction-specific bonuses
- Advanced corruption event types
- Player-facing map indicators
- Performance optimizations