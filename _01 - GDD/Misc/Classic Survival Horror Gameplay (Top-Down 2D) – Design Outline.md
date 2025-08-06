
## Overview

This design focuses on **tried-and-true survival horror mechanics** inspired by classic titles like early _Resident Evil_ games and top-down horror adventures (_Alundra_, _Viviette_, _Evil Tonight_). The goal is to create a small vertical slice of gameplay that emphasizes **exploration, puzzle-solving, and resource-constrained combat** in a 2D pixel art, top-down perspective – essentially a top-down exploration version of _Resident Evil 2_. We will temporarily set aside any experimental or complex new systems and instead concentrate on the core elements that defined 90s survival horror: **tense exploration through tight environments, limited resources (ammo/health), and puzzles that gate progression**[bigbossbattle.com](https://bigbossbattle.com/sorry-were-closed-preview/#:~:text=,it%20a%20grungy%2C%20punk%20twist). Once this foundation is solid, we can later consider layering on more innovative mechanics.

## Core Gameplay Loop

The core gameplay loop will closely mirror the classics: **explore, solve puzzles, manage resources, and survive encounters**. In practice, the player will:

- **Explore a maze-like environment** (e.g. a mansion wing or spooky facility) room by room, searching for keys, clues, and items while bracing for lurking dangers.
    
- **Solve puzzles to unlock new areas** – many doors are locked or blocked, requiring the player to find specific keys or solve riddles/environmental puzzles to progress.
    
- **Manage limited resources** – ammo, health items, and save opportunities are scarce, creating tension. The player must decide when to fight, when to flee, and when to use precious healing or saving items.
    
- **Encounter enemies sparingly and strategically** – combat is present but not the focus. Each enemy is a threat and an obstacle rather than an XP source, reinforcing that survival (not kill count) is the goal.
    
- **Reach save points** to record progress, often in safe rooms that provide brief respite. Limited save resources may be used to heighten tension (as in older RE games with Ink Ribbons[residentevil.fandom.com](https://residentevil.fandom.com/wiki/Typewriter#:~:text=Early%20Games)), though this can be adjusted for modern convenience if needed.
    

This loop ensures a constant push-and-pull of **risk vs reward** – every new room explored might yield a useful item or clue, but could also cost health or ammo if an enemy appears.

## Exploration & Level Design

The level design will be **tight and interconnected**, reminiscent of the Spencer Mansion or R.P.D. police station halls, but viewed from above. Key design points for exploration:

- **Restricted pathways and backtracking:** The area is composed of corridors and rooms with multiple locked doors and obstacles. The player will frequently retrace steps with new keys or items to reach previously inaccessible spots, a design that naturally creates backtracking and familiarizes the player with the layout.
    
- **Keys and locked doors:** Progression is often gated by locked doors (with thematic keys or key-items). For example, finding the “Rusty Key” might open the Storage Room, which in turn holds a puzzle or another key. This _key-for-door progression_ is a staple: _Viviette_, for instance, follows the classic adventure formula where **each puzzle yields an item that opens a new area or solves another puzzle**nintendoworldreport.com.
    
- **Simple environmental puzzles:** The environment itself presents puzzles in the classic style. These can include block-pushing puzzles, hidden switch puzzles, or memory/observation challenges (e.g. observing a code or pattern in one room to use in another). We will **avoid complex subsystem management** – for example, rather than a full-blown power grid management system, we might have a single puzzle where the player must route power to one of two doors at a time (a one-off puzzle that uses the concept in a simple way, without burdening the player with constant system toggling). The focus is on **self-contained puzzles** that feel at home in a 90s game, not continuous micromanagement.
    
- **Top-down specifics:** Because this game is 2D top-down, the design will leverage that perspective for exploration. Walls and line of sight will matter – we can use shadows or limited lighting to enhance tension (e.g. dark rooms illuminated by flashlight or flickering lights to mimic the claustrophobic feel of classic RE camera angles). The art style will be pixel art, but we aim for a **creepy, atmospheric mood** with careful use of darkness and ambient sound to compensate for the wider view players have in top-down (compared to fixed camera angles of old RE).
    

## Puzzle Design

**Puzzles** are a core pillar of this gameplay section, drawing from both survival horror and classic adventure games:

- **Item-based puzzles:** Many puzzles involve finding an item and using it in the correct location. For example, finding emblems, crank handles, or keycards and using them to unlock doors or mechanisms. This is very much in line with classic survival horror design (find the _Spade Key_ to open all spade-marked doors, etc.). Each puzzle solved often yields a new key item, creating a chain of progressionnintendoworldreport.com.
    
- **Environmental puzzles:** The player might encounter, say, a statue that needs to be moved to reveal a secret passage, or a sequence of levers that need to be flipped in the right order. **Block-pushing puzzles** or **floor-switch puzzles**, common in games like _Alundra_, can make an appearance for variety – but they should be kept **intuitive and limited in scope** (so as not to frustrate players or stall the pace too much). The idea is to engage the player’s problem-solving without requiring excessive trial-and-error or long backtracking sequences (one criticism of _Viviette_ was that overly complex puzzles led to frustrating backtrackingnintendoworldreport.comnintendoworldreport.com, something we aim to avoid in this slice).
    
- **Clues and notes:** Scattered notes or environmental clues can provide hints for puzzles (e.g. a scribbled note hinting at a code, or a painting on the wall indicating a sequence). This ties into environmental storytelling and encourages the player to pay attention to surroundings.
    
- **Avoiding over-complexity:** We deliberately avoid puzzles that involve managing multiple subsystems or abstract mechanics unfamiliar to the player. Every puzzle should have a clear goal and feedback. For example, a **power supply puzzle** might simply involve directing limited power to one of two elevators to choose an order of exploration – a nod to the earlier idea of toggling systems, but presented as a one-time decision puzzle rather than a persistent UI for power management. This keeps puzzles **grounded in physical tasks** (finding items, manipulating objects) that fit the survival horror theme.
    

## Combat & Enemies

Combat in this section is **present but streamlined**. It serves to create tension and **obstacles** rather than a run-and-gun experience:

- **Limited ammo, high stakes:** True to survival horror tradition, ammunition is scarce. Every bullet is valuable and deciding to use one is a tactical choice. Combat is designed such that guns often feel like **keys to a lock** – an enemy blocking a narrow hallway is essentially a “locked door” and a bullet (or a few) is the “key” to pass through. This encourages players to **avoid or circumvent enemies when possible**, and only engage when necessary.
    
- **Enemy design:** Enemies (e.g. zombies or other creatures) will be relatively slow and predictable, but dangerous if not handled carefully – much like classic RE zombies shambling in corridors. In a top-down view, the player can theoretically run around enemies, so we may design certain tight spaces where an enemy confrontation is required (hence the “enemy as lock” concept). The AI doesn’t need to be complex; simple patrol or lurk behaviors are enough to create tension in exploration. We might include one fast or stronger enemy to shake things up (similar to how _Resident Evil 2_ would introduce a Licker or Mr. X for heightened tension), but in a small vertical slice, one primary enemy type is sufficient.
    
- **Combat mechanics:** The player may have a basic **handgun** as the main weapon and perhaps a **melee option** (like a knife). The gunplay will be straightforward – point and shoot in the cardinal/intercardinal directions (since it’s 2D top-down, possibly using twin-stick shooting or a lock-on). The knife (or other melee) is weak, intended for last resort or conserving ammo, and perhaps has a short cooldown or risk (some games like _Evil Tonight_ implemented a stamina bar to prevent melee abuse[longplays.org](https://longplays.org/infusions/longplays/longplays.php?longplay_id=13247#:~:text=Gameplay%20is%20like%20Resident%20Evil%3A,and%20dodge%20like%20a%20maniac), but we can also balance by making the knife do very low damage or expose the player to getting hit when using it). **No complex combo systems or gun upgrades** are needed at this stage.
    
- **Tension over action:** The combat balance will lean towards suspense. A successful outcome is often **escaping unharmed** rather than killing everything. For example, the player might shoot a zombie twice to stagger it and then run past, rather than stand there emptying a clip. If they do choose to fight to kill, they’ll have to weigh the ammo cost and remaining supplies. Classic survival horror fans expect that **limited ammo and frightening encounters** are part of the experience[bigbossbattle.com](https://bigbossbattle.com/sorry-were-closed-preview/#:~:text=,it%20a%20grungy%2C%20punk%20twist), so we uphold that. _(For context, even modern top-down horror games emphasize limited ammo; e.g., one reviewer describes **Evil Tonight** as “gameplay like Resident Evil” with **limited ammo and puzzles** in place[longplays.org](https://longplays.org/infusions/longplays/longplays.php?longplay_id=13247#:~:text=Gameplay%20is%20like%20Resident%20Evil%3A,and%20dodge%20like%20a%20maniac).)_
    
- **Health and healing:** The player’s health does not auto-regenerate (consistent with older design). Healing items (e.g. first aid kits or herbs) are limited. Taking damage has consequences, and reaching a caution/danger state should make the player anxious to find the next healing item. This scarcity of healing means avoiding damage is often better than trading hits. The **classic loop of find a Green Herb to restore some health** or combining herbs (if we include combinations) could be introduced on a small scale. However, given this is a small section, we might simply have one or two healing items total, to keep the tension high.
    
- **Enemy encounters pacing:** Encounters are spread out. Not every room has an enemy; some rooms are ominously empty (playing on nerves), while a few key corridors or set-piece rooms have an enemy encounter. Clearing an enemy is a meaningful event (you gain safer passage, but at a resource cost). The design should support both approaches: a careful player might **dodge around enemies** and save ammo (with the risk of getting hurt), while a cautious-but-well-supplied player might eliminate a few threats to secure safe backtracking routes. Both should be viable if the player manages resources wisely.
    

## Items & Inventory

Managing inventory and items is another classic element we’ll incorporate in a simple form:

- **Inventory system:** We will include a basic inventory with limited slots (for example, the player can carry a small number of items at once, akin to how Jill or Leon in _RE_ had only 6-8 item slots early on). This forces the player to make choices – e.g. carry more ammo or hold a puzzle item? However, since this is a small slice, the item count will be low (perhaps the player never needs to carry more than 4-5 things at a time). We could also include an item box in the save room for storing excess items (again, a nod to Resident Evil), but in a compact demo it might not be necessary.
    
- **Key items:** These go into the inventory and are used to solve puzzles or open locks (e.g. keys, special emblems, a crank, etc.). They typically get used at a specific location. Where sensible, once used they can be discarded (many classic games ask the player if they want to discard a key after its final use).
    
- **Resources:** Ammo and health items are part of inventory. Ammo might stack up to a limit per slot; healing items each take one slot. We will balance the item availability so that **the player never feels completely safe** (they should often be _one bite away from danger_ or _down to their last few bullets_, if they’ve been using resources along the way). This creates that survival tension.
    
- **Example items in this slice:**
    
    - Handgun (with maybe 10 bullets initially, plus a couple of spare ammo pickups of 5-10 rounds each in the level).
        
    - Knife (if included, it might not even occupy an inventory slot if it’s a default equipment).
        
    - 1–2 healing items (e.g. _Bandage_ or _Herb_).
        
    - 2–3 key items for puzzles (e.g. **Library Key**, **Fuse**, **Emblem Half**).
        
    - Perhaps a quest item combination: for instance, two halves of a broken emblem that the player must combine in their inventory to form a Master Emblem that unlocks the final door of the section. Combining items is a simple mechanic present in old RE and adds a small layer of logical puzzle (“find two halves of something to make the whole”).
        

Overall, the inventory is kept **lean and easy to use**, just enough to require thoughtfulness from the player without burdening them with deep management (since the focus is on atmosphere and puzzles, not inventory Tetris).

## Save Points & Checkpoints

Saving progress will be handled via **designated save points**, reinforcing the old-school vibe:

- **Save rooms:** There will be at least one save room (for a small section, likely just one at the beginning or midpoint). This room is well-lit and free of enemies – a sanctuary where the player can manage inventory (perhaps with a storage box) and save the game. Classic examples are RE’s safe rooms often with a typewriter and calming music.
    
- **Save mechanism:** In true classic form, saving could require a specific item – for example, **limited-use save tokens** similar to Ink Ribbons in _Resident Evil_ which were needed to use typewriters[residentevil.fandom.com](https://residentevil.fandom.com/wiki/Typewriter#:~:text=Early%20Games). We might call them “Notes” or some in-world equivalent (e.g. the player must use a blank diary page to record progress). This **limited save system** adds tension: the player can’t save-scum every minute and must choose safe points wisely. However, since this is a small slice and we don’t want it to be too punitive, we can provide a generous number of save items for the section (or allow saving without a token on an easier setting). The key is to **capture the feeling of relief upon finding a save point** after a challenging sequence.
    
- **Save balance:** For this slice, imagine the player starts near a save point (so they can save right away, introducing the mechanic), and perhaps one more save point is placed before a particularly challenging segment (for example, right before a tough puzzle or boss-like encounter, if any). Limited saving means the player might not use every save point if they have limited save tokens – another decision to make. (We will, of course, playtest to avoid situations where a player gets stuck in an unwinnable state due to saving with no health/ammo; typically, thoughtful placement of resources in the safe room helps prevent that).
    
- **Checkpoints (alternative):** If not using manual saves, an alternative is a checkpointing system on certain milestones (e.g. auto-save after solving a major puzzle). But this is less in spirit of _old RE_ which had no auto-save. For now, we stick to **manual saves to maintain authenticity**.
    

## Example Scenario Walkthrough

To illustrate how these elements come together, here’s a brief example of a potential gameplay sequence in this vertical slice:

1. **Starting Safe Area:** The player begins in a small **save room** (e.g. an abandoned guard office). Here they find a typewriter or similar save station and perhaps one healing item in a chest. On a table is the **Handgun** and a box of ammo (say 10 bullets). A flickering light and quiet music set the eerie tone. Exiting this room leads into the unknown halls of the level.
    
2. **First Exploration & Lock:** The player enters a corridor with two paths. One door is locked with a symbol (an emblem of a Moon). The other path leads to an open lounge area. A note on the locked door hints, “Only under the pale moon will this door open,” suggesting a **Moon Emblem key** is needed. This immediately communicates the classic “find key for locked door” objective.
    
3. **Encounter with an Enemy:** In the lounge area, the camera (top-down) shows a shambling **zombie** feeding on something. The player can try to sneak around the edges of the room (stealth is informal – simply walking quietly, though the zombie will notice if the player comes too close or makes noise). To reach the next hallway, the player must either go past this enemy or eliminate it. If the zombie corners the player in the narrow exit, the player might use 2-3 bullets to put it down. **Ammo spent = progress gained** (an obstacle removed). If the player is hit, they might consider using their one healing item or toughing it out in caution status.
    
4. **Finding a Key Item (Puzzle setup):** Past the lounge is a small library. Here the player finds the **Moon Emblem key item** on a high shelf – but of course, it’s not just freely accessible. A simple **block pushing puzzle** presents itself: to reach the emblem on the shelf, the player needs to push a stepladder or movable crate into position. This puzzle is straightforward (push crate to marked spot under the shelf), akin to many _Resident Evil_ and _Zelda/Alundra_ puzzles. Solving it rewards the Moon Emblem. Perhaps reading a file in this room also gives a hint about a later puzzle (environmental storytelling).
    
5. **Unlocking a Door:** The player backtracks to the locked Moon door. On the way back, they realize the zombie in the lounge, if not killed, is now right by the path – a bit of adaptive difficulty: if they left it alive, they must carefully lure it away or expend ammo now. Using the **Moon Emblem** on the door unlocks a new area with a satisfying click (and the item is removed from inventory).
    
6. **New Area & Puzzle:** Through the Moon door, the player enters a generator room. It’s mostly dark. There’s an **electric switch puzzle** here: two doors (Door A and Door B) lead out of this room to different sub-areas, but the generator can only power one door at a time (a simple nod to subsystem management as a _contained puzzle_). A diagram on the wall shows the layout: Door A leads to the “Storeroom”, Door B to the “East Hallway.” The player must choose which to open first by flipping switches. For example, powering Door A first might let them into the Storeroom where they find a **Fuse** item and some ammo, but then an enemy ambush triggers on the way out. Powering Door B first might lead to a corridor with a tough enemy but directly to the next key item. The **order can be a puzzle/choice**: eventually the player needs both areas, but if done in the favorable order (perhaps hinted by a note or environmental clue), it’s a bit easier. In any case, the player will solve the generator puzzle by opening one door, exploring, then coming back and redirecting power to open the other, and so on. (Importantly, this is _not_ a complex UI-heavy system – just a switch on a console with perhaps two positions, clearly communicating the state).
    
7. **Climax Encounter:** After gathering the needed items (say the **Fuse** and maybe half of an **Sun Emblem** in those two sub-areas), the player returns to use the Fuse in an electrical panel that powers a final locked gate. As they approach the now-powered gate, a final enemy (or even a mini-boss creature) appears as a last challenge (e.g. a stronger monster that takes several shots or a careful dodge to get past). The player, with their remaining 5 bullets and maybe a knife, must either fight or evade this creature in a tense showdown in the tight hallway. The design here makes use of the limited space and resources to create a memorable **fight-or-flight moment**.
    
8. **Escape/End of Slice:** Using the Fuse opens the final gate. The player limps through the gate to safety – perhaps another safe room or the outside of the mansion – ending the section. A last save point could be here to conclude the demo. The section demonstrates all key elements: exploration, puzzles, resource management, and a couple of enemy encounters, all in a **focused, old-school survival horror style**.
    

Throughout this scenario, note that the player had to **juggle puzzle-solving with survival**: using items to progress while keeping an eye on ammo and health. Every step was about _finding the next key item or puzzle solution_ while _deciding how to handle threats_ on limited resources. This creates the classic **survival-puzzle loop** that keeps players on edge.

## Atmosphere and Tone

Even with simple mechanics, the atmosphere will sell the horror experience. We will draw on 2D pixel art strengths and classic horror cues:

- **Visuals:** Though pixel art, environments should be richly detailed with darkness, shadows, and maybe subtle animations (flickering lights, blood on the floor, etc.). We can utilize color and contrast to guide the player (safe areas might be warmly lit, dangerous areas dark and foreboding).
    
- **Audio:** Eerie ambient sound, distant monster groans, and a minimalist soundtrack that ramps up during enemy encounters will do a lot to create tension. Classic _Resident Evil_ had memorable save room music and creepy silence elsewhere; we can aim for something similar.
    
- **Story context:** We can keep the story minimal in this slice – perhaps notes or diary pages the player finds can hint at the backstory (why this place is filled with monsters or what the protagonist is looking for). A minimalist story keeps the focus on gameplay now, but having a _mystery_ (e.g. “What happened in this mansion?”) can motivate the player to explore further. This echoes how _Alundra_ or _Silent Hill_ delivered bits of lore via notes and environmental storytelling, enriching the atmosphere without lengthy cutscenes.
    

By limiting the scope to a small environment, we ensure we can polish these atmospheric details and mechanics finely. Players should feel both nostalgia for the old survival horror style and be drawn in by the immediate mystery and danger of this setting.

## Conclusion & Next Steps

In this document, we refocused the game design to use **only classic survival horror systems** that one would find in old-school _Resident Evil_ or similar titles. The result is a compact game segment that delivers **exploration, puzzle-solving, and survival tension** in a top-down 2D format. We avoided introducing any complex new subsystems or management mechanics in this slice, instead using simpler equivalents as one-off puzzles to keep the design lean. The guns, ammo, save points, and puzzles all work together to create a gameplay experience that is **accessible, familiar, and suspenseful** for players who love 90s-era horror games.

 

With this foundation in place and tested, we can later **iterate and expand**. Future enhancements might include introducing new mechanics or subsystems (for example, more elaborate uses of that power system, additional weapons or enemy types, deeper narrative elements, etc.), but those can be layered on once the core loop “feels right.” The immediate priority is to **nail the feel of classic survival horror** in this top-down context – the dread of walking into the unknown with just a few bullets and a puzzle to solve, the relief of finding a save point, and the triumph of outsmarting a challenge with clever resource use.

 

By channeling the **spirit of classic Resident Evil** (limited ammo, puzzles, backtracking exploration[bigbossbattle.com](https://bigbossbattle.com/sorry-were-closed-preview/#:~:text=,it%20a%20grungy%2C%20punk%20twist)) and the **perspective and puzzle style of games like Alundra or modern retro-horror (Viviette, Evil Tonight)**, this design should yield a compelling small-scale survival horror experience. Once we and our players are happy with this slice, we’ll have a strong template to build upon, gradually reintroducing any new ideas in a controlled manner. For now, the **motto is “keep it simple, keep it scary.”** Enjoy the tension – and save those bullets for when you really need them![longplays.org](https://longplays.org/infusions/longplays/longplays.php?longplay_id=13247#:~:text=Gameplay%20is%20like%20Resident%20Evil%3A,and%20dodge%20like%20a%20maniac)

Citations


![](https://www.google.com/s2/favicons?domain=https://bigbossbattle.com&sz=32) [Sorry We're Closed evolves Survival Horror with a third eye's view – Big Boss Battle (B3)](https://bigbossbattle.com/sorry-were-closed-preview/#:~:text=,it%20a%20grungy%2C%20punk%20twist)

![](https://www.google.com/s2/favicons?domain=https://residentevil.fandom.com&sz=32) [Typewriter | Resident Evil Wiki | Fandom](https://residentevil.fandom.com/wiki/Typewriter#:~:text=Early%20Games)

![](https://www.google.com/s2/favicons?domain=http://www.nintendoworldreport.com&sz=32) [Viviette Review - Review - Nintendo World Report](http://www.nintendoworldreport.com/review/49237/viviette-switch-review#:~:text=A%20truly%20horrifying%20puzzle%20experience)

![](https://www.google.com/s2/favicons?domain=https://longplays.org&sz=32) : [Evil Tonight Evil Tonight - World of Longplays](https://longplays.org/infusions/longplays/longplays.php?longplay_id=13247#:~:text=Gameplay%20is%20like%20Resident%20Evil%3A,and%20dodge%20like%20a%20maniac)