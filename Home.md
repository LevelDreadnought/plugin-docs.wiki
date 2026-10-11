# Kyber Plugin Lua Scripting Guide & API Reference (Outdated)

These api docs are now **outdated** with the latest kyber update.

See the official lua api docs at https://feat-plugins-api.kyberdocs.pages.dev/g/pluginref

---

This page documents the Lua API exposed to Kyber plugins. Not every feature listed here may be fully implemented yet, and many of them require running the latest ver/beta10 `Kyber.dll` module. This guide is still a **work in progress** and will be updated frequently to give more examples and increase precision.

Kyber exposes systems for:

* Event handling
* Console commands
* Settings access
* Resource management
* Player management
* Entity interaction
* Socket networking



# Event System

Kyber provides a global event system accessible from Lua.

## Listening to Events

```lua
EventManager.Listen(eventName, function(...)
    -- callback logic
end)
```

### Example

```lua
EventManager.Listen("Server:Init", function()
    print("Server initialized!")
end)
```

## Cancelling Events

Some events can be cancelled:

```lua
EventManager.SetEventCancelled(true)
```

This must be called inside an event listener.


## Core Events

Below is a list of events fired by the engine.


### Client Events

| Event                      | Parameters          | Description                               |
| -------------------------- | ------------------- | ----------------------------------------- |
| `Client:UpdatePre`         | `deltaTime: number` | Fired before client update tick           |
| `Client:UpdatePost`        | `deltaTime: number` | Fired after client update tick            |
| `ClientPlayer:Spawned`     | —                   | Fired when the local client player spawns |
| `ClientCameraManager:Push` | `scene`             | Fired when a camera scene is pushed       |


### Server Events

| Event              | Parameters            | Description                       |
| ------------------ | --------------------- | --------------------------------- |
| `Server:Init`      | —                     | Fired when the server initializes |
| `Server:UpdatePre` | `deltaTime: number`   | Fired before server update tick   |
| `Level:Loaded`     | `levelName, gameMode` | Fired when a level is loaded      |
| `Level:Complete`   | —                     | Fired when a level completes      |


### Server Player Events

| Event                      | Parameters                          | Description                |
| -------------------------- | ----------------------------------- | -------------------------- |
| `ServerPlayer:Joined`      | `player`                            | A player joined the server |
| `ServerPlayer:Disconnect`  | `player`                            | A player disconnected      |
| `ServerPlayer:Spawned`     | `player`                            | A player spawned           |
| `ServerPlayer:Killed`      | `victim`, `inflictor`, `weaponName` | A player is killed         |
| `ServerPlayer:SendMessage` | `player, message`                   | Player sent a chat message |


### Resource & Entity Events

| Event                             | Parameters                | Description                                      |
| --------------------------------- | ------------------------- | ------------------------------------------------ |
| `ResourceManager:PartitionLoaded` | `partitionName, instance` | A resource partition was loaded                  |
| `EntityFactory:Create:<Name>`     | `data`                    | Fired when an entity of type `<Name>` is created |

Example:

```lua
EventManager.Listen("EntityFactory:Create:SoldierEntityData", function(data)
    print("Soldier entity created")
end)
```

### Type Checking Example for Partitions

The `instance` parameter passed to `ResourceManager:PartitionLoaded`
is a wrapped `DataContainer`.

You can inspect its type using `typeInfo`:

```lua
EventManager.Listen("ResourceManager:PartitionLoaded", function(instanceName, inst)
    if inst.typeInfo.name ~= "LayerData" then
        return
    end

    print("Loaded LayerData:", instanceName)
end)
```

# Console API

Kyber allows Lua plugins to register and execute both vanilla and Kyber console commands.


## Register a Console Command

```lua
Console.Register(name, description, function(args)
    -- logic
end)
```

### Example

```lua
Console.Register("hello", "Prints hello", function(args)
    print("Hello world!")
end)
```


## Execute a Console Command

```lua
Console.Execute("command string")
```

Example:

```lua
Console.Execute("say Hello from Lua")
```


## Access Settings Object

```lua
local settings = Console.GetSettings("GroupName")
```

Returns a `DataContainer` representing the settings object.


# Resource Manager


## Lookup DataContainer

```lua
local container = ResourceManager.LookupDataContainer("BlueprintName")
```

Returns a `DataContainer` or `nil`.

Example:

```lua
local weapon = ResourceManager.LookupDataContainer("Weapons/Blaster_E11")
```

# Player Manager

The `PlayerManager` allows the server to manage, create, and interact with `ServerPlayer` objects.

## PlayerManager Methods


| Method                         | Parameters        | Return Type             | Description                                                      |
| ------------------------------ | ----------------- | ----------------------- | ---------------------------------------------------------------- |
| `PlayerManager.GetPlayers()`   | —                 | `table of ServerPlayer` | Returns a table of all players currently connected to the server |
| `PlayerManager.GetPlayer()`    | `playerName`      | `ServerPlayer`          | Returns a `ServerPlayer` object for the player with the specified `playerName` |
| `PlayerManager.CreatePlayer()` | `playerName`      | `ServerPlayer`          | creates a new player with the specified` playerName`             |

### Examples:

`PlayerManager.GetPlayers()`

```lua
local players = PlayerManager.GetPlayers()
for _, player in ipairs(players) do
    print(player.name)  -- Print the name of each player
end
```

