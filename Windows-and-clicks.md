# Windows and clicks

Driving the game's own UI from a plugin. This is where most of the time went.

## FireCallback's third parameter is `close`

```csharp
addon->FireCallback(count, values, close);
```

Not `updateState`. Passing `true` closes the window you just talked to. The
planet-selection window kept shutting itself the instant it opened, and it was
this: the plugin was closing it.

## FireCallback is not the only way in, and sometimes the wrong one

Some controls are not callbacks at all but events on a node:

```csharp
addon->ReceiveEvent(AtkEventType.MouseClick, param, &evt, &data);
```

For the Cosmic Exploration planet window:

| Action | Mechanism | Parameter |
|---|---|---|
| Select a planet row | `MouseClick` | row index **+ 2** |
| Blast Off | `ButtonClick` | 7 |

Building the `AtkEvent` matters: `Node` = the addon's root node, `Target` =
`&AtkStage.Instance()->AtkEventTarget`, `Listener` = the addon.

A warning from experience: a wrong offset can *appear* to work. Reading param 7
with offset 4 selected the right planet purely by coincidence for one particular
planet, and looked correct until a different planet was tried.

## Record real clicks instead of guessing

```csharp
IAddonLifecycle.RegisterListener(AddonEvent.PreReceiveEvent, "AddonName", handler);
```

Log the event type and parameters while clicking the control by hand. Ten
minutes of this beats an afternoon of guessing offsets, and it is the only way
to tell a callback from an event.

## Confirmation dialogs are not all `SelectYesno`

Scrip purchases confirm through **`ShopExchangeItemDialog`**, not `SelectYesno`.
Watching for the wrong addon means the purchase sits there, nothing happens, and
nothing is logged — the most expensive kind of failure.

## Wait for the window to fill

A shop window exists before it has items in it. Firing a purchase at index 3 of
an empty list does nothing, quietly. Wait until the entries are actually
readable, and then wait again for the *inventory* to change — the game books a
purchase a few frames later, so counting immediately shows a gain of zero and
makes a working purchase look failed.

## The purchase index is not the loop counter

The index a shop expects is a field on the entry (`+17` in the values span for
that window), not the position in your own iteration. Using the loop counter
buys the wrong item — a bug with no error message, only a strange inventory.
Guard against duplicate indices while you are at it.

## Answer the cheap question first

Before firing a purchase, check what can be checked:

* **Currency**: the price and the currency are in the shop window. Without
  enough of it the purchase is accepted, nothing is booked, and only the
  five-second timeout reveals it — three times per bait. Fifteen baits made that
  minutes of nothing.
* **Space**: a purchase into a full inventory fails in exactly the same silent
  way. Count free slots *and* the room left in partly-filled stacks.

Both are the same lesson: if the answer is knowable before the request, ask it
before the request.

## Do not call game functions from Draw

`Draw` runs per frame, and a helper that looks like a getter may not be one. See
[Things that went wrong](Things-that-went-wrong#the-crash).

## The retainer list, and what one measurement is worth

Opening a retainer from the summoning-bell list took five measurements and
three wrong theories. The sequence is worth keeping because every wrong step
looked reasonable at the time.

1. A recording showed `RetainerList ListItemClick param 1` when the **first**
   retainer was clicked. Conclusion drawn: `param = row + 1`.
2. Firing `param 0` opened **Sort Retainers**. That fitted the theory and
   strengthened it.
3. `param 2` did not open the second retainer. Three retries, nothing.
4. A second recording, this time clicking the **second** retainer: again
   `param 1`. The parameter was never the row.
5. Through the callback instead: `0` nothing, `1` sort, `2` the first
   retainer, `3` and `4` nothing.

If 2 were the first row, 3 would be the second. It is not a row index at all —
it is a **command**: 1 sorts, 2 opens the selected retainer. The mouse event
clicks whatever is highlighted, and highlighting is done by a cursor a plugin
does not have.

The answer is two values, not one:

```csharp
values[0].SetInt(2);      // open the selected retainer
values[1].SetInt(index);  // which row
addon->FireCallback(2, values, false);
```

**A single measurement is not a rule.** Step 2 is the dangerous one: a
coincidence that agrees with a wrong theory is worse than no evidence, because
it stops the search.

## A recording shows what it sees, not what exists

The same chain taught the opposite lesson too. The first recording of a
retainer visit showed `RetainerList` → `Talk` → inventory, with no
`SelectString` in between, so the option menu looked as if it did not exist.

It does exist — twelve lines from "Entrust or withdraw items" to "Quit". It
simply does not announce itself through `PreReceiveEvent`.

Two practical consequences:

* Record **wide** and filter afterwards. The first attempt allowed only
  `MouseClick` and `ButtonClick` through and caught exactly one event out of
  the whole chain. Excluding `MouseMove`, `MouseOver`, `RollOver`, `Focus` and
  `Timer` is enough; everything else is worth seeing.
* An absent event is not an absent window. Check the game.

## Choosing a menu line by text, not by number

The retainer menu is a different length per retainer: "Reset retainer class"
is not always there, "View venture report" only during a venture. Selecting
line 11 is a bet. Search the text — `withdraw items`, `Quit` — and fail loudly
with the full list of what *was* there when nothing matches.
