# Things that went wrong

Kept because the fix makes no sense without the failure.

## The crash

The game died during a zone change.

`Telepo.UpdateAetheryteList()` was being called from the window's `Draw` method —
once per vendor per bait, so hundreds of times per frame. It is not a getter; it
rebuilds the list. During a zone change it reached into nothing and took the
game with it.

**Fix:** read it on the framework tick, at most every few seconds, behind a
logged-in check, and cache. Everything else reads the cache. Route planning and
market-board lookups got the same treatment (1 s throttles) for the same reason.

**Lesson:** in a per-frame method, a call that looks like a property may be a
game function with side effects.

## Silent purchases

Scrip purchases did nothing. No error, no log line.

The confirmation dialogue is `ShopExchangeItemDialog`, not `SelectYesno`. The
plugin was waiting for a window that never appears.

**Lesson:** every silent failure cost a round trip of "reload and check the
log". Diagnostics were added everywhere afterwards — route state on transitions,
"Nothing to buy at this X: N missing, M found", aethernet hop ids, teleport
blockers, a two-minute watchdog. That paid for itself many times over.

## The false arrival

`_fromTerritory` was captured when the Cosmic trip started — before the teleport.
The teleport itself then looked like the arrival.

**Fix:** capture the territory at the planet window, the last point before the
actual transition.

## The coincidence that looked like a fix

Blast Off was read as param 7 at offset 4. It worked. It was luck: the offset
was wrong and happened to hit the right row for the planet being tested.

**Lesson:** "it worked once" is not evidence about an offset. Record real clicks
and read the parameters.

## Fixing something that was not broken

A shop was picking what looked like the wrong dialogue entry, so a Materia
penalty was added to the scoring — based on a log that had been truncated with
`head`. The user's answer: *"der shop von eben war der richtige, da war der bait
drinne."* The scoring had been right. The change was reverted.

**Lesson:** a truncated log is not a log. And the person watching the screen has
information the log does not.

## Two wrong diagnoses of the same symptom

A market-board query never answered. First guess: search cooldown. Second guess:
the position of the second query. Both wrong. The user supplied the answer:
*"es gibt aktuell keine bladed steel jig im market board vllt liegt es daran?"*

There were no listings. The empty result was correct.

