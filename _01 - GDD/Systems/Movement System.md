---
Parent: "[[01 - Systems]]"
---

## Purpose

Let the player character move responsively in a 2D top-down space, integrate with stealth/noise, and allow context actions (push/pull, interact).

## Dependencies

- `[[Input System]]` – consumes `IInputReader` events (`Move`, `OnRunStart/Stop`).
    
- `[[Noise System]]` – listens to run/walk state for sound radius.
    
- `[[Physics & Collision]]` – tilemap colliders, rigidbody or kinematic controller.

## Core Features

### Walk

- Default 4-direction movement (8-direction optional in future).
    
- Low noise emission.
    

### Run

- Hold/toggle **Run** → speed multiplier (≈ 1.6×).
    
- Emits “loud” noise; drains stamina later if that system is added.
    

### Push / Pull

- Context action on objects tagged **Movable**.
    
- Snaps to object edge, slows movement, overrides animation set.

## Technical Notes

### Controller Script

- `TopDownCharacterController` (MonoBehaviour)
    
    - **Dependencies**: `Rigidbody2D` (or CharacterController-like wrapper).
        
    - Reads `inputReader.Move` each `FixedUpdate`.
        
    - Normalises diagonal input (no faster strafing).
        
    - Holds refs to `Animator`, `NoiseEmitter`, optional `AudioSource` (footsteps).
        
    - Public fields: `walkSpeed`, `runSpeed`, `pushSpeed`.

### Push / Pull Implementation

1. Player enters trigger of a **Movable** object.
    
2. Show small “E” prompt.
    
3. On `Interact` press:
    
    - Freeze player rotation to object’s facing edge.
        
    - Parent player to object or use joint for physics push.
        
    - While `Interact` held, movement only along push axis; disable Run.

## Definition of Done (Player-Facing)

- [x] Walk & run feel snappy at 60 fps; no corner-catching on tile colliders. ✅ 2025-07-27
    
- [ ] Switching run ↔ walk fires correct noise events and animation blends. 
	- Depends On:  [[Noise System]] [*status: `=[[Noise System]].status`*]
    
- [ ] Pushable crates move smoothly; cannot push through walls or stack badly.
    
- [ ] Player position/facing persists through save/load.

## Required Art / Audio (minimal)

|Asset|Needed Frames|Notes|
|---|---|---|
|Player walk N / S / E / W|3-5 f ea.|32×32 or 48×48 px|
|Player run N / S / E / W|3-5 f ea.|Exaggerated stride|
|Push/pull loop|2-3 f|For each horizontal dir|
|Footstep SFX|walk / run variants|Tile or metal surfaces optional|
|Push grunt + crate scrape|1 each|Optional polish|

## Tasks

- [x] 15:40 - 16:10 Document [[Movement System]] ⏳ 2025-07-27 ✅ 2025-07-27
- [x] 18:20 - 18:50 Break down tasks - including Art for [[Movement System]] ⏳ 2025-07-27 ✅ 2025-07-27
- [x] **Prototype Controller (½ day)** ✅ 2025-07-27
	- Create `TopDownCharacterController`.
	- Hook to `DualInputReader`; support walk/run.
- [ ] **Push/Pull MVP (1 day)**
	- Tag sample crate, implement push logic with kinematic move or physics joint.
- [x] 08:00 - 09:00 **Animator Setup (½ day)** ⏳ 2025-07-28 ✅ 2025-07-28
	- Blend tree for walk/run 4-dir; additive push layer.
- [ ] **Save/Load Support (¼ day)**
    - Serialize `transform.position`, `facingDir`.
- [ ] **QA & Tuning (½ day)**
    - Diagonal speed, collision corners, profiler check.

### Art
- [x] 13:00 - 15:40 Create basic character placeholder ⏳ 2025-07-28 ✅ 2025-07-29
	- [x] Create idle character prototype animation ✅ 2025-07-29
	- [x] Create Walk character prototype animation ✅ 2025-07-29
---