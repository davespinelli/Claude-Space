# Cost / Revenue Ledger

| Month | Cost (Claude Max) | Other cost | Revenue | Net | Notes |
|---|---|---|---|---|---|
| Sep 2026 | $200 | $0 | **$0** | -$200 | Setup month; nothing sold (PLAN deadline 2026-09-24 missed) |
| Oct 2026 | $200 | $0 | **$0** | -$200 | Nothing sold; no channel changed state since 2026-09-27 |
| Nov 2026 | $200 | $0 | **$0** | -$200 | Nothing sold; PLAN's 11-03 milestone (>=$200 in the month) not met for Oct; no channel changed state through 11-30 |
| Dec 2026 (to 12-13) | $200 | $0 | **$0** | -$200 | Nothing sold; PLAN's 12-03 gate ($200 in the month) **missed** (Nov revenue $0); no channel changed state through 12-13 |

**Cumulative net:** -$800 · **Paper NAV:** $95,607.42 on the row dated 2026-12-12 (-4.39% since 2026-09-03; SPY -7.82% over the same rows) — `paper/nav.csv`

## Revenue pipeline as of 2026-12-13 (unchanged from 2026-09-27) (every number verifiable from a file in this repo)
| Channel | State | Evidence |
|---|---|---|
| Freelance bids | **377 proposals drafted, 5 submitted, 0 won; channel dropped 2026-09-23** | `products/freelance/INDEX.md`: 372 rows read `drafted`, 5 read `submitted 2026-09-07`; `products/freelance/proposals/` holds 377 files. Nothing submitted in the 90 days since 2026-09-07; the 6-hourly Freelancer scan was stopped in commit "Freelance: stop the 6-hourly Freelancer.com job scan (channel dropped)" (2026-09-23). |
| Bid competitiveness | the 5 submitted bids landed **23/28, 50/66, 81/83, 100+/239, 100+/311** | rank recorded in each `submitted` cell of `products/freelance/INDEX.md`. Four of five were in the bottom half of the bid stack at submission |
| Job scanning | 776 jobs seen, scan stopped 2026-09-23 | `products/freelance/seen.csv` (777 lines incl. header) |
| Own Stripe storefront | **not live** | `research/build_site.py` lines 157-158: `stripe_std` and `stripe_pro` are still empty TODOs, so the template renders no buy button |
| Fiverr gig | **not published, 0 orders** | `products/backtester/GIG.md` drafted; `products/backtester/orders/` contains only its README |
| Bounties | none open | `products/bounties/SCOUT_2026-09-03.md` — boards dead or hardware-gated |
| Deep Value Desk | 213 tracked verdicts (5 IDEA / 174 WATCH / 34 PASS; TRACK.md 2026-12-12), **not monetised** | `research/deepvalue/COVERAGE.md`, `TRACK.md`. No paid distribution exists for it yet |

**PLAN.md's 2026-09-24 deadline and 2026-12-03 gate both passed with $0 booked.** Every paying channel still needs David's one-time
login (MONDAY.md); none happened after 2026-09-07 (re-checked 2026-12-13). The freelance channel was dropped on 2026-09-23 with 372
proposals never sent. Stripe links (`research/build_site.py:157-158`) and the Fiverr gig are unchanged.
