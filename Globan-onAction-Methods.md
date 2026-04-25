As with a simple action, you can assign methods that will be executed every time you perform the corresponding actions(left/right click or scroll) with the list.
***
### `setOnLeftClick()` <sub> Aliases: `onLeftClick()`</sub>
Sets a method that will be executed every time the list is clicked with the left mouse button.

```lua
setOnLeftClick()
```

**Parameters:**<br/>
|Name|Type|Is required|Description|Default|
|----|----|----------|-----------|-------|
|method|function|Required|The method that will be executed|`nil`|

**Returns:**<br/>
|Type|Description|
|----|-----------|
|table|Returns self for chaining|

**Example:**<br/>
```lua
myActionList:setOnLeftClick(function()
    sounds:playSound("block.wool.break", player:getPos()) -- Sound on left click
end)
```

***
### `setOnRightClick()` <sub> Aliases: `onRightClick()`</sub>
Sets a method that will be executed every time the list is clicked with the right mouse button.

```lua
setOnRightClick()
```

**Parameters:**<br/>
|Name|Type|Is required|Description|Default|
|----|----|----------|-----------|-------|
|method|function|Required|The method that will be executed|`nil`|

**Returns:**<br/>
|Type|Description|
|----|-----------|
|table|Returns self for chaining|

**Example:**<br/>
```lua
myActionList:setOnRightClick(function()
    sounds:playSound("block.wool.break", player:getPos()) -- Sound on right click
end)
```

***
### `setOnScroll()` <sub> Aliases: `onScroll()`</sub>
Sets a method that will be executed every time the list is scrolled.

```lua
setOnScroll()
```

**Parameters:**<br/>
|Name|Type|Is required|Description|Default|
|----|----|----------|-----------|-------|
|method|function|Required|The method that will be executed|`nil`|

**Returns:**<br/>
|Type|Description|
|----|-----------|
|table|Returns self for chaining|

**Example:**<br/>
```lua
myActionList:setOnScroll(function()
    sounds:playSound("block.lever.click", player:getPos(), 1, 2, false) -- A little click sound on scroll
end)
```