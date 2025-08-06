---
Parent: "[[00 - GDD Index]]"
status:
---

# Inbox
```dataview
LIST
FROM "01 - GDD/Systems" and !outgoing([[]]) 
```
# Overview
1. [[Input System]]
2. [[Movement System]]
3. [[Inventory System]]
4. [[Interaction System]]
5. [[Save System]]
6. [[Combat System]]
---
# Tasks
```tasks
filter by function task.file.path.includes('Systems')
  group by filename
not done
short mode
show tree
```

---