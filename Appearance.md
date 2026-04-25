You can customize the appearance of the action list in quite a lot of detail.
***
### `setColor()` <sub> Aliases: `color()`</sub>
Sets the background color of the Action List<br/>

```lua
setColor()
```

**Parameters(Vector3 case):**<br/>
|Name|Type|Is required|Description|Default|
|----|----|----------|-----------|-------|
|color|Vector3|Required|The RGB value of the background, with each value between 0 and 1|`vec(0,0,0)`|
|shouldntMakeNewTitle|Boolean|Optional|If there is too much init instructions you can choose to don't update title|`false`|

**Parameters(RGB case):**<br/>
|Name|Type|Is required|Description|Default|
|----|----|----------|-----------|-------|
|R|number|Required|The red value of the background, between 0 and 1|`0`|
|G|number|Required|The green value of the background, between 0 and 1|`0`|
|B|number|Required|The blue value of the background, between 0 and 1|`0`|
|shouldntMakeNewTitle|Boolean|Optional|If there is too much init instructions you can choose to don't update title|`false`|

**Returns:**<br/>
|Type|Description|
|----|-----------|
|table|Returns self for chaining|

**Example:**<br/>
```lua
myActionList:setColor(vec(1, 0.5, 0,5)) -- Vector3 case

myActionList:setColor(1, 0.5, 0,5) -- RGB case
```

***
### `getColor()`
Gets this Action List's background color<br/>

```lua
getColor()
```

**Returns:**<br/>
|Type|Description|
|----|-----------|
|Vector3|The RGB background color for this Action List|

**Example:**<br/>
```lua
myActionList:getColor()
```

***
### `setHoverColor()` <sub> Aliases: `hoverColor()`</sub>
Sets the background color of the Action List when it is being hovered<br/>

```lua
setHoverColor()
```

**Parameters(Vector3 case):**<br/>
|Name|Type|Is required|Description|Default|
|----|----|----------|-----------|-------|
|color|Vector3|Required|The RGB value of the background, with each value between 0 and 1|`vec(0,0,0)`|
|shouldntMakeNewTitle|Boolean|Optional|If there is too much init instructions you can choose to don't update title|`false`|

**Parameters(RGB case):**<br/>
|Name|Type|Is required|Description|Default|
|----|----|----------|-----------|-------|
|R|number|Required|The red value of the background, between 0 and 1|`0`|
|G|number|Required|The green value of the background, between 0 and 1|`0`|
|B|number|Required|The blue value of the background, between 0 and 1|`0`|
|shouldntMakeNewTitle|Boolean|Optional|If there is too much init instructions you can choose to don't update title|`false`|

**Returns:**<br/>
|Type|Description|
|----|-----------|
|table|Returns self for chaining|

**Example:**<br/>
```lua
myActionList:setHoverColor(vec(1, 0.5, 0,5)) -- Vector3 case

myActionList:setHoverColor(1, 0.5, 0,5) -- RGB case
```

***
### `getHoverColor()`
Gets this Action List background hover color

```lua
getHoverColor()
```

**Returns:**<br/>
|Type|Description|
|----|-----------|
|Vector3|The RGB background hover color for this action list|

**Example:**<br/>
```lua
myActionList:getHoverColor()
```

***
### `setItem()` <sub> Aliases: `item()`</sub>
Sets the item of the Action List

```lua
setItem()
```

**Parameters:**<br/>
|Name|Type|Is required|Description|Default|
|----|----|----------|-----------|-------|
|item|String|Required|The item id for the item to be set|`"minecraft:air"`|
|shouldntMakeNewTitle|Boolean|Optional|If there is too much init instructions you can choose to don't update title|`false`|

**Returns:**<br/>
|Type|Description|
|----|-----------|
|table|Returns self for chaining|

**Example:**<br/>
```lua
myActionList:setItem("minecraft:stone")
```

***
### `setHoverItem()` <sub> Aliases: `hoverItem()`</sub>
Sets the item of the Action List when it is being hovered

