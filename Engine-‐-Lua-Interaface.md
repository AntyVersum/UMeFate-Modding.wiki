TODO: Replace predefined with defined. See lua scripts.

# Engine - Lua Interaface

Keywords and functions, which are used to communicate between Engine and Lua.
Certain mechanics are strictly executed on the engine side. Not everything happens on the Lua. Hence there is required an interface, to send data between two domains.

## Defined Keywords To Engine

- Sent from Lua to Engine, to set respective value.

### Audio

* SetMasterVolume
* SetVoicesVolume
* SetEnviromentVolume
* SetUIVolume
* SetMusicVolume

### Graphics

* SetScreenResolution
* SetRefreshRate
* SetFullScreenMode
* SetGeneralGraphicsQuality
* SetTargetFrameRate
* SetAntiAliasing
* SetShadowQuality

### General

* SetLanguage
* SetUiScaling


### Other

* SetPointerRadialProgressBar

### Controls

* SetPlayerControlScheme


## Lua Data Table

### General

* count
* set
* playerId
* eventId
* value

### Agents (To Engine)

* umefate.engineIO.toEngineEvents.playerControlledAgentCount
* umefate.engineIO.toEngineEvents.playerControlledAgents

### Agents (From Engine)

* umefate.engineIO.fromEngineEvents.playerControlledAgentsCount
* umefate.engineIO.fromEngineEvents.SetPlayerControlledAgentList
* umefate.engineIO.fromEngineEvents.agentsMaxCount
* umefate.engineIO.fromEngineEvents.absoluteMaxHumanPlayersCount
* umefate.engineIO.fromEngineEvents.humanPlayersCount
* umefate.engineIO.fromEngineEvents.CreateAgentTemplate

### Agents sharedAgentsDataStore (From / To Engine)

* umefate.engineIO.sharedAgentsDataStore.agentsMap
* umefate.engineIO.sharedAgentsDataStore.agentsToSpawnIDs
* umefate.engineIO.sharedAgentsDataStore.agentsToMoveIDs
* umefate.engineIO.sharedAgentsDataStore.agentsPositionChangedIDs
* umefate.engineIO.sharedAgentsDataStore.agentStateChangedIDs

### Events (From Engine)

* umefate.engineIO.fromEngineEvents.CallPredefinedEventWithValue

### Utility (From Engine)

* umefate.engineIO.fromEngineUtility.frameCount
* umefate.engineIO.fromEngineUtility.subFrameCount

### Core (From Engine)

* umefate.engineIO.fromEngineUpdateLoopEvents.Update

* umefate.engineIO.fromEngineUpdateLoopEvents.UpdateSendToLuaDataFrame
* umefate.engineIO.fromEngineUpdateLoopEvents.UpdateExecuteFrame01
* umefate.engineIO.fromEngineUpdateLoopEvents.UpdateExecuteFrame02
* umefate.engineIO.fromEngineUpdateLoopEvents.UpdateExecuteFrame03
* umefate.engineIO.fromEngineUpdateLoopEvents.UpdateProcessDataFromLuaFrame

* umefate.engineIO.fromEngineUpdateLoopEvents.LateUpdateBegin
* umefate.engineIO.fromEngineUpdateLoopEvents.LateUpdateEnd

* umefate.engineIO.fromEngineUpdateLoopEvents.LaunchingMainMenu
* umefate.engineIO.fromEngineUpdateLoopEvents.LaunchingMapEditor
* umefate.engineIO.fromEngineUpdateLoopEvents.LaunchingPlayMode

### PlayerStates (From Engine)

* umefate.engineIO.fromEnginePlayerStatesEvents.SetCameraMode

### UI (From Engine)

* umefate.engineIO.fromEngineUiEvents.RegisterUiElementsInit
* umefate.engineIO.fromEngineUiEvents.RegisterUiElement
* umefate.engineIO.fromEngineUiEvents.RegisterUiElementsComplete
* umefate.engineIO.fromEngineUiEvents.SetUiEvent
* umefate.engineIO.fromEngineUiEvents.SetUiStringEvent

* umefate.engineIO.fromEngineUiEvents.PointerOverUIStateChanged
* umefate.engineIO.fromEngineUiEvents.PointerOverUIInstanceIdChanged
* umefate.engineIO.fromEngineUiEvents.PointerLeftClicked
* umefate.engineIO.fromEngineUiEvents.PointerRightClicked
* umefate.engineIO.fromEngineUiEvents.PointerLeftHeldChanged
* umefate.engineIO.fromEngineUiEvents.PointerRightHeldChanged

### UI (To Engine)

* umefate.engineIO.toEngineUiEvents.hasEvent
* umefate.engineIO.toEngineUiEvents.setVisibility
* umefate.engineIO.toEngineUiEvents.setNumericValue
* umefate.engineIO.toEngineUiEvents.setBoolValue
* umefate.engineIO.toEngineUiEvents.setStringValue

* umefate.engineIO.toEngineUiEvents.setPredefinedNumericValue
* umefate.engineIO.toEngineUiEvents.setPredefinedStringValue

### FOW (To Engine)

* umefate.engineIO.toEngineFOWEvents.revealArea
