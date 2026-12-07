# MappingTheRealm IPC

Copy `MappingTheRealmIpc.cs` and `MovementOptions.cs` into your Dalamud plugin. The client only needs Dalamud. The provider must be installed and enabled. Check `IsAvailable` before making calls.

```csharp
using MappingTheRealm.Ipc;

private readonly MappingTheRealmIpc navigator;

public Plugin(IDalamudPluginInterface pluginInterface)
{
    navigator = new MappingTheRealmIpc(pluginInterface);
}

public async Task GoToVendor(uint enpcId, CancellationToken token)
{
    if (!navigator.IsAvailable || navigator.ApiVersion < 6)
        throw new InvalidOperationException("MappingTheRealm is unavailable.");

    await navigator.PathToEnpcAsync(enpcId, token);
}
```

All route methods complete when travel finishes or fail with an exception. Only one route can run at a time. Cancelling the token passed to a route method calls `Stop`; `Stop` only cancels a route started by your plugin. `IsPathing` reports any active MappingTheRealm route. Housing wards are numbered 1 through 30 and plots 1 through 60 in IPC calls.

Every route method and `CanReachAsync` accepts an optional final `MovementOptions? movementOptions = null` argument. The C# client requires at least API 6 for route and reachability calls. Newer endpoints have their own minimum versions.

API 7 adds `FindClosestDestinationAsync`, which calls `MappingTheRealm.FindClosestDestination` with signature
`Task<int>((uint TerritoryId, Vector3 Position)[] destinations, CancellationToken token)`.
It returns the zero-based index of the lowest estimated-cost reachable destination, or `-1` when none qualify.
Ties keep input order. The query uses the current player origin and configured movement settings and does not start travel.

| Method | Purpose |
| --- | --- |
| `PathToTerritoryAsync(uint territoryId, CancellationToken token)` | Enter a territory. |
| `PathToAsync(uint territoryId, Vector3 position, CancellationToken token)` | Move to a position, including travel across territories. |
| `PathToAllowPartialAsync(uint territoryId, Vector3 position, CancellationToken token)` | Try the exact route, then attempt a partial walk inside the destination territory if no exact route can be planned. |
| `PathToAreaAsync(uint territoryId, Vector3 center, float radius, bool includeHeight, CancellationToken token)` | Move to reachable ground within the given radius. |
| `GetMovementPolicy()` | Read the current mount, roulette, mount ID, flight, sprint, and minimum mount and sprint distances as a named tuple. Requires API 4. |
| `PathToHousingAsync(uint territoryId, Vector3 position, int ward, CancellationToken token)` | Move to housing coordinates in a ward. |
| `PathToHousingPlotAsync(uint territoryId, int ward, int plot, CancellationToken token)` | Travel to the specified ward and stop at the plot placard. |
| `PathToInteractableAsync(uint territoryId, Vector3 position, uint baseId, CancellationToken token, float range = 0)` | Move into range of an actor. Pass `Vector3.Zero` to look up the position by ID. |
| `PathToInteractableAsync(uint territoryId, uint baseId, CancellationToken token, float range = 0)` | Look up an indexed aetheryte, ENPC, or EOBJ in the specified territory and stop within range. |
| `PathToAnyInteractableAsync(uint territoryId, Vector3 position, uint[] baseIds, CancellationToken token)` | Move to the supplied destination and stop in range of any listed actor base ID. It does not search zones or interact. |
| `PathToHousingInteractableAsync(uint territoryId, Vector3 position, uint baseId, int ward, CancellationToken token)` | Travel to the ward and stop in range of the supplied actor base ID near the supplied coordinates. Does not select a plot or interact. |
| `PathToEnpcAsync(uint enpcId, CancellationToken token)` | Find and move to an ENPC, preferring its placement in the current territory. |
| `PathToNearestEobjAsync(uint[] eobjIds, CancellationToken token)` | Search known locations across territories, rank by route cost, and move to the first reachable EOBJ. |
| `GetMendersAsync(CancellationToken token)` | List indexed mender placements. Requires API 9. |
| `PathToNearestMenderAsync(CancellationToken token)` | Move into interaction range of the lowest estimated-cost reachable mender. Requires API 9. |
| `CanReachAsync(uint territoryId, Vector3 position, CancellationToken token)` | Check route reachability without moving. |
| `Stop()` | Cancel the active route if your plugin started it. |

