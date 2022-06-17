# Buttons - Library 1

Buttons are clickable Rectangular Shapes which can be used to do a function. This button can be edited in the Source code if you prefer an Advanced version.


## Creation

Start of by importing the file that you need, in this example, i will use buttons

```lua
require("button") -- Requires button.lua Library
```

Then, create the button
 
```lua
button:new() 
```

Next Update the button and Draw the button

```lua

function love.update(dt) -- update function
update_buttons()

end

function love.draw() -- draw function
draw_buttons()
end
```

## Properties

Buttons have a list of properties,
Heres all of the Current ones
```lua
button:new(text, code, widthS, heightS, rx, ry, textColor, font, color1,color2,color3, hoverColor1,hoverColor2,hoverColor3, clickColor1,clickColor2,clickColor3) -- Properties
```

### text = 
Button Text [ Eg: "Click me"]
### code = 
Code for button onClick [ Eg: function() money = money + 1 end ]
### widthS = 
Width Starting point ( Starting point of button on X Coords) [ Eg: 10]
### heightS = 
Height Starting point ( Starting point of button on Y Coords) [ Eg: 10]
### rx = 
Rounding Value on X Axis [ Eg: 5]
### ry = 
Rounding Value on Y Axis [ Eg: 5]
### textColor = 
Color of text in R,G,B [ Eg: {255,255,255}]
### font = 
The text font ( Size and Style ) , Insert font in love.load() { Shown Below } [ Eg: myFont]
### color1 = 
R value of Background of button [ Eg: 50]
### color2 = 
G value of Background of button [ Eg: 50]
### color3 = 
B value of Background of button [ Eg: 50]
### hoverColor1 = 
R value of Hover of Background of button [ Eg: 75]
### hoverColor2 = 
G value of Hover of Background of button [ Eg: 75]
### hoverColor3 = 
B value of Hover of Background of button [ Eg: 75]
### clickColor1 = 
R value of click of Background of button [ Eg: 100]
### clickColor2 = 
G value of click of Background of button [ Eg: 100]
### clickColor3 = 
B value of click of Background of button [ Eg: 100]

# Sample

```lua

require("button") -- Requires button.lua Library

function love.load() -- load function
money = 0
button:new("Click me", function() money = money + 1 print(money) end, 10, 10, 5, 5, {255,255,255}, myFont, 50,150,50, 75,175,75, 100,200,100) -- Properties
end

function love.update(dt) -- update function
update_buttons()

end

function love.draw() -- draw function
draw_buttons()
end
```