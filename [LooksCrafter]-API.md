LooksCrafter API is a collection of methods that allow you to search and create [handlers](https://github.com/Sh1zok/Figura-Scripts/wiki/%5BLooksCrafter%5D-HandlersAndSlots)

```lua
local looksAPI = require("your/path/to/LooksCrafter.lua")
```
***
### `getHandler()`
Returns a [handler](https://github.com/Sh1zok/Figura-Scripts/wiki/%5BLooksCrafter%5D-HandlersAndSlots) assigned to a specified texture, if a texture is not specified it returns a list with all [handlers](https://github.com/Sh1zok/Figura-Scripts/wiki/%5BLooksCrafter%5D-HandlersAndSlots)

```lua
getHandler()
```

**Parameters:**<br/>
|Name|Type|Is required|Description|Default|
|----|----|----------|-----------|-------|
|textureFilter|[Texture](https://docs.figuramc.org/globals/Textures)|Optional|Texture filter|`nil`|

**Returns:**<br/>
|Type|Description|
|----|-----------|
|table|A [handler](https://github.com/Sh1zok/Figura-Scripts/wiki/%5BLooksCrafter%5D-HandlersAndSlots) or a table with [handlers](https://github.com/Sh1zok/Figura-Scripts/wiki/%5BLooksCrafter%5D-HandlersAndSlots)|

**Example:**<br/>
```lua
local skinHandler = looksAPI:getHandler(texture["assets.Skin"])
local allHandlers = looksAPI:getHandler()
```
***
### `newHandler()`
Creates a new texture [handler](https://github.com/Sh1zok/Figura-Scripts/wiki/%5BLooksCrafter%5D-HandlersAndSlots).

```lua
newHandler()
```

**Parameters:**<br/>
|Name|Type|Is required|Description|Default|
|----|----|----------|-----------|-------|
|baseTexture|[Texture](https://docs.figuramc.org/globals/Textures)|Required|A base texture that will be merged with the cloth part textures|Required|
|customConfigName|String|Optional|Custom name of the config file where the intersession configuration of clothing parts will be stored|`[avatarName]_LooksCrafter_[baseTextureName]`|

**Returns:**<br/>
|Type|Description|
|----|-----------|
|table|A [handler](https://github.com/Sh1zok/Figura-Scripts/wiki/%5BLooksCrafter%5D-HandlersAndSlots) for a specified texture|

**Example:**<br/>
```lua
local skinHandler = looksAPI:newHandler(texture["assets.Skin"])
```