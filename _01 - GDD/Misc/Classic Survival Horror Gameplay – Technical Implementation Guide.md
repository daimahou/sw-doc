This document outlines the core gameplay systems for **Stillwake** – a classic survival horror vertical slice inspired by _Resident Evil 2_, _Viviette_, and _Evil Tonight_. Each section defines a **Definition of Done (DoD)** from the player’s perspective and provides **technical implementation guidance** for a basic-but-functional prototype in Unity (C#). The goal is to build a solid foundation for each feature, lean enough for a solo developer to implement quickly, but structured for future expansion.

## Inventory System

**Definition of Done:**

- The player can open and close an **Inventory UI** (e.g. via a button like `Tab` or `I`) to view all collected items.
    
- The inventory displays item **icons, names, and descriptions** for each item the player has. Items of the same type can stack or show a quantity.
    
- The player can **select and use or examine items** from the inventory. For example, using a healing item restores health, and using a key item on the correct object (door/puzzle) triggers its effect.
    
- Inventory capacity is limited (e.g. 6–8 slots) to enforce item management (mimicking classic survival horror limits).
    
- When an item is used or dropped, it is **removed from the inventory** (consumed or expended if applicable).
    

**Technical Implementation Notes:**

- **Item Data:** Define a ScriptableObject class for item definitions (e.g. `ItemData`) to store properties like ID, name, icon, description, item type (key, consumable, ammo, etc.), and any use parameters (healing amount, etc.)[unity.com](https://unity.com/how-to/separate-game-data-logic-scriptable-objects#:~:text=,player%20collects%2C%20uses%2C%20or%20equips). This allows easy item configuration in the Inspector and decouples item _data_ from game logic.
    
- **Inventory Structure:** Create an `InventoryManager` (could be a component on the Player or a singleton) that holds a list of current items. This might be a list of `ItemStack` (pair of `ItemData` and quantity). Expose methods like `AddItem(ItemData)`, `UseItem(ItemData)`, and `RemoveItem`.
    
- **Inventory UI:** Use Unity’s UI system (Canvas) to build an inventory panel. A grid or list of item slots can be a prefab (with an Image for icon and Text for name/count). When the inventory opens, populate the slots from `InventoryManager` data. Each slot/button can trigger an `OnItemSelected(ItemData)` function to handle using or examining the item.
    
- **Using Items:** Implement logic for item usage based on item type. For example, if the item is a healing consumable, calling `UseItem` should increase player health and then remove the item. If it’s a key item, using it might attempt to unlock a target (though often keys are used contextually via the object, see **Key Items/Locked Doors**).
    
- **Inspector & Prefabs:** Make the inventory UI a prefab or part of a UI Canvas in the scene. Use serialized fields in `InventoryManager` for maximum capacity, etc. For item pickup prefabs (world items), include a reference to the corresponding `ItemData` so that when the player picks it up, you call `InventoryManager.AddItem(itemData)` to add the correct item.
    

## Key Items

**Definition of Done:**

- The player can collect **key items** (unique items required to unlock doors or solve puzzles), which appear in the inventory like other items.
    
- Key items typically cannot be consumed or discarded freely – they exist until used in the correct context. Examining a key item may give a hint for its use (e.g. a key’s tag indicates which door it opens).
    
- When the player uses the correct key item on its corresponding locked door or puzzle, the item fulfills its purpose (e.g. unlocking the door) and is **removed from the inventory** if one-time use.
    
- If the player attempts to use a key item where it doesn’t apply, there is **no effect** (possibly a message like “Nothing happened” or “Can’t use this here” for feedback).
    

**Technical Implementation Notes:**

- **Item Identification:** Give each key item a unique identifier. This could be a simple string or enum (e.g. “SpadeKey”, “SilverKey”), or even reuse the `ItemData` object reference as the identifier. The locked door or puzzle that requires it will check against this ID.
    
- **Inventory Usage:** Implement a check in the `UseItem` logic for key items – for example, when a key item is “used,” have the game check if the player is in range of an interactive object (door, chest, etc.) that expects this key. A simpler approach is context-based: the player interacts with the door first, and the door script checks the inventory for the required key.
    
- **Key Item Class:** Consider subclassing or flagging key items. In `ItemData`, include a boolean like `isKeyItem` and a field for `keyID` or `targetDoorID`. This way, the door and item can be matched. For instance, a “Library Key” item might have `keyID = "LibraryDoor"`, and the Library Door object expects that ID.
    
- **Using Keys on Doors:** Either allow the player to select “Use” on the key item and then choose the door, or simply have the door auto-consume the key. Classic approach: when interacting with a locked door, if the player has the required key item, the door unlocks and the item is consumed. Implement a function like `UnlockWithKey(keyID)` on the door and call it when appropriate.
    
- **Feedback:** Use Unity’s UI or an on-screen prompt to inform the player (“It’s locked” when a door is locked without the key, or “Used the Library Key” when unlocking). You can leverage a simple `UIManager.ShowMessage(string)` for such prompts. Ensure the key item is removed after successful use (and possibly play an unlock sound).
    

## Locked Doors

**Definition of Done:**

- Certain doors in the environment are **locked** and cannot be opened without specific keys or conditions. When the player tries to open a locked door without the requirement, the door remains closed and the player receives feedback (e.g. a locked door sound or a text hint like “The door is locked”).
    
- Each locked door specifies a requirement to unlock – usually a particular key item, but it could also be tied to puzzle completion or another condition.
    
- When the player uses the correct key item or meets the required condition, the door **unlocks and opens**, allowing access to the new area. The unlocking should feel responsive (door opening animation or sound).
    
- Once unlocked (and especially if the game is saved), the door should remain permanently unlocked. The player can then open/close it freely.
    

**Technical Implementation Notes:**

- **Door Script:** Create a `Door` MonoBehaviour for interactive doors. It can have fields like `isLocked` (bool), `requiredKeyID` (string/enum or an `ItemData` reference), and maybe an `unlocked` state. If using animations, also store an Animator or Animation component reference.
    
- **Interaction Logic:** When the player interacts (presses “Use” or walks into the door trigger), the `Door` script should check:
    
    - If `isLocked` is true, then:
        
        - If a `requiredKeyID` is set, check the player’s Inventory for a matching key item. If found, consume that item and call `UnlockDoor()`. If not found, play a locked-door sound or show “It’s locked” message.
            
        - If the door is locked due to a puzzle, perhaps check a global game state or ask a `PuzzleManager` if that puzzle is solved.
            
    - If `isLocked` is false (already unlocked), then allow the door to open normally (e.g., load next scene or swing open).
        
- **Unlocking:** Implement `UnlockDoor()` in the `Door` script. This should set `isLocked = false`. If the door leads to another scene, you might now allow scene transition. If it’s within the same scene, you might play an Animator **Open** trigger (opening animation) or simply disable the collider/door graphic to simulate an open door. Ensure the key item is removed from inventory when unlocking.
    
- **Prefab & Inspector:** Make door objects prefabs with the `Door` script. In the Inspector, set the `requiredKeyID` for each locked door (e.g. assign the specific Key Item ScriptableObject or an ID string). If using an Animator, hook up the animation states (closed→open). Test that interacting with the door without the item doesn’t open it, and with the item does open.
    
- **Future Expansion:** The door system can be expanded to handle various conditions (keys, puzzles, even scripting triggers). For now, a simple key check is sufficient. Keep the code modular (e.g., door doesn’t directly remove the item; it could call an `InventoryManager.UseItem(keyItem)` which handles removal and returns success/failure). This will make it easier to modify item use behavior later.
    

## Ammo and Healing Management

**Definition of Done:**

- The player has an **ammo count** (for one or more weapon types) that decreases when shooting and cannot shoot when out of ammo. The current ammo (and maybe total reserve ammo) is visible on the UI.
    
- The player can collect **ammo pickups** in the environment. Picking up ammo increases the available ammo count (e.g. +10 bullets). Ammo is a limited resource – the player must manage shots carefully.
    
- The player has a **health value** represented (e.g. by a health bar or health points display). When injured by enemies or traps, this health decreases.
    
- The player can use **healing items** (e.g. first-aid kits, herbs) to restore some health. Using a healing item consumes it and increases the player’s health up to a maximum (without exceeding the max).
    
- Both ammo packs and healing items are limited and must be picked up in the world (no infinite supply). These items appear in the inventory or HUD with their quantities.
    

**Technical Implementation Notes:**

- **Ammo Tracking:** For a simple prototype, you might have just one weapon (say a pistol). Maintain an `int ammoCount` (and maybe `ammoInClip` vs `ammoReserve` if you implement reloading). Display this on the UI (e.g. “Ammo: 5/30”). If multiple weapons, you could have a dictionary of ammo types or include ammo as an item in the inventory.
    
- **Ammo Pickup:** Create an `AmmoPickup` script for ammo items in the world with a field for amount and ammo type. When the player collides or interacts with it, increase the player’s ammo count and destroy the pickup. For example, `player.ammoCount += pickup.amount;` then `Destroy(pickup.gameObject)`. Tie this into the inventory if ammo is represented there (or update UI directly if tracked separately).
    
- **Healing Items:** Healing items (like a “Med Kit” or “Herb”) are inventory items. When used via the inventory, call a `Player.Heal(amount)` method. That method increases the player’s health by the item’s heal amount (not exceeding max health) and perhaps plays a heal animation or sound. Finally, remove the item from inventory. Make sure to update the health UI immediately.
    
- **Health System:** Give the player a `Health` component or simply variables for `currentHealth` and `maxHealth`. Similar for enemies. When the player takes damage (from enemy attacks), reduce `currentHealth` and update the UI. If `currentHealth` drops to 0 or below, trigger the player death sequence (e.g., disable controls, play death animation or screen, and show Game Over).
    
- **UI Indicators:** Use a UI Slider or Image fill for the health bar. For ammo, a simple text is sufficient. Update these in real-time (e.g., via an `UpdateHUD()` method called whenever health or ammo changes). If using Unity’s new Input System and UI Toolkit, you can bind these values; but updating via script is fine for a prototype.
    
- **Balance & Limits:** Set reasonable limits for ammo and health. For instance, `maxHealth` could be 100, and each healing item restores 20. Ammo might cap at some number to prevent overflow. These values should be easily tweakable in the Inspector or via the ScriptableObject definitions for those items.
    

## Limited Resource Pickups

**Definition of Done:**

- All **resource pickups** (ammo packs, healing items, etc.) in the level are limited in quantity and placed deliberately. Once the player picks up an item, it is removed from the world and **cannot be collected again** (it doesn’t respawn).
    
- The distribution of resources is sparse – the player should **feel the scarcity** of ammo and healing. This reinforces the survival horror experience (the player is usually vulnerable and under-armed, forced to manage resources carefully[itch.io](https://itch.io/games/made-with-unity/tag-survival-horror#:~:text=Explore%20games%20made%20with%20Unity,have%20them%20show%20up%20here)).
    
- The game communicates what item was picked up (e.g., “Picked up 10 Handgun Ammo” or “Picked up First Aid Kit”) via a quick UI message, so the player knows their resource counts changed.
    
- If the game has a save/load, the state of picked-up items persists (an item picked up stays gone after saving and loading).
    

**Technical Implementation Notes:**

- **Pickup Prefabs:** Design prefabs for each pickup type (ammo box, health kit, etc.) with a visible object (2D sprite or 3D model) and a trigger collider. Attach a script (e.g., `PickupItem`) with fields for what it gives: perhaps an `ItemData reference` or an enum for type and an integer amount.
    
- **Collection Logic:** When the player’s collider or interaction ray hits the pickup, have the `PickupItem` script add the resource to the player and then destroy itself. For example: if `type == Ammo`, call `player.AddAmmo(amount)`. If it’s a heal item, you might instead call `InventoryManager.AddItem(healthItemData)` to put it in inventory. Ensure one pickup cannot be collected twice (destroy it on first pickup).
    
- **Feedback:** Use a small on-screen text or a sound to confirm pickups. A common practice is to display the item name and amount. You can do this via a UI Text that you set with the pickup’s info on trigger, or simply rely on the player checking their inventory/ UI for updated values.
    
- **Resource Scarcity Design:** Place only a few pickups in the scene. For a vertical slice, for example, you might have 30 bullets total and 2 healing items available. This ensures the player cannot eliminate all threats easily and must consider evasion or puzzle-solving as alternatives – a core survival horror vibe.
    
- **Persistence:** If implementing save/load, each pickup could have a unique ID (e.g., “AmmoPickup_1”). Maintain a list of picked IDs in the saved game data. On scene load, disable/destroy any pickup whose ID is in the saved list. For a quick prototype without full save, persistence may not be needed, but keep this approach in mind for expansion.
    
- **Testing:** Playtest the level with minimal pickups to verify that the game is challenging but possible. Adjust ammo counts or health restored as needed. Because resources are limited, the exact amounts matter for a balanced experience.
    

## Top-Down Shooting

**Definition of Done:**

- The player can **aim and shoot** a weapon in a top-down perspective. Aiming is typically 360° (using mouse position or right-stick on a controller to direct aim). The player’s character or reticle clearly points toward the aim direction.
    
- Firing the weapon launches a **projectile or hitscan** that can hit enemies. Each shot consumes one unit of ammo (if available).
    
- When the player shoots, there is immediate feedback: a muzzle flash or firing animation, sound effect, and the target enemy (if hit) reacts (takes damage, possibly plays a hit animation).
    
- The player **cannot fire if out of ammo** – pulling the trigger with zero ammo should result in a dry click or no action, indicating the need to reload or find ammo.
    
- The shooting mechanic is simple but functional: no complex recoil or weapon sway in this prototype, just point-and-shoot. However, there may be a basic fire rate limit so the player cannot shoot infinitely fast.
    

**Technical Implementation Notes:**

- **Player Aiming:** If using mouse & keyboard, one approach is to rotate the player (or the gun object) to face the mouse cursor’s world position. For example, you can cast a ray from camera to mouse position to get a point on the game plane, then set `player.rotation = Quaternion.LookRotation(targetPoint - player.position)`. In 2D, set the `transform.right` or use `Atan2` to point a sprite towards the cursor. If using a twin-stick controller, read the right stick axis and rotate/aim accordingly.
    
- **Firing Mechanism:** Create a `Weapon` script (could be on the player or on a child gun object). This script handles input for shooting. On fire input (e.g., left click or right trigger), check if ammo > 0. If yes, **spawn a projectile** or perform a raycast:
    
    - **Projectile method:** Instantiate a bullet prefab at the muzzle position, oriented in the aim direction. The bullet prefab should have a script to move forward (e.g., using `Rigidbody.AddForce` or simply Translate in Update) and detect collisions (OnTriggerEnter for hitting an enemy). When a bullet hits an enemy, it calls the enemy’s damage function and then destroys itself.
        
    - **Raycast method:** Raycast from the gun in the aim direction out to a certain range. If it hits an enemy collider, apply damage directly (simulate an instant hit). You can still spawn a visual bullet tracer or effect for feedback.
        
- **Ammo Deduction:** Each successful shot should reduce the ammo count by one. Update the UI text for ammo. If ammo reaches 0, prevent further shots. (Optionally, play an “empty clip” sound if the player tries to shoot without ammo.)
    
- **Fire Rate:** To avoid spamming, you can include a fire rate limit (e.g., one shot every 0.2 seconds). Implement this with a cooldown timer or by using Unity’s Invoke/Coroutine to delay the next shot. This detail can be tuned or even skipped for a basic slice, depending on desired pacing.
    
- **Effects and Feedback:** Even in a prototype, adding a small muzzle flash, shoot sound, and bullet impact effect improves feel. Use the Unity ParticleSystem or an animated sprite for muzzle flash, and an AudioSource to play gunshot sound. These can be triggered in the Weapon script when firing.
    
- **Hit Detection:** Ensure enemies have colliders (2D or 3D as appropriate) and are on a layer that bullets/raycast will hit. Likewise, to prevent friendly fire, the player or other objects could be on separate layers that the bullets ignore. Configure Unity’s Layer Collision Matrix as needed so bullets only collide with the intended targets.
    
- **Testing:** Test the shooting against an enemy target to fine-tune projectile speed or raycast range, damage, etc. The shooting should feel responsive – if using projectiles, they should move fast enough to practically hit the target instantly at short ranges.
    

## Damage & Health Systems

**Definition of Done:**

- Both the player and enemies have finite health. When an entity takes damage, its health is reduced. **If the player’s health reaches 0, the player dies**, triggering a game over or checkpoint reload. If an enemy’s health reaches 0, the enemy dies (is removed or plays a death animation).
    
- The player is aware of their health status via a **health bar or indicator** on the HUD. Enemies might not have visible health bars (to the player) in classic survival horror, but the player can tell an enemy is weakened via visual cues (not required for the prototype, but could be a simple flash or change in animation).
    
- The **damage system** accounts for different damage sources: enemy attacks hurt the player, player weapons hurt enemies. It might also cover environmental hazards if any (e.g., explosives or traps).
    
- Taking damage provides feedback: the player could flash red or have a hurt sound, and an enemy might flinch or flash when hit. These effects can be minimal for now.
    
- The player can recover health using healing items (as covered in the inventory/consumable system), but cannot exceed the maximum health.
    

**Technical Implementation Notes:**

- **Health Component:** Implement a `Health` class or integrate health into existing scripts (e.g., PlayerController and EnemyAI). This should have fields for `maxHealth` and `currentHealth`, and methods like `TakeDamage(int amount)` and `Heal(int amount)`. When `TakeDamage` is called:
    
    - Subtract the damage amount from `currentHealth`.
        
    - If the entity is the player, update the health UI. If it’s an enemy, you might not have UI but could play a hit effect.
        
    - Check if `currentHealth <= 0`. If yes, call a `Die()` method.
        
- **Player Death:** In the player’s `Die()` method, trigger a **Game Over** sequence. For a prototype, this could simply be a UI message “You Died” and a reload of the scene or reset to a checkpoint. Disable player movement/shooting when dead. (Later, you could integrate a save system to allow continue from last save.)
    
- **Enemy Death:** In the enemy’s `Die()` method, play a death animation or particle (if available) and then destroy the enemy GameObject. Ensure the enemy can only die once (set a flag or disable its collider after death). You might also drop loot or a key item on death if design calls for it, but if not needed, simply remove the enemy.
    
- **Damage Application:** Decide how damage is inflicted:
    
    - **From Bullets:** The bullet script or raycast should call `enemyHealth.TakeDamage(damageAmount)`. To facilitate this, you can give enemies a tag like “Enemy” and do `if(hit.collider.CompareTag("Enemy")) { hit.collider.GetComponent<Health>().TakeDamage(damage); }`. Alternatively, use an interface `IDamageable` that both player and enemy implement, allowing a generic `damageable.TakeDamage(amount)`.
        
    - **From Enemy Attacks:** If enemies attack via collision (e.g., touching the player deals damage), use the enemy’s trigger collider and on `OnTriggerEnter` check for the player, then call `playerHealth.TakeDamage(enemyDamage)`. Or if using an animation event for an attack, you can cast a ray or use Physics. OverlapSphere to hit the player within range.
        
- **Invincibility Frames:** For the player, consider a brief invincibility period after taking damage (common in games to avoid rapid multi-hits). This can be as simple as a boolean “isInvincible” for 1-2 seconds where further damage is ignored. Flash the player sprite or model during this time as feedback.
    
- **Health UI:** Use a UI Slider or a series of heart icons for player health. Update it in the `TakeDamage` and `Heal` methods. Ensure it does not drop below 0 or exceed max. You might color-code it (green/yellow/red) based on percentage to mimic survival horror caution/danger statuses.
    
- **Balancing:** For the vertical slice, you might set the player’s max health to a modest value (say 100 or even a smaller scale like 10, depending on your damage units) and enemy damage so that a few hits can kill the player. This ensures tension. Test that the healing items restore a meaningful chunk (e.g., 50% of health) so each one is valuable.
    

## Basic Enemy AI

**Definition of Done:**

- The game features at least one type of **enemy** that actively behaves and poses a threat to the player. The enemy can:
    
    - **Patrol or Idle** when the player is not near (e.g. wander a bit or stand still, creating anticipation).
        
    - **Detect the player** if the player comes within a certain range or line of sight. Once detected, the enemy switches to chase/attack behavior.
        
    - **Chase the player** when in pursuit, moving towards the player’s position.
        
    - **Attack the player** when in close range (for example, a melee attack if it’s a zombie-like creature). If the attack lands, it inflicts damage to the player’s health.
        
- The enemy’s behavior transitions make sense: if the player escapes (goes out of detection range), the enemy either returns to its idle/patrol state or searches briefly and then gives up.
    
- The enemy can be **defeated by the player’s attacks**. When its health reaches zero, it dies as described in the Damage system.
    
- Only basic AI is required; the enemy doesn’t need complex navigation for the vertical slice (it can be a simple floater or use Unity’s navmesh for pathfinding if obstacles exist). The focus is to demonstrate the classic survival horror cat-and-mouse dynamic.
    

**Technical Implementation Notes:**

- **State Machine:** Implement enemy behavior using a simple Finite State Machine (FSM) approach for clarity. Define states like _Idle_, _Patrol_, _Chase_, _Attack_, _Dead_. You can use an `enum EnemyState { Idle, Patrol, Chase, Attack, Dead }` and a variable `currentState`[wayline.io](https://www.wayline.io/blog/unity-enemy-ai-finite-state-machine#:~:text=An%20FSM%2C%20at%20its%20core%2C,dictates%20how%20the%20enemy%20behaves). Each frame (Update), have the enemy’s AI script perform logic based on the current state.
    
- **Idle/Patrol State:** In Idle, the enemy might just stand or shamble in place. In Patrol, if you want, give the enemy a simple route (e.g., walk back and forth between two points) or a wander radius. This makes the world feel alive. This is optional for a vertical slice; even a stationary enemy that only moves when the player is near can suffice.
    
- **Detection:** Give the enemy a **detection radius** (float value). In the Update of Idle/Patrol, check the distance to the player (and/or a line-of-sight ray if you want more realism). If the player comes within range (and optionally if not blocked by walls), switch state to _Chase_. For example: `if(Vector3.Distance(player.pos, enemy.pos) < detectRange) currentState = Chase;`[wayline.io](https://www.wayline.io/blog/unity-enemy-ai-finite-state-machine#:~:text=The%20magic%20of%20an%20FSM,enters%20its%20line%20of%20sight). You can visualize detection with a trigger sphere collider as well, but a distance check is straightforward.
    
- **Chase State:** In Chase, the enemy moves toward the player. If using a 3D environment, consider using a **NavMeshAgent**: call `agent.SetDestination(player.position)` each frame or when player moves. This handles pathfinding around obstacles. If using 2D or not using navmesh, you can simply do a direct movement: `transform.position = Vector3.MoveTowards(transform.position, player.position, chaseSpeed * Time.deltaTime)`. Ensure the enemy faces the player (optional). If the player goes out of a certain range (e.g., the enemy has chased too far or lost line of sight), you can switch back to Idle/Patrol[wayline.io](https://www.wayline.io/blog/unity-enemy-ai-finite-state-machine#:~:text=%2F%2F%20Inside%20the%20Chase%20case,if%20player%20gets%20too%20far). This prevents enemies chasing forever off-screen.
    
- **Attack State:** If the enemy is within attack range (a smaller radius), switch to Attack. In Attack state, the enemy stops moving and performs an attack. This could be a trigger hit or an animation. A simple approach: when entering Attack state, deal damage to the player (maybe immediately or with a short delay) and then either go back to Chase or Idle. For instance, a zombie might swipe at the player and then if the player is still close, continue attacking; if the player ran away, go back to chase. You might give the enemy an attack cooldown so it doesn’t damage the player every single frame.
    
- **State Transitions & FSM Implementation:** A basic FSM can be implemented with a `switch(currentState)` in Update[wayline.io](https://www.wayline.io/blog/unity-enemy-ai-finite-state-machine#:~:text=void%20Update%28%29%20,chaseDistance%29)[wayline.io](https://www.wayline.io/blog/unity-enemy-ai-finite-state-machine#:~:text=case%20EnemyState,break%3B). Change `currentState` as conditions are met. This approach is simple and effective: for example, in _Chase_ case, if `distanceToPlayer < attackRange` then `currentState = Attack`; in _Attack_ case, if `distanceToPlayer > attackRange` then `currentState = Chase`; if `distanceToPlayer > loseSightRange` then `currentState = Patrol`. Keep it **simple and deterministic** – avoid too many states or complex transitions in the prototype (common mistake is over-engineering AI; start with just a few states and clear conditions[wayline.io](https://www.wayline.io/blog/unity-enemy-ai-finite-state-machine#:~:text=Common%20Pitfalls%20and%20How%20to,Avoid%20Them)).
    
- **Enemy Attack Implementation:** You can handle damage in various ways. One approach: during Attack state, use a trigger collider on the enemy as a “hitbox” that is enabled during the attack animation. When the player is in that trigger, apply damage. For simplicity, you could also just check distance in Attack state and directly call `playerHealth.TakeDamage(attackDamage)` every X seconds if the player remains in range.
    
- **Animator Integration:** If you have animations, you can also utilize Unity’s Animator with state machine behaviors. For example, set up animation states for Idle, Walk (chase), Attack, and Death. These can be triggered by parameters, and you can sync your FSM with the animator (set a parameter “isChasing” true/false, etc.). However, for a quick prototype, animations are polish – you can use simple placeholder animations or none at all, focusing on logic.
    
- **Prefabs & Tuning:** Make the enemy a prefab with its AI script, collider, maybe a Rigidbody (if needed for physics/pushback), and Health component. Expose variables in Inspector for speeds, ranges, damage, etc., so you can tweak difficulty. For example, `detectRange = 5`, `attackRange = 1`, `chaseSpeed = 2`, `attackDamage = 20`. Tune these values during playtesting to get a fair challenge (e.g., ensure the player has a chance to run or shoot the enemy before taking too much damage).
    

## Puzzles

**Definition of Done:**

- The vertical slice features at least one **environmental puzzle** that the player must solve to progress (beyond just finding keys). This could be a simple **code lock**, a lever or switch puzzle, a **riddle**, or an item-placement puzzle typical of survival horror games.
    
- The puzzle should have a **clear goal and feedback**: the player knows what they need (e.g., a 4-digit code, or 3 medallions to put into slots) through clues, and when they solve it, there is an obvious result (a door unlocks, a compartment opens to reveal a key item, etc.).
    
- The player can interact with the puzzle interface or elements. For example, if it’s a keypad, the player can input numbers; if it’s a circuit connecting puzzle, they can toggle switches. The controls should be intuitive and explained if needed (even if just via environmental hint).
    
- **Definition of Done** is met when solving the puzzle causes the intended game state change **without requiring developer intervention**: i.e., the puzzle logic self-contains the win condition and triggers the outcome (like unlocking a door), and it can be solved entirely by player actions.
    
- The puzzle can be reset or tried again if the player fails an attempt (if applicable). For a code lock, entering a wrong code might just do nothing (allowing retries). The game shouldn’t soft-lock due to puzzle failure.
    

**Technical Implementation Notes:**

- **Puzzle Design:** Keep the puzzle **simple but representative**. For instance, a common design in horror games is a keypad lock: the player finds a code in a note and must enter it to open a door. Another could be a set of switches that must be in correct positions. Decide on one puzzle and implement it fully.
    
- **Puzzle Manager vs. Self-Contained:** For one-off puzzles, you can handle the logic within a specific script (e.g., `KeypadLock` script attached to the keypad object). This script would contain the correct code and track player input. When the correct sequence is entered, it triggers an event (like unlocking a linked door). For multiple puzzles or a more scalable approach, you could use a central `PuzzleManager` to keep track of puzzle states and solutions, but that might be overkill for a vertical slice.
    
- **Interaction Workflow:** If using a keypad example:
    
    - The player interacts with the keypad (perhaps by focusing on it and pressing an “Interact” key).
        
    - This brings up a UI of keypad buttons. The player can click numbers (or press number keys) to enter a code.
        
    - The `KeypadLock` script compares the entered code to the preset solution (defined in Inspector or hardcoded).
        
    - If correct, it might call `targetDoor.UnlockDoor()` (if you have a reference to the door) or toggle some mechanism. Provide feedback like a green light or sound on success. If incorrect, maybe play an error beep.
        
- **Linking Puzzle to Outcome:** Easiest method: in the puzzle script, drag the Door object in the Inspector as a public reference, and call its unlock method when solved. Alternatively, use UnityEvents: the puzzle script could have a UnityEvent `OnSolved` that you hook up in the editor to the door’s unlock function. Using events makes it easy to connect different outcomes without hard-coding references.
    
- **Item Combination Puzzle:** If the puzzle involves placing items (e.g., “place three emblems into slots”), treat it similarly to locked doors: each slot could be an interactable that checks the player’s inventory for a specific item. When all required items are placed, the puzzle is solved. You might update the environment (e.g., show the item in the slot) and then remove it from inventory. Once all are placed, trigger whatever outcome (door opens, etc.).
    
- **Visual Hints:** To guide the player, include clues in the environment. For a prototype, this might simply be a UI text or note object explaining the puzzle (“The door is sealed by some mechanism. Perhaps a code is written somewhere.”). If a code is needed, place the code in a note item or scribble on a wall texture. This isn’t strictly technical, but it ensures the puzzle is solvable logically.
    
- **Testing & Robustness:** Test the puzzle thoroughly: enter wrong inputs, edge cases like leaving the puzzle mid-way (pressing Esc to exit a keypad, etc.), and ensure the game still works. If the puzzle is solved, make sure it can’t be re-solved or doesn’t break if the player interacts again (you might disable the puzzle interaction once solved or change its prompt to “Solved”). If using the save system, mark the puzzle as solved in save data so it remains solved on load (and the door stays unlocked, etc.).
    

## Save/Load System

**Definition of Done:**

- The game provides a way to **save the player’s progress** in the vertical slice and later **load** from that save. In classic survival horror style, this might be at specific save points (e.g., a typewriter or another in-world object), but for prototype purposes, at least one save location or method is available.
    
- When the player saves, the game stores the necessary data: at minimum, the player’s current **position**, **health**, **inventory items** (and their quantities), **ammo count**, and the state of world elements (which doors are unlocked, which puzzles solved, which pickups have been taken, etc.).
    
- Loading the game restores the player to the saved state: the player spawns at the saved position (or at a designated spawn point if that’s simpler), with the same health and inventory they had, and the world reflects the progress (previously unlocked doors stay unlocked, puzzles remain solved, items that were picked up do not respawn).
    
- The save system should be reliable and not overly complex (a single save slot is acceptable for now). The player should receive feedback upon saving (e.g., “Game Saved” message).
    
- Definition of Done is achieved if a player can save, then quit or reset, load the game, and continue roughly where they left off with the appropriate conditions. (Full pause menu integration or multiple slots are not required for the slice, but can be added later.)
    

**Technical Implementation Notes:**

- **Data to Save:** Define a serializable structure (class or struct) to hold game state. For example, a `GameData` class with fields for player health, player position (Vector3 or some representation), current scene (if using multiple scenes), a list of inventory item IDs and counts, ammo count, and flags for world state (could be a list of unlocked door IDs, solved puzzle IDs, collected pickup IDs).
    
- **Saving Method:** For a quick implementation, you can use Unity’s `JsonUtility` to serialize the `GameData` object to a JSON string, then write it to a file in `Application.persistentDataPath`. This ensures the data persists between sessions. Avoid relying solely on PlayerPrefs for complex data (PlayerPrefs is fine for prototypes but not ideal for full games)[reddit.com](https://www.reddit.com/r/Unity3D/comments/eakh1m/unity_tip_saving_data_with_json_and_playerprefs/#:~:text=Playerprefs%20isn%27t%20recommended,System). However, for a vertical slice prototype, PlayerPrefs could be used to store the JSON string or a few key values if you want to avoid file I/O.
    
- **Save Trigger:** Create a `SavePoint` object (for example, a desk with a notebook) with a collider. When the player interacts (press a key in range), call a `SaveGame()` function. This function gathers the data:
    
    - Find the player object, read its position and health.
        
    - Get the inventory contents (e.g., loop through InventoryManager items).
        
    - Get the ammo count(s).
        
    - Get world state: you might have a global manager that tracks unlocked doors or you can query door objects (e.g., find all Door objects and record which ones are unlocked). Similarly for puzzles solved and pickups taken (you could have each pickup add itself to a collected list in InventoryManager when picked).
        
    - Populate the `GameData` structure with these values.
        
    - Serialize to JSON and write to file (e.g., `File.WriteAllText(Application.persistentDataPath + "/save1.json", jsonData)`).
        
    - Optionally, display a “Game Saved” confirmation on screen.
        
- **Loading Method:** Implement a `LoadGame()` that does the inverse. It should read the file, deserialize JSON to `GameData`, then apply it:
    
    - Set the player’s position to the saved position (you might need to handle spawning at a safe spot or scene loading if multiple scenes – possibly not needed if your vertical slice is one scene).
        
    - Set player health, ammo, etc.
        
    - Restore inventory: clear current inventory then add items from saved list (recreating them via their IDs or references).
        
    - Restore world state: for each door ID in saved unlocked list, find that door in the scene and call `UnlockDoor()` on it so it’s open. Destroy or deactivate any pickups that were marked as collected (if you track those).
        
    - If puzzles need resetting or solving, call puzzle scripts to set them solved if needed (or simply don’t allow a solved puzzle to reset by design).
        
- **Testing Save/Load:** During development, test that saving and then immediately loading (in the same play session) correctly sets the state. Then test saving, stopping the game, playing again and loading. Ensure no important data is missing (inventory items should match exactly, health and ammo should be the same, etc.). Pay special attention to objects that were destroyed (like enemies or pickups); one approach for enemies is not to save their exact positions but simply whether they are dead or alive. For the slice, you could assume the player either kills or avoids enemies in one session and you may not need to respawn them on load if dead (unless you want to).
    
- **Limitations:** A single save slot with manual trigger is simplest. If time permits, integrate it with a UI (e.g., a save menu) or use an in-game object to initiate save. Also, remember to handle edge cases like saving when near death (on load they might instantly die if an enemy was next to them – maybe not an issue in a slice with no continuous simulation on load).
    
- **Persist through Sessions:** By using a file or PlayerPrefs, the save should persist after closing the game. If using PlayerPrefs for quickness, use `PlayerPrefs.SetString("SaveData", jsonString)` and `PlayerPrefs.Save()`. Just note that PlayerPrefs is essentially registry storage and best for small data; a proper file is more scalable for a full game.
    

---

Each of these systems meets a basic **Definition of Done** for the vertical slice, ensuring the core survival horror mechanics are in place. By keeping the implementations simple and modular, the solo developer can build them in a short time. At the same time, using solid Unity practices (ScriptableObjects for data-driven design, FSM for AI, event-driven puzzle triggers, file-based saving, etc.) will provide a strong foundation to expand these systems in the future. The vertical slice should now demonstrate classic survival horror gameplay: managing limited inventory resources[itch.io](https://itch.io/games/made-with-unity/tag-survival-horror#:~:text=Explore%20games%20made%20with%20Unity,have%20them%20show%20up%20here), overcoming locked-door puzzles, battling or avoiding enemies with scarce ammo, and the ability to save progress – all the essential ingredients for a tense and engaging experience.

Citations

[

![](https://www.google.com/s2/favicons?domain=https://unity.com&sz=32)

Separate Game Data and Logic with ScriptableObjects | Unity

https://unity.com/how-to/separate-game-data-logic-scriptable-objects

](https://unity.com/how-to/separate-game-data-logic-scriptable-objects#:~:text=,player%20collects%2C%20uses%2C%20or%20equips)[

![](https://www.google.com/s2/favicons?domain=https://itch.io&sz=32)

Top games made with Unity tagged Survival Horror - itch.io

https://itch.io/games/made-with-unity/tag-survival-horror

](https://itch.io/games/made-with-unity/tag-survival-horror#:~:text=Explore%20games%20made%20with%20Unity,have%20them%20show%20up%20here)[

![](https://www.google.com/s2/favicons?domain=https://www.wayline.io&sz=32)

Simple Enemy AI in Unity with Finite State Machines - Wayline

https://www.wayline.io/blog/unity-enemy-ai-finite-state-machine

](https://www.wayline.io/blog/unity-enemy-ai-finite-state-machine#:~:text=An%20FSM%2C%20at%20its%20core%2C,dictates%20how%20the%20enemy%20behaves)[

![](https://www.google.com/s2/favicons?domain=https://www.wayline.io&sz=32)

Simple Enemy AI in Unity with Finite State Machines - Wayline

https://www.wayline.io/blog/unity-enemy-ai-finite-state-machine

](https://www.wayline.io/blog/unity-enemy-ai-finite-state-machine#:~:text=The%20magic%20of%20an%20FSM,enters%20its%20line%20of%20sight)[

![](https://www.google.com/s2/favicons?domain=https://www.wayline.io&sz=32)

Simple Enemy AI in Unity with Finite State Machines - Wayline

https://www.wayline.io/blog/unity-enemy-ai-finite-state-machine

](https://www.wayline.io/blog/unity-enemy-ai-finite-state-machine#:~:text=%2F%2F%20Inside%20the%20Chase%20case,if%20player%20gets%20too%20far)[

![](https://www.google.com/s2/favicons?domain=https://www.wayline.io&sz=32)

Simple Enemy AI in Unity with Finite State Machines - Wayline

https://www.wayline.io/blog/unity-enemy-ai-finite-state-machine

](https://www.wayline.io/blog/unity-enemy-ai-finite-state-machine#:~:text=void%20Update%28%29%20,chaseDistance%29)[

![](https://www.google.com/s2/favicons?domain=https://www.wayline.io&sz=32)

Simple Enemy AI in Unity with Finite State Machines - Wayline

https://www.wayline.io/blog/unity-enemy-ai-finite-state-machine

](https://www.wayline.io/blog/unity-enemy-ai-finite-state-machine#:~:text=case%20EnemyState,break%3B)[

![](https://www.google.com/s2/favicons?domain=https://www.wayline.io&sz=32)

Simple Enemy AI in Unity with Finite State Machines - Wayline

https://www.wayline.io/blog/unity-enemy-ai-finite-state-machine

](https://www.wayline.io/blog/unity-enemy-ai-finite-state-machine#:~:text=Common%20Pitfalls%20and%20How%20to,Avoid%20Them)[

![](https://www.google.com/s2/favicons?domain=https://www.reddit.com&sz=32)

Unity Tip: Saving data with JSON and PlayerPrefs. : r/Unity3D

https://www.reddit.com/r/Unity3D/comments/eakh1m/unity_tip_saving_data_with_json_and_playerprefs/

](https://www.reddit.com/r/Unity3D/comments/eakh1m/unity_tip_saving_data_with_json_and_playerprefs/#:~:text=Playerprefs%20isn%27t%20recommended,System)