---
name: roblox-npc-pathfinding
description: Guides AI agents to implement server-optimized, unstuck-safe NPC pathfinding using Roblox PathfindingService, network ownership control, and state machines.
---

# Roblox NPC AI & PathfindingService Standards

Follow these rules whenever creating or optimizing NPC movement, enemy AI, or `PathfindingService` navigation in Roblox.

## 1. Network Ownership & Physics Stability
- **Prevent client-side physics hijacking:** Set `PrimaryPart:SetNetworkOwner(nil)` on server-controlled NPCs so the server maintains authoritative movement and prevents stutter when players walk nearby.
- **Collision groups:** Assign NPCs to a dedicated `PhysicsService` collision group (`"NPCs"`) configured not to collide with each other, preventing crowd bottlenecks in narrow corridors.

## 2. PathfindingService Best Practices
- Configure `CreatePath` parameters explicitly (`AgentRadius`, `AgentHeight`, `AgentCanJump`, `WaypointSpacing`, and `Costs`) to match the NPC's rig dimensions.
- Wrap `path:ComputeAsync(origin, target)` inside `pcall` and verify `path.Status == Enum.PathStatus.Success` before reading waypoints.
- **Avoid `MoveToFinished:Wait()` blind spots:** Always pair `humanoid:MoveTo()` with a timeout fallback or distance check so an NPC does not freeze indefinitely if a waypoint is slightly unreachable.

## 3. Obstacle Recovery (`path.Blocked`) & Throttling
- Connect to `path.Blocked` and recompute the path immediately only when `blockedWaypointIndex >= currentWaypointIndex`.
- **Throttle path recomputation:** Never recompute paths every `Heartbeat` frame. Update target paths on a controlled interval (`0.25s` – `0.5s`) or only when the target moves beyond a distance threshold (e.g., `> 4` studs).
- Clean up active path connections and state loops when `Humanoid.Died` or `npc.Destroying` fires.

```lua
-- Example: Safe server network ownership and path creation
local PathfindingService = game:GetService("PathfindingService")

local function createAgentPath()
    return PathfindingService:CreatePath({
        AgentRadius = 2.5,
        AgentHeight = 5,
        AgentCanJump = true,
        WaypointSpacing = 4,
    })
end
