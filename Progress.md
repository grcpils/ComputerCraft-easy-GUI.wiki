```lua
GUI.Progress.new(label, type, max, pos, size, color)

-- exemple
prg = GUI.Progress.new("Battery", "horizontal", 100, {x=8,y=4}, {h=2,w=36}, colors.red)
```

## Arguments list
| argument | type | usage |
| --- | --- | --- |
| label | String | `"progress"` |
| type | String | `"vertical" or "horizontal"` |
| max | Number | `100` |
| pos | Table | `{x=1,y=2}` |
| size | Table | `{h=2,w=10}` |
| color | Number | `colors.gray`


## Members functions

| function | arguments | description |
| --- | --- | --- |
| `setValue(value)` | value = Number | Set a new value |
| `getValue()` | None | Get actual value |
| `setMax(value)` | value = Number | Set a new maximum value |
| `getMax()` | None | Get actual Maximum value |
| `viewLabel(bool)` | `true` or `false` | Set if you see or not the label |
| `setColor(color)` | color = Number | Set a new fill color |
| `setColored(bool)` | `true` or `false` | Set if yes or not the progress color change on step |
| `setColoredColors(low, medium, high)` | low = Colors, medium = Colors, high = Colors | Setup colors for step |
| `setColoredStep(low, medium)` | low = Number, medium = Number | Set the step levels |