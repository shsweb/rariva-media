# Rariva app material for videos

Everything here is made to be shown in public. All pictures are 1320 x 2868
(iPhone size), in English, with US prices.

**How it was made:** these are the real pages of Rariva 1.3.3 (the version in
the stores), drawn by the app's own code with an example collection. They are
not filmed on a phone. Card prices and price charts are real ones from
1 January 2027; the collection is made up.

## scan/

| File | What it shows |
| --- | --- |
| `scan-one-card.mp4` | 5.5 s, 30 fps, no sound: empty table, Umbreon ex slides in (0.5 s), is found with its price (2.0 s), the result page slides in (2.4 s) |
| `scan-three-cards.mp4` | 9.8 s, 30 fps, no sound: Umbreon ex $1,004.60 (1.5 s), Mew ex $735.06 (4.5 s), Mega Gengar ex $636.86 (7.5 s), total $2,376.52 |
| `scanner-ready.png` | Scanner, no card yet |
| `scanner-card-in-frame.png` | Card in the frame, being read |
| `scanner-price-found.png` | Found: green outline and big price |
| `scan-result.png` | The result page |
| `scanner-pile-card-found.png`, `scanner-pile-total.png` | Several cards in a row, with the total |

## screens/ (each in `-light` and `-dark`)

| File | What it shows |
| --- | --- |
| `home-*` | Home with the collection's value, $5,181.11 |
| `collection-binder-closed-*`, `collection-binder-open-*` | The binder, closed and open (9 cards with prices) |
| `collection-grid-*` | The collection as a grid |
| `card-mega-gengar-*`, `card-mega-gengar-chart-*` | Card page and price chart, up 19.2% in a month |
| `card-umbreon-*`, `card-umbreon-chart-*` | Card page and price chart, down 5.1% in a month |

## Look

- App icon: `icon/rariva-icon-1024.png` (square; round the corners yourself)
- Colours: `colors.json`. Main ones: gold `#FFC043` to `#F5A524`, dark ink
  `#0E1426`, cream `#FFF6E3`; scanner green `#4ADE80` when a card is found
- Font: Nunito, in `fonts/` (open licence, see `OFL-Nunito.txt`). Prices and
  titles are ExtraBold or Black

## Please keep to this

- Say "scan", not "filmed on my phone", and do not give a scan time from these
  clips: their timing is staged, not measured.
- Prices change every day: say "about" or show the date.
- Do not promise profit. The chart is one month of one card.
- Do not show: the purchase page, ads, test texts, the back of a Pokémon card,
  real people's collections, names, e-mail addresses or accounts.
- Rariva is not made or approved by Nintendo, The Pokémon Company or any other
  card publisher. Do not use their logos.
