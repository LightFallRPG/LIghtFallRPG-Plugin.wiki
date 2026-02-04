🔮 Regions & Crystals

Regions are the foundation of LightfallRPG.

Each region contains a **Crystal Core** which determines its state.

---

## Crystal States

| State | Description |
|-----|------------|
| DORMANT | Dead land, no benefits |
| PARTIAL | Restoring, unstable |
| FULL | Fully restored, safe |

---

## regions.yml Example

```yml
regions:
  valley:
    world: world
    crystal:
      x: 100
      y: 65
      z: -200

Best Practices

    Build a visible shrine around crystals

    Keep crystals protected but reachable

    Use lighting & elevation for clarity


---

# 👹 Guardians.md

```md
# 👹 Guardians

Guardians are powerful bosses tied to regions.

---

## When Guardians Spawn
- Corruption events
- Manual admin spawn
- Quest triggers

---

## Mechanics
- Multi-phase boss
- Locked arena
- Wipe timer if abandoned
- Boss bar UI

---

## Admin Commands

/lightfall guardian spawn <region>


---

## On Defeat
✔ Region restored  
✔ Loot chest spawns  
✔ Quests progress  
✔ World stability improves