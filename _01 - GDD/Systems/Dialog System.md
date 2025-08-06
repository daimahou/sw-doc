---
Parent: "[[01 - Systems]]"
cssclasses:
  - wide-view
---

# Dialog System (Bottom-Screen Text Box)

## Purpose  
Provide a lightweight, unobtrusive way to present short NPC lines, narrative asides, or tutorial tips. A simple single-line (optionally multi-line) box slides up from the bottom of the screen, shows speaker icon + text, and waits for the player to advance with an animated **“press to continue”** glyph. Dialog requests are posted as events, enqueued, and processed one-by-one—guaranteeing messages are never skipped or overlapped.

### Status
Event contract defined; UI prefab & queue logic pending.

## Dependencies

| System | Why it matters |
|--------|----------------|
| **[[Input System]]** | Emits `AdvanceDialog` action (A / Enter / L-Click). |
| **[[Localization]]** | Pulls localized strings per `dialogId`. |
| **[[UI Framework]]** | Provides tween helpers & common sprite atlas. |
| **[[Audio Feedback]]** | Typewriter SFX & confirmation bleeps. |
| **[[Save & Load]]** | (Optional) Persist last shown tutorial hint. |

---

## Core Features

| Feature | Notes |
|---------|-------|
| **FIFO Queue** | Any script can `DialogBus.Raise(id, portrait)`; messages are queued. |
| **Typewriter Reveal** | Characters appear at 30 cps; skip with **Advance**. |
| **Speaker Portrait** | 48 × 48 px icon left-aligned inside the box. |
| **Auto-Dismiss Flag** | Tutorials may set `autoAdvanceAfter = seconds`. |
| **Skip All** | Hold **Cancel** for 0.6 s to flush queue (accessibility). |

---

## UI Specifications

### Layout
```
[ICON] “Body text lorem ipsum dolor sit.” │
│ ▼ (blinking glyph) │
```
* Whole group anchored bottom-centre, 16 px above safe area.
* Box width 80 % of viewport on 16 : 9; clamps at 600 px min / 960 px max.

### States
1. **Hidden** – dialog queue empty.
2. **Slide-In** – 0.25 s ease-out from bottom.
3. **Typing** – reveal chars; glyph hidden. 
4. **Waiting** – full text + blinking glyph. 
5. **Slide-Out** – 0.2 s ease-in; pop next message.

### Visual Language
* Box: 85 % black, 90 % opacity, 4 px inner glow. 
* Text: 14 pt, off-white. 
* Glyph: 12 pt chevron cycling α = 0.3 ↔ 1.0 every 0.5 s. 

### Accessibility
* Global “fast-text” option → reveal rate × 4. 
* Box opacity slider (50–100 %). 

---

## Data Model & Event Contract 

```csharp
public struct DialogRequest
{
    public string dialogId;         // Localization table key
    public Sprite portrait;         // Optional speaker icon
    public float autoAdvanceAfter;  // -1 = wait for input
}
```


|Component|Responsibility|
|---|---|
|**`DialogBus` (static)**|`Raise(DialogRequest)`; invokes `OnDialogRequested`.|
|**`DialogController`**|Subscribes to bus; maintains `Queue<DialogRequest>`, manages coroutine state machine.|
|**`DialogView`**|UI prefab: text TMP, portrait image, glyph animator.|
```mermaid
sequenceDiagram
    participant Script
    participant Bus as DialogBus
    participant Ctrl as DialogController
    participant View as DialogView

    Script->>Bus: Raise(request)
    Bus--)Ctrl: OnDialogRequested
    Ctrl->>Ctrl: enqueue
    Ctrl-->>View: show(next)
    loop per message
        View-->>Ctrl: onFinishedTyping
        Alt autoAdvance
            Ctrl-->>Ctrl: wait seconds
        else playerAdvance
            Player->>Ctrl: AdvanceDialog
        end
        Ctrl->>Ctrl: dequeue
        Ctrl-->>View: show(next) if any
        Ctrl-->>View: hide()
    end

```

# Task Board 🗒️
- [x] DLOG-01 Create Excalidraw wireframe & motion reference — 1 h · UX ✅ 2025-08-02

- [x] DLOG-02 Implement DialogBus static event hub — 0.5 h · Code ✅ 2025-08-02

- [x] DLOG-03 Build DialogView prefab (TMP text, portrait, glyph) — 2 h · UI ✅ 2025-08-02

- [x] DLOG-04 Write typewriter & glyph blink coroutines — 1 h · Code ✅ 2025-08-02

- [x] DLOG-05 Implement DialogController queue & state machine — 2 h · Code ✅ 2025-08-02

- [x] DLOG-06 Hook AdvanceDialog / Cancel inputs — 0.5 h · Code ✅ 2025-08-02

- [x] DLOG-07 Accessibility options: fast-text & opacity slider — 1 h · UX ✅ 2025-08-02

- [ ] DLOG-08 Unit tests: enqueue, auto-advance, skip-all — 1 h · Test

- [ ] DLOG-09 Authoring guide in wiki: adding strings & portraits — 0.5 h · Docs

# Definition of Done
- [ ] Queue never overflows; messages presented in order without overlap.
- [ ] Typing effect stable at 60 FPS, < 0 GC alloc/frame.
- [ ] Holding Cancel flushes queue within 1 frame.
- [ ] Fast-text option verified via automated test.
- [ ] No missing-reference or localisation errors in console.

## References & Inspiration

- **Resident Evil 2 – Bottom dialog hints**
    
- **Celeste – Glyph prompt animation**
    
- **Unity Addressables Localization** (string tables)