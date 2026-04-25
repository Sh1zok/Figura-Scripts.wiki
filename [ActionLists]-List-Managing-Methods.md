### `setActionList()` <sub> Aliases: `actionList()`</sub>
Set the Action List

```lua
setActionList()
```

**Parameters:**<br/>
|Name|Type|Is required|Description|Default|
|----|----|----------|-----------|-------|
|actionList|table|Required|The list of actions itself|`{{title = "This action list is empty..."}}`|
|shouldntMakeNewTitle|Boolean|Optional|If there is too much init instructions you can choose to don't update title|`false`|

**Returns:**<br/>
|Type|Description|
|----|-----------|
|table|Returns self for chaining|

**Example:**<br/>
```lua
myActionList:setActionList(table)
```

***
### `getActionList()`
Gets the Action List

```lua
getActionList()
```

**Returns:**<br/>
|Type|Description|
|----|-----------|
|table|The action list itself|

**Example:**<br/>
```lua
myActionList:getActionList()
```

***
### `setSelectedActionIndex()` <sub> Aliases: `selectedActionIndex()`</sub>
Sets the index of the selected action

```lua
setSelectedActionIndex()
```

**Parameters:**<br/>
|Name|Type|Is required|Description|Default|
|----|----|----------|-----------|-------|
|index|number|Required|The index of the selected action|`1`|
|shouldntMakeNewTitle|Boolean|Optional|If there is too much init instructions you can choose to don't update title|`false`|

**Returns:**<br/>
|Type|Description|
|----|-----------|
|table|Returns self for chaining|

**Example:**<br/>
```lua
myActionList:setSelectedActionIndex(4)
```

***
### `getSelectedActionIndex()`
Gets the index of the selected action

```lua
getSelectedActionIndex()
```

**Returns:**<br/>
|Type|Description|
|----|-----------|
|number|The index of the selected action|

**Example:**<br/>
```lua
myActionList:getSelectedActionIndex()
```

***
### `getUserdata()`
It will give you a button(userdata) with which the list of actions is implemented.<br/>
Be careful, otherwise you will break everything. This is ONLY for debugging and advanced users.

```lua
getUserdata()
```

**Returns:**<br/>
|Type|Description|
|----|-----------|
|userdata|The button(userdata) with which the Action List is implemented|

**Example:**<br/>
```lua
myActionList:getUserdata()
```