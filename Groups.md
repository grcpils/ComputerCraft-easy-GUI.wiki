```lua
GUI.Group.new(label, pos, size, color)

Group= {
    label = String,
    pos = {x,y},
    size = {h,w},
    color = color,
}

-- exemple
grp = GUI.Group.new("group", {x=2,y=2}, {h=23,w=26}, colors.gray)
```

## Members functions

| function | arguments | description |
| --- | --- | --- |
| `setLabel(label)` | label = String | set a new label |