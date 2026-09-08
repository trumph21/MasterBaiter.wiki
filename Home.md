# MasterBaiter

A Dalamud plugin that keeps fishing bait and lures stocked: it reads the
GatherBuddy Reborn auto-gather list, works out which bait those fish need,
compares that against what you own, and buys the rest.

This wiki is the **field notebook** — the things about FFXIV's data and its
windows that cost a session to find out, written down so the next person does
not pay for them twice. Where a note came from an actual failure, the failure
is described, because a rule without its reason gets deleted by the next person
who thinks it looks redundant.

## Pages

| Page | What is in it |
|---|---|
| [Game data](Game-data) | Lumina sheets: where prices, shops and vendors actually live, and where they do not |
| [Windows and clicks](Windows-and-clicks) | Driving the game's own UI: FireCallback, ReceiveEvent, dialogs |
| [Inventory](Inventory) | What counts as "you own this": bags, saddlebag, retainers, free space |
| [Travel](Travel) | Teleporting, attunement, Lifestream, vnavmesh, Cosmic Exploration |
| [Market board](Market-board) | Asking the board, and the difference between "nothing listed" and "no answer" |
| [Building and releasing](Building-and-releasing) | .NET 10, the dev plugin folder, packaging, the custom repository |
| [Things that went wrong](Things-that-went-wrong) | Postmortems worth keeping |

## The one rule behind most of these notes

**Absence of data is not data.** An empty container is not an empty bag, a
missing price is not a free item, and a silent purchase is not a completed one.
Nearly every bug in this plugin's history was some version of treating "I do not
know" as "zero".

Its twin, learned later and the harder of the two: **data present is not data
about what you asked.** While the game hands over from one retainer to the next,
the new name sits above the old bag, and every flag involved says "loaded". Both
are answered the same way — ask the window that is open, not the structure
behind it.
