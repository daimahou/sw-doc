# Stillwake – First Playable (Vertical-Slice) 
_Draft v1.0 – August 2025_

---

## 1 · Purpose & Scope
The August vertical‑slice focuses on a **10‑15 minute first playable** segment of the top‑down survival game **Stillwake**. This documentation re‑imagines the original “levels” section by providing a cohesive plan for the first playable. It draws upon the **Level Design Brief** and **Critical Path Outline** to describe the intended player experience, critical route, room contents and the work required to build it. Content targeting the longer ~30 minute Steam Next Fest demo is **out of scope**.

---



## 2 · Pretend-Play Walkthrough (Player Experience)

This section narrates the intended player flow through the first playable. It mirrors the critical path while emphasising moment‑to‑moment experience.

1. **Breach & Awakening** – The AI alerts you to a **Level‑4 bio‑hazard** in the research wing. The camera pans to a viscous **Clone Chamber** as fluid drains; you awaken inside your first clone and take control.
    
2. **Mutation Set‑piece** – A nearby scientist convulses and transforms into a Surge brute. Ceiling turrets auto‑deploy and neutralise the mutant, driving home the threat of mutation.
    
3. **Keycard Acquisition & Blackout** – A **Level‑1 keycard** skids across the floor. As you pick it up, the sector’s power trips to **No Power**; the screen goes dark and your com‑link icon flashes **red**. Emergency lighting flips on, stabilising the com‑link to **orange**. The AI instructs you to locate the armory and equip yourself.
    
4. **Armory Search** – Navigating the **Maintenance Corridor**, you follow HUD pulses to the armory. Here you unlock the door with the keycard, pick up a **handgun with limited ammo**, and optionally test‑fire on a dummy target. The AI updates your objective: restore emergency generators to stabilise the grid.
    
5. **First Combat & Power Restoration** – Investigating the **Power Control Annex**, you discover empty fuse slots. A door to **Fuse Storage** unlocks, and a lone **Shambler** ambushes you. Defeating it yields a **Fuse Cartridge**. Inserting the fuse restores **Partial Power** (three power units); your com‑link icon turns **green**. Via the power map interface you allocate these units to systems (turrets, lights). Monitors then highlight a heat signature in the **Security Hall**.
    
6. **Security Hall Lockdown** – In the **Security Hall** the player witnesses a pulsating mini‑colony. Defeating an erupting mutant triggers an **automatic lockdown**; a bulkhead slams shut and two more Shamblers attack. The AI instructs you to restore the wing’s grid. You fight or dodge through a sub‑corridor to the local control panel, but there’s insufficient power. A nearby pod offers an escape: you must transfer back to the previous wing.
    
7. **Pod Transfer & Reboot** – Teleporting from **Pod B** to **Pod A** frees up power from earlier systems, letting you reallocate units to the **Security Hall**. You teleport back to **Pod B**, reactivate the local grid and enable the auto‑turrets. A cut‑scene shows turrets incinerating the Surge colony. Lockdown doors open and the demo ends with the AI acknowledging containment.

Throughout the experience the player contends with the **comm‑link range** limitation, restricted power allocation and tight resources. Optional routes (vent crawl, supply cache) exist but fall outside the mandatory path.

## Critical Path Summary

The critical path is organised into five sequential sections. Each section has a core objective, gating item and signature moment.

|#|Section|Core objective|Gating item|Signature moment|
|---|---|---|---|---|
|1|**Distress Signal & Keycard Acquisition**|Witness mutation incident and secure a **Level‑1 keycard**.|Keycard Lv 1|Auto‑turrets neutralise the mutated scientist.|
|2|**Armory Search & Weapon Pickup**|Locate the armory using the minimap and arm yourself.|Handgun|First weapon pickup and optional firing test.|
|3|**Emergency Generator Restore**|Find a replacement fuse, restore partial grid power and allocate energy.|Fuse Cartridge|First Surge combat and introduction of power‑routing interface.|
|4|**Security Hall Lockdown**|Survive a two‑wave fight in the Security Hall and locate a second fuse.|Fuse Cartridge|Bulkhead locks the player in; two Shamblers attack.|
|5|**Pod Transfer & Security Grid Reboot**|Teleport back to the spawn wing, reassign power, return and reboot the security grid.|Control Terminal A|Pod‑transfer cut‑scene followed by automated colony purge.|


