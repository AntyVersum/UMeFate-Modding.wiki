# Lua Scripts Structure

## Lua Scripts Location

Lua scripts should be located inside following directory path

`Mods/ModderUserName/ModName/Lua`

For an example 

`Mods/UMeFate/UI_MainMenu/Lua`

Nesting directories inside Lua folder is not recommended. May not be supported.

## Lua Scripts Naming Convention

For the consistency across modding, it is required that mods follow the same modding architecuture.

Lua scripts execution order is depending on the configuration of mods priority. See [Mods Pirority](Mods-Structure#mods-pirority) for more details.
But also scrips are initialised in an alphabetical order, inside each mod's own Lua directory.

While technically it is not neccessery for names to be exact according to the naming convention and new lua scripts can be freely added, applying naming convention helps in maintaining mods.

- *Initialisation mod* - `_init.lua` - Starting with an underscore character, ensures higher priority. Typically initialises the namespace for given mod, or its sub namespace.
- *Data store* - `000_dataStore.lua` - Starting with 000_ characters, ensuring ordered higher priority after mod initialisation. Typically containing various data types, which are specified by given mod namespace, or their sub namespace. Mods can acceess other mods data store.
- *Utility* - `000_utility.lua` - It is optional. May be present across various mods. But this is not enforcable. Can for an example store commong functions. But since mods can be far more complex, to keep more organised, it may be worth keeping group of functions in their dedicated scripts.
- *Update Loops* - `100_*.lua` - Set of functions allowing to subscribe to execution loops. These update loops are typically triggered by an engine. Some scripts may example require initilaisation function call from an engine (i.e. UI). Or mods that need to watch for data every few frames. Or other events to observe.
- *Logic* - `200_*.lua` and `***_*.lua` - Scripts that typically holds mod logic. Such scritps names should start with number 200_, or above. As long the value is below 10000, to keep alphabetical exection order.

## Scripts Layout

### _init.lua

`local umefate = require("UMeFate.__Init.Lua._init");

umefate.agents = umefate.agents or {};
local namespace = umefate.agents;

return namespace;`


