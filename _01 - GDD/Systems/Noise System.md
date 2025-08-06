---
Parent: "[[01 - Systems]]"
status:
---
# Purpose

Define a robust, data-driven noise model that underpins AI hearing, stealth mechanics, and environmental feedback. Noise generation must react to player movement, actions, and surface types, enabling emergent stealth gameplay and predictable enemy investigation behaviors.

# 1 · Core Concepts

- **Noise Emission**: Quantified sound events with radius and intensity values.
    
- **Surface Modifiers**: Multipliers applied to step noise based on material (metal, tile, carpet, debris).
    
- **Action Noise**: Discrete events (gunfire, puzzle interactions, door rattle) with fixed radii.
    
- **AI Hearing Thresholds**: Each AI agent has configurable sensitivity and falloff.

---

# 2 · Noise Emission Model

| Event Type      | Base Radius (m) | Intensity  | Notes                                                     |
| --------------- | --------------- | ---------- | --------------------------------------------------------- |
| **Footstep**    | 2–6             | Low–Medium | Varies with walk/run; surface multiplier.                 |
| **Run Burst**   | 8               | High       | Automatic sprint noise. Not in slice; reserved for later. |
| **Melee Push**  | 3               | Medium     | Push action against crates or husks.                      |
| **Gunshot**     | 15              | Very High  | Handgun shot; global alarm trigger.                       |
| **Puzzle Fail** | 5               | Medium     | Fuse misplacement spark; code lock error beep.            |

---
# 3 · Surface Type Modifiers

| Surface    | Noise Multiplier | Example Assets             |
| ---------- | ---------------- | -------------------------- |
| **Metal**  | ×1.3             | Grates, machinery floors.  |
| **Tile**   | ×1.0             | Clean lab corridors.       |
| **Carpet** | ×0.6             | Office areas (post-slice). |
| **Debris** | ×1.1             | Rubble, broken crates.     |
