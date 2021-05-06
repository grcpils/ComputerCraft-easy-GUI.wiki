```lua
GUI.Button.new(label, callback ,pos, size, color)

-- exemple
btn = GUI.Button.new("button", foo ,{x=4, y=4}, {h=2, w=10}, {idle=colors.red, active=colors.lime})
```

## Arguments list
| argument | type | usage |
| --- | --- | --- |
| label | String | `"button"` |
| callback | Function | `funcName` |
| pos | Table | `{x=1,y=2}` |
| size | Table | `{h=2,w=10}` |
| color | Number | `colors.gray` |

## Members functions

| function | arguments | description |
| --- | --- | --- |
| `setLabel(label)` | label = String | Set new label |
| `setIdleColor(color)` | color = Colors | set new color for idle state |
| `setActiveColor(color)` | color = Colors | set new color for active state |
| `setColors(colors)` | colors = Table[Colors] | set new idle and active colors |
| `setCallback(callback)` | callback = Function | set new callback function |