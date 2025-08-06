---
Parent: "[[01 - GDD/Levels]]"
cssclasses:
  - wide-view
tags:
  - level
  - prototype
  - tiled
---
## Purpose 
Block in the critical-path rooms of **Sector A** (hub → server room → boss arena) using *Tiled* so that designers can iterate on flow, pickup pacing and door-key loops **before** final art or lighting passes.

### Overview 
* **Design Goal** – 2 min traversal with one mandatory back-track after obtaining the *Admin Keycard*; teaches the player how locked doors & save terminals work. 
* **Scale** – 24x16 px tiles; 1 tile = ~1 m world space.
* **Grey-box Palette** – `GreyboxTiles.tsx` (dark-grey walls, blue door sockets, orange spawn). 
* **Export Pipeline** – `.tmx` → Unity via *SuperTiled2Unity* → prefab auto-adds `DoorSocket` scripts on `door_*` object layers. 
* **Core Interactions** – 
  - Door needs key ➜ shows “Locked” popup. 
  - Save terminal checks for **Data Cartridge** ➜ consumes on success. 
  - Enemy spawn test in arena to confirm navmesh.

### Dependencies
| System | Why it matters |
|--------|----------------|
| Input System | `Interact` events for doors & terminals |
| Inventory    | Validates `Keycard` & `Data Cartridge` |
| Save System  | Listens for `OnSaveRequested` |
| UI Framework | Re-uses popup window prefab |

---

## Task Board  🗒️

- [x] 13:00 - 14:00 **LVL-01** Create `GreyboxTiles.tsx` (8 walls, 4 door sockets, spawn) — *1 h · Art* ⏳ 2025-07-30 ✅ 2025-07-30
- [x] 07:00 - 08:00 **LVL-02** Install & configure **SuperTiled2Unity** import preset — *0.5 h · Code* ⏳ 2025-07-30 ✅ 2025-07-30
- [ ] 10:00 - 11:20 **LVL-03** Prefab **DoorSocket** – locked / unlocked logic + SFX — *2 h · Code* ⏳ 2025-08-03
- [ ] 11:40 - 14:20 **LVL-04** Rough-in *Sector A* layout in Tiled (`R-00`…`R-04`) — *3 h · Design* **⏳ 2025-08-03 **
- [ ] **LVL-05** Add enemy spawn & bake navmesh in Unity scene — *1 h · Design*
- [ ] **LVL-06** Record gray-box walkthrough, embed PNG in this note — *0.5 h · Team*

### Definition of Done
* Player walks from spawn to boss arena in < 2 min; no collisions mis-aligned. 
* All door sockets respond with correct lock/unlock dialogue.
* Scene loads with **zero** console errors or missing references.
* Prefab draw-calls ≤ 1500; no textures > 10 MB.
* This note updated with final map image & any open issues.

---

> **Next note** (when you switch from grey-box to art pass) can live beside this one—just follow the same *Purpose → Task Board* rhythm to keep the vault tidy.
