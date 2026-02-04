# Lua Scripting Guide & API Reference

Welcome to the Lua scripting system.

This guide teaches you **how the engine thinks**, **what APIs exist**, and **how to use them correctly** — even if you’ve never touched this engine before.

> **Start at the top and read downward once.**
> After that, use this as a reference.

---

## 📚 Table of Contents

* [[What Lua Scripts Are](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#what-lua-scripts-are)](#what-lua-scripts-are)
* [[Global API Overview](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#global-api-overview)](#global-api-overview)
* [[Core Concepts](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#core-concepts)](#core-concepts)
* [[Players](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#players)](#players)
* [[Entities](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#entities)](#entities)
* [[Events (High-Level)](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#events-high-level)](#events-high-level)
* [[Client Events](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#client-events)](#client-events)
* [[Hooks](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#hooks)](#hooks)
* [[Method-Based Engine Events](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#method-based-engine-events)](#method-based-engine-events)
* [[Event Argument Tables](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#event-argument-tables)](#event-argument-tables)
* [[API Reference Tables](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#api-reference-tables)](#api-reference-tables)
* [[Common Recipes by Event](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#common-recipes-by-event)](#common-recipes-by-event)
* [[Execution Flow Diagrams](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#execution-flow-diagrams)](#execution-flow-diagrams)

---

## What Lua Scripts Are

Lua scripts are **server-side, event-driven scripts**.

There is:

* ❌ No `main()`
* ❌ No `require()` for engine APIs
* ✅ Code runs immediately on load
* ✅ Behavior is driven by events

Minimal script:

```lua
Console.Print("Script loaded")
```

---

## Global API Overview

These globals exist automatically:

| Global          | Purpose               |
| --------------- | --------------------- |
| `Console`       | Logging               |
| `Player`        | Player access         |
| `Entity`        | World entities        |
| `Events`        | High-level events     |
| `ClientEvents`  | Client → server       |
| `EventManager`  | Engine method events  |
| `Hooks`         | Behavior interception |
| `Resource`      | Resource control      |
| `DataContainer` | Typed data            |
| `Socket`        | Networking            |
| `Util`          | Utilities             |

➡️ See: [[API Reference Tables](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#api-reference-tables)](#api-reference-tables)

---

## Core Concepts

### Event-driven (not procedural)

You **register callbacks** and the engine calls them later.

```lua
Events.On("PlayerJoin", function(player)
    player:SendMessage("Welcome!")
end)
```

### Objects, not classes

You never reference C++ classes directly.

| C++                         | Lua                    |
| --------------------------- | ---------------------- |
| `ServerPlayer`              | `player` object        |
| `ServerPlayer::SendMessage` | `player:SendMessage()` |

---

## Players

### Getting players

```lua
local players = Player.GetAll()
local player = Player.GetById(1)
```

Always check for `nil`.

### Player methods

```lua
player:GetId()
player:GetName()
player:SetHealth(100)
player:Kick("Reason")
player:SendMessage("Hello")
```

➡️ Related: [[Method-Based Engine Events](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#method-based-engine-events)](#method-based-engine-events)

---

## Entities

```lua
local ent = Entity.GetById(42)
if ent then
    ent:SetPosition(0, 10, 0)
end
```

---

## Events (High-Level)

Register with:

```lua
Events.On(eventName, callback)
```

### Common events

| Event             | Arguments |
| ----------------- | --------- |
| `ServerStart`     | —         |
| `ServerStop`      | —         |
| `PlayerJoin`      | `player`  |
| `PlayerLeave`     | `player`  |
| `PlayerSpawn`     | `player`  |
| `PlayerDeath`     | `player`  |
| `EntityCreated`   | `entity`  |
| `EntityDestroyed` | `entity`  |

➡️ See: [[Event Argument Tables](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#event-argument-tables)](#event-argument-tables)

---

## Client Events

```lua
ClientEvents.On("UIButtonPressed", function(player, buttonId)
    Console.Print(player:GetName() .. " pressed " .. buttonId)
end)
```

Rules:

* First argument is always `player`
* Remaining args are client-defined

---

## Hooks

Hooks **modify behavior** and usually require return values.

```lua
Hooks.Add("OnDamage", function(player, damage)
    return damage * 0.5
end)
```

| Use     | Mechanism |
| ------- | --------- |
| Observe | Events    |
| Modify  | Hooks     |

---

## Method-Based Engine Events

Some engine **methods emit events** when called.

### Naming format

```
<ClassName>:<MethodName>
```

### Listening

```lua
EventManager.Listen("ServerPlayer:SendMessage", function(playerName, message)
end)
```

⚠️ This is **not** a Lua method call — it is a **string-based engine event**.

---

## Event Argument Tables

### `PlayerJoin`

```lua
function(player)
```

| Arg      | Type     | Description    |
| -------- | -------- | -------------- |
| `player` | `Player` | Joining player |

Related APIs:

* `player:GetName`
* `player:SendMessage`

---

### `ServerPlayer:SendMessage`

```lua
function(playerName, message)
```

| Arg          | Type     | Description   |
| ------------ | -------- | ------------- |
| `playerName` | `string` | Target player |
| `message`    | `string` | Message text  |

Cancellable:

```lua
EventManager.SetCancelled(true)
```

Related APIs:

* `player:SendMessage`
* `Player.GetById`

---

# Event Argument Tables (Complete Catalog)

This section enumerates **all core engine events** exposed to Lua, including lifecycle events, player events, entity events, and method-based engine events.

Each entry documents:

* Callback signature
* Argument types
* Cancellation support
* Related API functions

---

## Server Lifecycle Events

---

### `ServerStart`

Fires when the server has fully initialized and scripts are ready to run.

**Callback Signature**

```lua
function()
```

**Arguments**

| Name | Type | Description  |
| ---- | ---- | ------------ |
| —    | —    | No arguments |

**Cancellable**

* ❌ No

**Related APIs**

* [`[Console.Print](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#console)`](#console)
* [`[Resource.Load](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#resource)`](#resource)
* [`[Events.Emit](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#events-high-level)`](#events-high-level)

**Common Uses**

* Initialize global state
* Load resources
* Register late listeners

---

### `ServerStop`

Fires when the server is shutting down.

**Callback Signature**

```lua
function()
```

**Arguments**

| Name | Type | Description  |
| ---- | ---- | ------------ |
| —    | —    | No arguments |

**Cancellable**

* ❌ No

**Related APIs**

* [`[Resource.Unload](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#resource)`](#resource)
* [`[Console.Warn](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#console)`](#console)

---

## Player Events

---

### `PlayerJoin`

Fires when a player connects.

**Callback Signature**

```lua
function(player)
```

**Arguments**

| Name     | Type     | Description    |
| -------- | -------- | -------------- |
| `player` | `Player` | Joining player |

**Cancellable**

* ❌ No

**Related APIs**

* [`[player:GetName](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#players)`](#players)
* [`[player:SendMessage](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#players)`](#players)
* [`[Player.GetAll](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#players)`](#players)

---

### `PlayerLeave`

Fires when a player disconnects.

**Callback Signature**

```lua
function(player)
```

**Arguments**

| Name     | Type     | Description          |
| -------- | -------- | -------------------- |
| `player` | `Player` | Disconnecting player |

**Cancellable**

* ❌ No

**Related APIs**

* [`[player:GetName](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#players)`](#players)
* [`[Console.Print](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#console)`](#console)

---

### `PlayerSpawn`

Fires when a player spawns.

**Callback Signature**

```lua
function(player)
```

**Arguments**

| Name     | Type     | Description     |
| -------- | -------- | --------------- |
| `player` | `Player` | Spawning player |

**Cancellable**

* ❌ No

**Related APIs**

* [`[player:SetHealth](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#players)`](#players)
* [`[player:GetId](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#players)`](#players)

---

### `PlayerDeath`

Fires when a player dies.

**Callback Signature**

```lua
function(player)
```

**Arguments**

| Name     | Type     | Description     |
| -------- | -------- | --------------- |
| `player` | `Player` | Player who died |

**Cancellable**

* ❌ No

**Related APIs**

* [`[player:GetName](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#players)`](#players)
* [`[Events.Emit](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#events-high-level)`](#events-high-level)
* [`[Console.Print](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#console)`](#console)

**Common Uses**

* Death logging
* Respawn logic
* Score tracking

---

## Entity Events

---

### `EntityCreated`

Fires when an entity is created.

**Callback Signature**

```lua
function(entity)
```

**Arguments**

| Name     | Type     | Description          |
| -------- | -------- | -------------------- |
| `entity` | `Entity` | Newly created entity |

**Cancellable**

* ❌ No

**Related APIs**

* [`[entity:GetId](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#entities)`](#entities)
* [`[entity:GetType](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#entities)`](#entities)

---

### `EntityDestroyed`

Fires when an entity is destroyed.

**Callback Signature**

```lua
function(entity)
```

**Arguments**

| Name     | Type     | Description          |
| -------- | -------- | -------------------- |
| `entity` | `Entity` | Entity being removed |

**Cancellable**

* ❌ No

**Related APIs**

* [`[Entity.GetAll](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#entities)`](#entities)

---

## Method-Based Engine Events

Method-based events are emitted when **engine C++ methods are invoked**.
They use the format:

```
<ClassName>:<MethodName>
```

Registered using:

```lua
EventManager.Listen(eventName, callback)
```

---

### `ServerPlayer:SendMessage`

Emitted when the engine attempts to send a message to a player.

**Callback Signature**

```lua
function(playerName, message)
```

**Arguments**

| Name         | Type     | Description        |
| ------------ | -------- | ------------------ |
| `playerName` | `string` | Target player name |
| `message`    | `string` | Message text       |

**Cancellable**

* ✅ Yes

**Cancellation**

```lua
EventManager.SetCancelled(true)
```

**Related APIs**

* [`[player:SendMessage](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#players)`](#players)
* [`[Player.GetById](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#players)`](#players)

---

### `ServerPlayer:Kick`

Emitted before a player is kicked.

**Callback Signature**

```lua
function(playerName, reason)
```

**Arguments**

| Name         | Type     | Description |
| ------------ | -------- | ----------- |
| `playerName` | `string` | Player name |
| `reason`     | `string` | Kick reason |

**Cancellable**

* ✅ Yes

**Cancellation**

```lua
EventManager.SetCancelled(true)
```

**Related APIs**

* [`[player:Kick](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#players)`](#players)
* [`[player:GetName](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#players)`](#players)

**Common Uses**

* Prevent moderation actions
* Custom kick logic
* Logging / auditing

---

### `Resource:Load`

Emitted before a resource is loaded.

**Callback Signature**

```lua
function(resourceName)
```

**Arguments**

| Name           | Type     | Description   |
| -------------- | -------- | ------------- |
| `resourceName` | `string` | Resource name |

**Cancellable**

* ✅ Yes

**Related APIs**

* [`[Resource.Load](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#resource)`](#resource)
* [`[Resource.Unload](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#resource)`](#resource)

---

### `Entity:Spawn`

Emitted before an entity spawns.

**Callback Signature**

```lua
function(entityId, entityType)
```

**Arguments**

| Name         | Type     | Description |
| ------------ | -------- | ----------- |
| `entityId`   | `number` | Entity ID   |
| `entityType` | `string` | Entity type |

**Cancellable**

* ✅ Yes

**Related APIs**

* [`[Entity.GetById](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#entities)`](#entities)
* [`[entity:SetPosition](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#entities)`](#entities)

---

## Quick Lookup: Event → Cancellation Support

| Event                      | Cancellable |
| -------------------------- | ----------- |
| `ServerStart`              | ❌           |
| `ServerStop`               | ❌           |
| `PlayerJoin`               | ❌           |
| `PlayerLeave`              | ❌           |
| `PlayerSpawn`              | ❌           |
| `PlayerDeath`              | ❌           |
| `EntityCreated`            | ❌           |
| `EntityDestroyed`          | ❌           |
| `ServerPlayer:SendMessage` | ✅           |
| `ServerPlayer:Kick`        | ✅           |
| `Resource:Load`            | ✅           |
| `Entity:Spawn`             | ✅           |

---

## Documentation Integrity Note (Optional Callout)

> If an event is **cancellable**, it will always be:
>
> * Registered via `EventManager.Listen`
> * Cancelled via `EventManager.SetCancelled(true)`
>
> High-level events (`Events.On`) are **informational only**.

---

# Event Argument Tables (Complete Catalog)

This section enumerates **all core engine events** exposed to Lua, including lifecycle events, player events, entity events, and method-based engine events.

Each entry documents:

* Callback signature
* Argument types
* Cancellation support
* Related API functions

---

## Server Lifecycle Events

---

### `ServerStart`

Fires when the server has fully initialized and scripts are ready to run.

**Callback Signature**

```lua
function()
```

**Arguments**

| Name | Type | Description  |
| ---- | ---- | ------------ |
| —    | —    | No arguments |

**Cancellable**

* ❌ No

**Related APIs**

* [`[Console.Print](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#console)`](#console)
* [`[Resource.Load](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#resource)`](#resource)
* [`[Events.Emit](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#events-high-level)`](#events-high-level)

**Common Uses**

* Initialize global state
* Load resources
* Register late listeners

---

### `ServerStop`

Fires when the server is shutting down.

**Callback Signature**

```lua
function()
```

**Arguments**

| Name | Type | Description  |
| ---- | ---- | ------------ |
| —    | —    | No arguments |

**Cancellable**

* ❌ No

**Related APIs**

* [`[Resource.Unload](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#resource)`](#resource)
* [`[Console.Warn](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#console)`](#console)

---

## Player Events

---

### `PlayerJoin`

Fires when a player connects.

**Callback Signature**

```lua
function(player)
```

**Arguments**

| Name     | Type     | Description    |
| -------- | -------- | -------------- |
| `player` | `Player` | Joining player |

**Cancellable**

* ❌ No

**Related APIs**

* [`[player:GetName](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#players)`](#players)
* [`[player:SendMessage](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#players)`](#players)
* [`[Player.GetAll](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#players)`](#players)

---

### `PlayerLeave`

Fires when a player disconnects.

**Callback Signature**

```lua
function(player)
```

**Arguments**

| Name     | Type     | Description          |
| -------- | -------- | -------------------- |
| `player` | `Player` | Disconnecting player |

**Cancellable**

* ❌ No

**Related APIs**

* [`[player:GetName](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#players)`](#players)
* [`[Console.Print](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#console)`](#console)

---

### `PlayerSpawn`

Fires when a player spawns.

**Callback Signature**

```lua
function(player)
```

**Arguments**

| Name     | Type     | Description     |
| -------- | -------- | --------------- |
| `player` | `Player` | Spawning player |

**Cancellable**

* ❌ No

**Related APIs**

* [`[player:SetHealth](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#players)`](#players)
* [`[player:GetId](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#players)`](#players)

---

### `PlayerDeath`

Fires when a player dies.

**Callback Signature**

```lua
function(player)
```

**Arguments**

| Name     | Type     | Description     |
| -------- | -------- | --------------- |
| `player` | `Player` | Player who died |

**Cancellable**

* ❌ No

**Related APIs**

* [`[player:GetName](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#players)`](#players)
* [`[Events.Emit](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#events-high-level)`](#events-high-level)
* [`[Console.Print](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#console)`](#console)

**Common Uses**

* Death logging
* Respawn logic
* Score tracking

---

## Entity Events

---

### `EntityCreated`

Fires when an entity is created.

**Callback Signature**

```lua
function(entity)
```

**Arguments**

| Name     | Type     | Description          |
| -------- | -------- | -------------------- |
| `entity` | `Entity` | Newly created entity |

**Cancellable**

* ❌ No

**Related APIs**

* [`[entity:GetId](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#entities)`](#entities)
* [`[entity:GetType](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#entities)`](#entities)

---

### `EntityDestroyed`

Fires when an entity is destroyed.

**Callback Signature**

```lua
function(entity)
```

**Arguments**

| Name     | Type     | Description          |
| -------- | -------- | -------------------- |
| `entity` | `Entity` | Entity being removed |

**Cancellable**

* ❌ No

**Related APIs**

* [`[Entity.GetAll](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#entities)`](#entities)

---

## Method-Based Engine Events

Method-based events are emitted when **engine C++ methods are invoked**.
They use the format:

```
<ClassName>:<MethodName>
```

Registered using:

```lua
EventManager.Listen(eventName, callback)
```

---

### `ServerPlayer:SendMessage`

Emitted when the engine attempts to send a message to a player.

**Callback Signature**

```lua
function(playerName, message)
```

**Arguments**

| Name         | Type     | Description        |
| ------------ | -------- | ------------------ |
| `playerName` | `string` | Target player name |
| `message`    | `string` | Message text       |

**Cancellable**

* ✅ Yes

**Cancellation**

```lua
EventManager.SetCancelled(true)
```

**Related APIs**

* [`[player:SendMessage](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#players)`](#players)
* [`[Player.GetById](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#players)`](#players)

---

### `ServerPlayer:Kick`

Emitted before a player is kicked.

**Callback Signature**

```lua
function(playerName, reason)
```

**Arguments**

| Name         | Type     | Description |
| ------------ | -------- | ----------- |
| `playerName` | `string` | Player name |
| `reason`     | `string` | Kick reason |

**Cancellable**

* ✅ Yes

**Cancellation**

```lua
EventManager.SetCancelled(true)
```

**Related APIs**

* [`[player:Kick](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#players)`](#players)
* [`[player:GetName](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#players)`](#players)

**Common Uses**

* Prevent moderation actions
* Custom kick logic
* Logging / auditing

---

### `Resource:Load`

Emitted before a resource is loaded.

**Callback Signature**

```lua
function(resourceName)
```

**Arguments**

| Name           | Type     | Description   |
| -------------- | -------- | ------------- |
| `resourceName` | `string` | Resource name |

**Cancellable**

* ✅ Yes

**Related APIs**

* [`[Resource.Load](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#resource)`](#resource)
* [`[Resource.Unload](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#resource)`](#resource)

---

### `Entity:Spawn`

Emitted before an entity spawns.

**Callback Signature**

```lua
function(entityId, entityType)
```

**Arguments**

| Name         | Type     | Description |
| ------------ | -------- | ----------- |
| `entityId`   | `number` | Entity ID   |
| `entityType` | `string` | Entity type |

**Cancellable**

* ✅ Yes

**Related APIs**

* [`[Entity.GetById](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#entities)`](#entities)
* [`[entity:SetPosition](https://github.com/LevelDreadnought/plugin-docs/wiki/_new#entities)`](#entities)

---

## Quick Lookup: Event → Cancellation Support

| Event                      | Cancellable |
| -------------------------- | ----------- |
| `ServerStart`              | ❌           |
| `ServerStop`               | ❌           |
| `PlayerJoin`               | ❌           |
| `PlayerLeave`              | ❌           |
| `PlayerSpawn`              | ❌           |
| `PlayerDeath`              | ❌           |
| `EntityCreated`            | ❌           |
| `EntityDestroyed`          | ❌           |
| `ServerPlayer:SendMessage` | ✅           |
| `ServerPlayer:Kick`        | ✅           |
| `Resource:Load`            | ✅           |
| `Entity:Spawn`             | ✅           |

---

## Documentation Integrity Note (Optional Callout)

> If an event is **cancellable**, it will always be:
>
> * Registered via `EventManager.Listen`
> * Cancelled via `EventManager.SetCancelled(true)`
>
> High-level events (`Events.On`) are **informational only**.

---

## API Reference Tables

### Console

| Function             | Description |
| -------------------- | ----------- |
| `Console.Print(msg)` | Log info    |
| `Console.Warn(msg)`  | Log warning |
| `Console.Error(msg)` | Log error   |

---

### Player

| Function             | Description  |
| -------------------- | ------------ |
| `Player.GetAll()`    | All players  |
| `Player.GetById(id)` | Player by ID |

#### Player object

| Method                    |
| ------------------------- |
| `player:GetName()`        |
| `player:SendMessage(msg)` |
| `player:Kick(reason)`     |

---

### EventManager

| Function                          | Description            |
| --------------------------------- | ---------------------- |
| `EventManager.Listen(name, fn)`   | Listen to engine event |
| `EventManager.SetCancelled(bool)` | Cancel current event   |

---

## Common Recipes by Event

### Welcome message on join

```lua
Events.On("PlayerJoin", function(player)
    player:SendMessage("Welcome to the server!")
end)
```

---

### Chat filtering

```lua
EventManager.Listen("ServerPlayer:SendMessage", function(name, msg)
    if msg:find("badword") then
        EventManager.SetCancelled(true)
    end
end)
```

---

### Broadcast server restart

```lua
for _, p in ipairs(Player.GetAll()) do
    p:SendMessage("Server restarting soon")
end
```

---

### Prevent kicks

```lua
EventManager.Listen("ServerPlayer:Kick", function(name, reason)
    EventManager.SetCancelled(true)
end)
```

---

## Execution Flow Diagrams

### Player sends chat message

```mermaid
flowchart LR
    Lua[player:SendMessage()]
    Engine[ServerPlayer::SendMessage]
    Event["ServerPlayer:SendMessage"]
    Listener[Lua Listener]
    Cancel{Cancelled?}

    Lua --> Engine --> Event --> Listener --> Cancel
    Cancel -- No --> Deliver[Message Sent]
    Cancel -- Yes --> Blocked[Message Blocked]
```

---

### Player joins server

```mermaid
flowchart LR
    Connect[Player Connects]
    Engine[Engine]
    Event[PlayerJoin Event]
    Script[Lua Script]

    Connect --> Engine --> Event --> Script
```

---

## Mental Models (Read This Twice)

> **Events notify. Hooks modify.**
> **Objects have methods.**
> **Methods emit method-events.**
> **Cancellation is contextual.**

If you remember those four rules, the API will always make sense.

---

## Final Notes

This documentation is intentionally:

* Narrative first
* Reference second
* Discoverable always

It is meant to be:

* Read once
* Skim forever
* Copied often

---

</code></pre><hr><h2>Global API Overview</h2><p>These globals exist automatically:</p>
Global | Purpose
-- | --
Console | Logging
Player | Player access
Entity | World entities
Events | High-level events
ClientEvents | Client → server
EventManager | Engine method events
Hooks | Behavior interception
Resource | Resource control
DataContainer | Typed data
Socket | Networking
Util | Utilities

<hr><h2>Common Recipes by Event</h2><h3>Welcome message on join</h3><pre><code class="language-lua">Events.On("PlayerJoin", function(player)
    player:SendMessage("Welcome to the server!")
end)
</code></pre><hr><h3>Chat filtering</h3><pre><code class="language-lua">EventManager.Listen("ServerPlayer:SendMessage", function(name, msg)
    if msg:find("badword") then
        EventManager.SetCancelled(true)
    end
end)
</code></pre><hr><h3>Broadcast server restart</h3><pre><code class="language-lua">for _, p in ipairs(Player.GetAll()) do
    p:SendMessage("Server restarting soon")
end
</code></pre><hr><h3>Prevent kicks</h3><pre><code class="language-lua">EventManager.Listen("ServerPlayer:Kick", function(name, reason)
    EventManager.SetCancelled(true)
end)
</code></pre><hr><h2>Execution Flow Diagrams</h2><h3>Player sends chat message</h3><pre><code class="language-mermaid">flowchart LR
    Lua[player:SendMessage()]
    Engine[ServerPlayer::SendMessage]
    Event["ServerPlayer:SendMessage"]
    Listener[Lua Listener]
    Cancel{Cancelled?}

    Lua --&gt; Engine --&gt; Event --&gt; Listener --&gt; Cancel
    Cancel -- No --&gt; Deliver[Message Sent]
    Cancel -- Yes --&gt; Blocked[Message Blocked]
</code></pre><hr><h3>Player joins server</h3><pre><code class="language-mermaid">flowchart LR
    Connect[Player Connects]
    Engine[Engine]
    Event[PlayerJoin Event]
    Script[Lua Script]

  

