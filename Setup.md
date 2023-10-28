# Setup


To add to your project, complete the following steps:

**1. Extract the "resources" folder into the root directory of your Isaac mod.**

**2. Extract the "customhealthapi" folder into your mod's "scripts" folder.**

**3. Update the "root", "modname" and "modinitial" variables located at the top of "customhealthapi/core.lua" to identify your mod for CHAPI features.** 

These three variables are all strings.
* Set "root" to be defining the location of the 'customhealthapi' folder in your mod (e.g. "modscripts.dependencies.customhealthapi.")
* Set "modname" to "Custom Health API" + the name of your mod (e.g. "Custom Health API (My Cool Isaac Mod)"
* Set "modinitials" to the initials of your mod (e.g. "MCIM")

Example using Fiend Folio:
```lua
local root = "ffscripts.customhealthapi."   
local modname = "Custom Health API (Fiend Folio)"   
local modinitials = "FF"
```

**4. Add the following line to your mod's main.lua file, replacing [INSERT_CHAPI_SCRIPTS_DIRECTORY_HERE] with the path of the folder you extracted the "customhealthapi" folder to earlier, to load CHAPI features:**

`include("[INSERT_CHAPI_SCRIPTS_DIRECTORY_HERE].customhealthapi.core")`

**5. Add callbacks for CustomHealthAPI.Enums.Callbacks.ON_SAVE and CustomHealthAPI.Enums.Callbacks.ON_LOAD to your mod to handle Custom Health API save data.**
These callbacks should be called using `CustomHealthAPI.Library.AddCallback` method. Your mod's name as a string is the first argument, followed by the callback id, priority, and the function.
* In the ON_SAVE function, define CustomHealthAPISave as a class in your save data equal to the first argument of the function.