```lua
GUI.Group.new(label, pos, size, color)

-- exemple
grp = GUI.Group.new("group", {x=2,y=2}, {h=23,w=26}, colors.gray)
```
## Arguments list
| argument | type | usage |
| --- | --- | --- |
| label | String | `"button"` |
| pos | Table | `{x=1, y=2}` |
| size | Table | `{h=2, w=10}` |
| color | Table | `{idle=colors.green, active=colors.lime}`


## Members functions

| function | arguments | description |
| --- | --- | --- |
| `setLabel(label)` | label = String | set a new label |