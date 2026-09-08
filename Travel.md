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
