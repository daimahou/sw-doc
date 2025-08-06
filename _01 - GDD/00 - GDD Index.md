---
Parent: "[[🏠 Stillwake – Home]]"
---
## Inbox

```dataview
LIST
FROM "01 - GDD" and !outgoing([[]])
WHERE length(split(file.path, "/")) = 2 and file.name != "00 - GDD Index"
```

---
## [[01 - Systems]]

## [[03 - Milestones]]