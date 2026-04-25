# Module purpose
This module allows you to move the camera to follow the eyes. Useful for animations of sitting, lying down, etc.

> [!NOTE]
> Calling the function again will overwrite the model part to which the camera is attached.

# Intallation process
To attach the camera to your eyes, do the following:
1. Initialize Smoothie and store it in a variable.<br>
<sup>For example: `local smoothie = require("Smoothie")`</sup>

2. Copy the path to the model part that is the eyes pivot.<br>
<sup>For example: `models.model.root.Head.Eyes`</sup>

3. Use `setEyesPivot()`<br>
<sup>For example: `local eyesPivot = smoothie:setEyesPivot(models.model.root.Head.Eyes)`</sup>

Final example:
```lua
local smoothie = require("Smoothie")
local eyesPivot = smoothie:setEyesPivot(models.model.root.Head.Eyes)
```