# Inventory

"Do you already own this?" has four different answers depending on where the
item is, and three of the four places are not simply readable.

## What `GetInventoryItemCount` covers

```csharp
InventoryManager.Instance()->GetInventoryItemCount(itemId)
```

Covers **bags, equipped items and the armoury chest**. It does *not* cover the
saddlebag, and it does not cover retainers. Treating its answer as "everything
you own" buys the saddlebag's contents a second time.

## The saddlebag is only loaded while it is open

`InventoryType.SaddleBag1/2` and `PremiumSaddleBag1/2` report `IsLoaded == false`
until the player opens the saddlebag, **and again after they close it**.

So there are three states, not two:

| State | Meaning |
|---|---|
| Loaded, item present | you own this many |
| Loaded, item absent | you own none — a real answer |
| Not loaded | unknown, and **not** zero |

Reading it live means the count falls back the moment the window closes. Keep
the last reading, with the time it was taken, and say in the UI when it has
never been taken at all.

## Retainers: only the one you are talking to

The game loads `InventoryType.RetainerPage1..7` for the **active** retainer
only — `RetainerManager.Instance()->GetActiveRetainer()`. There is no way to ask
about a retainer you are not standing in front of.

The only honest approach is to write down what was seen while a retainer was
open, keyed by `RetainerId`, together with the timestamp, and to show that age
in the UI. A stock seen three days ago is a memory, not a reading.

Write only when something changed, or the save file is rewritten every frame.

#### The active retainer changes before their bags do

Selecting a row switches `GetActiveRetainer()` **immediately**. Their pages load
a second or two later. In between the game answers with the **new name over the
old bag**:

```
21:40:20.607  Retainer list: open row 1
21:40:20.611  Noted 27 tracked bait type(s) with Notacloneofmeone   ← 4 ms later
21:40:21.085  Noted 0 tracked bait type(s) with Notacloneofmeone
```

Those 27 belonged to the retainer before. It corrected itself after 474 ms
because that run was slow enough to read again — a faster one would have left a
stranger's stock in the save file permanently.

`IsLoaded` does not catch this: the pages *are* loaded, they are just the wrong
retainer's. Gate on the **inventory addon** being open and ready, the same
evidence used for moving items. The name is trustworthy; the pairing of name and
bag is not.

Stock written too high is worse than stock written too low: it makes `Missing`
too small, and then what is missing is never bought.

### Retainers you cannot open

`RetainerManager.Retainer.Available` is false for retainers left over after
shrinking a subscription — the greyed-out rows in the retainer list. Counting
them means a "go and check your retainers" reminder that can never be satisfied.
Filter on the flag, not on names or on the class/job column.

`GetRetainerCount()` returns 0 until the game has handed out the list, so 0 is
"I do not know how many" rather than "you have none". Before the first summoning
bell of a session that is *always* the answer, whether the character has eight
retainers or none — which makes it a bad thing to branch on. Read the count once
the retainer list is open; that is the first moment it means anything, and by
then you are standing at the bell anyway.

## Free space is not just empty slots

Bait stacks to 999. A slot holding 700 Mayfly still takes another 299, so free
space is:

```
empty slots × stack size  +  Σ (stack size − quantity) over partial stacks of that item
```

Count only `Inventory1..4`. A purchase never lands in the armoury, the saddlebag
or a retainer.

A container that is not loaded should be **skipped, not treated as full** —
better to attempt a purchase that may fail than to refuse one that would have
worked.

## Counting elsewhere changes what "target" means

Once the saddlebag and retainers count towards a target of 300, "buy up to 300"
is wrong: those items cannot be bought into the bag. A run has to buy the
**missing amount** on top of what is in the bag:

```
target for the purchase loop = current bag count + missing
```

Getting this wrong buys the entire off-bag stock a second time — the exact bug
the feature was meant to prevent.

## Moving items

`InventoryManager.MoveItemSlot(srcContainer, srcSlot, dstContainer, dstSlot, …)`
moves a **whole stack**. There is no split: `SplitItemSlot` does not exist in
the bindings, so an amount cannot be moved, only a slot.

That single constraint shapes every rule around it:

* A stack larger than the gap you are filling stays where it is — **unless the
  bag holds none at all**, where "too many" beats "none to fish with".
* Putting something away is only possible when a whole stack is surplus. One
  stack of 504 against a target of 300 cannot be split, so it stays.

### The window must be open, and open is not what you think

The container reports `IsLoaded == true` for a **closed** saddlebag, and hands
out empty slots. Seventy empty slots then look like seventy free ones. Every
move fired at them is refused by the server.

Ask the addon, not the container: `InventoryBuddy` for the saddlebag,
`InventoryRetainer` / `InventoryRetainerLarge` for a retainer, and check
`IsVisible` and `IsReady`.

The saddlebag can be opened from code — `UIModule.ExecuteMainCommand(77)`,
"Chocobo Saddlebag" in the `MainCommand` sheet. `AgentId.InventoryBuddy` with
`Show()` does nothing. A retainer cannot be opened this way at all; that needs
the whole summoning-bell chain.

### Count the room before queueing anything

Twenty-seven moves into a saddlebag with one free slot are twenty-six
refusals — and a burst of refused moves is what a disconnect is made of. Count
free destination slots first and cut the queue to fit.

Count only the halves the character actually has: **without a subscription the
premium saddlebag still reports two containers with seventy empty slots**.
`PlayerState.HasPremiumSaddlebag` says whether they are real.

### Pace it, and stop when refused

Numbers that came out of two disconnects, not out of taste:

| | |
|---|---|
| Between moves | 1200 ms, and *not* scaled by a user speed setting |
| Consecutive refusals before stopping | 3 |

A move that is accepted and not carried out looks exactly like one that
worked, so verify by counting: the bag must rise when fetching and fall when
stowing. The return value alone is not evidence.
