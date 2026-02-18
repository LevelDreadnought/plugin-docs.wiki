# Kyber Plugin Lua Scripting Guide & API Reference

This page documents the Lua API exposed to Kyber plugins.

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
Events:Listen(eventName, function(...)
    -- callback logic
end)
```

### Example

```lua
Events:Listen("Server:Init", function()
    print("Server initialized!")
end)
```

## Cancelling Events

Some events can be cancelled:

```lua
Events:SetEventCancelled(true)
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

| Event                      | Parameters        | Description                |
| -------------------------- | ----------------- | -------------------------- |
| `ServerPlayer:Joined`      | `player`          | A player joined the server |
| `ServerPlayer:Disconnect`  | `player`          | A player disconnected      |
| `ServerPlayer:Spawned`     | `player`          | A player spawned           |
| `ServerPlayer:SendMessage` | `player, message` | Player sent a chat message |


### Resource & Entity Events

| Event                             | Parameters                | Description                                      |
| --------------------------------- | ------------------------- | ------------------------------------------------ |
| `ResourceManager:PartitionLoaded` | `partitionName, instance` | A resource partition was loaded                  |
| `EntityFactory:Create:<Name>`     | `data`                    | Fired when an entity of type `<Name>` is created |

Example:

```lua
Events:Listen("EntityFactory:Create:SoldierEntityData", function(data)
    print("Soldier entity created")
end)
```


# Console API

Kyber allows Lua plugins to register and execute both vanilla and Kyber console commands.


## Register a Console Command

```lua
Console:Register(name, description, function(args)
    -- logic
end)
```

### Example

```lua
Console:Register("hello", "Prints hello", function(args)
    print("Hello world!")
end)
```


## Execute a Console Command

```lua
Console:Execute("command string")
```

Example:

```lua
Console:Execute("say Hello from Lua")
```


## Access Settings Object

```lua
local settings = Console:GetSettings("GroupName")
```

Returns a `DataContainer` representing the settings object.


# Resource Manager


## Lookup DataContainer

```lua
local container = ResourceManager:LookupDataContainer("BlueprintName")
```

Returns a `DataContainer` or `nil`.

Example:

```lua
local weapon = ResourceManager:LookupDataContainer("Weapons/Blaster_E11")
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

### Team & Score

```lua
player:SetTeam(teamId)
player:SetScore(score)
player:SetKills(kills)
player:SetAssists(assists)
player:SetDeaths(deaths)
```

### Battlepoints

```lua
player:SetBattlepoints(amount)
player:GiveBattlepoints(amount)
```

### Health & Ammo

```lua
player:SetHealth(value)
player:SetMaxHealth(value)
player:SetAmmo(value)
```

### Customization & Unlocks

```lua
player:SetCustomizationAsset(assetName)
player:SetUnlock(unlockId)
```

### Player Control

```lua
player:SetInputEnabled(boolean)
player:SetInvisible(boolean)
player:Kick(reason)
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


# Socket API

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
Events:Listen("ServerPlayer:Joined", function(player)
    print(player.name .. " joined the server")
    player:GiveBattlepoints(1000)
end)

Console:Register("givebp", "Give battlepoints", function(args)
    local amount = tonumber(args[1]) or 100
    -- logic to fetch player
end)
```


# Notes

* Some events are server-only or client-only.
* Event cancellation only works on cancellable events.
* Many APIs wrap Frostbite internals and may return `nil` if invalid.
* Always validate objects before use.