**Lesson:** before explaining why the mechanism failed, check whether it
succeeded and the answer is simply "none". See
[Market board](Market-board#nothing-listed-and-no-answer-look-identical).

## The aethernet hop that was too early

Diagnosed by the user: *"ich glaube das versucht zu schnell den kristall teleport
zumachen."* Correct. Lifestream's IPC had returned `true` from a teleport that
had not happened yet.

**Fix:** drive the retry from the territory change, not from the return value.

## Learning the wrong NPC

The "learn the NPC I am talking to" feature recorded Searchingway, standing 1.3
units from Drivingway, because it picked by proximity.

**Fix:** prefer `TargetManager.Target` — the NPC actually being spoken to — and
keep a way to forget a learned entry.

## Breaking Go for Cosmic vendors while tidying up

An aetheryte cleanup made `Reach` require `Navigable`, which Cosmic destinations
are not — they are reached by vehicle. Every Cosmic `Go` button vanished.

**Fix:** split the concepts. `HasPosition` (do we know where it is) is not
`Navigable` (can we walk a mesh path to it).

**Lesson:** this is also why reachability lives in exactly one place now. It had
been answered separately in the Go button, the route planner and the self-check,
and two of the three were wrong after Cosmic Exploration was added.

## Silently dropping every Cosmic price

The price filter accepted only item category 100 ("Currency"), which is right for
crystals and materials. Cosmocredit is in category 63 ("Other"), so every Cosmic
price was discarded — and the preview showed a question mark for them.

**Lesson:** a filter that removes junk also removes anything the category system
files unexpectedly. Check the categories of the things you *want* to keep.

## One price per bait

`_prices.TryAdd(itemId, …)` keeps the first price found. Dragonfly's Cosmocredit
price won, so at the scrip exchange it had no price at all — and after a
half-fix, it showed a Cosmocredit sum for a purchase paid in scrips.

**Lesson:** a wrong number is worse than no number. A sum you will not pay looks
exactly like a sum you will.

## UI regressions from UI features

Adding sortable columns pushed `Fish` and `Missing` into `Fi…` and `Miss…`,
because the sort arrow needs room the fixed widths did not have. Adding scrip
prices broke the price column, which had been narrowed on the assumption that
`77 gil` was the longest thing in it.

**Lesson:** a column width is an assumption about content. Both changed the
content.

## Treating "off" as "unknown"

Two related tooltip bugs, the same shape:

* With saddlebag counting switched off, the tooltip announced *"Saddlebag not
  counted — switched off under Options"*. Nobody needs to be told the thing they
  switched off is off.
* With the retainer count unknown, the reminder used `total > seen`, which is
  `0 > 0` — false. So the hint disappeared exactly when it was most needed.

**Lesson:** off, empty and unknown are three states. Code that folds them into
two says the wrong thing in at least one case.

## Two disconnects in one night

Moving items introduced a failure mode the plugin did not have before. Until
then everything could only fail by doing nothing: a purchase that was refused,
a trip that stalled. An item move can fail by doing the wrong thing — or by
being refused so often that the server drops the connection.

**First disconnect.** Twenty-seven stacks queued into a saddlebag that had one
free slot. Twenty-six refusals in seven seconds, four packets a second, and the
connection went. The code did not notice that nothing was moving.

Three fixes came out of it: count the free slots before queueing, stop after
three consecutive refusals, and slow moves to 1200 ms — deliberately not scaled
by the user's speed setting, because turning the speed up should not move a
limit that came out of an incident.

**Second disconnect, same night.** The queue was still 27 long. The free-slot
count had read the containers of a **closed** saddlebag, which report
`IsLoaded == true` and hand out empty slots. Seventy empty slots looked like
seventy free ones.

The window, not the container, is the question — and `AgentId.InventoryBuddy`
with `Show()` does not open it; `UIModule.ExecuteMainCommand(77)` does.

**And once more, one layer down.** With the window open the count was still
wrong: the premium saddlebag reports two containers with seventy empty slots
whether the account has it or not. `PlayerState.HasPremiumSaddlebag` decides
which halves are real.

Three times the same shape of mistake, each a level deeper:

| Read as | Actually |
|---|---|
| empty slot | closed window |
| empty slot | container that does not exist |
| zero balance | currency not readable here |

**Lesson:** absence of data is not data — and the plugin now says so in three
different places because it was learned three separate times.

## A currency you can only read in one zone

Cosmocredits read as zero everywhere except inside Cosmic Exploration. The
route planner concluded the player was broke and dropped every Cosmic stop —
silently, because a vendor you cannot pay is simply not a stop.

The fix is the saddlebag's fix again: remember what was seen, believe a reading
above zero immediately, and do not believe a zero when more was seen before.
Purchases subtract what they cost, which is the one moment a change to the
balance is certain.

## The button that hid instead of explaining

The first version of "fetch from the saddlebag" only appeared when it had
something to do. It never appeared, and there was no way to tell whether
nothing was there or something was broken.

A disabled button with the reason in its tooltip is better than an absent one —
and the tooltip needs `ImGuiHoveredFlags.AllowWhenDisabled`, or it stays hidden
exactly when there is something to explain.

## "Have" that you cannot fish with

Counting the saddlebag and retainers towards the stock was right for buying and
wrong for everything else. 504 Red Maggots with a retainer read as a full
supply while the bag held none, and the fetch button had nothing to do because
`Missing` was zero.

One number was doing two jobs. There are two columns now, `Total` and `Bag`,
and the fetch works from the bag shortfall.

## Fixing the wrong end of "it does not open"

When the second retainer would not open, the first fix was patience — retry the
selection after three seconds instead of waiting out a twenty-second deadline.
That was a reasonable guess and it was wrong: three retries changed nothing,
because the parameter itself was wrong.

**Retrying is the right answer to a swallowed message and the wrong answer to a
wrong message.** Telling them apart takes one look at whether *anything*
changed.
