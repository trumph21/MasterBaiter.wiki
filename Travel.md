# Travel

Two other plugins do the work: **vnavmesh** walks, **Lifestream** teleports. The
job here is deciding *whether* a place is reachable and recovering when a step
does not take.

## Attunement is the truth, not the sheets

The `Aetheryte` sheet lists destinations that are not teleport targets at all.
The character's own list is authoritative:

```csharp
Telepo.Instance()->UpdateAetheryteList()
```

It contains exactly what is unlocked and flyable. Level is **not** the gate —
a level 90 character who never visited a zone still cannot teleport there — so
checking a level would be both wrong and redundant.

> **This function rebuilds the list. It is not a getter.**
> It must run on the framework thread and only while logged in. Read it on a
> timer, cache the result, and let everything else look at the cache. See
> [Things that went wrong](Things-that-went-wrong#the-crash).

Until the list has been read once, do **not** lock anything out. A wrong "no"
makes vendors disappear; Lifestream refuses an impossible teleport anyway.

## Lifestream's IPC returns true when it fails

`Lifestream.Teleport` reporting success does not mean a teleport happened. Retry
on a **territory change** rather than on the return value, and give aethernet
hops (Old Gridania, The Pillars) several attempts — firing the shard hop before
the first teleport has landed is a common way to lose a stop.

Useful numbers from practice: retry a refused teleport for ~25 s, up to 8
aethernet attempts. One refusal used to cost a vendor carrying nineteen baits.

## Close the shop before travelling on

Lifestream refuses the next teleport while a shop window is open. Closing it is
part of leaving, not part of buying.

## Cosmic Exploration is a multi-stage trip

There is no aetheryte to a planet. The route is:

```
teleport to Bestways Burrow (aetheryte 175, Mare Lamentorum, territory 959)
   → walk to the Moon Rover NPC "Drivingway" (data id 1052581)
   → planet window: select row, then Blast Off
   → yes/no dialogue comes AFTER Blast Off, not before
   → arrive, then walk to the shop NPC
```

Two things this costs you if missed:

* **Sinus Lacrimarum is the nearest aetheryte by raw distance and the wrong
  answer** — Bestways Burrow is much closer on foot.
* **The trip still needs an aetheryte.** Waving Cosmic destinations through as
  "reachable" without checking Bestways Burrow means offering a trip that stops
  halfway for anyone without that attunement.

Detect arrival by capturing the territory **at the planet window**, not at the
start of the trip: a territory captured before the teleport makes the very next
zone change look like arrival.

## Flying arrives above the NPC, not at it

`PathfindAndMoveCloseTo(dest, fly: true, range)` flies to within `range` and
stops there — **in the air**. The distance is right, the height is not, and from
up there nobody can be interacted with.

What this looks like in a log is not a flight problem at all:

```
Walked to Junkmonger in 42,4 s.
Talked to Junkmonger at 3,5 distance.
No window opened at Junkmonger, talking again.     ← six times
Junkmonger no window opened, trying approach 1 of 6.
```

Every diagnostic says the character is standing next to the vendor, so the
recovery that fires is "try another spot on the ground" — which mid-air changes
nothing. It cost eighty seconds and only ended when the player landed by hand.

**Dismount is `GeneralAction 23`**, in the same sheet as Mount Roulette (9) and
Flying Mount Roulette (24). Land before interacting, and give the fall a moment:
dismounting in the air drops the character, and interacting during the fall
fails the same way.

Only land when actually airborne — `ConditionFlag.InFlight`. A **mounted**
character on the ground can talk to vendors, so dismounting every time costs a
second at every stop for nothing.

## Talk dialogues

NPC greeting boxes need to be clicked through, and re-interacting while one is
open loops forever. Handle the `Talk` addon as its own step.

## Diagnostics are not optional here

Every failure in travel looks identical from the outside: the character stands
still. Log the route state on every transition, log why a teleport was refused,
log which aethernet shard was picked, and run a watchdog (2 minutes) that gives
up loudly instead of hanging quietly.

## A zone change is not an arrival

`ClientState.TerritoryType` changes before the character exists to be asked
where it is. For a moment afterwards `LocalPlayer` is null — and
`SimpleMove.PathfindAndMoveCloseTo` pathfinds from
`LocalPlayer?.Position ?? default`, so the start becomes the map origin. (This
paragraph first said the position "had not settled yet"; that was a guess from
the outside, and reading the source replaced it. The guard is the same either
way — require a player and a position that is not the origin.)

Pathfinding in that window produces a route from the origin, and the character
then walks that stranger's route from wherever he really is. Read from a log,
216 ms after the territory change:

```
Territory: 956 -> 1185
Kicking off pathfind from <0. 0. 0> to <-9,05. -0,97. 86,75>
... ten seconds of walking into the aetheryte ...
Goplu stuck on the way, trying approach 1 of 6.
```

Wait for a position that is not the origin, and for `BetweenAreas` to clear,
before asking for a path. A second of waiting costs less than a route from the
wrong beginning — and this affects every teleport, so it is easy to mistake for
a quirk of the navmesh.

## A measured height beats a guessed one

A shipped vendor table can carry a flag like "this height is approximate", and
the obvious response is to ask vnavmesh for the floor near that spot. Do that
only when there is nothing better.

The flag describes the **table entry**, not the reading. When the NPC is in the
object table, its position is measured, and replacing that height with a floor
search trades an answer for a guess. In a zone built on several levels the
search finds the wrong deck: the character walked to a point nine units below
the vendor and reported `12,9 away, too far to interact` six times before the
stop was dropped. A vertical gap is fatal — interaction range is about six, and
the height alone exceeded it.

## Retry somewhere else, not somewhere computed

Approach spots around an NPC were placed by angle: `attempt - 1` of six, times
tau, offset from a centre. Sound, until the centre changed between attempts —
the live position when the NPC was in range, the stored one when it was not.
Attempts 4, 5 and 6 came out at attempt 1's exact coordinates, where the
character was already standing. vnavmesh reported arrival in under a second, the
interaction failed at the same distance as before, and the retry budget was
spent without a single new place tried.

Remember the spots already walked to and skip any new one within a couple of
yalms of them. **A retry that does the same thing is not a retry** — the same
rule as the retainer that would not open, one layer down.

## Read vnavmesh's source, not its behaviour

Three things that cost time here are plain in the source and invisible from
outside. Worth reading `AsyncMoveRequest.cs`, `Movement/FollowPath.cs` and
`NavmeshQuery.cs` before inferring anything from what the character does.

**`Path.IsRunning` false does not mean arrived.** `FollowPath.OnNavmeshChanged`
calls `Waypoints.Clear()`, and `IsRunning` is just `Waypoints.Count > 0`. The
navmesh reloads right after every zone change, so a path started too early is
silently thrown away and reads as a completed walk. It also clears on user
input (`CancelMoveOnUserInput`) and on the plugin's own stuck handling
(`StopOnStuck`, off by default). **Judge arrival by distance to the point you
asked for**, never by the path ending.

**`FindPointOnFloor` is not a height tolerance.** Its signature reads
`(point, halfExtentXZ, allowUnreachable)` — the float is horizontal. Vertically
it searches `2048` and returns the highest ground *below* the point. Under a
multi-level city that is the deck downstairs. When you want "put this near the
mesh", `Query.Mesh.NearestPointReachable(p, halfExtentXZ, halfExtentY)` takes a
bounded box in both directions and filters to polygons the flood fill says are
connected.

**Pathfinding starts from `LocalPlayer?.Position ?? default`.** A null player
gives a path from the map origin, which the character then walks from wherever
it really is. `from <0. 0. 0>` in vnavmesh's log is that, not a position that
has not settled.

Useful neighbours while you are in there: `Query.Mesh.IsPointOnMesh(p,
halfExtentY, allowUnreachable)` validates a spot before you walk to it, and
`Path.NumWaypoints` tells you whether the path is plausible — a two-waypoint
path across a city is not.

One asymmetry to know if you consider `Nav.Pathfind` + `Path.MoveTo` instead of
`SimpleMove.PathfindAndMoveCloseTo`: the `range` argument of the latter becomes
`FollowPath.DestinationTolerance`, which stops the walk once you are within it
of the last waypoint. `Path.MoveTo` takes no such argument, so that behaviour is
lost and has to be rebuilt.
