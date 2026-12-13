---
name: roblox-luau-architecture
description: Enforces modern Luau strict typing, modular server-client separation, and Rojo-compatible project structure when generating or refactoring Roblox code.
---

# Roblox Luau Architecture & Code Standards

When writing or reviewing Roblox Luau scripts, follow these architectural and syntax rules strictly.

## 1. Modern Luau & Type Safety
- Always start module scripts and core server/client scripts with `--!strict` (or `--!nonstrict` only when interfacing with untyped legacy APIs).
- Define explicit `export type` annotations for shared data structures, player profiles, and module interfaces.
- Avoid deprecated globals (`wait()`, `spawn()`, `delay()`). Always use the `task` library (`task.wait()`, `task.spawn()`, `task.delay()`, `task.defer()`).

## 2. Service & Directory Separation
Organize code cleanly across Roblox's network boundary:
- **`ReplicatedStorage/Shared` (`ModuleScript`):** Pure logic, shared types, constants, and utility functions accessible to both server and client. Never store sensitive server secrets here.
- **`ServerScriptService/Server` (`Script` & `ModuleScript`):** Authoritative game state, combat validation, economy transactions, and `DataStoreService` operations.
- **`StarterPlayerScripts/Client` (`LocalScript` & `ModuleScript`):** User input (`UserInputService`, `ContextActionService`), camera control, UI updates, and local visual effects (VFX/SFX).

## 3. Lifecycle & Memory Management
- Clean up `RBXScriptConnection` instances when objects or players are destroyed (`PlayerRemoving`, `Instance.Destroying`).
- Use `CollectionService` tags (`GetInstanceAddedSignal`, `GetInstanceRemovedSignal`) instead of scattering identical scripts inside workspace models.
- Never run unthrottled `while true do` loops; bind frame updates to `RunService.Heartbeat` or `RunService.RenderStepped` with proper delta-time (`dt`) scaling.
- ---
name: roblox-datastore-security
description: Enforces server-authoritative validation for RemoteEvents/RemoteFunctions and implements resilient, anti-exploit DataStore persistence patterns in Roblox.
---

# Roblox Security & DataStore Persistence

Follow these security and data integrity rules whenever implementing multiplayer networking or player data saving.

## 1. Zero-Trust RemoteEvent / RemoteFunction Rules
- **Never trust client parameters:** Validate the type (`typeof(arg) == "number"`), range (`arg > 0 and arg < 1000`), and NaN check (`arg == arg`) of every argument sent from a `LocalScript`.
- **Server-side authority:** Never let the client send currency amounts, damage values, or item IDs directly to grant rewards. The client may only send *intent* (e.g., `"RequestBuyItem"`, `"UseSkill"`), and the server calculates costs, cooldowns, and eligibility.
- **Rate limiting:** Implement per-player cooldown timestamps on sensitive `OnServerEvent` handlers to prevent remote spamming.

## 2. Safe DataStore Patterns
- Wrap all `GetAsync`, `SetAsync`, and `UpdateAsync` calls in `pcall` with exponential backoff retries.
- Prefer `UpdateAsync` over `SetAsync` when modifying player profiles to prevent race conditions and data overwrites.
- Implement session locking or dirty-flag tracking in memory so data is saved reliably on `PlayerRemoving` and `game:BindToClose()`.

```lua
-- Example: Safe server-side RemoteEvent validation
remoteEvent.OnServerEvent:Connect(function(player: Player, actionId: unknown)
    if typeof(actionId) ~= "string" then
        return
    end
    -- Verify cooldown, distance, and player state before executing
end)
