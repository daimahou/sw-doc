
## Beat List

```dataview
Table summary AS Brief, status as Status
FROM "01 - GDD/Levels/Beats"
SORT file.name
WHERE !contains(file.name, "Example")
```

## Room List

```dataview
Table summary AS Brief, status as Status
FROM "01 - GDD/Levels/Rooms"
SORT file.name
WHERE !contains(file.name, "Example")
```

