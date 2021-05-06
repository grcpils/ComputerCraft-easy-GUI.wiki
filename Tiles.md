```lua
GUI.Tiles.new(label,pos, size, color)

-- exemple
btn = GUI.Tiles.new("tile",{x=4, y=4}, {h=2, w=10}, colors.purple)
```

## Arguments list
| argument | type | usage |
| --- | --- | --- |
| label | String | `"tile"` |
| pos | Table | `{x=1,y=2}` |
| size | Table | `{h=2,w=10}` |
| color | Number | `colors.gray` |

## Members functions

| function | arguments | description |
| --- | --- | --- |
| `setLabel(label)` | label = String | Set new label |
| `setColor(color)` | color = Colors | Set new color |