# FifthHouseBets — Public Ledger

Every pick we actually posted on X ([@FifthHouseBets](https://x.com/FifthHouseBets)),
with its settled result.  `ledger.csv` is regenerated and committed daily;
nothing is edited or removed after the fact, so the git commit history itself
is the timestamp proof.

Each product has its own ledger and its own start date, and they are never
blended into one number.  The account's current daily post is **SATNAV**;
the earlier products are retired but their records stay here permanently.

Tracking begins **2026-07-08**, the day the first posting format
launched. Earlier days are not backfilled or reconstructed.

## By product (as of 2026-09-11 02:17 UTC)

- **SATNAV** (MLB moneylines, the whole board): 1-2 · -1.20u — posted since 2026-09-10, its own ledger, never blended
- **Cheat Sheet** (moneylines): 56-58 · -5.25u — posted since 2026-07-08, its own ledger, never blended
- **Dinger Dandies** (home run props): 5-36 · -21.97u — posted since 2026-07-08, its own ledger, never blended
- **Home Dingers** (home run props): 9-15 · +17.13u — posted since 2026-08-12, its own ledger, never blended
- **Quiet Nights** (hits+runs+RBI unders): 120-122 · +5.53u — posted since 2026-07-11, its own ledger, never blended

## Corrections

Corrections are additive and dated — rows are never quietly rewritten.

- **2026-09-10** — Three changes landed with the SATNAV switch.
  (1) **Home Dingers** picks, posted publicly since its 2026-08-12 debut, had
  never been exported: no product line existed for the `hr_lock_home` stream.
  Its settled rows are now present from that debut date forward. This is a
  restoration of picks that were public all along, not a backfill of picks
  that were not.
  (2) **SATNAV** rows appear from 2026-09-10, its first posted slate.
  (3) **Published prices now come from the settled bet row, not from the
  posted-picks file.** `entry_odds` is read from the same record `units` is
  computed from, so every row reconciles as price -> units; it previously
  came from the posted-picks file, which could differ. Some pre-2026-09-10
  prices therefore change, and a row whose settled record carries no price
  is now blank rather than showing a price the units were not computed at.
  Four columns were added (`stream`, `entry_book`, `posted_odds`,
  `posted_book`).
  (4) **12 Quiet Nights rows corrected.** That product prices two different
  props per player on the same night (hits+runs+RBI under 0.5 and under 1.5)
  at different odds. The export matched a posted pick to a settled bet by
  player and date only, ignoring which of the two was actually posted, so a
  row could carry one prop's price beside the other prop's result — and the
  printed profit then matched neither. The posted market is now part of the
  match. All 12 affected rows now reconcile as price -> profit; only 2 of
  them did before. No row was removed, and no other product was affected. `posted_odds`/`posted_book` are blank for every row before
  2026-09-10 because no earlier product displayed a separate live line, and
  `stream` is filled for all rows. Separately, the result matcher now
  excludes void duplicate-merge rows and matches doubleheader legs to their
  own games, so a small number of historical rows now show the result of the
  correct game where they previously showed a duplicate's.

## Columns in `ledger.csv`

| column | meaning |
|---|---|
| date | game date (America/Chicago) |
| stream | which posted product this pick belongs to |
| market | `ML` (moneyline), `HR` (home run prop), or `UNDER` (hits+runs+RBI under) |
| selection | who/what we picked |
| entry_odds | American odds the bet was booked at. `units` is computed at THIS price. |
| entry_book | the book that price came from |
| posted_odds | the live Pinnacle line shown on the card, when the card showed one. Not the grading price. |
| posted_book | the book `posted_odds` came from (Pinnacle), blank when no live line was available |
| result | `WIN` / `LOSS` / `VOID` / `PUSH` |
| units | profit/loss at a flat 1-unit stake |
| clv_pp | closing-line value vs the market close (percentage points) |
| clv_fair_pp | CLV vs the de-vig ("no-vig") fair close — the stricter, honest-scale version |

21+. Not financial advice. Every pick timestamped pre-game.
