# 1 · Purpose

Introduce a distance‑based limitation that preserves slow, methodical survival‑horror exploration while still injecting urgency and route‑planning pressure. The system replaces the original clone‑decay timer with a **Comm‑Link Range** mechanic centered on signal relays.

---

## 2 · Design Goals

- **Old‑School Pace** – Allow players to stop, read logs, and manage inventory without a ticking clock when inside range.
    
- **Soft Pressure** – Create periodic bursts of tension outside range that encourage quick, decisive actions rather than constant speed‑running.
    
- **Spatial Puzzles** – Make level traversal revolve around locating, powering, or moving signal relays.
    
- **Meaningful Upgrades** – Each new relay or radius upgrade feels like tangible progression.

---

## 3 · Core Rules

1. **Safe Zone:** A clone remains fully operational while _within_ the active Comm‑Network radius.
    
2. **Desync Phase:** Stepping outside displays a **Sync Signal** bar that drains over **_Desync Countdown_** seconds.
    
3. **Failure:** When the bar empties, motor control locks, vision blurs, and the player must re‑enter range or die/re‑spawn.
    
4. **Recovery:** Re‑entering range instantly restores control; the bar refills after a short grace period.

---

## 4 · Primary Loop

1. **Scout** the fringe of the current bubble and log obstacles.
    
2. **Dash** beyond range to unlock shortcuts, drag portable relays, or solve quick puzzles before desync.
    
3. **Expand** the network by re‑activating a **Fixed Node** or dropping a **Portable Pylon**.
    
4. **Regroup** inside the new bubble: read lore, craft, and plan the next hop.
    

---

## 5 · Player Feedback & UI

|Tool|Behaviour|
|---|---|
|**Diegetic HUD Ring**|Faint circle pulses at feet, visible only near boundary.|
|**Signal Strength Meter**|Appears when _outside_ range: green → yellow → red; coupled with static‑laden audio.|
|**Beacon Spotlight**|Active relays project a ceiling beam; seeing at least one beam = in sync.|
|**Voice Lines**|AI whispers: “Signal fading…” (≤ 50 %), “Link critical…” (≤ 10 %).|

---

## 6 · Tunable Parameters

|Variable|Default|Rationale|
|---|---|---|
|**Base Radius**|8 m (≈ one medium room)|Forces early‑game hopping.|
|**Desync Countdown**|40 s|Allows a two‑room sprint.|
|**Relay Inventory Cost**|2 of 4 slots|Demands loadout trade‑offs.|
|**Relay Types**|• Fixed Node (re‑activate, permanent)• Portable Pylon (rare, movable)|Prevents soft‑lock yet enables creative pathing.|

---

## 7 · Failure States & Safeties

- **Hard Lock Prevention:** Every critical path has at least one Fixed Node retrievable within current range.
    
- **Portable Abuse Counter:** Limited stock + high slot cost stop infinite chaining.
    
- **Checkpointing:** Re‑spawn at last active Clone Chamber with previously unlocked relays intact.

---

## 8 · Level & Puzzle Integration

- **Signal Relay Puzzles:** Fuse boards, power routing, battery fetch quests.
    
- **Environmental Obstacles:** Electrified water pools disable range; must reroute power first.
    
- **Shortcut Design:** Doors and ladders just beyond radius encourage loopbacks.
    

**Example Encounter – Generator Room**

1. Room starts outside range; door locked by fuse puzzle.
    
2. Player hauls a Portable Pylon halfway, enters, solves fuse before desync.
    
3. Powering the generator brings a Fixed Node online, expanding coverage and granting safe looting time.


---

## 9 · Implementation Notes

### Programming

- Radius query via Physics.OverlapSphere on `CommLinkLayer`.
    
- `SignalManager` singleton tracks active nodes and broadcasts range events.
    
- State machine on player: _InSync_ ⇄ _Desync_ ⇄ _Locked_.
    
- Serialise node activation for save/load.
    

### Art / VFX / Audio

- Pulsing floor ring shader (per‑clone).
    
- Ceiling beam sprite + light cookie for nodes.
    
- Low‑pass + radio static filter on SFX outside range.
    

### Design

- Balance early areas for ≤ 2 relay activations.
    
- Place lore logs mainly inside safe zones.