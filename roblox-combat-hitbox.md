---
name: roblox-combat-hitbox
description: Guides AI agents to build low-latency client-predicted, server-validated combat systems, spatial hitbox queries, and raycast weapon mechanics in Roblox.
---

# Roblox Combat, Hitbox & Raycast Standards

Follow these rules whenever generating melee combat, projectile systems, or raycast weapon mechanics in Roblox.

## 1. Client-Predicted Visuals + Server-Authoritative Hit Validation
- **Never trust client hit claims blindly:** Let the client play immediate swing animations and local VFX for zero-latency responsiveness, then fire a `RemoteEvent` to the server with minimal targeting context (e.g., aim direction or hit target reference).
- **Server-side sanity checks:** Before applying damage on the server, verify:
  1. Attacker is alive (`Humanoid.Health > 0`) and not stunned/disabled.
  2. Attack cooldown has elapsed since the attacker's last valid strike.
  3. Distance between attacker and target falls within the weapon's allowed reach (accounting for reasonable ping tolerance, e.g., `maxRange + 4` studs).
  4. Line-of-sight raycast confirms no solid wall blocks the strike.

## 2. Modern Spatial Queries Over Legacy `.Touched`
- **Avoid `.Touched` for fast melee swings:** `BasePart.Touched` is unreliable at high speeds and prone to missed hits or double triggers.
- Use `Workspace:GetPartBoundsInBox()` or `Workspace:GetPartBoundsInRadius()` paired with `OverlapParams` (`FilterType = Enum.RaycastFilterType.Exclude`) to detect targets cleanly inside a swing window.
- Track hit characters in a per-swing lookup table (`hitTargets[character] = true`) so a single attack cannot damage the same target multiple times.

## 3. Raycast & Projectile Best Practices
- Always pass explicit `RaycastParams` excluding the shooter's character, cosmetic accessories, and non-collidable VFX parts.
- Validate raycast origin proximity to the shooter's `HumanoidRootPart` or weapon muzzle on the server to prevent wall-bang or infinite-range exploits.

```lua
-- Example: Server-side spatial hitbox query with OverlapParams
local function getTargetsInHitbox(originCFrame: CFrame, boxSize: Vector3, ignoreList: {Instance}): {Humanoid}
    local params = OverlapParams.new()
    params.FilterType = Enum.RaycastFilterType.Exclude
    params.FilterDescendantsInstances = ignoreList

    local parts = workspace:GetPartBoundsInBox(originCFrame, boxSize, params)
    local foundHumanoids: {Humanoid} = {}
    local seenCharacters: {[Model]: boolean} = {}

    for _, part in parts do
        local character = part:FindFirstAncestorOfClass("Model")
        if character and not seenCharacters[character] then
            local humanoid = character:FindFirstChildOfClass("Humanoid")
            if humanoid and humanoid.Health > 0 then
                seenCharacters[character] = true
                table.insert(foundHumanoids, humanoid)
            end
        end
    end

    return foundHumanoids
end
