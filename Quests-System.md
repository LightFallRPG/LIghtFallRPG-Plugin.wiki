📜 Quests System

Quests guide players through LightfallRPG's systems.

---

## Features
- YAML-driven
- NPC-based acceptance
- GUI quest journal
- Locked & repeatable quests
- Claimable rewards

---

## Player Command

/quests

`# =========================================================
# LightfallRPG — QUEST TEMPLATE (FULLY COMMENTED)
# =========================================================
# This file defines ALL quests for the server.
# Each quest is uniquely identified by its ID (key).
# =========================================================

quests:

  example_quest_id:
    # Display name shown in the quest journal
    name: "Example Quest Name"

    # Description shown in the quest GUI
    # Supports multiple lines
    description:
      - "This is the first line of description."
      - "This is the second line."

    # Optional: restrict quest to a region
    # Use "any" to allow global completion
    region: "valley"

    # Optional: NPC name (Citizens NPC)
    # Player must interact with this NPC to accept/turn in
    npc: "Elder"

    # List of quest IDs that must be completed first
    prerequisites:
      - previous_quest_id

    # Can this quest be repeated?
    repeatable: false

    # =====================================================
    # OBJECTIVES
    # =====================================================
    # A quest can have ONE or MULTIPLE objectives
    # All objectives must be completed
    # =====================================================
    objectives:

      # -----------------------------------------
      # Restore a region to a specific crystal state
      # -----------------------------------------
      - type: restore_region
        region: "valley"
        state: PARTIAL   # PARTIAL or FULL

      # -----------------------------------------
      # Defeat the guardian of a region
      # -----------------------------------------
      - type: defeat_guardian
        region: "valley"

      # -----------------------------------------
      # Successfully defend a corruption event
      # -----------------------------------------
      - type: corruption_defended
        region: "forest"
        amount: 1   # optional, defaults to 1

      # -----------------------------------------
      # Visit a specific location (exploration quest)
      # -----------------------------------------
      - type: visit_location
        world: "world"
        x: 120
        y: 64
        z: -340
        radius: 5   # player must enter this radius

      # -----------------------------------------
      # Collect a custom quest item
      # -----------------------------------------
      - type: collect_item
        item: "LIGHTFALL_SHARD"
        amount: 5

      # -----------------------------------------
      # Claim or control a region via faction system
      # -----------------------------------------
      - type: region_control
        region: "valley"

      # -----------------------------------------
      # Generic kill objective
      # -----------------------------------------
      - type: kill_entity
        entity: ZOMBIE
        amount: 10

    # =====================================================
    # REWARDS
    # =====================================================
    # Rewards are granted when the quest is CLAIMED
    # =====================================================
    rewards:

      # -----------------------------------------
      # Vault money reward
      # -----------------------------------------
      - type: money
        amount: 250

      # -----------------------------------------
      # Reputation reward
      # -----------------------------------------
      - type: reputation
        faction: "Lightfall"
        amount: 15

      # -----------------------------------------
      # Give a custom quest item
      # -----------------------------------------
      - type: item
        item: "LIGHTFALL_CORE"
        amount: 1

      # -----------------------------------------
      # Give vanilla items
      # -----------------------------------------
      - type: vanilla_item
        material: DIAMOND
        amount: 3

      # -----------------------------------------
      # Give a cosmetic title (if enabled)
      # -----------------------------------------
      - type: title
        name: "Crystal Guardian"

      # -----------------------------------------
      # Execute a command as console
      # -----------------------------------------
      - type: command
        command: "give %player% minecraft:netherite_ingot 1"
`