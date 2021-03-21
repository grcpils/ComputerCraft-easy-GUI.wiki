This is a simple GUI with one group, one button and one horizontal progress bar.<br>
When you click on the 'charge' button the progress bar load
```lua
GUI = require("GUI")

GUI.setMonitor("left")

function chargeBattery()
    grp.setLabel("New group")
    while myBattery.getValue() < myBattery.getMax() do
        myBattery.setValue(myBattery.getValue() + 1)
        sleep(0.3)
    end
end

btn = GUI.Button.new("Charge", chargeBattery ,{x=4, y=4}, {h=2, w=10}, {idle=colors.red, active=colors.lime})
grp = GUI.Group.new("Battery's group", {x=2,y=2}, {h=23,w=46}, colors.gray)

myBattery = GUI.Progress.new("Battery", "horizontal", 100, {x=8,y=4}, {h=2,w=36}, colors.red)

GUI.init()
```