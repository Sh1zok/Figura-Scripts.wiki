# Module purpose
This adds physics to your ear when you move your head

> [!NOTE]
> You call this function for each ear, so if you have two ears you will call this function twice(one for each ear)

# Intallation process
To add physics to your ear, do the following:
1. Initialize Smoothie and store it in a variable.<br>
<sup>For example: `local smoothie = require("Smoothie")`</sup>

2. Copy the path to the model part that is the ear.<br>
<sup>For example: `models.model.root.Head.Ears.RightEar`</sup>

3. Use `newEar()`<br>
<sup>For example: `local rightEar = smoothie:newEar(models.model.root.Head.Ears.RightEar)`</sup>

Final example:
```lua
local smoothie = require("Smoothie")
local rightEar = smoothie:newEar(models.model.root.Head.Ears.RightEar)
```

***
# Settings:
### `setBouncy()` <sub>Aliases: `bouncy()`</sub>
The smaller the number, the more the ear bounces<br>

```lua
setBouncy()
```

**Parameters:**<br/>
|Name|Type|Description|Default|
|----|----|-----------|-------|
|value|number|Ear bouncy|`1`|

**Returns:**<br/>
|Type|Description|
|----|-----------|
|table|Returns self for chaining|

**Example:**<br/>
```lua
rightEar:setBouncy(0.5)
```

***
### `setSpeed()` <sub>Aliases: `speed()`</sub>
Ear rotation speed<br>

```lua
setSpeed()
```

**Parameters:**<br/>
|Name|Type|Description|Default|
|----|----|-----------|-------|
|value|number|Ear speed|`1`|

**Returns:**<br/>
|Type|Description|
|----|-----------|
|table|Returns self for chaining|

**Example:**<br/>
```lua
rightEye:setSpeed(2)
```

***
### `setTopLimit()` <sub>Aliases: `topLimit()`</sub>
The maximum angle at which the ear can rotate upward

```lua
setTopLimit()
```

**Parameters:**<br/>
|Name|Type|Description|Default|
|----|----|-----------|-------|
|value|number|The maximum angle at which the ear can rotate upward|`10`|

**Returns:**<br/>
|Type|Description|
|----|-----------|
|table|Returns self for chaining|

**Example:**<br/>
```lua
rightEye:setTopLimit(70)
```

***
### `setBottomLimit()` <sub>Aliases: `bottomLimit()`</sub>
The maximum angle at which the ear can rotate downwards

```lua
setBottomLimit()
```

**Parameters:**<br/>
|Name|Type|Description|Default|
|----|----|-----------|-------|
|value|number|The maximum angle at which the ear can rotate downwards|`10`|

**Returns:**<br/>
|Type|Description|
|----|-----------|
|table|Returns self for chaining|

**Example:**<br/>
```lua
rightEye:setBottomLimit(70)
```

***
### `setLeftLimit()` <sub>Aliases: `leftLimit()`</sub>
The maximum angle at which the ear can turn to the left

```lua
setLeftLimit()
```

**Parameters:**<br/>
|Name|Type|Description|Default|
|----|----|-----------|-------|
|value|number|The maximum angle at which the ear can turn to the left|`45`|

**Returns:**<br/>
|Type|Description|
|----|-----------|
|table|Returns self for chaining|

**Example:**<br/>
```lua
rightEye:setLeftLimit(15)
```

***
### `setRightLimit()` <sub>Aliases: `rightLimit()`</sub>
The maximum angle at which the ear can turn to the right

```lua
setRightLimit()
```

**Parameters:**<br/>
|Name|Type|Description|Default|
|----|----|-----------|-------|
|value|number|The maximum angle at which the ear can turn to the right|`45`|

**Returns:**<br/>
|Type|Description|
|----|-----------|
|table|Returns self for chaining|

**Example:**<br/>
```lua
rightEye:setRightLimit(15)
```