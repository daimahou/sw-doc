---
Parent: "[[01 - Systems]]"
cssclasses:
  - wide-view
---

# Purpose 
Establish **reliable manual save / resume** mechanics that reinforce player choice, resource management, and sector-based progression. Save points consume a **finite resource (Data Cartridges)** to prevent overuse while still giving players the confidence to experiment and take risks.

### Status 
Core serialization pipeline in place (objects can read/write to `ISerializable`).  
Save-point prefabs, UI, and cartridge logic remain TODO.

---

## Dependencies 

| System | Why it matters |
|--------|----------------|
| **[[Input System]]** | Emits `Interact`, `Confirm`, `Cancel`, `NavigateOption` events at save terminals. |
| **[[Inventory System]]** | Supplies/consumes **Data Cartridge** items. |
| **[[UI Framework]]** | Common window prefab, modal dialogs, focus management. |
| **[[Audio Feedback]]** | Cassette insert / success chime / error buzzer SFX. |
| **[[Power Grid]]** (future) | Some terminals may require power to function. |
| **[[Checkpoint Autosave]]** (future) | Complimentary quick-resume when leaving a sector. |

---

# Core Features 

| Feature | Notes |
|---------|-------|
| **Manual Save Points** | Physical “Save Terminal” objects placed by level design. |
| **Data Cartridge Cost** | One cartridge consumed per manual save. |
| **Three Rotating Slots** | Keeps last 3 manual saves; oldest is overwritten. |
| **Sector Caption** | Slot displays level name, in-world clock (HH:MM), icon of equipped weapon. |
| **Checksum Verification** | Corrupt files automatically fallback to previous slot. |
| **Soft Lock Prevention** | Warns if saving with < 10 HP & no healing items. |
| **New Game + Resume** | After credits, final slot becomes NG+ starting point (flags reset). |

---

## UI Specifications 

### Layout 
* **Slot list** (up to 3) on left; **Save/Cancel** prompts on right. 
* Slot entry: thumbnail (256 × 144), sector name, world time, cartridge icon × count. 
* Error dialog if no cartridges in inventory (`“Insert Data Cartridge”`). 

### States 
1. **Idle** – Terminal screensaver. 
2. **Slot Select** – Player scrolling list. 
3. **Confirm Save** – “Overwrite slot #?” with cost reminder. 
4. **Saving…** – Fade + spinner (≤ 1 s ideally). 
5. **Complete** – Success chime, “Cartridge Consumed”, returns to Idle. 

### Visual Language 
* Green monochrome CRT style, scan-line shader, subtle screen wobble. 
* Flashing red cartridge icon when none available. 
* Disabled slot appears at 50 % opacity.

### Accessibility 
* Text-to-speech on focus. 
* Press **R** toggles high-contrast white-on-black mode. 
* All terminal prompts localised via string tables.

---

## Data Model 

| Asset / Class | Fields | Purpose |
|---------------|--------|---------|
| **`SaveGameHeader`** | `sectorId`, `inGameTime`, `thumbnailPNG`, `hash` | Lightweight metadata for slot listing. |
| **`SaveGameData`** | `PlayerState player`, `InventoryData inventory`, `WorldFlags flags`, `RNGSeed seed`, `float timePlayed` | Full payload written to disk. |
| **`SaveTerminalConfig` (SO)** | `terminalId`, `sectorId`, `requiresPower` | Author-time settings per prefab. |

All data is written to `persistentDataPath/Saves/slot_01.sav` (binary + LZ4). 
Header is duplicated to `slot_01.meta` to accelerate menu listing.

---

## Runtime Architecture 

```mermaid
flowchart TD
    subgraph Scene
        T(SaveTerminal)
    end
    Player -->|Interact| T
    T -->|Open| SaveMenu
    SaveMenu -->|SaveConfirmed| SaveSystem
    InventoryController -->|HasCartridge?| SaveSystem

    %% split the success / failure paths into two distinct edges
    SaveSystem -- "ok: consume cartridge & serialize" --> FileIO
    SaveSystem -- "fail: show error" --> SaveMenu

    FileIO -->|OnComplete| SaveMenu
```

## Interaction Flow (from Excalidraw Diagram)
|#|Player Action / System Check|Result|
|---|---|---|
|**1**|Walks up & presses **Interact**|Terminal wakes; enters **Slot Select**.|
|**2**|Navigate Up/Down|Highlight moves between 3 slots.|
|**3**|Press **Confirm**|Show **Confirm Save** dialog.|
|**4**|_If no cartridges_ → error dialog → return to list.||
|**5**|_If cartridges available_ → Slot header queued for overwrite.||
|**6**|Press **Confirm** again|Inventory –1 cartridge → `SaveSystem.BeginWrite()`.|
|**7**|During write|Spinner, input locked.|
|**8**|On success|Success SFX, slot list refreshes, returns to **Idle**.|

## Input Mapping (Save Terminals)
|Action|Keyboard / Mouse|Gamepad|Notes|
|---|---|---|---|
|Navigate|↑ / ↓|Left Stick / D-Pad|Cycles 3 slots.|
|Confirm|**Enter / L-Click**|**A / Cross**|Accept dialog.|
|Cancel|**Esc / RMB**|**B / Circle**|Back / Close.|

## Implementation Task Board (v 0.1)

|ID|Task|Tags|ETA|
|---|---|---|---|
|**SAVE-01**|Implement `SaveGameHeader` / `SaveGameData` serialisation|`Code`|2025-08-01|
|**SAVE-02**|Create `SaveTerminal` prefab + animation|`Art`|2025-08-02|
|**SAVE-03**|Build Save Menu UI (3-slot list, dialogs)|`UI`|2025-08-03|
|**SAVE-04**|Hook cartridge consumption via `InventoryController`|`Code`|2025-08-03|
|**SAVE-05**|Add checksum + fallback load|`Code`|2025-08-04|
|**SAVE-06**|Write unit tests: serialize, corrupt-file recovery, no-cartridge error|`Test`|2025-08-04|
|**SAVE-07**|Polish CRT shader & accessibility toggles|`UX`|2025-08-05|

---

## Definition of Done

- Save completes in ≤ 1 s on target hardware.
    
- No cartridge → clear error message; player remains in control.
    
- Corrupted file forces automatic load of previous good slot.
    
- Localisation works for all UI strings (EN, JA, FR).
    
- Unit tests pass; coverage ≥ 90 % for `SaveSystem` namespace.
    
- Zero GC allocations during idle terminal screensaver.

## Reference & Inspiration

- **Resident Evil 2 (1998)** – Ink-Ribbon limited saves.
    
- **Signalis** – CRT save terminal aesthetic.
    
- Unity Manual – _“BinaryFormatter vs. JSON for save files”_.