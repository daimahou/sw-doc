---
Parent: "[[01 - Systems]]"
cssclasses:
  - wide-view
---

# File System (In-Game Documents)

## Purpose 
Replicate the *“Files”* feature of **Resident Evil 2**: every document, photograph, cassette or memo the player collects is archived in a slick reader so lore can be revisited at any time. This system supports pacing (pause to read), world-building (environmental storytelling), and completionism (100 % file list).

### Status 
Data model prototyped; no UI or controller logic yet.

## Dependencies 

| System | Why it matters |
|--------|----------------|
| **[[Input System]]** | Emits `OpenFiles`, `NextPage`, `PrevPage`, `Close` events. |
| **[[Save & Load]]** | Persists “file read” flags, current page. |
| **[[Localization]]** | Multi-language text assets. |
| **[[UI Framework]]** | Window prefab, page-turn animation helpers. |
| **[[Audio Feedback]]** | Page-turn SFX, unlock jingle. |

---

## Core Features 

| Feature              | Notes                                                                   |
| -------------------- | ----------------------------------------------------------------------- |
| **Paginated Reader** | Rich-text;                                                              |
| **File List**        | Categorised (Memos / Logs / Photos); shows *NEW!* badge until read.     |
| **Progress Meter**   | “43 / 58 files found” for completionists.                               |

---

## UI Specifications  

### Layout  
* **Left pane** – vertical file list (re-uses NotePanel scroll behaviour).  
* **Right pane** – 2-page spread; left page text, right page image or continued text.  
* **Top bar** – category tabs, progress %, search icon.

### States  
1. **Closed** – gameplay HUD.  
2. **Browse List** – highlight files, progress bar.  
3. **Read** – page-turn left / right, ESC / B returns to list.

### Visual Language  
* New file row ➜ yellow glow + “NEW!” label.  
* Unlocked category tab ➜ shake animation 0.8 s.  
* Page-turn anim ➜ 0.35 s, paper rustle SFX.

### Accessibility  
* Dyslexic-friendly font toggle.  
* Auto-scroll option for long pages (speed slider).  

---

## Data Model & Scriptable Objects  

| Asset / Class | Fields | Purpose |
|---------------|--------|---------|
| **`FileDefinition` (SO)** | `id`, `category`, `title`, `markdownBody`, `sprite` (optional), `unlockSound` | Author-time data for each document. |
| **`FileProgress`** | `bool isRead`, `int currentPage` | Per-file save payload. |
| **`FileArchiveData`** | `Dictionary<string, FileProgress> files` | Serialized into save slot. |

---

## Runtime Architecture  

```mermaid
flowchart TD
    Input -->|OpenFiles| FileController
    FilePickup -->|Unlock| FileController
    subgraph UI
        FL(FileListView) --> PR(PageReader)
    end
    FileController -->|Populate| FL
    FL -->|Select| FileController
    FileController -->|LoadBody| PR
    PR -->|PageTurn| FileController
    FileController -->|MarkRead & Save| SaveSystem
```

## Task Board 🗒️

- [x] **FSYS-01** Research RE2 & Signalís file UIs → mood-board & notes — _1 h · UX_ ✅ 2025-07-31
    
- [x] **FSYS-02** Excalidraw wireframe: file list + reader spread — _2 h · UX_ ✅ 2025-07-31
    
- [x] **FSYS-03** Design UI flow diagram (Mermaid) & embed here — _1 h · Design_ ✅ 2025-07-31
    
- [x] **FSYS-04** Create `FileListView` prefab (scroll, badges, category tabs) — _3 h · Dev_ ✅ 2025-07-31
    
- [x] **FSYS-05** Create `PageReader` prefab (markdown → TextMeshPro, page anim) — _3 h · Dev_ ✅ 2025-08-02
    
- [x] **FSYS-06** Implement `FileController`: unlock, open, paging, save flags — _4 h · Dev_ ✅ 2025-08-02
    
- [x] **FSYS-07** Hook Input actions (`OpenFiles`, `NextPage`, `PrevPage`, `Close`) — _1 h · Dev_ ✅ 2025-08-02
    
- [ ] **FSYS-08** Unit tests: unlock, read flag, page bounds, save & load — _2 h · Code_
    
- [ ] **FSYS-09** Polish pass: fonts, SFX, accessibility toggles — _2 h · UX_
    
- [ ] **FSYS-10** Write how-to author new `FileDefinition` in wiki — _1 h · Docs_


## Definition of Done

- [ ] Opening the archive pauses gameplay and shows first unread item if any.
    
- [ ] Page-turn never drops frames (> 60 FPS on Steam Deck).
    
- [ ] 100 % completion triggers achievement event.
    
- [ ] All unit tests pass; 0 GC allocs per page turn.
    
- [ ] No missing-reference or localization keys in console.

## References & Inspiration

- **Resident Evil 2 (2019) – Files menu**
    
- **Signalis – Lore reader implementation talk**
    
- **Unity Markdown-to-TMP Parser** (open source)