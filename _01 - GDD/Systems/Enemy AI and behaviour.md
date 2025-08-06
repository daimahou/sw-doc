### Purpose

Deliver tense, predictable‑yet‑threatening enemy behavior that supports _Stillwake_’s survival‑horror pacing. The AI must reinforce **tension over terror** by reacting to player noise and light, rewarding stealth but punishing reckless gunfire.

## 1. Enemy Archetype
## 2.  AI Perception Model

| Sense       | Husk Radius             | Stasis Husk Radius      | Notes                                                                    |
| ----------- | ----------------------- | ----------------------- | ------------------------------------------------------------------------ |
| **Sight**   | 50° cone, 6 m           | 60° cone, 8 m           | Blocked by walls; Electro‑Sense overlay does NOT reveal player position. |
| **Hearing** | Variable (noise system) | +2 m over husk baseline | Gunshot = 15 m;                                                          |

## 3. State Machine Overview

![[AI Patrol States]]

| State           | Duration | Behaviour Highlights                                                   |
| --------------- | -------- | ---------------------------------------------------------------------- |
| **Patrol**      | ‑        | Walk preset path at 0.8 m/s. Emits ambient groans.                     |
| **Investigate** | 3 s      | Walk to noise origin; head‑look around; play breathing SFX.            |
| **Search**      | 6 s      | Spiral search pattern; footstep volume increased; emits louder growls. |
| **Chase**       | ‑        | Sprint 1.6 m/s; attack if within 1 m; drops pursuit after 5 s no LOS.  |
| **Stagger**     | 1 s      | Triggered by melee push or first bullet hit.                           |
