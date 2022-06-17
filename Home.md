# Welcome to the JSRC-FRAMEWORK wiki!

Here, we will Explain about JSRC Framework | You can direct access the Tutorial in an External Site [ https://jsrc-framework.glitch.me ] 

This product contains : 
**https://github.com/kikito/middleclass**
**https://github.com/camchenry/sock.lua**
**https://github.com/gvx/bitser**

## Introduction 

JSRC is a Simple Framwork which isn't made with Tables as a Source of Properties. The properties all have a default Value and can be given custom values depending on the GUI Element.

Each GUI Element has different sets of properties.

Heres a Quick starter on how it works

Start of by importing the file that you need, in this example, i will use buttons

```lua
require("button") -- Requires button.lua Library
```

Then, create the button
 
More Info on changing ButtonClick function, Gui Color, Shape, Text Color, Etc can be seen here : [JSRC FRAMEWORK](https://jsrc-framework.glitch.me/)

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

Thats it on using the Simple UI Library!

To know how to Implement properties and other Variables and GUI elements, check the Wiki pages.