## Room Descriptions

Each room below summarises its role, items, threats and puzzles. These descriptions focus on the mandatory path; optional spaces are noted where relevant.

### Computer Room / Clone Chamber

- **Role:** Starting area where the AI breach alert is issued and the player takes control of their first clone.
    
- **Key Items:** None at start; the **Level‑1 keycard** slides into this space after the mutation set‑piece.
    
- **Threats:** A scripted mutant emerges but is killed by auto‑turrets.
    
- **Important Elements:** Clone pods (respawn points), initial comm‑link hub, and early lore terminals. The com‑link icon demonstrates the power states (green → red → orange) during the blackout.
    

### Research Lab

- **Role:** Hosts the mutation set‑piece; introduces the bio‑horror theme.
    
- **Key Items:** The **Level‑1 keycard** is dropped here.
    
- **Threats:** The mutated scientist (scripted) – neutralised by AI turrets.
    
- **Important Elements:** Glass observation windows foreshadow later Surge growth; monitors show red‑lit emergency mode after the blackout.
    

### Maintenance Corridor

- **Role:** Connects the spawn wing to the armory and generator rooms; teaches basic movement and desync countdown.
    
- **Key Items:** None fixed; the corridor introduces the minimap tutorial and later opens to the Fuse Storage wing.
    
- **Threats:** Environmental hazards (sparking cables) emphasise the power outage; the first live Surge encounter occurs in Fuse Storage rather than the corridor.
    
- **Important Elements:** Audio cues foreshadow Surge creatures; optional vent crawl and hidden supply cache branch from this corridor.
    

### Armory

- **Role:** Provides the player’s first weapon and ammo.
    
- **Key Items:** Handgun (gating item for combat), limited ammo, optional melee weapon (wrench). Target dummy for practice.
    
- **Threats:** None; the area is safe to encourage experimentation.
    
- **Important Elements:** Lights are green, signalling full grid power; cabinets hint at later resource scarcity.
    

### Fuse Storage

- **Role:** Houses the replacement fuses required to power the annex.
    
- **Key Items:** **Fuse Cartridge** retrieved from a shelf or Shambler drop.
    
- **Threats:** The **first live Shambler** ambushes the player here.
    
- **Important Elements:** Dim lighting and tight shelving raise tension; shelving layout encourages the player to learn aiming and kiting.
    

### Power Control Annex (Generator Room)

- **Role:** Enables restoration of partial power and teaches power routing.
    
- **Key Items:** Fuse panel with empty slots, power map interface, capacity meter showing 3 units.
    
- **Threats:** None initially; tension comes from the timer‑based comm‑link collapse if the player ventures too far without relays.
    
- **Puzzles:** Inserting the fuse and allocating power to systems is a circuit‑routing puzzle (aligning breakers to balance load).
    
- **Important Elements:** Monitors display an infrared scan that pings an anomalous heat mass in the Security Hall.
    

### Security Hall

- **Role:** Combat arena where the mini‑colony is discovered and the player faces multiple Shamblers.
    
- **Key Items:** A second **Fuse Cartridge** (needed to fully power the wing) is hidden among corpses; auto‑turrets become available once the local grid is restored.
    
- **Threats:** Initial mutant spawn followed by a two‑wave fight; environmental hazards include floor vents exuding bio‑gel.
    
- **Important Elements:** A bulkhead door triggers the **lockdown** and cannot be reopened until the pod transfer and power reallocation sequence is complete.
    

### Local Control Panel & Pods

