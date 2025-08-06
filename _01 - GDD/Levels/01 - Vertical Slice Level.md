---
parent: "[[00 - GDD Index]]"
type: level          # or 'story', 'system', …
status: in-progress  # idea | draft | in-progress | locked
last-review: 2025-07-27
tags: [vertical-slice, prototype]
cssclasses: [wide-view]
---

# Demo Prototype – Vertical Slice (v0.1)

## Purpose 
Deliver a 10-15 min slice that proves the *classic survival-horror loop* in top-down 2D. 
The note will **evolve**; only the latest state lives here—older versions live in Git.

---

## Experience Goals 
- **Scarcity tension** – limited ammo / healing / manual saves 
- Core verbs: *Explore → Solve → Survive* 
- A short **narrative hook** at the end to tease the wider plot 

---

## High-Level Flow 

1. **Awaken & Save** – player arms up in a guard office. 
2. **First zombie encounter** in Lounge Hall. 
3. **Moon-Door lock** suggests key hunt. 
4. **Crate puzzle** in Library → Moon Key. 
5. **Back-track pressure** (zombie reposition). 
6. **Generator switch puzzle** – choose Storeroom _or_ East Hall first. 
7. **Fuse installed** → lights on → mini-boss enters. 
8. **Gate escape** onto exterior catwalk, radio tease, fade-out.

_Target first-play length_: ≈ 12 min (8 min when mastered).

---

## Narrative Beat References  
- Links to story docs once they exist, e.g. `[[Beat-03 – Colony Breach]]`. 
- Radio line at exit foreshadows the rescue subplot.

---

## Pretend Playthrough (Moment-to-Moment)

- **Start Room – Guard Office** 
  Save point + handgun (10 rnds). Objective pop-up.

- **Lounge Hall** 
  Shambler blocks path; player chooses dodge or spend ammo.

- **Moon-Door** 
  Inspects lock → text: “Shaped like a crescent moon.”

- **Library** 
  Push crate under shelf → grab **Moon Key**.

- **Back-track** 
  Lounge zombie now at choke-point; ammo trade-off.

- **Generator Room** 
  Two-way switch puzzle (Door A → Storeroom / Door B → East Hall).

- **Storeroom / East Hall** 
  Reward variation: Fuse + ammo or Fuse quick but tougher enemy.

- **Access Tunnel mini-boss** 
  Tight arena; bullets as “key” to stagger or escape.

- **Catwalk Exit** 
  VO: “We have your signal—hold on!” → End of slice.

---

## Level Blueprint (ASCII)

![[Level Blueprint 1]]

## Systems Engaged 

- **Input / Movement / Noise** 
- **Interaction** – pickups, doors, switch, crate push 
- **Inventory** – key items, ammo, healing 
- **Combat** – handgun, (knife optional) 
- **Enemy AI** – shambler + mini-boss 
- **Save / Load** – single typewriter in start room 
- **Puzzle** – crate push, generator switch 

---

## Immediate Iteration Hooks 

*What to tweak after first play-test* 

- Moon-Door detour length 
- Switch-puzzle payoff – does choice matter? 
- Ammo / Herb scarcity balance 
- Mini-boss HP & speed 
- Exit radio line punchiness 

---

## Changelog  

- **v0.1 · 2025-07-27** — first draft imported to vault. 