```lua
setHoverItem()
```

**Parameters:**<br/>
|Name|Type|Is required|Description|Default|
|----|----|----------|-----------|-------|
|item|String|Required|The item id for the item to be set|`"minecraft:air"`|
|shouldntMakeNewTitle|Boolean|Optional|If there is too much init instructions you can choose to don't update title|`false`|

**Returns:**<br/>
|Type|Description|
|----|-----------|
|table|Returns self for chaining|

**Example:**<br/>
```lua
myActionList:setHoverItem("minecraft:stone")
```

***
### `setTexture()` <sub> Aliases: `texture()`</sub>
Sets a Custom Texture to render in this Action List

```lua
setTexture()
```

**Parameters:**<br/>
|Name|Type|Is required|Description|Default|
|----|----|----------|-----------|-------|
|texture|Texture|Required|The texture that's shown in the Action List|`nil`|
|u|number|Optional|The u position of the uv|`0`|
|v|number|Optional|The v position of the uv|`0`|
|width|Integer|Optional|The width of the uv|Texture width|
|height|Integer|Optional|The height of the uv|Texture height|
|scale|number|Optional|The scale of the texture|`1`|
|shouldntMakeNewTitle|Boolean|Optional|If there is too much init instructions you can choose to don't update title|`false`|

**Returns:**<br/>
|Type|Description|
|----|-----------|
|table|Returns self for chaining|

**Example:**<br/>
```lua
-- basic
myActionList:setTexture(textures["myTexture"])

-- advanced
myActionList:setTexture(textures["myTexture"], 16, 32, nil, nil, 2)
```

***
### `setHoverTexture()` <sub> Aliases: `hoverTexture()`</sub>
Sets a Custom Texture to render while this Action List is being hovered

```lua
setHoverTexture()
```

**Parameters:**<br/>
|Name|Type|Is required|Description|Default|
|----|----|----------|-----------|-------|
|texture|Texture|Required|The texture that's shown in the Action List|`nil`|
|u|number|Optional|The u position of the uv|`0`|
|v|number|Optional|The v position of the uv|`0`|
|width|Integer|Optional|The width of the uv|Texture width|
|height|Integer|Optional|The height of the uv|Texture height|
|scale|number|Optional|The scale of the texture|`1`|
|shouldntMakeNewTitle|Boolean|Optional|If there is too much init instructions you can choose to don't update title|`false`|

**Returns:**<br/>
|Type|Description|
|----|-----------|
|table|Returns self for chaining|

**Example:**<br/>
```lua
-- basic
myActionList:setHoverTexture(textures["myTexture"])

-- advanced
myActionList:setHoverTexture(textures["myTexture"], 16, 32, nil, nil, 2)
```

***
### `setTitle()` <sub> Aliases: `title()`</sub>
Sets the title of the Action List

```lua
setTitle()
```

**Parameters:**<br/>
|Name|Type|Is required|Description|Default|
|----|----|----------|-----------|-------|
|title|string|Required|The title of the Action List, shown when the Action List is hovered over|`nil`|
|shouldntMakeNewTitle|Boolean|Optional|If there is too much init instructions you can choose to don't update title|`false`|

**Returns:**<br/>
|Type|Description|
|----|-----------|
|table|Returns self for chaining|

**Example:**<br/>
```lua
myActionList:setTitle("Features")
```

***
### `getTitle()`
Gets this Action List title

```lua
getTitle()
```

**Returns:**<br/>
|Type|Description|
|----|-----------|
|string|The title of the Action List, shown when the Action List is hovered over|

**Example:**<br/>
```lua
myActionList:getTitle()
```

***
### `setActionListColor()` <sub> Aliases: `actionListColor()`</sub>
Sets the color of the Action List

```lua
setActionListColor()
```

