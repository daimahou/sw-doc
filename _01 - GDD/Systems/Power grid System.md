## 1 · Purpose

Provide a flexible **room‑by‑room energy economy** that layers strategic resource management onto exploration, puzzle‑solving, and survival tension. The system governs how electricity is generated, distributed, and consumed by doors, security devices, environmental props, and **Comm‑Link Relays**.

---

## 2 · Design Goals

- **Meaningful Choices :** Force players to decide which devices stay online versus which risks they’ll accept in darkness or vulnerability.
    
- **Spatial Puzzles :** Leverage cable routing, circuit breakers, and fuse scarcity to turn level traversal into a power‑budget puzzle.
    
- **Synergy with Comm‑Link :** Make turning Nodes on/off a compelling trade‑off, deepening the signal‑range mechanic.
    
- **Fail‑Soft Safety :** Avoid true soft‑locks by ensuring recoverable backup paths or emergency generators.
    

---

## 3 · Core Concepts & Rules

|Concept|Description|
|---|---|
|**Power Budget**|Each _Room_ (unity trigger volume) has a `maxCapacity` (e.g., 7 units). A live **Generator**, **Battery Bank**, or **Grid Tap** feeds that capacity.|
|**Consumers**|Every powered actor implements `IPowerConsumer` with a `consumption` value.• **Doors:** 1–5 units (motor strength).• **Security Systems:** 2–4 units (turrets, lasers, cameras).• **Life Support / Pumps:** 2–3 units.• **Comm‑Link Relay Node:** 3 units default.|
|**Dynamic Allocation**|Breaker panels expose a toggle UI for each consumer. Disabling frees capacity; enabling reserves it (device self‑activates).|
|**Fuses & Grades**|Physical items that unlock a breaker slot.• _Low‑Amp_ = 1 unit, single consumer.• _High‑Amp_ = 3 units, can daisy‑chain multiple consumers (rare).|
|**Cable Routing**|Drag‑out `PowerCable` prefab to link adjacent rooms, forwarding surplus capacity (signal degrades with length, –1 unit every 15 m).|
|**Overload & Brownout**|If total `consumption > capacity`, breakers auto‑trip (oldest device first). Generators may _surge_, temporarily reducing capacity by 1‑2 units (configurable).|
|**Emergency Bypass**|`BypassSwitch` overrides breaker logic for 30 s, drawing from backup capacitor (one‑shot). Intended for set‑piece chases.|

---

## 4 · Primary Player Loop

1. **Survey** room power meter & device list at breaker panel.
    
2. **Optimise**: disable non‑essentials (lights, cameras) → free units.
    
3. **Route** spare capacity via cables or fuse swaps to unlock doors / enable Nodes.
    
4. **Execute** objective beyond current range or locked area.
    
5. **Reset** configuration to stabilise grid before moving on (optional risk vs time).
    

---

## 5 · UI & Feedback

|Channel|Implementation|
|---|---|
|**Breaker Panel UI**|Touchscreen lists consumers with coloured load bars (green OK, yellow near max, red overload).|
|**Room Power Meter**|3D gauge beside door; needle dips when devices activate.|
|**Device Indicators**|Animated LED strip glows if powered; flickers under brownout.|
|**Audio Cues**|Fuse insertion = metallic thunk; overload = klaxon + breaker snap.|
|**Surge Warning**|Ceiling lights flicker twice 2 s before generator surge.|

---

## 6 · Tunable Parameters

|Variable|Default|Designer Notes|
|---|---|---|
|**Room `maxCapacity`**|7 units|Early game: 5–6; late: 8–10.|
|**Door Cost**|1–5 units|Heavy blast doors = 5.|
|**Security Device Cost**|3 units|Balances stealth vs safety.|
|**Comm‑Link Node Cost**|3 units|Creates dilemma with doors.|
|**Cable Loss**|1 unit / 15 m|Adjustable per difficulty.|
|**Surge Frequency**|90 ±15 s|RNG seed per generator.|
|**Bypass Duration**|30 s|Cool‑down: 120 s.|

---

## 7 · Failure States & Safeties

- **Room Lockout:** All doors unpowered ⇒ player trapped; mitigated by _Manual Crank Override_ on at least one exit.
    
- **Grid Collapse:** Generator hits 0 capacity ⇒ auto‑shutdown; players must reboot via fuel cell or crank.
    
- **Soft‑Lock Checks:** Level validation tool flags rooms where _minimum path_ exceeds available fuses/capacity.
    

---

## 8 · Integration with Comm‑Link System

- **Node Power Draw** directly subtracts from room budget; disabling Node shrinks safe radius instantly.
    
- **Power Relay Puzzles** combine counting (units) with spatial range hoppings: e.g., drop Node, power door, sprint, re‑enable Node.
    
- **Event Hooks:** `OnNodeDisabled` → trigger desync warning; `OnNodeEnabled` → update Comm‑Link manager range cache.
    

---

## 9 · Implementation Notes

### Programming

- `PowerRoom` MonoBehaviour holds list of `IPowerConsumer` references + `currentLoad`.
    
- `PowerNetworkManager` listens for `OnConsumerToggled`, recalculates in O(n).
    
- `Generator` emits `OnSurge()`; listeners auto‑trip lowest‑priority breaker.
    
- `PowerCable` uses ScriptableObject for length loss table; supports chaining.
    
- Save/Load serialises room capacities, consumer states, fuse slots, cable links.
    

### Art / VFX / Audio

- Breaker panel model with swappable fuse mesh slots.
    
- Cable spline tool with emissive pulse when energised.
    
- Hum loop layered by load percentage; lower pitch during brownout.
    

### Level Design Tools

- **Room Power Profiler** editor window shows expected versus available units.
    
- **Soft‑Lock Validator** auto‑runs in CI to verify every door has at least one unlock path.
    

---

## 10 · Acceptance Criteria

- **Breaker UI** accurately reflects load within ±1 unit at all times.
    
- **Overload Event** trips correct consumers and logs analytics.
    
- **Comm‑Link Impact**: disabling Node updates player range in <1 frame.
    
- **Cable Routing** GUI prevents invalid self‑loops or infinite chains.
    
- **Accessibility**: colour‑blind safe palette toggle for UI load bars.
    

---

## 11 · Accessibility Considerations

- Text labels accompany colour bars.
    
- Optional “Always Display Load” HUD widget.
    
- Difficulty slider: _Power Assist_ doubles room capacity, halves device costs.
    

---

## 12 · Open Questions

1. Should certain narrative doors ignore power cost (story gating)?
    
2. Do enemy AI behaviours react to power state (e.g., seek darkness)?
    
3. Is fuse weight a factor for inventory encumbrance?
    

---

## 13 · Next Steps

- **Prototype** breaker panel + consumer toggles in greybox.
    
- **Playtest** overload scenarios for fail‑soft balance.
    
- **Create** Codecks Hero card “Power Grid System” with linked programming & art tasks.