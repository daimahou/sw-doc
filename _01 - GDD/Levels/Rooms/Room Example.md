---
parent: "[[00 - Level Index]]"      # hub or Level Doc if you prefer
type: room
id: room-placeholder                # kebab-case unique
level: demo-prototype               # links back to Level Doc id
status: idea                        # idea | draft | done | locked
orderHint: 50                       # relative position in level flow
size: small                         # tiny | small | medium | large
summary: >
  A concise one-liner: “Guard Office – safe hub with save point and starter handgun.”
tags: [room, location]
cssclasses: [wide-view]
---

# ✦ Room Name Here

## Purpose 
*Why does this room exist?* 
- Save point sanctuary 
- First ammo / healing pickup 
- Introduce journal log mechanic 

---

## Layout Notes 
- Dimensions: **8×6 tiles** 
- One locked desk, two wall lockers (static décor) 
- Exit door east → **Lounge Hall** 

### Rough ASCII (optional)

`S` = Save desk, `D` = Door.
![[Room Layout Template]]

---

## Key Elements 

### Pick-ups 
- Handgun (10 rnds) 
- Ink Ribbon × 2

### Interactables 
- **Typewriter** – save point 
- Desk drawer (locked until later)

### Enemies  
_None_ (safe room)

### Puzzles / Beats Triggered  
- Links to beats:  
  - [[beat-moon-door-lock]] (note on door)  

---

## Audio / Visual  
- Ambient: low hum, rain on window  
- Save-room music loop (`music_safe_01.ogg`)  
- Light flicker VFX by door

---

## Connections  
| Direction | Leads To | Gates |
|-----------|----------|-------|
| East | [[room-lounge-hall]] | Unlocked |
| West | – | (wall) |

---

## Dev Tasks  
- [ ] Tile & prop placement in Unity 
- [ ] Hook Typewriter prefab to SaveSystem 
- [ ] Light probe + flicker script 
- [ ] Add handgun sprite & pickup collider 

---

## Changelog  
- **2025-07-27** · created from template