**Parameters(Vector3 case):**<br/>
|Name|Type|Is required|Description|Default|
|----|----|----------|-----------|-------|
|color|Vector3|Required|The color of the Action List, with each value between 0 and 1|`vec(0.75, 0.75, 0.75)`|
|shouldntMakeNewTitle|Boolean|Optional|If there is too much init instructions you can choose to don't update title|`false`|

**Parameters(RGB case):**<br/>
|Name|Type|Is required|Description|Default|
|----|----|----------|-----------|-------|
|R|number|Required|The red value of the Action List, between 0 and 1|`0.75`|
|G|number|Required|The green value of the Action List, between 0 and 1|`0.75`|
|B|number|Required|The blue value of the Action List, between 0 and 1|`0.75`|
|shouldntMakeNewTitle|Boolean|Optional|If there is too much init instructions you can choose to don't update title|`false`|

**Returns:**<br/>
|Type|Description|
|----|-----------|
|table|Returns self for chaining|

**Example:**<br/>
```lua
myActionList:setActionListColor(vec(1, 0.5, 0.5)) -- Vector3 case

myActionList:setActionListColor(1, 0.5, 0.5) -- RGB case
```

***
### `getActionListColor()`
Gets the list's color of this Action List

```lua
getActionListColor()
```

**Returns:**<br/>
|Type|Description|
|----|-----------|
|Vector3|The color of the Action List|

**Example:**<br/>
```lua
myActionList:getActionListColor()
```

***
### `setSelectedActionColor()` <sub> Aliases: `selectedActionColor()`</sub>
Sets the color of Selected Action

```lua
setSelectedActionColor()
```

**Parameters(Vector3 case):**<br/>
|Name|Type|Is required|Description|Default|
|----|----|----------|-----------|-------|
|color|Vector3|Required|The color of selected Action in Action List, with each value between 0 and 1|`vec(1, 1, 1)`|
|shouldntMakeNewTitle|Boolean|Optional|If there is too much init instructions you can choose to don't update title|`false`|

**Parameters(RGB case):**<br/>
|Name|Type|Is required|Description|Default|
|----|----|----------|-----------|-------|
|R|number|Required|The red value of selected Action in Action List, between 0 and 1|`0.75`|
|G|number|Required|The green value of selected Action in Action List, between 0 and 1|`0.75`|
|B|number|Required|The blue value of selected Action in Action List, between 0 and 1|`0.75`|
|shouldntMakeNewTitle|Boolean|Optional|If there is too much init instructions you can choose to don't update title|`false`|

**Returns:**<br/>
|Type|Description|
|----|-----------|
|table|Returns self for chaining|

**Example:**<br/>
```lua
myActionList:setSelectedActionColor(vec(1, 0, 1)) -- Vector3 case

myActionList:setSelectedActionColor(1, 0, 1) -- RGB case
```

***
### `getSelectedActionColor()`
Gets the selected action's color of this Action List

```lua
getSelectedActionColor()
```

**Returns:**<br/>
|Type|Description|
|----|-----------|
|Vector3|The color of selected Action in Action List|

**Example:**<br/>
```lua
myActionList:getSelectedActionColor()
```

***
### `setVisualSize()` <sub> Aliases: `visualSize()`</sub>
Sets the length of the visible part on the screen

```lua
setVisualSize()
```

**Parameters:**<br/>
|Name|Type|Is required|Description|Default|
|----|----|----------|-----------|-------|
|size|number|Required|The length of the visible part of the list on the screen|`7`|
|shouldntMakeNewTitle|Boolean|Optional|If there is too much init instructions you can choose to don't update title|`false`|

**Returns:**<br/>
|Type|Description|
|----|-----------|
|table|Returns self for chaining|

**Example:**<br/>
```lua
myActionList:setVisualSize(15)
```

***
### `getVisualSize()`
Gets the length of the visible part of this Action List on the screen

```lua
getVisualSize()
```

**Returns:**<br/>
|Type|Description|
|----|-----------|
|number|The length of the visible part of the list on the screen|

**Example:**<br/>
```lua
myActionList:getVisualSize()
```