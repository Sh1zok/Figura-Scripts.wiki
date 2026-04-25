# Module purpose
Usually the head always looks where the player is looking. By using this you can make the turning process *smoother*. You can also change the rotation strenght and head tilt for a more realistic head turn.

# Intallation process
To make the head turn smoother, do the following:
1. Initialize Smoothie and store it in a variable.<br>
<sup>For example: `local smoothie = require("Smoothie")`</sup>

2. Copy the path to the model part that is the head.<br>
<sup>For example: `models.model.root.Head`</sup>

3. Use `newSmoothHead()`<br>
<sup>For example: `local smoothHead = smoothie:newSmoothHead(models.model.root.Head)`</sup>

Final example:
```lua
local smoothie = require("Smoothie")
local smoothHead = smoothie:newSmoothHead(models.model.root.Head)
```

***
# Settings:
### `setStrength()` <sub>Aliases: `strenghth()`</sub>
Sets the head rotation strength<br>

```lua
setStrength()
```

**Parameters:**<br/>
|Name|Type|Description|Default|
|----|----|-----------|-------|
|value|number|The head rotation strength|`1`|

**Returns:**<br/>
|Type|Description|
|----|-----------|
|table|Returns self for chaining|

**Example:**<br/>
```lua
smooothHead:setStrength(0.75) -- Now the head will not turn all the way
```

***
### `setSpeed()` <sub>Aliases: `speed()`</sub>
Sets the head rotation speed<br>

```lua
setSpeed()
```

**Parameters:**<br/>
|Name|Type|Description|Default|
|----|----|-----------|-------|
|value|number|The speed at which the head will turn|`1`|

**Returns:**<br/>
|Type|Description|
|----|-----------|
|table|Returns self for chaining|

**Example:**<br/>
```lua
smooothHead:setSpeed(2) -- Now the head will turn twice as fast
```

***
### `setTiltMultiplier()` <sub>Aliases: `tiltMultiplier()`</sub>
Sets the head tilt multiplier<br>

```lua
setTiltMultiplier()
```

**Parameters:**<br/>
|Name|Type|Description|Default|
|----|----|-----------|-------|
|value|number|The head tilt multiplier|`1`|

**Returns:**<br/>
|Type|Description|
|----|-----------|
|table|Returns self for chaining|

**Example:**<br/>
```lua
smooothHead:setTiltMultiplier(3)
```

***
### `setKeepVanillaPosition()` <sub>Aliases: `keepVanillaPosition()`</sub>
When you create a new smooth head, the model part that you give as a parameter loses its parent type, and with it the movement of the model part when you crouching and in other poses.<br>

```lua
setKeepVanillaPosition()
```

**Parameters:**<br/>
|Name|Type|Description|Default|
|----|----|-----------|-------|
|state|Boolean|The speed at which the head will turn|`true`|

**Returns:**<br/>
|Type|Description|
|----|-----------|
|table|Returns self for chaining|

**Example:**<br/>
```lua
smooothHead:setKeepVanillaPosition(false) -- Don't crouch, or you'll rip your head off
```