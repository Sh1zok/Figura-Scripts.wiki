Welcome to the TextureMerger documentation
***
Here is an example of how you can merge textures:
```lua
-- Chroma color as a hex in a string
local mergedTexture = textures:mergeTextures(changeableTexture, changingTexture, 1, false, "#00FFFF")

-- Chroma color as a Vector3
local mergedTexture = textures:mergeTextures(changableTexture, changingTexture, 1, false, vec(0, 1, 1))
```

**Parameters:**
|Name|Type|Is required|Description|Default|
|----|----|----------|-----------|-------|
|changeableTexture|Texture|Required|Bottom layer of the merged texture| Required |
|changingTexture|Texture|Required|The top layer of the merged texture| Required |
|blendingFactor|number|Optional|The strength of blending|`1`|
|doNotUpdate|boolean|Optional|If true then texture wouldn't be [`:update()`](https://docs.figuramc.org/globals/Textures/Texture#update)'d|`false`|
|chromaColor|Vector3 or string|Optional|All pixels of this color found on the _changing_ texture will be erased|`nil`|


**Returns:**
|Type|Description|
|----|-----------|
|Texture|Merged texture|