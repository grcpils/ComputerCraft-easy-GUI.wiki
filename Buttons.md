```lua
GUI.Button.new(label, callback ,pos, size, color)

Button = {
    label = String,
    callback = function,
    pos = {x,y},
    size = {h,w},
    color = {idle,active},
}

-- exemple
btn = GUI.Button.new("button", foo ,{x=4, y=4}, {h=2, w=10}, {idle=colors.red, active=colors.lime})

-- Object public function
-- not yet

```
