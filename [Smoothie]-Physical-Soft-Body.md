# Module purpose
This module allows you to add physics to soft body parts

> [!NOTE]
> You call this function for each physical soft body, so if you have two of them you will call this function twice(one for each soft body)

# Intallation process
To add some physics to your soft body parts, do the following:
1. Initialize Smoothie and store it in a variable.<br>
<sup>For example: `local smoothie = require("Smoothie")`</sup>

2. Copy the path to the model part that is the soft body.<br>
<sup>For example: `models.model.root.Body.Breast`</sup>

3. Use `newPhysicalBody()`<br>
<sup>For example: `local rigbtBreast = smoothie:newPhysicalBody(models.model.root.Body.Breast)`</sup>

Final example:
```lua
local smoothie = require("Smoothie")
local rigbtBreast = smoothie:newPhysicalBody(models.model.root.Body.Breast)
```

***
# Settings:
### `setBouncy()` <sub>Aliases: `bouncy()`</sub>
The bigger the number, the more the soft body part bounces<br>

```lua
setBouncy()
```

**Parameters:**<br/>
|Name|Type|Description|Default|
|----|----|-----------|-------|
|value|number|Soft body bouncy|`0.5`|

**Returns:**<br/>
|Type|Description|
|----|-----------|
|table|Returns self for chaining|

**Example:**<br/>
```lua
rigbtBreast:setBouncy(1)
```

***
### `setSpeed()` <sub>Aliases: `speed()`</sub>
Soft body part rotation speed<br>

```lua
setSpeed()
```

**Parameters:**<br/>
|Name|Type|Description|Default|
|----|----|-----------|-------|
|value|number|Soft body part rotation speed|`150`|

**Returns:**<br/>
|Type|Description|
|----|-----------|
|table|Returns self for chaining|

**Example:**<br/>
```lua
rigbtBreast:setSpeed(300)
```

***
### `setTopLimit()` <sub>Aliases: `topLimit()`</sub>
The maximum angle at which the body part can rotate upward

```lua
setTopLimit()
```

**Parameters:**<br/>
|Name|Type|Description|Default|
|----|----|-----------|-------|
|value|number|The maximum angle at which the body part can rotate upward|`45`|

**Returns:**<br/>
|Type|Description|
|----|-----------|
|table|Returns self for chaining|

**Example:**<br/>
```lua
rigbtBreast:setTopLimit(35)
```

***
### `setBottomLimit()` <sub>Aliases: `bottomLimit()`</sub>
The maximum angle at which the body part can rotate downwards

```lua
setBottomLimit()
```

**Parameters:**<br/>
|Name|Type|Description|Default|
|----|----|-----------|-------|
|value|number|The maximum angle at which the body part can rotate downwards|`45`|

**Returns:**<br/>
|Type|Description|
|----|-----------|
|table|Returns self for chaining|

**Example:**<br/>
```lua
rigbtBreast:setBottomLimit(20)
```

***
### `setLeftLimit()` <sub>Aliases: `leftLimit()`</sub>
The maximum angle at which the body part can turn to the left

```lua
setLeftLimit()
```

**Parameters:**<br/>
|Name|Type|Description|Default|
|----|----|-----------|-------|
|value|number|The maximum angle at which the body part can turn to the left|`15`|

**Returns:**<br/>
|Type|Description|
|----|-----------|
|table|Returns self for chaining|

**Example:**<br/>
```lua
rigbtBreast:setLeftLimit(25)
```

***
### `setRightLimit()` <sub>Aliases: `rightLimit()`</sub>
The maximum angle at which the body part can turn to the right

```lua
setRightLimit()
```

**Parameters:**<br/>
|Name|Type|Description|Default|
|----|----|-----------|-------|
|value|number|The maximum angle at which the body part can turn to the right|`15`|

**Returns:**<br/>
|Type|Description|
|----|-----------|
|table|Returns self for chaining|

**Example:**<br/>
```lua
rigbtBreast:setRightLimit(15)
```