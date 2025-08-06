---
Parent: "[[06 - Marketing]]"
title: Steam Strategy – Stillwake
created: 2025‑07‑26
tags: [marketing, steam, roadmap]
summary: Plan to reach 50 k+ wishlists and $250 k launch gross using demo, Next Fest, and prologue “shock” events.
---

## 1 · Objectives
| Metric           | Target                     | Deadline     |
| ---------------- | -------------------------- | ------------ |
| **Wishlists**    | 5 k (Steam page live)      | 2025‑10‑01   |
|                  | 20 k (post public demo)    | 2026‑02‑15   |
|                  | 50 k (end of Next Fest)    | 2026‑07‑01   |
| **Followers**    | 10 k                       | 2026‑07‑01   |
| **Launch gross** | ≥ $250 k in first 3 months | Launch + 90d |

> Crossing $250 k qualifies *Stillwake* for “Real Steam” widgets.

---

## 2 · Chosen Shock Timeline

| Phase                    | Date range         | Shock type #                                   | Assets / Actions                                     | KPI            |
| ------------------------ | ------------------ | ---------------------------------------------- | ---------------------------------------------------- | -------------- |
| **Steam page live**      | 2025‑09            | —                                              | Trailer v1, key art, tags, CTAs on socials           | 5 k WL         |
| **Public gameplay demo** | 2026‑02 (Shock #8) | [[02 ∙ The 9 types of shocks\|#8 Demo Launch]] | Polished 10‑15 min slice, streamer outreach list     | +15 k WL       |
| **Steam Next Fest**      | 2026‑06 (Shock #5) | [[02 ∙ The 9 types of shocks\|#5 Festival]]    | Updated demo, dev‑Q&A stream, daily social clips     | +15 k WL       |
| **Prologue release**     | 2026‑08 (Shock #9) | [[02 ∙ The 9 types of shocks\|#9 Prologue]]    | Stand‑alone prologue app, cross‑links, new trailer   | +15 k WL       |
| **Press piggy‑back**     | Ad‑hoc             | [[02 ∙ The 9 types of shocks\|#4]]             | Press kit ready; pitch if any clip / post goes viral | 1–3 k WL bumps |
| **Viral clip tries**     | Monthly            | [[02 ∙ The 9 types of shocks\|#3]]             | 30‑sec TikTok/Twitter GIFs, horror payoff            | ≥ 1 viral hit  |

---

## 3 · Task Board (high‑level)

### 🔨 Pre‑Demo (due 2025‑12‑31)
- [ ] Finalise vertical slice content
- [ ] Record teaser trailer v1
- [ ] Create Steam page (assets, tags, capsules)
- [ ] Build streamer outreach list (~50 channels)

### 🎮 Public Demo (due 2026‑02‑01)
- [ ] Lock demo scope & QA
- [ ] Upload build to Steam (Playtest branch)
- [ ] Press‑key distribution (Keymailer / Woovit)
- [ ] Post‑demo survey & analytics review

### 📣 Next Fest (prep by 2026‑05‑15)
- [ ] Update demo with polish + bug‑fixes
- [ ] Schedule daily stream slots
- [ ] Draft Fest‑specific social calendar (GIFs, dev logs)

### 🚀 Prologue Release (due 2026‑07‑15)
- [ ] Split demo to new Steam app
- [ ] Add save‑transfer hooks to main game
- [ ] Launch trailer v2 + cross‑promo tweets

---

## 4 · Monitoring Dashboard (Dataview snippet)

```dataview
TABLE file.day, wishlists, followers, impressions
FROM "Analytics/Steam Snapshots"
SORT file.day DESC
LIMIT 10
```

## 5 · Risk and mitigation

|Risk|Mitigation|
|---|---|
|Demo under‑performs|Iterate demo (#8 can be repeated); pivot to visual “hook” clips|
|No viral clip hits|Double down on festival visibility (#5/#9), paid TikTok boost|
|Scope creep delays|Prioritise demo polish over new features; lock content gate dates|

## 6 · Reference Links

- Steamworks docs: https://partner.steamgames.com/doc
    
- AlphaBetaGamer submission: [https://www.alphabetagamer.com/](https://www.alphabetagamer.com/)
    
- Next Fest FAQ: https://partner.steamgames.com/doc/marketing/nextfest