`PlayerManager.GetPlayer(playerName)`

```lua
local player = PlayerManager.GetPlayer("PlayerName")
if player then
    print(player.name)  -- Print the player's name
end
```

`PlayerManager.CreatePlayer(playerName)`

```lua
local newPlayer = PlayerManager.CreatePlayer("NewPlayer")
print(newPlayer.name)  -- Prints "NewPlayer"
```


# ServerPlayer API

Server-side player manipulation is exposed via the `ServerPlayer` object.


## Player Properties

| Property                 | Type    |
| ------------------------ | ------- |
| `player.name`            | string  |
| `player.playerId`        | number  |
| `player.team`            | number  |
| `player.battlepoints`    | number  |
| `player.score`           | number  |
| `player.kills`           | number  |
| `player.assists`         | number  |
| `player.deaths`          | number  |
| `player.characterEntity` | Entity  |
| `player.vehicleEntity`   | Entity  |
| `player.activeKit`       | number  |
| `player.isBot`           | boolean |
| `player.isSpawned`       | boolean |


## Player Methods

### Weapon & Ability

```lua
player:SetWeapon(weaponName)
player:GetWeapon()
player:SetAbility(abilityId)
```

### Team & Stats

```lua
player:SetTeam(teamId)
player:SetKills(kills)
player:SetAssists(assists)
player:SetDeaths(deaths)
```

### Battlepoints & Score

```lua
player:SetBattlepoints(amount)
player:GiveBattlepoints(amount)
player:SetScore(score)
```

### Health & Ammo

```lua
player:SetHealth(amount)
player:SetMaxHealth(amount)
player:SetAmmo(count)
```

### Customization & Unlocks

```lua
player:SetCustomizationAsset(assetName)
player:SetUnlock(assetGuid, grant [boolean])
```

### Player Control

```lua
player:SetInputEnabled(actionId, enabled [boolean])
player:SetInvisible(boolean)
player:Kick(reason [string])
```

### Messaging

```lua
player:ForceSendChatMessage(message)
player:SendSyncedSettings()
```

# Entity API

Entities expose several properties and functions.

## Properties

| Property      | Description              |
| ------------- | ------------------------ |
| `entity.data` | Underlying DataContainer |
| `entity.bus`  | Event bus                |


## Entity Methods

```lua
entity:FireEvent(eventName)
entity:Event(eventName)
entity:Write(fieldName, value)
entity:Read(fieldName)
```


# DataContainer API

DataContainers represent Frostbite assets.

## Properties

| Property             | Description           |
| -------------------- | --------------------- |
| `container.name`     | Name of the container |
| `container.typeInfo` | Type information      |
| `container.data`     | Raw data              |


## Methods

```lua
container:isKindOf("TypeName")
```

Returns true if container inherits from type.

## Dynamic Field Access

Fields on `DataContainer` objects are accessible directly via property access.

```lua
local value = container.someField
container.someField = newValue
```

Field lookup includes inherited fields from superclasses.

Example:

```lua
for _, object in pairs(inst.objects) do
    print(object.typeInfo.name)
    print(object.defaultValue)
    print(object.realm)
end
```


## Methods

```lua
container:isKindOf("TypeName")
```

Returns true if container inherits from type.

# TypeInfo API

`TypeInfo` represents runtime type metadata.

Every wrapped object (DataContainer, value type, array element) exposes:

```lua
object.typeInfo
```

## Properties

| Property        | Type   | Description                    |
| --------------- | ------ | ------------------------------ |
| `typeInfo.name` | string | Name of the exact runtime type |

## Methods

```lua
typeInfo:isKindOf("TypeName")
```

Returns true if this type inherits from the specified type.


## Type Checking Patterns

There are two supported ways to check object types.

### Exact Type Match

```lua
if inst.typeInfo.name == "LayerData" then
    -- exact type only
end
```

### Inheritance-Aware Check

```lua
if inst.typeInfo:isKindOf("LayerData") then
    -- true for LayerData and subclasses
end
```

Use:

* `typeInfo.name` for strict equality
* `:isKindOf()` when inheritance should be respected



# FBArray Support

Frostbite arrays are exposed to Lua.

Arrays:

* Support numeric indexing
* Support `pairs()` iteration
* Return fully wrapped objects

Example:

```lua
for _, object in pairs(inst.objects) do
    print(object.typeInfo.name)
end
```

# Enum Support

Frostbite enum types are exposed to Lua.

Enum values can be used directly where numeric IDs are expected.

Example:

```lua
player:SetTeam(TeamId.Light)
```

# Socket API (**likely not fully implemented yet**)

Lua socket manager exposes networking functionality.

## Methods

```lua
socket:Accept()
socket:Recv()
socket:Send(data)
socket:Close()
```


# Example Plugin

```lua
EventManager.Listen("ServerPlayer:Joined", function(player)
    print(player.name .. " joined the server")
    player:GiveBattlepoints(1000)
end)

Console.Register("givebp", "Give battlepoints", function(args)
    local amount = tonumber(args[1]) or 100
    -- logic to fetch player
end)
```


# Notes

* Some events are server-only or client-only.
* Event cancellation only works on cancellable events.
* Many APIs wrap Frostbite internals and may return `nil` if invalid.
* Always validate objects before use.


