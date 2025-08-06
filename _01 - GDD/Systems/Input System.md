---
Parent: "[[01 - Systems]]"
cssclasses:
  - wide-view
---
# Purpose
Enable the player to control the player character and interact with the UI

## References
- [Game Controls And UI](https://www.youtube.com/watch?v=Pi3bI-YghF0&t=1s&ab_channel=git-amend)

## Input System — Technical Task Board

### Goal

Create a **modular, device-agnostic** input layer that

1. exposes clean gameplay events (`Move`, `Run`, `Interact`, `Attack`, `UI Engage`)
    
2. separates **Gameplay** vs **UI** action maps (no double-fires)
    
3. works with mouse + keyboard _and_ game-pad from day one
    
4. lets the player hold a **UI-Engage clutch** (LT / `B`) to navigate UI, then snap back to gameplay when released

---

## 1 · Input-Action Asset

1. **Create asset**
    
    - _Project Settings ▸ Input System Package_ → **Create Default** → `InputSystem_Actions`.
        
2. **Two maps**
    
    - **Player**: Move / Run / Interact / Attack / UI Engage
        
    - **UI**: Navigate / Submit / Cancel / Point / Click / Scroll
        
3. **Bindings** (suggested)
    
    - Move = WASD & Left-Stick
        
    - Run = Shift & RT
        
    - Interact = E & South-Button
        
    - Attack = LMB & RT2
        
    - UI Engage = **B** & LT
        
4. Tick **Generate C# Class** → compile.

**DoD checklist**

- ✔ Asset compiles with no console errors.
- ✔`Input Debugger` shows events for all bindings.



## 2 · `IInputReader` Interface

```cs
namespace Game.Input
{
    public interface IInputReader
    {
        Vector2 Direction { get; }
        bool IsRunning { get; }
        event Action OnRunStart;
        event Action OnRunStop;
        event Action OnAttack;
        /// <param name="engaged">true = UI focus, false = gameplay</param>
        event Action<bool> OnUIEngage;
    }
}
```

_Purpose_: every other system (movement, combat, menus) talks only to this abstraction.

---

### 3 · `DualInputReader` MonoBehaviour

> Implements `IInputReader`, plus the generated  
> `PlayerActions` and `UIActions` interfaces.

**Behaviour**

1. **OnEnable**
    
    - Instantiate `InputSystem_Actions` if null.
        
    - Enable **Player** map, disable **UI** map.
        
    - Register `this` as callback for both maps.
        
2. **Callbacks**
    
    - `OnMove` → update internal vector, raise event.
        
    - `OnRun` → on _started/canceled_ raise `OnRunStart/Stop`.
        
    - `OnAttack` →
        
        1. if `IsPointerOverUI(mousePos)` → ignore.
            
        2. else when `context.performed` raise `OnAttack`.
            
    - `OnUIEngage` →
        
        - Hold = enable UI map, disable Player (except UI Engage).
            
        - Release = inverse.
            
        - Fire `OnUIEngage(bool)`.
            
3. **Sync with EventSystem**
    
    - Find `EventSystem.current`.
        
    - Get `InputSystemUIInputModule`.
        
    - If its asset ≠ our asset → assign ours (avoids duplicate action assets).


```cs
bool uiMode;
void OnUIEngage(InputAction.CallbackContext ctx)
{
    if (!ctx.performed && !ctx.canceled) return;
    uiMode = ctx.performed;
    ToggleMaps(uiMode);
    OnUIEngage?.Invoke(uiMode);
}
```

**DoD checklist**

-  Moving mouse over Canvas buttons never triggers `OnAttack`.
    
-  Holding **UI Engage** locks movement + firing, enables d-pad navigation.
    
-  Releasing returns to gameplay instantly.
    
-  EventSystem and DualInputReader share **one** action asset (no duplicate).
    
-  Hot-plugging a controller continues to work.

## 4 · Helper Utilities

_`IsPointerOverUI(Vector2 screenPos)`_

- Uses `EventSystem.RaycastAll` into a pooled list; returns `true` if any `RaycastResult`.
    
- **No per-frame allocations** if used sparingly (only on `Attack`).

---

## 5 · Unit / Play Tests

- **Move / Run**
    
    - Press Shift → `OnRunStart` fires once, speed > walk.
        
    - Release Shift → `OnRunStop` fires, speed returns.
        
- **UI clutch**
    
    - Hold `B` → Player cannot move; first hot-bar button auto-selected.
        
    - Navigate UI with stick / arrow keys.
        
    - Release → selection clears; player control resumes.
        
- **Click-spam over UI**
    
    - Left-mouse on button should _only_ activate UI, never `OnAttack`.


## 6 · Minimal Art / UX Needs

|Asset|Purpose|Spec|
|---|---|---|
|**Control-Glyph Icons**|Show “E”, “LT”, “B”, stick arrows on-screen prompts|32 × 32 px PNG sprites in a “Glyphs” atlas|
|**Hot-Bar Selection Sprite**|Visual highlight when UI-Engage selects a slot|simple 64 × 64 px border/frame|
|**Cursor Variants** (optional)|Crosshair vs. UI pointer|16 × 16 px; white crosshair & standard pointer|

> _Note: these are purely UX aids; the input backend itself has **no art dependency**._

---

## 7 · System-Level Definition of Done

1. **Device Agnostic** – Mouse/keyboard **and** XInput-style game-pad both drive identical gameplay events.
    
2. **No Crosstalk** – Gameplay actions **never** fire while UI map is active, and vice-versa.
    
3. **Runtime Asset Single-Source** – Both `DualInputReader` and `EventSystem` reference the **same** `InputSystem_Actions` asset instance.
    
4. **Hot-Swap Safe** – Plug/unplug controller during play; action maps re-bind automatically.
    
5. **GC-Friendly** – No per-frame allocations in input polling or UI ray-casts (verify with Profiler).
    
6. **Scene-Reload Safe** – Re-entering scene duplicates no listeners; `OnDisable` unsubscribes callbacks.
    
7. **Documented** – Public XML-summary on `IInputReader` lists all exposed events for other systems.
    

With this input layer in place, **Movement**, **Combat**, **Menu navigation**, and later **Stealth/Noise** systems can subscribe to the clean-room `IInputReader` interface without any direct dependency on Unity’s Input System API details, making future refactors (e.g., touch controls, rebinding UI) far less painful.


## Tasks

- [x] 15:00 - 15:30 Document [[Input System]] ⏳ 2025-07-27 ✅ 2025-07-27
- [x] 17:00 - 17:30 Watch **[# Unity Input System Demystified](https://www.youtube.com/watch?v=z5zShkCR0mg)** ⏳ 2025-07-27 ✅ 2025-07-27
- [x] 17:40 - 18:10 Watch **[Game Controls And UI](https://www.youtube.com/watch?v=Pi3bI-YghF0&t=1s&ab_channel=git-amend)** ⏳ 2025-07-27 ✅ 2025-07-27
- [x] Implement [[Input System]] ✅ 2025-07-27
- [ ] Integrate Nova with the input system
