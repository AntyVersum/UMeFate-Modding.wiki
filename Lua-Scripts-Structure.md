# Lua Scripts Structure

**Note 1:** these instructions are still under active development and may change, as well as related Lua scripts. UMeFate aim to do as minimum disruption as possible in that regards. But sometimes breaking changes may occure.

**Note 2:** While lua doesn't require semicolons characters `;` at the end of the line, I decided to use it for cosistency and programming habbits with the rest engine codding. Hence please follow the same convention rules in UMeFate.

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
- *Logic* - `200_*.lua` and `***_*.lua` - Scripts that typically holds mod logic. Such scritps names should start with number 200_, or above. As long the value is below 10000, to keep alphabetical execution order.

## Scripts Layout

### _init.lua

`local umefate = require("UMeFate.__Init.Lua._init");`

`umefate.ui = umefate.ui or {};`
`local namespace = umefate.ui;`

`return namespace;`

We initialise mod namespace named *ui*. This namespace is later referenced in other scripts and specially the one, which are referencing *ui* mod.


### 000_dataStore.lua

`local ui = require("UMeFate.UI_Generic.Lua._init");`

`ui.dataStore = {};`

`ui.dataStore = ui.dataStore or {};`

`-- This is set in engine and read in lua.`
`local namespace = ui.dataStore;`
    
    `-- This event state must be cleared every frame.`
    `namespace.setEventsMap = {}; -- key = (int)eventId, value = (int)eventIndex`

`return namespace;`

We initialise data storage for *UI_Generic* mod. Other lua script will access this data and will read / write respectively to and from them.

Please note, that editing script at the runtime, will reset its state by UMeFate engine. Scripts *Hot Reloading* at runtime may not be properly functional. Therefore, binding edited scripts back, may throw unepxected results. So it is advised, that scripts holding data are kept sepreate from mod the mod logic, functions and are not edited at the runtime.

### 100_*.lua Update Loops

`-- This script allows for seperation of other depending scripts, when hot reloading is used.`
`-- Saving script causes hot reloading. In this script case, hot reloading will break 'table.insert' functions.`
`-- Therefore, for functional hot reloading, depended scripts are separated as individual scripts.`

`local umefate                    = require("UMeFate.__Init.Lua._init");`
`local fromEngineUpdateLoopEvents = require("UMeFate._EngineIO.Lua.000_fromEngineUpdateLoopEvents");`
`local uiEvents                   = require("UMeFate.UI_Generic.Lua.200_events");`

`local namespace = umefate.ui;`

    `-- Subscribe to events.`

    `-- Collect and execute events from engine.`
    `local function UpdateEveryFrame()`
       `uiEvents.UpdateEveryFrame(); -- Call function when event ocurs.`
    `end`

    `-- Collect and execute events from engine.`
    `local function LateUpdateBegin()`
       `uiEvents.LateUpdateBegin(); -- Call function when event ocurs.`
    `end`
    
    `-- Reset UI staes.`
    `local function LateUpdateEnd()`
       `uiEvents.LateUpdateEnd(); -- Call function when event ocurs.`
    `end`

    `-- Register functions to excute.`
    `-- Must be added after function.`
    `table.insert(fromEngineUpdateLoopEvents.updateEveryFrame, function() UpdateEveryFrame() end);`
    `table.insert(fromEngineUpdateLoopEvents.lateUpdatesBegin, function() LateUpdateBegin() end);`
    `table.insert(fromEngineUpdateLoopEvents.lateUpdatesEnd, function() LateUpdateEnd() end);`

`return namespace;`

Above is jus simple example of subscribing to events.
We subscribe mod evente functions to the engine events. For an example `UpdateEveryFrame`. This is optional function, and not every script requires these events.

Please note, that editing script at the runtime, will reset its state by UMeFate engine. Scripts *Hot Reloading* at runtime may not be properly functional. Therefore, binding edited scripts back, may throw unepxected results. So it is advised, that scripts holding data are kept sepreate from mod the mod logic, functions and are not edited at the runtime.

### 200_*lua Events And Functions

`local umefate = require("UMeFate.__Init.Lua._init");`
`local pointerEvents = require("UMeFate.UI_Generic.Lua.200_pointerEvents");`

`local namespace = umefate.ui;`

    `namespace.LateUpdateEnd = function ()`
       
        `local playersCount = fromEngineEvents.absoluteMaxHumanPlayersCount;`

        `for playerId = 0, playersCount -1 do`
            
            `pointerEvents.ProcessActiveHoldState(playerId);`
        `end`
    `end`

`return namespace;`

We expose event function `LateUpdateEnd` so it can be accessed and subscribed in *Update Loops* script.
LateUpdateEnd function also references another function ProcessActiveHoldState from other script. But this could be also function from the same script, if function exits.
For an example
`namespace.ProcessActiveHoldState(playerId);`

## Various Aproaches To Defining Funcitons ##

`function MyFunctionName()`
`end`

Avoid using this form of definign and calling functions.
Such functions are accessible globaly, like `print()` function and can be called in every script. 
As the result, such functions pollutes the global namespace and it is prone to conflict with other functions. And even mods.


`local function MyFunctionName()`
`end`

Localising data and functions are faster way to acess its data, than acessing global data (using lookup).
This aproach allows to define function, which is strictly accessible in a given script that this function has been defined. 
It prevents polluting global namespace. This aproach can be used, if knowing this function never need to be called from other Lua scripts.

`function namespace.MyFunctionName ()`
`end`

Such function definition allows to write code and mods in a modular fassion. It is a clean approach to define funtions.

`namespace.MyFunctionName = function ()`
`end`

This is more verbose appraoch than `namespace.MyFunctionName ()` and functionally is exactly the same. This is less preferable approach, than the previous one. Also, this aproach has no function name for debugging, as other method has. Which is less convienient.
