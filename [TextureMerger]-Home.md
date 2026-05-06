Welcome to the TextureMerger documentation
***
Here is an example of how you can merge textures:
```lua
local mergedTexture = textures:mergeTextures(changeableTexture, changingTexture, mergedTextureName)
```

**Parameters:**
|Name|Type|Is required|Description|Default|
|----|----|----------|-----------|-------|
|changeableTexture|Texture|Required|Bottom layer of the merged texture| Required |
|changingTexture|Texture|Required|The top layer of the merged texture| Required |
|mergedTextureName|string|Optional|Prefered name for the new texture|`merged.[UUID]`|
|blendingFactor|number|Optional|The strength of blending|`1`|

**Returns:**
|Type|Description|
|----|-----------|
|Texture|Merged texture|