---
Parent: "[[01 - Systems]]"
---
## Purpose

Let the player **use, pick-up, inspect, or manipulate** world objects with a single “Interact” action, while providing clear prompts and avoiding accidental activation.  
The system must be generic enough to drive:

- Item pick-ups (ammo, key items, notes)
    
- Doors / levers / switches
    
- Puzzle sockets (place emblem, insert fuse)
    
- Contextual push / pull mode
    
- Environmental flavour (examine corpse → text pop-up)
    

It sits between the **Input** layer (receives `Interact` press from `IInputReader`) and individual gameplay objects that implement an **IInteractable** contract.

---

## Core Concepts

### `IInteractable` Interface

```cs
public interface IInteractable
{
    void OnFocus(PlayerInteractor who);   // highlight, show prompt
    void OnLoseFocus(PlayerInteractor who);
    void Interact(PlayerInteractor who);  // called on button press
    bool CanInteract(PlayerInteractor who); // optional gating check
}
```

### 3. Prompt / Highlight

- Simple Canvas element anchored above player (or above target) showing “E” / game-pad glyph + optional verb (“Pick Up”, “Open”).
    
- Appears when at least one interactable is in focus; hides instantly when none valid.

### 4. Blocking rules

- If **UI-Engage clutch** is active (`uiMode == true`) the interactor is disabled (prevents mixing UI and world interactions).
    
- If player is running, optional rule: ignore interaction unless speed < threshold (classic RE vibe).

# Technical Flow

![[Interaction Graph]]


### Candidate resolution

- Use `Physics2D.OverlapCircle` (or maintained trigger list)
    
- Sort by:
    
    1. **Facing cone** (±45° of player forward)
        
    2. Distance
        
    3. Custom priority flag (e.g. doors > flavour inspect)

## Definition of Done

- [x] 12:00 - 13:40 Player can interact with **at least four prototype objects**: ⏳ 2025-07-31 ✅ 2025-07-31
	- Door, Pick-up, Note pickup (text popup).
- [ ] Add levers
        
- [x] Prompt appears only when actionable; disappears instantly on step back / rotate away. ✅ 2025-07-29
    
- [x] No interaction possible while `uiMode` clutch held. ✅ 2025-07-29
    
- [x] Cannot trigger two interactables with single press. ✅ 2025-07-29
    
- [x] Works with keyboard or game-pad (glyph swaps). ✅ 2025-07-29
    
- [ ] Position & state of interactables persist after Save/Load (if object tracks its own state).
    
- [x] Interact prompt appears only when in range, hides instantly when out. ✅ 2025-07-29

## Tasks (back-of-the-napkin)

1. **PlayerInteractor component**
    
    - collider setup, list maintenance, candidate resolution.
        
2. **Interface + BaseInteractable**
    
    - create abstract `BaseInteractable` implementing default focus visuals.
        
3. **Door, Pickup, Lever prototypes**
    
    - quick scripts deriving from `BaseInteractable`.
        
4. **Prompt UI prefab**
    
    - glyph swap via input-device detector.
        
5. **Hook into SaveSystem**
    
    - e.g. door remembers `isUnlocked`.
        
6. **QA pass**
    
    - edge cases: overlapping two interactables, run-by spamming, clutch held.


## Minimal Art / Audio

- Prompt glyphs (reuse from Input doc).
    
- Optional outline/highlight sprite for focused object.
    
- “Pickup” & “Door open” SFX (placeholder OK).
    

_No other art required to prototype functionality._

## Tasks

- [x] 16:20 - 16:50 Document [[Interaction System]] ⏳ 2025-07-27 ✅ 2025-07-27
- [x] 18:20 - 18:50 Break down tasks - including Art for [[Interaction System]] ⏳ 2025-07-27 ✅ 2025-07-27
- [x] 15:40 - 16:40 Implement basic Interaction system ⏳ 2025-07-28 ✅ 2025-07-29
- [x] 16:00 - 17:00 Create interaction prompt placeholder glyphs UI elements ⏳ 2025-07-29 ✅ 2025-07-29
- [x] 17:00 - 17:40 Create simple pickup VFX ⏳ 2025-07-29 ✅ 2025-07-29
- [x] 17:40 - 18:20 Create simple pickup prefab ⏳ 2025-07-29 ✅ 2025-07-29
- [x] 14:00 - 15:20 QA: Check [[Interaction System]] is complete ⏳ 2025-07-31 ✅ 2025-08-02