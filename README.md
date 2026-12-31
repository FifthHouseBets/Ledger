# FifthHouseBets public ledger

ledger.csv lists every pick posted on X by [@FifthHouseBets](https://x.com/FifthHouseBets),
with its result and a link to the tweet it went out on.

## Records by sport (as of 2026-12-31 9:20 AM CT)

- NFL: 142-144-5, +20.96u (2 pending)
  - 5HB card: 135-127-4, +17.01u (2 pending)
  - TD Launchpad: 7-17-1, +3.95u
- CFB: 41-44-0, -8.25u
- NBA: 91-74-3, +11.92u (8 pending)
- NHL: 80-45-0, -1.07u (4 pending)
- MLB: 318-328-64, -9.72u
  - Cheat Sheet: 56-58-10, -5.25u
  - Dinger Dandies: 5-36-4, -21.97u
  - Quiet Nights: 120-122-43, +5.53u
  - Home Dingers: 9-15-1, +17.13u
  - SATNAV: 128-97-6, -5.16u

All posted picks: 672-635-72, +13.84u. 14 posted picks are still pending and not counted.

## Columns in ledger.csv

| column | meaning |
|---|---|
| date | game date, America/Chicago |
| sport | NFL, CFB, NBA, NHL or MLB |
| stream | 5HB card, TD Launchpad, or the MLB product the pick was posted under |
| market | spread, moneyline, total, anytime td, home run, or hits+runs+rbi under |
| selection | the posted pick |
| posted_odds | American odds shown when the pick was posted |
| result | WIN, LOSS, PUSH, VOID or PENDING |
| units | profit or loss on a flat 1 unit stake |
| tweet_id | id of the tweet the pick went out on |
| tweet_url | link to that tweet |
| entry_odds | American odds the MLB pick was entered at. Units for MLB rows use this price. |
| entry_book, posted_book | sportsbooks for the MLB picks |
| clv_pp, clv_fair_pp | closing-line value for the MLB picks |

21+. Not financial advice.
