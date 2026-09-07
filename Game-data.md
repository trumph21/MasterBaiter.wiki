# Game data

Everything here is read through Lumina from the game's own Excel sheets.

## Where a price lives

There is no single price column. Three different places, and a bait can appear
in more than one.

| Source | Where the number is | Currency |
|---|---|---|
| Gil shop | `Item.PriceMid` of the item itself, **not** the shop row | gil |
| Special shop | `SpecialShop.Item[].ItemCosts[].CurrencyCost` | scrips, Cosmocredits, tomestones, … |
| Market board | Only from a live query, never from a sheet | gil |

### Cosmocredit is not in the "Currency" category

The obvious filter for "is this cost a real currency" is
`Item.ItemUICategory.RowId == 100` (Currency), which keeps crystals and crafting
materials out of the price column. Every scrip passes it.

**Cosmocredit and Lunar Credit sit in category 63 ("Other").** Filtering on 100
alone silently drops every Cosmic Exploration price. The plugin accepts category
100 *or* an item whose English name contains `cosmo` / `lunar credit`.

### A bait can have several prices

Dragonfly costs Cosmocredits at Cosmic Exploration and scrips at the exchange.
Storing one price per bait means whichever source is read first wins, and at the
other vendor the price silently disappears. Store them all and pick by the
vendor you are standing at — and if none of the known prices is in a currency
that vendor takes, say so rather than showing a sum nobody will pay.

### Scrip prices are not in the sheets at all for some bait

Baitbugs is in **no** gil shop, so `PriceMid` never surfaces, and its scrip
price did not come through the special-shop path either. Those are filled from a
shipped table scraped from the Lodestone Eorzea Database
(`tools/fetch-bait-prices.js`), used only where the game data is silent — a
shipped file ages when Square Enix changes a price, the game data does not.

The Eorzea Database has **no pages at all for Cosmic Exploration items**
(Cosmoworm, Cosmoth Pupa, Sticky Larva …), and Garland Tools returns
`tradeShops: []` with a placeholder price for them. Scraping cannot fix that
gap; only the game data can.

## Where a shop lives

A vendor NPC very often does not point at its shop directly. Two sheets sit in
between:

```
ENpcBase.ENpcData ─┬─> GilShop / SpecialShop            (direct, the easy case)
                   ├─> TopicSelect.Shop[]               (a dialogue menu)
                   └─> PreHandler.Target                (an unlock condition)
```

Checking only the direct entries loses 28 shops in this plugin's bait set — the
scrip exchanges are behind a `TopicSelect` almost without exception, so they
look like they do not exist and the bait looks craft-only.

## The scrip exchange chain

The scrip NPC does not carry a `SpecialShop` at all. It carries an
`InclusionShop` row, and the actual shops are three hops away:

```
InclusionShop ─> Category ─> InclusionShopSeries ─> SpecialShop
```

`Category.Name` is the same text the in-game window shows in its top selector,
which is what makes it possible to skip categories that hold no bait — 55 tabs
down to 9 in practice.

## Bait and lures

`Item.Unknown4 == 40000` marks a lure. As a cross-check the plugin also looks
for `lure` or `jig` in the **English** description, so the classification does
not depend on the client language. 188 tackle items, 29 of them lures.

Lures cost a multiple of what bait costs, which is why they get their own target
(default 10 against 300).

## Coordinates

`Level` is keyed the wrong way round from what you want: a location row points
at an object, not the other way round. Building the reverse map (`Object.RowId →
Vector3`) takes 28 known aetheryte positions to 101.

Getting this wrong is not fatal, it is just slow: "the nearest aetheryte" quietly
becomes "whichever came first in the sheet". In Limsa that meant walking 149
units to a market board with two others sitting 40 away — 23 seconds instead of 8.

Falling back to `TerritoryType.Aetheryte` is tempting and mostly wrong: of 213
such guesses only 6 landed in the right zone. The other 207 teleport you
somewhere else entirely.

Market boards are not in `Level` at all; their positions come from the map's LGB
files via `Lumina.Data.Files.LgbFile`.

## Sheets with no schema

The Cosmic Exploration sheets (`WKS…`) largely have no column names in
EXDSchema yet, so `WKSItemInfo` and friends read as empty objects through
XIVAPI. Anything needed from Cosmic Exploration has to come from the sheets that
*are* named, or from watching the window.
