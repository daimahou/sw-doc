---
Parent: "[[01 - Systems]]"
cssclasses:
  - wide-view
---
# Inventory System

## Purpose 
Let the player **collect, manage, inspect, and consume** items in a clear, friction-free UI that supports survival-horror pacing (quick access, limited space) and narrative discovery (logs, diagrams, journal entries).

### Status
Initial data model and controller scripts are implemented. UI and save/load remain TODO.

## Dependencies 

| System | Why it matters                              |
|--------|---------------------------------------------|
| **[[Input System]]** | Emits `OpenInventory`, `OpenNotes`, `NavigateSlot`, `Confirm`, `Cancel`, `Inspect` events. |
| **[[Save & Load]]**  | Persists player inventory, key-item pocket, journal progress. |
| **[[UI Framework]]** | Re-uses common window prefab & navigation helpers. |
| **[[Audio Feedback]]** | Plays pickup / move / error / page-turn SFX. |
| **[[Power Grid]]** (future) | Some items may require power to use. |
| **[[Interaction System]]** | `ItemPickup` listens for `Interact` and hands off to inventory. |

---

# Core Features 

| Feature | Notes |
|---------|-------|
| **3 × 3 Grid** | Nine slots; each slot holds one **Item Stack**. |
| **Key-Item Pocket** | Unlimited list; cannot be discarded / moved. |
| **Item Inspection** | Zoom sprite, rotate (if 3D), show flavour text. |
| **Notes Journal** | Auto-creates entries when picking up logs, diagrams. |
| **Context “Use / Inspect” Quick Menu** | Pops over the selected slot (already spec’d in UI flow). |
| **Drag-&-Drop Re-order** | Mouse / controller friendly. |
| **Hot-Key Equipped Slot** | Optional; maps to quick-use in gameplay. |

---

## UI Specifications
### Layout 
* **Grid pane** left (2 × 4 for VS; shows 9 slots). 
* **Details pane** right: 
  * large icon 
  * description text (rich-text Markdown) 
  * `USE / COMBINE / DISCARD` buttons (greyed if invalid).

### States  
1. **Closed** – gameplay HUD only. 
2. **Browse** – grid navigation, game paused. 
3. **Inspect** – 2× sprite + rotate; ESC returns.

### Visual Language 
* Empty slot 25 % opacity frame. 
* **Key items** → gold border. 
* Equipped weapon → blue highlight. 
* Ammo count < 25 % → flashing red count.

### Accessibility 
* Font-scale toggle (100 % / 150 %). 
* Colour-blind-safe palette (no red-green exclusivity).
*
### Mockup

![[Inventory UI Mockup|1500]]

|State|Purpose / Notes|
|---|---|
|**GameScreen**|Normal gameplay (HUD only).|
|**InventoryBrowse**|Grid navigation — left-stick / D-pad or WASD; gameplay is paused.|
|**CommandMenu**|Context menu (`USE / INSPECT / COMBINE / DISCARD`) pops over the selected slot.|
|**ApplyItem**|Runs `TryConsume()` and fires `OnItemUsed`; returns to browse.|
|**DestroyItem**|Removes the stack, plays “Discard” SFX; returns to browse.|
|**CombineCursor**|Second-item selection; only valid targets are highlighted.|
|**ExecuteCombine**|Combines stacks (or creates a new item) then returns to browse.|


# Data Model & Scriptable Objects 

| Asset / Class | Fields | Purpose |
|---------------|--------|---------|
| **`ItemDefinition` (SO)** | `id`, `displayName`, `icon`, `itemType` (`Consumable`, `Key`, `Note`, `Ammo`, …), `stackSize`, `consumeSound`, optional `inspectSprite` / `inspectModel` | Author-time definition of an item. |
| **`ItemStack`** | `ItemDefinition def`, `int quantity` | Runtime stack kept in inventory slots. |
| **`InventoryData`** | `ItemStack[] slots = new ItemStack[9]`, `List<ItemDefinition> keyPocket`, `HashSet<string> unlockedNotes` | Serializable payload for Save & Load. |

---

# Runtime Architecture 

```mermaid
flowchart TD
    subgraph UI
        A(InventoryWindow) --> B{GridSlotViews}
        A --> C(KeyItemList)
        A --> D(NotePanel)
    end
    PlayerPickup -->|AddItem| InventoryController
    InputReader -->|Events| InventoryController
    InventoryController -->|Open/Close| A
    InventoryController -->|SaveData| SaveSystem
    InventoryController -->|OnItemUsed| GameplayEventBus
    GameplayEventBus -->|RequireItem| LPS(Locks / Puzzles / Scripts)
```

## Main Components

|MonoBehaviour|Responsibility|
|---|---|
|**`InventoryController`**|Holds `InventoryData`, opens windows, routes input, fires events `OnItemAdded/Removed/Used`.|
|**`InventorySlotView`**|UI element; shows icon, quantity, selection state, handles drag-drop.|
|**`KeyPocketView`**|Vertical list with scrolling; simple select & inspect.|
|**`NotePanel`**|Tabbed list (Logs / Clues / Diagrams); shows markdown-style rich text.|
|**`ItemPickup`**|World object with collider; references an `ItemDefinition` + quantity; listens for `Interact`.|

## Event Flow (Pick-up → Use)

1. **Player interacts** with `ItemPickup`.
    
