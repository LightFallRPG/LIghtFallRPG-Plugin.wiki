🚀 Quick-Start Admin Checklist

Follow these steps to get **LightfallRPG fully playable** in under 15 minutes.

---

### ✅ 1. Install Dependencies
Required:
- **PaperMC 1.21+**

Optional (recommended):
- **Citizens** – NPCs, quest givers, shops
- **Vault** – Economy & reward integration

➡ Place all plugins in `/plugins` and start the server once.

---

### ✅ 2. Create Regions & Crystals
1. Stop the server
2. Open `plugins/LightfallRPG/regions.yml`
3. Define regions:
   - Region ID
   - Crystal block location
   - Optional guardian spawn point

4. Start the server
5. Verify crystals appear in-world

**Tip:** Start with 1–2 regions for testing.

---

### ✅ 3. Configure Corruption Loop
Edit `corruption.yml`:
- Set corruption interval (recommended: 20–30 min)
- Enable/disable event types
- Configure decay severity

Restart or run:

/lightfall reload


---

### ✅ 4. Create NPCs (Optional)
Requires **Citizens**

1. Create NPC:

/npc create Elder


2. Assign role in `npc.yml`:
- Quest giver
- Shopkeeper
- Lore NPC

3. Restart server

NPCs will:
- Offer quests
- Unlock shops when regions improve
- React to corruption states

---

### ✅ 5. Setup Quests
1. Open `quests.yml`
2. Add or edit quests:
   - Region requirements
   - Objectives
   - Rewards

3. Reload:

/lightfall reload


Test with:

/quests


---

### ✅ 6. Enable Factions & Region Control
Edit `factions.yml`:
- Max faction size
- Claim rules
- Influence rates

Test:

/faction create TestFaction
/regioncontrol status


---

### ✅ 7. Spawn a Guardian (Test)
Admin test command:

/lightfall guardian spawn <regionId>


Verify:
- Arena locks
- Boss bar appears
- Region restores on defeat

---

### ✅ 8. Test Corruption Event
Force corruption:

/corruption force <regionId>


Check:
- Visual effects
- Region decay on failure
- Quest updates

---

### ✅ 9. Permissions Check
Grant players:

lightfall.use
lightfall.quests.use
lightfall.faction.use


Admins:

lightfall.admin


---

### ✅ 10. Go Live 🎉
Your world is now:
- Dynamic
- Player-driven
- Actively evolving

Monitor logs for the first hour and adjust timings if needed.