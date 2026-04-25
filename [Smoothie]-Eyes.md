# Module purpose
Moves an eye based on the head rotation to look toward where you look

> [!NOTE]
> You call this function for each eye, so if you have two eyes you will call this function twice(one for each eye)

# Intallation process
To make the eyes turn on the head rotation, do the following:
1. Initialize Smoothie and store it in a variable.<br>
<sup>For example: `local smoothie = require("Smoothie")`</sup>

2. Copy the path to the model part that is the eye.<br>
<sup>For example: `models.model.root.Head.Eyes.RightEye`</sup>

3. Use `newEye()`<br>
<sup>For example: `local rightEye = smoothie:newEye(models.model.root.Head.Eyes.RightEye)`</sup>

Final example:
```lua
local smoothie = require("Smoothie")
local rightEye = smoothie:newEye(models.model.root.Head.Eyes.RightEye)
```

***
# Settings:
### `setTopOffsetStrength()` <sub>Aliases: `topOffsetStrength()`</sub>
The number of pixels that the eye model part will move when the player looks up as far as possible<br>

```lua
setTopOffsetStrength()
```

**Parameters:**<br/>
|Name|Type|Description|Default|
|----|----|-----------|-------|
|value|number|The number of pixels that the eye model part will move when the player looks up|`1`|

**Returns:**<br/>
|Type|Description|
|----|-----------|
|table|Returns self for chaining|

**Example:**<br/>
```lua
rightEye:setTopOffsetStrength(0.5)
```

***
### `setBottomOffsetStrength()` <sub>Aliases: `bottomOffsetStrength()`</sub>
The number of pixels that the eye model part will move when the player looks down as far as possible<br>

```lua
setBottomOffsetStrength()
```

**Parameters:**<br/>
|Name|Type|Description|Default|
|----|----|-----------|-------|
|value|number|The number of pixels that the eye model part will move when the player looks down|`1`|

**Returns:**<br/>
|Type|Description|
|----|-----------|
|table|Returns self for chaining|

**Example:**<br/>
```lua
rightEye:setBottomOffsetStrength(0.5)
```

***
### `setLeftOffsetStrength()` <sub>Aliases: `leftOffsetStrength()`</sub>
The number of pixels that the eye model part will move when the player looks left as far as possible<br>

```lua
setLeftOffsetStrength()
```

**Parameters:**<br/>
|Name|Type|Description|Default|
|----|----|-----------|-------|
|value|number|The number of pixels that the eye model part will move when the player looks left|`1`|

**Returns:**<br/>
|Type|Description|
|----|-----------|
|table|Returns self for chaining|

**Example:**<br/>
```lua
rightEye:setLeftOffsetStrength(0.34)
```

***
### `setRightOffsetStrength()` <sub>Aliases: `rightOffsetStrength()`</sub>
The number of pixels that the eye model part will move when the player looks right as far as possible<br>

```lua
setRightOffsetStrength()
```

**Parameters:**<br/>
|Name|Type|Description|Default|
|----|----|-----------|-------|
|value|number|The number of pixels that the eye model part will move when the player looks right|`1`|

**Returns:**<br/>
|Type|Description|
|----|-----------|
|table|Returns self for chaining|

**Example:**<br/>
```lua
rightEye:setRightOffsetStrength(0.66)
```