- **Role:** The **Local Control Panel** sits beyond the Security Hall; it must be activated after power is diverted from earlier systems. **Pod B** allows a short‑range teleport back to **Pod A**, enabling power reallocation.
    
- **Key Items:** Control terminal (activates turrets and lifts lockdown); teleport pods function as checkpoint respawn and travel nodes.
    
- **Threats:** None directly in the control chamber, but the area lies within the comm‑link’s edge; lingering too long without reallocation will cause desync.
    
- **Important Elements:** The pod transfer cut‑scene emphasises the clone‑swapping mechanic; monitors display the colony purge when the turrets fire.

## Task List to Realise the First Playable

The following table outlines tasks required to build the first playable level. **System implementation tasks** (e.g., AI behaviour, core comm‑link logic) should be recorded in their respective system files. Tasks here are limited to level design, art, and level‑specific scripting.

|Discipline|Task|Related section|
|---|---|---|
|Level design (grey‑box)|Block out the **Clone Chamber, Maintenance Corridor, Armory, Fuse Storage, Power Annex, Security Hall and Control Room** to final scale using placeholder tiles.|All rooms|
|Level design|Design the **comm‑link range** tutorial by placing the initial hub, setting the desync countdown triggers and positioning Portable Relays (if used) just before the Infirmary/Storage wings.|Maintenance Corridor|
|Level design|Implement the **circuit breaker puzzle** in the generator room: layout breaker switches and create the power map interface; ensure mis‑allocation causes reset.|Power Control Annex|
|Level design|Script the **lockdown event** in the Security Hall (bulkhead slam, enemy waves, door lock/unlock logic) and place enemy spawners with navmesh.|Security Hall|
|Level design|Place **teleport pods** and set up the transfer sequence (camera pans, fade, reposition) to ensure world state persistence after respawn.|Pod Chambers|
|Art|Create placeholder and final pixel‑art tiles and props for each room: sterile steel textures, viscous bio‑gel, fleshy Surge growths and surgical equipment.|All rooms|
|Art|Design character sprites and animations for **Shamblers**, turret guns and the player clone; ensure death animations convey limb bursting and mutation.|Research Lab, Fuse Storage, Security Hall|
|Art|Develop lighting and VFX: emergency red strips, green grid lighting, Surge growth effects, fuse insertion sparks and turret muzzle flashes.|All rooms|
|Art|Create environmental storytelling assets (ReGen‑X data logs, disposable clone posters, stasis pod UI) to seed lore.|Spawn wing, Maintenance Corridor|
|Level scripting|Hook up event triggers for **OnGeneratorRestored** (enable lights, unlock doors), **OnCloneDeath** (play siren, spawn blood decal) and dynamic music state changes.|Generator Room, Global events|
|Level scripting|Implement objective prompts and HUD updates for each section; integrate minimap pulses and scanning effects in Section 2/3.|Armory, Power Annex|
|Level scripting|Add cut‑scenes: clone awakening, mutation set‑piece, pod transfer, and colony purge; manage camera control, dialogue triggers and timing.|Spawn wing, Research Lab, Pod Chambers|
|Level scripting|Place lore pickups and terminals with final text and UI styling, ensuring that interact prompts appear when in range.|Various rooms|
|Level design/art QA|Conduct playtests to tune comm‑link range, desync timer, and resource distribution; adjust layout for pacing and challenge.|All rooms|

## Notes & Assumptions

- The **comm‑link network** is assumed to be functional (core system implementation). Level designers must only place and configure local beacons and adjust radii; the underlying logic is handled by the systems team.
    
- **Portable Relays** (α and β) are optional items described in earlier drafts. Their placement should be decided during block‑out to support aggressive routes but should not trivialise the comm‑link limitation.
    
- All tasks listed for art and scripting include both **grey‑box** (placeholder) and **polish** passes; final visuals, audio and VFX should meet the August vertical‑slice standard (60 fps target and minimal bug count).

_End of file_
