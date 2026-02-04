🔢 LightfallRPG Versioning Guide

LightfallRPG uses **Semantic Versioning**:

MAJOR.MINOR.PATCH


---

## 🟥 MAJOR Versions (X.0.0)
**When MAJOR increases:**
- Core gameplay systems change
- World data format changes
- Old configs may require updates
- Significant new mechanics added

**Examples:**
- 1.0.0 → 2.0.0 (Season system overhaul)
- 2.0.0 → 3.0.0 (World-ending event arc)

---

## 🟨 MINOR Versions (1.X.0)
**When MINOR increases:**
- New features added
- New quest/objective types
- New corruption or guardian behaviors
- Backwards compatible

**Examples:**
- 1.1.0 – New guardian phases
- 1.2.0 – New corruption events

---

## 🟩 PATCH Versions (1.0.X)
**When PATCH increases:**
- Bug fixes
- Performance improvements
- Small balance tweaks
- No config changes required

**Examples:**
- 1.0.1 – Fix guardian wipe edge case
- 1.0.2 – Optimize corruption target selection

---

## 🔐 Data Safety Policy
- Patch updates are always safe
- Minor updates may add new config options (defaults auto-applied)
- Major updates may require:
  - Config regeneration
  - One-time migration command
  - Admin confirmation

---

## 🧪 Experimental Features
Some features may be marked as:
- **Experimental**
- **Preview**
- **Disabled by default**

These are opt-in and clearly documented.

---

## 🏁 Release Philosophy
LightfallRPG prioritizes:
- Stability over speed
- Meaningful systems over gimmicks
- Long-term server health
- Clear admin control

Updates are released **when ready**, not rushed.