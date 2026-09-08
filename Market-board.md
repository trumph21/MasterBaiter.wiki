# Market board

## Asking

```csharp
InfoProxyItemSearch.Instance()
```

Call `ClearListData()` before every request. Without it the previous item's
listings are still there and get read as an answer to the new question.

## Give the board room to breathe

Two requests too close together and the second is simply never answered. Read
from an actual log: the unanswered query came 13 ms after the previous result;
every query with two seconds or more of spacing came back.

Working values: **3 s between searches**, 5 s timeout, 2 attempts, and ~1 s to
let listings settle after they arrive.

The failure looks item-specific because it always hits whatever is second in the
list. It is not the item.

## "Nothing listed" and "no answer" look identical

An item nobody is selling and a query that was ignored produce the same empty
result. Do not claim a cause you cannot distinguish. The honest message names
both:

> nothing listed, or the market board did not answer

## Limits belong here more than anywhere else

Prices on the board are set by other players, not by a game sheet, so the
guards are not conveniences:

* a maximum per item
* a maximum per run
* **never buy a stack larger than what is missing** — the cheapest listing is
  often a stack of 999

## Finding a board

Market boards are not in the `Level` sheet; their positions come from the map's
LGB files. Which one you walk to matters: in Limsa the difference between the
nearest board and the one that comes first in the data was 149 units against 40,
or 23 seconds against 8.

A city has several. Limsa Lominsa Lower Decks and Old Gridania have six each,
Ul'dah five, The Crystarium two; The Pillars, Kugane and Old Sharlayan have one
in the shipped table. So if a player is given a choice of *where* to shop, the
choice is the **city** — six entries all reading "Limsa Lominsa Lower Decks"
would be no choice at all — and the distance calculation still picks the board
inside it.
