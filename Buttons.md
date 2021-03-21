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