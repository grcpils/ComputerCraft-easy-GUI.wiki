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
