---
parent: "[[00 - Level Index]]"
type: beat
id: beat-placeholder         # kebab-case unique
tags: [beat/event]           # event | puzzle | reveal | combat | flavour
status: idea                 # idea | draft | done | locked
# optional metadata
orderHint: 0                 # used when auto-sorting inside a level
impact: low                  # low | med | high
summary:
---


> **One-liner summary** 
> _“Player sees the Moon-door and realises they need a special key.”_

## What Happens 
- Trigger: player inspects locked door. 
- Feedback: tooltip + unique sound. 
- Consequence: adds “Find Moon Key” objective.

## Systems / Assets 
- Door prefab with locked-sprite. 
- Journal entry. 

## Used In 
`dataview` query will fill this automatically (see Index). 

## Changelog 
- _2025-07-27 · created from template_
