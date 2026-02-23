# Kyber Plugin Lua API Index (Glossary)

This page provides a quick-reference index of all major objects, systems, and concepts available in the Kyber Lua Plugin API.

For full explanations and examples, see the main **Kyber Plugin Lua Scripting Guide & API Reference**.



# Global Systems

## `Events`

Global event manager.

### Methods

```lua
EventManager.Listen(eventName, callback)
EventManager.SetEventCancelled(boolean)
```

Used for subscribing to engine and gameplay events.



## `Console`

Console command registration and execution.

### Methods

```lua
Console.Register(name, description, callback)
Console.Execute(commandString)
Console.GetSettings(groupName)
```



## `ResourceManager`

Used for looking up Frostbite assets.

### Methods

```lua
ResourceManager:LookupDataContainer(blueprintName)
```

Returns a `DataContainer` or `nil`.

---

## `socket` *(likely incomplete)*

Networking interface (if implemented).

### Methods

```lua
socket:Accept()
socket:Recv()
socket:Send(data)
socket:Close()
```



# Core Runtime Types

## `ServerPlayer`

Represents a connected player on the server.

### Key Properties

```lua
player.name
player.playerId
player.team
player.score
player.kills
player.assists
player.deaths
player.battlepoints
player.characterEntity
player.vehicleEntity
player.activeKit
player.isBot
player.isSpawned
```

### Key Methods

```lua
player:SetTeam(teamId)
player:SetScore(score)
player:SetKills(kills)
player:SetAssists(assists)
player:SetDeaths(deaths)

player:SetBattlepoints(amount)
player:GiveBattlepoints(amount)

player:SetWeapon(weaponName)
player:SetAbility(abilityId)

player:SetHealth(value)
player:SetMaxHealth(value)
player:SetAmmo(value)

player:SetCustomizationAsset(assetName)
player:SetUnlock(unlockId)

player:SetInputEnabled(boolean)
player:SetInvisible(boolean)
player:Kick(reason)

player:ForceSendChatMessage(message)
player:SendSyncedSettings()
```


## `Entity`

Represents a live in-game entity.

### Properties

```lua
entity.data      -- underlying DataContainer
entity.bus       -- event bus
```

### Methods

```lua
entity:FireEvent(eventName)
entity:Event(eventName)
entity:Write(fieldName, value)
entity:Read(fieldName)
```


## `DataContainer`

Represents a Frostbite asset or runtime data object.

Returned by:

* `ResourceManager:LookupDataContainer`
* Partition events
* Entity `.data`

### Properties

```lua
container.name
container.typeInfo
container.data
```

### Methods

```lua
container:isKindOf("TypeName")
```

### Dynamic Field Access

Fields are accessed directly:

```lua
container.someField
container.someField = value
```

Includes inherited fields.



## `TypeInfo`

Represents runtime type metadata.

Available on:

```lua
object.typeInfo
```

Where `object` may be:

* DataContainer
* Value type
* FBArray element

### Properties

```lua
typeInfo.name
```

### Methods

```lua
typeInfo:isKindOf("TypeName")
```



## `FBArray`

Frostbite array wrapper.

Returned from DataContainer fields such as:

```lua
inst.objects
```

### Features

* Numeric indexing
* `pairs()` iteration
* Wrapped elements with reflection

Example:

```lua
for _, obj in pairs(inst.objects) do
    print(obj.typeInfo.name)
end
```



## Enums

Frostbite enum types are exposed globally.

Used where numeric IDs are expected.

Example:

```lua
player:SetTeam(TeamId.Light)
```


# Common Type Checking Patterns

## Exact Type Match

```lua
if obj.typeInfo.name == "LayerData" then
```

## Inheritance-Aware Match

```lua
if obj:isKindOf("LayerData") then
```

Use:

* `typeInfo.name` for strict equality
* `:isKindOf()` for inheritance-safe checks



# Common Events (Quick List)

## Server

* `Server:Init`
* `Server:UpdatePre`
* `Level:Loaded`
* `Level:Complete`

## ServerPlayer

* `ServerPlayer:Joined`
* `ServerPlayer:Disconnect`
* `ServerPlayer:Killed`
* `ServerPlayer:Spawned`
* `ServerPlayer:SendMessage`

## Client

* `Client:UpdatePre`
* `Client:UpdatePost`
* `ClientPlayer:Spawned`
* `ClientCameraManager:Push`

## Resource / Entity

* `ResourceManager:PartitionLoaded`
* `EntityFactory:Create:<Name>`



# Common Patterns

## Partition Type Filtering

```lua
Events:Listen("ResourceManager:PartitionLoaded", function(instanceName, inst)
    if inst.typeInfo.name ~= "LayerData" then
        return
    end
end)
```

## Iterating Partition Objects

```lua
for _, object in pairs(inst.objects) do
    print(object.typeInfo.name)
end
```

## Modifying DataContainer Fields

```lua
container.defaultValue = true
```

# Glossary

### DataContainer

A Frostbite asset or runtime data object exposed to Lua.

### TypeInfo

Runtime type metadata for any wrapped object.

### FBArray

Wrapper around Frostbite array types.

### Blittable Type

A value type that can be copied directly in memory and written safely from Lua.

### Partition

A group of Frostbite assets loaded by the engine, accessible via `ResourceManager:PartitionLoaded`.

### Value Type

A non-reference Frostbite type (e.g., struct-like data).