2. `InventoryController.AddItem(def, qty)`
    
    - If stackable and slot exists → increment.*
        
    - Else find first empty slot; if none → play “Inventory Full” SFX.*
        
3. Raises `OnItemAdded(ItemDefinition, int)` for UI popup & tutorials.
    
4. **Use / Consume**  
    _Selection_ → `Use` action → `TryConsume()`  
    _If `itemType == Consumable`_ → apply effects, decrement / remove.  
    _If `itemType == Key`_ → post `OnKeyItemUsed` → puzzle listens.

![[Inventory UI Flow|1500]]

## Input Mapping (summary)

|Action|Keyboard / Mouse|Gamepad|Notes|
|---|---|---|---|
|Open Inventory|**Tab**|**View / Select**|Toggles window.|
|Open Notes|**N**|**Y / Triangle**|From gameplay or inventory.|
|Navigate Slots|**WASD / Arrows**|**Left Stick / D-Pad**|Wrap-around navigation.|
|Confirm|**Enter / L-Click**|**A / Cross**|Use / drag start.|
|Cancel / Close|**Esc / RMB**|**B / Circle**|Also drops drag if holding.|
|Inspect Hold|**Hold E**|**Hold RT / R2**|Opens inspect overlay.|

# Implementation Task Board (vs 0.2)

- [x] Implement basic inventory logic (tag::Dev) 🆔 INV-01 ✅ 2025-07-28
- [x] 09:00 - 11:00 Create UI Mockup in excalidraw (tag::UX) 🆔 INV-02 ⏳ 2025-07-28 ✅ 2025-07-29
- [x] 12:20 - 15:00 Create UI prefabs (tag::Dev) 🆔 INV-03 ⏳ 2025-07-29 ✅ 2025-07-29
- [x] 15:00 - 16:00 Create UI aseprite place greybox (tag::Art) 🆔 INV-04 ⏳ 2025-07-29 ✅ 2025-07-29
- [x] 18:20 - 21:20 Create UI Controller (tag::Code) 🆔 INV-05 ⏳ 2025-07-29 ✅ 2025-07-29
- [ ] Integrate save system (tag::Code)
- [ ] **CommandMenuView** – vertical button stack (`Use`, `Inspect`, `Combine`, `Discard`). Grey-out invalid options via `SetInteractable(bool)`. (tag::Code)
- [ ] **CombineCursorView** – second highlight rect; only valid target slots rendered with 100 % alpha. (tag::Code)
- [ ] **Command → Apply/Destroy** flows: call `TryConsume()` or `RemoveStack()`, raise `OnItemUsed` / `OnItemRemoved` events, then return to **Browse**. (tag::Code)
	- [ ] Commands can have conditions - such as being close to a door, ect...
- [ ] Find SFX to inventory Menu (tag::Art) `OnOpen`, `OnClose`, `OnMove`, `OnError`, `OnCombine`, `OnConsume`, `OnDiscard`.
- [ ] Hook up SFX hooks: `OnOpen`, `OnClose`, `OnMove`, `OnError`, `OnCombine`, `OnConsume`, `OnDiscard`. (tag::Polish)
- [ ] **Command → CombineCursor → ExecuteCombine**: 
	• Highlight valid recipients. 
	• On confirm run combine resolver, spawn new Item/Ammo; play “Combine” SFX. 
	• On cancel return to **Browse**.
- [ ] Flash quantity label red when `stack < 25 %` of max; play “Inventory Full” SFX when `AddItem` fails.(tag::Polish)
- [ ] Add tests ➊ Add/merge/overflow, ➋ Use key item, ➌ Consume, ➍ Combine, ➎ Discard, ➏ Save/Load round-trip, ➐ Invalid combine target, ➑ Inventory full, ➒ State-machine transition coverage. (tag::QA)

## Definition of Done

- Inventory opens/closes in < 150 ms; gameplay paused.
    
- All icons crisp at 1× and 2× scale; font scaling 150 % does not break layout.
    
- Controller & KB/M parity confirmed (navigation, drag-drop, inspect).
    
- Using healing item updates health UI instantly; stack decrements / slot clears.
    
- Combine (ammo + pistol) spawns new item entry with correct quantity.
    
- Device glyph swap matches controller / KB.
    
- Save ➜ quit ➜ load restores stacks identically.
    
- Runtime memory alloc/frame ≤ 0 B while inventory closed (verified on Profiler).
    
- Nine unit tests green: add, remove, merge, overflow, use key, use consumable, save, load, event broadcast.
    
- No console errors or missing-reference warnings.

# References & Inspiration

- **Resident Evil (1996)** – 6-slot tension design.
    
- **Signalis Dev Blog #4** – UI layering & inspection implementation.
    
- **Unity UI Toolkit Drag & Drop** – https://docs.unity3d.com/Manual/UIUIToolkit.html

> Once merged, link this page from the `[[01 - GDD/05 - Technical documentation.md]]` index under “Core Gameplay Systems → Inventory”.

**Key things mirrored from Movement / Input docs**

* YAML front-matter with `Parent` and optional `cssclasses: wide-view`. 
* Clear **Purpose**, **Dependencies**, **Core Features** tables. 
* Mermaid diagram for architecture (same as other docs). 
* Detailed **Data Model** & **Runtime Architecture** sections. 
* Time-boxed **Task Board** with `T-INV-##` IDs and ETA like Movement. 
* Explicit **DoD** checklist.

---