Automatic ENPC and EOBJ searches skip restricted territory placements outside the current territory. For an intentional visit, pass the exact territory ID to `PathToInteractableAsync`. The route needs a supported entrance and any required unlocks.

`ApiVersion` returns 9 for this build. API 4 introduced `PathToArea` and `GetMovementPolicy`. For area routes, pass `false` for horizontal distance or `true` to include height. When changing territories, area routes rank entrances using estimated travel to the target area. Once inside, the route tries a bounded set of candidate endpoints and reports an error if none can be reached.

API 8 adds `PathToAllowPartial`. It returns `(bool ReachedDestination, uint TerritoryId, Vector3 Position)` after movement stops. `Position` is the live stopping position, and `ReachedDestination` uses the normal 1.5-yalm arrival tolerance in three dimensions. A partial route uses a measured ground waypoint that makes progress toward the goal. The call throws if it cannot find such a waypoint or if movement fails. Use `PathTo` for steps that require arrival.

API 9 adds two mender channels.

| Channel | Raw IPC signature |
| --- | --- |
| `MappingTheRealm.GetMenders` | `Task<(uint BaseId, string Name, uint TerritoryId, Vector3 Position)[]>(CancellationToken token)` |
| `MappingTheRealm.PathToNearestMender` | `Task(MovementOptions? options)` |

The catalog contains one row per indexed placement, including restricted territories. A base ID can appear more than once. Use `TerritoryId`, `Position`, and `BaseId` for actor-aware routing. Catalog entries describe game data and may require unlocks or a specific instance.

```csharp
var menders = await navigator.GetMendersAsync(token);
if (menders.FirstOrDefault(mender => mender.TerritoryId == desiredTerritory) is { BaseId: > 0 } mender)
    await navigator.PathToInteractableAsync(mender.TerritoryId, mender.Position, mender.BaseId, token);

// Or let MTR select the destination.
await navigator.PathToNearestMenderAsync(token);
```

Automatic selection ranks menders by estimated route cost from the current player position using the request's movement settings. It skips restricted placements outside the current territory and throws if no candidate qualifies. Travel ends within interaction range, ready for the caller to open the repair menu.

### Per-request movement options

Omit the options argument or pass `null` to use the configured MTR settings. Each property left `null` inherits the corresponding MTR setting. Specified values apply to that request through zone changes and replanning.

```csharp
await navigator.PathToAsync(612, destination, token,
    movementOptions: new MovementOptions { UseFlight = false });

await navigator.PathToInteractableAsync(133, 2001690, token,
    movementOptions: new MovementOptions { UseMount = false }, range: 3f);
```

Mount, flight, and sprint options cover `UseMount`, `UseMountRoulette`, `MountId`, `UseFlight`, `UseSprint`, `MinMountDistance`, and `MinRunDistance`. Set `UseMountRoulette = false` when you want to select a specific `MountId`. Disabling mounts also disables personal flight. A request that explicitly forbids flight requires the character to land before moving. An unmounted request dismounts on the ground if needed. Game unlocks and zone restrictions still apply.

API 6 adds `UseAetherytes`, `UseAethernet`, `UseWarps`, `UseChocoboPorter`, `UseConnectionCheck`, `MinimumGilReserve`, and `ExcludedAetheryteIds`. A supplied exclusion array replaces the current list for that request. An empty array clears it for the request. `UseConnectionCheck` controls live navmesh checks during planning. `CanReachAsync` uses the transport graph without a live navmesh check.

API 6 keeps the route signatures introduced in API 5. Raw callers must pass the final `MovementOptions?` argument explicitly, even when it is `null`. The two interactable channels take a `float range` immediately before the options. Pass `0f` for the default interaction range.

The overload without coordinates calls `MappingTheRealm.PathToInteractableById`. For example, `PathToInteractableAsync(128, 48, token)` and `PathToInteractableAsync(128, Vector3.Zero, 48, token)` both look up the same aethernet shard. The lookup fails if the specified territory has no indexed placement for that ID. If an ID has several indexed placements in a territory, the lookup uses the first match. Pass explicit nonzero coordinates to choose a specific placement.

For either overload, `range: 0` uses the game's interaction range check and aims 0.5 yalms inside the horizontal limit. For event NPCs and objects it also tries to finish within 2 yalms in world distance when it can verify a short walking approach. A positive range measures world distance in yalms from the player to a loaded, targetable object with the supplied base ID. For example, `await navigator.PathToInteractableAsync(128, 48, token, range: 10f);` stops within 10 yalms of the shard.
