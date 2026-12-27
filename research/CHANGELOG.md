## 2026-09-23 — idea 2550 (lane C, run 72): DOES THE GROSS-MATCHED EWBH BLEND THAT KILLED THE CAPPED CANDIDATE ITSELF PASS 4b? **ANSWERED = NO. KILL OF THE BLEND AS A FUNDABLE BOOK — 0 OF 128 ROWS PASS 4b-PROTO AGAINST SPY AND 0 OF 128 AGAINST EWBH, BINDING ON `L_DD` IN 128 OF 128. CONFIRM THAT THE STANDING CAPPED CANDIDATE IS THE ONLY ARM ON THIS SHELF CARRYING A 4b-PROTO PASS (38 OF 128). NO NEW CANDIDATE, NO RULES CHANGE.**

- **THE HOLE THIS RUN CLOSED.** Three runs today used the same yardstick to kill the capped family:
  2516 (SPY -> EWBH removes every committed 4b pass), 2532 (the candidate loses to a GROSS-MATCHED
  EWBH BLEND of its own panel on CAGR 128 of 128) and 2528 (no attainable gross closes that gap).
  **Not one of them ever scored the BLEND as a BOOK** — it lived only in `base_*` / `x_*` columns
  and its own 4b verdict was never computed. This run puts it on the LEFT of the comparison.
- **THE ANSWER IS UNANIMOUS AND IT IS THE LEG NOBODY ASKED ABOUT.** BLEND_BH passes 4b-PROTO in
  **0 of 128** rows vs SPY; so do BLEND_RB (0), a constant IS-solved BLEND_CONST (0) and EWBH
  itself (0). **`L_DD` is the first binding leg in 128 of 128 BLEND_BH fail rows and `L_CAGR` in
  0.** 4b needs MaxDD >= 0.60 x SPY's -33.72% = **-20.23%**; BLEND_BH runs **-24.68% to -44.19%**,
  best slack **-0.0445**, median -0.1259 (U56) / -0.0884 (B136) — never within 4.4 pp of the bar.
  The 128-of-128 CAGR win 2532 published is real and is simply not enough: 4b is a conjunction.
- **WHAT THAT CHANGES IN THE RECORD.** "The capped family is a de-grossing product" stands as a
  description of the RULE but does NOT license "so hold the blend instead". At PROTOCOL's own bar
  the blend is not capital-worthy, and the candidate's 4b-under-SPY pass is restored to what it
  always was: the best of a bad shelf, not evidence of an edge. The instruction to the Sunday
  review is "nothing here is fundable yet", not "the family is finished and the comparand wins".
- **METHOD FINDING, PUBLISHED AND NOT SELECTED ON — THE RANKING INVERTS BETWEEN 4b's TWO BARS.**
  4b-PROTO (rule 4b verbatim, 0.60 DD / 0.70 CAGR constants written for SPY): CAND **38** /
  BLEND_BH 0 / BLEND_CONST 0 / BLEND_RB 0 / EWBH 0 of 128. 4b-STRICT (beat SPY outright, no
  SPY-calibrated constant): BLEND_BH **76** / BLEND_CONST **72** / EWBH **64** / BLEND_RB 33 /
  CAND **24** of 128. **Every 4b-PROTO pass in this record therefore rests on the 0.60 DD
  constant, not on beating SPY.** Which bar the review reads decides which book it prefers.
- **SECOND KILL — THE CANDIDATE'S GROSS PATH IS NOT THE BLEND'S ACTIVE INGREDIENT.** BLEND_CONST
  (`gbar x EWBH_drifted + (1-gbar) x SHY`, gbar SOLVED on warm-up..2016-12-31 only, causal under
  G10, zero extra tuned parameters) beats the path-following BLEND_BH on the rule-8 census —
  beats live v2 OOS **10/32 vs 8/32**, beats EWBH OOS **30/32 vs 25/32** — at **0.40-0.59x/yr
  turnover against BLEND_BH's 0.35-2.23x and the candidate's 3.00-4.91x**. Following the
  candidate's exposure timing is worth less than a constant slice at the same mean level.
- **RULE 8** ((cap, gross) fitted on warm-up..2016-12-31 ONLY by two pre-stated IS-only choosers,
  2017-2026 read ONCE; 128 picks = 2 panels x 2 cadences x 4 rungs x 2 choosers x 4 arms):
  **4b-OOS vs SPY CAND 20/32, BLEND_BH 0/32, BLEND_RB 0/32, BLEND_CONST 0/32; vs EWBH 0/32 on all
  four.** All 128 picks beat SPY's OOS Sharpe. Median OOS — CAND 12.16% / 1.1448 / -17.91%,
  BLEND_BH 19.05% / 1.1104 / -28.71%, BLEND_CONST 17.82% / 1.1180 / -28.42%, BLEND_RB 12.83% /
  1.0783 / -23.96%. Benchmarks read ONCE: SPY OOS 15.45% / 0.8831, EWBH OOS 30.35% / 1.1217 (U56)
  and 24.30% / 1.0855 (B136), live RULES v2 OOS 1.3085. The walk-forward reproduces the
  full-sample split exactly — no arm's verdict depends on seeing the second half.
- 1,280 published scorings (128 cells x 5 arms x 2 comparands) + 128 walk-forward picks,
  **20 of 20 gates**, incl. G1 the candidate runner IS `engine.backtest` (max|d| 0.000e+00),
  G3 reproducing the committed U56 CAP2 headline (11.6230% / 1.2687 / -14.8091% vs 11.62% /
  1.2687 / -14.81%), G4 no leverage (max realised gross 1.000000000000), G5 gross-matching
  (max|d| 3.174e-03), G8 EWBH trading exactly once at inception, G10 gbar IS-only and G11 exact
  cost linearity (0.000e+00).
- SURVIVORSHIP (rule 9): U56 / B136 are CURRENT constituents held from 2008. The blend arms hold
  the WHOLE survivor panel all the time and are therefore MORE contaminated than the candidate, so
  **this KILL is the conservative reading** — a blend pass would have been the flattered one.
  Every SPY-relative column is biased upward for every arm and is kept for protocol continuity.
- No change to RULES.md, PROTOCOL.md, scan.py, bot.py or baseline.py (rule 6). The live book is
  unchanged. No new KEEP candidate.

## 2026-09-23 — idea 2510 (lane B, run 71): DOES THE CAPPED CANDIDATE'S 4b PASS SURVIVE A ROLLING EVALUATION START? **ANSWERED = YES, IT SURVIVES — AND THE PREMISE BEHIND THE QUESTION IS FALSE. CONFIRM of the standing candidate's 4b-under-SPY pass on a new axis (14 of 16 cells give the IDENTICAL verdict at all five starts, 9 of 10 committed passes survive every one), plus a KILL of the CRASH-FED reading of 4b's level legs: the binding drawdown is COVID-2020, not 2008-09, so `L_DD` is EXACTLY start-invariant.**

  **WHAT WAS ASKED.** Every scored path in this record begins at row 260 of a 2008-start panel
  — mid-January 2009 — so the tail of the 2008-09 collapse and the whole 2009-10 rebound sit
  inside every full-sample number the candidate owns, and 4b's two LEVEL legs (`L_DD`, and
  `L_H1` through the first-half Sharpe) are fed by the one episode in which a 200d trend gate is
  most flattered. Ideas 1799 / 2022 EXCISED the crash window mid-sample and read the effect as
  "mostly a BAR shift"; excising is not the same as never having been there, because a truncated
  start also moves the compounding base, the half-sample SPLIT POINT and the benchmark's own
  drawdown. Dial 1: evaluation start S in {COMMITTED (row 260 = 2009-01-13), 2010-01-01,
  2011-01-01, 2012-01-01, 2013-01-01}. Dial 2: gross {0.75, 1.00}. Panels {U56, B136} x rungs
  {0, 10, 25, 50} bps x band 0.03 x cap 2% x cadence W x the SHY sweep are reported in full,
  never selected on. **80 book-rows, 768 decomposition cells, 120 rule-8 picks, 37 of 37 gates**
  — G4 reproduces idea 2322's committed CAP2 headline (11.62% / 1.2687 / -14.81%) at
  **2.95e-05**, G7 no-lookahead by tape truncation at **0.000e+00**, G3 the EWBH machinery
  reproducing `px['SPY'].pct_change()` at 2.22e-16, G5 no leverage (max row gross 1.000000000).
  The book's DECISION PATH is untouched by the dial (G2): the 200d MA and the band hysteresis
  are computed on the full tape exactly as the committed book computes them, and only the
  SCORING WINDOW moves — the honest construction, since an investor starting in 2012 still has
  the prior 200 closes.

- **THE HEADLINE — THE PASS IS START-ROBUST.** Under SPY (PROTOCOL 4b as written) 4b reads
  **10 / 10 / 10 / 9 / 11 of 16** at the five starts. **14 of the 16 (panel x gross x rung)
  cells give the IDENTICAL verdict at every start**, and both flippers sit at the 50 bps rung —
  U56 g1.00 @50bps passes at four starts and fails at 2012, U56 g0.75 @50bps fails at four and
  passes at 2013. **9 of the 10 committed-start passes survive all five starts.** The committed
  headline cell (U56 / g0.75 / 10 bps) reads **11.62% / 1.2687 / -14.81%** from 2009-01-13 and
  **12.50% / 1.3610 / -14.81%** from 2013-01-02 — the later start is BETTER, not worse.
- **THE PREMISE IS FALSIFIED BY DIRECT MEASUREMENT, NOT BY ARGUMENT.** The binding drawdown
  trough is **2020-03-12** for the book (U56 g0.75 -14.81%, U56 g1.00 -17.28%, B136 g1.00
  -22.38%), **2022-09-30** for B136 g0.75 (-17.10%), **2020-03-23** for SPY (-33.72%) and
  **2022-10-14** for EWBH(panel). **Not one binding episode is 2008-09.** So the book's MaxDD is
  EXACTLY invariant to the start (max spread across all cells **0.000000**) and the `L_DD` slack
  is constant at **+0.0542** at every start. The other suspect leg moves the WRONG way for the
  premise: the SPY `L_CAGR` slack IMPROVES monotonically **+0.0096 / +0.0114 / +0.0124 / +0.0147
  / +0.0193** as the 2009 rebound is dropped, because SPY's own CAGR falls faster than the
  book's. Dropping the crash window HELPS the candidate against SPY.
- **THE ONE LEG THAT MOVES IS `L_H1`, AND IT IS ABOUT HALF BAR AND HALF BOOK.** SPY `L_H1` slack
  runs **+0.3461 / +0.2669 / +0.2484 / +0.1994 / +0.2898** while `L_H2` runs the other way
  **+0.4104 / +0.4291 / +0.4666 / +0.5064 / +0.5144** (U56 g0.75 @10bps) — the half-sample SPLIT
  POINT moving is most of the story, and the two halves trade the move between them. Decomposing
  every leg move into d(book) and d(bar) over **768 cells**: median |bar| share **0.560 on
  `L_H1`**, 0.530 on `L_CAGR`, 0.199 on `L_H2` under SPY, and 1.000 on `L_DD` under EWBH (where
  only the benchmark moves at all). **Ideas 1799 / 2022's "mostly a BAR shift" is CONFIRMED ONLY
  WEAKLY — it is roughly 56/44, not a bar artefact.**
- **IDEA 2516's EWBH KILL IS START-INDEPENDENT.** 4b under EWBH(panel) is **0 of 16 at every one
  of the five starts — 0 of 80 rows.** The binding leg is `L_CAGR` in 14-16 of 16 rows at every
  start and it gets WORSE as the start rolls forward: the EWBH CAGR slack on U56 g0.75 @10bps
  runs **-0.0584 / -0.0455 / -0.0585 / -0.0671 / -0.0816**, because EWBH's own CAGR rises
  **24.95% -> 29.52%** as the window is cut back to the survivor-heavy part of the tape. **The
  survivorship premium is not diluted by a later start; it is concentrated by one.** Against
  EWRB (the TRADABLE equal-weight twin, rebalanced weekly at the same cost rung) 4b is
  **2 / 1 / 3 / 1 / 3 of 16** — small, non-monotone, and not a verdict anything should be built
  on. 4a against the live RULES v2 book is **0 of 16 at every start** (0 of 80).
- **RULE 8 (gross chosen on [S, 2016-12-31] ONLY by three pre-stated IS-only choosers, 2017-2026
  read ONCE; 120 picks).** The start barely moves the chooser: **23 of 24 (panel, rung, chooser)
  groups pick the SAME gross at all five starts**, the single flip being C_ISSHARPE at the 2013
  start. Pooled OOS: `C_PREREG` (gross 0.75, no choice at all) **11.92% / 1.1602 / -15.80%**,
  `C_ISSHARPE` 12.11% / 1.1602 / -15.80%, `C_ISCAGR` 14.01% / 1.1253 / -19.91%. **40 of 40 picks
  beat SPY's OOS Sharpe under every chooser** (SPY OOS 15.36% / 0.8784 / -33.72%); 29 of 40 beat
  EWBH's (OOS 27.53% / 1.0930), 30 of 40 beat EWRB's, and 20 of 40 beat the LIVE baseline's (OOS
  8.40% / 1.1585 / -12.18%). Full-sample 4b on the pick is 31 of 40 under SPY and **0 of 40**
  under EWBH. NOTE, REPORTED NOT HIDDEN: the OOS window does not depend on S, so `L_OOS` is
  start-invariant BY CONSTRUCTION for a given (gross, rung); what S can move is the IS chooser's
  PICK, and it almost never does.
- **WHAT IS NOT CLAIMED.** SURVIVORSHIP (rule 9): U56 / B136 are CURRENT constituents held from
  2008, so every CAGR leg here is contaminated — and this run MEASURES that the contamination
  grows with a later start rather than shrinking. The rolling start is an EVALUATION-WINDOW
  dial, not a re-warmed book: the signal history is the same tape at every start, which is
  stated as a convention (G2) and is the reason `L_OOS` cannot move. Nothing here rescues the
  candidate from 2516's EWBH reading or from 2535's vol-matched reading; it only removes one
  specific way the SPY-side pass could have been an artefact.
- **NO NEW CANDIDATE, NO RULES CHANGE.** The book priced here IS the committed candidate, so no
  new KEEP-candidate is filed and no memo is written. No change to RULES.md, PROTOCOL.md,
  scan.py, bot.py or baseline.py (rule 6). The live book is unchanged. Script:
  `research/backtests/2026-09-23_rolling-evaluation-start_B.py`. Five LEADERBOARD rows appended.

## 2026-09-23 — idea 2539 (lane C, run 69): IS THE 200d BAND's CROSS-SECTIONAL PICK WORTH ANYTHING, AGAINST A BREADTH-MATCHED RANDOM NULL AND AN ANTI-BAND COMPLEMENT? **ANSWERED = NO. KILL of the band gate read as a RETURN-PICKING rule on either panel; CONFIRM of its DRAWDOWN leg as genuinely SELECTION-driven rather than de-grossing; and a METHOD KILL of the re-draw placebo the record has been reading.**

  **WHAT WAS ASKED.** Idea 2506 proved the candidate is an EXPOSURE SCHEDULE (`G_t = min(g, cap x
  n_t)`); idea 2532 found it behind an all-names blend at its own gross path on CAGR in 128 of 128
  rows; idea 2520 (pushed hours earlier) found the gate's paired value SPLITS BY PANEL and closed
  with the ask in terms — "an exposure-matched re-run of it is the obvious next idea". Every
  placebo in the record is turnover-matched (2499), ticket-matched (2512) or gross-matched (1723,
  2532); **none is COUNT-matched**. This run builds that null. On every rebalance date the band
  admits n_t of N_t priced names at per-name weight `per_t = min(g/n_t, cap)`. `RAND_s` draws n_t
  names UNIFORMLY AT RANDOM from the same priced set at the IDENTICAL per_t; `RAND_STICKY_s` is its
  TURNOVER-MATCHED twin (keeps last week's names, trades only the count difference); `ANTI_ALL`
  holds the whole out-of-band complement at the band's own gross m_t; `ANTI_s` is its count-matched
  draw; `ALL` holds every priced name at m_t. Dial 1: gross {0.75, 1.00}. Dial 2: cap {0.020, INF}.
  Panels {U56, B136} x rungs {0, 10, 25, 50} bps x 51 arms = **1,632 book-rows, 408 priced arms,
  K = 16 md5 seeds per seeded arm. 20 of 20 gates**, incl. G3 the committed CAP2 U56 g0.75 @10bps
  headline at **2.95e-05**, G5 every one of 408 arms carrying the band's own risk gross on every
  scored rebalance date at **4.44e-16**, G6 exact breadth match (**max |dcount| 0**), G8
  no-lookahead by tape truncation at **0.000e+00**, and G9 idea 2506's equal-weight identity.

- **THE HEADLINE — THE PICK IS NOT WORTH ANYTHING RESOLVABLE.** Cost-free (0 bps), against the
  turnover-matched null, the committed candidate's edge is **+0.0492 Sharpe on U56 (z +1.42 against
  a 0.0372 seed floor) and -0.0104 on B136 (z +0.07)**; CAGR **+0.31 pp (z +0.98) and -0.99 pp
  (z -3.50)**. Headline cell (U56 / g0.75 / cap 2% / 0 bps): BAND **12.01% / 1.3079 / -14.77%**
  against the null's 11.70% / 1.2587 / -16.50% and ALL's 11.55% / 1.2489 / -16.96%. On B136 the
  band is BEHIND on CAGR at the 0th percentile of its own 16 draws. **No panel resolves a positive
  return edge at 2 SE, and the two panels disagree in sign.**
- **THE LEG THAT DOES SURVIVE, AND THE CONFOUND THAT IS GONE.** Because every arm carries the
  band's OWN risk-gross path day by day (G5), exposure is differenced out BY CONSTRUCTION — the
  thing idea 2520 had to caveat ("part of the shallower MaxDD is de-grossing"). What remains is
  **DRAWDOWN: the band is shallower than the turnover-matched null in 16 of 16 U56 cells and 16 of
  16 B136 cells, median +4.10 / +5.07 pp, z +3.34 / +4.72**, and -14.77% vs -16.50% (z +2.69) /
  -16.61% vs -20.29% (z +5.43) at the headline. **The 200d gate is a drawdown instrument whose
  selection genuinely helps — it picks names that fall less exactly when it is already de-grossed —
  and it is not a return-picking rule.** OOS Sharpe is the one return statistic ahead in 8 of 8
  panel-cells (+0.0716 U56 / +0.0008 B136 medians), and on B136 that is indistinguishable from zero.
- **METHOD FINDING: A NULL THAT RE-DRAWS EVERY PERIOD IS A COST ARTEFACT.** The naive null trades
  **18.84x/yr (U56) and 23.13x/yr (B136) against the band's 3.51x / 4.68x**, so its verdict is a
  function of the cost rung and nothing else: BAND-minus-RAND median Sharpe runs **+0.0766 /
  +0.2405 / +0.4862 / +0.8919 at 0 / 10 / 25 / 50 bps (U56)** and **-0.0016 / +0.1526 / +0.3807 /
  +0.7629 (B136)**. At the protocol's own 10 bps rung, **68% (U56) and 101% (B136) of the apparent
  edge is the null paying the band's cost bill five times over.** The turnover-matched twin moves
  the other way (+0.0668 -> +0.0372 / -0.0065 -> -0.0512), the correct sign for a cheaper
  comparand. Any placebo in the record that re-draws each period without turnover-matching
  over-credits the rule by that amount.
- **THE ANTI-BAND COMPLEMENT, PRICED AS A REAL BOOK.** U56 **8.10% / 0.7364 / -26.39%** at 0 bps
  against the band's 12.01% / 1.3079 / -14.77% — the admission decision is worth +0.57 Sharpe
  against its own complement. B136 **13.59% / 1.0456 / -25.00%**: the complement EARNS MORE CAGR
  than the band (+1.24 pp) and loses only on risk. **4a 0 of 32 and 4b 0 of 32 under both
  benchmarks**, so it is not a candidate. It also explains the small BAND-minus-RAND gap: with mean
  breadth **38.5 of 56 (U56) and 93.2 of 136 (B136)** a random draw at the band's own breadth is
  already ~69% in-band, so the null embeds most of the gate.
- **BOTH KEEP PATHS OVER ALL 1,632 ROWS: 4a 0, 4b under EWBH(panel) 0, 4b under SPY 163.** By arm
  the SPY count is BAND 16, RAND_STICKY 97, RAND 43, ALL 7, ANTI_ALL 0, ANTI 0 — **a random
  turnover-matched draw carries SIX TIMES the band's raw 4b-under-SPY count**, which is the same
  finding read through the protocol's own bar. First-binding leg under EWBH is `L_CAGR` 1402 /
  `L_DD` 228 / `L_H1` 2; under SPY it is `L_DD` 802 / `L_CAGR` 667.
- **RULE 8 (arm, gross fitted on warm-up..2016-12-31 ONLY, 2017-2026 read ONCE; 32 picks, 2
  pre-stated IS-only choosers x 2 panels x 2 caps x 4 rungs).** The IS chooser is **a coin flip
  between the gate and no gate: ALL 17, BAND 15** (gross 0.75 in 29 of 32). **32 of 32 picks beat
  SPY's OOS Sharpe, 27 of 32 beat EWBH(panel)'s, 19 of 32 beat the LIVE baseline's, and 0 of 32
  carry a full-sample 4b under EWBH** (15 of 32 under SPY). OOS means: U56 pick **13.72% / 1.2434 /
  -18.44%** vs baseline 9.29% / 1.2563 / -12.08%, SPY 15.45% / 0.8831 / -33.72%, EWBH 30.13% /
  1.1205; B136 pick **13.11% / 1.0965 / -21.48%** vs baseline 7.59% / 1.0682 / -12.27%, SPY 15.26%
  / 0.8737, EWBH 24.21% / 1.0853. The zero-fitted `C_PREREG` reads OOS **12.77% / 1.3318 / -14.81%**
  (U56) and **11.65% / 1.0936 / -17.10%** (B136) — a BETTER OOS Sharpe than the mean fitted pick on
  both panels, so the arm must stay pre-registered.
- **WHAT IS NOT CLAIMED.** SURVIVORSHIP (rule 9): U56 / B136 are CURRENT constituents held from
  2008, so every CAGR leg here is contaminated — but the band-vs-null contrast is same-tape,
  same-names-pool, same-days, same-count, same-gross and same-turnover, and is first-order immune.
  The null draws from the SAME priced set the band draws from, which under the committed convention
  includes the SPY and SHY columns; the SHY sweep is applied identically to every arm. K = 16 is
  reported, never selected on, and every z is quoted against its own seed dispersion rather than a
  t-table. This run re-prices ITS OWN 1,632 rows, not the record's markdown.
- **NO NEW CANDIDATE, NO RULES CHANGE.** No change to RULES.md, PROTOCOL.md, scan.py, bot.py or
  baseline.py (rule 6). The live book is unchanged. Script:
  `research/backtests/2026-09-23_band-cross-sectional-null_C.py`. Five LEADERBOARD rows appended.

## 2026-09-23 — idea 2516 (lane C, run 66): IS 4b's SPY COMPARAND THE RIGHT BENCHMARK FOR A SURVIVORSHIP-SELECTED PANEL? **ANSWERED = NO. KILL OF THE SPY COMPARAND'S SUFFICIENCY, AND WITH IT OF EVERY 4b PASS IN THE STANDING CANDIDATE FAMILY: 21 OF 48 ROWS PASS 4b AGAINST SPY AND 0 OF 48 AGAINST AN EQUAL-WEIGHT BUY-AND-HOLD OF THE BOOK'S OWN PANEL. 0 OF 21 SURVIVE.**

  **WHAT WAS ASKED.** PROTOCOL rule 4b scores every book against SPY, a cap-weighted index of the
  POINT-IN-TIME market. The book picks from U56 / B136 — lists of CURRENT constituents held back to
  2008 (rule 9; idea 2435). The two comparands differ in TWO things at once, the RULE and the PANEL.
  The like-for-like comparand is **EWBH(panel)**: equal-weight buy-and-hold of the book's own
  investable set, identical names, identical tape, identical days, identical survivorship draw.
  Dial 1: benchmark in {SPY, EWBH, EWBH_NOSWEEP, EWRB, EWBH_MEGA20}. Dial 2: gross {0.75, 1.00}.
  Books {CAP2, CAND, live RULES v2} x panels {U56, B136} x rungs {0,10,25,50} = 48 book-rows, each
  re-scored under all five benchmarks = **240 published scorings**. **17 of 17 gates**, incl. G5 the
  committed CAP2 U56 headline at **2.95e-05**, G3 the EWBH machinery reproducing
  `px['SPY'].pct_change()` on a one-name panel at **2.22e-16**, and G1 the SHY sweep priced on every
  scored row of both panels.

- **THE HEADLINE.** 4b is **21 of 48 under SPY, 0 of 48 under EWBH** — 0 survive, 0 newly gained.
  The standing candidate (CAP2 / U56 / g0.75 / 10 bps, 11.62% / 1.2687 / -14.81%) clears every SPY
  leg with `L_CAGR` slack **+0.0096** and fails EWBH's at **-0.0584**. Its pass had about one point
  of CAGR headroom over a benchmark its own panel beats by **9.72 pp/yr**.
- **WHICH LEG BINDS, AND THE ONE THAT SURVIVES.** Under SPY the first-binding leg over 27 failures
  is `L_CAGR` 14 / `L_DD` 11 / `L_H2` 2. Under EWBH over 48 failures it is `L_CAGR` **27** / `L_H1`
  10 / `L_H2` 7 / `L_OOS` 3 / `L_DD` **1**, and `L_DD` leg failures FALL 12 -> 8 because EWBH's own
  drawdown is deeper (-43.86% vs SPY's -33.72% on U56). **The candidate's defensive drawdown is
  real and is NOT what the substitution takes away; its RETURN margin is.**
- **THE BENCHMARK GAP ITSELF.** SPY - EWBH = **-9.72 pp CAGR / -0.2018 Sharpe / +10.14 pp MaxDD**
  (U56) and **-7.06 pp / -0.2077 / -0.93 pp** (B136). The 4b CAGR floor moves **10.66% -> 17.47%**
  (U56) and 10.59% -> 15.53% (B136); the DD cap LOOSENS -20.23% -> -26.32% (U56).
- **THE SURVIVORSHIP PREMIUM, MEASURED RATHER THAN CAVEATED.** EWBH of the **20 CURRENT megacaps
  alone** returns **32.27% / 1.1839 / -48.41%** against SPY's 15.23% / 0.8897 / -33.72%: **+17.04 pp
  of CAGR, on BOTH panels.** That is the size of the thing rule 4b currently credits to the rule.
- **THE MILDEST FAIR SUBSTITUTE STILL KILLS IT.** EWRB (equal-weight, WEEKLY-rebalanced, charged at
  the SAME cost rung — 1.09x/yr turnover, the tradable twin of EWBH) leaves **4 of 21** passes
  standing; the headline cell's `L_CAGR` slack is **-0.0077**, still negative. EWBH_NOSWEEP (drop
  SHY from the benchmark) is indistinguishable from EWBH (-9.86 pp vs -9.72 pp).
- **RULE 8 ISOLATES THE CAUSE.** 16 picks (2 IS-only choosers x 2 panels x 4 rungs; CAP2 11 / CAND
  4 / LIVEV2 1, gross 0.75 in 15 of 16). The chooser never sees a benchmark, so the PICK is
  identical under all five and only the VERDICT moves: **16 of 16 beat SPY's OOS Sharpe, 11 of 16
  beat EWBH's, 7 of 16 beat EWBH_MEGA20's**; OOS-window 4b **14 of 16 -> 0 of 16**. 5 of 16 beat the
  live book's OOS Sharpe.
- **PATH 4a: 0 of 48 GENUINE.** The 2 nominal passes are the live book itself priced at a cheaper
  rung than its own 10 bps comparand, which is not a pass, and the run says so rather than counting
  them.
- **WHAT IS NOT CLAIMED.** EWBH is NOT investable — it is the 2026 survivor list bought in 2009, so
  it is a DIAGNOSTIC CEILING, not a replacement instrument. The exposure asymmetry is UNCHANGED by
  the substitution (CAP2's mean risk gross **0.6564** on U56, 0.7281 on B136, against 1.00 for every
  benchmark here), so the PANEL is the only thing that moves. The census covers this run's 48 rows,
  which are the candidate family itself; the record's other committed 4b passes live in other
  scripts' books and are not re-priced here.
- **PROPOSED PROTOCOL WORDING FOR SUNDAY** (memo `2026-09-23_ewbh-panel-benchmark-for-4b_C.memo.md`,
  point 9): a 4b claim must be reported against SPY **and** EWBH(panel), and where they disagree the
  EWBH verdict is the one quoted. **If adopted, the record has no 4b KEEP-candidate today.**
- No change to RULES.md, PROTOCOL.md, scan.py, bot.py or baseline.py (rule 6). The live book is
  unchanged.
## 2026-09-23 — idea 2520 (lane B, run 65): DOES THE CANDIDATE'S 4b PASS SURVIVE A NAME-RESAMPLE OF ITS OWN PANEL? **ANSWERED = YES, ONCE THE CAP'S BREADTH LINKAGE IS MATCHED. CONFIRM that the standing 4b KEEP-candidate is a property of the RULE and not of its 56 tickers. KILL of the reading that the 200d band gate is a NAME-SELECTION edge — on the broad panel the same-names contrast is NEGATIVE at every breadth. NO NEW CANDIDATE, NO RULES CHANGE.**

  **WHAT WAS ASKED.** Every robustness test in this record resamples TIME — circular- and
  moving-block bootstraps (ideas 1785 / 2022 / 2042 / 2060) — and NOT ONE resamples NAMES, yet
  the panel is the record's own stated contaminant (rule 9; idea 2435 verbatim: "U56 / B136 are
  CURRENT constituents held from 2008; `L_CAGR` is the contaminated leg"). The standing
  candidate (idea 2322's CAP2) has therefore been scored on exactly ONE draw of 56 tickers.
  Idea 2332's leave-one-out census is the f -> 1 limit of this question and found the pass
  survives 56 of 56 single deletions; nothing had ever removed a QUARTER of the panel.
  Dial 1: f, the name-keep fraction, in {0.25, 0.50, 0.75, 1.00}, 30 md5-seeded draws without
  replacement per rung (SHY never drawn — it is the sweep; the SPY price COLUMN never removed,
  so every draw is scored on identical days against an identical benchmark). Dial 2: gross
  {0.75, 1.00}. 5,824 rows, **8 of 8 gates**, incl. G1 the f=1.00 replica reproducing the
  committed U56/g0.75/10bps Sharpe at **1.2688 vs 1.2687**, G6 no-lookahead by tape truncation
  at **0.000e+00**, and G8 idea 2506's identity (max-minus-min held risk weight **0.000e+00**).

- **THE CONFOUND THE RUN FOUND IN ITS OWN SMOKE TEST AND CONTROLLED FOR RATHER THAN HID.** Idea
  2506 proved target risk gross is exactly `min(g, 0.02 x N_in)`, so SHRINKING THE PANEL
  DE-GROSSES THE BOOK BY ARITHMETIC: 14 names can never carry more than 0.28 of NAV whatever
  the tickers are. Every cell is therefore priced under TWO cap conventions, both reported in
  full and NEITHER selected on: **ABS** (cap = 2%, RULES v2 clause 3 verbatim) and **SCALED**
  (cap = 2%/f, so the kink moves to f x 37.5 names and only the NAMES differ). At f = 1.00 they
  are identical by construction.
- **UNDER THE COMMITTED CLAUSE VERBATIM THE PASS COLLAPSES, AND IT IS ARITHMETIC.** U56 /
  g0.75 / 10 bps 4b pass rate **0% / 0% / 10% / 100%** at f = 0.25 / 0.50 / 0.75 / 1.00. The
  binding leg is **`L_CAGR` ALONE — `L_H1`, `L_H2`, `L_OOS` and `L_DD` pass 100% of draws at
  every f** — while median realised risk gross runs **0.188 / 0.381 / 0.559 / 0.667** in
  lockstep. The ABS sub-panel is a cash fund (median 4.30% CAGR, Sharpe 1.3853, MaxDD -6.95%,
  1.15x turnover at f=0.25), not a worse stock picker. **A raw f-ladder would have measured
  that arithmetic and called it name luck.**
- **WITH THE CAP BREADTH-MATCHED THE PASS SURVIVES — THIS IS THE ANSWER.** g0.75 / 10 bps 4b
  pass rate **U56 70% / 77% / 93% / 100%** and **B136 63% / 90% / 97% / 100%**, degrading
  smoothly with breadth exactly as diversification noise predicts. The committed 56 names sit
  at the **87th / 77th / 63rd percentile** of their own quarter / half / three-quarter
  sub-panels (OOS **93 / 70 / 60**) — better than the typical sub-panel, well inside its
  distribution, **not an outlier**. Median sub-panel OOS: U56 12.68% / 1.2196 (f=0.25) ->
  12.97% / 1.3284 (f=0.75) against the committed 12.95% / 1.3330; B136 11.23% / 1.0342 ->
  11.79% / 1.0939 against 11.73% / 1.0907. Worst of 30 quarter-panel draws still reads Sharpe
  0.9761 (U56) / 0.8803 (B136), i.e. above SPY's 0.8897 / 0.8844 on one panel and at it on the
  other.
- **THE FINDING THE RUN DID NOT GO LOOKING FOR, AND THE ONE THAT MATTERS FOR CAPITAL.** Beside
  every draw the SAME names were priced with NO band gate at the same gross, cap, sweep and
  cadence (EWALL), so the draw cancels exactly. **The gate's value SPLITS BY PANEL and is
  NEGATIVE on the broad one.** U56 median dSharpe **+0.1010, positive in 348 of 364**,
  dOOS_Sharpe **+0.1667 in 360 of 364**. B136 median dSharpe **-0.0252, positive in only 82 of
  364**, dOOS_Sharpe **-0.0238 in 116 of 364** — and the sign holds at EVERY f **including
  f = 1.00, the committed B136 book itself (-0.0247 / -0.0283)**. What the gate buys on both
  panels is drawdown paid for in return: MaxDD shallower in **726 of 728** (median +9.2 pp),
  CAGR lower in **727 of 728** (median -3.4 pp).
- **AND THE CAVEAT ON THAT CONTRAST IS STATED, NOT BURIED.** It is NOT exposure-matched: BAND
  runs a mean risk gross **15.6 pp (U56) / 2.6-6.5 pp (B136)** BELOW EWALL, so part of the
  shallower MaxDD is de-grossing into the SHY sleeve rather than selection. That does NOT
  explain the sign split: the within-panel rank correlation of dSharpe with the exposure gap is
  **+0.07 (U56) and -0.27 (B136)**, and the within-cell median across draws is **-0.16 over 24
  cells** — far too weak to carry a +0.13 gap in medians. The pooled -0.57 is a between-panel
  artefact. **The split is a PANEL fact, and an exposure-matched re-run of it is the obvious
  next idea.** (Idea 1723 measured the band's per-name SELECTION at +0.0757 U56 / +0.0049 B136
  of OOS Sharpe against a GROSS-MATCHED no-gate control; same sign ordering, and this run's
  B136 number is more negative precisely because its control is not gross-matched.)
- **RULE 8 (f, gross fitted on warm-up..2016-12-31 ONLY, 2017-2026 read ONCE; 2,400 picks, 5
  pre-stated choosers x 4 rungs x 2 cap conventions x 2 panels).** **2,366 of 2,400 picks beat
  SPY's OOS Sharpe**; 1,501 carry a full-sample 4b; 1,303 land on a SUB-PANEL in sample. Under
  the breadth-matched cap the fitting is a pure loss: mean OOS Sharpe **1.2534 vs the
  pre-registered full panel's 1.2906 (-0.0371)** on U56 and **1.0328 vs 1.0391 (-0.0063)** on
  B136, with mean OOS MaxDD 0.30 / 0.70 pp WORSE. Under the ABSOLUTE cap the fitted picks
  appear to win (+0.0736 on U56) but win by choosing f = 0.25 in 18 of 30 — by de-grossing into
  a cash fund: mean OOS MaxDD -10.65% vs -15.03%, and only **4 of 30 carry a full-sample 4b**
  because the CAGR floor fails. `C_PREREG` (f = 1.00, zero-fitted) carries a full-sample 4b in
  **30 of 30 on both panels**. **The panel must stay PRE-REGISTERED, never chosen.**
- **BOTH KEEP PATHS OVER ALL 2,912 BAND ROWS: 4b 965, 4a 346.** Leg strings 11110 x1105,
  11111 x965, 11101 x390, 10110 x92, 10101 x83, 10001 x68, 01110 x53, 10010 x44. Leg fails
  L_CAGR 1372, L_DD 612, L_H2 378, L_OOS 170, L_H1 106. 4b by convention: ABS 246 of 1456,
  SCALED 719 of 1456; 4a is ABS 346 of 1456 and **SCALED 0 of 1456** — every 4a pass in this
  study is a de-grossed ABS sub-panel, which is the same trade the record has refused eleven
  times.
- **SPY-IN-DRAW SPLIT (sign stated before compute, idea 2435's prediction CONFIRMED).** Drawing
  SPY into the investable set is a small DRAG on both panels: U56 median Sharpe 1.2437 with vs
  1.2615 without (**-0.0178**), B136 1.0871 vs 1.1044 (**-0.0174**).
- SURVIVORSHIP (rule 9): U56 / B136 are CURRENT constituents held from 2008. The pass-rate
  curve inherits that bias in full — a random sub-panel of survivors is still a panel of
  survivors, and this run does NOT and cannot remove it. **The BAND-minus-EWALL contrast is the
  one number here that is first-order immune**, being same-names, same-days, same-gross-schedule.
- **CROSS-REFERENCE, ADDED ON MERGE (same day, lane C run 66, idea 2516 — the idea THIS RUN
  FILED alongside 2520).** 2516 finds 4b's SPY comparand insufficient: 21 of 48 candidate-family
  rows pass 4b against SPY and **0 of 48 against an equal-weight buy-and-hold of the book's own
  panel**. That does NOT overturn anything here and is not overturned by it — the two answer
  different questions. This run holds PROTOCOL rule 4b's benchmark FIXED and varies the NAMES,
  so what it establishes is that the pass, AS PROTOCOL DEFINES IT, is rule-driven rather than a
  56-ticker draw. If 2516's substitution is ever adopted, every pass-rate number above is
  re-based and this run would have to be re-scored against EWBH. **Read together, the two say:
  the candidate's 4b is robust to WHICH NAMES it holds and fragile to WHICH BENCHMARK it is
  scored against.**
- No change to RULES.md, PROTOCOL.md, scan.py, bot.py or baseline.py (rule 6). The live book is
  unchanged. Result memo: `research/backtests/2026-09-23_name-resample-of-the-candidate-panel_B.memo.md`.

## 2026-09-23 — idea 2499 (lane B, run 62): SHOULD THE CANDIDATE REBALANCE ON A CALENDAR OR ON A NAME-SET CHANGE? **ANSWERED = ON THE CALENDAR. KILL OF THE EVENT-DRIVEN CADENCE AS A TURNOVER DEVICE — A FREQUENCY-MATCHED RANDOM CADENCE SAVES MORE, AT THE SAME RETURNS, AT THE SAME TRADE COUNT.**

  **WHAT WAS ASKED.** The committed book trades every week whether or not the eligible set moved.
  Every cadence device the record has priced acts on the CALENDAR (2408's rota, 2351's minimum hold,
  2328's drift band); nothing had ever conditioned the DECISION TO TRADE AT ALL on the EVENT the book
  exists to track. Dial 1: m in {0,1,2,3,5,8}, trade iff the admitted set moved by >= m names since
  the last ACTING rebalance, with the weekly schedule as a HARD CEILING (the device can only skip).
  Dial 2: gross {0.75, 1.00}. Panels {U56, B136}, rungs {0,10,25,50} bps, cap 2%, band 0.03 and the
  SHY sweep reported in full, never selected on. 96 rows, 24 books, plus 160 frequency-matched
  placebo books (8 md5 seeds each). **25 of 25 gates**, incl. G1 the m=0 replica reproducing
  `engine.backtest` at **1.39e-17**, G2 the committed CAP2 U56 headline at **3.95e-05**, G2b/G2c the
  committed **3.51x / 4.68x** turnovers, G11 the live RULES v2 comparand on both panels, and G7
  no-lookahead at **0.000e+00**.

- **THE DEVICE WORKS, AND IS FREE.** It is exposure-neutral — max |mean risk gross change| over all
  20 m>0 books is **1.74%** — and the pooled exchange rate is **+0.0081 pp of CAGR per 1% of turnover
  saved** (mean +0.0096, IQR +0.0014..+0.0177), inside idea 2463's exposure-neutral class
  (+0.005..+0.085) and nowhere near the de-grosser class (-0.195..-0.064). The rate RISES with the
  bill: -0.0007 / +0.0046 / +0.0117 / **+0.0229** at 0 / 10 / 25 / 50 bps. Staleness is small: mean
  held risk weight sitting OUT of band 1.1% (m=0) -> 4.5% (m=8); mean gap between acting rebalances
  4.8 -> 35.5 trading days.
- **AND IT IS STILL THE WRONG DEVICE, WHICH ONLY THE PLACEBO COULD SHOW.** For every (panel, gross,
  m) a cadence acting at a RANDOM subset of the scheduled weekly rebalances of the same size (8
  seeds; matched **+1** act in every cell, so the comparison runs AGAINST the event rule) saves
  **MORE** turnover: pooled median excess cut **-10.1%** — U56 g0.75 m=8 reads event **35.7%** vs
  placebo **51.4%** — at the same CAGR (median excess **-0.04 pp**). The event condition's only edge
  is risk-adjusted: median excess Sharpe **+0.0196**, positive in 20 of 20 cells but above the
  **0.0321** seed noise floor in only **4 of 20**.
- **THE MECHANISM, MEASURED NOT ASSERTED (G15).** Mean turnover per ACTING rebalance runs **1.026x
  to 1.332x** the frequency-matched placebo's in **20 of 20** cells, rising monotonically with m
  (U56 g0.75: 1.082 / 1.134 / 1.183 / 1.242 / **1.332**). Refusing to skip a week in which the set
  moved IS refusing to skip the week whose trade is largest. **Any cadence rule that conditions on
  "the set moved" spends its trading budget on the most expensive weeks** — the record should stop
  looking for turnover here.
- **THE EVENT CENSUS.** U56: 978 scheduled weekly rebalances, set change mean 1.70 names, median 1,
  p90 4, max 20, and **31.9% of weeks move ZERO names** — the upper bound on a free saving. B136:
  mean 4.82, median 3, max 51, only **10.2%** zero, which is why B136 never gets past a 15.7% cut.
- **BOTH KEEP PATHS OVER ALL 96 ROWS: 4b 61, 4a 0.** Leg strings 11111 x61, 11101 x18, 11110 x6,
  10101 x6, 10110 x5; L_DD fails 24, L_H2 11, L_CAGR 11, **L_H1 and L_OOS fail 0 of 96**. 4a fails on
  the MaxDD leg at every cell; the live book's -12.05% remains unreachable by this family.
- **SEVEN ROWS CLEAR IDEA 2431's -31.0% ADOPTION BAR AT dCAGR >= 0, ALL ON U56 AT m=8, AND ALL SEVEN
  KEEP 4b.** U56 / g0.75 / 10 bps reads **11.78% / 1.2632 / -15.32%**, halves 1.2646/1.2680, OOS
  **13.12% / 1.3428** at **2.26x** (-35.7%) against the incumbent CAP2's 11.62% / 1.2687 / -14.81%,
  halves 1.3028/1.2457, OOS 12.77% / 1.3318 at 3.51x; it holds 4b at all four rungs where the
  incumbent loses it at 50 bps. **FILED NOT ADOPTED** (memo) for the three reasons above and below.
- **RULE 8 (m, gross fitted on warm-up..2016-12-31 ONLY, 2017-2026 read ONCE; 80 picks, 5 pre-stated
  choosers).** **80 of 80 picks beat SPY's OOS Sharpe**; C_JOINT beats the incumbent's OOS Sharpe in
  14 of 16 and carries a full-sample 4b in 14 of 16. But the bar-clearing rung is not what a chooser
  buys: C_ISSHARPE picks m=8 in **9 of 16** (U56 only **3 of 8**), C_ISCALMAR in 4 of 16, and
  C_ISADOPT — the chooser that fits 2431's bar in sample — picks the incumbent **m=0 in 13 of 16**,
  the in-sample adoption pool being empty in those 13. The pre-registered zero-fitted point m=1 buys
  a **4.7% (U56) / 0.7% (B136)** cut: real, free, and an order of magnitude short of the bar. The
  dCAGR path along the ladder is non-monotone (+0.04 / +0.07 / -0.03 / -0.10 / +0.15 pp), a wobble
  the size of the placebo's 0.33% seed sd, so the sign at any single rung is not resolvable.
- OOS benchmarks read ONCE: U56 SPY **15.45% / 0.8831 / -33.72%**, live RULES v2 **9.51% / 1.2839 /
  -12.05%**; B136 SPY 15.26% / 0.8737, live 7.85% / 1.1017.
- SURVIVORSHIP (rule 9): U56 / B136 are CURRENT constituents held from 2008; `L_CAGR` is the
  contaminated leg. The cut, the dCAGR and the event-minus-placebo excess are same-tape, same-days,
  same-names contrasts and first-order immune.
- No change to RULES.md, PROTOCOL.md, scan.py, bot.py or baseline.py (rule 6). The live book is
  unchanged.
## 2026-09-23 — idea 2506 (lane C, run 63): IS THE CANDIDATE'S 2% NAME CAP A CONCENTRATION CONTROL, OR A DISGUISED BREADTH-LINKED GROSS SCHEDULE? **ANSWERED = IT IS A GROSS SCHEDULE, AND THE POINT IS PROVED AS AN IDENTITY RATHER THAN CLAIMED. THE SHAPE LADDER TURNS OUT TO SPAN THE RECORD'S OWN TWO HEADLINE BOOKS: alpha = 0 IS CAND AND alpha = 1 IS THE LIVE RULES v2 BOOK. CONFIRM of CAP2 on 4b (0 of 168 arms dominate it; it carries the most 4b of any shape). KILL of the smooth generalisation — every gain it books is re-grossing. NO NEW CANDIDATE, NO RULES CHANGE.**

  **WHAT WAS ASKED.** The standing KEEP-4b candidate (idea 2322's CAP2) sizes every held name at
  `min(g / N_in, 0.02)`. Twelve runs have swept the cap LEVEL; none has asked what SHAPE the cap
  is. If `min(g/N_in, c)` is the same number for every held name it cannot de-concentrate an
  already-equal-weight book, and the clause is doing something other than what its name says.

- **THE IDENTITY, ASSERTED AS A GATE (G7 / G10 / G11), NOT ARGUED.** Max-minus-min held weight is
  **0.000e+00 on all 48 realised paths** — no arm in this study, capped or not, concentrates
  anything. Target risk gross IS **`min(g, c x N_in)`** to **2.9e-15** (float summation precision
  over up to 136 columns): constant GROSS above `N_in = g/c` names, constant WEIGHT-PER-NAME
  (`= c`) below it, with |w - c| over binding rows **0.000e+00**. **The 2% cap is a breadth-linked
  de-grosser, not a per-name risk limit.**
- **THE STRUCTURAL FINDING THE RUN DID NOT EXPECT (G14).** Written as `G_t = g x p_t^alpha` with
  `p_t = N_in/N_priced`, **alpha = 0 IS CAND** (max|d| **0.000e+00**, G8) and **alpha = 1 IS
  `baseline.rules_v2_weights` — THE LIVE BOOK — at every panel and gross (max|d| 3.47e-18)**. The
  candidate's cap is therefore a **KINKED INTERPOLATION BETWEEN THE LIVE BOOK AND THE UNCAPPED
  CANDIDATE**, a relation between the record's two headline books that had never been written
  down. It also means the A1.00 arm differs from the 4a baseline by the SHY sweep ALONE, which the
  run then measures rather than assumes: **+0.50 pp CAGR / +0.0667 Sharpe / +0.57 pp MaxDD on U56
  and +0.52 / +0.0697 / +0.59 on B136** — an independent reproduction of idea 2227's +0.50 pp.
- **THE ONE DEFECT FOUND, AND IT IS IN THE WORDING, NOT THE BEHAVIOUR.** The kink sits at a fixed
  NAME COUNT `g/c`, not a fixed breadth, so the IDENTICAL "2% cap at gross 0.75" binds **29.7% of
  U56 days and 5.2% of B136 days**; at gross 1.00 on U56 it binds **93.8%** of days, at which
  point the book is the live book's own schedule wearing a gross-1.00 label. Exact proposed
  replacement wording is in the result memo for whoever takes CAP2 to a Sunday review; **RULES.md,
  PROTOCOL.md, scan.py, bot.py and baseline.py are untouched (rule 6).**
- **WHAT THE GENERALISATION BOUGHT: NOTHING THAT WAS NOT EXPOSURE.** **0 of 168** arms dominate the
  committed CAP2 cell on all five of (CAGR, Sharpe, MaxDD, OOS Sharpe, turnover). Of the 96 smooth
  arms, **all 64 with dSharpe > 0, all 74 with dOOS_Sharpe > 0 and all 84 with dTurn < 0 carry
  dGross < 0** (median -0.119 / -0.137 / -0.135); rank corr(dCAGR, dGross) = **+0.982**. On the
  **40 gross-neutral arms** (|dGross| <= 0.02) the median dSharpe is **-0.0109** and only 12 of 40
  improve. Thirteenth instance of idea 2477's reading.
- **BOTH KEEP PATHS OVER ALL 192 ROWS: 4b 43, 4a 41, JOINT 4a AND 4b 0.** By shape (24 rows each)
  4b runs **CAP0.020 10**, A0.50 8, CAP0.030 6, CAND 6, A0.25 5, A1.00 5, CAP0.015 3, A2.00 0 —
  **the committed kink carries the most 4b of any shape on the ladder**, which is the CONFIRM.
  Cross-panel (same cell on U56 AND B136): 4b **16 of 96**, including CAP0.020 / g0.75 at 0, 10 and
  25 bps.
- **THE FIRST 4a PASSES IN THE CAPPED FAMILY'S RECORD, AND THEY ARE PURE DE-GROSSING.** 4a is 41 of
  192 (15 of 96 cross-panel) against 0 of N in every prior capped-family run; the difference is
  that this study prices gross 0.50. **33 of the 41 sit at gross 0.50, their mean CAGR is 7.57% =
  49.8% of SPY's, and `L_CAGR` fails on 0 of 41** — every 4a pass here is exactly the low-return
  book PROTOCOL 4b was added to reject, and no row passes both paths. 4a's binding leg elsewhere is
  MaxDD (127 of 151 failures).
- **RULE 8, AND THE CHOOSER'S DEFECTION.** Two dials (shape, gross) fitted on warm-up..2016-12-31
  ONLY, 2017-2026 read ONCE, 16 picks across 2 pre-stated IS-only choosers. **16 of 16 beat SPY's
  OOS Sharpe, 12 of 16 beat the LIVE book's, 12 of 16 carry a full-sample 4a, 0 of 16 carry a
  full-sample 4b.** **All 16 picks land on gross 0.50** — given a shape dial the IS chooser defects
  to the lowest gross on the ladder and so selects a 4a book every time. Shape is near-indifferent
  (KINK 7 / SMOOTH 9), exactly as pre-stated before compute. Benchmarks read ONCE: U56 SPY OOS
  15.45% / 0.8831 / -33.72% and live RULES v2 OOS 9.51% / 1.2839 / -12.05%; B136 SPY OOS 15.26% /
  0.8737 / -33.72% and live RULES v2 OOS 7.85% / 1.1017 / -12.24%.
- **17 OF 17 GATES.** G1 the per-column replica IS `engine.backtest` (max|d| **0.000e+00**). G3
  reproduces the committed CAP2 (11.62% / 1.2687 / -14.81%, OOS 12.77% / 1.3318) and CAND (12.59% /
  1.1934 / -17.39%, OOS 13.85% / 1.2397) U56 headlines to **4.98e-05**. G12 the comparands are
  bit-identical across every arm. G5 cost exactly linear in the rung (**3.5e-18**).
- **SURVIVORSHIP (rule 9).** U56 / B136 are CURRENT constituents of their screens held from 2008, so
  absolute levels are biased upward and 4b's `L_CAGR` floor is the most contaminated leg. The
  shape-vs-shape contrast is same-tape, same-days, same-names and first-order immune; the absolute
  4b and 4a verdicts are not.

## 2026-09-23 — idea 2488 (lane cloud, run 61): DOES A MINIMUM-TICKET COST FLOOR MOVE WHERE THE CAPPED FAMILY DIES? **ANSWERED = NO, AND THE HYPOTHESIS IS REFUTED IN SIGN. THE FLOOR MOVES THE BOUNDARY *LATER*, NOT EARLIER. CONFIRM that CAP2's 4b verdict and its 33-54 bps death band are invariant to the SHAPE of the cost model at a fixed LEVEL; KILL of the 'the proportional model flatters the candidate' reading. NO NEW CANDIDATE, NO RULES CHANGE.**

  **WHAT WAS ASKED.** Every cost rung this record charges is EXACTLY proportional to `|dw|`, so a
  1 bp re-size of a 2% position is billed a thousandth of a full entry. Real execution has a FIXED
  component — spread crossing, odd lot, minimum commission — that a proportional model prices at
  ZERO, and the capped candidate is supposedly a book of MANY SMALL RE-SIZES: precisely the trade
  that model under-charges. If so, idea 2431's death band (4b survives 25 bps, dies between 33 and
  54 bps per cell) is measured on a bill whose shape is wrong and is OPTIMISTIC.

- **THE MODEL, AND WHY `f` IS NOT A FREE PARAMETER.** `cost_t = (1-phi) * c/1e4 * |dw|_t +
  f * tickets_t`, with a TICKET one name traded on one rebalance day (the SHY sweep order
  included) and `f = phi * (c/1e4 * SUM|dw|) / SUM tickets`, so the TOTAL bill equals the flat
  rung's EXACTLY. `phi` is the FIXED SHARE of a revenue-neutral bill: phi = 0 IS the committed
  model, phi = 1 is a pure per-ticket charge, and nothing between changes how MUCH the book pays —
  only WHICH trades pay it. Two conventions published: SELF (`f` from the book's own path,
  revenue-neutral for every book) and PANEL (`f` fixed once from the committed reference book
  CAP2 g 0.75 and charged to every book, which is the one that can re-order the family).
- **23 OF 23 GATES.** G1 at phi = 0 the runner IS `engine.backtest` (max|d| **3.47e-18**). G3
  reproduces the committed CAP2 (11.62% / 1.2687 / -14.81%, OOS 12.77% / 1.3318) and CAND
  (12.59% / 1.1934 / -17.39%) U56 headlines to **4.98e-05**. G8 SELF is revenue-neutral at every
  phi (max |bill/flat - 1| **3.33e-16**). G11 PANEL == SELF on the reference book (**0.000e+00**).
  G7 the comparands are bit-identical across every phi and calibration (**0.000e+00**).
- **THE PREMISE IS HALF RIGHT, AND THE WRONG HALF IS THE ONE THE IDEA NEEDED.** CAP2's tickets ARE
  overwhelmingly small: **83.1% of them are under 10 bp of NAV**. But those tickets carry only
  **19.3% of TURNOVER**. They are numerous and economically negligible, so re-shaping the bill
  onto them moves almost nothing: over the ENTIRE phi 0 -> 1 sweep the committed U56 / W / g 0.75
  / 10 bps cell moves Sharpe **1.2687 -> 1.2689** and MaxDD **-14.81% -> -14.78%**. **At a fixed
  level, the SHAPE of the cost model is irrelevant; only the LEVEL matters.**
- **THE MECHANISM (G13): TICKET COUNT IS NEAR-INVARIANT TO THE CAP, SO THE FLOOR CANNOT SINGLE THE
  CAPPED BOOK OUT.** Across the whole four-book ladder the total ticket count varies by **0.302%**
  (pre-registered 1% tolerance; a measured near-invariance, not an identity — the residual is
  names whose capped weight rounds to no trade on a given day). The cap changes ticket **SIZE**,
  not ticket **COUNT**: U56 mean ticket runs **14.55 -> 17.01 -> 19.22 -> 21.31 bp** from CAP0.015
  to CAND at an identical ~2,062 tickets/yr. A per-ticket charge therefore bills every book in the
  family ALIKE, and under PANEL at phi = 1 the U56 bill/flat runs CAP0.015 **1.1686**, CAP2
  1.0000, CAP0.030 0.8846, CAND **0.7979**: **the floor HELPS the UNCAPPED book by 20.2% of its
  bill and HURTS the tightest cap by 16.9%** — the exact opposite of the idea's hypothesis.
- **THE DEATH RUNG, ON A FINE 0..120 bps LADDER AT STEP 2.** Over the 24 rows measurable at both
  phi 0 and phi 1: **median move +0.0 bps**, mean +2.25, range [-2, +14]; **8 die LATER, 1
  EARLIER, 15 UNCHANGED**. Under SELF, **11 of 12 are exactly unchanged**; under PANEL the median
  move is **+3.0 bps**. The committed CAP2 U56 / W / g 0.75 cell dies at **36 bps at EVERY phi**.
  Idea 2431's 33-54 bps band is CONFIRMED and is not an artefact of the proportional model.
- **BOTH KEEP PATHS OVER ALL 1,280 ROWS: 4b 385, 4a 0.** 4a fails on the MaxDD leg at every cell.
  The 4b count is **38 of 128 at EVERY phi under SELF** — literally invariant — and moves only
  38 -> 40 under PANEL, entirely from the uncapped book's cheapened bill.
- **RULE 8.** The two dials (phi, gross) fitted on warm-up..2016-12-31 ONLY, 2017-2026 read ONCE,
  256 picks across 2 choosers. **256 of 256 beat SPY's OOS Sharpe**, 69 of 256 beat the LIVE
  book's, 100 of 256 carry a full-sample 4b. The chooser is near-INDIFFERENT to phi (130 picks
  phi = 0, 117 phi = 1, 9 in between) — a bimodal tie-break on a flat IS surface, which is itself
  the finding rather than a defect.
- **WHAT THIS BUYS THE CANDIDATE.** A standing objection to taking CAP2 to real capital was that
  its cost robustness is measured on a bill shape that flatters a many-small-tickets book. That
  objection is now closed in the candidate's favour, with the caveat stated plainly: this run
  varies the bill's SHAPE at a fixed LEVEL. It says nothing about whether 10 bps is the right
  LEVEL, which remains the binding uncertainty and which idea 2431's death band already prices.
- **SURVIVORSHIP (rule 9).** U56 / B136 are CURRENT constituents of their screens held from 2008,
  so absolute levels are biased upward and 4b's `L_CAGR` floor is the most contaminated leg. The
  phi contrast is same-path, same-days, same-trades — it changes ONLY the bill — and is
  first-order immune; the absolute 4b verdicts and death rungs are not.

## 2026-09-23 — idea 2491 (lane cloud, run 61): DOES THE 2% CAP NEED CONTINUOUS ENFORCEMENT, OR ONLY ENTRY ENFORCEMENT? **ANSWERED = NO, NOT TO SAVE TURNOVER — BUT EVERY WAY OF DROPPING IT IS A RE-GROSSING. 0 OF 384 ARMS IS EXPOSURE-NEUTRAL. KILL of the 'entry-only cap is a free saving' reading; PARK of the top-up-only drop. NO NEW CANDIDATE, NO RULES CHANGE.**

  **WHAT WAS ASKED.** The committed candidate (idea 2322's CAP2) re-imposes `min(g/N_in, 2%)` on
  EVERY weekly rebalance, so a name that drifted ABOVE its cap is TRIMMED and one that drifted
  BELOW is TOPPED UP. Idea 2457 proved the DENOMINATOR is an identity for the sizing but said
  nothing about the cap or its re-imposition. Every weekly trim and top-up is turnover no NAME
  DECISION asked for. 2491 asked whether a RATCHET cap — binding at ENTRY ONLY — cuts it.

- **23 OF 23 GATES, AND THE RUN REPRODUCES THE BOOK IT IS MEASURING.** G1 the CONT runner IS
  `engine.backtest` on the same risk-weight frame at cap 0.020 AND INF (max|d| **0.000e+00**).
  G3 reproduces the committed CAP2 headline (11.62% / 1.2687 / -14.81%, OOS 12.77% / 1.3318) and
  the uncapped CAND (12.59% / 1.1934 / -17.39%, OOS 13.85% / 1.2397) to **4.98e-05**. G7 the
  comparands (SPY, live RULES v2) are bit-identical across every mode (**0.000e+00**). G11 at
  cap = INF an infinite ceiling cannot trim, so RAT_CAP IS RATCHET bit-for-bit.
- **THE SAVING IS UNIVERSAL AND THE RATE IS POSITIVE — AND NEITHER SURVIVES THE NEUTRALITY TEST.**
  **384 of 384** arms SAVE turnover (median **-14.68%**, best -43.44%, worst -2.05%) at a pooled
  median of **+0.0668 pp of CAGR per 1% saved**, against the ~**-0.10** every one of the record's
  twelve killed turnover devices paid. But **0 of 384 arms is gross-neutral** at
  |d risk gross| <= 0.02, and **0 of 384** is saving AND free-or-better AND neutral on both
  pre-stated tolerances. Idea 2477's reading — the rate splits by realised risk gross (rank corr
  +0.797) and not by device name — therefore holds here too: **the positive rate is exposure.**
- **THE DECOMPOSITION IS THE FINDING: THE TURNOVER LIVES IN THE TOP-UP LEG, THE CAGR LIVES IN THE
  TRIM LEG, AND THE TRIM LEG *IS* THE CAP.** At U56 / W / cap 0.020 / g 0.75 / 10 bps: dropping
  BOTH legs (RATCHET) saves -10.70% of turnover and buys **+4.35 pp** of CAGR — by taking max
  single-name weight from **0.0274 to 0.1793 under a NOMINAL 2% cap, a 9.0x breach**. Dropping
  ONLY the top-up (RAT_CAP) saves **MORE** turnover (**-11.73%**) for **+0.36 pp**, with max name
  weight **0.0284** — concentration-neutral in **92 of 128** arms. **Idea 2322's cap is doing real
  work and cannot be made entry-only**; what CAN be dropped is the top-up, and that is worth about
  12% of the bill, not 4 pp of CAGR.
- **THE EXPOSURE-MATCHED ARM CLEARS IDEA 2431's BAR AND STILL IS NOT ADOPTABLE.** RAT_BUD (held
  weights kept, entrants funded only out of `max(0, g - kept)`, post-trade risk gross <= g by
  construction, G10 worst excess **+2.2e-16**) saves a median **-31.27%** and is the only arm
  clearing 2431's adoption bar (-31.0% at dCAGR >= 0), **48 of 384** arms. But rationing ENTRANTS
  while leaving HELD weights alone concentrates the book by the back door: max name weight
  **0.1469** under the same 2% cap, and OOS Sharpe falls (median dOOS_Sharpe **-0.0157**).
- **BOTH KEEP PATHS OVER ALL 512 ROWS: 4b 227, 4a 0.** 4a fails on the MaxDD leg at every cell.
  All three ratchets carry MORE 4b than the committed continuous cap (RAT_BUD **81**, RATCHET
  **58**, RAT_CAP **50** vs CONT **38** of 128); RAT_BUD keeps **34 of CONT's 38** and adds 47.
  That is not a promotion: a 4b pass bought by re-grossing is the exact failure mode this record
  has killed twelve times.
- **RULE 8, AND THE PICK MOVES.** The two dials (cap, gross) fitted on warm-up..2016-12-31 ONLY,
  2017-2026 read ONCE, 128 picks across 2 choosers. **128 of 128 beat SPY's OOS Sharpe**, 47 of
  128 beat the LIVE book's, 67 of 128 carry a full-sample 4b. RAT_CAP has the best OOS Sharpe mean
  (**1.1928** vs CONT's 1.1456) and RATCHET the best OOS CAGR (**16.61%** vs 12.12%) — but
  **RAT_CAP's (cap, gross) pick matches CONT's in only 4 of 32 draws and RATCHET's in 5 of 32**,
  the chooser defecting to a LOOSER cap once the cap is no longer re-imposed. That is the same
  chooser-stability warning idea 2495 published, arriving from a different direction.
- **WHY NO MEMO.** RAT_CAP passes 4b at the committed cell but is not BETTER there (Sharpe 1.2383
  vs 1.2687, MaxDD -15.61% vs -14.81%, OOS Sharpe 1.3208 vs 1.3318), so it is not a wholesale
  replacement under rule 6, and it is not gross-neutral, so it is not adoptable as a bolt-on
  either. It is PARKED with the exact rebuild it needs: fund the dropped top-up into the SHY
  sweep so realised risk gross is pinned to CONT's path day by day, then re-price.
- **SURVIVORSHIP (rule 9).** U56 / B136 are CURRENT constituents of their screens held from 2008,
  so absolute levels are biased upward and 4b's `L_CAGR` floor is the most contaminated leg. The
  mode-vs-mode contrast is same-tape, same-days, same-names and first-order immune; the absolute
  4b verdicts are not.

## 2026-09-23 — idea 2473 (lane cloud, run 58): DOES THE EXCHANGE RATE INSIDE THE EXPOSURE-NEUTRAL CLASS TRACK THE TRADE-SIZE DISTRIBUTION EACH DEVICE REMOVES? **ANSWERED = NO, AND THE IDEA'S OWN MECHANISM IS EXACTLY BACKWARDS. THE RATE IS AN EXPOSURE ARTEFACT INSIDE THE 'NEUTRAL' CLASS TOO. NO NEW CANDIDATE, NO RULES CHANGE.**

  **WHAT WAS ASKED.** Idea 2463 left five devices — PARTIAL / ROTA / BANDW / DRIFT / HOLD —
  measured as exposure-neutral and free-or-better, with realised rates ranging +0.005 to +0.085 pp
  of CAGR per 1% of turnover saved and no mechanism attached. 2473 stated the untested reading: a
  device removing SMALL DRIFT TRIMS should buy LESS than one removing WHOLE EXITS it would have to
  RE-ENTER. The deliverable it asked for: each device's REMOVED-TRADE SIZE HISTOGRAM published
  against its own realised rate. Measured here, not assumed: the per-bucket annualised turnover of
  each device's realised path is subtracted from the identity path's over eight pre-registered
  |dw| buckets, so a NEGATIVE entry (turnover the device CREATED) can show — and does.

- **16 OF 16 GATES, AND THE RUN REPRODUCES BOTH OBJECTS IT IS MEASURING.** G1 the identity path IS
  `engine.backtest` on CAP2 (max|d| **1.39e-17**). G7 every device's IDENTITY rung is
  **bit-identical** to the undamped book (**0.000e+00**), so no "saving" can be an implementation
  difference. G3 reproduces the committed CAP2 headline (11.62% / 1.2687 / -14.81%, OOS 12.77% /
  1.3318, 3.5064x) to **3.95e-05**. G8 the bucket decomposition is exact to **8.9e-16**. And this
  run's device-level rates reproduce **2463's published device-level rates at rank corr +0.900**
  (the one inversion is ROTA, read here at -0.002 against 2463's +0.008).
- **THE ANSWER IS NO, AND THE SIGN IS THE POINT.** The removed-turnover-weighted MEAN TRADE SIZE
  has rank correlation **-0.035** with the realised rate over the 57 scorable cells, **-0.113** at
  2463's own device level, and is NEGATIVE in 3 of the 4 panel x gross cells. The whole-position
  share (>100 bp) reads -0.105 / -0.191. **The idea's mechanism runs backwards in the data:
  PARTIAL removes the LARGEST trades (220.7 bp mean removed size, 157% whole-position share) and
  earns the LOWEST rate (+0.005); DRIFT removes the SMALLEST (8.7 bp) and earns the second-HIGHEST
  (+0.022).**
- **WHAT DOES EXPLAIN THE RATE IS EXPOSURE, AT THREE TIMES THE RANK CORRELATION OF ANY SIZE
  STATISTIC.** d RISK GROSS scores **+0.658** over the 57 cells and **+0.797** at device level,
  against +0.101 / +0.430 for the size of the cut itself and +0.097 / +0.239 for the full-exit
  count. The device-level ordering is monotone in exposure and in nothing else: HOLD **+0.0149**
  d risk gross / rate +0.148, DRIFT **+0.0112** / +0.022, BANDW **+0.0024** / +0.009, ROTA
  **+0.0005** / -0.002, PARTIAL **-0.0004** / +0.005. Idea 2477's finding — the rate splits by
  EXPOSURE and not by device NAME — therefore holds INSIDE the neutral class, which is exactly
  where 2463 left it open.
- **THE STRUCTURAL REASON THE SIZE READING FAILS: EVERY DEVICE REMOVES TURNOVER SYMMETRICALLY.**
  The REDUCTION share of removed turnover is pinned at **50.3 / 50.0 / 50.0 / 50.0 / 50.0%** for
  HOLD / DRIFT / BANDW / ROTA / PARTIAL; the H2 correlation of +0.350 is 4th-digit noise around
  one half. Even HOLD, which by construction blocks ONLY reductions, removes a symmetric bill,
  because a blocked reduction removes its matching RE-ENTRY too. The idea's premise separated
  "small drift trims" from "whole exits it would have to re-enter"; measured, **no device in this
  class is asymmetric in size-weighted turnover**, so there is no such distinction to price.
- **A PREMISE OF 2463's CLASS IS REFUTED IN PASSING: 3 OF 60 DEVICE CELLS *INCREASE* TURNOVER.**
  HOLD/MILD reads **+0.77%** on U56 g0.75 and **+1.94%** on B136 g0.75, HOLD/MID **+2.43%** on
  B136 g0.75. Blocking a reduction today forces a LARGER trade later, so a member of the
  "free-or-better per 1% saved" class can COST turnover and has no defined per-1%-saved rate at
  all. Those cells are dropped PAIRWISE from every correlation and the kept count (n = 57 of 60)
  is printed on every line. The histograms show the same mechanism bucket by bucket: HOLD's
  removed distribution is **NEGATIVE in the 25-50 bp, 50-100 bp and >200 bp buckets** while
  strongly positive in the 100-200 bp class.
- **RULE 8, AND ITS PRACTICAL COROLLARY.** The two dials (device, tier) fitted on
  warm-up..2016-12-31 ONLY, 2017-2026 read ONCE, 48 picks across 3 choosers. All **48 of 48** beat
  SPY's OOS Sharpe, but only **14 of 48** beat the LIVE book's and **13 of 48** the COMMITTED
  identity's; **28 of 48** carry a full-sample 4b. The rate-maximising chooser `C_ISRATE` defects
  to HOLD at every single cell (HOLD/MID 8, HOLD/STRONG 4, HOLD/MILD 4), buys **4.42x turnover
  against the committed 4.50x — essentially no cut — and LOSES OOS Sharpe (1.1212 vs 1.1497)**,
  while `C_ISSHARPE` picks BANDW/STRONG or HOLD/STRONG and delivers **2.68x turnover, +1.02 pp OOS
  dCAGR and 1.1650 OOS Sharpe**. **Choosing on the exchange rate is strictly worse out of sample
  than choosing on Sharpe** — which is what one should expect once the rate is known to be an
  exposure artefact, and it is a direct warning against idea 2431's adoption bar being read as a
  selection criterion.
- **BOTH KEEP PATHS OVER ALL 256 ROWS: 4b 133, 4a 0.** 4a fails on the MaxDD leg at every cell
  (the live book's -12.05% is unreachable by this family, the situation PROTOCOL 4b exists for).
  No new candidate is filed: every 4b row here is a re-measurement of a device already committed
  by 2463 / 2477, and idea 2480 (this same run) showed those 4b levels are benchmark-dependent.
- **SURVIVORSHIP (rule 9).** U56 and B136 are CURRENT constituents held from 2008. This idea's
  object is a RATE — a ratio of two same-tape, same-day differences — and is first-order immune;
  the 4b levels carried alongside are not.
- No change to RULES.md, PROTOCOL.md, scan.py, bot.py or baseline.py (rule 6). See
  LEADERBOARD.md (5 rows) and
  `research/backtests/2026-09-23_removed-trade-size-vs-exchange-rate_cloud.py` plus its
  `.grid.csv` / `.histograms.csv` / `.cells.csv` / `.correlations.csv` / `.walkforward.csv` /
  `.gates.csv` / `.log.txt`.

## 2026-09-23 — idea 2480 (lane cloud, run 58): DOES THE CAPPED CANDIDATE'S 4b PASS SURVIVE REPLACING SPY WITH THE PANEL'S OWN EQUAL-WEIGHT BUY-AND-HOLD IN ALL FIVE LEGS? **ANSWERED = NO. 4 OF 16 COMMITTED 4b PASSES SURVIVE ON U56, 0 OF 6 ON B136, 0 OF 16 UNDER LITERAL BUY-AND-HOLD. THE HEADLINE CANDIDATE CELL FAILS `L_CAGR` BY 0.77 pp. NO NEW CANDIDATE, NO RULES CHANGE.**

  **WHAT WAS ASKED.** PROTOCOL 4b judges all five legs against SPY, a CAP-WEIGHTED index. The
  standing candidate is an EQUAL-WEIGHTED book over a CURRENT-CONSTITUENT panel, so two confounds
  ride in every committed 4b margin and neither has ever been separated from the band gate: the
  EQUAL-WEIGHT PREMIUM of the panel itself, and the rule-9 survivorship that flatters the panel
  but not SPY. 2480 replaced the benchmark with the panel's OWN equal-weight buy-and-hold — same
  names, same tape, no timing, gross 1.00, charged at the same rung — which carries BOTH confounds,
  so whatever margin survives is the band gate and nothing else.

- **16 OF 16 GATES PASS AND THE RUN REPRODUCES THE OBJECTS IT IS TESTING.** G1 the per-column
  replica IS `engine.backtest` on the live book (max|d| **0.000e+00**). G2 the gate is
  `baseline.band_state` bit for bit (0 differing cells). G3 reproduces the committed CAP2
  (11.62% / 1.2687 / -14.81%, OOS 12.77% / 1.3318) AND CAND (12.59% / 1.1934 / -17.39%, OOS
  13.85% / 1.2397) U56 headlines to **4.98e-05**, and G12 reproduces their 4b PASS verdict with
  leg string 11111. G7/G10 the EW benchmark is untimed and runs at gross exactly 1.000000 holding
  54.12 of 54.12 priced names (U56) and 131.37 of 131.38 (B136); G8 its name set IS the book's
  investable set (set difference 0); G11 EW_DRIFT's lifetime turnover is **exactly 1.0**.
- **THE ANSWER IS NO, AND THE COUNT IS THE DELIVERABLE.** Over the 32 (panel, book, gross, rung)
  cells: 4b **16 -> 4** under EW_REBAL and **16 -> 0** under EW_DRIFT, with **0 new passes**
  either way. U56 keeps **4 of 10** (CAP2 g1.00 and CAND g0.75, each only at 0 and 10 bps);
  **B136 keeps 0 of 6**, three of its passes dying on three or four legs at once. The standing
  headline cell — U56 / CAP2 / g0.75 / 10 bps, the one the record calls the candidate — **fails**,
  on `L_CAGR` alone, by **0.77 pp**: 11.62% against the 0.70 x 17.70% = **12.39%** floor the
  panel's own untimed equal weight sets, where SPY's floor is 10.66%.
- **THE CONFOUND IS LARGE AND IT IS MOSTLY RETURN, NOT RISK.** The panel's own untimed equal
  weight beats SPY on the same tape by **dCAGR +2.47 pp (U56) / +3.62 pp (B136)** and **dSharpe
  +0.234 / +0.229**, at a drawdown SHALLOWER by 4.54 pp / 0.99 pp. The substitution therefore
  raises the CAGR floor and all three Sharpe bars while LOOSENING the DD cap, and the leg census
  shows the binding leg changing identity: under SPY the failures are `L_DD` 12 and `L_H2` 4 of 32
  with `L_H1` and `L_OOS` at **0**; under EW_REBAL they are **`L_CAGR` 18, `L_H1` 17, `L_H2` 16,
  `L_DD` 14, `L_OOS` 12**. The five-leg pass was resting on SPY's 33.72% cap-weighted drawdown.
- **THE PRE-STATED PREDICTION IS CONFIRMED ON EVERY SIGN.** Written before compute: `L_CAGR`,
  `L_H1` and `L_H2` get HARDER and `L_DD` gets EASIER. At the headline cell the margins move
  H1 **+0.346 -> +0.109**, H2 **+0.410 -> +0.178**, OOS **+0.449 -> +0.199**, CAGR **+0.96% ->
  -0.77%**, DD **+5.42% -> +2.70%** (still passing, and +11.57% under EW_DRIFT).
- **WHAT SURVIVES IS WORTH SAYING PLAINLY: THE BAND GATE IS REAL, BUT A THIRD TO A HALF THE SIZE
  THE RECORD REPORTS.** All three Sharpe legs still pass at the headline cell against the panel's
  own equal weight, so the gate does earn a genuine risk-adjusted margin over the names it trades
  — it is simply not large enough to clear a return floor set by those same names, which is what
  4b asks of a capital-worthy rule.
- **RULE 8.** The two dials (gross, cap) fitted on warm-up..2016-12-31 ONLY, 2017-2026 read ONCE,
  16 picks (CAP2/0.75 twelve times, CAND/0.75 four) scored under all three benchmarks. They beat
  the benchmark's OOS Sharpe **16 of 16 under SPY but 11 of 16 under EW_REBAL**, and carry a
  full-sample 4b at **12 / 2 / 0 of 16** (SPY / EW_REBAL / EW_DRIFT). Mean OOS CAGR of the picks
  is **11.93% against the panel's own EW 18.18%** at a mean OOS Sharpe of **1.1419 against
  1.1012**: out of sample the gate buys 0.04 of Sharpe and gives up 6.25 pp of CAGR to the panel
  it trades. Picks beat the LIVE book's OOS Sharpe in only 4 of 16, benchmark-independently.
- **4a IS 0 OF 32 UNDER ALL THREE BENCHMARKS** (4a is benchmark-invariant; it fails on the MaxDD
  leg against the live book's -12.05%), so nothing here is a KEEP on either path and no memo is
  filed.
- **SURVIVORSHIP (rule 9).** U56 and B136 are CURRENT constituents held from 2008. This run IS
  that caveat made numerical: the EW benchmark carries the SAME bias as the book, so the
  candidate-vs-EW margin is the first in this record that is first-order immune to it, while every
  candidate-vs-SPY margin is not. The EW benchmark is NOT investable as stated (it presumes the
  2026 constituent list was knowable in 2008) — it is a CEILING on what the panel could have paid,
  which is the right object for a falsification test and the wrong one for an adoption decision.
- **WHAT THIS DOES AND DOES NOT CHANGE.** It does not retract the candidate's committed numbers,
  which reproduce here to 5e-05. It does establish that its 4b margin is benchmark-dependent, that
  the dependence is concentrated in `L_CAGR`, and that PROTOCOL 4b's SPY benchmark is the loosest
  of the three tested. A PROTOCOL amendment is NOT proposed here (rule 6: Sunday review only);
  this is filed as the measurement the amendment would need.
- No change to RULES.md, PROTOCOL.md, scan.py, bot.py or baseline.py (rule 6). See
  LEADERBOARD.md (5 rows) and
  `research/backtests/2026-09-23_panel-own-equal-weight-benchmark_cloud.py` plus its
  `.grid.csv` / `.books.csv` / `.benchmarks.csv` / `.survival.csv` / `.walkforward.csv` /
  `.gates.csv` / `.log.txt`.

## 2026-09-23 — idea 2477 (lane B, run 56): DOES A ZERO-PARAMETER STACK OF THE EXPOSURE-NEUTRAL DEVICES CLEAR THE -31.0% ADOPTION BAR AND SURVIVE RULE 8, WHERE EVERY FITTED SINGLE DEVICE DOES NOT? **ANSWERED = YES ON ONE PANEL AND ONE GROSS RUNG — AND THE SECOND HALF OF THE QUESTION IS REFUTED BY THE RUN'S OWN CONTROLS. ONE KEEP-4b CANDIDATE RECORDED AND NOT RECOMMENDED. NO RULES CHANGE.**

  **WHAT WAS ASKED.** Idea 2463 refuted the record's `-0.10 pp per 1% of turnover saved` as a
  TURNOVER rate (it is a DE-GROSSING rate) and left five devices — PARTIAL / ROTA / BANDW /
  DRIFT / HOLD — measured as EXPOSURE-NEUTRAL and free-or-better per unit removed, yet filed
  its one 4b candidate NOT ADOPTED because rule 8 refused it at **0 of 48 picks**. The
  structural reading: a chooser has to pick a RUNG on a LADDER and the IS chooser picks the
  wrong one. A STACK switched on at PRE-REGISTERED rungs has nothing to fit, so rule 8
  collapses to "does the fixed book hold out of sample". 2477 priced it: stack depth
  k = 0..5 (devices added in 2463's OWN published pp-per-1% order, HOLD -> DRIFT -> BANDW ->
  ROTA -> PARTIAL) x three strength tiers whose every rung is taken VERBATIM from 2463's
  committed ladders, on U56 and B136, gross {0.75, 1.00}, 4 cost rungs — 496 rows over 124
  books, plus 15 SINGLE-device controls per (panel, gross) so the stack is never read alone.

- **26 OF 26 GATES, AND THE RUN REPRODUCES FOUR COMMITTED OBJECTS FROM TWO OTHER LANES.**
  G1 the k=0 replica IS `engine.backtest` on CAP2 (max|d| **1.39e-17**). G4a-G4f every device's
  identity rung AND the FULL five-device identity stack are **bit-identical** to the undamped
  book (**0.000e+00**), so no "saving" can be an implementation difference. G7 truncating the
  tape at 2018-01-01 leaves the whole prior held path unchanged (**0.000e+00**). G2 reproduces
  idea 2336/2463's committed CAP2 headline (11.62% / 1.2687 / -14.81%, OOS 12.77% / 1.3318) to
  **3.95e-05** and its 3.51x turnover to 3.5064x. **G3a/G3b reproduce lane C idea 2463's
  BANDW b=0.08 and PARTIAL phi=0.40 rows on BOTH panels** to 4.73e-04 / 2.82e-04 / 2.41e-04 /
  2.04e-04. **G11 (added after a defect this run CAUGHT IN ITSELF)**: the first pass routed the
  4a comparand through the SHY-sweep engine, turning RULES v2's CASH residual into a bond
  sleeve and reading its Sharpe as 1.2719 instead of the committed 1.2052; the comparand is now
  `engine.backtest(rules_v2_weights)` exactly as `baseline.compare()` builds it, gated to the
  committed 8.65% / 1.2052 / -12.05%, halves 1.2262/1.1897 at **4.95e-05**. The 4a verdict was
  unaffected — it fails on the MaxDD leg under either comparand — but the published figure was
  wrong and is corrected here.
- **THE ANSWER TO THE FIRST HALF IS YES, AND IT IS THE RUN'S ONE CANDIDATE.** The
  zero-parameter point (k = 5, MILD: HOLD 2 + DRIFT 0.0010 + BANDW 0.05 + ROTA 2 +
  PARTIAL 0.75) on U56 / gross 0.75 / 10 bps reads **11.71% / 1.1910 / -19.43%, halves
  1.2632 / 1.1447, OOS 12.90% / 1.2257, at 1.98 turns a year** against the incumbent CAP2's
  3.51x — a **-43.4% cut at dCAGR +0.08 pp**, clearing idea 2431's -31.0% adoption bar, and it
  **keeps the 4b pass at ALL FOUR cost rungs (0 / 10 / 25 / 50 bps)**. Because nothing is
  fitted, rule 8 is satisfied by construction and 2017-2026 is untouched. Memo filed:
  `2026-09-23_zero-parameter-exposure-neutral-stack_B.memo.md`.
- **THE ANSWER TO THE SECOND HALF IS NO: STACKING IS NOT REQUIRED, AND THE BEST SINGLE DEVICE
  DOMINATES THE STACK.** The idea's clause "where every FITTED SINGLE DEVICE does not" is
  refuted by this run's own controls: **22 of 240 single-device rows clear the bar AND keep
  4b**. BANDW b = 0.08 ALONE reads **11.76% / 1.2168 / -17.16% at 2.20x (-37.4%)**, dCAGR
  +0.14 pp, OOS 12.60% / 1.2318 — a HIGHER Sharpe, a 2.27 pp shallower drawdown and a 3.07 pp
  fatter DD margin than the five-device stack, at a comparable cut. **The stack buys turnover,
  not quality.**
- **THE SAVINGS OVERLAP AT DEPTH (idea 2469 answered in passing).** Ratio of the stack's own
  cut to the sum of its members' solo cuts, 60 cells: **k=1 1.000 / k=2 1.334-1.714 /
  k=3 0.943-1.057 / k=4 0.710-0.855 / k=5 0.615-0.815**, pooled median **0.968** (range
  0.586-3.474). Two free devices really do suppress DIFFERENT trades — HOLD blocks reductions,
  DRIFT blocks small moves, and together they super-add — but by the fourth and fifth they are
  competing for the same trades and the marginal device returns 60-80 cents on the dollar.
- **RULE 8 REPRODUCES 2463'S FAILURE MODE EXACTLY, AND ONLY THE ZERO-PARAMETER ARM ESCAPES IT.**
  48 picks, (k, tier) fitted on warm-up..2016-12-31, 2017-2026 read ONCE. `C_ZEROPARAM` (no
  choice at all) beats SPY's OOS Sharpe **16 of 16** and carries a full-sample 4b on **4 of
  16** — exactly the four U56 g=0.75 rungs — but beats the incumbent CAP2's OOS Sharpe in only
  **2 of 16** and the live book's in **0 of 16**. Both FITTED choosers defect to the STRONG
  tier (`C_ISSHARPE` {(5,STRONG):9, (1,STRONG):5, (4,STRONG):2}; `C_ISADOPT` {(4,STRONG):13,
  (5,STRONG):3}), buy more OOS CAGR (15.29% / 15.59%) at LOWER OOS Sharpe (1.1615 / 1.1490),
  and carry a full-sample 4b at **6 of 16** and **0 of 16**. **Neither ever reaches k = 3,
  which is where this grid's best 4b-preserving cuts actually sit** (k=3 STRONG: 1.15x, -67.3%,
  dCAGR +0.74 pp, 1.2179 / -17.11%, OOS 1.2674, 4b at 4 of 4 rungs).
- **BOTH KEEP PATHS OVER ALL 256 STACK ROWS: 4b 107, 4a 0.** Leg-failure census: `L_DD` fails
  **137 of 256**, `L_H2` 15, `L_CAGR` 13, and `L_H1` and `L_OOS` fail **0 of 256**; leg strings
  11101:125, 11111:107, 10101:11, 11110:9, 10110:3, 10100:1. **4a is 0 of 256 on the MaxDD leg
  alone** — the live book's -12.05% is unreachable by any member of this family, which is
  precisely the situation PROTOCOL path 4b was added for. The adoption bar is cleared by
  24 / 28 / 31 / 32 of 64 stack points at 0 / 10 / 25 / 50 bps, but only **5 / 6 / 7 / 6** of
  those also keep 4b.
- **WHY THE CANDIDATE IS RECORDED AND NOT RECOMMENDED, IN THREE MEASURED REASONS.** (a) Its DD
  margin is **0.80 pp** (-19.43% against the -20.23% cap), the thinnest of its five legs; ideas
  2042 / 2090 established that a margin of this size is a point estimate, not a property.
  (b) It is Sharpe-DOMINATED both by the incumbent it would replace (1.1910 vs 1.2687) and by a
  single device (BANDW alone, 1.2168). (c) The pass is **one panel and one gross rung**: the
  same book fails `L_DD` on B136 g0.75 (-22.95%) and U56 g1.00 (-22.70%) at 4 of 4 rungs.
  Idea 2431's bar asked for a cut at UNCHANGED RETURNS: this meets the bar as written (CAGR
  unchanged) and misses it as intended (0.078 of Sharpe and 4.62 pp of drawdown given back).
- **SURVIVORSHIP (rule 9).** U56 and B136 are CURRENT constituents of a screen, so every
  absolute CAGR here is flattered. The turnover cut and the dCAGR are differences between books
  holding the same names on the same tape and are far less exposed than any level.
- No change to RULES.md, PROTOCOL.md, scan.py, bot.py or baseline.py (rule 6). See
  LEADERBOARD.md (5 rows), the memo, and
  `research/backtests/2026-09-23_zero-parameter-exposure-neutral-stack_B.py` with its
  `.grid.csv` / `.turnover.csv` / `.additivity.csv` / `.walkforward.csv` / `.gates.csv` /
  `.log.txt`.

## 2026-09-23 — idea 2459 (lane cloud, run 55): DOES THE 200d BAND EARN ITS KEEP ON SPY ALONE, ACROSS MA LENGTHS? **ANSWERED = NO, AT EVERY LENGTH AND EVERY WIDTH. KILL of the timing rule as a standalone book, and the first NUMBER on how the standing candidate's 4b margin splits between TIMING and CROSS-SECTION. NO KEEP-CANDIDATE, NO RULES CHANGE.**

  **WHAT WAS ASKED.** The standing 4b KEEP-candidate is exactly two things: a 200d band gate,
  and the decision to run it over many names and let BREADTH size the book. Idea 2467 priced
  the gate on SPY alone at ONE point (L = 200, b = 0.03) and found leg string 00010. 2459 asked
  for the SURFACE: 6 MA lengths {50, 100, 150, 200, 250, 300} x 5 band half-widths {0.00, 0.01,
  0.03, 0.06, 0.10}, gross {0.75, 1.00}, both price frames, 4 cost rungs — 480 rows over 120
  weight paths. The book is one instrument: hold SPY at gross `g` while it is IN the `L`-day
  band under clause-2 hysteresis, residual in full to SHY, weekly, t+1.

- **20 OF 20 GATES, AND THE COMMITTED CELL REPRODUCES EXACTLY.** G1 `band_state_L(200, 0.03)`
  is `baseline.band_state(0.03)` on SPY at **0 differing cells of 4,710** — the ladder's centre
  IS the live clause-2 object. G2 reproduces idea 2467's published SPYONLY cell (7.84% /
  0.8375 / -20.07%, halves 0.92 / 0.77, OOS 8.40% / 0.8544, 1.99x, legs **00010**) to
  **2.97e-04**, and G2b re-asserts its leg string. G3: the 2-column frame is the full
  56-column frame at **0.000e+00**. G9: the CAP2 comparand reproduces the committed candidate
  headline (11.62% / 1.2687 / -14.81%) to 2.95e-05. G7 no lookahead (0.000e+00), G4 peak gross
  1.000000000, G5 both dials bite (time-IN 0.626 to 0.829 over L, turnover 6.02x -> 0.96x over b).
- **THE ANSWER IS NO AND THE BINDING LEG IS ALMOST UNIVERSAL. 4b 2 of 480, 4a 0 of 480, and at
  any NON-ZERO cost rung 4b is 0 of 360.** `L_CAGR` fails on **478 of 480 rows**: the highest
  CAGR any SPY-alone timing cell reaches ANYWHERE is **10.91%** against SPY's 15.23%. Leg
  failures over 480 rows: `L_CAGR` 478, `L_H1` 458, `L_H2` 374, `L_OOS` 355, `L_DD` 332. Leg
  strings: 00000:250, 00010:97, 01100:63, 01110:29, 00100:17, 11110:12, 10010:6, 11111:2,
  10000:2, 00110:2. **The only two passers are L = 150 / b = 0.03 / gross 1.00 at ZERO cost**
  (U56 10.91% / 0.9284 / -19.08%, halves 0.9878 / 0.8719, OOS 11.21% / 0.9595, 2.60x; B136
  10.81% / 0.9206 / -19.08%), clearing the 10.66% CAGR floor by 0.25 and 0.22 pp — **both die
  at 10 bps**. The timing rule buys drawdown and, at best, a sliver of Sharpe.
- **THE DELIVERABLE THE IDEA ASKED FOR — THE MARGIN SPLIT.** At 10 bps / gross 0.75 the best
  SPY-alone cell on the whole surface is L = 150, b = 0.03: U56 **8.35% / 0.9441 / -15.76%,
  halves 0.9970 / 0.8942, OOS 8.66% / 0.9815, 2.15x**; B136 8.27% / 0.9361, OOS 0.9668. Against
  SPY buy-and-hold (0.8897 / 0.8844) and the CAP2 candidate (1.2687 / 1.1180): **timing adds
  +0.0544 / +0.0517 of Sharpe over owning the index; the cross-section adds a further +0.3246 /
  +0.1819. The 200d gate therefore generates 14.3% (U56) and 22.1% (B136) of the candidate's
  whole SPY-relative Sharpe margin, and the cross-section generates 85.7% / 77.9%.** On CAGR
  the timing contribution is NEGATIVE everywhere. This is idea 2467's qualitative finding
  ("every bit of the margin is cross-sectional") turned into a measured share, and the surface
  shows 2467 was reading a representative point, not an unlucky one: only **4 of 60** cells at
  10 bps / gross 0.75 beat SPY's Sharpe at all.
- **THE LIVE GATE IS NOT EVEN THE BEST POINT ON ITS OWN SURFACE.** L = 200, b = 0.03 reads
  Sharpe **0.8375** against SPY's 0.8897 and against L = 150 / b = 0.03's 0.9441. That is not
  an argument for re-dialling it — rule 8 says the opposite, below — but it does mean the
  committed length carries no standalone timing edge to defend.
- **RULE 8 IS UNANIMOUS AND LANDS NOWHERE USEFUL.** (L, b) fitted on warm-up..2016-12-31 only,
  2017-2026 read ONCE, 32 picks: **32 of 32 take L = 100, b = 0.06** and **0 of 32** take the
  live L = 200, b = 0.03. The picked cell reads U56 7.91% / 0.9085 / -13.19%, OOS 7.88% /
  0.9043, 1.81x. Picks beat SPY's OOS Sharpe in **8 of 32**, the live RULES v2 book's in
  **0 of 32**, the CAP2 candidate's in **0 of 32**, and carry a full-sample 4b in **0 of 32**.
- **THE WARM-IN ASYMMETRY IS HANDLED IN THE OPEN.** Re-scored on an equal-state window
  (index[360:], every length with >= 60 sessions of live state), 4b reads **2 of 480** —
  identical to the headline window. The long end is not understated by the warm-in.
- **NO SURVIVORSHIP EXPOSURE (rule 9), FOR ONCE.** SPY and SHY are index funds priced from
  their own inception, not current constituents of a screen, so this is the one arm in the
  record the current-constituent bias cannot flatter. It is also the arm that fails.
- No change to RULES.md, PROTOCOL.md, scan.py, bot.py or baseline.py (rule 6). No memo — there
  is no KEEP-candidate. See LEADERBOARD.md (4 rows),
  `research/backtests/2026-09-23_spy-alone-band-across-ma-lengths_cloud.py` and its
  `.grid.csv` / `.walkforward.csv` / `.gates.csv` / `.log.txt`.

## 2026-09-23 — idea 2439 (lane cloud, run 55): DOES A BAND ENTRY-AGE FILTER CUT THE CAPPED CANDIDATE'S TURNOVER WHERE EVERY EXIT-SIDE DEVICE FAILED? **ANSWERED = NO. KILL of ADMISSION AGE as a turnover device. NO KEEP-CANDIDATE, NO RULES CHANGE. One PARKED observation: a SHORT age is a near-free risk-adjusted gain that rule 8 never selects.**

  **WHAT WAS AT STAKE.** Every turnover device the record has closed — the weight-drift band
  (2328), the minimum hold (2351), the partial-adjustment damper (2391 / 2404), the calendar
  rota (2408), book width (2467), band width (2318 / 2343) — acts on the EXIT or the RE-SIZE.
  AGE acts on ADMISSION and nothing else: a name may be held only once its 200d +/-3% band
  state has been IN continuously for `a` sessions. Dials: `a` {0, 5, 10, 21, 42} and gross
  {0.75, 1.00}. Books {CAP2 cap 0.02, CAND cap INF}, panels {U56, B136}, rungs {0,10,25,50}
  bps, weekly, t+1, SHY sweep at phi = 1.00 are reported, never selected on. 160 rows.

  **THIS RUN WAS NOT VIRGIN AND SAID SO BEFORE COMPUTE.** Idea 2463 (lane C, run 54) had
  already re-implemented AGE as one of nine devices inside a cross-device frontier engine and
  published a pooled -0.064 pp of CAGR per 1% of turnover saved. It never closed 2439 on its
  own terms (no '## Done' entry, no LEADERBOARD row, no walk-forward of the age dial). The
  claim note disclosed this, and 2463's 64 published AGE rows were used as a GATE, not a result.

- **28 OF 28 GATES, INCLUDING TWO IDENTITIES AND ONE CROSS-LANE REPRODUCTION.** G1: `a = 0` is
  bit-identical to an independently written CAP2/CAND construction through `engine.backtest`
  on both panels and both books — max|dw| **0.000e+00**, max|dr| **0.000e+00**, 8 of 8 cells.
  G2 reproduces the committed U56 headline (11.62% / 1.2687 / -14.81%, OOS 12.77% / 1.3318,
  3.51x) to 3.6e-03, the known price-cache vintage residual. **G11 reproduces ALL 64 of idea
  2463's published AGE rows to 6.661e-16** — two lanes, two independently written engines,
  bit-identical. G10 no lookahead (0.000e+00), G12 the filter binds (0 subset violations, 0
  short admissions), G4 peak gross 1.000000000, G5 the dial bites monotonically.
- **THE PREMISE IS REFUTED: AGE CUTS CHURN ONLY BY HOLDING LESS, AND NEVER ENOUGH.** U56 CAP2
  g0.75 walking a = 0 -> 5 -> 10 -> 21 -> 42: turnover **3.506 -> 3.431 -> 3.287 -> 3.015 ->
  2.765** turns/yr (**-2.1% / -6.2% / -14.0% / -21.2%**) while mean realised RISK GROSS falls
  **0.6561 -> 0.6481 -> 0.6387 -> 0.6182 -> 0.5810** and the blocked share (band-IN cells the
  age filter refuses) rises 0.000 -> 0.021 -> 0.044 -> 0.092 -> 0.171. B136 reads the same
  shape (4.675 -> 3.801, -18.7%, risk gross 0.7283 -> 0.6890). **The best turnover cut anywhere
  in the grid is -25.55% and it costs -2.44 pp of CAGR. 0 of 32 age arms clear idea 2431's
  adoption bar (-31.0% at dCAGR >= 0).** Pooled median exchange rate **-0.0274 pp of CAGR per
  1% saved** — milder than 2463's -0.064 over its own strength set, and still a de-grosser's
  rate, not a free one. The one stated adoption blocker is untouched.
- **THE RUN'S POSITIVE FINDING, FILED AS PARK RATHER THAN KEEP.** At SHORT ages the device is
  nearly exposure-neutral and improves risk-adjusted terms on both panels and both books.
  U56 / CAP2 / g0.75 / 10 bps, a = 0 -> 5 -> 10: Sharpe **1.2687 -> 1.2820 -> 1.2807**, MaxDD
  **-14.81% -> -14.23% -> -14.23%**, OOS Sharpe **1.3318 -> 1.3682 -> 1.3906**, CAGR cost only
  -0.03 / -0.16 pp. On the UNCAPPED `CAND` book, `a = 10` improves EVERY axis at a risk-gross
  change of 0.2% of NAV (0.7307 -> 0.7290): U56 12.59% / 1.1934 / -17.39%, OOS 13.85% / 1.2397
  becomes **12.96% / 1.2335 / -17.72%, OOS 15.08% / 1.3411**; B136 11.99% / 1.0930 / -18.11%,
  OOS 12.29% / 1.0994 becomes **12.14% / 1.1183 / -17.23%, OOS 12.91% / 1.1591**.
- **AND RULE 8 REFUSES EXACTLY THAT CELL, WHICH IS WHY IT IS PARKED.** (a, g) fitted on
  warm-up..2016-12-31 only, 2017-2026 read ONCE, 32 picks: **24 of 32 land on `a = 0`** (all 16
  U56 picks, and all 8 B136 `C_ISCALMAR` picks) and the other **8 on `a = 42`** (every B136
  `C_ISSHARPE` pick). **The intermediate ages 5, 10 and 21 are picked 0 of 32 times** — the
  run's best full-sample cells are precisely the ones an out-of-sample operator would not have
  found. Mean d(OOS Sharpe) vs the anchor +0.0052, beating it in 6 of 32; picks clear SPY's OOS
  Sharpe 32 of 32 and the live book's 9 of 32. PROTOCOL rule 8 is explicit that a candidate
  that only wins under a full-sample read is PARK, not KEEP, so no memo is filed.
- **KEEP PATHS OVER ALL 160 ROWS: 4b 72, 4a 0.** U56 43/80, B136 29/80; CAP2 39/80, CAND 33/80;
  gross 0.75 58/80 against 1.00 14/80; by age 16 / 17 / 16 / 15 / 8; by rung 23 / 23 / 21 / 5.
  `L_DD` fails 60 of 160 (every gross-1.00 failure), `L_CAGR` 28, `L_H2` 11, `L_H1` and `L_OOS`
  **0 of 160**. Joint both-panel 4b at 26 of 80 cells. SMALL is not priced and the reason is
  stated: 2318 / 2322 / 2326 / 2343 each published SMALL's 4b at 0 of 40-120.
- **SURVIVORSHIP (rule 9) is not buried:** U56 and B136 are current-constituent lists, so the
  CAGR side of every row is flattered. The bias applies equally along the age ladder, so the
  a-comparison is cleaner than any level in it.
- No change to RULES.md, PROTOCOL.md, scan.py, bot.py or baseline.py (rule 6). The live book,
  the standing candidate's `L_DD` leg and its turnover blocker are all unchanged.
  See LEADERBOARD.md (4 rows), `research/backtests/2026-09-23_band-entry-age-filter_cloud.py`
  and its `.grid.csv` / `.exposure.csv` / `.bar.csv` / `.walkforward.csv` / `.gates.csv` / `.log.txt`.

## 2026-09-23 — idea 2467 (lane B, run 53): IS THE CANDIDATE'S 4b PASS A BOOK-WIDTH EFFECT, AND DOES A ONE-INSTRUMENT BAND BOOK REACH IT AT A TENTH OF THE TURNOVER? **ANSWERED = NO, TWICE OVER. KILL of BOOK WIDTH as a turnover device; CONFIRM — via the single-instrument limit — that the standing 4b candidate's whole margin is CROSS-SECTIONAL, not timing. NO KEEP-CANDIDATE, NO RULES CHANGE.**

  **WHERE THIS COMES FROM.** Run 51 (idea 2443) wrote the diagnosis this run is grounded in: "Idea
  2431's adoption bar — cut turnover 3.51x -> 2.42x (-31.0%) at unchanged returns — stands... A
  device that cuts turnover without cutting exposure remains the only thing that would work." Run 50
  (idea 2457) then proved BY IDENTITY that the committed candidate IS "hold every in-band name at 2%
  of NAV, ceiling `g`, residual to SHY", leaving the book exactly two moving parts: the 200d band,
  and HOW MANY INSTRUMENTS THE RULE IS RUN OVER. Eleven closed devices attacked the first and each
  paid ~0.10 pp of CAGR per 1% of turnover saved. The second had never been touched.

  **WHAT WAS RUN.** `w_i = min(g / N_in^S, cap_K)` on the members of a sub-book `S` inside the 200d
  +/-3% band, residual swept to SHY at phi = 1.00, with `cap_K = 0.02 x M / K` (idea 2381's a = 1.0
  relative-cap unit, panel-scaled) so **`K = ALL` IS the committed CAP2 book EXACTLY**. TWO DIALS:
  book width `K` {1, 2, 4, 8, 16, 32, ALL} and gross `g` {0.75 live, 1.00}. Sub-books are PRICE-BLIND
  seeded uniform samples of the panel's own columns (8 seeds); the seed is a PUBLISHED DISTRIBUTION,
  never a dial, and rule 8 chooses on the SEED MEAN so no seed is selectable out of sample either.
  **SPYONLY** — hold SPY above its own band, else bills — is a NAMED, ZERO-SELECTION reference arm
  declared in QUEUE.md before any compute and excluded from the rule-8 pick set. Reported never
  selected on: panels {U56, B136}, rungs {0, 10, 25, 50} bps, sweeps {SHY phi=1.00, ZERO}, weekly,
  t+1, band 0.03, MA 200d. **1,600 published rows over 400 realised weight paths, 16 of 16 gates**
  (G3 `K = ALL` == an independent CAP2 construction to max|d| **0.000e+00** on BOTH panels; G3b
  reproduces the committed U56 headline 11.62% / 1.2687 / -14.81%, OOS 12.77% / 1.3318, turnover
  3.51x to 3.95e-05; G1 replica == `engine.backtest` to 0.000e+00; G4 peak gross 1.000000000).

- **THE PREMISE IS REFUTED, AND THE MECHANISM IS THE FINDING: NARROWING THE BOOK CONVERTS RISK-LEG
  CHURN INTO SWEEP-LEG CHURN ALMOST ONE-FOR-ONE.** Turnover is `sum |dw|` in NAV units and position
  size scales as `1/K`, so fewer positions each move proportionally more; worse, a narrow book's
  gross swings the full `0 -> g` on a single flip and the SHY sweep absorbs all of it. Split
  **total = risk + sweep** at the headline convention: U56 **ALL 3.51 = 2.70 + 0.80** against **K=1
  2.85 = 1.42 + 1.42**; B136 **ALL 4.68 = 4.29 + 0.39** against **K=1 3.21 = 1.60 + 1.60**. The total
  ladder is FLAT and non-monotone — U56 2.85 / 3.66 / 3.89 / 3.51 / 3.80 / 3.57 / 3.51 and B136 3.21
  / 4.45 / 5.12 / 5.59 / 5.12 / 4.76 / 4.68 walking K = 1 -> ALL — and turnover RISES at intermediate
  widths (U56 K=4 **+11.0%**, B136 K=8 **+19.6%**). The best cut anywhere on the dial is **-18.8%
  (U56 K=1) / -31.4% (B136 K=1)** and those two cells cost **-6.85 / -4.40 pp of CAGR**. **0 of 14
  seed-mean width arms clear idea 2431's 2.42x bar** except the two SPYONLY cells (1.99x), which fail
  4b outright.
- **WIDTH IS ALSO AN EXPOSURE DIAL, WHICH THE PREMISE DENIED (G8, published).** Mean realised risk
  gross falls monotonically as the book narrows: U56 **0.672 (ALL) -> 0.670 / 0.665 / 0.663 / 0.625 /
  0.568 / 0.516 (K=1)**, B136 **0.736 -> 0.519**, ranges of **0.156 / 0.217 of NAV**. A wide book
  de-grosses only when breadth falls below 67%; a narrow book de-grosses linearly in breadth. So
  width fails the one test that would have distinguished it from the eleven closed devices.
- **THE 4b PASS COLLAPSES MONOTONICALLY AS THE BOOK NARROWS, AND 4a IS EMPTY.** Over all 1,600 rows:
  **ALL 20/32 (62.5%) -> K32 103/256 (40.2%) -> K16 68/256 (26.6%) -> K8 18/256 (7.0%) -> K4 24/256
  (9.4%) -> K2 0/256 -> K1 0/256 -> SPYONLY 0/32**. Seed-mean pass rate at the headline cell walks
  U56 1.00 / 0.625 / 0.500 / 0.125 / 0.250 / 0.00 / 0.00 and B136 1.00 / 0.500 / 0.250 / 0.00 / 0.00
  / 0.00 / 0.00 from ALL down to K = 1. **4a is 0 of 1,600.** 18 rows do pass 4b under the 2.42x bar,
  but **every one is a SINGLE SEED** (U56 / ZERO / K=4 seed 2, K=8 seeds 1 and 3, K=16 seed 4) whose
  own width's seed-mean fails 4b and whose width rule 8 picks 0 of 32 times — filed as **seed
  lotteries, NOT KEEP-candidates**, since no operator can implement "the right 4 of 56 names".
- **THE SINGLE-INSTRUMENT LIMIT IS THE RUN'S POSITIVE FINDING: THE 200d BAND ON SPY ALONE EARNS
  NOTHING.** `SPYONLY` on U56 / SHY / g0.75 / 10 bps reads **7.84% / 0.8375 / -20.07%, halves 0.92 /
  0.77, OOS 8.40% / 0.8544, turnover 1.99x** against SPY buy-and-hold's **15.23% / 0.8897 / -33.72%,
  halves 0.96 / 0.84, OOS 0.8784**. **Leg string 00010: it fails `L_H1`, `L_H2`, `L_OOS` and
  `L_CAGR`, and passes only `L_DD` (+0.16 pp).** The timing rule buys drawdown and nothing else — it
  does not beat simply owning the index on risk-adjusted terms in either half or out of sample.
  **Every bit of the standing candidate's 4b margin is therefore CROSS-SECTIONAL**, produced by
  applying the band to many names and letting breadth size the book, not by the band itself. This is
  the one arm in the run with NO survivorship exposure at all.
- **RULE 8 IS UNANIMOUS.** Both dials fitted on warm-up..2016-12-31 only, on the seed mean, 2017-2026
  read ONCE, 32 picks: **32 of 32 land on `K = ALL` and 0 of 32 on any narrower book** (24 at g0.75,
  8 at g1.00). They beat SPY's OOS Sharpe 32 of 32, the live book's 12 of 32 and the committed cell's
  8 of 32 — all eight being `ALL / g1.00` B136 ZERO cells, a gross decision rather than a width one.
  Mean OOS **12.36% / 1.1529 / -17.57%** against the committed cell's **11.50% / 1.1489 / -16.28%**
  at **4.04x turnover vs 3.80x**: more turnover for +0.0040 of Sharpe.
- **SURVIVORSHIP (PROTOCOL rule 9), and it cuts one way here.** U56 and B136 are CURRENT constituents
  of their screens held from 2008, so a narrow random sub-book of survivors is a narrow book of
  WINNERS. Every small-`K` result above is biased **in the device's favour**, so the collapse is if
  anything understated. SMALL was not priced, and the reason is stated rather than assumed: 2318 /
  2322 / 2326 / 2343 read its 4b at 0 of 40-120 and 2383 at 0 of 128 with three legs failing.
- No change to `RULES.md`, `PROTOCOL.md`, `scan.py`, `bot.py` or `baseline.py` (rule 6). The live book
  and the standing 4b candidate are unchanged. **Width was the last structural dial the committed
  candidate had, and it is now priced. Idea 2431's adoption bar stands unmet, and this run is
  evidence it may be unreachable by construction rather than by search: the only thing that cuts the
  risk leg hands the saving straight to the sweep leg and removes the cross-section the pass is made
  of.** See `research/backtests/2026-09-23_book-width-ladder_B.result.md`, 6 LEADERBOARD rows and
  `research/backtests/2026-09-23_book-width-ladder_B.py`.

## 2026-09-23 — idea 2443 (lane C, run 51): IS DE-GROSSING A COST DEFENCE FOR THE CAPPED CANDIDATE AT 25 AND 50 bps? **ANSWERED = NO, AND THE SIGN IS THE OPPOSITE OF THE PREMISE. KILL of de-grossing as a cost defence; CONFIRM of idea 2431's breakeven measurement and of run 50's "do not adopt". ONE 4a KEEP-CANDIDATE FILED, NOT ADOPTED. NO RULES CHANGE.**

  **WHERE THIS COMES FROM.** Idea 2431 published the capped candidate's cost breakeven — the 4b pass
  survives 25 bps on 5 of 8 cells and dies between 33 and 54 bps — but that whole measurement was
  taken on a gross dial read at only {0.75, 1.00}. The operator's natural next move is to shrink the
  book, so this run walked gross on a fine ladder and asked one falsifiable question: **is the 4b
  death rung monotone (rising) in 1/gross?**

  **WHAT WAS RUN.** `w_i = min(g / N_in, cap)` on names inside the 200d +/- 3% band, idle NAV swept
  to SHY at phi = 1.00 (`CAND` cap INF, `CAP2` cap 0.020). TWO DIALS: gross `g` {0.40, 0.55, 0.70,
  **0.75 = the committed anchor**, 0.85, 1.00} and the cost rung on a 1-bp ladder 0..100 (101 rungs
  containing 10, 25 and 50 exactly). Reported never selected on: panels {U56, B136}, books {CAP2,
  CAND}, weekly, t+1, band 0.03, the SHY sweep. 2424 rows, all published. **22 of 22 gate entries
  pass**, 7 of them PUBLISHED-not-asserted: G1 the linear-cost ladder IS `engine.backtest(cost_bps=c)`
  to max|d| **0.000e+00** on four independent books, G2/G3 reproduce both committed g=0.75 headlines
  (max|d| 2.5e-05 / 4.0e-05), G4 no leverage (peak gross 1.000000000), G5 every 4a/4b leg is a
  DOWN-SET in `c` (0 violations over 24 cells x 7 legs), G5b Sharpe and CAGR strictly decreasing in
  `c` in 24 of 24. SMALL not priced, and the reason stated rather than buried: 2318 / 2322 / 2326 /
  2343 each read SMALL's 4b at 0 of 40-120, so there is no pass whose death rung could be walked.

- **THE ANSWER: THE DEATH RUNG FALLS AS GROSS FALLS.** Read from g = 1.00 DOWN to g = 0.40 —
  U56/CAP2 **54 / 52 / 34 / 19 / never / never**; U56/CAND never / 49 / 49 / 35 / never / never;
  B136/CAP2 never / 42 / 33 / 21 / never / never; B136/CAND never / never / 35 / 23 / never / never.
  **0 of 4 ladders are non-decreasing; 11 falls against 3 rises over 20 steps.** Below g = 0.70 the
  4b pass is dead at **0 bps** in 8 of 8 (panel, book) cells, so there is no cost tolerance left to
  measure at all. At 25 bps 9 of 24 rows pass and **every one sits at g >= 0.70**; at 50 bps 2 of 24
  and both at g >= 0.85. De-grossing does not buy room to pay a real spread — it removes the room
  the book already had.
- **THE MECHANISM, MEASURED.** De-grossing is a near-exact SCALE dial and is therefore powerless on
  a ratio: `turnover / g` spreads 5.68..6.21 (cv **0.032**) on U56/CAND, 6.32..6.93 (0.034) on
  B136/CAND, 5.83..6.84 (0.057) on B136/CAP2, widest 3.99..5.79 (0.133) on U56/CAP2 where the 2% cap
  unbinds; `CAGR@10 / g` spreads 12.66..17.91% (0.116) and 15.06..17.46% (0.053). Both scale-free
  ratios are flat and only the LEVELS move. **`L_CAGR` is the only non-scale-free bar in 4b and it
  binds first:** margin against the 10.66% floor runs **+2.00 / +1.75 / +0.96 / +0.36 / -1.50 /
  -3.50 pp** at g = 1.00 / 0.85 / 0.75 / 0.70 / 0.55 / 0.40 (U56/CAP2), and `L_CAGR` is the binding
  leg at the death rung in 4 of 4 cells at every g <= 0.75. The ABSOLUTE budget shrinks too: the
  bill payable at the death rung is **2.16 / 1.95 / 1.19 / 0.64 pp of NAV per year** at g = 1.00 /
  0.85 / 0.75 / 0.70. Cost room is lost in both units, the rung and the dollar bill.
- **THE STRUCTURAL FINDING — THE 4a AND 4b FEASIBLE SETS ARE DISJOINT IN GROSS.** Over 2424 rows 4a
  passes **249** and 4b passes **458** and **no row passes both at any of the 101 rungs**. By gross
  (4a / 4a@base-pinned-10 / 4b of 404 each): g0.40 **196 / 117 / 0**, g0.55 **53 / 29 / 0**, g0.70
  **0 / 0 / 102**, g0.75 **0 / 0 / 155**, g0.85 **0 / 0 / 146**, g1.00 **0 / 0 / 55**. 4a's MaxDD
  clause rewards holding less and 4b's CAGR floor punishes it, so on the one dial an operator
  actually controls the two KEEP paths point in opposite directions. This is the record's cleanest
  statement of why PROTOCOL rule 4 needs two paths, and of why a 4a pass bought by de-grossing is
  not progress toward capital.
- **RULE 8, AND THE TENSION IT EXPOSES.** `g` fitted on warm-up..2016-12-31 only by two pre-stated
  IS choosers, 2017-2026 read once, 32 picks: **32 of 32 land on g = 0.40 and 0 of 32 on the
  committed 0.75**; they beat the live baseline OOS **32 of 32** and SPY OOS **32 of 32** at mean OOS
  Sharpe **1.2497 against the committed cell's 1.1435 (+0.1063)** — and **0 of 32 carry a full-sample
  4b pass**, failing `L_CAGR` alone in all 32. De-grossing is a real risk-adjusted improvement out of
  sample and a real absolute-return degradation; 4b is written on the levels, and 4b governs capital.
  Separately the death rung is itself unstable walked forward (G12): IS -> OOS moves **-23..+70 bps**,
  median +0 over 24 cells (U56/CAP2 g0.75 IS 3 -> OOS 60; B136/CAP2 g0.75 IS 40 -> OOS 28) — the
  breakeven is a full-sample measurement and is documented as such, never as a forward tolerance.
- **ONE 4a KEEP-CANDIDATE, FILED AND NOT ADOPTED.** `CAP2 / g = 0.40` on U56 at 10 bps: **7.16% /
  1.3375 / -8.15%**, halves **1.3510 / 1.3350** against live RULES v2's 1.2262 / 1.1897 and MaxDD
  -12.05%, OOS **7.92% / 1.4072 / -8.15%**, turnover **2.32x/yr** against the live book's 1.77x. 4a
  holds to **68 bps** (36 with the baseline pinned at 10) and is **joint both-panel 4a on BOTH books
  at 0 / 10 / 25 bps** — which run 50's `FIX w* = 0.0125` was not (U56 only) — and **rule 8 picks it
  32 of 32**, which that candidate was not (0 of 8). It fails 4b on **`L_CAGR` alone by -3.50 pp**,
  a WIDER miss than run 50's -2.26 pp. **Recommendation: do not adopt** — it is the committed rule
  with `G` turned down, adds no clause, and is exactly the dominating alternative run 50 named
  without pricing. Memo with exact RULES wording on disk.
- No change to `RULES.md`, `PROTOCOL.md`, `scan.py`, `bot.py` or `baseline.py` (rule 6). The live
  book is unchanged. **Idea 2431's adoption bar — cut turnover 3.51x -> 2.42x (-31.0%) at unchanged
  returns — stands, and this run closes de-grossing as a way to clear it.** A device that cuts
  turnover without cutting exposure remains the only thing that would work.

## 2026-09-23 — idea 2419 (lane C, run 45): IS THE CAPPED CANDIDATE'S DRAWDOWN CARRIED BY ITS MOST-EXTENDED NAMES? **ANSWERED = NO. KILL of the extended-name trim, and — via its own placebo — a POSITIVE finding: extendedness on this book is a RETURN SOURCE, not a crash hazard. NO NEW CANDIDATE, NO RULES CHANGE.**

  **WHERE THIS COMES FROM.** Idea 2387 (run 40) priced the BREADTH CAP, which KEEPS the `N_max`
  names furthest above the 200d MA and discards the rest, and killed it. Its mirror had never been
  priced: DROP the top `f` fraction of the band's IN set by distance above the MA and hold the rest.
  `L_DD` is the binding leg on essentially every sub-50bps 4b FAIL the candidate family has
  published, and idea 2381 measured every cross-sectional device tried against it (inverse-vol 2362,
  sector cap 2339, breadth cap 2387, relative cap 2381) to be a pure EXPOSURE dial. This run asked
  whether selecting on extendedness is different.

  **WHAT WAS RUN.** `w_i = min(g / D_t, cap)` on the band's IN set minus its `k_t = floor(f x N_in)`
  most-extended names, residual to SHY at phi = 1.00. TWO DIALS: `f` {0.00, 0.05, 0.10, 0.20, 0.30}
  and gross `g` {0.75 live, 1.00}. `f = 0.00` IS CAP2. Two conventions, both published: **R**
  (re-spread, `D_t = N_keep`, gross preserved) and **D** (de-gross, `D_t = N_in`, trimmed weight to
  SHY). A **RANDOM-TRIM placebo** (same `k_t`, per-name score fixed over the sample, 5 seeds) is the
  control that separates "extendedness" from "holding fewer". Reported never selected on: panels
  {U56, B136}, rungs {0, 10, 25, 50} bps, caps {0.02 = CAP2, INF = CAND}, band 0.03, weekly, t+1.
  480 rows. **14 of 14 gates pass**, including `f = 0.00` bit-identical to an independent CAP2
  construction through `engine.backtest` under BOTH conventions (max|d| 0.000e+00) and the committed
  U56 headline reproduced to 3.95e-05.

  **THE LADDER IS MONOTONE DOWNHILL.** U56 / CAP2 / conv R / g 0.75 / 10 bps, `f` 0.00 -> 0.30:
  CAGR **11.62% -> 10.19% -> 9.44% -> 8.23% -> 7.32%**; Sharpe **1.2687 -> 1.1694 -> 1.1383 ->
  1.1039 -> 1.1308**; OOS Sharpe 1.3318 -> 1.2361. Every `f > 0` cell fails 4b and every one fails
  on **`L_CAGR` alone** (leg string 11110). The exchange rate — pp of CAGR surrendered per pp of
  drawdown bought — has median **1.39** over 16 cells, i.e. WORSE than the one-for-one idea 2381
  measured for a pure exposure dial; 3 cells made drawdown worse; Sharpe improved in **0 of 16**.

  **THE PLACEBO IS THE KILL, AND IT IS SIGN-DEFINITE RATHER THAN A NULL.** Against its own
  random-trim control at the same `k_t`, **EXT beats the random mean Sharpe in 0 of 16 cells** and is
  the **WORST of its own 6-book bundle (rank 6 of 6) in 16 of 16** — mean rank **6.00** against a
  chance level of 3.50. At U56 / conv R / `f = 0.30`, EXT reads 7.32% / 1.1308 against a random-trim
  mean of 9.63% / 1.2806 (seed range 1.2164..1.3252). Dropping the most-extended names is strictly
  worse than dropping a random subset of the same size. The convention split says it a second way:
  conv **D** beats conv **R** at every `f` on U56 (1.1832 vs 1.1308 at `f = 0.30`), so re-concentrating
  into the LESS extended names is itself harmful.

  **IT ALSO MOVES THE ONLY STATED ADOPTION BLOCKER THE WRONG WAY.** Turnover rises monotonically in
  `f`: U56 conv R **3.51 -> 6.35 x/yr**, B136 conv R **4.68 -> 9.69 x/yr**, against the live book's
  1.77x. Under conv R the mean max per-name weight rises too (1.87% -> 2.06% on U56, 0.94% -> 1.24%
  on B136) — the trim re-concentrates the exact risk CAP2 exists to cap. The 5 rows clearing 4a are
  all at 0 bps, all fail 4b, and are simply lower-exposure books (risk gross 0.656 -> 0.463).

  **RULE 8 IS THE INDEPENDENT KILL AND IT IS UNANIMOUS.** `f` fitted on <= 2016-12-31 only,
  2017-2026 read ONCE, 128 picks: **128 of 128 land on `f = 0.00`**, 128 of 128 beat SPY's OOS Sharpe
  (they ARE the candidate book), and **0 of 128 beat the anchor's own OOS Sharpe, 0 of 128 a
  shallower OOS MaxDD, 0 of 128 a higher OOS CAGR**. U56 and B136 agree on `f` in **64 of 64** cells.

  **FILED NOT RECOMMENDED.** Two both-panel 4b cells survive the trim (B136 / CAP2 / conv R at
  `f` = 0.05 and 0.10, live gross) but each is strictly dominated by the incumbent on CAGR and
  Sharpe, and `f` = 0.05 is worse on MaxDD as well (-17.45% vs -17.10%).

  **LIMITS.** U56 / B136 only: the candidate family has no 4b pass on SMALL to keep or break. B136
  is survivorship-biased current constituents (rule 9), so `L_CAGR` is the contaminated leg; the
  trimmed-vs-untrimmed contrast is same-tape and first-order immune. Artefacts:
  `research/backtests/2026-09-23_extended-name-trim-on-the-capped-candidate_C.py` and its
  `.result.md`, `.grid.csv`, `.exposure.csv`, `.exchange.csv`, `.placebo.csv`, `.joint.csv`,
  `.walkforward.csv`, `.gates.csv`, `.log.txt`. RULES.md, scan.py, bot.py and baseline.py untouched.

## 2026-09-23 — idea 2404 (lane B, run 43): DOES THE DAMPER'S MaxDD/CAGR CHANGE COME FROM LAG OR FROM UNPAID COST? **ANSWERED = BOTH, AND THE SPLIT IS CLEAN AND OPPOSITE BY METRIC. CONFIRM of run 39's CAGR attribution; the MaxDD damage is PURE LAG and cost explains NONE of it. NO NEW CANDIDATE, NO RULES CHANGE.**

  **WHERE THIS COMES FROM.** Idea 2391 (run 39) filed the record's first partial-adjustment damper
  at `lam = 0.40` on the capped candidate — move every risk name a fraction `lam` of the way to
  target each week, SHY absorbing the residual — measured CAGR **+0.17 pp (U56) / +0.22 pp (B136)**
  and MaxDD **2.11 / 2.43 pp WORSE** at 10 bps, and attributed the CAGR to "the un-traded distance
  is un-charged". A damped book differs from its anchor in TWO ways at once — it PAYS LESS and it
  HOLDS A DIFFERENT PORTFOLIO — and run 39 read only the sum.

  **THE INSTRUMENT IS AN EXACT ALGEBRAIC SPLIT, NOT A REGRESSION.** This record prices every book
  as `priced(rung) = r0 - turnover x rung/1e4`, so from ONE damped pass and ONE undamped pass four
  books follow: `U` (undamped holdings, undamped bill), `LAG` (DAMPED holdings, UNDAMPED bill),
  `COST` (undamped holdings, DAMPED bill), `D` (both — run 39's book). `(D-U) == (LAG-U) + (COST-U)`
  holds on the return series to **1.39e-17** over 336 cells (G14), and at 0 bps `LAG == D` and
  `COST == U` at **0.000e+00** (G15), so **the 0 bps column is pure LAG by construction** — exactly
  what the idea asked for. CAGR/Sharpe/MaxDD are non-linear in the path, so their three deltas are
  published WITH the interaction residual rather than asserted to add up (≤ 0.0005 pp on CAGR
  everywhere, ≤ 0.153 pp on MaxDD at worst). Two dials and no more: `lam` {1.00, 0.85, 0.70, 0.55,
  0.40, 0.25, 0.10} x `gross` {0.50, 0.75, 1.00}. Reported never selected on: books {CAP2, CAND},
  panels {U56, B136}, rungs {0, 10, 25, 50} bps, weekly, band 0.03, t+1, SHY sweep phi = 1.00.
  **1344 rows, 18 of 18 gates**, including external reproduction of idea 2336's CAP2 U56 headline
  (3.95e-05), idea 2300/2332's CAND U56 headline (3.04e-06) and **idea 2391's own `lam = 0.40`
  headline 11.79% / 1.2538 / -16.92%, OOS 12.98% / 1.3091, 2.34 turns/yr (3.69e-05)**.

  **RUN 39 WAS RIGHT ABOUT THE CAGR AND NEVER LOOKED AT THE DRAWDOWN.** At `lam = 0.40`, 10 bps,
  live gross, `dCAGR total = LAG + COST + interaction`: U56/CAP2 **+0.1697 = +0.0396 + 0.1300 +
  0.0002** (cost share **77%**), U56/CAND **+0.3289 = +0.1418 + 0.1869** (**57%**), B136/CAP2
  **+0.2235 = +0.0322 + 0.1912** (**86%**), B136/CAND **+0.3531 = +0.1435 + 0.2094** (**59%**). The
  same split on MaxDD: **-2.1072 = -2.1652 + 0.0200**, **-1.1334 = -1.1954 + 0.0626**, **-2.4266 =
  -2.5005 + 0.2267**, **-2.3308 = -2.4055 + 0.0765**. The cost channel's effect on drawdown is
  POSITIVE in every cell — a smaller bill can only help — so the whole 1.1-2.5 pp of drawdown
  damage is the holdings path.

  **THE CENSUS CONFIRMS THE TWO CHANNELS HAVE DIFFERENT SHAPES.** Over all 288 damped cells,
  `LAG`'s CAGR contribution is rung-invariant and reads it: median **+0.0736 / +0.0732 / +0.0726 /
  +0.0716 pp** at 0 / 10 / 25 / 50 bps. `COST`'s is linear in the rung: **+0.0000 / +0.1396 /
  +0.3470 / +0.6880 pp** (1 : 2.49 : 4.93 against the ideal 1 : 2.5 : 5). Cells where
  |LAG| > |COST| on CAGR: **72/72, 9/72, 0/72, 0/72** — above the live rung the damper's return
  gain is ENTIRELY a cost rebate. On MaxDD the ordering inverts (**72/72, 71/72, 67/72, 50/72**)
  and **MaxDD is worsened by the COST channel in 0 of 288 cells at any rung**. Pure-lag drawdown
  damage is monotone in the dial (U56/CAP2, 0 bps): **-0.12 / -0.39 / -1.15 / -2.10 / -3.31 /
  -4.91 pp** at lam 0.85 -> 0.10, against a pure-lag CAGR of only **+0.001 -> +0.077 pp**.

  **THE 4b COUNTS SAY IT TWICE: THE REAL BOOK TRACKS LAG, NOT THE REBATE.** Joint both-panel 4b at
  the live gross (4 rungs, max 4), CAP2: incumbent `lam = 1.00` **3/4**; `COST` (rebate only)
  **3/4 -> 4/4 -> 4/4 -> 4/4** all the way to lam 0.10; `LAG` (lag only) **3/4 -> 3/4 -> 0/4 ->
  0/4**; the real book `D` **3/4 at 0.55, 4/4 at 0.40, then 0/4 at 0.25 and 0.10**. CAND is the
  same shape. `L_DD` and `L_CAGR` are the only binding legs anywhere (0 bps: L_DD 100, L_CAGR 112,
  L_H1 / L_H2 / L_OOS 0 each). **`D`'s single 4/4 cell at lam = 0.40 is a rebate artifact sitting
  one notch above a cliff the lag channel drives**, which is why it should not be pushed further.

  **RULE 8 IS THE INDEPENDENT KILL, AND ITS FAILURE MODE IS THE SAME ONE.** (`lam`, `gross`) fitted
  on <= 2016-12-31 only, 2017-2026 read ONCE, 32 picks: **0 of 32 carry a full-sample 4b pass**,
  only **6 of 32** land on the undamped incumbent, **23 of 32 land on lam = 0.10** (joint both-panel
  4b 0/4) and **32 of 32 pick gross 0.50**, which is below the 4b CAGR floor by construction. At
  10 bps U56/CAP2's pick (0.10, 0.50) reads OOS **9.74% / 1.3040 / -12.88%** against the undamped
  anchor's **12.77% / 1.3318 / -14.81%**, live RULES v2's **10.21% / 1.3636** and SPY's **15.45% /
  0.8831**; B136/CAP2's pick reads **9.50% / 1.2053 / -14.74%** against the anchor's **11.65% /
  1.0936**, RULES v2's **8.57% / 1.1908** and SPY's **15.26% / 0.8737**. An in-sample chooser
  reliably buys the cost rebate and reliably eats the lag.

  **AMENDMENT FILED (not a Sunday-review item).** Idea 2391's "the un-traded distance is
  un-charged" is recorded **CONFIRMED for CAGR and INAPPLICABLE to MaxDD**. Any future turnover
  device in this record should publish its **0 bps column** beside its headline: that column is the
  device's pure holdings-path bill, it is the leg (`L_DD`) this family actually dies on, and it is
  free to compute from the same pass. Caveats unchanged: current-constituent survivorship (rule 9),
  one regime, SMALL not priced (0 of 40-120 4b passes there per ideas 2318 / 2322 / 2326 / 2343).

## 2026-09-23 — idea 2399 (lane C): DOES AN EQUITY-CURVE DE-GROSSING GATE CUT THE CAPPED CANDIDATE'S DRAWDOWN WHERE NAME-LEVEL DEVICES COULD NOT? **ANSWERED = NO. KILL AS THE `L_DD` FIX. ONE BOTH-PANEL 4b PASSER, DOMINATED BY THE INCUMBENT, FILED NOT RECOMMENDED. NO RULES CHANGE.**

  **WHERE THIS COMES FROM.** `L_DD` binds on 29 of 29 sub-50bps 4b FAILs in idea 2391 and on every
  finite-cap failure in 2387, and every device tried against it acts NAME BY NAME (inverse-vol 2362,
  sector cap 2339, breadth cap 2387, relative cap 2381) — all measured by 2381 to be pure exposure
  dials. The untried device acts on the BOOK: `s_t = 1` when the book's own equity is at or above its
  `E`-day moving average, `s_t = d` when below, risk weights x `s_t`, whole residual to SHY.

  **THE TEST.** Two dials and no more: **E {20, 50, 100, 200} x d {0.00, 0.25, 0.50, 0.75, 1.00}**,
  with `d = 1.00` BIT-IDENTICAL to CAP2 at every E (G3, 1.4e-17). Reported, never selected on: panels
  {U56, B136}, rungs {0, 10, 25, 50} bps, gross {0.75, 1.00}, band 0.03, the 2% name cap, weekly, t+1,
  SHY sweep phi = 1.00, and BOTH gate conventions (S = the book's own recursive equity curve, the
  headline; U = the unscaled CAP2 curve). **640 published rows, 14 of 14 gates pass**, including G1
  (live RULES v2 replica at 0.000e+00), G8/G9 (the scaler AND the return series causal at 0.000e+00
  under panel truncation), G11 (the equity MA defined on 923 of 923 scored rebalances at E = 200) and
  G10 (external reproduction of the committed CAP2 U56 headline 11.62% / 1.2687 / -14.81%, OOS
  12.77% / 1.3318, 3.51 turns/yr, to 3.95e-05).

  **THE ANSWER IS NO, AND THE REASON IS A BUDGET, NOT A SIGN.** The best both-panel cell (conv S,
  E = 100, d = 0.75, live gross, 10 bps) does cut drawdown: U56 **10.81% / 1.2625 / -12.91%** and B136
  **10.63% / 1.1161 / -15.12%** against CAP2's 11.62% / 1.2687 / -14.81% and 11.82% / 1.1180 / -17.10%.
  It clears all five 4b legs on both panels — and it is **strictly DOMINATED by the incumbent on CAGR
  and on Sharpe**, and it buys 1.90 pp / 1.98 pp of `L_DD` headroom on a book that already had
  **+5.42 pp / +3.13 pp spare**, paying out of the leg that is actually tight: `L_CAGR` slack collapses
  from +0.96 pp / +1.24 pp to **+0.15 pp / +0.04 pp**. Joint both-panel 4b by d at the live gross
  (4 rungs, max 16): **0.00 -> 0, 0.25 -> 0, 0.50 -> 1, 0.75 -> 6, 1.00 -> 12** — monotone in favour of
  not gating. Binding leg on 4b FAILs at 10 bps: `L_CAGR` 94, `L_H1` 41, `L_DD` 19, `L_H2` 15,
  `L_OOS` 9. De-grossing a book already ~34% in SHY dies on the CAGR floor, never on the leg the device
  was built to relieve — the same way idea 2403's vol target died this morning.

  **TWO NEW FACTS THE RECORD DID NOT HAVE.** (1) **A BOOK-LEVEL DEVICE IS NOT A PURE EXPOSURE DIAL.**
  Over the 28 finite cells the exchange rate (pp of CAGR given up per pp of drawdown bought) runs
  min -53.10 / **median 0.93** / max 8.96, **15 of 28 below 1.00**, cheapest **0.43**. Idea 2381's
  "de-grossing is an exposure ray" is therefore a claim about CROSS-SECTIONAL devices only. Cheaper
  than one-for-one is still a price, and this book cannot afford it. (2) **A TRAILING EQUITY MA IS
  STRUCTURALLY LATE.** At E = 200 on U56 the MaxDD reads **-14.81% at every d**, identical to the
  ungated anchor, while CAGR falls 11.62% -> 5.41% and Sharpe 1.2687 -> 0.7824: the worst drawdown
  begins from an equity HIGH, so the gate is not yet de-grossed when the damage is done and is still
  de-grossed through the recovery. Only short E touches MaxDD at all, and short E is where turnover
  explodes.

  **THE DEVICE'S OWN BILL, MEASURED NOT ASSUMED — AND IT FAILS ON THE BOOK'S OWN STATED BLOCKER.**
  Turnover (3.51x/yr) is the ONLY blocker the record holds against CAP2's adoption (2391). Every gated
  cell RAISES it: **3.88x to 17.94x/yr** at the live gross against 3.51x, worst at E = 20 (16.13x at
  d = 0.00), because the gate throws 204-230 switches over the sample and each one re-trades the whole
  risk sleeve. Even the filed headline cell costs +0.59x (U56) / +0.55x (B136).

  **RULE 8 IS THE SECOND, INDEPENDENT KILL.** (E, d) fitted on <= 2016-12-31 only, 2017-2026 read ONCE,
  64 picks. **49 of 64 land on `d = 1.00`, i.e. NO GATE.** 64 of 64 beat SPY's OOS Sharpe, but only
  26 of 64 beat the live book's, **14 of 64** the CAP2 anchor's, and **15 of 64** show a shallower OOS
  MaxDD than the anchor. Panels agree on (E, d) in 20 of 32 cells; both carry a full-sample 4b in 5 of
  32. Keep counts over all 640 rows: **4b 169, 4a 8** (7 of the 8 at 0 bps; the one 10 bps 4a passer,
  U56 conv S E = 100 d = 0.25, fails 4b on `L_CAGR` alone — the same asymmetry 2387 documented).

  **A CORRECTION TO THIS RUN, PUBLISHED.** The first execution of this script was WRONG and is
  recorded here rather than quietly fixed: `engine.backtest`'s own `shift(1)` leaves the first three
  return rows NaN until the first rebalance resets the held vector, and a cumulative equity product
  propagated that NaN forever, so the gate compared NaN to NaN and fired on **967 of 977 rebalances**
  at every E. The fix accumulates those pre-warm-up rows as zero and leaves the published return
  series engine-faithful; **gate G12 now asserts the reference curve is finite on all 4,710 rows** and
  would have caught it. Any future run that reads a book's own equity curve inside the runner needs
  G12. Conventions S and U agree throughout (4b 84/320 vs 85/320), so the recursive feedback the queue
  line worried about changes nothing material.

  **SCOPE / HONESTY.** Weekly, t+1, 10 bps headline with 0/25/50 also published; SMALL not priced (no
  4b pass exists there to keep or break — 0 of 128 in 2383). Survivorship (rule 9): U56 / B136 are
  CURRENT constituents held from 2008, so `L_CAGR` is the contaminated leg; the gated-vs-ungated
  contrast is same-tape and first-order immune. Script
  `research/backtests/2026-09-23_equity-curve-de-grossing-gate-on-the-capped-candidate_C.py`, memo
  `research/backtests/2026-09-23_equity-curve-de-grossing-gate_C.memo.md`, 7 LEADERBOARD rows.

## 2026-09-23 — idea 2387 (lane C): DOES A BREADTH CAP ON THE NUMBER OF NAMES DO WHAT THE 2% WEIGHT CAP DOES? **ANSWERED = NO. KILL OF THE BREADTH CAP AS THE WEIGHT CAP'S SUBSTITUTE OR IMPROVEMENT. ONE KEEP-CANDIDATE ON 4a, FILED NOT RECOMMENDED. NO RULES CHANGE.**

  **WHERE THIS COMES FROM.** Idea 2381 measured that idea 2322's standing KEEP-4b candidate (CAP2) is a
  pure DE-GROSSER: mean names held is 38.45 (U56) / 93.22 (B136) at EVERY per-name cap including INF, so
  the 2% cap never changes WHO is held, only how much NAV is at risk. The untested mirror is a cap on the
  COUNT: admit at most `N_max` of the band's IN names, ranked by distance above the 200d MA, each at
  `gross / min(N_in, N_max)`, residual to SHY. It separates "the pass comes from holding LESS" from "the
  pass comes from holding FEWER".

  **THE TEST.** Two tuned dials and no more: **`N_max` {10, 20, 30, 50, INF} and gross {0.75, 1.00}**.
  REPORTED, never selected on: the 2% WEIGHT cap {0.02 = CAP2's own, INF}, panels {U56, B136}, rungs
  {0, 10, 25, 50} bps, weekly, t+1, band 0.03, sweep SHY phi = 1.00, and the ranking statistic and its
  tie convention (tie census published: 0 of 4,450 days on U56). **160 published rows, 20 of 20 gates
  pass**, including two bit-identity anchors at 0.000e+00 (`N_max=INF` + 2% cap == an independent CAP2
  construction; `N_max=INF` + no cap == an independent uncapped construction, both panels, both gross), a
  no-lookahead gate at 0.000e+00, and external reproduction of the committed CAP2 U56 headline
  (11.62% / 1.2687 / -14.81%, OOS 12.77% / 1.3318, 3.51 turns/yr) to 3.95e-05.

  **THE ANSWER IS NO, AND IT IS NOT CLOSE WHERE THE CAP ACTUALLY BITES.** Both-panel 4b count by `N_max`
  (2 gross x 4 rungs, max 8): **10 -> 0/8, 20 -> 0/8, 30 -> 2/8, 50 -> 3/8, INF -> 3/8.** The best finite
  cap only TIES the uncapped count, and it ties by barely biting — mean names held 38.39 against 38.45 on
  U56. Every cap tight enough to change the book loses. The near-misses are one-panel and are published
  with their margins: B136 `N_max=20` (no weight cap) clears 4b at 16.33% / 1.0953 / -19.45% where U56
  `N_max=20` fails `L_DD` by -0.21 pp; B136 `N_max=30` (no weight cap) fails `L_DD` by **0.0018 pp**
  (-20.231404% against the -20.229572% cap), a hairline published, not waived.

  **THE STRUCTURAL REASON, ASSERTED NOT ASSUMED (gate G9).** Because the per-name weight divides by the
  HELD count, at `wcap = INF` the risk book's gross is **exactly `gross` on every day with `N_in > 0`, at
  every `N_max`** (max deviation 2.887e-15 over 20 cells). **The breadth cap RE-CONCENTRATES at constant
  gross; the weight cap DE-GROSSES at constant breadth.** They are opposites and they fail on opposite
  legs. Tightening the count alone buys CAGR with drawdown one for one — U56 g=0.75, `N_max`
  INF/30/20/10 runs CAGR 12.59% / 13.41% / 14.70% / **18.14%** against MaxDD -17.39% / -19.27% / -20.44%
  / **-21.01%** — and `L_DD` binds on every finite-cap 4b failure at `wcap=INF`. Compose the two caps and
  the failure flips to `L_CAGR`, because they de-gross twice: `N_max=10` + the 2% cap runs at book gross
  **0.199**. There is no `N_max` that substitutes for the weight cap.

  **ONE KEEP-CANDIDATE ON 4a — THE FIRST 4a PASSES THIS CAPPED FAMILY HAS EVER PRODUCED (18 of 160).**
  `N_max=10` + the 2% cap + the SHY sweep is, in words, **at most ten names at 2.00% each, at least 80%
  of NAV in SHY.** U56 / 10 bps **5.74% / 1.3412 / -7.52%**, halves **1.2990 / 1.3964** against live
  RULES v2's 1.2052 (1.2262 / 1.1897) at -12.06%; B136 6.37% / 1.3113 / -8.35%, halves 1.5323 / 1.1675
  against 1.0972. It is rule-8 reachable — **both IS choosers take `N_max=10` at 16 of 16 cells under the
  2% cap**, with OOS Sharpe above both the live book (1.3947 vs 1.2839 on U56) and CAP2 (1.3318). Memo:
  `2026-09-23_breadth-cap-on-the-number-of-names_C.memo.md`.

  **AND WHY IT IS FILED, NOT RECOMMENDED — WITH A CORRECTION TO THE RECORD.** It earns 5.74% / 6.37%
  against the live book's 8.65% / 7.96% and SPY's 15.23%: it beats the live book on Sharpe and drawdown
  while giving up **2.91 pp of CAGR**, and 4b fails on **`L_CAGR` ALONE** at every rung (-4.57 / -4.92 /
  -5.45 / -6.31 pp at 0 / 10 / 25 / 50 bps). Since 4a tests no return leg, a book at **19.9% mean equity
  gross** clears it by shrinking. **The record's standing "4a is unreachable for growth books" becomes
  "4a is reachable, but only by books that give up return"** — the exact asymmetry PROTOCOL rule 4b was
  added on 2026-09-04 to fix. A tight breadth cap also DELETES the gross dial (with the 2% cap on and
  `N_max <= 30`, the g=0.75 and g=1.00 rows are bit-identical), so adopting one would be two rule changes
  at once, which rule 6 does not permit in a week.

  **RULE 8 IS THE SECOND, INDEPENDENT KILL OF THE 4b CLAIM.** (`N_max`, gross) fitted on <= 2016-12-31
  only, 2017-2026 read ONCE, 32 picks. **22 of 32 take the TIGHTEST cap `N_max=10`** and 10 of 32 take
  INF — **nothing in between is ever picked.** 31 of 32 beat SPY's OOS Sharpe, but only **12 of 32** beat
  the live book's, **12 of 32** the `N_max=INF` anchor's, and only **5 of 32** carry a full-sample 4b
  pass. Keep counts over all 160 rows: **4b 45, 4a 18.**

  **SURVIVORSHIP (rule 9).** U56 / B136 are current-constituent lists held from 2008, so absolute levels
  are optimistic and `L_CAGR` is the most contaminated leg — which is the leg the 4a candidate fails, so
  that failure is if anything understated. A TEN-NAME book drawn from such a list is the most exposed
  construction in this record. SMALL is not priced (0 of 40-120 in ideas 2318/2322/2326/2343); B136
  carries an all-NaN `MMC` column and is a 135-name panel (idea 2332's defect, reproduced here).

## 2026-09-23 — idea 2347 (lane C): DOES A 52-WEEK CHANNEL GATE REACH THE 4b PASS THAT THE 200d MA BAND REACHES, AT MATCHED MEAN EXPOSURE? **ANSWERED = ON ONE PANEL YES, ON TWO NO. KILL OF THE DONCHIAN CHANNEL AS A REPLACEMENT FOR CLAUSE 2's MA BAND. NO NEW CANDIDATE, NO RULES CHANGE.**

  **WHERE THIS COMES FROM.** Every 4b-passing book in this record is gated by a band around a MOVING
  AVERAGE, and the record has swept only that band's DIALS: idea 2241 its two EDGES, idea 2318 its WIDTH,
  idea 2343 its MA LENGTH. Three dials, ONE construction. This run swaps the construction: a Donchian
  channel (IN on a new h-day high, OUT on a new h-day low, previous state in between) is hysteretic like
  clause 2 but uses no average anywhere. The idea's own rationale set the test: *if a gate with a
  completely different construction reaches the same 4b cell, the pass is a property of TREND-GATING; if
  only the MA band reaches it, the pass is a property of the MA.*

  **THE TEST.** Two tuned dials and no more: **channel length h {63, 126, 189, 252, 378} and gross
  {0.75, 1.00}**. REPORTED, never selected on: book {CAND = idea 2300's `RG100 + phi = 1.00`, DEGROSS =
  the live clause-2 accounting}, panels {U56, B136, SMALL}, rungs {0, 10, 25, 50} bps, weekly, t+1, sweep
  SHY, and the exposure scalers of section E. **408 published rows. 15 of 15 gates pass**, including G2
  (`ma_state` is `baseline.band_state` bit for bit), G3 (the DEGROSS/MA book IS `rules_v2_weights`),
  G10 (no day is both a new h-day high and a new h-day low) and EXTERNAL REPRODUCTION of idea 2300's
  committed U56 candidate: **12.5950% / 1.1934 / -17.3923%, OOS 13.8525% / 1.2397** at max|d| 3.04e-06.

  **HALF THE ANSWER IS YES, AND IT IS THE HALF THE RECORD DID NOT HAVE. THE 4b PASS IS NOT AN MA
  PROPERTY.** On U56 / CAND / gross 0.75, **DON126, DON189, DON252 and DON378 each clear 4b at ALL FOUR
  cost rungs** — one rung MORE than the incumbent MA band, which fails at 50 bps — while DON63 clears
  none (`L_DD`). h = 252, the 52-week channel of the idea's title, reads **12.38% / 1.0831 / -19.12%,
  OOS 13.22% / 1.1041 at 2.13 turns/yr** against the MA's 12.59% / 1.1934 / -17.39%, OOS 13.85% / 1.2397
  at 4.39. **A gate with no average in it reaches the cell.** The pass belongs to trend-gating.

  **THE OTHER HALF IS NO, AND IT DECIDES THE RUN: THE INCUMBENT'S PASS IS A TWO-PANEL PASS AND THE
  CHANNEL'S IS NOT.** On B136 the MA takes 3 of 8 cells and **every Donchian takes 0 of 8, every failure
  on `L_DD` ALONE**. Against the 0.60 x SPY cap of **-20.23%**: MA **-17.97%**, DON63 -20.51%,
  DON126 -20.95%, DON189 -21.29%, DON252 -22.17%, DON378 -23.33%. The channel buys its cheapness with
  drawdown, and on the wider panel drawdown is the binding leg. SMALL is 0 of 8 for every gate, the MA
  included — idea 2318's reading, reproduced not re-discovered.

  **AT MATCHED MEAN EXPOSURE THE MA GATE STRICTLY DOMINATES, BOTH WAYS THE MATCH CAN BE READ.** (i) Under
  CAND the books are ALREADY exposure-matched by construction — `RG100` re-grosses to `gross` whenever any
  name is IN, so mean equity share is **0.7305 (MA) against 0.7307 / 0.7314 / 0.7309 / 0.7322** for
  DON63..252 on U56, a ratio of **1.0000 to 1.0022**, and the same on B136. The comparison the idea asked
  for is available with NO rescaling: what differs is WHEN the gate is on, not how much it holds (breadth
  differs by at most 7%). (ii) Under DEGROSS, where exposure genuinely varies, the scaler is computed from
  exposure ALONE in BOTH directions and lands EXACTLY (residual 0.0000 on all 30 matched books, **0 clips**,
  IS-only scaler published beside it and agreeing to ~0.01). **The MA still wins at every h: U56 Sharpe
  1.2052 against 0.9894-1.1647; B136 1.0972 against 0.9825-1.0770.** Where the channel wins 4b cells it
  wins them by being CHEAPER, never by being a better gate.

  **RULE 8 IS DECISIVE: THE HONEST CHOOSER NEVER FINDS THE CELL THAT PASSES.** (h, gross) fitted on
  <= 2016-12-31 only, 2017-2026 read ONCE, two pre-stated IS choosers, over the Donchian-only pool and
  over the pool including the incumbent — **96 picks. 64 of 96 beat SPY's OOS Sharpe, but only 17 of 96
  beat the live book's and only 16 of 96 beat their own MA-GATED TWIN's**; 26 of 96 carry a full-sample
  4b pass. **On U56 / CAND, 0 of 16 picks land on DON126**, the one length whose full-sample CAGR beats
  the MA's: the choosers take **DON63** at 0 and 10 bps (OOS Sharpe **0.9812** against the MA twin's
  **1.2397**) and DON378 at 25 and 50 bps. **On B136 / CAND all 16 picks are DON378**, which carries no
  full-sample 4b pass at all. Pool ALL takes the incumbent MA gate only **4 of 48**. The pick distribution
  is bimodal at the ladder's ENDS (DON126 21, DON378 19, DON63 5, DON252 3, **DON189 0**) — the choosers
  never converge on the 52-week channel the idea was filed about.

  **A HARD DEFECT THE MA BAND DOES NOT HAVE.** Max per-name weight, U56 / CAND / 0.75: MA **15.00%**,
  DON126 12.50%, DON189 15.00%, **DON252 75.00%**, DON378 37.50%; at gross 1.00 **DON252 puts 100.00% of
  NAV into a single name**, and DON378 spends **121 days fully out**. Idea 2332 closed the single-name-draw
  objection but left concentration as the standing candidate's one open risk at 15.0%; the 52-week channel
  makes it five times worse. A gate that can become one name is not a rule constant, whatever its pass count.

  **WARM-IN, HANDLED NOT BURIED.** DON(378) is OUT before 379 closes exist. The headline window is the
  record's convention (index[260:], so the MA cell reproduces idea 2300 exactly); the SAME return series
  re-read on an EQUAL-STATE window (index[440:]) gives 42 of 288 4b passes against 37, and the **U56 CAND
  pass set is UNCHANGED** (MA Y, DON63 ., DON126/189/252/378 Y on both). Neither window is selected on.

  **BOTH KEEP PATHS OVER ALL 408 ROWS: 4b 37, 4a 15.** 4a is 15 at the 0 bps rung and **0 at 10, 25 and
  50 bps**, as in every prior run on this family. By panel U56 31 / B136 6 / SMALL 0; by book CAND 22/144,
  DEGROSS 15/264; by gate MA 11/108, DON126 8/60, DON189 7/60, DON252 7/60, DON378 4/60, **DON63 0/60**.

  **SCOPE.** Survivorship (rule 9) stands unchanged: U56, B136 and SMALL are current-constituent lists read
  from 2008, so every CAGR here is contaminated in the books' favour. Idea 2332's `MMC` all-NaN defect is
  re-published, not re-discovered: B136 remains a 135-priced-name panel. SMALL drops 54 names on the
  committed `max_1d_move >= 1.0` rule.

  **WHAT CHANGES: NOTHING.** RULES v2 stands and idea 2300's `RG100 + phi = 1.00` (with idea 2322's `CAP2`)
  remains the standing KEEP-4b candidate. **The one cell worth naming — U56 / CAND / DON126 / 0.75, 4b at
  all four rungs including 50 bps, 12.89% / 1.1800 / -18.77%, OOS 13.87% / 1.2003 at 3.18 turns/yr — is
  NOT filed as a candidate**: it fails B136 outright where the incumbent passes, it is Sharpe-dominated by
  the MA at matched exposure on both panels, and rule 8 picks it 0 of 16 times on the one panel it passes
  on. What the run DOES add to the record is a fact the MA-dial sweeps could not reach: **the 4b pass is a
  property of trend-gating, and the MA band's claim on it is that it is the CHEAPEST-DRAWDOWN member of
  that family, not the only member.**

## 2026-09-23 — idea 2328 (lane B): DOES A WEIGHT-DRIFT NO-TRADE BAND CUT THE CAPPED CANDIDATE'S 3.51x TURNOVER WITHOUT LOSING ITS 4b PASS? **ANSWERED = NO. KILL OF THE DRIFT BAND AS A TURNOVER DEVICE, PLUS A BY-PRODUCT KILL OF THE SEPARATION THE IDEA WAS FILED TO BUY. NO NEW CANDIDATE, NO RULES CHANGE.**

  **WHERE THIS COMES FROM.** Idea 2322's `CAP2` (idea 2300's `RG100 + phi = 1.00` plus a 2.0% per-name
  cap) runs at **3.51 turns/yr against the live book's 1.77**, and idea 2326 published 4a at 0 of 180 at
  25 and 50 bps across that family: the family's pass lives on the CHEAP cost rungs. A drift no-trade band
  (trade name i only when `|w_target_i - w_held_i| > d`, SHY absorbing the residual at phi = 1.00) was
  filed as the ONE device that lowers turnover WITHOUT changing the held set — i.e. as the instrument that
  separates "the book earns its costs" from "the book was never charged enough".

  **THE TEST.** Two tuned dials and no more: **drift width d {0, 0.0010, 0.0025, 0.0050, 0.0075, 0.0100,
  0.0125, 0.0175} of NAV and gross {0.75, 1.00}**. The top rung is deliberately held BELOW CAP2's 2.0%
  cap so a fresh entry is never mechanically blocked by construction. REPORTED, never selected on: book
  {CAP2, CAND}, panels {U56, B136}, rungs {0, 10, 25, 50} bps, weekly, band 0.03, t+1. **64 books x 4
  rungs = 256 published rows. 14 of 14 gates pass**, including G1 (at d = 0 the damped replica is
  bit-identical to `engine.backtest`, max|d| 1.4e-17) and EXTERNAL REPRODUCTION of both committed
  headlines: CAP2 U56 **11.62% / 1.2687 / -14.81%, OOS 12.77% / 1.3318, 3.51 turns/yr** (idea 2336) and
  CAND U56 **12.5950% / 1.1934 / -17.3923%, OOS 13.8525% / 1.2397** (ideas 2300 / 2332).

  **THE ANSWER: THE PREMISE IS FALSE. WHERE THE HELD SET IS UNTOUCHED THE DEVICE CUTS 12% OF TURNOVER,
  NOT 50%.** Held-set fidelity (the share of (day, name) cells whose IN/OUT state matches the undamped
  book) is published at every rung. On U56 it stays at **100.0000% out to d = 0.0075**, and over that
  whole range turnover falls only **3.51 -> 3.07 turns/yr (-12.3%)**. The deep cuts all sit where fidelity
  has broken: U56 d = 0.0175 is **-47.3% turnover at 82.43% fidelity**; B136 d = 0.0175 is **-76.9% at
  51.74%**. A book that matches the candidate on barely half its holding decisions is a DIFFERENT BOOK,
  not a cheaper one. **"Lowers turnover without changing the held set" is not available at any width that
  matters.**

  **THE MECHANISM, AND WHY ITS SIGN FLIPS BETWEEN PANELS.** The band's bite is set entirely by d against
  the per-name target `min(gross / N_in, cap)`. On U56 that target is pinned at the 2.0% cap, so no d on
  this ladder can block an ENTRY and only drifted-down EXITS are blocked: mean names held IN **RISES
  37.56 -> 43.43** and max per-name weight rises 2.74% -> 4.12%. On B136 the target is `0.75 / ~92 =
  0.82%`, below most of the ladder, so ENTRIES are blocked instead: names IN **FALLS 92.29 -> 54.69**.
  Same dial, opposite book, decided by panel width. That alone disqualifies it as a rule constant.

  **THE DECISIVE ARITHMETIC: THE GAIN IS NOT A COST REBATE.** U56 / CAP2 / gross 0.75, measured at the
  ZERO-cost rung where no rebate can exist: d = 0.0075 earns **+0.80 pp of CAGR** while the entire
  turnover saving is worth **+0.042 pp at 10 bps** — a factor of **19**. At d = 0.0100 it is +1.03 pp
  against +0.040 pp, a factor of **26**. The drift band is a RETURN device (it lets winners run between
  rebalances) wearing a cost device's clothes, so it **cannot** perform the separation it was filed to
  perform. That is this run's by-product KILL.

  **IT DOES RESCUE THE 50 bps RUNG — BY THE WRONG LEG.** U56 / CAP2 / 0.75 at 50 bps fails 4b at d = 0 on
  **`L_CAGR` alone** (10.07% against SPY's floor of 10.66%) and passes from d = 0.0075 up. The rescue is
  the drift-return, not the 0.04 pp rebate, and it is paid for in drawdown: MaxDD **-14.81% -> -15.95%**
  (d = 0.0100) -> **-19.11%** (d = 0.0175) and full-sample Sharpe **1.2687 -> 1.2449 -> 1.2242**. Buying a
  CAGR leg with drawdown is not what the idea asked for.

  **BOTH KEEP PATHS OVER ALL 256 ROWS: 4b 126, 4a 0.** By book CAP2 80/128, CAND 46/128; by panel U56
  83/128, B136 43/128; by gross 0.75 98/128, 1.00 28/128; by rung 36/35/33/22 at 0/10/25/50 bps. **4a is
  0 of 256**, as in every prior run on this family. The dominant binding leg on 4b failures is `L_DD`
  (28-31 at every rung), `L_CAGR` and `L_H2` joining only at 50 bps (11 and 13).

  **RULE 8 (d, gross fitted on <= 2016-12-31, 2017-2026 read ONCE): 20 OF 32 PICKS LAND ON THE LADDER'S
  TOP RUNG d = 0.0175 — THE ONE WHERE FIDELITY IS BROKEN.** Distribution **d0.0175 20, d0.0100 7,
  d0 5**; the IS choosers systematically walk to the endpoint. **32 of 32 picks beat SPY's OOS Sharpe**
  (U56 SPY OOS 15.45% / 0.8831; B136 15.26% / 0.8737) and all beat the live book's OOS CAGR, but only
  **15 of 32 beat the UNDAMPED book's own OOS Sharpe** and only **20 of 32** carry a full-sample 4b pass.
  On U56 / CAP2 the choosers take d = 0 at 3 of 8 and beat the undamped book at just **2 of 8** — i.e. on
  the panel the candidate actually lives on, an honest chooser buys the drift band and is not paid for it.

  **THE ONE CELL WORTH NAMING, AND WHY IT IS NOT A CANDIDATE.** B136 / CAP2 / 0.75 / d = 0.0175 reads
  **12.44% / 1.2601 / -17.49%, halves 1.49 / 1.12, OOS 13.09% / 1.2033 at 1.08 turns/yr** — 4b PASS at
  every one of the four rungs (the undamped book fails at 50 bps) and turnover BELOW the live book's 1.77.
  It is not filed as a candidate: at **51.74% held-set fidelity** it is a different strategy, its device is
  an entry floor in disguise (d = 0.0175 > `0.75 / 92`), which is idea 2326's already-priced minimum-weight
  family rather than a turnover device, and the SAME d on U56 moves the book the opposite way and LOWERS
  Sharpe. A dial whose sign is a function of panel width is not a rule.

  **SCOPE.** SMALL is not priced and the reason is stated rather than buried: ideas 2318 / 2322 / 2326 /
  2343 each published SMALL's 4b pass count at 0, so there is no pass there for a turnover device to keep.
  Survivorship (rule 9) stands unchanged: U56 and B136 are current-constituent lists read from 2008, so
  every CAGR here is contaminated in the books' favour. Idea 2332's `MMC` all-NaN defect is re-published,
  not re-discovered: B136 remains a 135-priced-name panel.

  **WHAT CHANGES: NOTHING.** RULES v2 stands. The standing candidate's 3.51 turns/yr is NOT reducible by
  this device, and the record should stop treating "high turnover" as a fixable property of this family —
  on U56 the turnover is the band's entry/exit traffic at a 2% cap, and nothing that leaves the held set
  intact can remove it.

## 2026-09-23 — idea 2332 (lane cloud): IS THE STANDING 4b CANDIDATE'S PASS A SINGLE-NAME DRAW? THE LEAVE-ONE-OUT DELETION CENSUS. **ANSWERED = IT IS A BOOK, NOT A DRAW. NO RULES CHANGE.**

  **WHERE THIS COMES FROM.** Idea 2300's standing candidate (`RG100 + phi = 1.00`) published exactly one
  risk of its own: CONCENTRATION — per-name weight 1.70% of NAV at the median on U56 but 15.0% on the
  worst day, when only 5 names are IN. Idea 2318, run earlier in this same sprint, CORRECTED the
  assumption that a wider band de-concentrates the book (U56 max per-name weight is non-monotone in the
  width), so the concentration question was still open. This census prices its sharpest form: does the
  4b pass DEPEND on any one name?

  **THE TEST.** Delete one universe member, re-price the WHOLE candidate on the surviving panel, ask
  whether it still clears 4b full-sample AND out of sample. Run on BOTH panels the incumbent passes on:
  **U56 (56 deletions) and B136 (136 deletions)**, gross {0.75, 1.00}, rungs {0, 10, 25, 50} bps.
  **384 books x 4 rungs = 1,536 published rows.** The deletion index is a CENSUS AXIS, not a tuned dial:
  every level is published and none is selected on, so **gross is the only tuned parameter** — one, under
  the cap of two. SMALL is NOT censused and the reason is stated in the open: idea 2318 published SMALL's
  4b pass count at 0 of 48, so there is no pass there for a deletion to break; its undeleted control is
  reported anyway (8.05% / 0.6563 / -35.11%, 4b FAIL).

  **THE ANSWER: 56 OF 56 AND 136 OF 136.** At gross 0.75 and 0, 10 and 25 bps alike, **every single
  deletion still clears 4b on both panels.** No deletion breaks the pass. The worst single deletion is
  NFLX: U56 **11.81% / 1.1372 / -17.52%, OOS 13.48% / 1.2215** against the undeleted control's
  12.59% / 1.1934 / -17.39%, OOS 13.85% / 1.2397 — i.e. it still clears every leg. The whole census spans
  dSharpe **[-0.0561, +0.0252]** and dCAGR [-0.79%, +0.30%] on U56, and dSharpe [-0.0328, +0.0136] on
  B136, so the larger panel is strictly less deletion-sensitive, exactly as `gross / N_in` weighting
  predicts. **The MEDIAN deletion is mildly POSITIVE** (+0.0025 Sharpe, +0.07 pp CAGR on U56): the typical
  member is a slight drag, not a carrier. The single-name-draw objection is CLOSED.

  **RULE 8 IS THE STRONGEST READ IN THE RECORD SO FAR. 192 OF 192.** With gross fitted on <= 2016-12-31
  per deletion and 2017-2026 read ONCE, **all 192 picks take gross 0.75 and all 192 beat SPY's OOS
  Sharpe.** Full-sample 4b at 56/56 and 136/136 at 0/10/25 bps. U56 at 10 bps: median pick OOS
  13.93% / 1.2414, **minimum OOS Sharpe 1.1793** against SPY's 0.8831; B136 median 12.31% / 1.1004,
  minimum 1.0795 against 0.8737. Both pre-stated IS choosers (C_ISSHARPE, C_ISCALMAR) agree at every
  cell. Unlike the width dial (idea 2318, 0 of 24 picks on the committed value) there is nothing here for
  an out-of-sample chooser to get wrong: gross 0.75 is what it picks every time.

  **THE CENSUS DOES NOT RESOLVE THE RISK IT WAS FILED AGAINST — IT MILDLY AGGRAVATES IT.** Deleting a
  name lowers `N_in`, and the candidate re-grosses by `gross / N_in`, so max per-name weight **RISES**
  under deletion: U56 control 15.00% -> deletions [15.00%, 18.75%]; B136 12.50% -> [12.50%, 15.00%]; at
  gross 1.00, 20.00% -> 25.00%. Turnover barely moves (U56 4.39 -> [4.32, 4.58] turns/yr). **"Not a draw"
  and "not concentrated" are different claims, and only the first is established here.** A ~15%
  single-name weight remains the candidate's open risk, and idea 2322's per-name cap (`CAP2`) remains the
  live route at it.

  **THE TWO SPECIAL MEMBERS, FLAGGED NOT HIDDEN.** SPY is both a panel member and the 4b benchmark; SHY
  is both a member and the sweep instrument. Deleting either removes it from the INVESTABLE set only
  (G10/G11 assert the benchmark series and the sweep leg survive). Dropping SPY at 10 bps / 0.75 reads
  12.67% / 1.2005 / -17.31%, dSharpe **+0.0071** — the candidate does not lean on holding its own
  benchmark. Dropping SHY reads 12.86% / 1.1822 / -18.06%, dSharpe -0.0112. Both still clear 4b.

  **SCOPE LIMIT, STATED RATHER THAN BURIED.** At 50 bps and at every gross = 1.00 cell the UNDELETED
  CONTROL already fails 4b, so those survivor counts (U56 50 bps 35/56; all gross = 1.00 cells 0/56 and
  0/136) measure a book that does not pass in the first place and are **not** evidence about deletion
  robustness. The census is informative only at the three rungs where the control passes.

  **4a: 0 OF 1,536**, against a fixed undeleted live comparand AND a deletion-matched live baseline
  (section G). Deleting a name never rescues 4a.

  **DATA DEFECT, CAUGHT BY A FAILING GATE.** G5 ("every deletion BITES") failed at 382 of 384 and the two
  inert cells name the cause: **`MMC` is an ALL-NaN column in the committed `data/prices_broad.csv`
  (0 of 4,708 rows priced)**, so deleting it is a no-op. **B136 is therefore a 135-name panel, and every
  committed claim in this record quoting it as 136 names overstates its breadth by one.** MMC is the only
  all-NaN column and no other column has fewer than 260 priced rows. The gate is left FAILING rather than
  relaxed; repairing the cache is a `cache_prices.py` job and is out of this run's scope.

  **SURVIVORSHIP (binding).** B136 and SMALL are CURRENT constituents of their screens. A leave-one-out
  census cannot repair that: it prices sensitivity to deleting a SURVIVOR, which is a strictly weaker
  question than sensitivity to adding back the names the screen already dropped. This limit is stated in
  the script's own docstring, not just here.

  **VERDICT: ANSWERED = BOOK.** The incumbent keeps its 4b status, strengthened by 192-of-192 rule-8
  agreement and unanimous deletion survival. Nothing in RULES.md, scan.py, bot.py or baseline.py is
  touched. Memo with exact RULES wording for a future Sunday review:
  `research/backtests/2026-09-23_MEMO_standing-4b-candidate.md`.

## 2026-09-23 — idea 2318 (lane cloud): DOES THE KEEP-4b CANDIDATE SURVIVE THE BAND-WIDTH LADDER, OR IS IT A 3% ARTEFACT? **ANSWERED = PLATEAU, NOT A RIDGE. NO NEW CANDIDATE, NO RULES CHANGE.**

  **WHERE THIS COMES FROM.** Idea 2300's standing candidate (`RG100 + phi = 1.00`: every name inside
  the 200d +/-3% band at `gross / N_in`, idle NAV swept to SHY) had every one of its cells priced at
  ONE band width, the live clause-2 constant c = 0.03. The re-gross scale `N / N_in` is a direct
  function of how many names the band holds IN, so c moves the book's concentration and its cash
  sweep together. Idea 2343 swept the MA LENGTH at c = 0.03; idea 2241 priced the two EDGES at
  c = 0.03. The WIDTH itself had never been read.

  **THE GRID. Two tuned dials and no more: c {0.00, 0.02, 0.03, 0.05, 0.08, 0.12} and gross
  {0.75, 1.00}.** Panels (U56 / B136 / SMALL), rungs {0, 10, 25, 50} bps, MA length 200, the weekly
  cadence, t+1 and the SHY sweep are REPORTED, never selected on. **36 books x 4 rungs = 144 rows**,
  13 of 13 gates pass, including G9's external reproduction of idea 2300's committed U56 headline to
  better than 1e-3 and G2's bit-identity of the c = 0.03 gate with `baseline.band_state`.

  **THE ANSWER: THE PASS IS A CONTIGUOUS INTERIOR PLATEAU.** U56 at gross 0.75, 10 bps clears 4b at
  **all six widths** — c0.00 11.91% / 1.1238 / -18.33%, c0.02 12.38% / 1.1697 / -17.43%,
  **c0.03 (live) 12.59% / 1.1934 / -17.39%, OOS 13.85% / 1.2397**, c0.05 13.07% / 1.1853 / -18.16%,
  c0.08 13.56% / 1.2080 / -19.31%, c0.12 14.34% / 1.2552 / -19.01%. SPY reads 15.23% / 0.8897 /
  -33.72%, so the DD cap is -20.23% and the CAGR floor 10.66%. B136 at gross 0.75 passes at 4 of 6
  (c0.00-c0.05) and fails c0.08 / c0.12 on `L_DD` alone. SMALL contributes **0 of 48** (the Sharpe
  legs, not drawdown) and every gross = 1.00 row in all 144 fails on `L_DD`. **The candidate is not
  width-fragile: c = 0.03 sits in the interior of its own pass set on both panels that pass.**

  **DEFECT 1 — c = 0.03 IS NOT THE LADDER'S OPTIMUM ON ANY PANEL.** Against the live cell (U56, 0.75,
  10 bps) the widest rung reads dCAGR **+1.75 pp**, dSharpe **+0.0618**, dOOS_Sharpe **+0.0591**,
  dMaxDD -1.62 pp — and it does it on **less than half the trading**: turnover falls monotonically
  4.39 -> 2.08 turns/yr and gate flips 1,745 -> 517. U56 / c = 0.12 / 0.75 clears 4b at all four cost
  rungs, the 50 bps rung included (13.40% / 1.1794, OOS 14.55% / 1.2208). **It is NOT promoted**: it
  fails 4b on B136 by 1.11 pp of drawdown (-21.34% against the -20.23% cap), so moving the book onto
  it would trade the incumbent's TWO-panel pass for a ONE-panel pass, and the 50 bps rung is a
  reported axis — selecting on it would be tuning.

  **DEFECT 2 — RULE 8 LANDS 0 OF 24 ON THE COMMITTED WIDTH.** With (c, gross) fitted on
  <= 2016-12-31 only and 2017-2026 read once, the distribution is **c0.12 17, c0.08 5, c0.02 2,
  c0.03 0, c0.05 0, c0.00 0**, gross 0.75 at 24 of 24. This is the mirror image of idea 2343's MA
  ladder, where the IS choosers took a shorter lookback and PAID for it: here they take a WIDER band
  and mostly GAIN out of sample — dOOS_CAGR **+0.75 / +1.74 / +1.91 pp** and dOOS_Sharpe
  **-0.0204 / +0.0862 / +0.1149** on U56 / B136 / SMALL against the incumbent cell. Picks beat SPY's
  OOS Sharpe at 16 of 24 and the live RULES v2 book's at 16 of 24; 10 of 24 pass 4b full-sample.
  **So the plateau says the incumbent width is not FRAGILE, and rule 8 says it is not what an honest
  out-of-sample chooser would have CHOSEN.** Those are different claims and both are published here.

  **CORRECTION TO THE IDEA'S OWN PREMISE.** 2318 was filed on the reasoning that c moves concentration
  and the cash sweep together. Only the sweep leg holds. U56 max per-name weight is **non-monotone**
  in c (18.75 / 15.00 / 15.00 / 15.00 / 18.75 / 18.75% along the ladder) and mean time-IN barely moves
  (0.710 -> 0.679), so widening the band buys **churn reduction at near-constant exposure**, not a
  less concentrated book. Concentration remains the candidate's open risk — which is what idea 2332's
  leave-one-out census, run next in this same sprint, was filed to price.

  **4a: 0 OF 144.** The candidate never clears 4a at any width; its drawdown is 5-6x the live book's.
  This reproduces the record's standing finding that 4a is unreachable for growth books.

  **SURVIVORSHIP (binding).** B136 (`universe_broad.json`) and the SMALL pool (665 priced sub-$2B
  names after the mandatory drop of 54 tickers with `max_1d_move >= 1.0`) are CURRENT constituents of
  their screens and are biased upward. Every B136 and SMALL figure above inherits that bias.

  **VERDICT: ANSWERED = PLATEAU.** The standing candidate keeps its 4b status unchanged and nothing in
  RULES.md, scan.py, bot.py or baseline.py is touched. The wider band is PARKED, not killed: the open
  question it leaves is whether a device that holds the c >= 0.08 turnover saving while capping
  drawdown back under -20.23% can pass on BOTH panels at once.

## 2026-09-23 — idea 2343 (lane C): IS THE KEEP-4b CANDIDATE A 200d ARTEFACT? THE MA-LENGTH LADDER. **ANSWERED = NO. THE PASS IS A PLATEAU, NOT A RIDGE. NO NEW CANDIDATE, NO RULES CHANGE.**

  **WHERE THIS COMES FROM.** Every 4b-passing book in this record — idea 2300's standing candidate
  (`RG100 + phi = 1.00`: every name inside the 200d +/-3% band at `gross / N_in`, idle NAV swept to
  SHY) included — is gated by a band around ONE moving-average length, L = 200 days, and L had
  never been swept. Idea 2241 priced the band's two EDGES and idea 2318 is sweeping its WIDTH c,
  both at L = 200; 2241's own entry lists "one MA length (200d)" as an honest limit. L sets how
  much of the past the gate averages and therefore how fast the book re-enters after a trough —
  exactly the channel the 4b CAGR floor binds on.

  **THE GRID.** **Two tuned dials and no more: L {100, 150, 200, 250, 300} and gross {0.75, 1.00}.**
  L = 200 IS the committed book, so one ladder spans it and its neighbours on both sides. Panels
  (U56 / B136 / SMALL), rungs {0, 10, 25, 50} bps, band c = 0.03, the weekly cadence, t+1 and the
  SHY sweep are REPORTED, never selected on. **30 books x 4 rungs = 120 published rows.**

  **THE ANSWER: ONLY THE TWO ENDS OF THE LADDER FAIL.** U56 at gross 0.75, 10 bps — L100
  11.54% / 1.0878 / -22.01% (4b FAIL on `L_DD`), L150 12.07% / 1.1557 / -17.77% PASS, **L200 (live)
  12.59% / 1.1934 / -17.39%, OOS 13.85% / 1.2397 PASS**, L250 12.59% / 1.1861 / -17.50% PASS, L300
  12.24% / 1.1341 / -17.91% PASS. SPY 15.23% / 0.8897 / -33.72%, so the DD cap is -20.23% and the
  CAGR floor 10.66%. B136 is the mirror image: L100 / L150 / L200 / L250 all pass and **L300 misses
  by 12 bps of drawdown** (-20.35% against -20.23%). The pass set is a CONTIGUOUS INTERIOR PLATEAU
  and both failures are `L_DD` alone. Turnover falls monotonically with L (U56 6.96 -> 3.81
  turns/yr) and so does max per-name weight (25.00% -> 12.50% at L = 250).

  **L = 200 IS NOT THE LADDER'S OPTIMUM.** `dOOS_Sharpe` against the live cell (U56, 0.75, 10 bps):
  -0.2506 / -0.1296 / 0 / -0.0416 / -0.0887 along L. L = 200 is the OOS Sharpe maximum on U56 but
  NOT on B136, where L = 250 wins (12.66% / 1.1204 against 12.29% / 1.0994). **U56 / L = 250 / 0.75
  is the only cell in all 120 rows clearing 4b at 50 bps** (10.84% / 1.0345 / -17.96%, OOS
  11.72% / 1.0518) — reported, not selected on; the 50 bps rung is a reported axis, so moving the
  book onto L = 250 would be tuning on it.

  **RULE 8 (L, gross fitted on <= 2016-12-31, 2017-2026 read ONCE). 0 OF 24 PICKS LAND ON L = 200.**
  Distribution **L150 15, L300 5, L100 3, L250 1, L200 0**. The IS choosers systematically take a
  SHORTER lookback than the committed one and pay for it out of sample: U56 at 10 bps the pick
  (L = 150) reads OOS **12.02% / 1.1101** against the incumbent's **13.85% / 1.2397** — -1.83 pp of
  OOS CAGR and -0.130 of OOS Sharpe. Picks beat SPY's OOS Sharpe at 15 of 24 and the live RULES v2
  book's at 4 of 24; 13 of 24 also pass 4b full-sample. **This is the run's honest caution: the
  plateau says the incumbent length is not FRAGILE, it does not say an out-of-sample chooser would
  have FOUND it.** L = 200 is a frozen convention that happens to sit near the top of its own
  ladder — a fact about the ladder, not evidence the chooser works.

  **BOTH KEEP PATHS. 4b 24, 4a 0 of 120.** By panel U56 13/40, B136 11/40, **SMALL 0 of 40 on both
  paths at every rung** (the same null 2322 and 2326 published for the cap and the floor); by rung
  8 / 8 / 7 / 1 at 0 / 10 / 25 / 50 bps. **Every 4b pass is at gross 0.75**; gross 1.00 fails
  `L_DD` at all 5 lengths on all 3 panels. Dominant binding leg on failures is `L_DD` (22-24 at
  every rung), then `L_CAGR` (5 -> 19 as costs rise). 4a at 0 repeats every prior run on this family.

  **THE WARM-IN QUESTION, HANDLED IN THE OPEN.** `band_state` is OUT before L closes exist, so
  L = 300 spends 39 days of the headline window forced all-out. Re-scoring the SAME return series
  on an equal-state window (index[360:], by which L = 300 has 60 days of live band state) moves 4b
  from 24 to **26 of 120**, with L200 6 -> 7 and L250 7 -> 8 and no verdict flipping against the
  long lengths. The headline window UNDERstates the long end; the ordering is not a warm-in artefact.

  **GATES 13 of 13.** G1 per-column replica == `engine.backtest` at **0.00e+00**. **G2
  `band_state_L(200)` == `baseline.band_state` at 0 differing cells** — the ladder's centre IS the
  live clause-2 object, not a re-implementation of it. G3 the L = 200 book == an independently
  constructed `RG100 + phi = 1` at 4.44e-16. G4 no leverage (max row sum 1.000000000 over 30 books).
  G5 the dial bites (mean time-IN 0.659 -> 0.713 on U56, 6 of 6 cells move). G6 SHY priced on every
  held row. G7 SMALL dropped 54 tickers at `max_1d_move >= 1.0`. G8 exactly two tuned parameters.
  **G9 EXTERNAL REPRODUCTION of idea 2300's committed U56 headline** (12.55% / 1.1896 / -17.39%,
  OOS 13.77% / 1.2332) read as 12.59% / 1.1934 / -17.39%, OOS 13.85% / 1.2397 — **max|d| 8.25e-04**,
  the price-cache vintage residual idea 2326 published, not a construction difference.

  **SURVIVORSHIP, PUBLISHED NOT BURIED.** U56 and B136 are current-constituent lists and SMALL is a
  current-screen panel, so rule 9 flatters the CAGR side of every row here. It applies equally along
  the ladder, so the L-COMPARISON is cleaner than any LEVEL. Other honest limits: one band width
  (c = 0.03), one cadence (W), one phase, one delay (t+1), one sweep instrument, one re-gross
  exponent (phi = 1.00); flat costs with no spread, impact or borrow, which bites hardest at the
  high-turnover short-L end; five lengths on 50-day spacing, so the plateau is established at that
  resolution and no finer.

  **NO RULES CHANGE. KEEP L = 200 FROZEN.** Nothing on the ladder beats the incumbent cell at the
  headline rung, rule 8 lands on it at 0 of 24, and the one more cost-robust rung (L = 250) is worse
  on OOS Sharpe and reachable only by selecting on a reported axis. `RULES.md` / `scan.py` /
  `bot.py` / `baseline.py` untouched. Script
  `research/backtests/2026-09-23_ma-length-ladder-on-the-4b-candidate_C.py`, memo
  `...C.result.md`, artefacts `.grid.csv` (120 rows) / `.exposure.csv` / `.equalstate.csv` /
  `.walkforward.csv` / `.gates.csv` / `.console.txt`.

## 2026-09-23 — idea 2336 (lane B): DOES THE STANDING 4b CANDIDATE BEAT A BETA-MATCHED STATIC SPY/SHY TWIN AT ITS OWN REALISED EXPOSURE? **ANSWERED = YES. KILL OF THE BETA-DRAW PREMISE. NO NEW BOOK, NO RULES CHANGE — THE STANDING CANDIDATE IS CONFIRMED AGAINST ITS OWN STRONGEST NULL.**

  **WHERE THIS COMES FROM.** Idea 2300 filed `RG100 + phi = 1.00` as the record's standing 4b
  candidate, idea 2322 improved it with a 2.0% per-name cap (CAP2) and idea 2326 failed to beat
  that cap from the breadth side. Meanwhile idea 955 answered that the 4b CAGR floor IS a beta bar
  (beta explains 96.3% of the CAGR spread along the gross ladder) and idea 1436 killed the beta
  band as "nothing more than a beta-matched exposure dial" — but BOTH were priced against the
  DE-GROSSED live book, never against the books the record is about to recommend for real capital.
  The honest null for a fully-invested, trend-gated, cash-into-T-bills book is a ZERO-PARAMETER
  static blend of SPY and SHY held at the candidate's OWN realised exposure, traded on the same
  weekly clock and charged the same costs.

  **THE DEVICE AND THE GRID.** **Two tuned dials and no more: matching convention m {MEAN_GROSS
  (same dollars in equities), OLS_BETA (same realised beta on SPY, solved by fixed point on the
  full drifted and costed book)} and gross g {0.75, 1.00}.** Panels (U56 / B136), rungs {0, 10, 25,
  50} bps, book family {CAND, CAP2}, cadence W, band 0.03, sweep instrument SHY, cap value 2.0%
  (INHERITED from 2322, not tuned) and fit window {FULL, IS} are REPORTED, never selected on.
  **170 published rows, 42 distinct books, 128 of the rows twins.** The null is given its BEST shot
  on the full-sample comparison (x fitted on the full sample, an advantage the candidate does not
  get); rule 8 fits x on <= 2016-12-31 only.

  **THE ANSWER: AT IDENTICAL BETA THE CANDIDATE EARNS +4.46 pp OF CAGR A YEAR.** U56 / 0.75 /
  10 bps. `CAP2` reads **11.62% / 1.2687 / -14.81%**, halves 1.3028 / 1.2457, **OOS 12.77% /
  1.3318**, beta 0.4044, turnover 3.51x/yr. Its OLS_BETA twin (x = 0.4117, realised beta matched to
  **9.5e-11**) reads **7.16% / 0.9958 / -14.02%, OOS 7.53% / 1.0114** -> **+4.46 pp CAGR, +0.2728
  Sharpe, -0.79 pp MaxDD, +0.3204 OOS Sharpe**. Its MEAN_GROSS twin (x = 0.6561, mean equity gross
  matched to 2.3e-04) reads 10.56% / 0.9280 / -22.65% -> **+1.06 pp CAGR, +0.3407 Sharpe, +7.84 pp
  MaxDD, +0.4011 OOS Sharpe**. The uncapped `CAND` cell (12.59% / 1.1934 / -17.39%, beta 0.4996)
  beats its beta twin (8.48% / 0.9620 / -17.43%) by +4.11 pp of CAGR **at a drawdown level to 0.04
  pp**. Paired circular block bootstrap (400 draws, block 63, seed 20260923) on the full-sample
  Sharpe gap: **t = 1.998 to 3.234, positive at 16 of 16 cells**, the weakest exactly on the
  2-sigma line — real, not overwhelming, on one tape.

  **THE MECHANISM, MEASURED — AND A FINDING ABOUT 4b ITSELF.** Over 128 twin rows the static blend
  clears 4b's drawdown leg at **40** and its CAGR leg at **75** and **BOTH TOGETHER AT 0**: moving
  exposure moves both legs along the same beta line, so no static x enters 4b's DD x CAGR box. The
  candidate enters it at 16 of 32. The converse is the sharper record finding: **4b's three Sharpe
  legs (L_H1, L_H2, L_OOS) are passed by the null at 128 of 128 rows** — a SPY/SHY blend beats
  SPY's Sharpe at every exposure — so those three legs carry NO information about skill, and every
  4b verdict in this record is decided by the joint DD-and-CAGR box alone. Any future 4b claim
  should be read that way.

  **RULE 8 (both dials fitted on <= 2016-12-31, 2017-2026 read ONCE).** 16 picks. The pick beats
  **BOTH** IS-fitted twins on OOS Sharpe **and** OOS CAGR at **12 of 16**; **U56 is 8 of 8**
  (C_ISSHARPE takes CAP2 g=0.75 at every rung, OOS 1.3318 against twins 0.9330 / 1.0210;
  C_ISCALMAR takes CAND g=0.75, OOS 1.2397 against 0.9173 / 0.9844). The 4 failures are **all B136
  at 25 and 50 bps**, on OOS CAGR against the MEAN_GROSS twin.

  **EVERY LOSS IN THE RUN IS A COST OBJECT.** At 0 and 10 bps the candidate beats its twin on all
  four axes (full Sharpe, full CAGR, OOS Sharpe, OOS CAGR) at **31 of 32** cells — the exception a
  -0.06 pp OOS-CAGR hairline; at 25 and 50 bps that falls to **16 of 32**. Turnover is 3.51-6.32x/yr
  against the twin's 0.02-0.44x. This family's failure mode is unchanged from 2322 and 2326: cost,
  not concentration, and now demonstrably not beta.

  **BOTH KEEP PATHS: 4b 16, 4a 0 of 170** (CAND 6/16, CAP2 10/16, live RULES v2 0/8, SPY 0/2,
  TWIN_MEAN_GROSS **0 of 64**, TWIN_OLS_BETA **0 of 64**).

  **GATES 37 of 37**, including EXTERNAL REPRODUCTION of both committed comparands against idea
  2326's re-read: idea 2300's U56 candidate at 12.5950% / 1.1934 / -17.3923%, OOS 13.8525% / 1.2397
  (max|d| **4.98e-05**) and idea 2322's CAP2 cell at 11.6230% / 1.2687 / -14.8091%, OOS 12.7739% /
  1.3318 (**4.14e-05**); the residual to the ORIGINAL 2300/2322 commits is 6.5e-03 / 7.5e-03, the
  same price-cache vintage gap idea 2326 published. G1 de-gross replica == `baseline.rules_v2_weights`
  at 0.00e+00; G2 replica == `engine.backtest` at 0.00e+00; G3 no leverage at any cell (max row sum
  exactly 1.000000000); G6/G7 the twins' exposure and beta matched to 2.4e-05..2.3e-04 and
  7e-12..9.5e-11; G10 the IS fit's last row is 2016-12-30; G11 the 2.0% cap binds exactly.

  **RESIDUE, not a rules change (rule 6; RULES.md, PROTOCOL.md, scan.py, bot.py and baseline.py
  untouched).** (1) The KEEP memo is a CONFIRMATION of idea 2322's, with the same clause-4 wording
  (`min(0.75 / N_in, 0.02)` of NAV, residual in SHY), still FILED and NOT ADOPTED — adoption is two
  changes at once and needs >= 8 weeks of live tracking under PLAN Tier 3. (2) **SURVIVORSHIP (rule
  9) BITES ON THIS RUN'S HEADLINE and is published, not buried:** U56 and B136 are current-constituent
  lists held from 2008 while the twin holds survivorship-free SPY, so the CAGR side of the gap is
  contaminated IN THE CANDIDATE'S FAVOUR and +4.46 pp is not a live expectation; the Sharpe and
  drawdown sides are less exposed but not immune. (3) One tape, 17.7 years, one QQQ-favourable
  regime; only 2020 and 2022 are real stress tests. (4) SMALL was not priced here — 2322 and 2326
  already published it as 0 of 120 on both paths.
  Script: `research/backtests/2026-09-23_beta-matched-static-twin-for-the-standing-candidate_B.py`,
  memo `research/backtests/2026-09-23_beta-matched-static-twin-for-the-standing-candidate_B.memo.md`.

## 2026-09-22 — idea 2326 (lane cloud): DOES A MINIMUM BREADTH FLOOR ON N_in BEAT THE PER-NAME CAP? **ANSWERED = NO. KILL OF THE PREMISE. NO RULES CHANGE, NO NEW CANDIDATE.**

  **WHERE THIS COMES FROM.** Idea 2300's standing 4b candidate (`RG100 + phi = 1.00`: every name
  inside the 200d +/-3% band at `gross / N_in`, idle NAV swept to SHY) carries one published risk,
  CONCENTRATION — 15.0% in a single name on the worst day of U56. Idea 2322 fixed that from the
  NAME side with a 2.0% per-name cap and cleared 4b on both large-cap panels. 2326 prices the
  mirror fix from the DAY side, and its filed rationale was explicit: a floor "keeps the
  candidate's full re-gross on the 99% of days where breadth is healthy and spends nothing there,
  so if it holds the 4b pass it is the cheaper of the two fixes."

  **THE DEVICE AND THE GRID.** `if N_in < m: w_i = gross / N_t` (fall back to the de-grossed live
  book) `else: w_i = gross / N_in`; idle NAV -> SHY at phi = 1.00 either way. **Two tuned dials and
  no more: m {1, 3, 5, 8, 12, 20, INF} and gross {0.75, 1.00}.** m = 1 IS the candidate (gate G2,
  4.4e-16) and m = INF IS the de-grossed live book with the sweep attached (G3, 7.8e-16), so one
  ladder spans the two known books. Panels (U56 / B136 / SMALL), rungs {0, 10, 25, 50} bps, the
  weekly cadence, band 0.03 and the sweep instrument are REPORTED, never selected on. Idea 2322's
  cap book (CAP2) and the floor-plus-cap family (FLOORCAP, cap value INHERITED from 2322, not
  tuned) are computed and published as reference books, never selected on, never a dial.
  **90 books x 4 rungs = 360 published rows.**

  **THE ANSWER: THE FLOOR HOLDS THE PASS AND LOSES THE COMPARISON.** Every floor rung except
  m = INF keeps the candidate's 4b pass on U56 and B136. But at the live gross (U56, 0.75, 10 bps)
  the best rung, m = 20, reads **11.91% / 1.2389 / -15.36%, OOS 12.93% / 1.2967**, max per-name
  weight 3.75%, **turnover 4.49/yr**, against the cap's **11.62% / 1.2687 / -14.81%, OOS 12.77% /
  1.3318**, max weight **2.00%**, **turnover 3.51/yr**. Per point of CAGR given up against the
  candidate the cap buys **0.078 Sharpe** and the floor **0.066**, and the floor ends with half
  again the concentration.

  **THE MECHANISM, MEASURED NOT ASSERTED — the premise fails on its own terms.** On U56 the floor
  **never binds at all at m <= 5** (min N_in over the scored window is 5, median 42), so the
  candidate's 15.00% single-name weight survives m = 1 / 3 / 5 UNCHANGED: the dial is inert
  exactly where the concentration lives. It binds on 1.01% / 3.73% / 10.09% of days at m = 8 / 12
  / 20 (B136 m=20: 1.93%; SMALL m=20: 0.13%), and because it SWITCHES WEIGHTING SCHEME on those
  days it **raises** turnover from 4.39 to 4.49-4.58 turns/yr, where the always-on cap **lowers**
  it to 3.51. "Spends nothing in normal breadth" is true and is the defect, not the virtue.

  **RULE 8 (m, gross fitted on <= 2016-12-31, 2017-2026 read ONCE).** 24 picks. **0 of 24 land on
  m = 1.** Picks beat CAP2's OOS Sharpe at 9 of 24, its OOS CAGR at 6 of 24, and **BOTH at 0 of
  24**. **9 of 24 sit on the m = INF endpoint** — the chooser walks all the way back to the
  de-grossed book — including every SMALL pick at every rung. 12 of 24 also pass 4b full-sample.

  **BOTH KEEP PATHS.** 4b 116, 4a 12 of 360. By family FLOOR 41/168, FLOORCAP 65/168, CAP2 10/24;
  by panel U56 73/120, B136 43/120, **SMALL 0 of 120 on both paths at every rung** (the same null
  2322 published for the cap). Every 4a pass is the m = INF de-grossed book and **4a is 0 of 180
  at 25 and 50 bps**. Dominant binding leg on 4b failures is `L_DD` (45 at every rung), then
  `L_CAGR` (21 -> 64 as costs rise).

  **BY-PRODUCT: THE FLOOR IS REDUNDANT ON A CAPPED BOOK.** FLOORCAP at m = 1/3/5 is bit-equal to
  CAP2, and at m = 8/12/20 the whole family moves by <= 0.13 pp of OOS CAGR and <= 0.003 of Sharpe
  (12.77%/1.3318 -> 12.64%/1.3315). A breadth floor added to a capped book does not earn its
  parameter.

  **GATES 14 of 14**, including EXTERNAL REPRODUCTIONS of both committed comparands: idea 2300's
  U56 candidate to **8.25e-04** (read 12.59%/1.1934/-17.39%, OOS 13.85%/1.2397) and idea 2322's
  U56 cap-2.0% cell to **9.44e-04** (read 11.62%/1.2687/-14.81%, 1.3028/1.2457, OOS 12.77%/1.3318);
  both residuals are the price-cache vintage, not a construction difference. G1 replica ==
  `engine.backtest` at 0.00e+00; G4 no leverage; G5 binding-day share monotone at 6 of 6 cells;
  G6 SHY priced on every held row; G7 SMALL dropped 54 tickers at `max_1d_move >= 1.0`.

  **SURVIVORSHIP, PUBLISHED NOT BURIED.** U56 and B136 are current-constituent lists and SMALL is
  a current screen of sub-$2B names (665 after the drop rule), so every absolute CAGR here — and
  therefore every 4b verdict — is optimistic. The floor-vs-cap comparison this entry turns on is a
  same-names, same-days difference and is far less exposed. Script:
  `research/backtests/2026-09-22_minimum-breadth-floor-vs-per-name-cap_cloud.py`.

## 2026-09-22 — idea 2315 (lane cloud): WHEN DOES THE BAND GATE PAY FOR ITSELF? **ANSWERED = IN A MINORITY OF YEARS, AND THE SAVING IS CRISIS-CONCENTRATED. NO RULES CHANGE, NO NEW CANDIDATE.**

  **THE QUESTION.** RULES v2 clause 2 gates every name on its own 200d +/-3% band and clause 4
  leaves the gated weight in cash. The record has only ever scored that trade in AGGREGATE (full
  sample, halves, OOS). This run scores it YEAR BY YEAR against the SAME BOOK WITH CLAUSE 2
  DELETED (`gross / N_t` on every priced name, every day — identical names, gross, cadence,
  execution and cost rung), and asks in how many calendar years the gate earns its keep.

  **THE PRE-DECLARED PRICE, stated before any number was read.** Per calendar year y:
  `DRAG_y = ret_UNGATED_y - ret_GATED_y`; `SAVED_y = mdd_GATED_y - mdd_UNGATED_y` (within-year
  MaxDD, both negative, so + = the gate saved drawdown); worth its price iff
  `lam * SAVED_y >= DRAG_y`, with **lam = 1.0** (one pp of drawdown avoided buys one pp of return
  given up) as the headline and the ladder {0.5, 1, 2, 3} published in full.

  **THE GRID.** 168 published rows = 14 books x 3 panels (U56 / B136 / SMALL) x 4 cost rungs
  {0, 10, 25, 50} bps. **Two tuned dials and no more: band width c {0.00, 0.02, 0.03 live, 0.05,
  0.08, 0.10} and gross {0.75, 1.00}.** Panels, rungs and the weekly cadence are REPORTED, never
  selected on.

  **THE ANSWER.** At the U56 live cell (c = 0.03, gross 0.75, 10 bps) the gate is worth its price
  in **6 of 18 calendar years** — 4 / 6 / 10 / 11 of 18 at lam = 0.5 / 1.0 / 2.0 / 3.0. Total drag
  paid **+85.59%** (mean +4.75%/yr) against total within-year drawdown saved **+64.39%** (mean
  +3.58%/yr). The gate COSTS return in **16 of 18 years** and adds it in exactly two (2018, 2022).
  **2022 (+11.00%), 2020 (+10.47%) and 2009 (+8.59%) supply 46.7% of every point of drawdown it
  ever saved** — so the queue's own characterisation ("a device that earns its keep in 3 of 18
  years is a crash hedge priced as a strategy") is CONFIRMED, not refuted. Mechanism, measured not
  asserted: summed over all years the daily gated-minus-ungated difference is **+397.9% on days
  the ungated book fell** and **-478.7% on days it rose**. The year-level count is a BAND-WIDTH
  object and not a gross object — identical at gross 0.75 and 1.00 on all three panels: U56
  5/5/6/5/5/7 of 18 and B136 5/5/5/5/4/4 of 18 across c = 0.00..0.10, SMALL 6-8 of 16.

  **BOTH KEEP PATHS.** 4b 34, 4a 8 of 168; **all 8 4a passes sit at the ZERO-cost rung, so 4a is
  0 of 126 at 10/25/50 bps**. All 34 4b passes are gated books at gross 1.00 — the family already
  committed by ideas 2296/2300, reproduced in place — so this run files **no new candidate**. The
  UNGATED book is **0 of 24 on both paths**, failing on `L_DD` alone (g0.75 MaxDD -22.53% against
  the -20.23% cap); every gated-0.75 row fails on `L_CAGR` alone. At the live cell the gate buys
  **+0.08 Sharpe and 10.5 pp of MaxDD for 4.6 pp of CAGR**.

  **RULE 8 (dials fitted on <= 2016-12-31, 2017-2026 read ONCE).** 24 picks. **0 of 24 land on the
  live cell**; every pick takes gross 1.00 and a WIDER band (c = 0.10 at 14 of 24). The picks beat
  the ungated book's OOS Sharpe at **14 of 24** — a coin flip once the width must be chosen
  without hindsight — and lose its OOS CAGR at **24 of 24**. OOS-only ledger at the live cell:
  worth its price in **3 of 10 years** (drag +44.63%, saved +37.52%).

  **GATES 11 of 11.** G7 externally reproduces RULES.md's committed v2 acceptance row
  (8.66%/1.2056/-12.05%, halves 1.2259/1.1908, OOS 1.2851) to max|d| **1.16e-04**; G1 the
  per-column replica equals `engine.backtest` at 0.00e+00; G8 the year partition is exhaustive
  (|d| 2.8e-14 over 18 years); G2 the band dial bites; G3 the ungated comparand carries no band
  dependence; G4 no leverage; G6 SMALL dropped 54 tickers at `max_1d_move >= 1.0`.

  **CAVEATS, PUBLISHED NOT BURIED.** The 260-row warm-up puts the first scored day at 2009-01-13,
  so **the 2008 leg of the GFC is outside this sample** and the gate's best crisis is understated
  — the concentration finding is conservative. U56/B136 are current-constituent lists and SMALL is
  a current screen: absolute CAGRs are survivorship-optimistic, while the gated-minus-ungated
  difference this entry is about is same-names, same-days. Within-year MaxDD splits any multi-year
  drawdown across its calendar years by construction.

  **WHAT THIS DOES NOT SAY.** It is not an argument to remove the gate: the gate's Sharpe and
  MaxDD case (the basis on which v2 was accepted under 4a) is untouched and reproduced here to
  1.16e-04. It says the CAGR the gate spends is spent every year while the drawdown it buys
  arrives in three, and that any future claim resting on the gate's average-year value should
  quote this ledger. Script:
  `research/backtests/2026-09-22_band-gate-year-by-year-decomposition_cloud.py`.

## 2026-09-22 — idea 1062 (lane C): IS THE D-vs-W MARGIN AT 10 bps RESOLVABLE AT ALL? **ANSWERED IN TWO PARTS — (A) YES ON THE CELL IT WAS PUBLISHED ON: the margin is SIX of DAILY's TWELVE books, decisive under a mechanism-clustered bootstrap, and the crossing is bracketed to (5, 7.5] bps. (B) KILL OF THE GENERAL CLAIM: it is decisive at 14 of 144 cells, 8 of them the SAME U56/gross-0.75 cell, it does not exist at either flanking gross rung, and on B136 it is not a cost object at all. NO RULES CHANGE.**

  **WHERE THIS COMES FROM.** Idea 1059 found PROTOCOL's 10 bps rung decisive at exactly one
  cadence boundary: between 0 and 10 bps DAILY's 4b pass rate falls 0.833 -> 0.333 while WEEKLY
  does not move, and at 25 bps D is 0.000. 1062 asks whether that margin is bigger than its own
  sampling width, given that D's cell carries a TWELVE-book denominator. (Standing defect 932:
  two '## Open' lines carry the label 1062. This run answers the one at the smaller file offset;
  the other, `is-the-QUARTER-END-REBALANCE-PENALTY-...`, is untouched and stays OPEN.)

  **THE GRID.** 1,320 distinct books x 8 fine cost rungs = 10,560 published rows: 2 panels
  (U56, B136) x 6 mechanism arms x 3 gross x the cadence's own phase family plus the canonical
  period-end; M and Q carried at gross 0.75 for continuity with 968/1059. **Two tuned dials and
  no more: the COST-RUNG LADDER {0, 2, 5, 7.5, 10, 15, 25, 50} bps — the queue's fine ladder plus
  PROTOCOL's own rungs, so 1059's cells are reproduced IN PLACE rather than interpolated — and
  the DENOMINATOR {DEN_FULL = 1059's 6 x (P+1); DEN_CANON = the canonical period-end alone, n=6
  MATCHED across cadences; DEN_PHASE = the phase members alone}.** Panel, gross {0.50, 0.75,
  1.00} and the 6 arms are reported, never selected on.

  **GATES — 9 OF 10, AND THE ONE FAILURE IS NAMED, NOT WAIVED.** G1 the outside-cost runner is
  `engine.backtest` at the NEW rungs 7.5 and 15 bps (max|dret| **1.39e-17**). G2 BAND03 is
  `rules_v2_weights`/gross EXACTLY (0.00e+00). G3 cross-run CAND20 weekly 12.77% / 1.0623 /
  -18.31% against committed 12.66% / 1.0921 / -18.31%. **G5 reproduces 1059's committed 4b
  pass-rate profile to 4.55e-04** — U56@10bps 0.333/0.833/0.205/0.044 and B136@10bps
  0.000/0.028/0.000/0.000, both exact. G6 phase partition, G9 cost monotonicity 1,320 of 1,320,
  G10 the ladder contains 1059's rungs, G11 the 0 bps rung charges nothing. **G4 FAILS**: SPY OOS
  CAGR reads 0.1529 against 1059's committed 0.1521 (3.78e-03, against a 5e-4 tolerance).
  **G4b isolates it only PARTLY**: truncating this tape to 1059's own last date (2 extra sessions)
  shrinks the residual to 2.89e-03 but does NOT close it, so the channel is the price-cache
  vintage PLUS a revision of the committed closes. The gate keeps its original verdict.

  **(A) THE CROSSING, AND THE PRE-DECLARED PREDICTION.** Declared before any number: a pure cost
  object is ZERO at 0 bps and grows in c; a margin already non-zero at zero cost is not a cost
  object at all. On U56 / gross 0.75, M(c) = pass4b(W) - pass4b(D) reads **0.0000 / 0.0000 /
  0.0000 / +0.1667 / +0.5000 / +0.8333 / +0.2222 / 0.0000** across 0/2/5/7.5/10/15/25/50 bps —
  **exactly zero at three consecutive rungs**, so the prediction HOLDS and the alternative is
  rejected on this cell. c* = **5.0 bps**, bracket **(5.0, 7.5]**, and that bracket is
  **IDENTICAL on all three denominators**. Mechanism, measured not asserted: realised turnover
  D **22.43** vs W **9.04** turns/yr (2.48x), a differential drag of **13.39c bp/yr = 134 bp/yr
  at 10 bps**. The FIRST binding leg on every dying D book is **L_H1**, not L_CAGR — the rung
  eats the first half before it eats the CAGR floor, which is the opposite of the live band
  book's own CAGR-floor profile.

  **(A) RESOLVABILITY — THE QUEUE'S FALSIFIER READS FALSE HERE.** Two rulers, both published,
  neither selected: a naive Wilson interval at the published denominator, and a
  **MECHANISM-CLUSTERED bootstrap** (2,000 draws, seed 106200) that resamples the 6 mechanism
  ARMS and carries each arm's whole phase family at BOTH cadences together — because the P phase
  members of one mechanism are the SAME rule started on different days, so the honest cluster is
  6, not 12 or 36. At U56 / gross 0.75 / 10 bps, M = **+0.5000 = 6.00 of D's 12 books**, clustered
  95% CI **[+0.1667, +0.8333]**, decisive under BOTH rulers; at 15 bps M = +0.8333, CI [+0.5000,
  +1.0000]. The queue's own falsifier ("if the width spans the whole 0-25 bps range, 968's weekly
  headline is a one-book-margin claim") therefore reads **FALSE** on the cell 968 published.

  **(B) AND IT IS ONE CELL.** The margin is decisive at **14 of 144** (panel x gross x denominator
  x rung) cells, and **8 of those 14 are the same U56/gross-0.75 cell** read at 10/15/25 bps under
  three denominators. **GROSS, a dial this run only REPORTS, decides it**: on U56 the 4b pass rate
  is **0.000 / 0.000 at every one of the 8 rungs at gross 0.50** (there is no margin to resolve)
  and **pinned at 0.167 / 0.167 from 0 through 25 bps at gross 1.00** (cost-insensitive; D never
  falls behind). On **B136 the margin is NON-ZERO AT ZERO COST at every gross** (+0.1667 / +0.1389
  / **-0.0278** at 0.50 / 0.75 / 1.00 — the last one NEGATIVE, i.e. DAILY ahead), so on that panel
  it fails the pre-declared cost-object signature outright, and it is decisive at 0 of 8 rungs at
  10 bps. **DENOMINATOR, this run's second tuned dial, moves the crossing NOWHERE**: DEN_FULL,
  DEN_CANON (matched n=6 for both cadences, which removes the 12-vs-36 asymmetry the queue
  suspected) and DEN_PHASE give the identical bracket and the identical M at every rung on
  U56/0.75. It moves only the margin's PERSISTENCE past 15 bps (at 25 bps DEN_CANON reads
  M = 0.0000 against DEN_FULL's +0.2222).

  **BOTH KEEP PATHS AT EVERY GRID POINT.** 4a **17**, 4b **688**, **BOTH 0 of 10,560** book-rungs;
  restricted to the D/W pair this idea is about, 4a 17, 4b 345, **BOTH 0 of 2,304**. All 17 4a
  passes are ONE object — `BAND03`, the live RULES v2 mechanism itself, on B136 at weekly phase 1
  (gross 0.50 and 0.75, all 8 rungs) plus phase 3 at 50 bps: a rebalance-PHASE offset of the live
  book, prior art under idea 914's offset-spread clause, recorded and **NOT promoted**. Binding
  4b legs over the 9,872 failures: **L_DD 0.812**, L_H2 0.275, L_CAGR 0.256, L_OOS 0.175, L_H1
  0.055. `BAND03` clears 4b at 0 of 8 rungs at either cadence on U56 (L_CAGR binds everywhere),
  so the live book's own arm contributes nothing to the margin.

  **RULE 8 — CADENCE CHOSEN ON <= 2016-12-31 ONLY, 2017-2026 READ ONCE, 144 GRID POINTS.**
  **C_ISSHARPE picks W at 144 of 144** (mean IS margin W-D +0.1994) and is bit-identical to
  **C_FROZEN = W**, the zero-parameter incumbent: the fitted chooser buys NOTHING. C_ISLEGS picks
  W at 131 of 144 and is strictly worse. Both C_ISSHARPE and C_FROZEN name the OOS-better cadence
  at **132 of 144 (0.917)**; C_ISLEGS at 121 of 144 (0.840). Mean OOS: C_ISSHARPE / C_FROZEN
  **12.26% / 1.0005 / -18.63%**, C_ISLEGS 12.06% / 0.9855 / -18.88%, against live RULES v2 OOS
  **8.56% / 1.1775 / -12.16%** and SPY OOS **15.27% / 0.8744 / -33.72%**. Every chooser LOSES to
  the live book on OOS Sharpe at **144 of 144** grid points (beats-live rate 0.000) and to SPY on
  OOS CAGR; 4b-OOS rate 0.181. **KILL for capital.**

  **WHAT THIS CHANGES.** 968/1059's "weekly beats daily, and 10 bps is the rung that decides it"
  survives as a statement about **U56 at gross 0.75** and is decisively measured there — it is not
  a one-book artefact and it is not a denominator artefact. It does NOT survive as a cadence law:
  the same ladder at gross 0.50 and 1.00, and the whole of B136, show no cost-driven margin at
  all. Any future claim of the form "cadence X beats cadence Y at rung c" must state its GROSS,
  because gross is the dial that decides whether the rung bites. No memo, no RULES change; RULES
  v2 stays at weekly, which is what both the frozen and the fitted chooser pick anyway.

  **SURVIVORSHIP (rule 9).** U56 and B136 are current-constituent panels. The bias is common to
  both cadences and cancels in the MARGIN, but it flatters both the CAGR floor and the DD cap
  against SPY, a real index, in every absolute figure above.

## 2026-09-22 — idea 1472 (lane C): DOES U56 H = 142 SURVIVE A DE-GROSS TWIN AND A c SWEEP, OR IS IT THE BAND AGAIN? **ANSWERED IN TWO PARTS — (A) IT IS *NOT* THE SCALAR: THE FIRST DEVICE IN THIS RECORD TO BEAT ITS OWN CAGR-MATCHED DE-GROSS TWIN ON *BOTH* AXES AT THE LIVE RUNG, AND THE MECHANISM IS BETA *ORDERING*. (B) KILL OF THE GENERAL LAW AND PARK OF THE CANDIDATE: THE SIGN IS SET BY (PANEL, H), THE TWIN CLEARS 4b IN EXACTLY THE SAME 55 OF 150 CELLS WITH 0 FLIPS, 4a IS 0 OF 150, AND RULE 8 REACHES IT AT 0 OF 4 CHOOSERS. NO RULES CHANGE.**

  **WHERE THIS COMES FROM.** Idea 1461 refined 1444's min-hold ladder and incidentally published
  ONE KEEP-4b candidate — the beta-tilted band book on U56 at H = 142, c = 0.50 — which passes 4b
  only WITH the band (its own c = 0 anchor misses the DD leg by -1.15 pp). Six consecutive
  2026-09-19 runs had found every OTHER drawdown-buying device in this record beaten at MATCHED
  CAGR by a plain de-gross, i.e. re-discovering one scalar — exposure. 1472 asks whether the beta
  band is the seventh, or the first exception.

  **THE GRID.** 150 cells (3 panels {U56, B136, SMALL} x H {126, 142} x c {0.00, 0.25, 0.50, 0.75,
  1.00} x cost {0, 5, 10, 25, 50} bps), all published, plus 480 rank-permutation books. **Two tuned
  dials and no more: H and c**; panel, cost rung and cadence (W) are reported, never selected on.
  The rule is 1429/1444/1461's verbatim: hold the N = 20 names the live composite selects under a
  min-hold H, rank them by trailing 126d beta to SPY ascending, `w_i = (G/n)(1 + c*z_i)` with
  `z_i = 1 - 2(rank_i - 0.5)/n` summing to zero exactly, G = 0.75, lowest beta on the cap side.

  **TWO PRE-REGISTERED TWINS.** **TWIN-D** (the record's convention): that H's own c = 0 anchor
  scaled by a CONSTANT k so its NET CAGR equals the band cell's at the SAME cost rung — same names,
  same days, only exposure differs. **TWIN-P**: the IDENTICAL weight multiset assigned in a
  seed-drawn RANDOM order — same dispersion, same gross, ZERO beta information, 20 seeds.

  **GATES — 15 of 15 PASS.** G1 cross-script replay of idea 1461's two committed U56 cells to
  **1.94e-04** (the rounding of its 4-dp publications): anchor 15.80% / 1.1537 / -19.13%, candidate
  15.47% / 1.2102 / -19.47% and OOS 17.25% / 1.2348 / -19.47%. G2 the c = 0 cell is BIT-IDENTICAL
  to its anchor (0.00e+00). G3 every rebalance's weight sum == 0.75 (2.2e-16). G4 TWIN-D's achieved
  CAGR match **9.91e-10** over the feasible cells. G4b TWIN-D's gross never exceeds 1.00.
  G5 exposure channel SHUT — mean realised gross EQUAL across c at fixed (panel, H), 0.00e+00.
  G6 TWIN-P at c = 0 is bit-identical to the anchor. G7 selection depends on H ONLY. G8 the band
  widens monotonically in c. G9 the choosers read no row on or after 2017-01-01. G12 TWIN-D is a
  pure exposure scalar (turnover/k matches the anchor's to 1.5%). G13 no leverage anywhere.

  **PART A — THE CANDIDATE IS NOT THE SCALAR.** At 10 bps the U56/H=142/c=0.50 cell reads
  **15.47% / 1.2102 / -19.47%** against a twin at 15.47% / 1.1873 / **-19.84%** (k = 0.9223):
  **dMaxDD +0.366 pp AND dSharpe +0.0229**, and all four biting c rungs at U56/H=142 win both. The
  edge is the beta ORDER, not the dispersion — against TWIN-P, t(Sharpe) **21.5**, t(MaxDD)
  **16.4**, and 0 of 20 permutations beat it on either axis. Every one of the 24 (panel, H, c)
  permutation contrasts is positive at t >= 2.55.

  **PART B — THE LAW DOES NOT GENERALISE.** Over the 110 biting-and-feasible cells the band beats
  its twin on DD 65, Sharpe 74, BOTH **62 of 110**. Mean dSharpe by panel: SMALL **+0.0758**,
  B136 **-0.0040**, U56 **-0.0081**. At 10 bps dMaxDD runs U56/126 **-0.313**, U56/142 **+0.433**,
  B136/126 +0.398, B136/142 **-1.844**, SMALL/126 +8.022, SMALL/142 +6.399 — the sign is a
  (panel, H) fact, and the U56/H=142 DD edge itself inverts by 50 bps (-0.396 pp). **10 of 120
  biting cells have NO feasible twin at all** (SMALL, H = 126, c >= 0.75): the band OUT-EARNS a
  fully invested gross-1.00 equal-weight anchor and matching it would need leverage PROTOCOL rule 2
  forbids. They are named and excluded, never silently matched at the ceiling.

  **BOTH KEEP PATHS AT EVERY GRID POINT.** 4a **0 of 150** — the DD leg fails everywhere against
  the live book's -12.05%. 4b FULL **55 of 150**, 4b OOS **59 of 150** — and **the twin clears 4b
  in EXACTLY the same 55 cells, 0 flips in either direction.** The band's edge is real and too
  small to move a verdict. Binding legs on the 95 4b-FULL failures: DD 91, H2 55, OOS 50, H1 43,
  CAGR 25 — DD binds on 96%, the inverse of the live band book's CAGR-floor profile. SMALL clears
  4b at 0 of 50.

  **RULE 8 — (H, c) CHOSEN ON <= 2016-12-31 ONLY, 2017-2026 READ ONCE.** Mean OOS Sharpe / CAGR /
  MaxDD over 3 panels x 5 cost rungs: C_ISSHARPE and C_ISLEGS both **0.9525 / 15.58% / -26.72%**,
  **4b-OOS 0 of 5**; C_STEEP (this idea's own IS exchange-rate chooser) 0.9184 / 14.47% / -27.49%,
  4b-OOS 1 of 5; **C_ZERO — the frozen H = 126, c = 0 incumbent, ZERO parameters — 0.8637 / 13.08%
  / -25.61%, 4b-OOS 5 of 5.** The zero-parameter rule has the LOWEST OOS Sharpe of the four and is
  the ONLY one that is capital-worthy out of sample. Both fitted choosers pick H = 142 **c = 0.00**,
  the plain anchor — not the band. C_STEEP reaches the 1472 candidate at 1 of 15 (panel, cost)
  families and only at the ZERO-cost rung; **at 10 bps on U56 it is reached by 0 of 4.**

  **CAPITAL.** ONE KEEP-4b candidate, RECORDED AND **NOT RECOMMENDED**: U56 / H = 142 / c = 0.50 /
  W at 0-25 bps. FULL 15.47% / 1.2102 / -19.47% (halves 1.3024 / 1.1579), OOS 17.25% / 1.2348 /
  -19.47%, turnover 3.42x/yr. Clears 4b on all five legs FULL and OOS (CAGR +4.87 pp over the
  10.60% floor, MaxDD +0.76 pp inside the -20.23% cap). Against RULES v2 (8.62% / 1.2012 / -12.05%)
  it is +6.85 pp of CAGR and +0.0090 of Sharpe for -7.42 pp of drawdown, which is why 4a fails.
  Exact RULES wording published in the memo and proposed for NO change: PROTOCOL rule 8 is not
  satisfied. SURVIVORSHIP (rule 9): U56 is a current-constituent list, so absolute levels are upper
  bounds; the twin contrasts are same-names / same-days and the bias cannot manufacture them.

  **NO RULES CHANGE.** Script `research/backtests/2026-09-22_H142-degross-twin-and-c-sweep_C.py`;
  memo `..._C.memo.md`; grid / permtwin / walkforward / picks / gates CSVs and full log committed.

## 2026-09-22 — idea 1490 (lane C): DOES THE 4b BAR ITSELF SURVIVE CHARGING SPY THE CANDIDATE'S OWN TURNOVER? **ANSWERED = NO — 16 VERDICT FLIPS IN 320 PUBLISHED ROWS, EVERY ONE OF THEM FAIL -> PASS. KILL of the charged-SPY bar as an adopted convention; the LIVE costless-SPY convention is the CONSERVATIVE one and stays. ONE PROTOCOL rule-4b WORDING CLAUSE PROPOSED. 4a 6 of 320. NO RULES CHANGE.**

  **WHERE THIS COMES FROM.** PROTOCOL rule 4b sets both bars off a COSTLESS SPY buy-and-hold
  (CAGR >= 70% of SPY's, MaxDD <= 60% of SPY's) while every candidate pays `cost_bps` on its
  realised turnover. Idea 1063 filed that one-sidedness as a caveat in September and nothing has
  priced it since. A census of all 8,734 LEADERBOARD rows finds 2,657 asserting a 4b PASS / KEEP /
  clear and only **106** saying anything at all about SPY's own cost or turnover: the convention
  has been an unwritten default for the whole record.

  **THE GRID.** 320 rows (2 panels {U56, B136} x 4 gross {0.25, 0.50, 0.75, 1.00} x 2 cadences
  {W, M} x 5 cost rungs {0, 5, 10, 25, 50} bps x 4 bar conventions), all published. Conventions:
  **K0** SPY costless (live), **K1** SPY charged the CANDIDATE'S OWN daily turnover series at the
  same rung (1490's proposal), **K2** SPY charged a flat 2.0x/yr, **K3** candidate also costless.
  **Two tuned dials and no more: GROSS g and PANEL**; the convention is the axis under test and
  every level is published; cost rung, cadence and band (3%, live) are reported, never selected on.
  Books are `baseline.rules_v2_weights` on a gross ladder — the family every standing 4b pass in
  this record lives in.

  **GATES — 7 of 7 PASS.** G1 live replay 8.62% / 1.2010 / -12.05%. G2 the derived cost ladder
  equals a full `engine.backtest` re-simulation at 25 bps at **0.000e+00** (positions never depend
  on cost). G3 the g=0.75 arm IS `baseline.rules_v2_weights`, max|dw| **0.000e+00**. G4 the K0
  comparand's turnover is 0.0000x/yr by construction. G5 the K1 charge is non-negative everywhere.
  G6 IS 2007 + OOS 2441 = 4448 sessions, an exact partition. G7 320 of 320 cells.

  **PART 1 — THE SIZE OF THE ASYMMETRY.** Charging SPY the candidate's own turnover loosens the
  CAGR floor by median **0.116 pp** (max **1.068 pp**, at B136 g=1.00 @50 bps where the candidate
  turns over 2.6664x/yr) and the MaxDD cap by median **0.020 pp** (max **0.183 pp**). Against
  that, the 64 CAGR-floor failures under K0 miss by a median of **4.992 pp**, so **61 of 64 are
  untouchable** and only 3 sit inside the widest relief (min miss 0.109 pp). The cap binds 5 times
  with a min miss of 0.244 pp — larger than the largest cap relief — so **the drawdown leg never
  flips under any convention**. The whole effect lives on the CAGR floor, at high gross, at high
  cost.

  **PART 2 — DIRECTION IS MONOTONE, WHICH IS THE ARGUMENT FOR KEEPING K0.** Charging the comparand
  can only lower its CAGR and deepen its drawdown, i.e. only LOOSEN the bar. The grid confirms it:
  **0 pass -> fail on 4b under K1 or K2** across 160 paired cells. The live convention is the
  conservative one, and adopting K1 would buy the record nothing but passes. **K1 is KILLED as an
  adopted bar.** K3 (making the candidate costless too) is the mirror image and flips 2 of the 4a
  passers PASS -> FAIL.

  **PART 3 — THE FLIPS LAND ON THE ONLY STANDING CANDIDATE FAMILY, ONE AT THE LIVE COST RUNG.**
  All 10 of the K0 4b-BOTH passers are gross **1.00**. K1 adds three (10 -> 13; K2 12, K3 15):
  U56 g=1.00 W @50 bps, and **B136 g=1.00 W @5 and @10 bps** — the B136 twin of idea 2264's
  standing candidate (FULL 10.63% / -16.16%, OOS 10.47% / 1.1006 / -16.16%, turnover 2.6664x/yr),
  4b-OOS FAIL under K0 and PASS under K1. Whether the record's only standing KEEP-4b candidate
  replicates on the second panel **at the live 10 bps rung** is therefore decided entirely by
  whether the comparand pays for its own existence. The U56 candidate itself is convention-ROBUST:
  11.53% / 1.2009 / -15.91% (halves 1.2282 / 1.1799), OOS 12.67% / 1.2760 / -15.91% @10 bps,
  clearing 4b FULL and OOS under all four conventions at 0/5/10/25 bps; floor margin +0.935 pp
  (K0) -> +1.124 pp (K1), DD margin +4.319 pp -> +4.354 pp. Recorded, and NOT recommended.

  **PART 4 — RULE 8 AND BOTH KEEP PATHS.** Dials chosen on 2009-2016 only, 2017-2026 read ONCE.
  4b-OOS reach over 20 families (2 panels x 2 cadences x 5 cost rungs), K0 / K1 / K2 / K3:
  **C_LIVE (g=0.75) 0 / 0 / 0 / 0**; C_ISSHARPE **11 / 13 / 12 / 15**; C_MAXG (zero-parameter)
  **11 / 13 / 12 / 15**; C_IS4B_MING **5 / 8 / 7 / 10**, undefined in 23 of 80 families.
  **C_ISSHARPE picks g = 1.00 at 80 of 80 — it is the zero-parameter rule in disguise**, mean OOS
  Sharpe identical to 6 dp, which restates 988's finding (gross is a drawdown dial, not a Sharpe
  dial) from the chooser's side. Mean OOS Sharpe / CAGR / MaxDD @K0: C_MAXG 1.1527 / 11.54% /
  -17.87%, C_LIVE 1.1526 / 8.62% / -13.61%, C_IS4B_MING 1.1310 / 11.43% / -18.85%. The convention
  buys +2 of 20 reach and moves no mean OOS statistic for a chooser that does not read the bar:
  **the walk-forward conclusion is unchanged in kind.** KEEP counts: **4a 6 of 320** (all B136
  MONTHLY at gross 0.25-0.50 and only at 50 bps — a cost artefact, since K3 flips both K0 passers
  to FAIL), 4b FULL 55, 4b OOS 51, BOTH 50.

  **PART 5 — WHAT SHOULD CHANGE.** Not the bar, and not RULES.md. The proposal for the Sunday
  review is to WRITE THE CONVENTION DOWN, with the measured size attached, so that a 4b verdict
  whose floor margin is smaller than the largest relief the convention can buy has to say so:

  > **4b cost convention.** The SPY comparand in rule 4b is a costless buy-and-hold and is charged
  > nothing, while the candidate pays `cost_bps` on its realised turnover. This asymmetry is
  > deliberate and conservative: charging SPY the candidate's own turnover loosens the CAGR floor
  > by up to 1.068 pp and the MaxDD cap by up to 0.183 pp, and can only convert a FAIL into a PASS
  > (16 of 16 flips over 320 cells, idea 1490). Any published 4b verdict whose CAGR-floor margin
  > is smaller than 1.1 pp must state this convention explicitly and report the margin.

  Script `research/backtests/2026-09-22_4b-bar-one-sided-cost-convention_C.py`, memo
  `..._C_MEMO.md`, full output `..._C.out.txt`, grids `..._C.grid.csv` / `..._C.rule8.csv`.
  RULES.md, scan.py, bot.py and baseline.py untouched.

## 2026-09-22 — idea 2274 (lane B): IS THE STANDING 4b CANDIDATE A REBALANCE-PHASE DRAW, AND DOES TRANCHING ACROSS PHASES FIX IT? **ANSWERED = NO, IT IS NOT A DRAW — ALL FIVE WEEKLY PHASES CLEAR 4b FULL AND OOS AT 0/10/25 bps. BY-PRODUCT KILL: THE WINNING PHASE DOES NOT PERSIST AT ALL (IS argmax = OOS argmax at 0 of 32). ONE KEEP-4b CANDIDATE — THE 5-TRANCHE PHASE-AVERAGED BOOK — RECORDED AND NOT RECOMMENDED. 4a IS 0 OF 192. NO RULES CHANGE.**

  **WHERE THIS COMES FROM.** Idea 2264 (this morning) filed the record's only standing
  KEEP-4b candidate: the live RULES v2 band book on u56 at gross 1.00 instead of 0.75, OOS
  12.67% / 1.2760 / -15.91%, margins DD +4.32 pp and CAGR +1.97 pp. Every weekly number in this
  record, that one included, sits on ONE rebalance phase: `engine.rebalance_mask(freq='W')` fires
  on the last trading day of each ISO week — Friday — and the other four weekdays have never been
  priced. Idea 963 measured phase-family CAGR spreads of median 3.04 pp (M) and 4.37 pp (Q). If
  the WEEKLY spread is of that order, the candidate's margins sit inside their own phase noise.

  **THE GRID.** 192 cells (2 panels {u56, b136} x 4 gross rungs {0.25, 0.50, 0.75, 1.00} x 6
  phase arms {W0..W4, PHAVG} x 4 cost rungs {0, 10, 25, 50} bps), all published. **Two tuned
  dials and no more: GROSS and PHASE**; band (3%), cadence, delay (t+1), panel and cost are
  reported, never selected. PROTOCOL rule 2's no-leverage cap is respected throughout.
  Phase p groups weeks on `(idx - p days).to_period('W')`: p = 0 is exactly engine's `freq='W'`
  and p = 1..4 walk the rebalance weekday back one day at a time, giving W0 Fri (942 of 977
  rebalance days), W1 Mon (882), W2 Tue (969), W3 Wed (967), W4 Thu (948) — the remainders are
  holiday-shifted and published rather than hidden.

  **GATES — 8 of 8 PASS.** G1: phase-0 mask == `engine.rebalance_mask(idx,'W')` at **0 mismatches
  of 4,708**. G2: the harness reproduces `engine.backtest` on the live book at **0.000e+00**.
  G3: the derived cost ladder equals a full re-simulation at **0.000e+00** (the engine never
  feeds cost back into positions). G4: the gross-0.75 arm IS `baseline.rules_v2_weights`,
  max|dw| **0.000e+00**. G5: PHAVG as five buy-and-hold tranches differs from a daily-rebalanced
  mix by **0.0035%** of terminal wealth. G6: 192 of 192 cells. G7: idea 2264's eleven committed
  numbers reproduce to **4.94e-05**. G8: 32 persistence families priced.

  **PART 1 — THE SPREAD IS REAL AND THE MARGIN IS BIGGER.** In the candidate's own family
  (u56, gross 1.00, 10 bps) the five phases span OOS CAGR **12.33%-12.83% (0.50 pp)**, OOS Sharpe
  **1.2492-1.2936 (0.0444)** and OOS MaxDD **-16.61%..-14.21% (2.40 pp)**. 2264's margins are
  **CAGR +1.97 pp (3.9x the spread)** and **DD +4.32 pp (1.8x the spread)**, and **5 of 5 phases
  clear 4b in FULL and OOS at 0, 10 and 25 bps — 15 of 15 cells**; at 50 bps all five fail the
  FULL CAGR floor and all five still clear 4b OOS. Median spread over all 32 (panel, gross, cost)
  families: full CAGR 0.34 pp, OOS CAGR 0.32 pp, full Sharpe 0.0486, OOS Sharpe 0.0457, OOS MaxDD
  1.45 pp (maxima 0.59 / 0.62 pp / 0.0537 / 0.0480 / 2.44 pp). The weekly phase is an order of
  magnitude smaller than 963's monthly and quarterly families, which is what makes the answer NO.

  **PART 2 — BUT THE PHASE IS UNCHOOSABLE, AND THAT IS THE TRANSFERABLE FINDING.** Over the same
  32 families, spearman(IS phase Sharpe 2009-2016, OOS phase Sharpe 2017-2026) has median
  **-0.1500** and the IS argmax equals the OOS argmax at **0 of 32** where a uniform draw gives
  6.4. The IS argmax is W4 (Thu) at 32 of 32; the OOS argmax is W2 (Tue) on u56 and W3 (Wed) on
  b136, at 32 of 32. A dial with a 2.4 pp drawdown spread and negative persistence is an exposure
  to be **spent**, not chosen — which is the same lesson as 2264's, one axis over: the record has
  been selecting on statistics that carry no forecast.

  **PART 3 — THE TRANCHE.** PHAVG is five equal sleeves, sleeve i rebalancing on weekday i, never
  rebalanced against one another, so it costs no extra turnover. u56, gross 1.00, @10 bps: FULL
  **11.42% / 1.1916 / -14.99%** (halves 1.2077 / 1.1800), **OOS 12.61% / 1.2768 / -14.99%**,
  turnover **2.3677x/yr** — against 2264's W0 candidate 11.53% / 1.2009 / -15.91% (OOS 12.67% /
  1.2760 / -15.91%, 2.3519x/yr), live RULES v2 8.62% / 1.2010 / -12.05% (OOS 9.46% / 1.2767 /
  -12.05%, 1.77x/yr) and SPY 15.14% / 0.8851 / -33.72% (OOS 15.29% / 0.8751 / -33.72%). It beats
  its own sleeve mean (OOS Sharpe 1.2768 vs 1.2733, OOS MaxDD -14.99% vs -15.25%, CAGR equal to
  four decimals), so the rebate is diversification, not arithmetic.

  **PART 4 — RULE 8, AND WHAT IT IS NOT.** Choosing on 2009-2016 and reading 2017-2026 once,
  4b-OOS reach over 8 (panel x cost) cells each: `C_LIVE` **0**, `C_SHARPE` **2**, `C_DDB`
  (2264's rule) **4**, **`C_DDB_PHAVG` 5**, `C_ORACLE` (best OOS single phase, peeks) **4** —
  the zero-parameter tranche beats the oracle it declines to imitate, at median OOS -15.07% vs
  `C_DDB`'s -16.69%. KEEP counts: **4a 0 of 192, unconditionally**; 4b FULL 28, 4b OOS 30,
  BOTH 24, BOTH(4a, 4b) **0**. Binding leg over the 164 4b-FULL fails: **L_CAGR 164, every other
  leg 0**. b136 clears 4b FULL and OOS at only 6 of 96 cells, all gross 1.00 at 0-10 bps.

  **OUTCOME. No rules change.** One KEEP-4b candidate filed and explicitly NOT recommended
  (`2026-09-22_weekly-rebalance-phase-draw_B_MEMO.md`), carrying the exact RULES wording it would
  need; it is 2264's sizing decision with a free drawdown rebate attached, and PROTOCOL rule 6
  gives sizing to the Sunday review. Survivorship (rule 9): u56/b136 are 2026 constituents held
  from 2008, so every CAGR level is optimistic and both 4b level legs are easier than on a
  point-in-time panel. Costs flat per unit turnover, no spread/impact/borrow, and the five-sleeve
  book is modelled at the same per-unit cost as one sleeve — optimistic if there is a fixed
  per-ticket charge.

## 2026-09-22 — idea 2264 (lane B): DOES A DRAWDOWN-BUDGETED IS-ONLY GROSS CHOOSER MAKE THE RECORD'S ONLY RELIABLE 4b PASSER RULE-8 REACHABLE? **ANSWERED = YES. THE "NOT REACHABLE" VERDICT WAS A PROPERTY OF THE CHOOSER, NOT OF THE CELL. ONE KEEP-4b CANDIDATE (u56, UNLEVERED, 0-25 bps), RECORDED AND NOT RECOMMENDED. 4a IS A KILL, 0 OF 110. NO RULES CHANGE.**

  **WHERE THIS COMES FROM.** Three independent runs this month agree on both halves of a
  contradiction nobody had resolved. (i) The ONLY cells clearing PROTOCOL path 4b anywhere on
  this corpus are plain GROSS rungs of the live RULES v2 band book — idea 2233 (cloud): *"all 4
  of the grid's 96 4b passes at 10 bps are GROSS passes at the untouched b = 0.03 band (U56 and
  B136, gross 1.00 and 1.25); 0 come from the BIN or MATCH arms"*; idea 953 the same 4 of 84;
  idea 2237 found every `b_out` cell clearing 4b is STRICTLY DOMINATED by a gross cell. (ii) All
  three then PARKed those cells as NOT rule-8 reachable, always for the same reason: the record's
  habitual IS-Sharpe chooser takes the ladder end `g = 1.50` and blows the OOS DD cap.

  **THE DIAGNOSIS.** IS Sharpe is the one statistic gross is *invariant* to (u56 1.2010 -> 1.2000
  over g = 0.25..1.50, flat to ~0.003). The chooser was measuring the axis the dial does not move.
  The leg that actually binds a gross decision is DRAWDOWN, and drawdown is monotone in gross
  (gate G4, both panels). So this run matches the chooser to the constraint: **pick the largest
  gross whose IN-SAMPLE MaxDD stays inside `kappa x (IS SPY MaxDD)` — the 4b drawdown cap itself,
  computed on 2009-2016 alone.** Legal, IS-only, no lookahead.

  **THE GRID.** 110 book cells (gross {0.250..1.500 step 0.125} x cost {0,5,10,25,50} bps x panel
  {u56, b136}) + 170 chooser cells, all published. Two tuned dials and no more: **kappa and
  GROSS**; cost, panel, band (3%) and cadence (W) are reported, never selected. **10 of 10 gates
  PASS**: `g = 0.75` IS the live book (max|dw| **0.0**, max|dr| **0.0**); sizing linearity
  **3.5e-18**; the committed cells of 2233/2237 reproduce to **5.0e-05**; IS MaxDD monotone in
  gross; the derived cost ladder equals a full re-simulation at **0.0** (the engine never feeds
  cost back into positions, so one zero-cost run per (panel, gross) gives every rung exactly).

  **PART 1 — REACHABILITY, WHICH IS THE WHOLE QUESTION.** Scoreboard over 10 panel x cost cells
  each, 2009-2016 choosing, 2017-2026 read once: `C_LIVE` (the shipped gross 0.75, a
  no-information control) **0 of 10** on 4b OOS; `C_SHARPE` (habitual) **1 of 10**; `C_CALMAR`
  **0 of 10**; `C_DDB` at kappa 0.40/0.50/0.60/0.70/0.80/0.90/1.00 reads **0 / 5 / 9 / 1 / 0 / 0 /
  0**, with kappa = 0.60 also **10 of 10** on 4b FULL. The kappa ladder is sharply peaked, which
  would be damning if kappa were free. **It is not free at the pick that matters:** under
  PROTOCOL rule 2's no-leverage cap the budget is SLACK for every kappa >= 0.60, so the rule
  degenerates to *"take the largest legal gross"* — a ZERO-parameter rule that returns
  **g = 1.00** on both panels at every cost rung — and kappa = 0.60 is PROTOCOL 4b's own delta,
  pre-registered 2026-09-04, not chosen here.

  **PART 2 — THE CANDIDATE.** u56, the live band book at **gross 1.00** instead of 0.75, nothing
  else changed. @10 bps FULL **11.53% / 1.2009 / -15.91%** (halves 1.2282 / 1.1799), **OOS 12.67%
  / 1.2760 / -15.91%**, turnover **2.35x/yr** — against live RULES v2 8.62% / 1.2010 / -12.05%
  (OOS 9.46% / 1.2767 / -12.05%, 1.77x/yr) and SPY 15.14% / 0.8851 / -33.72% (OOS 15.29% / 0.8751
  / -33.72%). 4b passes in FULL *and* OOS at **0 / 5 / 10 / 25 bps**; at 50 bps OOS still passes
  and FULL misses the CAGR floor by 0.11 pp. OOS margins at 10 bps: DD **+4.32 pp**, CAGR **+1.97
  pp**. The cost-fragility that disqualified 142's both-paths cell and 2254's hysteresis pick is
  ABSENT here — 2.35x/yr, not 8.18x — which is the first time in this record a 4b pass has held
  across the whole cost ladder.

  **PART 3 — WHAT IT IS NOT.** **4a is 0 of 110 book cells and 0 of 170 chooser cells,
  unconditionally**: gross is Sharpe-neutral, so the book cannot beat the live one in both halves,
  and it is strictly deeper in drawdown. The candidate buys **+2.91 pp of CAGR with +3.86 pp of
  MaxDD and no Sharpe at all**. It is a SIZING decision dressed as a rule, and PROTOCOL rule 6
  gives sizing to the Sunday review, not to a run. It is also **panel-dependent**: on b136 the
  same pick clears 4b FULL at 0/5/10 bps but misses 4b OOS from 5 bps on, failing the OOS CAGR
  floor by 0.05-0.21 pp. Binding leg over the 83 4b-FULL fails: **CAGR floor 63, DD cap 20** — the
  floor still dominates, as 2227 / 2233 / 2237 / 2241 / 2254 all found, but gross is the one dial
  that climbs it before the DD cap bites.

  **PART 4 — FALSIFICATION, because the forward test is flattered.** The choosing window's SPY
  MaxDD (-22.06%, 2011) is SHALLOWER than the read window's (-33.72%, 2020), so an IS drawdown
  budget is automatically conservative out of sample. **Arm R reverses the windows** (2017-2026
  chooses, 2009-2016 read; cap -13.24%) and removes that advantage entirely: **kappa = 0.60 still
  clears 4b at 7 of 10 cells**, kappa 0.50 at 3 of 10, kappa 0.40 and kappa >= 0.70 at 0 of 10 —
  the same peak in the harder direction, with the binding leg correctly flipping to the DD cap
  (43 of 70 fails). **Arm F** charges `(g-1) x rate` on every levered rung at 0 / 2% / 4% a year:
  **4 of 8 levered rungs still clear 4b OOS at every rate**, and the two that fail (1.375, 1.50)
  fail on drawdown, not on financing.

  **OUTCOME.** **No rules change.** One KEEP-4b candidate filed and explicitly NOT recommended
  (`2026-09-22_dd-budgeted-gross-chooser_B_MEMO.md`), carrying the exact RULES wording it would
  need. The transferable method finding is larger than the candidate: **a "not rule-8 reachable"
  verdict is a claim about the chooser as much as about the cell, and this record has been
  scoring every dial on IS Sharpe — including the two dials (gross, and any pure sizing device)
  that Sharpe is blind to by construction.** Survivorship (rule 9): u56/b136 are 2026 constituents
  held from 2008, so every CAGR level is optimistic and both 4b level legs are easier than on a
  point-in-time panel. Costs flat per unit turnover, no spread/impact/borrow; one cadence (W),
  one delay (t+1), one band (3%).

## 2026-09-22 — idea 2254 (lane B): CAN A RANK-HYSTERESIS BUFFER CUT THE BOTH-PATHS CELL'S 8.18x/yr TURNOVER TOWARD THE LIVE BOOK'S 1.77x WITHOUT LOSING THE PASS? **ANSWERED = NO — KILL OF THE QUESTION AS POSED. THE BUFFER IS REAL, FREE AND WALK-FORWARD-STABLE, AND IT MOVES THE NUMBER 31-43% AND THE BAR NOT AT ALL. ONE DUAL-PATH KEEP-CANDIDATE (<= 10 bps) THAT STRICTLY DOMINATES THE STANDING ONE. NO RULES CHANGE.**

  **WHERE THIS COMES FROM.** The 2026-09-20 SUNDAY REVIEW re-verified the record's only book
  clearing PROTOCOL path 4a (vs the live RULES v2 book) AND path 4b at once — idea 142's
  by-product `u56 / S3-50 + band3-rw @10 bps` — and refused to promote it for exactly one reason,
  quoted here verbatim: *"The mechanism is turnover: 8.18x/yr on u56 and 10.88x/yr on broad,
  against the live book's 1.77x ... What would change the answer is a version of this book that
  keeps the pass while cutting turnover toward the live book's 1.77x — that is the question to
  file, not another selector census."* This run is that question, and the device is the one that
  carries NO return signal of its own: a **hysteresis buffer on the top-n selection** — a name
  enters the equity leg when its composite rank reaches `K_in` and is HELD until its rank falls
  past `K_out >= K_in`, the same ffill state machine `baseline.band_state` already runs on price.

  **THE GRID.** 25 `(K_in, K_out)` pairs (`K_in` in {10,15,20,25,30} x `K_out` in
  {10,15,20,25,30,40,56}, `K_out >= K_in`) x 5/10/25/50 bps x panels {u56, broad} = **200
  published rows**, all in `.grid.csv`. Two tuned dials and no more: **K_in and K_out**; cost,
  panel, cadence (W), delay (t+1), blend (0.50), band (3%) and gross (0.75) are reported, never
  selected. Sizing is `GROSS / max(h, K_in)` per held name, which is the committed rule's own
  scarcity behaviour written out and keeps the equity leg's gross independent of the buffer, so
  `K_out` cannot smuggle in a blend change.

  **GATES — 8 of 8 PASS, and the incumbent is literally on the grid.** G1a: at `K_in = K_out = 20`
  the held set equals `i133.ranked(px,20,'band3','rw')` at **0 mismatches of 263,648 (u56) /
  640,288 (broad) name-days**. G1b: weights identical at **6.9e-18** on every non-tie day; they
  differ only on **46 / 21 of 4,708** days where pandas' AVERAGE tie-rank lets the committed
  `rank <= 20` rule hold 21 names at 0.75/20 each (gross 0.7875 > 0.75) while the buffered sizing
  holds gross at exactly 0.75 — the ONLY construction difference, published rather than hidden.
  G1c: the resulting 10 bps return paths differ by **2.8e-4 / 5.1e-4 per day**. G2: the harness
  reproduces `engine.backtest` on RULES v2 at **0.000e+00** on both panels. G3: the (u56, 10 bps,
  20/20) cell reproduces the Sunday review's own idea-142 re-run to **6.5e-4** (turnover 8.18x to
  the reported digit). G4: 200 of 200 cells published. G5: turnover is non-increasing in `K_out`
  at fixed `K_in` at **40 of 40** ladders.

  **PART 1 — THE DIAL IS REAL, AND IT IS NOT A TRADE-OFF ON THIS BOOK.** Annual turnover spans
  **10.72x -> 4.67x on u56 (2.29x)** and **12.62x -> 5.89x on broad (2.14x)**. Over the u56 grid at
  10 bps `corr(turnover, Sharpe) = -0.8557` and `corr(buffer width, turnover) = -0.7698`: every
  cell that trades LESS also scores BETTER, so the buffer is not buying cost with signal. On broad
  the Sharpe correlation is **-0.9145**. The incumbent 20/20 is NOT the Sharpe argmax on either
  panel (u56 argmax 10/56 at 1.3319; broad argmax 10/56 at 1.2390).

  **PART 2 — AND THE BAR DOES NOT MOVE, BECAUSE THE FLOOR IS A RETURN FLOOR.** The Sunday
  promotion bar (4a-vs-v2 AND beats-v2-OOS AND 4b) reads **28 / 22 / 0 / 0 of 50** cells at
  5 / 10 / 25 / 50 bps. **Not one of the 200 cells clears it above 10 bps**, the incumbent
  included, so the exact fragility that disqualified the candidate survives the device built to
  cure it. The reason is that turnover and return come off the same dial at the cheap end: the
  cheapest cell on the whole grid (u56 30/56, **4.67x/yr**) posts CAGR **9.51%** against 4b's
  **10.60%** floor and dies on the CAGR leg. Across all 98 4b-fail rows **CAGR binds in 96
  (98.0%)** and the **DD cap in 1 (1.0%)** — the same diagnosis 2227 and 2241 reached on the band
  book from the other direction. The cheapest cell still clearing the bar at 10 bps is
  **u56 15/40 at 4.97x/yr** (10.69% / 1.2849 / -11.40%, halves 1.3333 / 1.2432, OOS Sharpe
  1.3025): a **-39% turnover cut that keeps the pass**, and still **2.8x** the live book's 1.77x.
  **0 of 200 cells reach 1.77x; 0 reach 4.00x.**

  **PART 3 — RULE 8 (2017-2026 READ ONCE), AND THE ONE THING WORTH CARRYING.** argmax IS Sharpe on
  2009-2016 picks **`K_in = 10, K_out = 30` at 8 of 8** panel x cost cells — the pick moves with
  neither panel nor cost rung, which is rare in this record (compare 2241, where the same chooser
  on band width is an ANTI-predictor of OOS Sharpe). The pick **strictly dominates the standing
  candidate**: u56 @10 bps full sample **12.55% / 1.3233 / -11.86%** (halves 1.4057 / 1.2531,
  **5.62x/yr**) against the incumbent's 11.26% / 1.2626 / -11.63% (8.18x) and the live RULES v2
  book's 8.62% / 1.2010 / -12.05% (halves 1.2276 / 1.1806); **OOS 12.73% / 1.3031 / -11.86%**
  against incumbent 11.70% / 1.2875 / -11.63%, live book 9.46% / 1.2767 / -12.05%, SPY 15.29% /
  0.8751 / -33.72%. The pick beats the incumbent OOS Sharpe at **7 of 8** cells and clears 4b OOS
  at **5 of 8** (u56 at 5/10/25 bps, broad at 5/10; both 50 bps failures bind on OOS CAGR); 4a-OOS
  against the live book holds at 2 of 8. Mean turnover of the picks **6.58x** vs the incumbent's
  9.52x.

  **OUTCOME.** **KILL of the question as posed** — the review's 1.77x target is unreachable on this
  dial and its 25 bps bar is unmoved at 0 of 50. **One dual-path KEEP-candidate filed at <= 10 bps**
  (`u56 / S3-50 + band3-rw` with `K_in = 10, K_out = 30`), which strictly dominates the 2026-09-20
  candidate on turnover, CAGR, Sharpe and OOS Sharpe and is reached by a legal IS-only chooser —
  memo `research/backtests/2026-09-22_rank-hysteresis-turnover-cut_B_MEMO.md` carries the exact
  proposed RULES wording. It is **NOT proposable for promotion**: at 5.62x/yr it sits in the same
  `<= 10 bps` corner the review refused, and 10 bps is inside this repo's own ledger-vs-Alpaca
  measurement error (2.1-16.0 bps on four sells, 2026-09-11). No rules change (rule 6);
  `RULES.md` / `PROTOCOL.md` / `scan.py` / `bot.py` / `baseline.py` untouched. Honest limits:
  u56/broad are CURRENT constituents (rule 9 / idea 54), so every CAGR level is optimistic and both
  4b bars are easier than on a point-in-time panel — the turnover contrasts are same-tape /
  same-names and first-order immune, the pass counts are not; flat per-unit-turnover costs with no
  spread, impact or borrow; one cadence, one delay, one blend, one band, one gross, one MA length.

## 2026-09-22 — idea 2241 (lane B): DOES AN ASYMMETRIC 200d BAND (b_in, b_out) CLEAR 4b WHERE THE SYMMETRIC ONE CANNOT? **ANSWERED = NO — KILL ON BOTH KEEP PATHS**

  **WHERE THIS COMES FROM.** 2227 leaves the live RULES v2 band book with a drawdown margin of
  +8.2 pp against 4b's cap and a CAGR floor it misses by ~1.3 pp OOS, and concludes that no
  accounting treatment of idle NAV reaches 4b because "the band book is short of RETURN". Clause 2
  uses ONE constant for both edges of the 200d band (+/-3%). This run separates them — IN above
  `ma*(1+b_in)` (entry lag), OUT below `ma*(1-b_out)` (exit patience) — because that is the one
  dial that converts unused drawdown budget into TIME IN MARKET without adding gross or leverage.

  **THE GRID.** 42 cells (b_in in {0.00,0.01,0.02,0.03,0.05,0.08} x b_out in {0.00,0.01,0.02,
  0.03,0.05,0.08,0.12}) x 5 cost rungs x 2 panels = **420 published rows**, all in `.grid.csv`.
  Two tuned dials and no more: **b_in and b_out**; gross (0.75, live), cadence (W), cost and panel
  are reported, never selected. **12 of 12 gates PASS** — G1 `b_in = b_out = 0.03` reproduces
  `baseline.rules_v2_weights` at max |dw| **0.0**, G2 the state matrix equals `baseline.band_state`
  at 0.0, G3 the 10 bps return line is **identical** to the live baseline's at 0.0.

  **PART 1 — THE DIAL IS REAL AND IT IS CHEAP.** `dCAGR/d(mean exposure)` = **+0.1133 (U56) /
  +0.1648 (B136) with R2 0.94** across the 42 cells. Loosening both edges (live 0.03/0.03 ->
  0.01/0.12 on U56, 0.00/0.12 on B136) is worth **+1.40 pp / +2.21 pp of CAGR** and does it at
  **LOWER turnover** (1.77 -> 1.16/yr; 2.01 -> 1.28/yr), because a wider hysteresis band trades
  less. It costs **-3.78 pp / -4.55 pp** of MaxDD, landing at -15.83% / -16.79% against the 4b cap
  of -20.23%: the budget 2227 identified really is there and really does buy return.

  **PART 2 — AND IT STILL CANNOT REACH, BECAUSE THE CEILING IS STRUCTURAL.** The loosest legal
  corner (0.00 / 0.12) reaches mean exposure **0.645 — only 86% of the 0.75 gross cap**. So at the
  **ZERO-cost rung, with BOTH parameters chosen by hindsight**, the best FULL CAGR the whole ladder
  reaches is **10.15% (U56) / 10.31% (B136)** against a 4b floor of **10.60% / 10.59%** — short by
  0.45 / 0.28 pp. Consequently the **CAGR floor binds in 100% of 4b-fail rows and the DD cap in
  0%**, with both SPY Sharpe legs and the OOS Sharpe leg passing in 100% of them. **0 of 420 rows
  pass 4b in FULL or OOS.** The band's missing return is a **SIZE shortfall dressed as a timing
  question**; widening the window cannot fix a book whose gross is 0.75.

  **PART 3 — 4a DIES ON A DIFFERENT LEG ON EACH PANEL, AND 0 OF 420 PASS.** U56: **0 of 42** cells
  beat the live book's Sharpe in BOTH halves — the live symmetric 0.03/0.03 cell IS the Sharpe
  argmax (1.2010), so symmetry is locally optimal there and the asymmetry is a pure loss. B136:
  9 of 42 cells beat both halves and 11 of 42 hold the DD leg, but **the two sets are DISJOINT** —
  the best-Sharpe cell 0.03/0.08 (Sharpe **1.1429** vs live 1.0972, CAGR **9.29%** vs 7.96%) fails
  4a only because its MaxDD is 2.66 pp worse. That is exactly the asymmetry PROTOCOL rule 4b was
  added to correct, and 4b then rejects the same cell on return.

  **RULE 8 (2017-2026 READ ONCE).** argmax IS Sharpe on 2009-2016 picks the LOOSE corner at every
  rung (U56 0.02/0.08, 0.03/0.12 at 50 bps; B136 0.01/0.12). OOS at 10 bps: **U56 9.77% / 1.1848 /
  -14.61%** and **B136 9.50% / 1.0734 / -16.54%** against live OOS 9.46% / 1.2767 / -12.05% and
  7.85% / 1.1017 / -12.24%, SPY 15.29% / 0.8751 / -33.72%. Both miss the OOS CAGR floor
  (10.70% / 10.68%) by **0.9 / 1.2 pp** with the DD cap unbinding by 5.6 / 3.7 pp; **4a is 0 of 10
  walk-forward cells**. **A finding worth carrying beyond this idea:** the chooser beats the live
  book IN-SAMPLE by **+0.082 (U56) / +0.118 (B136)** Sharpe and then **LOSES to it OUT-OF-SAMPLE on
  9 of 10 (panel x cost) cells** — on this ladder IS Sharpe is an **ANTI-PREDICTOR of OOS Sharpe**:
  the looser band's in-sample gain does not survive, but its extra drawdown does. Any future run
  that reaches for band width on an IS criterion should cite this.

  **OUTCOME.** No new book, no memo, no rules change (rule 6). `RULES.md` / `PROTOCOL.md` /
  `scan.py` / `bot.py` / `baseline.py` untouched. Honest limits: one gross (0.75), one cadence (W),
  one weekday offset, one MA length (200d) — this is a statement about the two edges at the LIVE
  sizing, not about bands in general; flat per-unit-turnover costs with no spread, impact or borrow;
  survivorship (rule 9) on both current-constituent panels; the 0.645 exposure ceiling is a property
  of this band family and this universe, not a theorem.

## 2026-09-22 — idea 2227 (lane C): IS THE SHY LEG'S +0.50 pp ACCOUNTING GAIN A RATE-REGIME ARTEFACT? **ANSWERED = SPLIT — NO ON THE LEVEL, YES ON THE 25/50 bps VERDICT**

  **WHERE THIS COMES FROM.** `engine.backtest` pays 0% on the uninvested residual `1 - sum(w)`,
  which on the live RULES v2 band book averages ~45% of NAV. Idea 2213 swept that idle NAV into
  SHY and credited the fix +0.50 pp CAGR / +0.067 Sharpe; idea 2231 made the sweep lazy
  (tolerance h = 0.10) and turned it into the record's only robust KEEP-4a candidate. But 2213
  also states SHY's own CAGR is **0.81% IS against 1.72% OOS** — the credit is larger in exactly
  the window the record reads last, on one ZIRP-dominated realisation.

  **THE GRID.** 2 panels (U56, B136) x 34 books (NOSLEEVE + {SHY, TRAIL, FLAT y in 9 rungs
  0.0%..5.0%} x h in {0.00, 0.05, 0.10}) x 5 cost rungs x 3 windows = **1020 published rows**,
  all in `.grid.csv`. Two tuned dials and no more: **FLAT RATE y and PANEL**; h, cost, cadence,
  band (0.03), gross (0.75) and phi (0.00) are published, never selected. **18 of 18 gates PASS**
  — G1 the SHY runner reproduces `engine.backtest` on explicit augmented weights to 8.7e-18,
  G3 NOSLEEVE IS `baseline.rules_v2_weights` at 0.000e+00, **G5 a ZERO-RATE sleeve's gross returns
  equal the live book's to 1.0e-17** (the sleeve is pure accounting), G8 TRAIL's rate is strictly
  lagged (corr 0.053 with same-day SHY).

  **PART 1 — THE LEVEL IS NOT AN ARTEFACT; IT IS ARITHMETIC.** `d(dCAGR)/dy = +0.4770` (U56) /
  `+0.4747` (B136) with **R2 0.99998** and intercept -0.07 pp: the credit is the mean sleeve share
  (0.4449) times y, and nothing else. SHY's entire realised path is **EQUIVALENT TO A FLAT
  1.216% / 1.290%** (1.600% / 1.722% on the OOS leg) — the low end of any plausible cash rate, so
  the record's number is understated against normal short rates, not inflated. At y = 0.0% the
  sleeve is strictly worse than the live book (-0.07 pp CAGR, -0.0093 Sharpe): it adds turnover
  and earns nothing. The window asymmetry 2227 named is real and **entirely** rate-path
  (SHY OOS-IS +0.40 / +0.47 pp; FLAT +0.00 / +0.02 pp) but is worth under half a point of CAGR.

  **PART 2 — WHAT *IS* AN ARTEFACT, AND IT BINDS THE STANDING CANDIDATE.** The 4a frontier in y is
  **exactly linear in cost — y >= 0.081% per bp (U56) / 0.089% per bp (B136)** by bisection with
  every y a fresh full pricing: 0.81%/0.89% at 10 bps, **2.03%/2.23% at 25**, 4.10%/4.50% at 50,
  identical in FULL and OOS. So a **ZERO-DURATION sleeve paying SHY's own equivalent rate FAILS 4a
  at 25 bps on both panels — and fails on the DRAWDOWN leg** (dMaxDD -0.02 / -0.03 pp) while both
  Sharpe legs stay positive. SHY passes there only because duration hands back **+0.50 pp of
  MaxDD**; duration is worth +0.0015 Sharpe FULL / -0.0064 OOS against the CAGR-matched flat arm,
  i.e. **all of its value is drawdown and none is return**. 2231's 25/50 bps 4a pass is therefore a
  BOND fact, not a CASH fact, and must not be carried into a rules change without saying so.

  **RULE 8 (2017-2026 READ ONCE).** Argmax IS Sharpe and argmax IS Sharpe among IS-4a passers both
  pick the ladder top y = 5.0% at 10 of 10 (panel x cost) cells — IS Sharpe is monotone in y, so
  that chooser is a **SENSITIVITY, not a strategy**, and is reported rather than claimed. The arm
  carrying no rate assumption, **TRAIL** (sleeve credited the trailing 252-day realised SHY return,
  lagged one day), reads OOS **U56 9.99% / 1.3425 / -11.96%** and **B136 8.48% / 1.1834 / -12.14%**
  against live OOS 9.46% / 1.2767 / -12.05% and 7.85% / 1.1017 / -12.24% — better on all three
  statistics on both panels — **4a TRUE at 0/5/10/25/50 bps on U56 and 0/5/10 bps on B136**, the
  B136 DD leg turning -0.20 pp at 25 and -1.12 pp at 50. SPY OOS 15.29% / 0.8751 / -33.72%.

  **4b IS A KILL AND THE REASON HAS NOT MOVED.** 61 of 1020 rows pass, every one at a flat rate no
  cash instrument paid over this sample; **the CAGR floor binds in 100% of fails and the DD cap in
  0%** (DD margin +8.2 pp, both Sharpe legs beating SPY by 0.28-0.67). y* to clear the floor:
  U56 FULL 4.29% / IS 6.11% / OOS 2.76%; B136 5.68% / 5.21% / 6.06%. **No accounting treatment of
  idle NAV reaches 4b — the band book is short of RETURN, and cash is not where return comes from.**

  **OUTCOME.** No new book and no rules change (rule 6). The deployable object remains idea 2231's
  sweep; a QUALIFICATION memo (`2026-09-22_flat-rate-idle-nav-sleeve_C.memo.md`) carries the exact
  RULES wording for the duration/yield clause its adoption would need. Honest limits: FLAT and
  TRAIL are synthetic accounting lines (no duration, credit or spread) and TRAIL is a lagged rate
  forecast, not a tradeable instrument — the sandbox carries no bill-yield series, so SHY is the
  only real cash proxy priced; one band, one gross, one cadence, one weekday offset (d = 0);
  SHY-arm turnover is an upper bound (core SHY mean weight 1.23% / 0.50%); survivorship (rule 9)
  on both current-constituent panels.

## 2026-09-22 — idea 2217 (lane C): DOES AN *IDLE SLEEVE* MOVE WHICH CELL RULE 8 REACHES ON THE 2119 BAND x GROSS LADDER? **ANSWERED = YES ON THE MECHANISM, NO WHERE IT COUNTS**

  **WHERE THIS COMES FROM.** 2119(D) found IS Sharpe moves 0.0013 across the WHOLE gross dial at
  fixed band while the 4b verdict turns entirely on gross; 2121 then retired the "coin-flip" half
  of that (IS Sharpe monotone in gross 40 of 40 blocks, argmax 1.00 in 40 of 40). `engine.backtest`
  pays exactly 0% on the uninvested residual `1 - sum(w)`, which on this ladder runs from ~25% of
  NAV (gross 1.00) to ~75% (gross 0.50). A sleeve that PAYS that residual changes the IS objective
  by a different amount in every cell — the credit scales with `1 - realised gross` — so it should
  make the IS surface see exposure. This run prices that.

  **THE GRID.** 2 panels x **6 sleeve arms** (NOSLEEVE = the live 0%-cash form, and phi in
  {0.00, 0.25, 0.50, 0.75, 1.00} with the idle NAV in `phi*SPY + (1-phi)*SHY`) x 25 cells (band
  {0,0.02,0.03,0.05,0.08} x gross {0.50..1.00}) x 5 weekday offsets x 4 cost rungs x 3 windows =
  **18,018 published rows**. Tuned dials: exactly two, **BAND and GROSS**, chosen by rule 8 INSIDE
  each arm; **phi is a published arm, never selected**. Sleeve construction is bit-identical to
  idea 2221's so the two runs are comparable. **8 of 8 gates PASS on both panels** — G1/G4 max|d|
  6.9e-18 against `engine.backtest` at 10 and 25 bps, G3 the ladder's centre cell IS
  `baseline.rules_v2_weights` (0.000e+00), G6 sleeved total weight within 1.6e-15 of 1.00, G2 0
  differing mask rows, G5 0 clipped weeks at d<=2. Anchors reproduce the record: SPY U56 15.14% /
  0.8851 / -33.72%, live RULES v2 @10 bps 8.62% / 1.2010 / -12.05%, OOS 9.46% / 1.2767 / -12.05%.

  **THE ANSWER, PART 1 — THE SLEEVE MAKES THE IS SURFACE SEE EXPOSURE, AND INVERTS IT.** IS Sharpe
  spread across the gross dial goes **0.0010 -> 0.1068** on U56 and **0.0022 -> 0.1034** on B136
  (100x / 47x) when the idle NAV is swept into SHY, and the slope d(IS Sharpe)/d(gross) **changes
  sign**, +0.0021 -> **-0.2105** (+0.0043 -> -0.2037), with the argmax moving from gross 1.00 at
  5 of 5 bands to **gross 0.50 at 5 of 5 bands**. The sign change sits between phi 0.25 and 0.50 on
  BOTH panels (U56 -0.033 -> +0.101). 2119(D)'s "0.0013 across the dial" is confirmed for the
  unsleeved ladder and destroyed by what is purely an accounting choice.

  **THE ANSWER, PART 2 — THE PICK DULY MOVES, AND IT MOVES THE WRONG WAY FOR 4b.** Rule 8 (params
  on 2009-2016 alone, 2017-2026 read once) moves off the no-sleeve cell in **8 of 16** arm x panel x
  chooser instances, always DOWN the gross dial and **never off band c = 0.08 (16 of 16)** — the
  sleeve moves gross only, exactly the dial 2119 said the verdict turns on. Scored against the
  no-sleeve-picked cell priced INSIDE the same arm, **7 of 8 moves raise OOS Sharpe (mean +0.0459)**
  but cost **-2.55 pp OOS CAGR** and hand back +4.51 pp of drawdown. CAGR is 4b's sole binding leg
  here (**the two Sharpe legs bind in 0 of 150 fails**), so the move trades away the one thing 4b is
  short of. Fitted-pick mean OOS rank **9.75 of 25** against a 13.0 coin-flip null. **4b OOS 5 of 16
  fitted picks, 4b FULL 4 of 16, 4a OOS 2 of 16.**

  **ONE KEEP-*4a* CANDIDATE, RECORDED NOT RECOMMENDED — AND IT IS THE RECORD'S FIRST ROBUST 4a
  PASSER ON THIS LADDER.** Chooser C1 reaches **phi = 0.00 / c 0.08 / g 0.50 on BOTH panels**: U56
  FULL **6.51% / 1.3084 / -8.92%** (halves 1.3619/1.2719), OOS 7.12% / 1.3576 / -8.92%; B136 FULL
  6.49% / 1.2761 / -9.17% (1.3908/1.1708), OOS 6.60% / 1.2912 / -9.17% — against a live book at
  1.2010 / -12.05% (U56) and 1.0972 / -12.24% (B136). It holds 4a at **15 of 15** offset x cost cells
  to 25 bps (U56 FULL/IS) and **20 of 20 including 50 bps** (B136), where the unsleeved arm passes 4a
  at **0 of 25**. Per-arm 4a counts of 25 (U56 FULL): NOSLEEVE 0, phi 0.00 **13**, phi 0.25+ 0.

  **WHY IT IS DEMOTED: AN IDLE-NAV-MATCHED 4a.** PROTOCOL 4a scores against a live book whose idle
  NAV earns 0%, so a swept candidate collects a credit its comparand is denied. Re-scored against
  the live cell OF ITS OWN ARM (c0.03 / g0.75 / phi 0.00 — same sweep on both sides, so only the
  band x gross choice is priced), the candidate holds **17/20 U56 FULL and 19/20 U56 IS but 0 of 20
  U56 OOS** (dH1 -0.0441), while B136 keeps 20/20 FULL and 16/20 OOS. **One panel passes, one
  fails** — the same coin-flip failure mode 2221 hit on the other dial. And the sweep applied to the
  LIVE cell as it stands is worth +0.50 pp CAGR / +0.067 Sharpe (U56 FULL), passes 4a at d = 0,
  **flickers across weekday offsets at 10 bps (1,0,1,1,0) and dies at 25 bps on both panels**.

  **CROSS-LANE REPLICATION.** `B136 / phi 0.25 / c 0.08 / g 0.750` reproduces idea 2221's recorded
  KEEP-4b candidate to four decimals in every published number (FULL 11.06% / 1.1520 / -17.34%, OOS
  11.01% / 1.1399 / -17.34%). 2221 pinned gross at the live 0.75; **a free gross dial lands on 0.75
  anyway on that panel**, so the pin was not binding. Its OOS CAGR margin over the 4b floor is
  nevertheless **+0.33 pp against a 0.35 pp offset spread** — inside its own scheduling noise.

  **VERDICT: PARK the T-bill sweep, KILL the filed hope.** The pick moves, the movement is
  systematic and mechanically understood, and it buys Sharpe with the currency 4b is short of.
  **NO RULES CHANGE.** RULES.md / PROTOCOL.md / scan.py / bot.py / baseline.py untouched.
  **Survivorship (rule 9):** U56 and B136 are current-constituent panels; every level is optimistic
  and this is a within-tape contrast only. The sleeve further assumes SHY/SPY trade at the panel's
  adjusted closes at the same 10 bps and weekly cadence, and that the idle NAV is genuinely
  sweepable — SHY total return is an upper bound on what a real cash sweep pays.
  Script `research/backtests/2026-09-22_idle-sleeve-moves-the-rule-8-pick_C.py`, addendum
  `..._C.addendum.py`, results `..._C.result.md`, memo `..._C.memo.md`.

## 2026-09-22 — idea 2207 (lane C): IS THE KEEP-4b CANDIDATE A *REBALANCE-FREQUENCY* OBJECT? **ANSWERED = PARTIALLY — THE PASS SET MOVES WITH CADENCE, THE CORE CELL DOES NOT, AND CADENCE CREATES NOTHING**

  **WHERE THIS COMES FROM.** Every band x gross verdict in the record — 2119's ladder, 2121's
  chooser study, 2125's realised-gross reading, 2211's zero-parameter comparand — is priced
  WEEKLY, because that is the cadence RULES v2 happens to run. Nobody had counted the weekly
  convention as a dial. This run prices the identical 25-cell ladder at D / W / 2W / M.

  **THE GRID.** 2 panels x 25 cells (band {0,0.02,0.03,0.05,0.08} x gross {0.50..1.00}) x 4
  cadences = 200 books, each at 0 / 10 / 25 bps = **600 published rows**. Two tuned dials and no
  more: CADENCE and GROSS (the band is reported at all five rungs; 0 bps is the mechanism read
  only). **5 of 5 gates PASS** — G1 max|d| 0.000e+00 against `engine.backtest` at D/W/M, G3 the
  ladder's centre cell IS `baseline.rules_v2_weights` (max|d| 0.000e+00), G2 0 differing mask rows
  and |2W| 489 == ceil(977/2). Anchors reproduce the record: SPY U56 15.14% / 0.8851 / −33.72%,
  live RULES v2 (W) @10 bps 8.62% / 1.2010 / −12.05%, OOS 9.46% / 1.2767 / −12.05%.

  **THE ANSWER, PART 1 — THE SET MOVES.** 4b FULL passes of 25: U56 @10 bps **D4 / W5 / 2W5 / M3**,
  @25 bps D2 / W4 / 2W5 / M3; B136 @10 bps D1 / W4 / 2W4 / M2, @25 bps D1 / W1 / 2W0 / M2. Pass-set
  Jaccard against WEEKLY: **median 0.550**, range 0.000–1.000 over 12 panel x cost x cadence
  comparisons. Cells clearing 4b at ALL FOUR cadences: U56 **2** @10 bps / **1** @25 bps, **B136 0
  at either rung** — so the record's B136 band verdicts are cadence artefacts, two of them holding
  at exactly one cadence. Of the 14 weekly 4b passers, **26 of 42** cadence re-reads still pass.

  **THE ANSWER, PART 2 — BUT THE WEEKLY CONVENTION IS NOT CHERRY-PICKED.** 2W has the highest FULL
  Sharpe on every panel x cost (U56 @10 bps 1.2252 vs W 1.2011) and weakly dominates W on pass
  count and on 4b OOS passes (8 vs 6). Weekly is a CONSERVATIVE choice that leaves a little on the
  table, not a dial tuned to flatter the record.

  **MECHANISM: TWO DIFFERENT FAILURE MODES.** The CAGR floor is the sole binder at every cadence
  (18–24 of 25 cells), but the DD leg fail rate is **0.000 at D / W / 2W and 0.120 (U56) / 0.200
  (B136) at M**. At 0 bps the pass count is D5 / W5 / 2W5 / M3 (U56), so **the daily collapse is
  pure trading cost** (5 → 4 → 2 at 0 → 10 → 25 bps; B136 5 → 1 → 1) while **the monthly collapse
  is timing, present already at zero cost**. Turnover/yr D 3.17x / W 1.89x / 2W 1.51x / M 1.17x.

  **RULE 8, 2017–2026 READ ONCE.** Cadence x gross chosen on 2009–2016 IS rows only at the live
  band. All three legal choosers agree and pick `b0.03_g1.00` at the **M** cadence on U56: OOS
  12.82% / 1.2252 / −18.81%, 4b OOS PASS but **OOS rank 16 of 20** — the IS view prefers the
  cadence that spends drawdown. The zero-parameter MAXGROSS_W picks W and gets **2.9 pp less
  drawdown** (12.67% / 1.2760 / −15.91%). **Fitting premium for choosing cadence in-sample:
  −0.0075 OOS Sharpe**, extending 2211's zero-premium finding from the gross dial to the cadence
  dial. Fitted picks: 4b OOS 16 of 24, 4b FULL 19 of 24, **4a 0 of 24 in either window**.

  **ONE KEEP-4b CANDIDATE, RECORDED NOT ADOPTED.** U56 band 0.03 / gross 1.00 at W or 2W — the
  only cadence-invariant cell on the ladder (8 of 8 cadence x cost cells). W @10 bps FULL 11.53% /
  1.2009 / −15.91% (halves 1.2282 / 1.1799), OOS 12.67% / 1.2760 / −15.91%; 2W FULL 11.81% /
  1.2141 / −15.99%, OOS 13.10% / 1.3097 / −15.99%. It FAILS path 4a (drawdown −15.9% against the
  live book's −12.05%), its CAGR margin over the 4b floor is under 1.3 pp (inside the range
  2042 / 2090 found unresolvable at 95%), and its whole edge over the live book is the gross dial
  that 2211 showed needs no in-sample data. **NO RULES CHANGE.** RULES.md / PROTOCOL.md / scan.py /
  bot.py / baseline.py untouched. **Survivorship (rule 9):** U56 and B136 are current-constituent
  panels; every level here is optimistic and this is a within-tape cadence contrast only.
  Script `research/backtests/2026-09-22_band-ladder-rebalance-cadence_C.py`, results
  `..._C.result.md`, memo `..._C.memo.md`.

## 2026-09-22 — idea 2211 (lane cloud): DOES ANY IS-ONLY CHOOSER ON THE BAND LADDER BEAT THE ZERO-PARAMETER RULE "TAKE MAX GROSS"? **ANSWERED = NO — IT IS A COIN FLIP, AND ON THE TWO PANELS THE RECORD USES THE FITTING PREMIUM IS ZERO OR NEGATIVE**

  **WHERE THIS COMES FROM.** Idea 2119 found the 4b verdict on the band x gross ladder turns
  entirely on gross; idea 2125 found an information-free ranking reaches the same cells as the
  real one; idea 2121 (this lane, earlier today) found IS Sharpe monotone in gross 40 of 40
  blocks and, as a by-product on ONE family against ONE pinned comparand, that a zero-parameter
  rule had the highest mean OOS Sharpe of nine rules priced. This run makes that by-product the
  question, with a WIDER comparand family, a NO-BAND control and a THIRD panel.

  **WHAT IS NEW.** (1) The comparand is a FAMILY: all five bands at g = 1.00 are separate
  zero-parameter rules, so a fitted chooser must beat the BEST of them. (2) EWALL -- equal-weight
  every priced name at gross 1.00, weekly, no band, no signal, no parameter of any kind -- asks
  whether the band device (the live book's whole mechanism) earns anything. (3) SMALL, the
  sub-$2B panel, with the mandatory hygiene (gate G5: 54 tickers with max_1d_move >= 1.0 dropped
  BEFORE pricing, 665 surviving) -- the record's band x gross verdicts are all U56/B136.
  300 grid rows and 168 picks published; 6 of 6 gates PASS (G3 max|d| 0.000e+00, G1 0.000e+00).

  **THE ANSWER.** The best fitted chooser beats the best zero-parameter rule on OOS Sharpe in
  **6 of 12 panel x cost instances** -- a coin flip -- and the winning margins (+0.0012 U56@10,
  +0.0005 SMALL@10, +0.0016 U56@0) sit INSIDE the record's own 0.0145 seed-noise floor (871).

  **THE FITTING PREMIUM.** (fitted mean - MAXGROSS-family mean), mean over cost rungs:
  **U56 -0.0288 OOS Sharpe / -1.81 pp OOS CAGR; B136 +0.0056 / -1.12 pp; SMALL +0.0334 /
  -0.22 pp.** Mean OOS rank of a fitted pick among 25 cells, where a coin sits at 13.0:
  **U56 18.1 (worse than a coin), B136 12.9 (a coin), SMALL 6.5.** SMALL is the only panel where
  fitting beats a coin and it is also the panel where nothing clears the bar.

  **THE MECHANISM: five of seven choosers pick the WORST cell on the ladder.** U56 at 10 bps,
  IS_SHARPE / IS_MINMARG / IS_CAGRSLACK / IS_LEGS all take b0.08_g1.00, **OOS rank 25 of 25**
  (12.00% / 1.1625 / -19.05%), while the zero-parameter MAXGROSS_b0.02 is rank 5 (12.53% /
  1.2784 / -15.65%) and MAXGROSS_b0.03 rank 10. Eight years of in-sample fitting steers AWAY
  from the good cells, which is 2121's inverted-gradient finding showing up as a rank.

  **THE NO-BAND CONTROL: the band is a DRAWDOWN instrument, not a return instrument.** EWALL
  earns OOS CAGR 18.28% (U56) / 18.27% (B136) / 11.48% (SMALL) against the band books' 10.5-12.7%
  / 10.3-11.0% / 4.5-5.3%, and **all 60 of 60 band cells at g = 1.00 are SHALLOWER than EWALL**,
  by 11-25 pp. EWALL consequently FAILS 4b on every panel at every rung (OOS MaxDD -29.2% /
  -32.7% / -44.4% against the -20.2% cap). So the band device is real and it is a drawdown
  device -- consistent with 1534's pooled dMaxDD -- but its Sharpe edge is cost-fragile: band
  cells beat EWALL 5/5 on U56, **4/5 then 0/5 on B136 at 10 then 25 bps, and 2/5 then 0/5 on
  SMALL at 0 then 10 bps.**

  **NEW TO THE RECORD: THE FAMILY DOES NOT PORT TO SMALL CAPS.** On the sub-$2B panel, **0 of 25
  cells x 0 of 7 choosers x 0 of 7 zero-parameter rules clear 4b, at any of the four cost rungs,
  in any window.** Best OOS Sharpe anywhere 0.5866 against SPY 0.8751; the CAGR floor is missed
  by 5-8 pp everywhere; RULES v2 itself reads 3.64% / 0.5458 / -14.16% OOS there. Survivorship
  makes this verdict STRONGER: SMALL is a current-constituent screen, so the family fails on a
  tape already tilted in its favour.

  **PATH 4a: 1 of 21 fitted picks at 10 bps** (IS_DD on SMALL, b0.08_g0.50, the de-grossed
  corner), and that pick fails 4b on every leg.

  **NO KEEP CANDIDATE. NO RULES CHANGE.** RULES.md / PROTOCOL.md / scan.py / bot.py /
  baseline.py untouched. **Survivorship (rule 9):** all three panels are current-constituent;
  SMALL is the worst of the three and no absolute number in this run is an achievable return.
  Script `research/backtests/2026-09-22_zero-parameter-comparand-on-the-band-ladder_cloud.py`,
  results `..._cloud.result.md`.

## 2026-09-22 — idea 2121 (lane cloud): CAN AN IS-ONLY CHOOSER THAT *SEES GROSS* BEAT IS SHARPE ON A BAND x GROSS LADDER? **ANSWERED = NO — AND 2119'S PREMISE IS RETIRED: IS SHARPE WAS NEVER COIN-FLIPPING GROSS**

  **THE QUESTION.** Idea 2119 laddered the live book over band x gross, found all 16 of its 4b
  passes at gross 1.00 (the verdict turns ENTIRELY on gross) while IS Sharpe — the chooser the
  record habitually uses for rule 8 — moves only 0.0013 (U56) / 0.0026 (B136) across the WHOLE
  gross ladder, and concluded that "rule 8 resolves BAND and COIN-FLIPS GROSS". This run scores
  legal IS-only choosers that DO see the dial against IS Sharpe on the same 25-cell ladder.

  **THE SETUP.** `baseline.rules_v2_weights`'s own form on its own two dials: band
  {0.00,0.02,0.03,0.05,0.08} x gross {0.50,0.60,0.75,0.85,1.00}, weekly, t+1, panels U56 and
  B136, costs {0,10,25,50} bps, 200 grid rows and 72 picks all published. Seven legal IS-only
  choosers taken VERBATIM from ideas 2087/2109 (IS_SHARPE, IS_MINMARG, IS_CALMAR, IS_CAGRSLACK,
  IS_LEGS, IS_DD, CELL_ALPHA). 5 of 5 gates PASS (G3 max|d| 0.000e+00 — the ladder's centre cell
  IS the live book; G1 max|d| 0.000e+00 against `engine.backtest`).

  **THE PREMISE IS HALF RIGHT.** The named choosers really do see gross: gross share of each IS
  statistic's own spread at 10 bps is IS_SHARPE **0.015 / 0.025** against IS_MINMARG 0.860 /
  0.826, IS_CAGRSLACK 0.860 / 0.826, IS_DD 0.825 / 0.855 — 34-56x more sensitive. IS_SHARPE's
  whole-ladder gross spread reproduces 2119 exactly (0.0010 / 0.0022).

  **AND IT CHANGES NOTHING — 5 of 7 choosers pick gross 1.00 in 8 of 8 instances, IS_SHARPE
  AMONG THEM.** The only chooser that departs from IS Sharpe is IS_CALMAR, and it departs on
  the BAND, not the gross.

  **WHY: FLAT IS NOT THE SAME AS BLIND.** Over all 40 (panel x cost x band) blocks, **IS Sharpe
  is monotone INCREASING in gross in 40 of 40 and its argmax is g=1.00 in 40 of 40.** A
  0.0021-wide gradient that never once reverses is a DETERMINISTIC argmax, not a coin flip.
  2119's "coin-flips GROSS" reading is retired, and with it the motivation for the whole
  gross-seeing-chooser family on this ladder.

  **THE SIGN FINDING, which is the one that matters.** On the same 40 blocks OOS CAGR is
  monotone UP in gross 40/40, while **OOS Sharpe is monotone DOWN 30/40 and never peaks at
  g=1.00 (0/40)**. Every legal chooser walks UP the gross ladder; risk-adjusted out-of-sample
  performance walks DOWN it. The picks are "right" only because the 4b CAGR floor is an
  exposure bar — idea 2125's conclusion, reached independently from the chooser side.

  **THE OOS VERDICT SPREAD (the number the idea asked for).** Per instance the 7 choosers land
  on **3-4 distinct cells**, OOS Sharpe spread **0.0187-0.1322**, OOS MaxDD spread 11.0-11.3 pp,
  and they **disagree on the 4b OOS verdict in 7 of 8 instances**. Idea 2109's selection-width
  finding replicates here: a single-chooser rule-8 verdict on this ladder carries ~0.1 of
  unreported OOS Sharpe and a whole 4b verdict.

  **THE KILL: NO FITTED CHOOSER BEATS A RULE THAT READS NO IN-SAMPLE DATA.** Mean OOS Sharpe
  over the 8 instances: **MAXGROSS (zero parameters — live band 0.03, top gross rung, no IS read
  at all) 1.1579**, the highest of all nine rules, against IS_DD 1.1571, IS_CALMAR 1.1434,
  RANDCELL 1.1361, CELL_ALPHA 1.1299 and IS_SHARPE = IS_MINMARG = IS_CAGRSLACK = IS_LEGS 1.1089;
  mean OOS CAGR 0.1125 vs 0.1128. Fitting 25 cells on eight years of in-sample data buys
  **-0.049 of OOS Sharpe and -0.0003 of OOS CAGR** against reading nothing. The fitted rules win
  the 4b COUNT (7/8 vs 4/8) only by taking band 0.08, whose extra exposure clears the CAGR floor
  more often while being the WORST band on OOS Sharpe (U56 1.1625 vs 1.2784 at b0.02).

  **RULE 8, 2017-2026 READ ONCE, 10 bps.** U56: the four gross-blind choosers -> b0.08_g1.00
  OOS 12.00% / 1.1625 / -19.05% (4b FULL+OOS PASS); IS_CALMAR -> b0.02_g1.00 OOS 12.53% / 1.2784
  / -15.65% (PASS); MAXGROSS -> b0.03_g1.00 OOS 12.67% / 1.2760 / -15.91% (PASS). B136: the four
  -> b0.08_g1.00 OOS 10.98% / 1.0921 / -19.50% (PASS); IS_CALMAR and MAXGROSS both FAIL 4b OOS
  (10.47% / 1.1006 / -16.16%). Benchmarks OOS: RULES v2 9.46% / 1.2767 / -12.05% (U56) and
  7.85% / 1.1017 / -12.24% (B136); SPY 15.29% / 0.8751 / -33.72%. **PATH 4a: 0 of 72 picks pass
  anywhere.**

  **PARK by-product, recorded not promoted.** `U56 band 0.02 / gross 1.00 weekly`: FULL 11.33% /
  1.1934 / -15.65% (halves 1.206 / 1.186), OOS 12.53% / 1.2784 / -15.65%, clears 4b FULL+OOS at
  0/10/25 bps. 2119 PARKed this cell as UNREACHABLE (rank 11th on IS Sharpe); this run shows it
  IS reachable, by 1 of 7 legal choosers. It stays PARK because (i) it FAILS 4b inside the IS
  window itself, (ii) its chooser fails 4b OOS on B136, and (iii) the zero-parameter MAXGROSS
  matches it. Memo `research/backtests/2026-09-22_gross-seeing-is-chooser-on-band-gross-ladder_cloud.memo.md`.

  **NO RULES CHANGE.** RULES.md / PROTOCOL.md / scan.py / bot.py / baseline.py untouched.
  **Survivorship (rule 9):** U56 and B136 are current-constituent lists; all absolute CAGR and
  drawdown levels here are optimistic, and this run is a within-tape chooser contrast only.
  Script `research/backtests/2026-09-22_gross-seeing-is-chooser-on-band-gross-ladder_cloud.py`,
  results `..._cloud.result.md`.

## 2026-09-22 — idea 2125 (lane C): IS THE 4b CAGR FLOOR REACHABLE AT ALL BELOW GROSS 1.00? **ANSWERED = YES, DOWN TO GROSS 0.50 — 2119's "PURE EXPOSURE BAR" READING IS RETIRED — BUT THE DEVICE THAT REACHES IT IS NOT A NON-EXPOSURE DEVICE AND AN INFORMATION-FREE PLACEBO REACHES IT AT THE SAME CELLS. KILL, no new KEEP, no rules change.**

  **THE QUESTION.** Idea 2119 laddered the live band book over band x gross and found all 16
  of its 4b passes sitting at gross 1.00 on both panels, every de-grossed cell (g <= 0.85)
  dying on the CAGR floor while its DD leg never binds — i.e. on the BAND family the 4b CAGR
  floor is a pure EXPOSURE bar. This run asks whether that is a property of the BAR or of the
  FAMILY: put a NON-EXPOSURE device on the same book (concentration, a holding count N) and
  publish the lowest gross at which any book clears the floor.

  **THE BOOK.** RULES v2's own form with ONE new dial: band 0.03 fixed at the live value;
  among the in-band names hold the top N by the record's own no-vol-scaler composite at g/N
  each, shortfall to CASH, never re-spread. N=ALL is `baseline.rules_v2_weights` bit-identical
  (gate G3 max|d| 0.000e+00). Exactly two tuned dials — gross {.50,.60,.75,.85,1.00} x
  N {5,10,20,40,ALL} — and all 1,800 grid points are published. 4 of 4 gates PASS.

  **THE ANSWER, AND THE PUBLISHED NUMBER.** At 10 bps the de-grossed cells clear the CAGR
  floor at **13 / 10 / 14 of 20** (U56 FULL/IS/OOS) and **13 / 14 / 13 of 20** (B136), and the
  **LOWEST gross clearing the floor is 0.50 — the grid's own lower edge — on 6 of 6 blocks**
  (N=5 and N=10). Lowest gross that is a FULL 4b PASS: 0.50 (U56 all three windows, B136 IS),
  0.60 (B136 FULL), 0.75 (B136 OOS). The floor is a property of the FAMILY, not of the BAR.

  **BUT NOMINAL AND REALISED GROSS COME APART BY 41%.** Realised mean gross (U56, FULL): the
  N=ALL band book runs **0.355 / 0.426 / 0.533 / 0.604 / 0.710** at nominal .50/.60/.75/.85/
  1.00 — about 0.71x nominal, because out-of-band weight is cash — while every finite-N book
  runs **~1.00x nominal** (there are >= N names in band on almost every date; mean names held
  5.0 / 9.9 / 19.3 / 35.2 against the live book's 38.4 of 56). At the same NOMINAL g=0.50 the
  concentrated book carries 41% more REALISED exposure. The idea's question was posed in the
  nominal dial and is answered in the realised one.

  **MATCHED-REALISED-GROSS CONTROL: a variance trade, monotone in N.** All 77 floor-clearing
  cells with g <= 0.85 against the plain N=ALL book scaled to the same realised mean gross
  (max mismatch 1.8e-04): CAGR higher at **76 of 77** (median **+4.29 pp**), Sharpe higher at
  only **25 of 77** (median **-0.0936**), shallower at only **2 of 77** (median **-5.51 pp**).
  Median (dCAGR, dSharpe, dMaxDD) by N: 5 (+9.26, -0.104, -9.99) / 10 (+4.65, -0.137, -6.01) /
  20 (+3.05, -0.092, -3.74) / 40 (+1.98, -0.005, -1.00) / ALL (-0.00, +0.000, +0.00). It buys
  CAGR with drawdown — which is the trade the 4b DD cap exists to price.

  **THE DECISIVE CONTROL.** ALPHA (alphabetical by ticker, zero information; priced, never
  selected on) clears the floor at 9-13 of 20 de-grossed cells per block against TOP's 10-14,
  takes **31 of 120** de-grossed full-4b passes against TOP's **26**, and **7 of 50** triple-
  window (FULL and IS and OOS) 4b cells against TOP's **3** — and all three of TOP's triple-
  window cells (U56 g=.50/N=5, U56 g=.85/N=40, B136 g=.75/N=40) are ALPHA passers too. The
  composite still separates TOP from BOTTOM (best FULL CAGR 30.02% vs 13.39%; BOTTOM takes 5
  of 120), so the ranking is not noise — but **what reaches the floor below gross 1.00 is
  CONCENTRATION on a current-constituent tape, not the chooser.**

  **RULE 8, 2017-2026 READ ONCE: reachable, but NOT BY RULE 8.** The IS-Sharpe chooser takes
  max gross x max concentration on both panels. U56 g=1.00/N=5 -> OOS **30.56% / 1.0376 /
  -36.53%** (halves 1.107/0.975) against SPY OOS 15.29%/0.8751/-33.72% and RULES v2 OOS
  9.46%/1.2767/-12.05%: 4b **FAIL** on the DD leg by **-16.30 pp** while clearing CAGR by
  +19.86 pp. B136 g=1.00/N=10 -> OOS 21.29%/0.8601/-32.95%, 4b FAIL on DD (-12.72 pp) and H1
  (-0.0668). **4a is 0 of 25 at every panel x window.** The one U56 cell passing 4b in all
  three windows (g=.50/N=5: FULL 14.99%/1.1022/-19.70%, OOS 15.45%/1.0310/-19.70%, IS
  14.43%/1.2432/-13.01%, realised gross 0.501) is unreachable by the IS chooser AND is
  reproduced by the ALPHA placebo — **not even a PARK**.

  **COST.** The reach survives 25 bps on U56 and dies at 50 bps on 4 of 6 blocks; the
  concentrated books turn over 19-23x/yr against the live book's much lower rate.

  **CAVEAT, STATED.** Survivorship (PROTOCOL rule 9) is load-bearing here in a way it usually
  is not: U56/B136 are current-constituent lists and a holding-count device concentrates into
  exactly the names the list was selected on, so every absolute CAGR at small N is optimistic
  by an unknown and INCREASING amount as N falls. The matched-gross contrast and the placebo
  rankings are WITHIN-TAPE and carry the verdict; neither repairs the level. Band held fixed
  at the live 0.03, so nothing here speaks to band x N interaction. RULES v2 untouched.

## 2026-09-22 — idea 2077 (lane C): THE BAND BOOK'S FINANCING FRONTIER. **ANSWERED — FINANCING IS NOT THE BINDING CONSTRAINT; THE 4b DRAWDOWN CAP IS, AT 0%/yr TOO. KILL of the financing hypothesis. NO NEW KEEP, one PARK memo, no rules change.**

  **THE QUESTION.** Idea 2085 found leverage on the live band book Sharpe-neutral across gross
  0.75->2.00 with the 4b DD cap binding around 1.25-1.5, but modelled financing as a flat rate
  on borrowed gross sampled at {0,3,6}%/yr on ONE cell. The whole levered case rested on that
  unpriced assumption. This run prices the frontier: 72 cells (2 panels x 6 financing models
  {0,2,4,6,8 %/yr flat, TV_SHY} x 6 gross), band .03 / weekly / 10 bps all fixed at the live
  book's values. Exactly two tuned dials, FIN MODEL and GROSS.

  **THE MECHANISM — nominal gross is a CAP, not a level.** At nominal 1.25 the band book's mean
  HELD gross is **0.888** (U56) / **0.887** (B136): it borrows on **43.1%** / **40.1%** of days
  and only **7.6%** / **8.7%** of NAV when it does. Mean borrowed 0.033 / 0.035. So the bill at
  8%/yr on that rung is **26 bps/yr** and at the TV proxy **12 bps/yr**.

  **THE ANSWER.** The 4b-passing set is **IDENTICAL at all six financing models on both panels**
  — gross 1.00 and 1.25, never >= 1.50 — and every rung >= 1.50 fails the DD cap at **zero**
  financing (U56 1.50: MaxDD -23.38% vs a -20.23% cap). Break-even r* (flat rate at which a
  levered cell's CAGR falls back to gross 1.00's): **78.94% / 68.66%** at g1.25, 31.70 / 30.13
  at 1.50, 20.92 / 19.44 at 2.00 — **24x** TV_SHY's own 3.24%/yr mean at 1.25. Break-even
  GROSS: **none exists** on this ladder; at every rung 0-8%/yr all four levered rungs still
  out-CAGR gross 1.00. 4a: **0 of 72**.

  **BUT FINANCING IS PROCEDURALLY DECISIVE.** On B136 the IS-Sharpe chooser prefers gross 1.25
  at 0%/yr by **0.00089** of IS Sharpe and flips to gross 1.00 at EVERY non-zero rung, turning
  an OOS 4b PASS (13.10% CAGR) into a FAIL (10.47% vs a 10.68% floor, missed by 21 bps). A cost
  that needs 69%/yr to matter economically moves the capital pick at 2%/yr — the chooser
  fragility of ideas 2087/2101, reached from a different direction.

  **RULE 8, 2017-2026 READ ONCE: 4 of 6 arms clear 4b OOS, 0 of 6 clear 4a.** U56 picks gross
  1.25 at every financing model -> OOS **15.74% / 1.263 / -19.70%** (halves 1.418/1.093) against
  SPY 15.29%/0.875/-33.72% and RULES v2 9.46%/1.277/-12.05%. **Idea 914's clause kills it**: DD
  margin **+0.54 pp** (U56) / **+0.24 pp** (B136) against its own 5-offset DD spread of 3.00 /
  2.86 pp, and the verdict holds at only **4 of 5** offsets.

  **PARK, NOT KEEP.** The one weekday-robust 4b passer — U56, band .03, **gross 1.00** (the live
  book with the de-gross removed), DD margin +4.32 pp vs a 2.40 pp spread, 5 of 5 offsets — is
  **unreachable by rule 8**: IS CAGR 10.16% against the IS 4b floor of 10.47%, illegal for a
  2016 chooser by 31 bps. It also fails 4a and fails on B136. Memo filed; RULES v2 unchanged.

  **CONVENTION, REPORTED NOT PICKED ON.** Letting idle NAV earn (fin - 150 bps) instead of 0%
  lifts U56 gross 0.75 from 8.62% to 11.97% at 8%/yr and makes the LIVE de-grossed book a 4b
  FULL passer at FLAT6/FLAT8. The record's cash convention is load-bearing for the live book's
  own 4b standing in a high-rate world — the opposite direction from the one this idea chased.

  **CAVEAT, STATED.** No clean bill instrument is cached (no BIL/SHV), so TV_SHY is built from
  SHY's own trailing 252d total return (+150 bps, floored at 0, lagged 1d). SHY carries ~1.9y
  duration, so the proxy UNDERSTATES funding when rates rise (its 2022 reading floors to the
  spread). The FLAT ladder and the model-free break-even r* carry the verdict; the proxy is a
  path-shape experiment only. Survivorship: current constituents on both panels.

## 2026-09-22 — idea 2115 (lane C): IS THE REBALANCE-OFFSET SPREAD A COST ARTEFACT OR A PATH ARTEFACT? **ANSWERED, DECISIVELY — PATH, AT 162 OF 162 CELLS. KILL THE COST READING. NO NEW BOOK, NO RULES CHANGE.**

  **THE QUESTION.** Idea 914 killed a KEEP-4b candidate because its DD margin was smaller than the
  same book's spread across five weekly rebalance offsets, and idea 2119 (lane B, the same day)
  found only 7 of 16 ladder passes survive 5 of 5 offsets. Both treat the spread as given. If the
  spread were a turnover-TIMING BILL it must collapse toward zero at 0 bps and 914's clause would
  be a statement about the BROKER that better execution retires; if it is PATH SAMPLING it
  survives at zero cost and the clause is a statement about the RULE that nothing retires.

  **THE GRID.** Three of the record's own fixed shapes — BAND03_G075 (live RULES v2), TOP20 (the
  2026-09-04 first KEEP-4b shape) and EWELIG — x 2 panels x 4 cadences x 4 cost rungs x 5 offsets
  x 3 windows = **1,440 scored books, all published** (`.grid.csv.gz`). Exactly two tuned dials,
  COST RUNG and CADENCE; the offset is a MEASUREMENT and the reported book is ALWAYS d=0.

  **THE ANSWER.** Pre-registered buckets (COST if S(0) <= 0.10*S(50), PATH if S(0) >= 0.50*S(50)):
  **PATH 1.000 / MIXED 0.000 / COST 0.000** over 162 cells, and separately on all three legs
  (CAGR 54/54, Sharpe 54/54, MaxDD 54/54). **Median S(0)/S(10) = 1.0003** (min 0.889, max 1.100) —
  the WHOLE of PROTOCOL's own 10 bps offset spread is already there at ZERO cost. Slope |dS/dc|
  median **1.16e-05 per bp** against spread levels of 0.001-0.19 in the leg's own unit. B1c on the
  clip-free offsets {0,1,2} alone: PATH 0.988, median S0/S10 1.000.

  **AND THE ARITHMETIC AGREES — this is a split, not a fit.** Costs never touch the held path in
  this engine (gate G5, 0.000e+00), so `net_d(c) - net_0(c) = [gross_d - gross_0] - (c/1e4)*
  [turn_d - turn_0]` EXACTLY. At PROTOCOL's 10 bps **|COST_d|/|PATH_d| median 0.0072** — the
  weekday cost bill is seven tenths of one percent of the weekday path difference — and cost
  dominates in **0.0069** of 144 offset pairs (0.0358 / 0.0139 at 50 bps). By book 0.0036 /
  0.0065 / 0.0126; by cadence Q 0.0031, M 0.0067, W 0.0185.

  **IDEA 914's CLAUSE IS HARDENED, NOT RETIRED.** The cost rung does move how many books pass 4b
  (9 -> 6 -> 5 -> 2 d=0 passes at 0/10/25/50 bps) but that is the book's LEVEL dying of costs, not
  the spread shrinking. The share of d=0 4b passes whose EVERY leg margin exceeds its own offset
  spread runs **0.111 -> 0.000 -> 0.000 -> 0.000**: at PROTOCOL's own rung **zero of six** clear
  it and only two of six are 5-of-5-offset stable. The binding leg is DRAWDOWN at every rung.
  Because the spread is cost-invariant while the margins shrink with cost, **the clause can only
  get harder as execution assumptions get more honest, never easier** — the record cannot buy its
  way out of weekday fragility with better fills.

  **CAPITAL ARM — NO NEW KEEP.** Rule 8 with both dials chosen on IS 2009-2016 at d=0 by IS
  Sharpe, 2017-2026 read once; the cost rung is not a real choice (PROTOCOL rung 2 fixes it), so
  the headline picks CADENCE at 10 bps and the both-dials-free pick is a sensitivity only.
  Headline OOS **4b 1 of 6, 4a 2 of 6**; path 4a **10 of 216** d=0 cells (EWELIG 9/72,
  BAND03_G075 1/72, TOP20 0/72), path 4b 22 of 216, all TOP20. The single OOS 4b pass,
  `U56/TOP20/monthly @10bps` (FULL 14.70%/1.203/-19.51%, H1 1.211 H2 1.204; OOS
  16.68%/1.284/-19.51%; SPY OOS 15.29%/0.875/-33.72%; RULES v2 OOS 9.46%/1.277/-12.05%), is the
  record's **own 2026-09-04 shape at its month-end phase**, already de-certified by idea 879
  (7 of 21 monthly offsets at gross 0.75) and idea 956 (fails 16 of 21 DOM phases, pass-share
  0.238). Its OOS DD margin is **+0.723 pp against its own 2.258 pp OOS DD spread**, and this run
  proves that spread is 100% path. **Not proposed, no memo, rule 6 untouched;
  RULES.md / scan.py / bot.py / baseline.py unmodified.**

  **GATES 7/7 PASS.** G1 local `run()+net()` == `engine.backtest(W,10bps)` 0.000e+00; G2
  `offset_mask(.,0,R)` == `rebalance_mask(.,R)` 4/4 cadences 0 diffs; G3 BAND03_G075 ==
  `baseline.rules_v2_weights` 0.000e+00; G4 cadence D offset masks identical (the structural zero
  the D spread must be) 0 diffs; G5 cost linearity 0.000e+00, which is what makes the split exact;
  G6 clipping census published (clip-free {0,1,2}; W d3 = 2, d4 = 175) with B1 re-read on them as
  B1c rather than the bar quietly widened; G7 SPY offset-invariant by construction.

  **LIMITS, STATED.** SURVIVORSHIP (rule 9): U56 and B136 are current-constituent lists, so every
  absolute level is optimistic; this is a WITHIN-TAPE contrast — same names, same dates, only the
  rebalance weekday and the cost rung move — and it does not repair the level. The cost model is a
  flat bps-on-turnover bill, so a spread driven by weekday-varying SLIPPAGE rather than by
  turnover volume would be invisible here; the claim is about the record's own cost convention,
  which is the convention every 4b verdict was scored under. Cadence D is a structural zero and is
  excluded from every share above.
  `research/backtests/2026-09-22_offset-spread-cost-vs-path_C.py`

## 2026-09-20 — SUNDAY REVIEW: the strongest standing KEEP-candidate was re-verified and **NOT PROMOTED**. **RULES v2 STANDS. NO RULES CHANGE THIS WEEK.**

  **THE CANDIDATE.** Ranking every KEEP-candidate row in LEADERBOARD.md by min(H1, H2) Sharpe puts
  one row first by a clear margin: idea 142's by-product, `u56 / S3-50 + band3-rw @10 bps` —
  ranked top-20 blended 50/50 with the TLT/GLD/UUP sleeve, rescaled to gross 0.75, under the 3%
  200-day band in the RE-WEIGHT convention, weekly. It is one of only two rows in the whole record
  to clear PROTOCOL path 4a against the LIVE book AND path 4b at the same time, and idea 142
  reports it as the S1 rule-8 pick under every selector on u56 @10 bps, so it is not an ex-post
  cherry-pick.

  **IT VERIFIES.** Its own script was re-run today on the current cache (prices now run to
  2026-09-18, ten sessions longer than at commit). Committed / re-run: CAGR 11.27% / **11.26%**,
  Sharpe 1.2624 / **1.2632**, MaxDD −11.63% / **−11.63%**, halves 1.279-1.249 / **1.2822-1.2473**,
  OOS Sharpe 1.2886 / **1.2881**. Against the live book on the same tape (RULES v2 @10 bps: 8.62%
  / 1.2010 / −12.05%, halves 1.2276 / 1.1805, OOS 1.2766) it wins both halves and OOS, with a
  shallower drawdown and 2.6 pp more CAGR. On the review's stated bar, it passes.

  **THE STRESS THAT DECIDED IT.** Idea 142 priced this cell at one cost pair (10 / 25 bps) and, like
  every row in that run, at t+1 execution only — while this record's own standing note from today
  (idea 2046) requires any 4a claim to publish its execution delay. So the review priced the
  candidate itself on both ladders jointly before touching any rule: PANEL {u56, broad} x COST
  {5, 10, 25, 50} bps x DELAY {t+1, t+2, t+3} = **24 cells, all published**, with the live book
  scored at the SAME cost and the SAME delay in every cell. Gates 4 of 4 (harness vs
  engine.backtest 0.000e+00; the (u56, 10 bps, t+1) cell reproduces today's re-run to
  **0.000e+00**; d = 1 is a no-op shift; 24 of 24 cells published).

  **RESULT — LATENCY-ROBUST, COST-FRAGILE.** **6 of 24 cells clear the promotion bar and all six are
  u56 at 5 or 10 bps.** Latency is not the problem: t+2 and t+3 both still pass, and the book
  slightly improves (u56 t+2 @10 bps 1.3013 / −10.73%). Cost is. On u56 at t+1 the candidate runs
  **1.3099 / 1.2632 / 1.1227 / 0.8880** at 5 / 10 / 25 / 50 bps against the live book's **1.2135 /
  1.2010 / 1.1634 / 1.1007**: it is ahead at 5 and 10 bps, **behind from 25 bps up**, and it fails
  4b's CAGR floor at every 25 and 50 bps point on both panels. On `broad` it clears the full bar at
  no cost rung at t+1 or t+2 (it loses to the live book out of sample). The mechanism is turnover:
  **8.18x/yr on u56 and 10.88x/yr on broad, against the live book's 1.77x**, so every basis point
  of cost is charged to it four to six times over.

  **WHY THAT IS DISQUALIFYING RATHER THAN A FOOTNOTE.** The live book's own acceptance record
  (RULES.md) holds at 5, 10, 25 AND 50 bps; promoting this candidate would replace a cost-robust
  book with one whose entire advantage lives at or below 10 bps. And 10 bps is not a number this
  repo can currently defend for a book that trades 8x a year: reconciling `paper/trades.csv`
  against `products/bot/orders.csv` for 2026-09-11 shows the ledger and the Alpaca reference price
  disagreeing by **2.1 / 4.1 / 10.1 / 16.0 bps** on the four sells (mean 8.1 bps on the rows that
  diverge) before any spread or slippage is modelled at all. A pass that needs ≤10 bps sits inside
  that measurement's own error bar.

  **DECISION.** **RULES v2 stands unchanged**, PROTOCOL untouched, `research/baseline.py`,
  `products/bot/bot.py` and `research/scan.py` untouched. The candidate is **NOT killed**: it
  remains a KEEP-candidate on both paths at ≤10 bps, now with a published cost x delay surface, and
  it is the object to beat at the next review. What would change the answer is a version of this
  book that keeps the pass while cutting turnover toward the live book's 1.77x — that is the
  question to file, not another selector census.

  **HEALTH CHECKS (run anyway, though no rule changed).** `python paper/apply_rules.py --dry-run`
  → "RULES v2: 43/56 names in-band as of 2026-09-18; one position = $1,326 of $99,020 NAV;
  apply_rules: no trades" (correct — today is not the last trading day of the week).
  `python products/bot/bot.py --dry-run --force-rebalance` → 43/56 in-band, full target list
  printed, "(dry run — nothing submitted)". Both clean. Survivorship: u56 and broad are CURRENT
  constituents (idea 54), so every CAGR level above is optimistic and both 4b bars are easier than
  on a point-in-time panel; the cost x delay CONTRASTS are same-tape / same-names and first-order
  immune, the pass counts are not. Evidence:
  `research/backtests/2026-09-20_sunday-cost-latency-stress-of-the-both-paths-cell_REVIEW.py` /
  `.grid.csv` / `.console.txt`, and `research/backtests/2026-09-20_SUNDAY-reverify-idea142.console.txt`.
## 2026-09-20 — idea 2064 (lane B): DOES THE STANDING KEEP-4b CELL SURVIVE *ADVERSARIAL* (BEST-NAME) DELETION? **ANSWERED — SPLIT. THE RANDOM-DELETION NULL NEVER COVERS THE SURVIVORSHIP DIRECTION (0 OF 8), THE B136 CELL HOLDS TO k = 10 AND BREAKS AT k = 20 THROUGH THE CAGR FLOOR, U56 IS KILLED AT k = 5 BY 0.04 pp, AND 4a DIES A THIRD TIME.**

  **THE DEFECT THIS CLOSES.** Idea 2050 deleted `k` names UNIFORMLY AT RANDOM from the standing
  candidate's panel, kept 4b at 800 of 800 draws, and stated its own limit verbatim: *"random
  deletion is NOT a point-in-time correction — it removes survivors at random where history
  removes losers — so it bounds the verdict's SENSITIVITY to the name set and does not de-bias the
  LEVELS."* B136 and U56 are CURRENT-constituent lists, so their bias is DIRECTIONAL: the list
  over-includes names that went on to win. Nobody had run that direction.

  **CONSTRUCTION.** The standing cell (`VOLTGT t = 0.10, DRIFT h = 0.08, trade W, ENGINE phase,
  t+1, 10 bps`) re-scored on deleted panels with the whole book rebuilt on what is left. Two dials,
  both REPORTED at every rung rather than argmaxed: `k` in {5, 10, 20, 40} x RULE in {**BEST**
  (delete the k highest full-sample annualised returns), **BEST_IS** (the same ranked on 2009-2016
  only — ex-ante readable), **WORST**, **RANDOM** (30 seeded draws, 2050's null re-run in-script as
  the control band)}. 266 books at the cell plus 90 rule-8 picks. Nothing tuned. Path 4a scored
  against BOTH a FIXED bar (live RULES v2 on the full panel) and a MATCHED bar (rebuilt on the same
  deleted names); 4b's SPY bar is deletion-invariant. **Gates 10/10**; the undeleted B136 reference
  reproduces idea 2034's published cell to max abs d = **4.441e-16** and the fast runner reproduces
  idea 1799's verbatim loop to 5.551e-15. The deleted names are the survivorship poster children:
  B136 BEST-5 = PLTR, AVGO, TSLA, ANET, NVDA; BEST_IS-5 = NFLX, TSLA, AVGO, REGN, BKNG.

  **(A) THE RANDOM NULL NEVER COVERS THE SURVIVORSHIP DIRECTION — 0 OF 8 RUNGS.** At every
  (panel, k) the adversarial book reads BELOW the MINIMUM of 30 random draws at the same `k`:
  B136 BEST Sharpe 1.1603 / 1.1266 / 1.0662 / 0.9832 against random bands [1.1827, 1.2420] /
  [1.1867, 1.2358] / [1.1735, 1.2641] / [1.1767, 1.2626]; U56 1.0932 / 1.0021 / 0.8021 / 0.4457
  against [1.1830, 1.2860] / [1.1377, 1.3121] / [1.1105, 1.3474] / [0.9233, 1.4035]. **A
  800-of-800 random-deletion record is evidence about a null whose support does not reach the
  survivorship direction at all.** This is the general lesson and it applies to every name-set
  robustness claim in the record, not only this one.

  **(B) B136 HOLDS TO k = 10, BREAKS AT k = 20, AND EVERY BREAK IS THE CAGR FLOOR.** 5 of 8
  adversarial rungs keep 4b; **all 4 rungs at k <= 10 keep it**. BEST k=5 **11.62% / 1.1603 /
  -12.76%** (OOS 11.81% / 1.2019 / -12.76%) and k=10 11.14% / 1.1266 / -12.79% PASS; BEST k=20
  10.38% / 1.0662 / -12.95% FAILS `L5_CAGR` by **-0.21 pp** and k=40 by -1.23 pp; BEST_IS passes to
  k=20 and fails at k=40 by -0.28 pp. **Not one failure is drawdown** — `L4_DD` never falls below
  +6.70 pp and both Sharpe halves and the OOS Sharpe leg stay positive at every rung (worst
  `L1_H1` +0.0606, worst `L3_OOS` +0.1455). The memo's caveat 7 named the CAGR leg's +1.92 pp as
  the thin margin; **this is the axis that spends it.**

  **(C) U56 IS KILLED AT k = 5, BY 0.04 pp.** BEST-5 reads 10.55% / 1.0932 / -13.01% against the
  `0.70 x SPY` floor of 10.59%: `L5_CAGR` **-0.0004**, with every other leg still clearing and all
  OOS legs passing. k=10 misses by 1.29 pp, k=20 by 3.41 pp, k=40 by 7.11 pp with all five legs
  failing (MaxDD -26.39%). **Deleting five names of fifty-six ends U56's 4b pass**, and the verdict
  is 0.04 pp wide — published with the margin, per the record's own standing residue.

  **(D) 4a DIES A THIRD TIME — 0 OF 8 ON BOTH BARS**, where the RANDOM control at the same `k`
  still passes 0.800 / 0.667 / 0.500 / 0.233. **MaxDD is implicated in 8 of 8** (-11.81% ->
  -12.76% at k=5 and -13.53% at k=40, through the live book's -12.24% — the same 0.43 pp margin
  ideas 2050 and 2054 both spent) and the **H1 leg joins at 6 of 8** (H2 at 1 of 8). The matched
  bar moves the live book's own MaxDD the other way (-10.53% at k=40), so it is no rescue. After
  latency-cost-phase and random deletion, this is the third independent axis to kill 4a.

  **(E) RULE 8, 2017-2026 READ ONCE, ON THE ADVERSARIAL PANELS.** The legal IS-only chooser
  (argmax min IS 4b-leg slack, idea 2034's own) re-picks `t` and `h` over the inherited 5 x 10
  ladder at every deleted panel. On B136 it reaches a 4b-clearing book at only **4 of 8**
  (undeleted 1 of 1; random control 32 of 32), mean OOS **13.22% / 1.1539 / -17.93%** against SPY
  OOS 15.26% / 0.8737 / -33.72% and live RULES v2 OOS 7.85% / 1.1017 / -12.24% — still ahead of
  both OOS Sharpe bars, at a drawdown 6.1 pp deeper than the undeleted cell. **All four failures
  are `L4_DD`**: the winner-stripped IS window pushes the chooser to aggressive cells (`t = 0.16 /
  0.20`, `h = 0.25`) whose OOS MaxDD breaches the -20.23% cap at -20.40% to -22.68%. The
  candidate's `t = 0.10` is picked at 2 of 8 and `h = 0.08` at **0 of 8**, against 1.000 / 0.375 on
  the random control — **adversarial deletion moves the TARGET dial that random deletion left
  stable at 57 of 60.** U56 reaches 4b at 2 of 8.

  **WHAT THIS TEST CANNOT DO (stated, not repaired).** Deleting winners BOUNDS survivorship bias;
  it does not correct it. History does not delete the biggest winners — it fails to list the losers
  that were there at the time and are absent today, and nothing offline can put a delisted 2011
  name back. `BEST` chooses its deletion with the whole tape in hand (look-ahead in the STRESS,
  never in the book), so its levels are pessimistic by construction; `BEST_IS` is the ex-ante
  readable version and both are published side by side. The `k` ladder is ABSOLUTE, so k = 40 is
  71.4% of U56 and 29.4% of B136 — the per-panel shares are NOT deletion-matched. SMALL665 is not
  run (six committed confirmations that this family clears 4b 0 of N on small caps).

  **SURVIVORSHIP.** U56 and B136 are CURRENT-constituent lists; every LEVEL here is optimistic and
  both 4b bars are easier than on a point-in-time panel. That is precisely what this run bounds,
  and the bound is one-sided.

  **NO NEW KEEP IS FILED, and no rules change (rule 6; RULES.md, PROTOCOL.md, scan.py, bot.py and
  baseline.py untouched).** This run prices an existing candidate.
  `2026-09-20_voltgt-drift-b136_KEEP4b_MEMO.md` gains a THIRD addendum: caveat 7's survivorship
  line is replaced by a measured reach (4b tolerates deleting the 10 best of 136 and not the 20
  best; U56 does not tolerate 5 of 56), point 3's 4a pass is restated a third time, and the STATUS
  is unchanged — **KEEP-candidate on path 4b only**, now carrying a 36-of-36 four-axis record, an
  800-of-800 random-deletion record AND a bounded adversarial reach.

  **RESIDUE, not a rules change:** two of this record's name-set robustness claims now rest on a
  null whose support excludes the direction the bias actually runs. Any future "N of N under
  resampling" claim should state the null's DIRECTION, not just its count — filed as idea 2060's
  companion question and left for the Sunday review.

  Evidence: `research/backtests/2026-09-20_adversarial-survivor-deletion_B.py` / `.result.md` /
  `.books.csv.gz` / `.walkforward.csv` / `.summary.csv` / `.asymmetry.csv` / `.wf_summary.csv` /
  `.gates.csv` / `.log.txt` / `.console.txt`.

## 2026-09-20 — idea 2050 (lane C): IS THE DUAL-PATH CELL A B136 NAME-SET ACCIDENT? **ANSWERED — SPLIT AGAIN, AND ALONG THE SAME SEAM. THE 4b LEG SURVIVES RANDOM NAME DELETION 800 OF 800 (100.0%). THE 4a LEG DIES ON THIS SECOND, INDEPENDENT AXIS TOO (0.280 AT k = 40) AND THROUGH THE SAME DRAWDOWN LEG.**

  **THE QUESTION.** Idea 2054 left the standing candidate (`B136, VOLTGT t = 0.10, DRIFT h = 0.08,
  trade weekly, 10 bps, t+1`) a KEEP on path 4b only, with a 36-of-36 stress record across cost x
  delay x phase. Every one of those 36 points was read on the SAME 136 columns — a CURRENT-
  constituent list — and idea 1749 had measured the name set as a REACHABLE axis worth ~43 pp of
  4b pass rate on U56. So the surviving 4b claim had never been separated from its name set.

  **CONSTRUCTION.** `k` names deleted uniformly at random from the book's own held-name list,
  200 seeded draws at each of k = 5 / 10 / 20 / 40, on B136 and on U56 and SMALL665, with the
  whole book rebuilt on what is left (equal-weight basket, realised panel vol driving the gross
  scalar, drift trigger, turnover). 2,403 books at the candidate cell plus 9,150 for the rule-8
  arm. Two dials only (k, draw count), both REPORTED at every rung rather than argmaxed. Path
  4a is scored against BOTH a FIXED bar (live RULES v2 on the full panel) and a MATCHED bar (live
  RULES v2 rebuilt on the same deleted names); path 4b's SPY bar is deletion-invariant by
  construction. Gates 8/8; the undeleted B136 reference reproduces idea 2034's published cell to
  max abs d = **4.441e-16**; a fast scalar-factored drift runner reproduces idea 1799's verbatim
  loop to 3.098e-14 on returns, turnover and gross, with the one h = 0 refresh-COUNT divergence
  (a floating-point equality test on the deployed gross, book unaffected) logged rather than
  papered over.

  **(A) 4b IS NOT A NAME-SET ACCIDENT: 800 OF 800, EVERY RUNG.** Including deleting 40 of 136
  names (29.4%). Over all 800 draws the WORST reading of every leg is still positive: H1
  **+0.2254**, H2 +0.2064, OOS **+0.2997**, MaxDD vs `0.60 x SPY` **+6.40 pp**, CAGR vs
  `0.70 x SPY` **+0.63 pp**. Worst single book 11.22% / 1.1099 / -13.83% full and 11.73% /
  1.1734 / -13.83% OOS, against SPY 15.12% / 0.8843 / -33.72% (OOS 15.26% / 0.8737 / -33.72%)
  and live RULES v2 on B136 7.96% / 1.0972 / -12.24% (OOS 7.85% / 1.1017 / -12.24%). Mean Sharpe
  falls 1.2286 -> 1.2078 across the whole ladder, sd 0.0113 (k = 5) to 0.0313 (k = 40). The axis
  1749 priced at ~43 pp is worth **zero** on this cell. Deleting SPY itself — a held name on this
  panel — costs nothing (1.000 gone vs 1.000 kept, 111 draws).

  **(B) 4a DIES AGAIN, AND IT IS A BOOK EFFECT NOT A COMPARAND EFFECT.** Share 0.760 -> 0.630 ->
  0.405 -> 0.280 at k = 5 / 10 / 20 / 40 on the fixed bar, and 0.765 / 0.605 / 0.420 / 0.330 on
  the matched bar — the two track within 0.05 at every rung, so moving the comparand explains
  none of it. **381 of the 385 failures fail on MaxDD** and 371 on drawdown ALONE, while both
  Sharpe halves clear in 786 of 800: the identical mechanism idea 2054 found on the latency axis.
  The reason is the margin — the candidate's -11.81% sits 0.43 pp inside the live book's -12.24%,
  and the MEAN deleted book already reads -12.26%. **Deleting five names of 136 breaks 4a in 24%
  of draws.**

  **(C) RULE 8, 2017-2026 READ ONCE, ON THE DELETED PANELS.** The legal IS-only chooser (argmax
  min IS 4b-leg slack, idea 2034's own) re-picks `t` and `h` on 2009-2016 over the inherited
  5 x 10 ladder at every one of 180 deleted draws. On B136 it reaches a 4b-clearing book at
  **59 of 60**: OOS mean **13.10%** (12.05-15.43%) / **1.2752** (1.1663-1.3716) / worst -21.06%.
  It keeps `t = 0.10` at **57 of 60** but lands on the candidate's own `h = 0.08` at only
  **17 of 60** (h = 0.16 at 19, h = 0.12 at 10, h = 0.20 at 10) — the TARGET is the stable dial,
  the drift THRESHOLD is 1799's lazy-rung wander again — and it does not matter, because **38.5
  of the 50 ladder cells clear 4b on the average deleted panel**. 4a is reached at only
  0.267-0.333 of those picks. U56: 53 of 60.

  **(D) THE COMPANIONS.** U56 carries the same cell (4b 1.000 / 1.000 / 0.965 / 0.710 at
  k = 5 / 10 / 20 / 40, where k = 40 is 71.4% of that panel), and of its 65 failing draws the
  **CAGR floor is implicated in 54** and drawdown in 2 — the record's standing binding leg.
  Deleting SPY costs U56 13 pp of 4b share (0.834 gone vs 0.965 kept, 283 draws), where it costs
  B136 nothing. **SMALL665 is 0 of 800 at every rung and 0 of 60 rule-8 picks — a FURTHER
  independent confirmation** that this family does not clear 4b on small caps; all five legs fail at all 800.

  **WHAT THIS TEST CANNOT DO (stated, not repaired).** The deletion ladder is ABSOLUTE, so the
  same k is 71.4% of U56, 29.4% of B136 and 6.0% of SMALL665: the per-panel shares are NOT
  deletion-matched and must not be compared across panels. And random deletion is NOT a
  point-in-time correction — it removes survivors at random where history removes losers — so it
  bounds the verdict's SENSITIVITY to the name set and does not de-bias the LEVELS, which stay
  optimistic on every panel here.

  **NO NEW KEEP IS FILED, and no rules change (rule 6; RULES.md, PROTOCOL.md, scan.py, bot.py and
  baseline.py untouched).** This run prices an existing candidate. `2026-09-20_voltgt-drift-b136_
  KEEP4b_MEMO.md` gains a second addendum: point 3's 4a pass is restated a second time (it holds
  only at t+1, at or below 25 bps, at 4 of 6 phase rungs AND only on the exact 136-name list),
  point 7's survivorship caveat is NARROWED rather than lifted, and the STATUS is unchanged —
  **KEEP-candidate on path 4b only**, now carrying both a 36-of-36 four-axis record and an
  800-of-800 name-deletion record.

  **RESIDUE, not a rules change:** the two axes that have now killed this 4a claim both killed it
  through MaxDD against a 0.43 pp margin. A 4a claim whose drawdown margin is under ~1 pp should
  be published with the margin, not the verdict — the same discipline idea 894 asked for on
  ladder reach.
## 2026-09-20 — idea 809 (lane cloud): DOES ANY COMMITTED WIDTH-OR-GROSS 4b BAND HAVE AN *EMPTY IN-SAMPLE COUNTERPART*? **ANSWERED — DOUBLE KILL. THE PRECONDITION IS COSMETIC (2 OF 23), ITS SHARPER REPLACEMENT IS A PANEL CONFOUND, AND EMPTINESS WAS THE WRONG DIAGNOSTIC ALL ALONG — THE IS BAND IS A *DIFFERENT SET* (JACCARD 0.471), NOT A MISSING ONE.**

  **THE QUESTION.** Idea 806 retired both of 589's doubts about a width candidate and still killed
  it, because the IS window's own 4b band was EMPTY: no width cleared 4b on 2009-2016, so 0 of 4
  IS-only selectors could reach a band that exists only on the full sample. If that is general,
  rule 8 needs "the IS band is non-empty" as a precondition before any band is published. Idea 809
  was SKIPPED on 2026-09-15 as having "no single book to price"; that reading is OVERTURNED here —
  it asks for every RUNG of two committed ladders, each a real weights function.

  **THE CONSTRUCTION.** Both committed band families, every rung, three panels, scored TWICE: once
  on the FULL sample against full-sample SPY bars, once INSIDE the IS window alone against SPY's own
  IS-window bars, reading nothing after the split. BAND (the live RULES v2 ladder) `c` {0.00..0.12}
  x `G` {0.50, 0.75, 0.85, 1.00} = 28 rungs; VOLTGT (the standing candidate's ladder) `t`
  {0.08..0.20} x `h` 10 rungs = 50. 3 x 78 = **234 books**, x COST {10, 25, 50} bps x SPLIT
  {2016-12-31, 2018-12-31} = **1,404 scored cells**. TUNED: 2, and they are the idea's own — the
  band set and the split. Gates **7/7**, including: the BAND ladder's (c = 0.03, G = 0.75) rung IS
  `baseline.rules_v2_weights` to max |dw| = **0**. The IS band's third leg is a declared STAND-IN
  (SPY's IS second-half Sharpe); V1 is reported with it and without it and reads the same.

  **V1 — THE PRECONDITION IS COSMETIC, 2 OF 23 (8.7%).** 23 of 36 ladders have a non-empty FULL
  band; exactly 2 are ex-post-only, and both are **U56 / BAND at 25 and 50 bps on the 2016 split** —
  806's own panel and family, above the headline cost. By family BAND 2/11, **VOLTGT 0/12**; by
  split 2016 2/12, **2018 0/11**. 806's diagnosis was right about its own candidate and wrong as a
  law. **KILL on the general clause** (pre-stated bars were >= 50% load-bearing / <= 10% cosmetic).

  **V2 — EMPTINESS WAS THE WRONG DIAGNOSTIC (the finding that survives).** Over the 21 ladders where
  both bands are non-empty, mean **Jaccard 0.471** (median 0.421, min 0.111, max 1.000). The IS band
  averages **9.33 rungs against the FULL band's 20.05** and contains the FULL band at only **6 of
  21**. Worst ladder (B136 / BAND / 25 bps / 2018 split): 1 FULL rung against 9 IS rungs, Jaccard
  **0.111**. The record has been publishing FULL bands roughly twice the size of the band a chooser
  standing at the split date could actually see, overlapping them about half the time, and has never
  said so.

  **V3 — THE PRE-STATED TEST WAS MIS-SPECIFIED, AND IS REPORTED RATHER THAN REWRITTEN.** Applied as
  written it reads REJECT on a paired mean of -0.0012 Sharpe (1 win, 1 loss) — but on **42 of the 44**
  paired decisions both arms pick the SAME RUNG, so the paired channel is a no-op by construction
  and the rule never scored the precondition's only real effect, suppression. Named as mis-specified;
  everything after it is labelled POST-HOC.

  **V3b — AND THE SHARPER PRECONDITION DIES ON A PANEL CONFOUND (the second KILL).** **30 of 72
  (41.7%) legal IS-argmax picks sit OUTSIDE their own IS 4b band** — the record's standard rule-8
  chooser routinely publishes a cell its own IS window says fails 4b. Headline split: INSIDE (n=42)
  OOS Sharpe 1.1715 / OOS 4b 61.9%; OUTSIDE (n=30) 0.6410 / 20.0%. **It does not survive holding
  panel fixed:** 24 of the 30 OUTSIDE picks are SMALL665 (4b 0 of 468 regardless); B136 reads
  dSharpe **-0.0920**, U56 +0.1033, and the OUT picks on the large panels cleared OOS 4b at **6 of
  6**. The whole lift is SMALL-panel selection.

  **V4 — THE STANDING KEEP-CANDIDATE IS NOT AN EX-POST-ONLY OBJECT.** `B136 VOLTGT t = 0.10, h =
  0.08` is inside its own ladder's IS 4b band at **5 of 6** (cost, split) cells, binding leg `none`,
  failing only at (50 bps, 2016 split) on H2 / third leg / CAGR. OOS at the headline 13.01% /
  1.2928 / -11.81%. First time this cell has been scored against an IS-window-only 4b bar.
  **SMALL665 is 0 of 468 cells inside the FULL band and 0 inside the IS band on both families at
  every cost and both splits — eighth independent confirmation.**

  **WHAT IT CHANGES.** (1) **No PROTOCOL change is proposed** — both candidate preconditions are
  killed. (2) A REPORTING REQUIREMENT is proposed instead, because V2 is what survives: any
  published band should state its **IS-band Jaccard** beside it. (3) The standing 4b KEEP-candidate
  is unaffected and slightly strengthened. Sunday review decides. Survivorship: U56 / B136 are
  CURRENT constituents and SMALL665 a CURRENT sub-$2B screen (54 tickers with `max_1d_move >= 1.0`
  dropped first), so every LEVEL is optimistic and every 4b bar is easier than on a point-in-time
  panel; the IS-vs-FULL band CONTRAST is same-tape / same-names / same-ladder and first-order
  immune, the BAND MEMBERSHIP COUNTS are not. RULES.md, PROTOCOL.md, scan.py, bot.py and
  baseline.py are untouched. Evidence:
  `research/backtests/2026-09-20_is-empty-4b-band_cloud.py` / `.result.md` / `.grid.csv.gz` /
  `.ladders.csv` / `.walkforward.csv` / `.candidate.csv` / `.gates.csv` / `.log.txt` /
  `.console.txt`.

## 2026-09-20 — idea 2046 (lane cloud): DOES THE DUAL-PATH 4a PASS SURVIVE THE COST AND LATENCY LADDERS *JOINTLY*? **ANSWERED — SPLIT, PLUS A METHOD RESULT. 4b ROBUST 9 OF 9 (t+3 AND 50 bps INCLUDED). 4a IS KILLED BY LATENCY, NOT COST. THE TWO LADDERS ARE ADDITIVE.**

  **THE QUESTION.** Idea 2034's dual-path cell (`B136, VOLTGT t = 0.10, DRIFT h = 0.08, trade
  weekly`) had cost and latency moved only SEPARATELY — 2034 walked COST {0, 10, 25, 50} at t+1,
  2054 walked DELAY {t+1, t+2} inside a four-axis cross. Neither walked them together and neither
  went past t+2. A rule you cannot execute same-week is not a rule you can run.

  **THE CONSTRUCTION.** PANEL {U56, B136, SMALL665} x t {0.08..0.20} x [DRIFT h 10 rungs | CAL R
  {D,W,M,Q}] x DELAY {t+1, **t+2, t+3**} = **630 books**, x COST {10, 25, 50} bps = **1,890 scored
  cells**. **t+3 had never been priced in this record.** Cadence held at W and phase at the engine
  mask (idea 2054 owns those axes). Baselines held at the LIVE convention (RULES v2 weekly t+1 at
  10 bps, and SPY). Gates **8/8**; the candidate reproduced to **8.327e-17** and the standing
  VOLTGT memo to 4.605e-05. TUNED: nothing new — `t` and the dial are the two inherited dials.

  **V2 — 4b IS ROBUST, 9 OF 9 (100.0%).** The binding-leg column reads `none` at every point. Worst
  corner (50 bps, t+3): **10.79% / 1.0536 / -13.98%** against a `0.70 x SPY` CAGR floor of 10.59%
  and a `0.60 x SPY` MaxDD cap of -20.23%. With idea 2054's 36 of 36 the 4b leg now carries a
  **45-of-45** stress record. The CAGR leg stays the thin one: +0.20 pp at the worst corner.

  **V1 — 4a IS AN ARTEFACT (2 OF 9) AND THE BINDING AXIS IS LATENCY.** The frontier: **t+1 clears
  4a up to 25 bps; t+2 and t+3 clear it at NO cost at all.** Failure modes H1 Sharpe x4, MaxDD x3.
  One extra day pushes MaxDD -11.81% -> -12.82% (t+2) / -13.74% (t+3), through the live book's
  -12.24%, while both Sharpe halves still clear; adding cost then takes H1 as well. Corpus-wide 4a
  falls 21 -> 2 of 210 from t+1 to t+3 at 10 bps and is 0 of 210 at every 25/50 bps point off the
  t+1 corner. This reproduces idea 2054's 22.2% independently, on a different slice of axes, and
  **t+3 rescues nothing.**

  **V3 — THE TWO LADDERS ARE ADDITIVE (the method result).** Decomposing the Sharpe move from the
  (10 bps, t+1) corner into cost-only + delay-only + interaction, the worst interaction over the 4
  genuinely joint points is **+0.0036 Sharpe = 2.8% of the larger main move** (pre-stated bar 20%);
  on MaxDD, **0.67 pp**. Cost owns -0.1266 of Sharpe at 50 bps and latency -0.0519 at t+3, and they
  simply add. So the record's habit of pricing cost and latency on separate corpora was legitimate
  here — and the same additivity means **cheaper execution cannot buy latency back**, which is
  exactly why 4a has no surviving cell off t+1.

  **RULE 8 (2017-2026 read ONCE).** 108 picks (3 panels x 3 delays x 3 costs x 2 families x 2 legal
  IS-only choosers). **1 clears BOTH paths** — `B136, t+1, 10 bps, DRIFT, CH_ISMINLEG -> t = 0.10,
  h = 0.08`, the candidate itself, OOS **13.01% / 1.2928 / -11.81%** (SPY OOS 15.26% / 0.8737 /
  -33.72%; live RULES v2 OOS 7.85% / 1.1017 / -12.24%). **39 of 108 clear 4b only**, across all
  three delays and all three costs. **SMALL665 is 0 of 630 grid cells and 0 of 36 picks on BOTH
  paths — seventh independent confirmation that this family does not work on small caps.**

  **WHAT IT CHANGES.** (1) The candidate's memo gains ADDENDUM 2: KEEP-candidate on path **4b
  only**, 4b stress record 45 of 45, and `t+1` execution restated as a LOAD-BEARING clause of the
  rule wording rather than a convention. (2) NEW STANDING NOTE: cost and latency may go on being
  priced separately on this family (they are additive), but any 4a claim must publish its EXECUTION
  DELAY, because that is the axis that kills it at every cost. No rules change; Sunday review
  decides. Survivorship: U56 / B136 are CURRENT constituents and SMALL665 a CURRENT sub-$2B screen
  (54 tickers with `max_1d_move >= 1.0` dropped first), so every LEVEL is optimistic and both 4b
  bars are easier than on a point-in-time panel; the (cost x delay) CONTRASTS are same-tape /
  same-names / same-grid and first-order immune, the PASS COUNTS are not. RULES.md, PROTOCOL.md,
  scan.py, bot.py and baseline.py are untouched. Evidence:
  `research/backtests/2026-09-20_cost-latency-joint-ladder_cloud.py` / `.result.md` /
  `.grid.csv.gz` / `.candidate.csv` / `.frontier.csv` / `.interaction.csv` / `.census.csv` /
  `.walkforward.csv` / `.gates.csv` / `.log.txt` / `.console.txt`; memo addendum 2 in
  `research/backtests/2026-09-20_voltgt-drift-b136_KEEP4b_MEMO.md`.

## 2026-09-20 — idea 2054 (lane cloud): DOES THE DUAL-PATH KEEP-CANDIDATE SURVIVE THE SPRINT'S FOUR STANDING STRESS AXES AT ONCE? **ANSWERED — SPLIT. THE 4b LEG IS ROBUST (36 OF 36, 100.0%). THE 4a LEG IS A DISCOVERY-SETTINGS ARTEFACT (8 OF 36, 22.2%) AND IS DOWNGRADED.**

  **THE QUESTION.** Idea 2034 (same run) turned up the first cell in the vol-target family ever to
  clear BOTH KEEP paths — `B136, VOLTGT t = 0.10, DRIFT h = 0.08, trade weekly` — reached by a
  legal IS-only chooser. It was read at ONE cost, ONE latency, ONE rebalance phase and ONE cadence.
  The sprint brief names all four as standing stress axes and idea 1694 called PHASE the largest
  unpriced dial in the record.

  **THE CONSTRUCTION.** The whole corpus on the full cross: PANEL {U56, B136, SMALL665} x t
  {0.08..0.20} x [DRIFT h 10 rungs | CAL R {D,W,M,Q}] x CADENCE {W, M} x PHASE {ENGINE
  (`engine.rebalance_mask`, the convention every committed book was run on) + five rungs moving
  only the day you LOOK} x DELAY {t+1, t+2} = **5,040 books**, x COST {10, 25, 50} bps = **15,120
  scored cells**. Baselines held at the LIVE convention throughout (RULES v2 weekly t+1 10 bps,
  and SPY): a delayed, expensive idea must beat the undelayed live book. Gates **8/8**, the
  candidate reproduced to **8.327e-17** and the standing VOLTGT memo to 4.605e-05. TUNED: nothing
  new — `t` and `h` are the two inherited dials; every other axis is reported, not tuned.

  **V2 — THE 4b LEG IS ROBUST, 36 OF 36 (100.0%).** The binding-leg column reads `none` at every
  point. At the WORST corner (50 bps, t+2, WED/D10) the book still reads **10.78% / 1.0618 /
  -13.77%** against a `0.70 x SPY` CAGR floor of 10.59% and a `0.60 x SPY` MaxDD cap of -20.23%.

  **V1 — THE 4a LEG IS AN ARTEFACT, 8 OF 36 (22.2%).** It fails 28 times, by H1 at 15 and MaxDD at
  13, **never by H2**. Three axes kill it on their own: **latency** (t+1 -> t+2 takes it 8/18 ->
  **0/18**, entirely through drawdown — MaxDD -11.81% -> -12.82% through the live book's -12.24%
  while both Sharpe halves still clear); **cost** (**0/12** at 50 bps while 4b is 12/12); **phase**
  (at t+1 / 10 bps it holds on ENGINE / FRI / MON / THU and fails on TUE and WED purely through
  MaxDD, -11.81% -> -12.87% / -13.32%).

  **THE CENSUS SAYS 4a IS A KNIFE-EDGE PATH FOR THE WHOLE FAMILY.** Per (delay, cost) over 2,520
  cells: 4a **236 / 44 / 0** at t+1 and **126 / 2 / 0** at t+2; 4b **1,130 / 991 / 784** and
  **1,022 / 961 / 771**. 4b degrades 32% over the worst corner; 4a goes to zero.

  **V3 — COST OWNS SHARPE, PHASE OWNS DRAWDOWN.** Range of the axis-conditional means at the
  candidate: Sharpe cost **0.1257** / delay 0.0310 / phase 0.0143; MaxDD phase **0.0095** / delay
  0.0064 / cost 0.0051. Idea 1694 is half-right and the half matters: on the leg that kills 4a,
  phase beats both other axes. Over the whole corpus at 10 bps the phase spread of mean Sharpe
  beats the delay spread on 5 of 6 (panel x cadence) arms.

  **RULE 8 (2017-2026 read ONCE).** 864 picks (3 panels x 2 cadences x 6 phases x 2 delays x 3
  costs x 2 families x 2 legal IS-only choosers). **8 clear BOTH paths — every one on B136, at
  t+1, via `CH_ISMINLEG`, 7 of 8 at 10 bps.** `t = 0.10` is picked at **8 of 8** (the TARGET is
  stable across phase, cadence and family) while the refresh MECHANISM moves: 4 picks take DRIFT
  `h = 0.08` and 4 take CALENDAR `R = D`, reaching the same OOS place — the same
  drift-vs-calendar non-separability at matched turnover that ideas 1799 / 2022 kept hitting.
  **SMALL665 clears 4b at 0 of 288 and 4a at 0 of 288** at every cost, delay and phase: sixth
  independent confirmation that the family does not work on small caps.

  **WHAT IT CHANGES.** (1) Idea 2034's memo carries an ADDENDUM downgrading its point 3: the cell
  stays a KEEP-candidate on path **4b only**, now with the strongest stress record in the file
  (36 of 36). (2) NEW STANDING REQUIREMENT: any future 4a claim must publish its (delay x cost x
  phase) survival share, because 4a is a knife-edge path. (3) Where a verdict turns on MaxDD, the
  PHASE rung must be reported. No rules change; Sunday review decides.
  Survivorship: U56 / B136 are CURRENT constituents and SMALL665 a CURRENT sub-$2B screen (54
  tickers with `max_1d_move >= 1.0` dropped first), so every LEVEL is optimistic and both 4b bars
  are easier than on a point-in-time panel; the STRESS contrasts are same-tape / same-names /
  same-grid and first-order immune, the PASS COUNTS are not. RULES.md, PROTOCOL.md, scan.py,
  bot.py and baseline.py are untouched. Evidence:
  `research/backtests/2026-09-20_dualpath-four-axis-stress_cloud.py` / `.result.md` /
  `.grid.csv.gz` / `.candidate.csv` / `.axes.csv` / `.axes_corpus.csv` / `.census.csv` /
  `.walkforward.csv` / `.gates.csv` / `.log.txt` / `.console.txt`; memo addendum in
  `research/backtests/2026-09-20_voltgt-drift-b136_KEEP4b_MEMO.md`.

## 2026-09-20 — idea 2034 (lane cloud): IS THE 4b VERDICT ITSELF A 2020 ARTEFACT ONCE THE SPY BAR IS HELD FIXED? **ANSWERED — YES. THE PUBLISHED `4b 187 -> 80 of 420` COLLAPSE IS A BENCHMARK ARTEFACT: WITH THE BAR FROZEN, 187 OF 187 PUBLISHED PASSES SURVIVE AND THE EXCISION WOULD ADD MORE. PLUS A KILL AND A DUAL-PATH (4a + 4b) KEEP-CANDIDATE.**

  **THE QUESTION.** Idea 2022 published `4b 187 -> 80 of 420 cells, 4a 40 -> 0` on a crash-excised
  tape and disclosed, but did not remove, the confound: excising 2020 moves SPY's own MaxDD
  -33.72% -> -24.50%, tightening the 4b cap `0.60 x SPY` -20.23% -> -14.70%, while the book's
  MaxDD does not move. Idea 2038 called the same thing a BAR SHIFT on the OOS legs. 2034 separates
  the BOOK effect from the BAR effect on the CENSUS.

  **THE CONSTRUCTION.** Idea 2022's exact 420-cell vol-target corpus rebuilt verbatim (3 panels x
  t in {0.08,0.10,0.12,0.16,0.20} x T in {W,M} x 14 refresh cells; sigma L=20 d=0; warm-up 260;
  10 bps, t+1, gross <= 1.00), scored on a **3 x 4 cross**: BOOK TAPE {FULL, CRASH_PT 24d,
  CRASH_WIDE 51d} x BAR {FULL, CRASH_PT, CRASH_WIDE, ABS}, the bar read INDEPENDENTLY of the book's
  tape. 2022's convention is the diagonal; the off-diagonals are the two counterfactuals the record
  never computed. 20,160 scored rows, gates **11/11**, and 2022's census reproduced **exactly**
  (4b 187 / 80 / 89, 4a 40 / 0 / 0) plus its disclosed bar shift to 5e-4. TUNED: nothing new — `t`
  and `h` (calendar: `t` and `R`) are 1799/2022's two inherited dials. REPORTED, not tuned: bar
  convention (the axis), crash window, trade cadence, panel, cost {0,10,25,50} bps.

  **V1 — ATTRIBUTION: BENCHMARK-ARTEFACT.** CRASH_PT, 10 bps, `keep4b_full`:
  **-107 = BAR -178 + BOOK +79 + INTERACTION -8** (bar share of |effect| 69.3%); CRASH_WIDE
  -98 = -125 + 67 - 40. `keep4a 40 -> 0` is **-40 BAR / +9 BOOK / -9 INTERACTION**, i.e. 100% bar.
  The BOOK effect is **POSITIVE on every metric and every window**: with the benchmark frozen,
  deleting the crash makes MORE cells pass. The sign and dominance hold at every cost rung
  (BAR -165 / -178 / -164 / -127 vs BOOK +53 / +79 / +58 / +63 at 0 / 10 / 25 / 50 bps).

  **V2 — FOUR OF THE FIVE LEGS LOSE ZERO CELLS TO THE BOOK.** CRASH_PT: L2_H2 loses 195 cells to
  the bar and 0 to the book, L4_DD 129 / 0, L5_CAGR 87 / 0, L3_OOS 62 / 0. Only L1_H1 loses
  anything to the book (6 of 343) and its bar move is favourable. Every mean leg-margin move has
  BAR and BOOK pointing in OPPOSITE directions.

  **V3 — KILL on "excise the crash and the 4b pass dies".** 187 of 187 published passes survive
  at **100.0%** under bar=FULL and bar=ABS, both windows, against 41.2% / 46.0% under 2022's own
  moving bar. The standing KEEP-4b candidate (`VOLTGT t=0.10, T=M, R=M`) clears 4b full and OOS at
  11 of its 12 (book tape x bar) cells on each large panel; the only failures are the pure BAR-only
  counterfactuals. Its excised-book statistics IMPROVE (U56 13.31% / 1.2437 / -19.39% ->
  14.73% / 1.3954 / -13.57%).

  **RULE 8 (2017-2026 read ONCE).** 288 picks (3 panels x 3 book tapes x 4 bars x 2 cadences x 2
  families x 2 legal IS-only choosers). On the deployed tape (FULL book, FULL bar): **10 of 24
  clear 4b FULL+OOS, 1 of 24 clears 4a**, and `CH_ISMINLEG` REACHES the standing cell on both large
  panels at T=M — the record's repeated "the cell clears, the chooser does not" does not hold for
  this chooser. **NEW DUAL-PATH KEEP-CANDIDATE:** `CH_ISMINLEG` on B136 / T=W / DRIFT picks
  `t = 0.10, h = 0.08`, which clears **BOTH** paths: full **12.51% / 1.2286 / -11.81%** (H1 1.3171
  / H2 1.1415), OOS **13.01% / 1.2928 / -11.81%**, against SPY 15.12% / 0.8844 / -33.72% (OOS
  15.26% / 0.8737 / -33.72%) and live RULES v2 7.96% / 1.0972 / -12.24% (OOS 7.85% / 1.1017 /
  -12.24%). All five 4b legs positive (+0.3600 / +0.3166 / +0.4191 / +8.42 pp / +1.92 pp); 4a by
  +0.0875 / +0.1746 halves and +0.43 pp MaxDD. Turnover 3.13/yr, mean gross 0.777. Both paths hold
  at 25 bps; at 50 bps 4b holds and 4a fails.

  **WHAT IT CHANGES.** (1) The record must stop quoting `4b 187 -> 80` as evidence against the
  vol-target family; any future excision claim must publish the BAR / BOOK / INTERACTION split,
  extending idea 2038's companion-statistic requirement from the OOS margin to the CENSUS.
  (2) The standing KEEP-4b candidate keeps its status with the 2022 objection removed.
  (3) A new DUAL-PATH KEEP-candidate is filed for Sunday review — no rules change here.
  Survivorship: U56 / B136 are CURRENT constituents and SMALL665 a CURRENT sub-$2B screen (54
  tickers with `max_1d_move >= 1.0` dropped first), so every LEVEL is optimistic and both 4b bars
  are easier than on a point-in-time panel; the BAR-vs-BOOK contrast is same-tape / same-names /
  same-grid and first-order immune, the PASS COUNTS are not. The dual-path cell is 1 of 24 picks on
  one panel: a multiple-comparison caveat applies. RULES.md, PROTOCOL.md, scan.py, bot.py and
  baseline.py are untouched. Evidence:
  `research/backtests/2026-09-20_4b-verdict-bar-vs-book_cloud.py` / `.result.md` / `.grid.csv.gz` /
  `.attribution.csv` / `.legs.csv` / `.survival.csv` / `.standing.csv` / `.barshift.csv` /
  `.costladder.csv` / `.walkforward.csv` / `.gates.csv` / `.log.txt`, memo
  `research/backtests/2026-09-20_voltgt-drift-b136_KEEP4b_MEMO.md`.

## 2026-09-20 — idea 2038 (lane C): DOES THE VOL-TARGET FAMILY'S 4b MARGIN DECOMPOSE INTO A STACK OF DRAWDOWN EPISODES? **ANSWERED — NO. IT IS ONE 23-DAY WINDOW AT 11.5x-40.3x CONCENTRATION, PARTLY CANCELLED BY THE OTHER FOUR; THE STANDING KEEP-4b CANDIDATE IS THE LEAST EPISODE-CONCENTRATED CELL OF THE FOUR PRICED. PLUS A KILL ON READING THE EXCISED VERDICT AS A BOOK FAILURE.**

  **THE QUESTION.** Idea 2022 found ONE 24-day window carrying 89% of the drift-vs-calendar edge.
  Idea 2038 asks the same of the 4b margin AGAINST SPY: excise each OOS SPY peak-to-trough episode
  in turn and cumulatively, and report how much of the standing candidate's OOS Sharpe and CAGR
  margin each one owns.

  **THE CONSTRUCTION.** Four committed vol-target cells, none chosen by this run — `C_KEEP`
  (t=0.10, T=M, R=M, the standing KEEP-4b candidate), `C_MEMO` (t=0.16, T=W, R=W, PARK), `C_GXDD`
  (t=0.08, idea 1793's chooser pick) and `C_ORCL` (t=0.12, R=D, 1793's OOS oracle) — on U56 and
  B136 at 10 bps, t+1, sigma (L=20, d=0). The record's excision convention: days are dropped from
  the STATISTIC for book, SPY and live RULES v2 alike, never from the tape. TUNED (2, every grid
  point published): DEPTH BAR {0.05, 0.10, 0.15, 0.20} x PADDING {0, 5, 10, 20} trading days.
  1,664 scored rows, gates **11/11**; committed memo rows reproduced to max |d| **4.54e-05** and
  the IS half invariant to every excision at exactly **0.000e+00**.

  **H_STACK FALSIFIED (0 of 8 panel x cell pairs).** No single episode owns >= 0.50 of any cell's
  OOS Sharpe margin; the max is **+38.0%** (B136 `C_ORCL`, 2020Q1) and `C_KEEP` reads **+10.8%**
  (U56) / **+13.3%** (B136). But 2020Q1 is 23 days = **0.94%** of the 2,441-day OOS tape, so its
  CONCENTRATION RATIO (margin share / day share) is **11.5x-40.3x**, while every other episode runs
  NEGATIVE on `C_KEEP` and `C_MEMO` — excising 2018Q4, 2025Q1 or 2018-02 RAISES the margin. The
  whole 5-episode stack at b=10% (326d = 13.4% of days) owns only **+19.1% / +24.0%** of `C_KEEP`'s
  +0.4085 / +0.3263 Sharpe margin: **concentration 1.43x / 1.80x, the LOWEST of the four cells**
  (`C_MEMO` 1.17x/1.03x, `C_GXDD` 2.13x/3.69x, `C_ORCL` 3.33x/3.60x). The margin is one window plus
  a drag, not a stack and not an even spread.

  **KILL — "excise the crashes and the book dies" is a BAR SHIFT, not a book failure.** 4b OOS
  flips PASS -> FAIL in **127 of 128** (panel x cell x bar x pad) cells, but the BOOK's OOS Sharpe
  rises **+1.196** (1.2822 -> 2.4778) while SPY's rises **+1.274** (0.8737 -> 2.1472): both legs
  co-move and the margin loses only 0.078 of 0.408. On the other two legs the bar moves ~14 pp each
  — the DD cap `0.60 x SPY` tightens **-20.23% -> -5.98%** and the CAGR floor `0.70 x SPY` rises
  **10.68% -> 25.38%**. This is idea 2034's axis, measured on the 4b legs.

  **H_CAGR CONFIRMED (6 of 8).** The CAGR floor dies first: the stack owns **+80.9%** of `C_KEEP`'s
  U56 OOS CAGR margin (B136 **+110.0%**, it crosses zero) against +19.1% / +24.0% of the Sharpe
  margin. Both `C_MEMO` arms are the exceptions. Resolution caveat stated: B136 `C_GXDD`'s base OOS
  CAGR margin is **+0.47 pp**, so its four-digit CAGR shares are a thin denominator, not a
  measurement; Sharpe denominators run 0.3080-0.4748 and carry no such degeneracy.

  **H_DIAL FALSIFIED, AND BOTH TUNED DIALS ARE LIVE — ONE OF THEM INVERTS.** The four cells' order
  on OOS Sharpe margin is not episode-invariant: **11 / 10 distinct orderings** over 208 (bar x pad
  x mode) cells per panel, modal share only **24.0% / 30.3%**. At b=5% (13 episodes, 476d) the
  all-excision Sharpe share for `C_KEEP` is **NEGATIVE** (-35.9% U56, -43.1% B136); padding raises
  it monotonically at b >= 10% (+19.1% -> +35.8% U56, +24.0% -> +61.8% B136, p=0 to p=20), i.e. the
  edge sits in the RECOVERY leg as much as in the decline.

  **RULE 8 (2017-2026 read ONCE).** Two legal IS-only choosers x two trade cadences x two panels x
  32 (bar x pad): **16 of 128 picks clear 4b OOS un-excised, 0 of 128 with every episode excised,
  0 of 128 clear 4a OOS either way.** Only `C_ISLEGS` on B136 T=M reaches the standing cell (OOS
  13.05% / 1.2000 / -19.87% against SPY 15.26% / 0.8737 / -33.72% and live RULES v2 7.85% / 1.1017
  / -12.24%). The CELL clears, the CHOOSER does not — ideas 1771 / 1803 reconfirmed.

  **WHAT IT CHANGES.** No status move: the standing KEEP-4b candidate stays a KEEP-candidate
  awaiting Sunday review, with an addendum filed on its memo. A companion statistic is now required
  of any future excision claim — publish the CONCENTRATION RATIO and the BOOK-vs-BENCHMARK split of
  the move, because a raw "share of the margin" is a small difference of two large co-moving legs.
  Survivorship: U56 / B136 are CURRENT constituents, so every LEVEL is optimistic; SMALL665 not
  re-run (the family clears 4b 0 of N there, confirmed four times). RULES.md, PROTOCOL.md, scan.py,
  bot.py and baseline.py are untouched. Evidence:
  `research/backtests/2026-09-20_voltgt-4b-margin-episode-stack_C.py` / `.result.md` /
  `.grid.csv` (1,664) / `.decomp.csv` (1,536) / `.walkforward.csv` (256) / `.episodes.csv` /
  `.ladder.csv` / `.gates.csv` / `.log.txt`.
## 2026-09-20 — idea 2042 (lane cloud): IS THE STANDING KEEP-4b MARGIN RESOLVABLE, OR A POINT ESTIMATE? **ANSWERED — HALF. FOUR OF RULE 4b'S FIVE LEGS SURVIVE A PAIRED STANDARD ERROR; THE DRAWDOWN CAP IS UNCERTIFIABLE AT 187 OF 187 PASSES, AND A BLOCK BOOTSTRAP CANNOT HONESTLY MEASURE IT EITHER. PARK THE BARE "4b PASS" WORDING. NO BOOK ADDED OR WITHDRAWN, NO RULES CHANGE.**

  **THE DEFECT THIS CLOSES.** PROTOCOL rule 4b is five inequalities against SPY — H1 Sharpe, H2
  Sharpe, OOS Sharpe, MaxDD <= 0.60x SPY's, CAGR >= 0.70x SPY's — and the record has decided every
  capital verdict it has ever issued by reading those five as POINT ESTIMATES. Not one committed 4b
  pass carries a standard error on its own legs. Idea 2022 (this lane, earlier today) showed the
  cost of that on a book-vs-book contrast; this run applies the same discipline to the thing capital
  is actually allocated on, the book-vs-SPY margin itself.

  **THE CONSTRUCTION.** The book family is idea 1799's, inherited UNCHANGED and never re-tuned (420
  cells: `gross_t = min(1, t/sigma20_t)` on an equal-weight panel, calendar or drift refresh, weekly
  or monthly trade, next-day execution, 0/10/25/50 bps, both KEEP paths at every cell). Each 4b leg
  then gets a **PAIRED moving-block bootstrap**: the BOOK and SPY are resampled on the SAME day
  blocks, so the common market factor is differenced out — **gate G7 confirms the pairing is exact,
  the shared SPY leg cancelling at 1.5e-14 in a cell-vs-cell difference.** Segments (FULL, H1, H2,
  OOS) are resampled independently so "first half" keeps meaning the first half of the sample. The
  two tuned dials are BLOCK LENGTH {21, 63} and CONFIDENCE {90, 95, 99}%, and **neither ever selects
  a book**. B = 500, 2,000 for the deep read, seed 20260924. Gates 10/10, including G5, which
  reproduces the standing KEEP-4b cell to 1.0e-05.

  **187 PASS ON POINTS, 0 RESOLVE ON ALL FIVE LEGS** — at every one of the six (block, confidence)
  settings. But the zero is carried by ONE leg, so the run decomposes it instead of publishing it
  clean.

  **FOUR LEGS ARE REAL.** Over the 187 point-passing cells the mean t is **+2.56** (H1 Sharpe),
  **+2.38** (H2 Sharpe), **+2.83** (OOS Sharpe) and **+2.85** (CAGR floor), and **88 of 187 resolve
  all four at 95%** (126 at 90%; 100 at block 63 / 95%). The 99% row is bootstrap noise at B = 500 —
  a two-sided 99% CI is set by the ~2.5th draw in each tail, which is why block 21 gives 3 and block
  63 gives 65 there — and is flagged as such rather than quoted.

  **THE DRAWDOWN CAP NEVER IS.** Mean t **+1.14**, CI covering zero at **187 of 187** cells, at every
  block length and every confidence level. It is also the binding leg at 49 of 420 cells on points,
  so the clause that most often decides a 4b verdict is the clause that never carries a margin.

  **AND A BLOCK BOOTSTRAP CANNOT CERTIFY IT ANYWAY — MEASURED, NOT ASSERTED.** MaxDD is a path
  statistic and a moving-block resample breaks the serial dependence that produces long drawdowns.
  The run quantifies the resulting bias as the gap between each leg's CI midpoint and its point
  estimate: **-80.8% of the point margin on the DD leg against -1.7% to -3.0% on the four non-path
  legs, a 27x separation (gate G9).** So the honest claim is that the DD cap is UNCERTIFIABLE, not
  that its margin is zero. The missing tool is a path-aware test — a stationary bootstrap with a
  fitted dependence length, or a parametric drawdown model.

  **CAPITAL ARM (rule 8, 2017-2026 read exactly once).** 48 legal IS-only picks at 10 bps; **10 clear
  4b FULL+OOS on point estimates and 0 at 95%, with 8 of the 10 blocked by the DD cap and 2 by the
  CAGR floor.** Path 4a is 40 of 420 cells and 5 of 48 picks, likewise point-estimate-only. SMALL665
  reaches nothing (0 of 140). Deep read (B = 2,000) of the standing KEEP-4b cell — U56, T=M,
  `t=0.16, h=0.12`, FULL 15.62% / 1.2451 / -18.16% (H1/H2 1.29/1.20), OOS **16.36% / 1.2810 /
  -18.16%** against SPY 15.12% / 0.8843 / -33.72% (OOS 15.26% / 0.8737 / -33.72%) and live RULES v2
  8.62% / 1.2010 / -12.05% (OOS 9.46% / 1.2766 / -12.05%) — gives legs t **+2.61 / +3.04 / +3.36 /
  +0.64 / +4.29**. Its return and Sharpe advantage over SPY is strongly resolvable; its claim to beat
  60% of SPY's drawdown is not (P(margin > 0) = 0.352, which is the path-statistic bias above, not
  evidence the book is riskier than it looks). **The candidate is neither killed nor upgraded.**

  **WHAT CHANGES.** Not the rule, and not which cells pass — only what a memo may assert. A 4b pass
  should be published as "clears 4b FULL and OOS on point estimates; paired-bootstrap t on the
  narrowest leg = <t> (<leg>)", and where that narrowest leg is the DD cap, as **"4b (DD leg
  uncertified)"**, not sized on the drawdown claim. A PROTOCOL clause to that effect is DRAFTED in
  the memo and deliberately NOT APPLIED (rule 6: rules change only at Sunday review).

  **SURVIVORSHIP.** U56 / B136 are current-constituent lists and SMALL665 a current sub-$2B screen
  (54 tickers with `max_1d_move >= 1.0` dropped first). A bootstrap resamples the tape it is given
  and **cannot put a confidence interval on survivorship**, so even a resolvable margin here is a
  margin measured on a favourable panel. SMALL numbers are not comparable with pre-2026-09-20 SMALL
  results (cache grew 439 -> 665 names).

  Scripts: `research/backtests/2026-09-20_4b-margin-resolvable_cloud.py`; memo
  `research/backtests/2026-09-20_4b-margin_PARK_MEMO.md`. RULES.md and PROTOCOL.md unchanged.

## 2026-09-20 — idea 2022 (lane cloud): IS THE DRIFT TRIGGER'S MATCHED-TURNOVER WIN A DRAWDOWN-TIMING FACT OR A COST FACT? **ANSWERED — A DRAWDOWN-TIMING FACT 24 TRADING DAYS WIDE, AND NOT A COST FACT. IDEA 1799'S "263 OF 263" MUST BE RESTATED AS ONE EPISODE COUNTED 263 TIMES. NO NEW BOOK, NO RULES CHANGE.**

  **THE DEFECT THIS CLOSES.** Idea 1799 (same day, lane C) reported that a DRIFT-THRESHOLD refresh
  beats its own arm's TURNOVER-MATCHED point on the CALENDAR ladder at **263 of 263** cells at 10
  bps, mean OOS Sharpe **+0.0596**. Two of its own tables said that might be one quarter: the win
  decomposed as +4.07 pp of OOS MaxDD against only +0.31 pp of OOS CAGR, and its MECHANISM table
  showed the whole gross gap opening between 2020-02-19 and 2020-03-23. And 1799 published no
  standard error at all — 263 point estimates cannot distinguish 263 independent wins from one win
  counted 263 times.

  **THE CONSTRUCTION.** 1799's corpus is rebuilt verbatim (same runners, same panels, same 420-cell
  grid, same interpolation estimator) and then two readings 1799 did not take: (A) every book's
  daily net return series has the crash window removed and the matched comparison recomputed END TO
  END on the excised tape, so turnover AND Sharpe are both excised and the pairs stay matched on the
  tape they are scored on; (B) a PAIRED moving-block bootstrap in which the whole 13-cell arm is
  resampled on the SAME day blocks, with 1799's estimator held exact (each calendar rung's Sharpe
  re-read on the resampled days, interpolated at the drift book's realised turnover, turnover held
  fixed as a design quantity). B = 1000, seed 20260922. **NOTHING NEW IS TUNED** — `t` and `h` are
  1799's two inherited dials; crash window {24d peak-to-trough, 51d wide}, block {21, 63}, trade
  cadence {W, M}, panel {U56, B136, SMALL665} and cost {0, 10, 25, 50} bps are REPORTED. **420 cells
  x 3 tapes x 4 costs published; gates 10/10**, including G5, an exact replication of 1799's V2
  headline (263 of 263, mean +0.0596) before anything is excised.

  **THE WIN IS 24 DAYS WIDE.** Removing 2020-02-19 -> 03-23 — **24 of ~2,440 OOS trading days,
  1.0% of the sample** — takes the mean from +0.0596 to **+0.0066** and the win share from 263/263
  to 188/263. The 51-day window gives +0.0126 and 210/263. **89.0% of the published edge lives in
  one quarter**, and all six arms (panel x trade cadence) move the same way; U56/M, the arm carrying
  1799's own KEEP cell, is the weakest survivor at 28/44, mean +0.0005.

  **IT IS NOT A COST FACT.** Same 263 keys on the FULL tape: 0 bps **+0.0603** (263/263), 10 bps
  +0.0596, 25 bps +0.0586, 50 bps +0.0569 (261/263). The edge is fully present BEFORE costs and
  SHRINKS as they rise, so saved turnover is not the mechanism — the gross path through the crash is.

  **THE CREDIT IS DRAWDOWN, AND ONLY DRAWDOWN.** Outside the crash the OOS MaxDD gap keeps its sign
  at 88.6% of pairs but loses 84% of its size (+4.07 -> **+0.66 pp**), while the OOS CAGR gap turns
  **negative** (+0.31 -> **-0.26 pp**). Outside 2020 the drift trigger is a small drawdown shaver
  that costs a little return.

  **AND THE SWEEP WAS NEVER RESOLVABLE.** On the FULL tape only **61 of 263** cells have a 95%
  bootstrap CI excluding zero (mean |t| **1.49**, max 3.07); crash-excised it is 26 of 261. Block 63
  agrees (59/263 and 40/261). This is the general lesson for the record: a clean N-of-N sweep across
  a grid whose cells share one tape is not N pieces of evidence, and any such count published
  without a paired SE should be read as a single point estimate.

  **CAPITAL ARM (rule 8, 2017-2026 read exactly once).** DRIFT never reaches more arms than CALENDAR
  on any tape — FULL 3/6 vs 3/6, crash-excised 2/6 vs 2/6 and 2/6 vs 4/6 — reconfirming 1799's own
  V1 reachability KILL. **Path 4a: KILL on every tape** (40 of 420 cells on FULL, 0 of 420 on both
  excised). 1799's standing KEEP-4b cell (U56, T=M, `t=0.16, h=0.12`, C_ISSHARPE) posts FULL 15.62%
  / 1.2451 / -18.16% (H1/H2 1.29/1.20) and OOS **16.36% / 1.2810 / -18.16%** against SPY 15.12% /
  0.8843 / -33.72% (OOS 15.26% / 0.8737 / -33.72%) and live RULES v2 8.62% / 1.2010 / -12.05% (OOS
  9.46% / 1.2766 / -12.05%) — **it still clears 4b FULL+OOS on the real tape, and crashes are part
  of the real tape**, so the candidate is NOT withdrawn. But its own matched edge over the calendar
  ladder is +0.0735 (t +1.16) full and **-0.0123 (t -0.30)** crash-excised, so the dominance claim
  attached to it is withdrawn. **DISCLOSED, because it changes how the excised census reads:** the
  4b collapse 187 -> 80 and the 4a collapse 40 -> 0 are largely a BAR SHIFT — SPY's own MaxDD moves
  from -33.72% to -24.50%, tightening the 4b cap from -20.23% to -14.70% — while the book's MaxDD is
  unchanged at -18.16% on all three tapes. The matched DRIFT-vs-CALENDAR contrast is book-against-
  book on one tape and is immune to that shift; the pass COUNTS are not.

  **SURVIVORSHIP.** U56 / B136 are current-constituent lists and SMALL665 a current sub-$2B screen
  (54 tickers with `max_1d_move >= 1.0` dropped first). Levels are optimistic and both 4b bars are
  easier here than on a point-in-time panel; the contrast is first-order immune, the pass counts are
  not. SMALL numbers are not comparable with pre-2026-09-20 SMALL results (cache grew 439 -> 665).

  Scripts: `research/backtests/2026-09-20_drift-win-episode-or-dial_cloud.py`; caveat memo
  `research/backtests/2026-09-20_drift-trigger_CAVEAT_MEMO.md`. RULES.md unchanged.

## 2026-09-20 — idea 736 (lane cloud): IS CT_RANGE A BETTER-BEHAVED READING OF c_t DISPERSION THAN c_sd? **ANSWERED — NO, AND NEITHER IS c_sd: THE TWO ARE INTERCHANGEABLE AND THE OBJECT IS "c_t DISPERSION". BUT THE INTERCHANGEABILITY IS A *TAIL* FACT, NOT A DISPERSION FACT — THE ONE ESTIMATOR THAT DISCARDS THE TAILS IS MEASURABLY WORSE AT 8 OF 8 CELLS. NO NEW BOOK, NO RULES CHANGE.**

  **THE DEFECT THIS CLOSES.** Idea 735 fitted 23 predictor forms to the de-grossing TIMING RESIDUAL
  on idea 538's 162 cells and found CT_RANGE is the ONLY non-c_sd form of 20 that walks forward,
  landing within 0.5% of the incumbent at both splits with the ORDER FLIPPING between them — a coin
  toss. Both readings were taken at ONE gross (0.75), the rung idea 538 happened to fix, and the
  record has gone on quoting "c_sd" as if it were the QUANTITY rather than one ESTIMATOR of it.

  **THE CONSTRUCTION.** Two dials, exactly the pair the idea's own text names: ESTIMATOR {CSD,
  CT_RANGE, CT_IQR, CT_MAD, CT_SD_RANGE, CBAR, TORS + the constants ZERO/GLOBAL/FAMILY} x GROSS
  {0.25, 0.50, 0.75, 1.00}. Published, not tuned: panel {U56, B136, SMALL665}, family {QUANTILE x9,
  MA-THRESH x9}, cadence {W, M, Q}, split {S2016, S2018}, 10 bps, next-day execution. **648 cells,
  1,296 books, 80 fits, every grid point published.** Both constructions share one unit direction,
  so the whole gross ladder is EXACT off one per-cell state; **G1 re-asserts it against
  `engine.backtest` at 3.5e-18 … 2.1e-17 on all nine panel x cadence pairs.** The CSD-minus-CT_RANGE
  OOS MAE difference is given a PAIRED CELL BOOTSTRAP (2,000 draws, fixed md5 seed, the same 162
  cell indices resampled for both estimators) so the "order flip" is called resolved or not, instead
  of being read off two point estimates.

  **V1 NOT TRIGGERED, V2 TRIGGERED.** CSD is the point-estimate winner at **8 of 8** cells — 735's
  order flip does NOT reappear on the current cache — but the difference is not resolvable anywhere:
  max |t| **1.36**, and the 95% CI covers zero at **8 of 8** (t = -0.61 / -0.68 / -0.67 / -0.93 /
  -0.62 / -1.13 / -0.69 / -1.36). So the surviving object is **"c_t DISPERSION"** and the record must
  state which estimator any published number used — idea 564's unnamed-statistic defect, on the
  scale axis. The two-term `CT_SD_RANGE` buys nothing: OOS MAE ties CSD to five decimals while the
  second term's IS |t| collapses from **6.87 to 2.24**.

  **V3 IS THE SHARP RESULT: THE INTERCHANGEABILITY IS A TAIL FACT.** CT_RANGE (t -1.32 … -0.61) and
  CT_MAD (t -1.08 … -0.55) sit inside CSD's CI at **8 of 8** cells; **CT_IQR is EXCLUDED at 8 of 8
  (t -3.83 … -2.25)** and is the one form that loses to the FAMILY constant outright (0.090373
  against 0.090030 at gross 0.25 / S2018, the single reason "all four beat FAMILY" reads 7 of 8).
  Order is stable at 8 of 8: `CSD < {CT_RANGE, CT_MAD} < CT_IQR`, only the middle pair swapping.
  **What `c_sd` measures is the TAIL of the c_t path, not dispersion generically** — every estimator
  that keeps the tails is statistically indistinguishable from every other, and the interquartile
  range, which throws them away, falls measurably behind. That statement is new and falsifiable.

  **THE GROSS RUNG WAS NOT LOAD-BEARING.** CSD's OOS MAE as a share of the FAMILY constant's runs
  **0.9294 / 0.9150 / 0.9052 / 0.8987** (S2016) and 0.9783 / 0.9721 / 0.9670 / 0.9627 (S2018) across
  gross 0.25 -> 1.00: the ladder moves the SIZE of the estimator's purchase and never the ORDER, so
  735's 0.75-only reading did not carry its result, and no rung rescues CT_RANGE.

  **G2c — A DATA-VINTAGE FINDING THE RECORD NEEDS.** G2b reproduces idea 735's committed cells **on
  U56** (the stable `prices.csv` cache) to **2.61e-07** (c_sd), **3.67e-06** (ct_range), **1.44e-07**
  (c-bar) and **1.38e-05** (turnover). **B136 and SMALL do NOT reproduce, and the cause is the DATA,
  not the construction.** `gshare` (n_gated_in / n_live, a pure panel-composition number with no book
  in it) already differs by **9.58e-06 / 5.12e-05 / 6.42e-02** before any book is run; idea 735 ran
  on a SMALL panel of **439 names** and today's cache holds **665** after the same `max_1d_move >= 1.0`
  rule — a DIFFERENT UNIVERSE — and `prices_broad.csv` was re-fetched with restated adjusted closes
  (B136's IS-window RESPREAD turnover moves **0.184 turns/yr**, SMALL's **1.500**, U56's 1.4e-05,
  with the IS window ending 2016-12-31 in both runs so a longer tape cannot explain it).
  **Every committed number on the SMALL panel from before the 2026-09-20 re-cache is on a different
  universe and is not reproducible today.** A PANEL VINTAGE stamp (name count + cache sha) belongs
  beside every published panel number — the price-side twin of idea 894's tree stamp.

  **V4, THE CAPITAL ARM.** 1,296 books at 10 bps: 4b **39**, 4a **85**. By gross, 4b is 0 / 13 / 16 /
  10 of 324 at 0.25 / 0.50 / 0.75 / 1.00. **PATH 4a: KILL** — on U56, the panel the live book actually
  runs on, 4a is **0 of 432 books and 0 of 20 legal picks**; all 85 passes are on a RESTATED panel
  (B136 49, SMALL665 36), the artefact ideas 763 / 1793 recorded, and that is already the generous
  reading under PROTOCOL rule 3's same-panel comparand. **RULE 8 (2017-2026 read ONCE): 4b 2 of 60
  legal picks, 4a 9 of 60 and all nine at gross 0.25 on the restated panels; the joint (gross, level,
  cadence) chooser clears 4b 0 of 12.** The best reachable book — U56 QUANTILE top-50% monthly
  RESPREAD at gross 0.75, FULL 15.48% / 1.2371 / -19.80% (halves 1.344 / 1.155), **OOS 15.96% /
  1.2185 / -19.80%** at 3.10 turns/yr against SPY 15.12% / 0.8844 / -33.72% (OOS 15.26% / 0.8738) and
  live RULES v2 8.62% / 1.2011 / -12.05% — clears on a **0.43 pp** OOS drawdown-cap margin, the same
  knife-edge as the parked VOLTGT memo's 0.37 pp, and is **NOT filed as a KEEP-candidate**: it is one
  of 1,296 grid points in a run pre-registered for an ESTIMATOR question and needs its own
  pre-registered pass first. The grid's best 4b book (U56 MA-THRESH theta=0.00 monthly DEGROSS at
  gross 1.00, OOS 12.68% / 1.2754 / -15.54%) is unreachable by any legal IS-only chooser.

  **SURVIVORSHIP:** all three panels are CURRENT constituent lists — no delistings — so every CAGR
  LEVEL is inflated and the 4a/4b columns inherit that in full; the headline residual is an
  arm-minus-arm contrast on the SAME names, days and gross, so the bias very largely cancels out of
  it. SMALL drops 54 tickers with `max_1d_move >= 1.0` first. The paired-cell bootstrap resamples
  CELLS, which are not independent, so its SE is if anything optimistic — and it still cannot
  separate CSD from CT_RANGE. GATES 23 of 23. RULES.md, PROTOCOL.md, scan.py, bot.py and baseline.py
  are untouched by idea 736.
  Evidence: `research/backtests/2026-09-20_ct-dispersion-estimator-on-a-gross-ladder_cloud.py` /
  `.result.md` / `.cells.csv` / `.books.csv` / `.ladder.csv` / `.compare.csv` / `.family.csv` /
  `.walkforward.csv` / `.gates.csv`.

## 2026-09-20 — idea 1785 (lane cloud): DOES THE VOLTGT DIAL'S MATCHED-TWIN WIN SURVIVE A PAIRED CIRCULAR-BLOCK BOOTSTRAP? **ANSWERED — SPLIT. KILL THE SHARPE HALF OF IDEA 1771's HEADLINE (it is not distinguishable from zero, and neither is its opposite on SMALL665); THE DRAWDOWN HALF SURVIVES AT ~2 SIGMA AND NO FURTHER. NO NEW BOOK, NO RULES CHANGE.**

  **THE DEFECT THIS PRICES.** Every addendum since 2026-09-20 has demoted the standing VOLTGT memo —
  its rung (1771), its convention (1771), its cadence clause (1767), its panel-sourcing (1763) — and
  what is left carrying the object is ONE sentence: "the vol target is the record's FIRST device to
  beat its own realised-mean-gross-matched constant-gross twin, OOS +0.0587 Sharpe / +6.16 pp MaxDD
  on U56, win share 0.810". That sentence was published as a POINT ESTIMATE with no standard error,
  and its "n" was quoted as 100 cells that are 20 conventions x 5 targets on ONE 2,400-day tape.
  Idea 1537's paired circular-block bootstrap of exactly this dMaxDD had been open and unrun since
  2026-09-10.

  **THE CONSTRUCTION.** Two dials, the protocol maximum: BLOCK LENGTH `B` {5, 10, 21, 63} and the
  twin's GROSS-MATCHING WINDOW `M` {IS, FULL, OOS}. Published, not tuned: target `t` {0.08, 0.10,
  0.12, 0.16, 0.20}, PANEL {U56, B136, SMALL665}, COST {0, 10, 25, 50} bps, the memo's own sigma cell
  `(L=20, d=0)`, weekly, next-day, gross capped at 1.00. **540 book rows and 540 bootstrap cells at
  2,000 paired draws each, every grid point published.** Book and twin are resampled with the SAME
  block offsets, so the difference keeps its pairing; the seed stream is md5-derived and fixed.

  **REPLICATION FIRST.** G1 the fast runner == `engine.backtest` at **1.4e-17 / 2.1e-17 / 3.5e-17**
  (three panels, 10 and 25 bps); G2 reproduces the memo's sections 2-4 at **2.76e-04**; **G3
  reproduces idea 1771's pooled headline EXACTLY — U56 +0.0587 / +0.0616 / 0.810 and B136 +0.0503 /
  +0.0944 / 0.790**; G4 twins bisected to **2.2e-16**. Gates 12 of 12.

  **V1 TRIGGERED AT 4 OF 4 BLOCK LENGTHS. The Sharpe leg is below this tape's resolution.** At the
  memo's own rung the observed U56 OOS dSharpe is **+0.0930**, and its bootstrap t reads
  **+0.80 / +0.78 / +0.87 / +1.04** at B = 5 / 10 / 21 / 63 (SE 0.1156 / 0.1198 / 0.1072 / 0.0899,
  two-sided p **0.398 / 0.450 / 0.400 / 0.307**), with BOTH the percentile and the pivotal 95% CI
  covering zero. Across all 180 OOS cells only **0.033** reach |t| >= 2 on dSharpe, and on U56 and
  B136 the CI covers zero at **1.000** under both conventions. The same instrument kills the
  OPPOSITE claim too: SMALL665's −0.1929 mean twin LOSS reaches |t| >= 2 in only **0.100** of cells.
  Neither "the dial beats its twin on Sharpe" nor "the twin beats the dial on small caps" is
  supported.

  **V2: THE TWO LEGS DISAGREE, AND ONLY THE DRAWDOWN LEG CARRIES SIGNAL.** OOS, 10 bps: dSharpe mean
  +0.0207 with share obs>0 **0.667**; dMaxDD mean +0.0928 with share obs>0 **1.000** and share
  t >= 2 **0.522** (U56 0.567, B136 **1.000**, SMALL665 0.000), share t <= −2 **0.000**. The book's
  drawdown beats its matched twin's at **180 of 180** cells. The two legs must never be averaged into
  one "twin win".

  **V3: THE INSTRUMENT WORKS FOR DRAWDOWN, BUT THE TWO STANDARD CI CONVENTIONS DISAGREE AND THAT IS
  THE REAL LIMIT.** The dMaxDD SE moves only **1.27x** across the whole block ladder (0.0356 at B=5
  to 0.0389 at B=63) — V3 PASS. But the **percentile CI covers zero at 1.000 of 180 cells while the
  pivotal CI excludes it at 1.000 of U56/B136 cells**, because circular block resampling biases the
  drawdown draw distribution DOWN (boot mean +0.033…+0.047 against an observed +0.076) by shredding
  the long declines that make a drawdown. The honest statement is the range: **~1.7-2.1 sigma**, and
  any future wording that leans on this leg must name which CI it used.

  **V4, RULE 8 (2017-2026 read ONCE): THE BOOTSTRAP-t IS A NO-OP ON ONE LEG AND FRAGILE ON THE
  OTHER.** 33 legal IS-only picks: 4b OOS **17 of 33**, 4a OOS **3 of 33**. `C_BOOTT_S` makes the
  IDENTICAL pick to plain `C_ISSHARPE` at 4 of 4 block lengths on all three panels — dividing an
  unresolvable difference by its own SE adds nothing, the same shape of no-op idea 1793 proved for
  `C_GXS`. `C_BOOTT_D` clears 4b OOS **7 of 12** but **4b FULL 0 of 12**: its U56 pick `t = 0.08`
  posts OOS **11.38% / 1.2999 / −12.28%** (PASS, against SPY 15.26% / 0.8738 / −33.72% and live
  RULES v2 9.46% / 1.2769 / −12.05%) yet fails 4b FULL on the CAGR floor (10.22% against
  0.70 x SPY = 10.58%) — and on B136 the TUNED DIAL moves the verdict (B=5 → `t=0.20`, 4b OOS FAIL;
  B >= 10 → `t=0.08`, PASS).

  **CAPITAL ARM.** 15 M=IS books x 4 cost rungs: 4b FULL **8 / 6 / 6 / 5** and 4b OOS **8 / 8 / 7 /
  5** of 15 at 0 / 10 / 25 / 50 bps; 4a FULL 1 / 1 / 0 / 0 and 4a OOS 1 / 1 / 1 / 0. Binding 4b leg
  OOS at 10 bps is `L4_DD` (7 of 15), the other three 5 each. **PATH 4a: KILL** — its 3 passing picks
  are all B136 at `t = 0.08` and only against the live book RESTATED on B136 (1.1019) rather than the
  real live U56 comparand (1.2769), the same panel-restatement artefact ideas 1763 and 1793 recorded.
  **SMALL665 clears 4b 0 of 45 rows at every cost rung — memo addendum A2's FOURTH confirmation.**

  **WHAT IT CHANGES.** Idea 1771's headline loses its Sharpe half; the 0.810 win share is not
  independent evidence and must not be quoted as if it were. The standing VOLTGT memo stays **PARK**
  (ideas 1771 / 1767 / 1793) and nothing here restores it; idea 1793's `C_GXDD` KEEP-4b candidate is
  untouched, with the one note that its U56 pick is the same `t = 0.08` cell this run finds failing
  4b FULL on the CAGR floor. **SURVIVORSHIP:** U56 / B136 / SMALL665 are CURRENT constituents; SMALL
  drops 54 tickers with `max_1d_move >= 1.0` first. RULES.md, PROTOCOL.md, scan.py, bot.py and
  baseline.py are untouched by idea 1785.
  Evidence: `research/backtests/2026-09-20_voltgt-twin-win-block-bootstrap_cloud.py` / `.result.md`
  / `.books.csv` / `.bootstrap.csv` / `.walkforward.csv` / `.surface.csv` / `.gates.csv`.

## 2026-09-20 — idea 1793 (lane B): CAN AN EXPOSURE-NEUTRAL IS-ONLY CHOOSER REACH THE 4b CELLS THAT PLAIN IS SHARPE MISSES? **ANSWERED — YES ON THE DRAWDOWN LEG (4 of 4 large-panel arms against 2 of 4 and 0 of 4), NO ON THE SHARPE LEG, WHERE THE SAME CORRECTION IS A PROVABLE NO-OP. KEEP-CANDIDATE (path 4b) FOR THE CHOOSER; KILL THE RECORD'S STANDING "IS SHARPE REWARDS THE HIGHER-GROSS BOOK" EXPLANATION. NO RULES CHANGE.**

  **THE DEFECT THIS PRICES.** Three runs on 2026-09-20 found the SAME failure and none tried to fix
  it. Idea 1771: IS Sharpe peaks at `t = 0.16` and the surface argmax is the STALER convention,
  which fails 4b OOS on the drawdown cap. Idea 1767: **23 of 24** legal IS-only picks land
  off-diagonal on a STALE scalar "because IS Sharpe rewards the lazier, higher-gross book", and on
  U56 all eight go to `(T=Q, R=M)` and fail. Idea 1763: a chooser handed the sigma source free buys
  SPY 14 of 18 times because SPY's sigma runs hot and pushes the target argmax one rung UP. All
  three blamed EXPOSURE. Idea 1771 also built the machinery to test that — the realised-mean-gross-
  matched constant-gross twin — and that difference is computable ENTIRELY IN SAMPLE, so it is a
  legal rule-8 chooser that had never been run.

  **THE CONSTRUCTION.** Two dials, the protocol maximum, both spent by the chooser: TARGET
  `t` {0.08, 0.10, 0.12, 0.16, 0.20} x REFRESH cadence `R` {D, W, M, Q} = 20 cells per arm.
  Published, not tuned: TRADE cadence `T` {W, M} (each `(panel, T)` is a SEPARATE arm and no chooser
  ever selects across `T`), PANEL {U56, B136, SMALL665}, COST {0, 10, 25, 50} bps. The sigma
  convention is FIXED at the standing memo's `(L = 20, d = 0)`. **480 rows, every grid point
  published.** Each book carries its OWN constant-gross twin bisected to the book's realised mean
  gross (G8 **2.9e-11**) — one matched on the IS window (what the chooser may see) and one on the
  full window (reporting only). Verdict rules V1-V4 were fixed in the script header before the run.

  **REPLICATION FIRST.** G3 reproduces the standing KEEP-4b memo's points 2-4 at max |d|
  **4.605e-05** and G4 reproduces idea 1767's `(T=M, R=W)` U56 OOS row at **5.027e-05**.

  **V1 TRIGGERED. `C_GXDD` — rank by `IS MaxDD(book) - IS MaxDD(its own IS-gross-matched twin)` —
  clears 4b FULL *and* OOS at 4 of 4 large-panel arms**, against `C_ISDD` **2 of 4**, `C_ISLEGS`
  1 of 4 and `C_ISSHARPE` / `C_ISCALMAR` **0 of 4**. U56 pick `t=0.08, R=M`: FULL 11.26% / 1.2285 /
  -16.13% (halves 1.3198 / 1.1442), **OOS 11.87% / 1.2780 / -16.13%** at 2.19 turns/yr against SPY
  15.12% / 0.8843 / -33.72% (OOS 15.26% / 0.8737) and live RULES v2 8.62% / 1.2010 / -12.05%.
  B136 pick `t=0.10, R=W`: FULL 12.17% / 1.1817 / -13.46%, OOS 12.69% / 1.2417 / -13.46%, clearing
  4b FULL+OOS at **0 / 10 / 25 / 50 bps** where the parked memo's own cell fails at 50. DD-cap
  margins **4.10 pp** (U56) and **6.77 pp** (B136) against the parked memo's 0.37 pp. V2 and V3 also
  triggered (mean OOS Sharpe 0.9186 vs 0.9167, mean OOS MaxDD -26.36% vs -27.64%; in-band share
  0.500 vs 0.292).

  **AND THE SHARPE HALF IS A NO-OP, WHICH IS THE KILL THAT MATTERS.** `C_GXS` makes the IDENTICAL
  pick to plain `C_ISSHARPE` in **6 of 6** arms. Across a twin gross range `k = 0.6218 -> 0.9812`
  the twin's IS Sharpe spans **0.0007-0.0057** against the book's **0.2283-0.3347** — **0.2% to
  2.4%** of it — with spearman(is_Sharpe, gx_Sharpe) **0.9985-1.0000** and identical argmax 6 of 6.
  A long-only constant-gross book's Sharpe is invariant in its gross, so **"IS Sharpe rewards the
  lazier, HIGHER-GROSS book" is arithmetically impossible**: exposure carries ~1% of the IS Sharpe
  variation on this dial. What IS Sharpe actually buys is **LESS TIMING** — a higher target is a
  book closer to always-on, and 2009-2016 did not pay for timing. On the DRAWDOWN leg the twin
  carries **55-75%** of the book's IS variation (twin spread 0.047-0.080 against the book's
  0.085-0.092), which is exactly why the same correction is decisive there and vacuous on Sharpe.

  **THE SQUEEZE IS MOVED, NOT ESCAPED.** U56's pick swaps a 0.37 pp DD-cap margin for a **0.68 pp
  CAGR-floor margin** and FAILS at 50 bps on that floor; only B136's `t = 0.10` sits in the middle.
  And **half the dial is still unreachable**: `R = D` clears 4b FULL+OOS at 4 of 4 arms for every
  `t >= 0.10` and **no legal IS-only chooser ever picks it** — the OOS oracle does (`t=0.12, R=D`,
  U56 OOS 15.28% / 1.3485 / -15.79%). Grid totals: 4b FULL+OOS **41 / 35 / 32 / 21** of 120 at
  0 / 10 / 25 / 50 bps, 21 of 120 clearing at ALL FOUR rungs. **SMALL665: 0 of 40 at every rung**,
  confirming the memo's addendum A2 a third time. Binding legs at 10 bps: `L4_DD` 75, `L2_H2` 46,
  `L5_CAGR` 44, `L3_OOS` 42, `L1_H1` 21 of 120.

  **PATH 4a: KILL.** 0 of 36 legal picks; 6 of 120 grid cells at 10 bps, all B136 at
  `t in {0.08, 0.10}` with `R in {D, W}` — and only against the live book RESTATED on B136
  (Sharpe 1.0972) rather than the real live U56 comparand (1.2010), the same panel-restatement
  artefact idea 1763 recorded.

  **GATES 11 of 11.** G0 >= 10y; G1 the two-schedule runner == `engine.backtest` on returns AND
  turnover **0.000e+00**; G2 the cost identity == fresh engine runs at 10 and 25 bps **0.000e+00**;
  G3 / G4 as above; G5 a refresh row moves every held name by ONE common factor (8.9e-16 over
  133,070 refresh rows); G6 exactly two tuned dials; G7 all 480 cells published; G8 twin gross match
  2.9e-11; G9 max realised gross 1.0000 (never levered); **G10 all 36 chooser picks are unchanged
  when every chooser input is rebuilt on a panel PHYSICALLY TRUNCATED at 2016-12-31 — rule 8 tested,
  not asserted.**

  **RESIDUE (rule 6; RULES.md, PROTOCOL.md, scan.py, bot.py and baseline.py untouched):** (1) a
  KEEP-candidate memo with fully implementable RULES wording — target, lookback, staleness, refresh
  cadence and trade cadence all named — is written, and an addendum is appended to the parked VOLTGT
  memo; (2) **any claim that a chooser is bought by EXPOSURE must be scored against a gross-matched
  twin before it is published**: on the Sharpe leg that correction is provably empty, so the claim
  can only ever be a TIMING claim; (3) the refresh half of the dial remains PARK — a real, repeatable
  gain (`R = D`) that no legal in-sample statistic reaches.

  **SURVIVORSHIP.** U56 / B136 are CURRENT-constituent lists and SMALL665 a CURRENT sub-$2B screen
  (54 tickers with `max_1d_move >= 1.0` dropped). Every CAGR and drawdown LEVEL above is optimistic
  and both 4b bars are easier here than on a point-in-time panel. The CHOOSER contrast is same-tape,
  same-names, same-grid with only the ranking statistic moved and is first-order immune; the pass
  COUNTS are not.
  `research/backtests/2026-09-20_exposure-neutral-is-chooser_B.py` / `.result.md` / `.grid.csv` /
  `.choosers.csv` / `.twins.csv` / `.truncated.csv` / `.gates.csv`
## 2026-09-20 — idea 1789 (lane C): IS THE STALE-REFRESH PREFERENCE AN IS-WINDOW FACT OR A REGIME FACT? **ANSWERED — AN IS-WINDOW FACT, AND THE CARRIER IS CRASH-PRESENCE. KILL OF 1767's CHOOSER-BLINDNESS READING; NO NEW BOOK, NO RULES CHANGE.**

  **THE DEFECT THIS CLOSES.** Idea 1767 found that on rule 8's fixed window all four legal IS-only
  choosers picked a STALE gross scalar (R = M or Q) on 2009-2016 and then failed the 4b drawdown cap
  out of sample (U56 t=0.16: all four pick T=Q,R=M, OOS MaxDD **-23.96%** vs the memo's weekly
  **-19.86%**), and the record read that as a chooser defect. A stale exposure scalar only costs money
  **when vol spikes**, and 2009-2016 contains no drawdown deeper than the 2015-16 correction.

  **THE ANSWER.** Same book, same two-schedule runner, same panels, same targets, same costs as 1767 —
  only the chooser's visible window moves (**G3 cross-run reproduces 1767's published picks with 0
  mismatches, max |d| 4.5e-05**). With IS LENGTH HELD FIXED AT 8 YEARS the STALE share of legal IS-only
  picks runs **79.2% (W0 2009-2016, rule 8's own) / 75.0 / 62.5 / 41.7 / 0.0 / 0.0 (W5 2014-2021)**, and
  the collapse lands exactly where the 2020 crash enters the window. The idea's own two named windows
  agree (N1 2010-2018 **62.5%**, N2 2012-2020 **4.2%**). Rank corr(SPY IS MaxDD, stale share) **+0.638**
  JOINT / **+0.600** T-conditional, quoted DESCRIPTIVELY — the windows overlap heavily, so no p-value is
  computable and none is claimed.

  **CRASH-PRESENCE, NOT RECENCY.** The slid family confounds the two (sliding forward both acquires 2020
  and drops 2009-2012), so a control 2x2 separates them: **main effect of crash-presence -50.0 pp**
  (stale 2.1% with a crash in IS vs 52.1% without) against **main effect of recency -4.2 pp** (25.0%
  late vs 29.2% early). X1 2009-2019 -> X2 2009-2020 adds **one year** to an eleven-year window and takes
  the stale share **54.2% -> 4.2%**.

  **THE MECHANISM, PRICED.** FRESH minus STALE is **-0.0003 Sharpe / +0.23 pp MaxDD inside W0** — an
  argmax over indistinguishable cells falls to the stale one on noise and saved turnover — and
  **+0.1967 Sharpe / +12.23 pp MaxDD inside W4**, where every chooser finds it instantly. Reported
  against our own reading: on the crash-free post-2021 OOS spans d(post Sharpe) turns **-0.1011**, so the
  preference tracks crash-presence in whichever sample it is measured on, in both directions.

  **THE CAPITAL ARM IS UNCHANGED AND SHARPER.** Over 384 book cells: 4b **119**, **4a 0** (the live
  book's -12.05% MaxDD is unreachable for a 0.12/0.16-target vol-scaled book). At 10 bps the STALE
  scalar clears 4b at **0 of 48** cells and the FRESH scalar at **32 of 48** (mean OOS MaxDD -32.37% vs
  -20.78%); binding leg is `L4_DD` throughout with `L5_CAGR` binding 0 times, and SMALL clears nothing.
  Rule 8 (2009-2016 chooses, 2017-2026 read once): **4 of 24 picks clear 4b OOS and all four are FRESH**;
  all 8 U56 picks are stale and clear nothing.

  **WHAT CHANGES.** Nothing in the book. RULES.md, PROTOCOL.md, scan.py, bot.py and baseline.py are
  untouched (rule 6). One item is left for the Sunday review as a finding, not a change: any claim of
  the form "no legal IS-only chooser can reach X" that rests on rule 8's fixed 2009-2016 window is
  untested against the possibility that the window does not contain the event that prices X, and the
  cheap test is to slide the IS window at fixed length and read whether the argmax moves.

  GATES **10 of 10 PASS**. Survivorship: U56/B136 current-constituent, SMALL a current sub-$2B screen
  (54 tickers dropped); the window-to-window contrasts are same-tape and first-order immune, the pass
  COUNTS are not. Script `research/backtests/2026-09-20_stale-refresh-is-window-or-regime_C.py`.

## 2026-09-20 — idea 1613 (lane C): IS EVERY CADENCE CLAIM IN THE RECORD A c* CLAIM QUOTED AT ONE RUNG? **ANSWERED, BOTH WAYS — YES FOR THE ORDERING, NO FOR THE KEEP VERDICT. KILL: NO RULES CHANGE, NO NEW BOOK.**

  **THE DEFECT THIS PRICES.** PROTOCOL rule 2 binds every backtest to ONE cost rung, so every cadence
  verdict this repository has ever committed is a point reading of a function of cost. Idea 1586 found
  the frozen anchor's weekly cadence beating its quarterly twin by only **c\* = 12.4 bps**. This run asks
  how much of the committed cadence record sits on a slope that steep.

  **THE CENSUS.** Mechanical extraction over LEADERBOARD.md and CHANGELOG.md under a rule fixed before the
  run: **86 BROAD cadence-comparison sentences, 30 STRICT** (explicit ordered pair). **76 of 86 (88.4%)
  and 25 of 30 (83.3%) are quoted at a SINGLE cost rung**; 8 BROAD quote a ladder, 2 quote a c\*, and
  exactly **1 of 86 quotes a ladder spanning the whole 5-50 bps band**. Every extracted sentence is
  published to `.census.csv` so the classification is auditable, and the STRICT denominator is carried
  because the BROAD rule cannot tell a rebalance cadence from rule 9's weekly cache refresh.

  **THE RE-PRICING.** 24 books (FRAME {LIVE, INC} x PANEL {U56, B136, SMALL} x CADENCE {D, W, M, Q}),
  the whole cost axis exact: `r(c) = r_gross - turnover*c/1e4` reproduces fresh `engine.backtest` runs at
  10, 25 and 50 bps to **0.000e+00**, and a closed-form `Sharpe(c)` matches the direct reduction to
  6.7e-16. Over 180 pairwise verdicts (6 cadence pairs x 5 windows x 6 frame-panels), **43 (23.9%) FLIP
  SIGN inside 5-50 bps** and **0 of 180 cross more than once** — the comparison is MONOTONE in cost, so
  a single c\* describes it completely. Median c\* among in-band crossers **27.5 bps** (IQR 17.3-33.7).
  By frame **LIVE 34.4% vs INC 13.3%**; by window OOS 27.8%, IS 19.4%; by pair DvM 33.3% down to
  **MvQ 3.3%**. G9: idea 1586's committed headline is re-derived at **c\* = 12.42** against 12.4.

  **AND THE FLIP IS PREDICTABLE FROM THE MARGIN THE RECORD ALREADY PUBLISHES.** Readings with
  `|dSharpe@10| < 0.05` flip **50.7%** of the time (n = 69); readings at `>= 0.05` flip **7.2%**
  (n = 111). Median |d@10| is 0.0221 among flippers against 0.0843 among non-flippers.

  **WHY IT IS A KILL ANYWAY.** Scanning c in [0, 50] at 0.25 bps for all 24 books, with the live RULES v2
  comparator re-priced at the same rung, the **4b verdict (FULL and OOS) is EMPTY over the whole band for
  22 of 24 books, holds over the ENTIRE band for 2, and is RUNG-CONDITIONAL for 0**. The 4b legs are
  dominated by the DD cap and the CAGR floor, which a 40 bps cost swing moves far less than it moves the
  Sharpe ranking of two adjacent cadences. The rung reorders cadences often and changes a KEEP decision
  never. The two passers are U56/INC: the frozen anchor **W** (15.80% / 1.1537 / -19.13%; OOS 17.32% /
  1.1857; 2.87x/yr) and its quarterly twin **Q** (15.49% / 1.1515 / -19.89%; OOS 17.43% / 1.1885;
  **1.64x/yr**), each passing on [0,50]. 4a: 2 of 24 at any rung.

  **RULE 8 (2017-2026 READ ONCE), WITH THE RUNG ITSELF AS DIAL 2.** **4 of 12 (panel x frame x chooser)
  groups change their IS pick with the rung they quote** — U56/INC/C_SHARPE picks W at 5 and 10 bps and Q
  at 25 and 50, i.e. the 12.42 bps crossing surfacing as a tuning artefact — so the rung is a real free
  parameter of a cadence search. Spending it is negative-value: pooled over 24 cells, C_SHARPE mean OOS
  Sharpe **0.8815** (dS vs anchor **-0.0464**), C_MEMO 0.9198 (-0.0080), **C_ANCHOR 0.9278** for choosing
  nothing; **0 of 24 beat the live RULES v2 book** on either chooser and 16 of 24 beat SPY.

  **THE CONSTRUCTIVE HALF (memo written, NOT adopted).** A blanket interval requirement in rule 2 buys
  nothing, because the verdicts this protocol commits to are rung-invariant. The cheap fix is a margin
  trigger, since c\* costs no extra backtest: *"A claim that one rebalance cadence beats another must
  publish the break-even cost `c*` at which the comparison reverses whenever the quoted Sharpe margin at
  10 bps is below 0.05; above that margin the point quote stands."* It fires on 38.3% of readings and
  catches the half that actually flips. Pre-stated adoption trigger: the flip base rate must survive on a
  second corpus not built from these two frames.

  **GATES 19 of 19.** G0 >= 10y; G1/G1b fast runner == `engine.backtest` on returns AND turnover
  (0.000e+00); G2 derived 25 and 50 bps rungs == fresh engine runs (0.000e+00); G3 LIVE/W == the committed
  RULES v2 baseline row; G4 INC/W == the committed 2026-09-04 anchor (3.7e-05); G5 exactly two dials;
  G6 no chooser reads a row on or after 2017-01-01 (truncated re-fit, tested not asserted); G7 all 120
  grid cells published; G8 max realised gross 0.7500; G9 the c\* solver re-derives 1586's 12.4;
  G11 closed-form Sharpe(c) == the direct reduction (6.7e-16); G10 turnover per cadence published.

  **SURVIVORSHIP.** U56 / B136 are CURRENT-constituent lists and SMALL a CURRENT sub-$2B screen, so every
  CAGR and drawdown LEVEL is optimistic. The cadence contrasts are same-tape, same-names, same-frame, and
  the SHAPE of each contrast in cost is arithmetic on one tape. **RULES.md, PROTOCOL.md, scan.py, bot.py
  and baseline.py are untouched by this run.**

## 2026-09-20 — idea 1767 (lane cloud): IS THE VOLTGT016 CANDIDATE'S MONTHLY BLOWOUT A REBALANCE-COUNT FACT OR A SIGNAL-STALENESS FACT? **ANSWERED — STALENESS, 100% OF IT. KILL THE STANDING MEMO'S "THE WEEKLY REBALANCE IS LOAD-BEARING". A CHEAPER BOOK DOMINATES IT AND RULE 8 CANNOT REACH THAT EITHER.**

  **THE DEFECT THIS CLOSES.** Idea 956 found the standing KEEP-4b candidate's OOS MaxDD goes −19.9% →
  −24.2% on U56 and −18.8% → −26.1% on B136 when the cadence moves weekly → monthly, and its memo
  addendum concluded "the weekly rebalance is load-bearing and must stay in any RULES wording". But a
  monthly cadence changes TWO things at once — how often the NAMES are re-spread, and how stale the
  gross scalar `g = clip(t / sigma20, 0, 1)` is when applied — and in the standard construction `g` can
  only move ON a trade day, so the two are perfectly confounded. The memo's clause was never a claim
  about the rebalance.

  **THE CONSTRUCTION.** Two nested schedules on one book, and the separation is the whole run: the book
  carries a scalar `g_eff` READ OFF `g_t` ONLY ON A REFRESH DAY (schedule **R**), so R alone controls
  staleness; on a TRADE day (schedule **T**) the names are re-spread to `g_eff * ew_t`; on a refresh day
  that is not a trade day the book keeps its names and is scaled by ONE common factor to `g_eff`, a pure
  exposure trade costing |g_eff − held|. The diagonal `T == R` is the committed book exactly. Two tuned
  dials, T and R, each over {D, W, M, Q}; PANEL {U56, B136, SMALL665}, TARGET {0.12, 0.16} and COST
  {0, 10, 25, 50} bps are reported axes. **384 scored books, every cell published** to `_grid.csv`.

  **THE ANSWER.** Of the weekly-minus-monthly OOS drawdown gap, refreshing the SCALAR weekly while
  trading the names MONTHLY recovers **+4.57 pp of +4.38 on U56 (104%), +7.36 of +7.35 on B136 (100%)
  and +7.62 of +7.58 on SMALL665 (101%)**; doing the opposite — weekly names on a MONTHLY scalar —
  recovers **−0.28 / −0.45 / −1.16 pp (−6% / −6% / −15%)**. The interaction is +0.09 / +0.43 / +1.11 pp.
  **The 4b verdict is a function of R alone**: pooled over panels and targets at 10 bps, `R ∈ {D, W}`
  clears full 4b in 4 of 6 cells at EVERY trade cadence including quarterly, and `R ∈ {M, Q}` clears
  **0 of 6 at every trade cadence including daily**. T is inert on the verdict.

  **THE CONSTRUCTIVE HALF WORKS.** `(T=M, R=W)` dominates the candidate on both panels at strictly lower
  cost: U56 FULL 15.71% / 1.2129 / −19.68% (halves 1.2864 / 1.1468), **OOS 16.11% / 1.2343 / −19.68% at
  1.51 turns/yr** against the memo's 15.94% / 1.2193 / −19.86% at 1.83 — **+0.015 of OOS Sharpe,
  +0.18 pp of drawdown, −17.5% of turnover**; B136 OOS 15.38% / 1.1886 / −18.74% at 1.61 against
  15.36% / 1.1837 / −18.76% at 1.93. It clears 4b FULL and OOS at 0 / 10 / 25 bps and fails only at 50,
  on the CAGR floor.

  **AND RULE 8 CANNOT REACH IT (2017-2026 read ONCE).** With T and R chosen jointly on 2009-2016 only,
  **4 of 24 legal IS-only picks clear 4b OOS and 0 of 24 clear 4a OOS**; **23 of 24 land off-diagonal on
  the WRONG side**, taking a STALE scalar (`R = M` or `Q`) because IS Sharpe rewards the lazier,
  higher-gross book. On U56 all eight IS picks go to `(T=Q, R=M)` — OOS −20.83% / −23.96%, 4b OOS FAIL
  at both targets — while the no-choice control `(T=W, R=W)` passes at both. The OOS oracle is
  `(T=Q, R=D)`: U56 16.89% / 1.2892 / −19.18%. So the finding is a WORDING fix, not a tuned pick, and
  the candidate stays **PARK** (idea 1771); this run does not restore it.

  **WHAT SECTION 9 OF THE MEMO SHOULD SAY INSTEAD.** "`g` is re-read and the book's total exposure reset
  to it **at least weekly**; the equal-weight re-spread of the names may run on any cadence from daily
  to monthly." Shipping "weekly rebalance" as written pays a cost the book does not need and does not
  protect the drawdown it claims to.

  **BINDING LEGS AND THE NEGATIVE HALF.** Over 384 cells: 4b FULL 119, 4b OOS 119, full 4b 119, **4a 0,
  4a OOS 0**. On U56/B136 the ONLY binding leg is the DD CAP (32-41 of 64 per panel × target; every
  other leg binds 0-2 times). On SMALL665 every one of 128 cells fails 4-5 legs.

  **GATES 9 of 9.** G0 `sigma20(t)` is a trailing window closing at t, 1.277e-15; G1 the two-schedule
  runner == `engine.backtest` on returns AND turnover on the diagonal, 0.000e+00; G2 the cost identity
  `r(c) = r0 − turnover·c/1e4` == the engine at 10 and 25 bps, 0.000e+00; **G3 the standing memo's
  committed U56 and B136 cells (points 2-4) reproduce at max |Δ| 4.605e-05**; G4 each of 85,914 refresh
  rows moves every held name by ONE common factor (spread 8.882e-16); G5 SMALL drops 54 tickers at
  `max_1d_move >= 1.0`; G6 exactly two dials; G7 no chooser statistic reads a row on or after
  2017-01-01; G8 all 384 cells published; G9 no RNG.

  **SURVIVORSHIP.** U56 / B136 are CURRENT-constituent lists and SMALL a CURRENT sub-$2B screen, so every
  CAGR and drawdown LEVEL is optimistic. The T × R contrasts are same-tape, same-names, same-scalar
  comparisons with only the two schedules moved and are first-order immune; the pass COUNTS are not.

  **STATUS.** ANSWERED. No new KEEP, **no rule change** (PROTOCOL rule 6); the standing candidate stays
  PARK and its memo carries a new addendum with the corrected wording. RULES.md, PROTOCOL.md, scan.py,
  bot.py and baseline.py are untouched. Evidence:
  `research/backtests/2026-09-20_voltgt-trade-vs-refresh-cadence_cloud.py` / `_grid.csv` /
  `_choosers.csv` / `_gates.csv` / `.txt`.

## 2026-09-20 — idea 1753 (lane cloud): IS THE STANDING U56 / GROSS-1.00 / WEEKLY 4b PASS A TRADE-CADENCE ARTEFACT? **ANSWERED — NO. IT IS A CONTIGUOUS CADENCE WINDOW D..M THAT DIES ONLY AT Q, AND THE RULE-8 CHOOSER LANDS INSIDE IT. KEEP-CANDIDATE (path 4b) RE-CERTIFIED ON U56 ONLY.**

  **THE DEFECT THIS CLOSES.** Idea 1741 priced the band's drawdown credit at three TRADE cadences and
  found the sign reversing outright at Q (positive in 89.4% of weekly books, 81.8% of monthly, 3.0% of
  quarterly). The record's standing band 4b passer — U56, the live RULES v2 clause-2 equal-weight band
  book (c = 0.03, gated weight to CASH) at gross 1.00, WEEKLY — had never been scored as a 4b VERDICT
  against that ladder: idea 1694 walked the weekly PHASE, not the CADENCE, and idea 1761's CAL arm
  published D / W / M / Q without the 2W rung, without per-leg margins, and without a chooser.

  **THE CONSTRUCTION.** Two tuned dials: CADENCE LADDER {D, W, 2W, M, Q} at the committed
  last-trading-day anchor (2W = every second weekly anchor; BOTH its phases published) x PANEL AXIS
  {U56, B136, SMALL665}. Reported, not tuned: GROSS {0.75, 1.00}, COST {0, 10, 25, 50} bps
  reconstructed exactly off the cost-0 leg. **144 scored books, every cell published** to `_grid.csv`,
  with all five 4b legs, their margins in their own units, and the failing-leg set at each.

  **THE ANSWER — A WINDOW, NOT A RUNG.** On U56 at gross 1.00 / 10 bps, **4 of 5 rungs clear all five
  4b legs**: D 11.20%/1.1899/−14.77% (OOS 12.45%/1.2873), W 11.53%/1.2008/−15.91% (OOS
  12.67%/1.2759), 2W-a 11.81%/1.2141/−15.99% (OOS **13.10%/1.3096**), M 11.90%/1.1734/−18.81% (OOS
  12.82%/1.2251), against SPY 15.12%/0.8843/−33.72% (OOS 15.26%/0.8737/−33.72%). **Q alone fails**, on
  the DD cap by itself (−26.07% against the −20.23% cap, L4_DD −5.84 pp) while still clearing the CAGR
  floor by +0.07 pp. 1741's Q reversal is a DRAWDOWN reversal and it does not reach a tradable rung.
  Over the cost ladder 19 of 24 U56 g=1.00 cells pass; 2W and M survive all four rungs, D and W die
  only at 50 bps and only on the CAGR floor.

  **RULE 8 (cadence chosen on 2009-2016 only, 2017-2026 read ONCE): the pass is REACHABLE.** All three
  legal IS-only choosers — IS Sharpe, IS Calmar, IS 4b-leg count — land on **M** on U56 at gross 1.00,
  inside the passing set, and all three clear 4b OOS: **12.82% / 1.2251 / −18.81%** against live RULES
  v2 9.46% / 1.2766 / −12.05% and SPY 15.26% / 0.8737 / −33.72%. The cost of choosing against the OOS
  oracle (2W-a at 1.3096) is **−0.085 of OOS Sharpe**. This is the first cadence dial in the record
  whose IS argmax reaches a 4b passer; the VOLTGT016 candidate reached 0 of 3 on U56 (idea 1771).

  **WHAT DOES NOT SURVIVE, and it is half the finding.** The window is a **gross-1.00 AND U56** object.
  At gross 0.75 — the live book's own rung — **0 of 24** cells pass on any panel at any cadence, the
  CAGR floor binding at every one (idea 1757's realised-gross reading, reproduced here). On B136 only
  2W-a clears all five legs and the IS choosers pick W/M, which fail OOS: **0 of 6** legal picks. On
  SMALL665, **0 of 24**, failing 4–5 legs at every rung. **0 of 144 cells clear path 4a** anywhere —
  the book's H2 sits 0.0007 below the live book's and its drawdown 3.9 pp deeper. Pooled over panels
  and gross, legal picks clear 4b OOS 3 of 18 and 4a OOS 0 of 18. Binding-leg census over 144 cells:
  **L5_CAGR 115 / L2_H2 60 / L3_OOS 52 / L1_H1 40 / L4_DD 35**; Q is the only rung where the DD cap is
  the majority binder (20 of 24).

  **GATES 9 of 9.** G0 the book IS `baseline.rules_v2_weights(px, 0.03, g)` at 0.000e+00; G1 the fast
  runner == `engine.backtest` on returns AND turnover at 0.000e+00; G2 the cost identity
  `r(c) = r0 − turnover·c/1e4` == the engine at 10 and 25 bps, 0.000e+00; **G3 CROSS-RUN: idea 1761's
  12 committed CAL cells (D/W/M/Q x 3 panels, gross 1.00, 10 bps) reproduce at max |Δ| 8.882e-16**;
  G4 the 2W mask partitions W (977 = 489 + 488, disjoint); G5 SMALL drops 54 tickers at
  `max_1d_move >= 1.0`, 665 kept; G6 exactly two dials; G7 no chooser statistic reads a row on or
  after 2017-01-01; G8 all 144 cells published; G9 no RNG anywhere.

  **SURVIVORSHIP.** U56 / B136 are CURRENT-constituent lists and SMALL a CURRENT sub-$2B screen, so
  every CAGR and drawdown LEVEL above is optimistic and both 4b bars are easier here than on a
  point-in-time panel. The cadence contrasts are same-tape, same-names, same-rule comparisons with
  only the trade dates moved and are first-order immune; the pass COUNTS are not.

  **STATUS.** KEEP-candidate (path 4b) for the band book at gross 1.00 on U56 at any cadence in D..M,
  memo `research/backtests/2026-09-20_band-g100-cadence_KEEP4b_MEMO.md` with exact RULES wording,
  awaiting Sunday review. **No rule change this run** (PROTOCOL rule 6); RULES.md, PROTOCOL.md,
  scan.py, bot.py and baseline.py are untouched. Evidence:
  `research/backtests/2026-09-20_band-g100-cadence-artefact_cloud.py` / `_grid.csv` / `_choosers.csv`
  / `_gates.csv` / `.txt`.

## 2026-09-20 — idea 1757 (lane C): IS THE 4b CAGR FLOOR JUST A GROSS BAR IN DISGUISE? **ANSWERED — YES ON THE LEG, NO ON THE VERDICT. KILL THE PER-UNIT RESTATEMENT AND THE NOMINAL-GROSS READING. NO NEW BOOK.**

  **THE DEFECT THIS CLOSES.** Idea 1741 found the 4b CAGR floor is the binding leg almost everywhere
  (H1 417 / H2 606 / DD 370 / **CAGR 1,049** of 1,188 cells) and idea 1761 found "ALL 52 4b passes sit at
  gross 1.00, 0 of 168 at gross 0.75". If the floor is satisfied by EXPOSURE alone, PROTOCOL rule 4b is
  selecting books for holding more beta than for any device, and every 4b count in the record is a gross
  census quoted as a verdict.

  **THE CONSTRUCTION.** Two tuned dials: GROSS LADDER (0.05..1.00 in 20 rungs — the record's prior grids
  carried three) x PANEL AXIS {U56, B136, SMALL}. Published, not tuned: DEVICE {BAND = the live RULES v2
  clause-2 device at c = 0.03 with gated weight to CASH, NOBAND = the same equal-weight book ungated},
  CADENCE {D, W, M, Q}, COST {0, 10, 25, 50} bps. **1,920 rows, every point published** to
  `_grid.csv`; both KEEP paths at every one. The second device arm is what lets the question be asked at
  MATCHED REALISED GROSS rather than at matched labels.

  **THE ANSWER, PART 1 — THE LEG IS A GROSS BAR.** CAGR is a straight line in realised gross: pooled
  `CAGR = -0.0048 + 0.1667*gross` at **R² +0.9241**, and within every panel x device **R² +0.9785 to
  +0.9999**. The floor's own pass indicator regressed on realised gross alone gives **R² +0.5689 (FULL) /
  +0.4586 (OOS)**; adding the DEVICE label buys +0.029 and adding PANEL AND CADENCE +0.033. The floor
  therefore reduces to one number per cell — the realised gross at which it is crossed: **0.600**
  (U56/NOBAND) to **0.930** (SMALL/BAND), and SMALL/BAND never crosses it at any cadence.

  **THE ANSWER, PART 2 — THE VERDICT IS NOT A GROSS CENSUS.** Realised gross explains only **R² +0.0233**
  of the 4b FULL pass indicator and **+0.0279** of the OOS one, because the DD CAP runs the OTHER WAY in
  gross (its own leg R² +0.5354, opposite sign). 4b is a two-sided EXPOSURE WINDOW: at 10 bps **all 14 of
  14** 4b FULL passers lie in realised gross **[0.606, 0.711] (width 0.104)**, **0 of the 430 cells
  outside it pass**, and only 14 of the 50 cells inside it do (sufficiency 0.280). Binding legs over 480
  cells: H1 40 / H2 180 / DD 134 / **CAGR 377**, and **217 of the 231** cells clearing every other FULL
  leg die on the floor alone.

  **THE NOMINAL-GROSS READING IS AN ARTEFACT OF A 3-RUNG LADDER.** On 20 rungs the FULL passers span
  NOMINAL gross 0.60..1.00 (5 rungs; only **28.6%** at 1.00) and collapse onto ONE realised window. The
  live band device at nominal 1.00 realises **0.710** — exactly where the ungated book at nominal 0.65
  sits. At matched realised gross (34 panel x 0.025-bin cells carrying both devices) the 4b FULL pass
  rate is BAND **0.039** vs NOBAND **0.044**, differing in **5 of 34** bins: the device label is nearly
  inert once exposure is held.

  **THE CONSTRUCTIVE HALF FAILS.** Stating the floor PER UNIT OF REALISED GROSS does remove the exposure
  content (R² on gross +0.5689 -> **+0.0004**) but removes the LEG with it: CAGR-leg failures fall
  **377 -> 6 of 480**, 4b FULL passes rise **14 -> 231** (48% of the grid), 4b OOS 20 -> 244, and **not
  one cell fails the per-unit floor alone**. A bar nothing fails is not a bar. The defensible residue is
  a REPORTING form, not a protocol change: publish a book's realised mean gross BESIDE its 4b verdict,
  never divide by it.

  **RULE 8 (2017-2026 READ ONCE).** Four IS-only choosers (IS Sharpe / IS Calmar / IS floor slack / IS
  per-unit slack) x 3 panels: **0 of 12 clear 4a OOS, 0 of 12 clear 4b OOS, 0 of 12 clear the per-unit
  4b OOS**. Eleven of 12 picks sit at nominal gross 1.00 and every one dies on the DD CAP, never on the
  floor — best pick U56 C_SHARPE -> NOBAND Q **OOS 18.84% / 1.1633 / -28.56%** (SH pass, CAGR pass, DD
  fail at a -20.23% cap) against the live book at 9.46% / 1.2766 / -12.05% and SPY at 15.26% / 0.8737 /
  -33.72%. This replicates idea 1590's "argmax IS Sharpe lands on gross 0.95-1.00 while the 4b passes sit
  lower" on a ladder six times denser.

  **CAPITAL ARM.** 13 cells clear 4b FULL *and* OOS — 12 of them the STANDING U56 band family (prior art
  from 1694/1741) and one a plain de-gross; **none clears 4a on any panel**. Cost ladder 4b FULL 19 / 14 /
  10 / 8 at 0 / 10 / 25 / 50 bps. **NO NEW BOOK; RULES.md and PROTOCOL.md untouched per rule 6.**

  **GATES 7/7.** G1 bt_np vs `engine.backtest` **1.388e-17**; G2 the BAND arm IS `baseline.rules_v2_weights`
  at **0.000e+00**; G3 exact cost reconstruction at 25 bps 1.388e-17; G4 1,920 rows; G5 NOBAND realised vs
  nominal gross 6.6e-03 (drift, diagnostic); G6 the 1694/1741 anchor replicates at **2.723e-05** (FULL
  11.53% / 1.2008 / -15.91%, OOS 12.67% / 1.2759 / -15.91%); G7 the g=0.75 BAND rung IS the live book at
  **0.000e+00**. Survivorship: U56/B136 are current constituents, SMALL a current sub-$2B screen (house
  filter, 666 columns); the leg-vs-verdict statements are within-panel and first-order immune, the pass
  COUNTS are not.
  `research/backtests/2026-09-20_4b-cagr-floor-a-gross-bar_C.py`

## 2026-09-20 — idea 1771 (lane B): IS THE STANDING VOLTGT016 4b OOS PASS DECIDABLE ACROSS THE SIGMA-CONVENTION SURFACE? **ANSWERED — NO. IT IS A KNIFE-EDGE, AND THE KNIFE IS THE TARGET RUNG. DOWNGRADE THE RECORD'S ONE STANDING KEEP-4b CANDIDATE TO PARK; KILL THE t = 0.16 CERTIFICATION. THE DIAL SURVIVES — VOL-TARGETING IS THE FIRST DEVICE IN THIS RECORD TO BEAT ITS OWN MATCHED TWIN AT SCALE. NO NEW BOOK, NO RULES CHANGE.**

  **THE DEFECT THIS CLOSES.** The record has exactly ONE standing KEEP-4b candidate heading for a
  Sunday review (`2026-09-20_voltgt-panel_KEEP4b_MEMO.md`, idea 1730). Its U56 4b OOS pass clears
  the drawdown cap by **0.37 pp**, and addendum A1 (idea 1715) already flipped it to FAIL by reading
  `sigma` one day staler — ONE alternative convention, tested ONCE. `sigma_t` is not a primitive: it
  is a convention with a LOOKBACK `L` and a STALENESS `d`, and the memo's proposed RULES wording
  (its section 9) names NEITHER. The surface those two choices span had never been mapped.

  **THE CONSTRUCTION.** Two dials, the protocol maximum: `L` {5, 10, 20, 40, 60} x `d` {0, 1, 2, 5}
  = **20 convention cells**, every grid point reported. Published, not tuned: target
  `t` {0.08, 0.10, 0.12, 0.16, 0.20}, PANEL {U56, B136, SMALL665}, COST {0, 10, 25, 50} bps. Every
  VOLTGT book is paired with its OWN constant-gross twin carrying the SAME REALISED MEAN GROSS on
  the SAME window (bisection, matched to < 1e-10). **300 VOLTGT books + 600 matched twins x 4 cost
  rungs = 2,400 scored rows, all published.** Verdict rules V1-V4 were fixed in the script header
  before the run.

  **REPLICATION FIRST.** Idea 1730's 12 published numbers reproduce at max |d| **2.8e-04** (U56 FULL
  15.61% / 1.2028 / -19.86%, OOS 15.94% / 1.2196 / -19.86%; B136 FULL 15.94% / 1.2050 / -18.76%,
  OOS 15.36% / 1.1839 / -18.76%), and A1 reproduces exactly: `d = 1` gives U56 OOS MaxDD
  **-20.7709%** against the published -20.77%, 4b OOS FAIL.

  **THE ANSWER — V1 TRIGGERED. CONVENTION PASS-SHARE 0.250.** At the candidate's own `t = 0.16`,
  only **5 of 20 convention cells clear 4b OOS on U56** and **8 of 20 on B136**. The memo's cell
  `(L = 20, d = 0)` is one of the five. A 4b pass holding at a quarter of the conventions its own
  rule wording leaves open is a property of the CELL, not of the BOOK.

  **THE CARRIER IS THE RUNG, AND 4b HERE IS A TWO-SIDED SQUEEZE.** The OOS DD-cap fail-share is
  monotone in the target — U56 **0.00 / 0.10 / 0.20 / 0.75 / 0.95** and B136 **0.00 / 0.10 / 0.25 /
  0.60 / 0.80** at t = 0.08 / 0.10 / 0.12 / 0.16 / 0.20 — while the CAGR floor binds only BELOW
  t ~ 0.10 (U56 0.45, B136 0.85 at t = 0.08). The convention-robust band is **t in {0.10, 0.12} on
  BOTH panels** (pass-share 0.90 / 0.80 on U56, 0.85 / 0.75 on B136) and the memo's rung sits on the
  wrong side of it. This is also a counter-example to the record's standing 'the CAGR floor is the
  binding leg almost every time': here `L4_DD` fails **0.40** of the whole U56 surface against
  `L5_CAGR`'s **0.09**.

  **AND IS SHARPE WALKS THE CHOOSER STRAIGHT INTO THE FRAGILE RUNG.** IS Sharpe peaks at t = 0.16 on
  both panels (U56 1.1822 at L20/d0 against 1.1339 at t = 0.12; B136 1.2301 against 1.1572), and the
  IS argmax over the whole surface is `t0.16 L20 **d1**` — the STALER convention, which is the cell
  A1 showed fails.

  **RULE 8 (2017-2026 read ONCE) — AT THE CANDIDATE'S OWN RUNG, 0 OF 3 LEGAL IS-ONLY CHOOSERS REACH
  A 4b-OOS-PASSING CELL ON U56.** `C_ISSHARPE` and `C_ISLEGS` both pick `L20 d1` -> OOS 15.76% /
  1.2012 / **-20.77% FAIL**; `C_ISDD` picks `L40 d1` -> **-20.83% FAIL**. Only the no-choice control
  `C_MEMO` passes, and `C_MEMO` is hindsight. B136 survives all three, so the pass is **panel- AND
  chooser-dependent**. With `t` free, `C_ISLEGS` lands on **t = 0.12 on BOTH panels** and clears 4b
  OOS on both (U56 `t0.12 L40 d0` 14.48% / 1.2392 / -18.06%; B136 `t0.12 L20 d0` 13.86% / 1.2220 /
  -16.01%) — a legal IS-only route to a passing cell that does not go through t = 0.16. Totals:
  **4b OOS 7 of 18 legal picks, 4a OOS 0 of 24**; SMALL665 0 of 8, every pick below SPY.

  **THE CONTROL — V4 NOT TRIGGERED, AND THIS IS THE RUN'S ONE POSITIVE RESULT.** At IDENTICAL
  realised mean gross, pooled over 100 cells per panel at 10 bps, the vol target buys OOS
  **+0.0587 of Sharpe and +6.16 pp of MaxDD on U56** (win share 0.810) and **+0.0503 / +9.44 pp on
  B136** (0.790); the matched twins clear 4b OOS **4** and **0** times against the VOLTGT books' 51
  and 47. At the memo's own cell the twin (constant gross k = 0.9338) posts OOS 17.06% / **1.1266** /
  **-27.46%** against 15.94% / 1.2196 / -19.86%. **This is the first device in this record to survive
  its own realised-gross-matched twin at scale** — BAND, MAXVOL, SPYFILT, STOP, MADIST and the eight
  sleeves all lost. It does NOT survive on SMALL665, where the plain twin wins 100 of 100
  (dSharpe -0.2516), the same panel-dependence idea 1632 found for the band.

  **COST LADDER AND SMALL CAPS.** 4b OOS passes per 100 cells: U56 58 / 51 / 38 / 29 and B136
  57 / 47 / 40 / 31 at 0 / 10 / 25 / 50 bps. **SMALL665: 0 of 100 at every cost rung and every
  convention**, confirming addendum A2 on a 5x wider surface.

  **RESIDUE, not a rules change (rule 6; RULES.md, PROTOCOL.md, scan.py, bot.py and baseline.py
  untouched):** (1) the standing KEEP-4b candidate should be read as **PARK** — an addendum saying so
  is appended to its memo; (2) **publish the CONVENTION PASS-SHARE beside any 4b verdict whose signal
  has a lookback**, the way idea 956 proposed the phase pass-share for the rebalance date — it is
  free and it separates a 0.90 book from a 0.25 book that read identically at their canonical cell;
  (3) any RULES wording naming a volatility must also name its lookback and its staleness, or it is
  not implementable without a second, uncertified choice. This run does NOT certify t = 0.12 in
  t = 0.16's place: the pass-share table is OOS-visible and cannot select a rung. It also does not
  close idea 1537, whose block bootstrap of the VOLTGT-vs-twin dMaxDD is not run here. Gates 10/10
  (fast path == `engine.backtest` at <= 3.5e-17 on all three panels at two cost rungs; twin gross
  match < 1e-10). Survivorship: U56/B136 are current constituents, SMALL665 a current sub-$2B screen
  (665 of 719 names, `max_1d_move >= 1.0` dropped) — every pass count is the OPTIMISTIC read.
  `research/backtests/2026-09-20_voltgt-sigma-convention-surface_B.py`

## 2026-09-20 — idea 1632 (lane C): IS THE BAND'S U56-ONLY SURVIVAL A PANEL EFFECT OR A NAME-COUNT EFFECT? **ANSWERED — PANEL. KILL THE NAME-COUNT HYPOTHESIS; CONFIRM IDEA 1617. NO NEW BOOK.**

  **THE DEFECT THIS CLOSES.** Idea 1617's one convincing survivor — the live band c = 0.03 beating its
  realised-gross-matched de-gross twin, on U56 alone — is the live book's ONLY matched-exposure win in
  the record, and it was confounded. U56 is both a different PANEL and the SMALLEST panel by NAME COUNT,
  and under the live convention (gross / N_priced per eligible name, gated-out weight to cash) the band
  is a BREADTH device: one gated name moves realised gross by 1/56 on U56 and 1/665 on SMALL. A contrast
  shrinking like 1/N reproduces 1617's whole cross-panel ordering with no panel content at all.

  **THE CONSTRUCTION.** Two dials: N_NAMES (uniform seeded draws without replacement from each panel's
  own traded columns; ladder 20/36/56/100/136/300 truncated at panel size, plus each panel's FULL set as
  the ALL rung) x BAND c {0.00, 0.03, 0.06, 0.10}. Published, not tuned: PANEL {U56, B136, SMALL},
  DRAW (24 per rung, **291 draws**), COST {0, 10, 25, 50} bps. Every band book is paired with its OWN
  twin — the same names ungated, scaled by a constant k solved so the twin carries the SAME REALISED mean
  gross to machine precision (closed form: inside a segment the scaled book's gross path is
  `kGP / (kGP + 1 - kGF0)` with P, F0 independent of k; gated at G11). **1,164 band books + 1,164 twins
  x 4 cost rungs = 4,656 rows, all published.**

  **REPLICATION FIRST.** The ALL rungs reproduce 1617 to the published digit: U56 dSharpe **+0.0827 FULL
  / +0.1499 OOS**, B136 **-0.0161 / +0.0136**, SMALL **-0.0461 / -0.0520**.

  **THE ANSWER — THE DIRECTION IS THE OPPOSITE OF THE HYPOTHESIS.** H0 required mean dSharpe to DECREASE
  in N; it decreases at **9 of 48 ladder steps — 0 of 8 on U56**, 1 of 16 on B136, 8 of 24 on SMALL. At
  the matched rung **N = 56, 0 of 48 subsamples reach U56**: B136 draws land at FULL -0.0371 (sd 0.0412)
  and SMALL at -0.0851 (sd 0.0654) against U56's +0.0827 (z **+2.91 / +2.57**), and OOS 0.000 / 0.000
  (z **+3.79 / +3.27**); same at the plain 200d gate c = 0.00. Subsampling **U56 DOWN SHRINKS** the
  contrast: +0.0827 (N=56) -> +0.0610 (36) -> +0.0515 (20). SPY is not the mechanism — U56 draws WITHOUT
  SPY score +0.0592 against +0.0542 with it.

  **WHICH LEG: THE PANEL DEPENDENCE IS ENTIRELY IN THE RETURN LEG.** The band's DRAWDOWN credit is near
  panel-invariant and flat in N above 56 (c = 0.03: U56 **+4.34 pp**, B136 +5.93, SMALL +6.45 — U56 gets
  the SMALLEST credit). Its CAGR cost is flat in N inside a panel and a ~**3x effect ACROSS** them
  (U56 **-0.72 pp/yr**, SMALL -1.46, B136 **-1.99**). The band does the same thing to drawdown everywhere
  and only costs U56's names less return.

  **CAPITAL ARM — THE WIN IS REAL AND STILL NOT CAPITAL-WORTHY, AND THE TWIN IS THE BETTER 4b BOOK.** Of
  1,164 band books at 10 bps: 19 clear 4a FULL, 5 clear 4b FULL, **3 clear 4b FULL *and* OOS** (all U56,
  N=20, draws 3/18) and none of those clears 4a. Their own matched TWINS clear 4b FULL **19 (U56) / 53
  (B136)** against the band books' 4 / 1. The 4b CAGR floor fails on **0.996** of band books (DD cap
  0.069). Cost ladder 4b FULL: 6 / 5 / 4 / 0 at 0 / 10 / 25 / 50 bps.

  **RULE 8 (2017-2026 read ONCE).** Three IS-only choosers x 3 panels: **0 of 9 picks clear 4a OOS and
  0 of 9 clear 4b OOS**, every one on the CAGR floor (8 of 9 pass the DD cap). The live inheritance is
  the best OOS contrast in the run (U56 +0.1499) and still delivers OOS 9.46% / 1.2769 / -12.05% against
  SPY 15.26% / 0.8738 / -33.72% and a 10.68% floor. The 3 passing books are random 20-name subsets no
  chooser reaches: hindsight, recorded as such.

  **RESIDUE, not a rules change (rule 6; PROTOCOL.md and RULES.md untouched):** the band's drawdown
  credit is a CONSTANT OF THE CONSTRUCTION and should stop being re-priced panel by panel; its RETURN
  cost is the only panel-dependent leg, so "the band works on panel X" is a claim about what the gate
  costs X's names in return and should be written that way. Gates 19/19 (G1/G2/G3/G11 vs
  engine.backtest 0.000e+00-6.2e-15; G4 gross match 0.000e+00; G6 clean). Survivorship: U56/B136 are
  current constituents, SMALL a current sub-$2B screen (54 names dropped at max_1d_move >= 1.0, 665
  remain); the headline is a within-draw contrast and first-order immune, the 4b counts are not.
  `research/backtests/2026-09-20_band-u56-panel-or-namecount_C.py`

## 2026-09-20 — idea 1627 (lane cloud): IS EVERY SLEEVE AND HEDGE IN THE RECORD A CARRY CLAIM WEARING AN INSTRUMENT? **ANSWERED — YES. KILL THE SLEEVE FAMILY; KEEP ONE ACCRUAL LINE. NO NEW BOOK.**

  **THE DEFECT THIS CLOSES.** Idea 1602 took ONE instrument, SHY, and found its whole contribution
  to the live band book is reproduced by a zero-duration accrual at the same realised rate. But the
  record has routed weight into SEVEN OTHERS — IEF, TLT, GLD, TIP, HYG, LQD, UUP — and every one of
  those routings is written as a claim about the INSTRUMENT rather than about the rate it earns.

  **THE CONSTRUCTION.** Live RULES v2 band book (gross 0.75, weekly, 10 bps, t+1); fraction F of the
  gated-out NAV routed to a sleeve. ETF arm = the instrument marked to market. MATCH arm = a
  constant daily accrual compounding to THAT INSTRUMENT'S OWN realised CAGR on the same tape, same
  names, same days, same turnover charge — so `ETF - MATCH` is the instrument's price path and
  nothing else. MATCH_IS sets the rate from 2009-2016 only and is the arm rule 8 uses. Dials: F
  {0, 0.25, 0.50, 0.75, 1.00} and the instrument (8). 3 panels x 8 x 5 x 3 = **360 priced cells**,
  all published.

  **THE ANSWER.** **0 of 24 panel x instrument cells survive at F = 1.00**; 12 of 96 over all F,
  every one at F <= 0.50 where the sleeve is too small to matter. Mean dSharpe / dMaxDD: SHY
  **+0.0012 / +0.38 pp** — the only positive, and an independent replication of 1602's +0.0009 on a
  wider set — then IEF -0.0101/-3.99, UUP -0.0430/-0.11, TIP -0.0529/-3.39, LQD -0.1278/-7.81, TLT
  -0.1422/-13.21, HYG -0.2482/-8.75, GLD -0.2731/-3.94. The deficit is MONOTONE in F for 7 of 8.
  TLT at F = 1.00 costs -20.3 pp of MaxDD on U56 and -28.3 pp on SMALL against an accrual paying
  TLT's own 1.08 %/yr.

  **THE ONE 4b-CLEARING INSTRUMENT IS ALSO THE WORST SUBSTITUTION FAILURE.** Every ETF-arm 4b pass
  in the run is GLD (U56 and B136 at F = 0.50/0.75/1.00 clear 4b FULL *and* OOS; U56 F = 0.75 OOS
  15.12 % / 1.4002 / -14.98 % against SPY 15.26 % / 0.8738 / -33.72 %). An accrual at gold's own
  9.51 %/yr beats it by +0.63 of Sharpe at F = 1.00 with 7.1 pp less drawdown: the pass is CARRY
  wearing a hedge's name.

  **RULE 8 (2017-2026 read ONCE).** Two IS-only choosers x 3 panels: **the ETF arm's 6 picks clear
  4a OOS 0 times and 4b OOS 0 times.** U56 and B136 both pick LQD F = 1.00 -> OOS 1.0729 / -24.31 %
  and 0.9309 / -25.25 % against a live book at 1.2769 / -12.05 % and 1.1019 / -12.24 %; every pick
  roughly DOUBLES the live drawdown. The 4b-clearing GLD cells sit at IS-Sharpe rank **#35/#39/#40
  of 40** (U56), **#26/#37/#40** (B136), **#38/#39/#40** (SMALL) — dead last, so no chooser reaches
  them. MATCH_IS's OOS 4a/4b passes run on a RISKLESS accrual of 8.78 %/yr (HYG IS CAGR) and
  7.57 %/yr (TLT IS CAGR) and are labelled fiction, not candidates.

  **RESIDUE, not a rules change (rule 6; PROTOCOL.md and RULES.md untouched):** a sleeve should be
  written as an ACCRUAL RATE, and any instrument proposed above that accrual must clear the
  `ETF - MATCH` contrast before its name enters the clause. Gates 19/19. Survivorship: B136/SMALL
  are current constituents; SMALL drops 54 names with `max_1d_move >= 1.0` (665 remain).
  `research/backtests/2026-09-20_every-sleeve-a-carry-claim_cloud.py`

## 2026-09-20 — idea 956 (lane cloud): DOES A PHASE-AVERAGED 4b VERDICT CHANGE WHICH BOOKS PASS? **ANSWERED — BARELY, AND ONLY IN ONE DIRECTION. KILL THE PROTOCOL CHANGE; PARK ONE FREE REPORTING LINE. NO NEW BOOK.**

  **THE CORPUS.** Six books the record has certified or is standing on — TOP20 (the 2026-09-04
  first KEEP-4b shape), BAND03_G075 (live RULES v2), BAND10_G100 (1719/896's U56 passer), EWELIG,
  MAXVOL060 (1617's PARK) and VOLTGT016 (the standing KEEP-4b candidate found by idea 1730 THIS
  DAY) — x 3 panels x 26 phases (DOM21 + DOW5) x 4 cost rungs = **1,872 scored books**, all
  published. Dials: phase grid and averaging rule. **MEAN / MEDIAN / MIN / SHARE50 are ESTIMATORS
  and can never BE a KEEP** — no allocation of capital produces a median-of-Sharpes; TRANCHE (1/P
  of NAV per phase-book, re-levelled daily) is the only tradable arm.

  **THE ANSWER.** Over 144 (panel x grid x book x cost) cells CANON certifies 30 on 4b FULL.
  **MEDIAN passes 25, keeps 25 of 30 and newly certifies 0** (disagreement 0.035 FULL / 0.049 OOS);
  MEAN passes 33, keeps 25 and **newly certifies 8**; MIN 16; SHARE50 25; TRANCHE 38, keeping
  30 of 30. **The averaging rule is not a neutral estimator choice — MEDIAN only de-certifies and
  MEAN only loosens** — which is itself the reason not to adopt one silently. At the 10 bps primary
  rung MEDIAN and CANON disagree on **1 of 36** cells.

  **AND THAT ONE CELL IS THE RECORD'S OWN FIRST KEEP-4b BOOK.** U56/DOM21/**TOP20** passes 4b at the
  canonical month-end and **fails at 16 of its 21 DOM phases** (phase pass-share **0.238**),
  de-certifying at all four cost rungs; the only other loss is the same book at B136/DOW5/0 bps.
  **Every de-certified cell in the run is TOP20.** Every other certified cell in the corpus has a
  phase pass-share of **0.800-1.000**.

  **CONSTRUCTIVE RESIDUE (Sunday review only; PROTOCOL.md untouched):** publish the **PHASE
  PASS-SHARE** beside every 4b verdict. It is free — it falls out of the same 21 runs a phase check
  already makes — it is a statement about the book rather than about an estimator, and on this
  corpus it is the one number that separates the record's single fragile 4b certification from
  every robust one.

  **THE STANDING KEEP-4b CANDIDATE SURVIVES, WITH A LIMIT NAMED.** VOLTGT016 clears 4b FULL and OOS
  at **5 of 5 weekly phases on B136 and 4 of 5 on U56** and holds under CANON, MEAN, MEDIAN,
  SHARE50 and TRANCHE alike. Its DOM21 failure is NOT a phase result: on a monthly cadence its OOS
  MaxDD blows out to **-24.2 % (U56) / -26.1 % (B136)** against **-19.9 % / -18.8 %** weekly, so the
  weekly rebalance is load-bearing and must stay in any RULES wording. Addendum appended to its memo.

  **RULE 8 (2017-2026 read ONCE): the phase is a KILL as a dial.** Choosing the rebalance date in
  sample is worth **-0.0215** of OOS Sharpe on DOM21 (3 of 18 wins) and **-0.0058** on DOW5 (7 of
  18); the tradable TRANCHE buys -0.0400 (DOM21) and +0.0021 (DOW5) against CANON — i.e. nothing.
  Both KEEP paths per-phase @10 bps: DOM21 4a FULL 0/378, 4a OOS 7/378, 4b FULL 31/378, 4b OOS
  31/378; DOW5 1/90, 11/90, 32/90, 32/90. Binding legs among the 405 4b failures: **L4_DD 0.654**,
  L5_CAGR 0.637, L2_H2 0.462, L3_OOS 0.412, L1_H1 0.240 — idea 944's ranking reproduced on an
  independent corpus. Gates 28/28, including a cross-run replay of idea 1730's committed VOLTGT
  memo at max|d| 0.0000 on both panels.
  `research/backtests/2026-09-20_phase-averaged-4b-verdict_cloud.py`

## 2026-09-20 — idea 1738 (lane C): IS THE WINDOW-MATCHED 4a TEST TESTABLE ON A SOMETIMES-OFF CORPUS? **ANSWERED — YES, AND THE TWO WINDOW CONVENTIONS ARE NOT THE SAME TEST. KILL the ACTIVE-DIFF restatement; the ACTIVE-GROSS one is a NO-OP. NO NEW BOOK.**

  **THE DEFECT THIS CLOSES.** Idea 1631 priced three restatements of PROTOCOL rule 4a and could not
  adjudicate the first — the WINDOW-MATCHED one — because its corpus had no variance on the only
  axis that matters: every committed book is deployed on ~100% of days (act-share 1.000 at 50 of 52
  cells) and differs from the incumbent's book at diff-share 1.000 at 44 of 52. A window-matched
  test can only differ from a full-window test when the window is genuinely SHORTER, so 1631's
  verdict on (i) was a statement about its corpus, not about the restatement.

  **THE CORPUS 1631 LACKED.** Four SWITCH families — SPYFILT / STOP / BREADTH / VOLTGT, the four the
  idea names — each a causal market-state statistic thresholded at the IS-window quantile that puts
  its ON-share on a **0.30-0.90 ladder**; two ARMS turn a switch into a book: **CASH** (hold the
  incumbent when ON, sit flat when OFF -> act-share = s) and **OVER(f)** (BE the incumbent when OFF,
  hold f x the incumbent when ON -> diff-share = s). 7 shares x 2 arms (f = 0.25/0.50/0.75) x 3
  panels = **423 books, 336 real + 84 NULL** (seeded uniform switches at the same shares, no
  information). Realised **act-share 0.170-1.000, diff-share 0.000-0.914**; 420 of 423 cells sit
  strictly inside (0.05, 0.95) on the diff axis. Weekly, 10 bps, t+1, long-only, max gross 0.7373.

  **THE ANSWER, AND IT SPLITS.** **R1a (the device's DEPLOYED window) moves 1 of 336 verdicts** at
  every MINN rung {250, 500, 750, 1000, 1500} — one SMALL SPYFILT|CASH|s=0.90 cell missing by
  dSharpe **-0.0044** — so matching the window to realised gross is a distinction without a
  difference even across 0.17-1.00 of coverage. **R1b (the days the book actually DIFFERS from the
  incumbent) flips ALL 38 R0 passes to FAIL and passes 0 of 336 at every rung**, with the lowest
  divergence at diff-share 0.1-0.2. The two conventions 1631 treated as one restatement are two
  different tests, and only one of them is a restatement of 4a at all.

  **WHY — AND IT IS MECHANICAL, NOT TAPE.** On the diff window the DD leg still holds **38 of 38**
  (the deviation is +5.30 pp SHALLOWER) and **both Sharpe legs fail 38 of 38**, because a de-gross
  deviation leaves Sharpe near-invariant on the very days it is applied: median |dSharpe| runs
  **0.0830 / 0.0279 / 0.0091 at f = 0.25 / 0.50 / 0.75**, shrinking with (1-f), and what is left is
  the cash drag, i.e. negative. This is NOT a power failure — the paired circular-block t (63d, 400
  draws, seed 20260920, inherited conventions) of mean excess on the diff window reaches **|t| > 2
  at 258 of 336**, and **332 of 336 are NEGATIVE with 0 of 336 positive at |t| > 2**. The window can
  tell the books apart; its uniform answer is that no deviation in the corpus pays for itself on its
  own days. NULL leakage is 0 of 84 under every test at every rung.

  **RULE 8 (2017-2026 read ONCE).** R0 and R1a pick the IDENTICAL book on all three panels — U56
  BREADTH|OVER f=0.25|s=0.40 OOS **5.79% / 1.1318 / -7.69%**; B136 STOP|OVER f=0.50|s=0.60 **5.67% /
  0.9876 / -8.60%**; SMALL VOLTGT|OVER f=0.25|s=0.60 **4.13% / 0.6689 / -10.83%**, the run's only OOS
  4a pass — while **R1b selects NOTHING on IS on any panel at any (MINN, f)**, so it cannot serve as
  a chooser; f* had to fall back to the current rule's IS argmax, which is itself the finding.
  Both KEEP paths over the corpus: 4a FULL **38/336**, 4a OOS 39/336, **4b FULL 0/336, 4b OOS 0/336**.
  Bars: SPY FULL 15.12% / 0.8843 / -33.72%, OOS 15.26% / 0.8737 / -33.72%; RULES v2 OOS 9.46% /
  1.2766 / -12.05% (U56), 7.85% / 1.1017 / -12.24% (B136), 3.64% / 0.5458 / -14.16% (SMALL).
  GATES **24/24** (cost axis exact 0.00e+00 x3; baseline == live `rules_v2_weights` 0.00e+00 x3;
  the OVER f=1.00 control reproduces the incumbent 0.00e+00 x3; hard-truncated IS replay identical
  x3; no leverage). Survivorship (rule 9): current-constituent panels, absolute levels are upper
  bounds, every claim is a within-tape contrast.

  **CONSTRUCTIVE RESIDUE (proposed for Sunday review only; PROTOCOL.md, RULES.md, scan.py, bot.py
  and baseline.py NOT modified).** Leave rule 4a as written — this confirms 1631's KILL on a corpus
  that could have refuted it. But the run turned up the one deviation statistic in the record that
  ADJUDICATES at this sample length: the diff-window MEAN-EXCESS t, decisive at 258 of 336 cells,
  against idea 1511's 0 of 240 for a MaxDD contrast and idea 1709's 12 of 27 for an IS-Sharpe
  margin. A device's deviation should be quoted as that t, on the days it is actually a deviation,
  rather than as a full-window Sharpe delta — and on that ruler 332 of 336 devices in this corpus
  are negative.

## 2026-09-20 — idea 1709 (lane C): IS THE RULE-8 PICK INSTABILITY A PLATEAU ARTEFACT OR A REAL PREFERENCE? **ANSWERED — A PLATEAU ARTEFACT, AT EVERY SINGLE MOVE EVENT. BUT THE PLATEAU IS A HAZARD, NOT A COMFORT. KILL (capital), NO NEW BOOK.**

  **THE DEFECT THIS CLOSES.** Idea 720 (earlier today) convicted rule 8's chooser: a year-deleted
  IS window moves the pick at 8 of 12 chooser x panel pairs. But that was measured as a COUNT OF
  MOVES, and a count cannot distinguish a FLAT surface (ties reshuffling, a statement about the
  grid) from a REAL preference overturned by one year of tape (a statement about the tape, and a
  much more serious one). 1709 computes the statistic 720 never did: the MARGIN between the
  argmax and its rival, against that same margin's own leave-one-IS-year-out spread.

  **CONSTRUCTION.** Two dials and no more: **band c {NOGATE, 0.00, 0.01, 0.02, 0.03, 0.05, 0.075,
  0.10, 0.15, 0.20}** x **gross G {0.05, 0.10, ..., 1.00}** = 200 books per panel on **U56 /
  B136 / SMALL** = **600 REAL BOOKS**, every one in `grid.csv` with FULL / H1 / H2 / IS / OOS
  metrics and both KEEP-path verdicts. Weekly, 10 bps, next-day execution, no leverage (max
  realised gross 1.0000 over all 600). Deletion convention identical to idea 720: the book is
  NEVER re-run, the calendar year is removed from the SCORED RETURN STREAM. Gates 21 of 21, incl.
  a bit-for-bit replay of `baseline.rules_v2_weights` (max|d| < 1e-12) and a cross-run match on
  all three committed U56 cells (LIVE 8.62%/1.2011/-12.05%, PICK 11.72%/1.1726/-16.30%, PARK
  11.42%/1.1188/-19.75%).

  **THE METHOD POINT, AND IT MATTERS.** The naive comparator — the LOYO SD of the winner's OWN IS
  Sharpe — is the WRONG scale by three orders of magnitude (0.1681 against a paired 0.0001): the
  winner and its rival move together when a year is deleted, and only their DIFFERENCE decides the
  pick. Every t here is on the PAIRED SD, with a 400-draw random-contiguous-252-day null published
  beside it. The second trap: the rank-2 rival is the SAME BAND one gross rung down — a
  near-duplicate, mean margin **0.0002** of IS Sharpe — so the rank ladder measures GRID
  RESOLUTION, not preference. The ladder that adjudicates is the best cell in each OTHER band.

  **THE ANSWER.** **0 of 10 leave-one-IS-year-out pick moves goes to a rival the undeleted IS
  window could resolve** at |t| > 2 (median |t| at a move event **0.292**, max **1.123**); 10 of
  22 single-year refits move the argmax — 720's instability, reproduced on a 200-cell grid — and
  **10 of 10 moves cross to a different BAND**, never to the adjacent gross rung. On the
  cross-band ladder only **12 of 27** rivals are resolved (median |t| 1.65, mean margin 0.0715
  against a mean paired SD of 0.0378), and only **3 of 9** of the record's committed (panel, cell)
  pairs are distinguishable from their own panel's IS argmax — B136's committed 2026-09-19 PICK
  sits 0.0011 of IS Sharpe below that panel's argmax against a paired SD of 0.0493, t **+0.02**.

  **BUT FLATNESS IS NOT COMFORT — THE CAPITAL HALF.** The IS window cannot separate its argmax
  from **100 of 200 cells on average (50.2% of the grid)**, and those IS-indistinguishable cells
  do NOT behave alike out of sample: OOS CAGR runs **0.28% to 18.27%**, OOS MaxDD **-0.84% to
  -44.38%**, and only **10 of 301** plateau cells clear 4b OOS. Three LEGAL IS-only tie-breaks of
  the SAME tie (C_PLAT_LO / MID / HI) spread OOS CAGR by **8.97%** on average. The chooser is not
  choosing; the tie-break is.

  **RULE 8 (2017-2026 read ONCE per chooser).** 4 of 21 chooser x panel picks clear 4b OOS, **2 of
  21 clear 4a OOS**; mean OOS Sharpe 0.9472 against SPY's 0.8738. U56 C_SHARPE reaches
  `c0.10/g1.00` (OOS 12.14% / 1.1940 / -16.30%, 4b OOS PASS) — the record's ALREADY-COMMITTED
  pick, not a new book. Both KEEP paths over all 600 cells: 4a FULL 59 (all SMALL), 4a OOS 69,
  4b FULL 26, 4b OOS 31, BOTH 20. OOS bars: SPY 15.26% / 0.8738 / -33.72%; RULES v2 U56 9.46% /
  1.2769 / -12.05%, B136 7.85% / 1.1019 / -12.24%, SMALL 3.64% / 0.5459 / -14.16%.
  **NO NEW KEEP CANDIDATE IS PROPOSED** — every 4b-clean cell sits in the known high-gross region
  the record already holds, and this run's own measurement says no legal IS-only chooser can be
  trusted to land on it.

  **CONSTRUCTIVE RESIDUE (proposed for Sunday review only; PROTOCOL.md, RULES.md, scan.py, bot.py
  and baseline.py NOT modified).** Rule 8 should say WHICH argmax and publish its margin: quote
  every walk-forward pick with the paired leave-one-IS-year-out t against its best CROSS-BAND
  rival. Below |t| = 2 the pick is a tie-break and should not be quoted as a preference. This
  agrees with lane B's independent idea 1713 the same day from the other direction — robustness
  on the IS window buys nothing OOS precisely BECAUSE the IS objective cannot see the dial it is
  picking.

  **SURVIVORSHIP (rule 9).** U56 / B136 are current-constituent lists; SMALL is a current-screen
  sub-$2B panel with every name whose max 1-day move >= 1.0 dropped (54 dropped, 666 columns
  remain). Absolute levels are UPPER BOUNDS; the object measured is the SEPARATION of two cells
  on one fixed tape. Script
  `research/backtests/2026-09-20_rule8-pick-margin-vs-deletion-noise_C.py`.

## 2026-09-20 — idea 1713 (lane B, run 2): DOES A DELETION-ROBUST RULE-8 CHOOSER BEAT PLAIN IS-ARGMAX OUT OF SAMPLE? **ANSWERED — NO. ROBUSTNESS MOVES THE CELL AT 1 OF 9 PANEL x CHOOSER PAIRS AND THAT ONE MOVE IS A LOSS THAT DESTROYS THE ONLY 4b OOS PASS. KILL; NO NEW BOOK. THE REASON IS THAT THE IS OBJECTIVE CANNOT SEE THE DIAL IT IS PICKING.**

  **THE DEFECT THIS CLOSES.** Idea 720 (earlier today) acquitted the 4a/4b verdicts under a
  single-calendar-year deletion (2 of 260 and 0 of 260 move) but convicted the CHOOSER: a
  year-deleted IS window moves the rule-8 pick at 8 of 12 chooser x panel pairs and the OOS 4b
  verdict at 5 of 12, while 44 of 100 perturbed picks clear 4b OOS and 0 of 100 clear 4a. That
  left an open constructive question — the perturbation ensemble CONTAINS passing books the
  argmax walks past, so does choosing a DELETION-ROBUST cell on the same IS window buy anything?

  **CONSTRUCTION.** Two dials and no more: **band c {NOGATE, 0.00, 0.03, 0.10}** x **gross G
  {0.30,0.40,...,1.00}** on **U56 / B136 / SMALL** = **96 real books**, every one in `grid.csv`.
  Weekly, 10 bps, next-day execution. Four choosers, all seeing 2009-2016 ONLY — **A_SHARPE**
  (argmax IS Sharpe, what the record uses), **R_MEAN**, **R_MIN** (worst case) and **R_MODAL**
  over the 8 leave-one-IS-year-out deletions — plus an **ORACLE_OOS** published as the upper
  bound, never a pick. 2017-2026 read ONCE per chooser. Deletion convention identical to idea
  720: the book is never re-run, the year is removed from the SCORED RETURN STREAM. Gates:
  RULES v2 reproduces the record's committed U56 / B136 / SMALL cells (8.62%/1.2010/-12.05%,
  7.96%/1.0972/-12.24%, 4.66%/0.7184/-12.48%) and the U56 A_SHARPE pick reproduces the
  2026-09-19 rule-8 PICK at 11.72%/1.1724/-16.30% against 720's committed 11.72%/1.1726/-16.30%.

  **(1) THE LITERAL ANSWER IS NO.** Robustness moves the chosen cell at **1 of 9** (panel x robust
  chooser) pairs. The one move is a LOSS: U56 R_MIN goes (0.10, G 1.00) -> (NOGATE, G 1.00),
  **dOOS Sharpe -0.0676**, and turns the run's only 4b OOS pass into a fail. 4b OOS: A_SHARPE
  **1/3**, R_MEAN 1/3, R_MODAL 1/3, R_MIN **0/3**. 4a OOS **0/3** for all four.

  **(2) THREE OF THE FOUR CHOOSERS ARE THE SAME FUNCTION.** Over all 96 cells the leave-one-year-out
  MEAN Sharpe equals the plain IS Sharpe to **max |diff| 0.0032** (mean 0.0010). Deleting one of
  eight years cannot move an eight-year Sharpe enough to re-rank anything, so R_MEAN and R_MODAL
  are arithmetically A_SHARPE. Only R_MIN differs — and what worst-case robustness selects for is
  **less gating** (NOGATE), not better out-of-sample behaviour.

  **(3) WHY — AND THIS IS THE FINDING.** The IS objective is **near-invariant to the dial it is
  choosing**. IS Sharpe moves **0.0015-0.0106** across the ENTIRE gross ladder (G 0.30 -> 1.00)
  against a leave-one-year-out SD of **0.090-0.248**: a ratio of **0.010-0.075**. The same ladder
  moves **OOS MaxDD by 10.9-29.2 pp** and **OOS CAGR by 3.9-12.9 pp**. The argmax-vs-runner-up
  margin is **0.0002-0.0013** of Sharpe — **0.09% to 1.4% of the deletion SD**. So IS-argmax pins
  to **G = 1.00 on 3 of 3 panels** while the OOS-Sharpe oracle sits at **G = 0.30 on 3 of 3**, and
  idea 720's "the pick moves under a deleted year" is on this grid a **PLATEAU** fact: 7 / 4 / 7 of
  8 LOYO years reproduce the undeleted argmax, and the years that differ separate cells by ~1% of
  a deletion SD. No re-weighting of a Sharpe objective can fix this, because the flatness is
  arithmetic (scaling weights barely moves Sharpe), not statistical.

  **(4) THE BAND MARGIN, BY CONTRAST, IS REAL AT TWO PANELS.** argmax-vs-best-OTHER-band is
  **0.30 deletion-SDs on U56** (c 0.10 over NOGATE) and **0.87 on SMALL** (NOGATE over c 0.10),
  against 0.012 on B136. The chooser can resolve WHICH BAND; it cannot resolve WHICH GROSS.

  **WHAT THE RECORD SHOULD DO.** Stop trying to stabilise rule 8's chooser by robustifying its
  objective — the instability is a flat surface, and the one robust variant that does move loses.
  **Proposed (NOT adopted here; PROTOCOL.md, RULES.md, scan.py, bot.py and baseline.py are all
  unmodified): rule 8 should pick the BAND by Sharpe and pick GROSS by 4b's own legs** — the
  feasible interval idea 1695 measured at mean width 1.11 of 20 rungs — rather than by the same
  argmax. That is idea **1705**, filed this run. Grid-wide this run: FULL 4a **0/96**, FULL 4b
  5/96, OOS 4a 5/96, OOS 4b 8/96. **SURVIVORSHIP:** U56, B136 and SMALL are all current
  constituents; every number above inherits that bias.

## 2026-09-20 — idea 720 (lane cloud): DOES ANY PUBLISHED IS-vs-OOS DRIFT SURVIVE A SINGLE-YEAR DELETION? **ANSWERED — NO, 12 OF 15 REVERSE SIGN, BUT THAT IS A KILL OF THE STATISTIC, NOT A FINDING ABOUT ANY YEAR: THE DRIFT IS INSIDE ITS OWN DELETION NOISE AT 11 OF 15 PAIRS AND THOSE ARE EXACTLY THE 11 THAT REVERSE. THE 4a/4b VERDICTS ARE ACQUITTED (2 OF 260 MOVE); RULE 8'S PICK IS NOT (8 OF 12 PAIRS MOVE). NO RULES CHANGE.**

  **THE DEFECT THIS CLOSES.** Idea 536 found that deleting calendar 2020 alone reverses idea 301's
  MA-residual drift on B136 (-0.2423 -> +0.1245) and U56 (-0.0222 -> +0.3213). Nobody had asked
  whether that is a fact about 2020 or a fact about the resolution of a drift statistic at this
  sample length. This lane's idea 1695, pushed earlier today, sharpened the stake: 4b is a
  two-leg gross interval whose mean feasible width is 1.11 of 20 rungs, so every standing verdict
  in this repository is a knife edge and one year of tape is a large perturbation.

  **CONSTRUCTION.** Two dials: **YEAR {NONE, 2008..2026}** x **BOOK {LIVE (band 0.03 @ G 0.75, as
  traded), PICK (band 0.10 @ 1.00, the 2026-09-19 rule-8 pick), PARK (no gate @ 0.65, idea 1695's
  one-rung 4b passer), EW100, EW050}**, on U56 / B136 / SMALL = **275 re-scorings**, every one in
  `grid.csv`. Deletion convention, stated once and never varied: **the book is never re-run** — it
  is run once on the full tape and the calendar year is removed from the SCORED RETURN STREAM,
  which isolates "is this verdict carried by one year?" from "would the signal have differed?".
  SPY's bars and the live book's 4a bar are re-scored under the SAME deletion, so no cell compares
  two different tapes. Gates 19 of 19, including an exact reproduction of today's committed U56
  LIVE / PICK / PARK cells (8.62%/1.2011/-12.05%, 11.72%/1.1726/-16.30%, 11.42%/1.1188/-19.75%),
  a partition assert at every cell, and a checked (not assumed) IS/OOS attribution: 0 of 260
  deletions straddle the 2016/2017 boundary and IS-side deletions leave the OOS number bit-identical.

  **(1) THE LITERAL ANSWER IS NO.** **12 of 15** (panel, book) drifts (OOS Sharpe minus IS Sharpe)
  reverse sign under at least one single-year deletion, with a mean span of **0.5477** of Sharpe
  over the 19 deletions. U56's no-gate books reverse at 9 or 10 of 19 years; B136's LIVE book at 10.

  **(2) AND THAT IS A FACT ABOUT THE STATISTIC, NOT ABOUT ANY YEAR.** Deleting a RANDOM contiguous
  252-day block (500 draws, seed 20260920) moves the same drift with SD **0.1191** of Sharpe.
  Against that SD the UNDELETED drift reaches |t| > 2 at only **4 of 15** pairs (median |t| 0.57,
  max 2.75), and only **21 of 260** single-year deletions exceed 2 block-SDs — **8.1% against a
  nominal 5%**, i.e. barely above chance. The years that do reach it are **2013, 2022 and 2011** —
  not the 2020 idea 536 headlined.

  **(3) THE CONSTRUCTIVE HALF: REVERSAL IS PREDICTED EXACTLY BY RESOLUTION.** Of the 11 pairs whose
  drift does NOT clear 2 block-SDs, **11 of 11 reverse** (mean 6.00 reversals of 19 deletions). Of
  the 4 that do clear it — all SMALL, the genuine IS->OOS collapse at t -2.40 to -2.75 — **1 of 4**
  reverses (mean 0.25). A statistic that does not differ from zero at its own deletion resolution
  has no sign to reverse. **Proposed reporting rule (NOT adopted here; PROTOCOL.md is unmodified):
  publish |drift| / block-deletion SD beside every IS-vs-OOS drift claim, and stop quoting the sign
  below |t| = 2.**

  **(4) THE VERDICTS ARE ACQUITTED — DO NOT CONFLATE THE TWO.** Only **2 of 260** single-year
  deletions move a 4b FULL verdict (0.8%, against the random-block null's own 1.0%), 6 move a 4b
  OOS verdict, and **0 of 260** move a 4a verdict. Both 4b movers are the deletion of **2020**
  acting on idea 1695's PARK book — U56 pass -> fail, B136 fail -> pass — which is precisely the
  one-rung knife edge this morning's PARK memo flagged. Everything else holds: the live book fails
  4b on the CAGR floor at every deletion on U56 and B136, and SMALL fails at 5 of 5 books always.

  **(5) RULE 8 IS WHERE THE FRAGILITY ACTUALLY LIVES.** Re-fitting the chooser on a year-deleted IS
  window and reading 2017-2026 once per deletion: the PICK changes at **8 of 12** chooser x panel
  pairs (21 of 88 deletions) and the OOS 4b verdict changes at **5 of 12**. Over all 100 picks the
  mean OOS Sharpe is 0.9838, 44 of 100 clear 4b OOS and **0 of 100 clear 4a**. On U56, C_MEMO's
  undeleted pick is the PARK book (OOS 11.83% / 1.1269 / -19.75%) and two IS-year deletions move it
  to LIVE; C_CAGR's pick moves between PICK and PARK at 4 of 8 years.

  **WHAT THE RECORD SHOULD DO.** Retire the IS-vs-OOS drift as a quotable stability statistic — at
  this sample length it is unresolvable at 11 of 15 of the places the record quotes it, and its
  sign is a coin toss there. Keep quoting the 4a/4b verdicts, which survive a one-year deletion at
  258 of 260 and 260 of 260 respectively. And read any rule-8 pick knowing that one year of IS tape
  moves it two-thirds of the time: the procedure that would promote a book to RULES is less stable
  than the test it is feeding. No RULES change is proposed and none of RULES.md, PROTOCOL.md,
  scan.py, bot.py or baseline.py was modified.

## 2026-09-20 — idea 1695 (lane cloud): IS THE 4b CAGR FLOOR THE ONLY LEG THAT EVER BINDS ON A FULL GROSS LADDER? **ANSWERED — KILL OF THE 'SINGLE-LEG' PREMISE, AND SOMETHING STRONGER IN ITS PLACE: 4b IS NOT A FOUR-LEG TEST AT ALL. DELETING THE H1 AND H2 SHARPE LEGS MOVES 0 OF 900 CELL-WINDOW VERDICTS, AND 4b RESTATED AS {DD, CAGR} ALONE REPRODUCES ALL 900 EXACTLY. NO RULES CHANGE; ONE PARK MEMO.**

  **THE DEFECT THIS CLOSES.** Idea 1454 found the live book fails 4b on the CAGR floor alone; the
  2026-09-19 CHANGELOG found all 11 of 180 FULL-and-OOS passes sitting at G = 1.00; idea 1699
  (pushed this morning) found an always-invested ladder squeezed between a CAGR floor at G <= 0.50
  and a DD cap at G >= 0.75 and said in terms that the leg census "belongs beside open idea 1695".
  Nobody had resolved all four legs at every rung of a FULL gross ladder.

  **CONSTRUCTION.** Two dials and no more: **G 0.05..1.00 step 0.05 (20 rungs)** x **FORM
  {NOGATE, BAND003 (live), BAND010 (the 2026-09-19 rule-8 pick)}**. Published, not tuned: PANEL
  {U56, B136, SMALL} x WINDOW {FULL, H1, H2, IS, OOS}. 180 books, 900 cell-windows, every one in
  `grid.csv`. Weekly, t+1, 10 bps, no leverage (max realised gross 1.0000). Gates 19 of 19,
  including a bit-for-bit replay of `baseline.rules_v2_weights` through `engine.backtest`
  (max|d| 1.7e-17 over the scored window) and an EXACT cross-run reproduction of idea 1703's
  committed U56 (c=0.10, G=1.00) cell at 11.72% / 1.1726 / -16.30%.

  **(1) THE TWO SHARPE LEGS NEVER BIND.** 50 of 900 cell-windows clear 4b. 606 fail exactly one
  leg, and the binder is **CAGR 514 (84.8%), DD 92 (15.2%), H1 0, H2 0**. The leg-deletion
  counterfactual is the same fact stated as a test-design claim: deleting H1 moves **0** of 900
  verdicts, deleting H2 moves **0**, deleting DD moves 92, deleting CAGR moves 514. Keeping only
  {DD, CAGR} reproduces **all 900** verdicts with zero disagreement. On this grid the H1 and H2
  legs of PROTOCOL 4b are decorative.

  **(2) AND THE REASON IS ARITHMETIC, NOT EMPIRICAL.** Over a 20x range of target gross the window
  Sharpe moves by at most **0.0169** (mean 0.0031) while MaxDD moves **41.7 pp** and CAGR **19.2
  pp**. Scaling a book cannot move its Sharpe, so a Sharpe leg cannot adjudicate gross: at every
  one of 45 (panel, form, window) triples the H1 and H2 pass-sets are ALL-or-NOTHING. The CAGR leg
  passes on an UPPER set of G at 31 of 31 non-trivial cases and never a lower one; the DD leg on a
  LOWER set at 17 of 17 and never an upper one; 0 of 180 pass-sets are non-contiguous.
  **Operationally, 4b = (a G-invariant Sharpe screen) x (G in [g_CAGR, g_DD]).** Mean feasible
  width **1.11 of 20 rungs**; **22 of 45** triples are EMPTY.

  **(3) 'EVERY PASS AT G = 1.00' IS A BAND-BOOK ARTEFACT.** The FORM decides which end of the
  interval binds. NOGATE feasible windows sit at G 0.55-0.75; BAND forms at G 0.85-1.00 — because
  the band's realised gross is 0.53 of a 0.75 target, so a band book must ask for more gross to
  clear the same CAGR floor, and its de-gross keeps the DD leg passing at every rung (DD is 'ALL'
  at every BAND cell on U56 and B136). The record's edge-of-grid gross claim is a statement about
  the band's de-gross, not about the gross ladder.

  **(4) IDEA 1699'S 'NO RUNG IN BETWEEN' WAS A GRID-RESOLUTION ARTEFACT.** At 0.05 resolution the
  always-invested U56 ladder does have a rung in between: **G = 0.65 clears 4b in ALL FIVE
  windows** — no moving average, no band, no ranking, FULL 11.42% / 1.1188 / -19.75%, OOS
  11.83% / 1.1269 / -19.75%, turnover 0.73x/yr. G=0.60 fails the CAGR floor and G=0.70 fails the
  DD cap, so the window is **one rung wide**, it is **U56-only** (B136 and SMALL no-gate windows
  are empty), and U56 is the panel idea 1703 showed is carried by its 20 survivorship-selected
  mega-caps. **PARK, not KEEP** — memo at `research/backtests/2026-09-20_nogate-G065-U56_PARK_MEMO.md`
  with the exact RULES wording it would take. The squeeze is real; its emptiness was not.

  **(5) RULE 8 (picks fit on warm-up..2016-12-31, 2017-2026 read EXACTLY ONCE).** Four choosers x
  three panels: **3 of 12 picks clear 4b OOS, 0 of 12 clear 4a**, mean OOS Sharpe 0.9465; 5 of 12
  land on G = 1.00 and 5 of 12 on NOGATE. On U56, C_MEMO reaches the G=0.65 no-gate cell from the
  IS window alone and it holds OOS. SMALL fails every leg at every chooser.

  **WHAT THE RECORD SHOULD DO.** Stop quoting 4b as four facts. It is a Sharpe screen that does not
  depend on gross, times an interval on gross whose endpoints are the CAGR floor below and the DD
  cap above — and on this grid the Sharpe screen has never once been the binding constraint. A
  Sunday review may wish to restate PROTOCOL rule 4b in those terms (this run did NOT modify
  PROTOCOL.md, RULES.md, scan.py, bot.py or baseline.py). Two consequences for reading the record:
  any "4b pass" is, to the resolution of this grid, a claim about realised exposure; and any 4b
  verdict quoted without its feasible-width is quoting a number that is empty at 22 of 45 triples
  and one rung wide at the median of the rest.

## 2026-09-20 — idea 1699 (lane C): DOES THE BAND BOOK NEED THE BAND AT ALL ONCE GROSS IS FREE? **ANSWERED — THE BAND IS FREE ON RETURN (28 OF 60 MATCHED PAIRS, MEAN dSHARPE -0.0009, 0 OF 12 BOOTSTRAP CONTRASTS AT |t| > 2), LOAD-BEARING ON THE 4b VERDICT (AN ALWAYS-INVESTED LADDER PASSES AT 0 OF 12 RUNGS), AND ITS ONE REAL EDGE — DEPTH — IS TWO-THIRDS DE-GROSS WITH THE RESIDUAL INSIDE ITS OWN NOISE. KILL OF THE PREMISE; NO NEW BOOK, NO RULES CHANGE.**

  **THE DEFECT THIS CLOSES.** The 2026-09-19 rule-8 pick wanders across c = 0.00-0.10 from
  chooser to chooser while G pins to 1.00 at every passing cell, and idea 1703 re-read the same
  thing today (all 5 U56 4b passes at G = 1.00). That pattern says the band rung is free and the
  gross rung is everything. Every prior run priced the no-gate twin as an OUTSIDE control beside
  the grid; none had put it INSIDE, as a cell a chooser can legally pick and a 4b verdict can
  legally land on.

  **CONSTRUCTION.** Two dials and no more: **c {NOGATE, 0.00, 0.03, 0.05, 0.10, 0.15}** x
  **G {0.25, 0.50, 0.75, 1.00}**, where NOGATE removes the 200d band entirely (always invested,
  equal weight over the priced names at the same target gross). Published, not tuned: PANEL
  {U56, B136, SMALL} x WINDOW {FULL, H1, H2, IS, OOS}. 72 books, every cell in `grid.csv`.
  Weekly, t+1, 10 bps. TWO matchings, both reported: **TARGET** gross (the idea's wording — the
  investor who has fixed G and asks whether to run the gate) and **REALISED** gross (this
  record's nine-run convention — the twin's target G' solved by bisection so its realised mean
  gross equals the band cell's, converged to 9.6e-06). Gates 11 of 11, including a bit-for-bit
  replay of `baseline.rules_v2_weights` through `engine.backtest` (max|d| 1.7e-17) and a
  CROSS-RUN reproduction of idea 1703's committed U56 (c=0.10, G=1.00) cell at max|d| 4.7e-05.

  **(1) ON RETURN THE BAND IS FREE, AND THE MATCHING DOES NOT MATTER.** Over 60 matched pairs the
  band beats its own no-gate twin on FULL Sharpe at **28 of 60** (mean **-0.0009**, median
  -0.0018), OOS Sharpe 32 of 60 (+0.0180), and on FULL CAGR at **0 of 60** (mean -4.46%/yr).
  Matching on REALISED gross instead reproduces it to four decimals (28 of 60, mean -0.0009).
  Per panel the sign is not even stable: U56 +0.0419, B136 **-0.0264**, SMALL -0.0182. The
  paired circular block bootstrap (21-day blocks, 2,000 draws, seed 20260920) of dSharpe at the
  two headline cells on three panels under both matchings reaches |t| > 2 at **0 of 12** — max
  |t| **0.68**, min p **0.497**. The live cell's own +0.0821 carries SE 0.1209.

  **(2) DEPTH IS THE ONE LEG IT WINS, AND TWO-THIRDS OF IT IS DE-GROSS.** Target-matched, the
  band is shallower at **60 of 60** pairs, mean **+11.80 pp**, and there the bootstrap is
  emphatic: 6 of 6 headline cells at |t| >= 2.69 (p <= 0.011). Match the twin's REALISED exposure
  and the edge falls to **+4.11 pp** (U56 +3.03, B136 +4.14, SMALL +5.15) and **0 of 6 clear
  |t| > 2** — max +1.92 (B136 live, p 0.049), U56 live +4.34 pp at t +1.52, p 0.112. That is the
  same order as idea 1511's committed paired dMaxDD SE of 2.93 pp. So the band's measurable
  contribution is that it holds less; the part that is timing is unresolvable at this sample.

  **(3) AND YET REMOVING IT DELETES EVERY PASS — BECAUSE 4b CANNOT BE CLEARED BY A CONSTANT-GROSS
  BOOK.** No-gate cells clear 4b FULL-and-OOS at **0 of 12**; band cells at 7 of 60. The leg
  census says exactly why: the always-invested ladder is **squeezed** — on U56 and B136 it fails
  the CAGR floor at G <= 0.50 (U56 G=0.50: 8.76% against 10.59%) and the DD cap at G >= 0.75
  (U56 G=0.75: -22.53% against -20.23%), **with no rung in between**, while its Sharpe is flat
  across the whole gross ladder (1.1174-1.1195 on U56) because scaling a constant book cannot
  move Sharpe. SMALL additionally fails H2 at 4 of 4. The band escapes the squeeze arithmetically,
  not cleverly: it holds ~0.69 realised gross and draws down like a ~0.50 book. **The operational
  reading is that 4b, as written, is passable only by a book whose REALISED GROSS MOVES** — which
  is a statement about the test, not about trend following, and it belongs beside open idea 1695.

  **(4) RULE 8 (picks fit on warm-up..2016-12-31, 2017-2026 read EXACTLY ONCE).** Four choosers
  (C_SHARPE / C_MEMO / C_CAGR / C_ANCHOR) x three ARENAS: FULL 24-cell grid, BAND-only 20 cells,
  NOGATE-only 4. Mean OOS Sharpe: **BAND 0.9613 > FULL 0.9499 > NOGATE 0.9372**. So handing the
  chooser the no-gate rung does not help — it **hurts**: on U56, C_MEMO and C_CAGR both defect to
  NOGATE G=0.75 and give up the 4b pass (OOS 1.1268 / -22.53% against the band pick's 1.1940 /
  -16.30%). The FULL arena lands on NOGATE at 3 of 12 picks and on G = 1.00 at 6 of 12 — the
  edge-of-grid gross claim again. **4a is 0 of 72 across the whole run.**

  **WHAT THE RECORD SHOULD DO.** Stop quoting c as if it earned Sharpe: it does not, on any panel,
  under either matching, at any resolvable significance. Quote it as what the numbers support — a
  STATE-DEPENDENT DE-GROSS whose entire measurable value is that realised exposure falls in bad
  tape, ~0.69 of target on U56. And read every 4b pass in this repository knowing that the test
  cannot be cleared by any constant-gross book at any rung: the pass is a statement about moving
  gross first and about names second. **No RULES change proposed** (4a 0 of 72; the 4b passers are
  the already-committed band family that idea 1703 showed this morning to be survivorship-
  conditional). Caveats: current-constituent survivorship on all three panels (rule 9), so every
  absolute level is an UPPER BOUND — this run reads CONTRASTS on a common tape, which is what
  survives that; SMALL is 667 columns after the idea-1074 max_1d_move >= 1.0 drop; the SPY column
  enters each panel's book as one name exactly as `baseline.rules_v2_weights` does.

## 2026-09-19 — idea 772 (lane cloud): IS THE SMALL 4a BAR CARRIED ENTIRELY BY ITS OOS SECOND HALF? **ANSWERED — THE COLLAPSE IS REAL IN MAGNITUDE (OOS HALVES 0.9496 / 0.1292) AND UNRESOLVABLE IN NOISE (SE 0.6375, t +1.29, p 0.195). THE BAR'S OWN CALENDAR-YEAR SPREAD IS 4.73 OF SHARPE. AND THERE IS NOTHING LEFT TO RE-SCORE: 0 OF 17 PRE-REGISTERED DEVICES CLEAR 4a ON SMALL UNDER THE COMMITTED READING, FULL OR OOS. THE LENIENT 'MIN' BAR IS VACUOUS — THE BAR PASSES ITS OWN TEST. KILL (no book); A PROTOCOL NOTE IS PROPOSED.**

  **THE DEFECT THIS CLOSES.** Idea 767 read the live book on the small panel at OOS Sharpe
  0.5665 with OOS halves 0.9166 / 0.1704. Path 4a asks a device to beat THAT book in both
  halves, so a comparand that collapses inside one sub-window would make every SMALL 4a
  verdict a verdict about a degenerate object. No run had asked whether the collapse is
  resolvable, or what survives a split-aware bar.

  **CONSTRUCTION.** Two dials: **SPLIT {H2, T3, Y}** x **BAR {POOLED, MIN, ALL}** — POOLED is
  the committed practice (both halves of the window), MIN the lenient reading (device pooled
  Sharpe > the bar's WORST block), ALL the strict one (device beats the bar in EVERY block);
  the MaxDD leg is unchanged in all three. Published, not tuned: **PANEL {SMALL, U56, B136} x
  WINDOW {FULL, IS, OOS} x 17 PRE-REGISTERED DEVICES** rebuilt from `baseline.py` and tuned by
  no one here (BAND {0.00, 0.03, 0.08} x G {0.75, 1.00}; MAXVOL {0.60, 0.80} x G; TOP-N {10,
  20, 40} x G, the 2026-09-04 KEEP-4b construction; RULES v1). Weekly, t+1, 10 bps. Gate: the
  local replay equals `engine.backtest` at **max|d| 1.0e-17 (SMALL), 6.9e-18 (U56, B136)**.
  Bar reproduction: **OOS 0.5458, halves 0.9496 / 0.1292** against 767's committed
  0.5665 / 0.9166 / 0.1704 — same sign and shape, the gap being the pool rebuild (idea 1074:
  `SMALL439` now denotes a 665-name pool after dropping the 54 names with max_1d_move >= 1.0).

  **(1) THE COLLAPSE IS INSIDE ITS OWN NOISE.** Circular block bootstrap of the bar's OOS
  half-Sharpe difference (21-day blocks, 2,000 draws, seed 20260919): observed **+0.8204**,
  **SE 0.6375, t +1.29, 95% CI [-1.2954, +1.2312], p 0.195**. The same statistic reads
  **+0.3266 (p 0.604) on U56** and **+0.4127 (p 0.517) on B136**. A half-Sharpe gap of 0.8 is
  what a stationary stream of this length produces routinely; "carried entirely by its second
  half" is not a property the record can measure at this sample size.

  **(2) BUT THE BAR IS NOT A STABLE COMPARAND ON ANY PANEL.** Bar Sharpe by calendar-year block:
  **SMALL spread 4.7273 (-1.5374 to +3.1899), U56 3.8453, B136 4.7940**; by thirds of OOS,
  SMALL **-0.3181 / 1.1384 / 0.5281 (spread 1.4565)**. The object a 4a verdict is measured
  against moves year to year by more than any device margin the record has ever published.

  **(3) THERE IS NOTHING LEFT TO RE-SCORE ON SMALL.** Under the COMMITTED (POOLED) reading the
  device corpus clears 4a at **0 of 17 FULL, 1 of 17 IS, 0 of 17 OOS** on SMALL, and **0 of 17
  at every window on U56 and B136**. Under the strict block-dominance readings (ALL x H2/T3/Y)
  it is **0 of 17 everywhere** except the same lone SMALL IS cell. The SMALL 4a line is empty on
  the rebuilt pool whichever bar is used, so no committed SMALL 4a pass survives — and none
  fails — for want of any pass at all. 4b OOS for reference: **SMALL 0 of 17, U56 8, B136 3**.

  **(4) THE LENIENT BAR IS VACUOUS.** Under BAR = MIN the passers are 1-2 of 17 at every
  panel-window and they include **the bar itself** (`BAND0.03_G0.75` on SMALL and B136,
  BAND0.00/0.03 on U56): a comparand that clears its own test cannot adjudicate anything.
  MIN should never be written into a bar rule.

  **(5) RULE 8.** Devices chosen on IS only, 2017-2026 read once. SMALL: both legal choosers
  pick **RULES v1** — OOS **7.82% / 0.7073 / -31.50%** against the bar's 3.64% / 0.5458 /
  -14.16% and SPY's 15.26% / 0.8737 / -33.72%. It beats the bar's POOLED OOS Sharpe and still
  **fails 4a in both halves and in every block, and fails 4b on the drawdown cap (-31.50% vs
  the -20.23% allowance)**. U56 picks BAND0.08_G1.00 / BAND0.03_G1.00 and B136 BAND0.08_G1.00
  (4b True, **4a False**). The third chooser, "best IS device that clears 4a under ALL/Y", has
  **no legal pick on any panel**.

  **WHAT THE RECORD SHOULD DO.** Quote the bar's BLOCK PROFILE (year spread 3.85-4.79 of
  Sharpe) beside every 4a verdict, never a MIN-style bar, and treat a sub-window Sharpe gap
  below ~1.3 (the 95% band of this bootstrap) as unreadable. **No RULES change proposed.**
  Caveats: current-constituent survivorship on all three panels; SMALL is 665 names after the
  max_1d_move >= 1.0 drop; the SPY column enters the panel books as one name exactly as
  `baseline.rules_v2_weights` does.

## 2026-09-19 — idea 1686 (lane cloud): DOES THE KEEP-4b BOOK SURVIVE A PER-NAME AND PER-GROUP CONCENTRATION CAP AT MATCHED REALISED GROSS? **ANSWERED — THE COMMITTED BOOK IS ALREADY CAP-COMPLIANT (A PER-NAME CAP BINDS AT 0 OF 72 CELLS), A 45% GROUP CAP IS FREE, A 30% GROUP CAP COSTS 0.009 OF SHARPE AND A 20% GROUP CAP COSTS THE 4b PASS. WHERE CAPS DO BIND THEY BUY NOTHING AT MATCHED GROSS (39 OF 77 ON SHARPE) AND THEIR ONLY POSITIVE DIRECTION IS THE DE-GROSS RECIPE THE RECORD ALREADY SHIPS. KILL AS A DEVICE; NO RULES CHANGE.**

  **THE DEFECT THIS CLOSES.** Real capital is held under a mandate: x% per name, y% per group.
  No run had ever asked whether the standing 4b band book can be held under one, and the
  record's nine-run lesson (every device is beaten at matched exposure by a plain de-gross)
  says a cap must be priced against a REALISED-GROSS-MATCHED twin, not against the uncapped book.

  **CONSTRUCTION.** Two dials: **c_N {0.02, 0.04, 0.06, 0.10, 0.20, inf} x c_G {0.20, 0.30,
  0.45, inf}** (fractions of NAV; groups are `research/universe.json`'s four, so c_G is a U56
  object — B136 and SMALL carry no committed groups). Published, not tuned: **BOOK {DEGROSS =
  the committed recipe gross/N_priced with gated-out weight to CASH, INBAND = gross/N_inband,
  the full-exposure book a cap is actually for} x PANEL {U56, B136, SMALL} x GROSS {0.75, 1.00}**.
  Spill convention fixed and stated: capped weight re-spreads to names with BOTH name and group
  headroom, the remainder to cash. **144 cells, every one published** (`.grid.csv`), each against
  its OWN twin: the same uncapped book scaled to the capped book's realised mean gross. Weekly,
  t+1, 10 bps. Gates: the local replay equals `engine.backtest` at **max|d| 6.9e-18** (U56, B136)
  and **1.0e-17** (SMALL); and **INBAND capped at c_N = gross/N reproduces
  `baseline.rules_v2_weights` at max|dw| 0.000e+00** on every fully-priced rebalance day of all
  three panels — the tight limit of the cap ladder IS the shipped book.

  **(1) A PER-NAME CAP CANNOT BIND ON THE COMMITTED BOOK — 0 OF 72 CELLS.** The recipe divides
  by names PRICED, not names in band, so the largest position it can ever hold is gross/N:
  **1.79% of NAV on U56 at G = 1.00, 0.74% on B136, 0.15% on SMALL.** Any mandate stating a
  per-name limit of 2% or looser is satisfied by construction, at zero cost, at every rung.

  **(2) THE GROUP CAP IS THE ONLY BINDING ONE, AND IT HAS A PRICE.** U56, G = 1.00 (the standing
  4b cell): **c_G = 0.45 binds on 0% of rebalance days** (the largest group, MEGACAP 20 of 56,
  reaches 35.7%) and is free — 11.53% / 1.2008 / -15.91% unchanged. **c_G = 0.30 binds on 33.2%**
  of days and costs **-0.0091 Sharpe FULL and -0.0103 OOS** against its matched-gross twin
  (11.37% / 1.1918 / -15.85%; OOS 12.46% / 1.2656 / -15.85%) — **4b survives**. **c_G = 0.20
  binds on 78.3% and breaks the 4b pass on the CAGR floor**: FULL 9.82% against a 10.58% floor,
  OOS 10.65% against 10.68% — three basis points — for **-0.0588 / -0.0706** of Sharpe.

  **(3) AT MATCHED REALISED GROSS THE CAP IS A COIN FLIP ON SHARPE AND SUB-SE ON DRAWDOWN.**
  Over the 77 cells whose cap actually binds: **39 of 77 beat their own twin on FULL Sharpe**
  (mean **-0.0023**, median +0.0002) and **33 of 77 on OOS Sharpe** (mean **-0.0040**). The one
  systematic effect is depth — **61 of 77 shallower, mean +0.88 pp** — which is **0.30 of the
  record's own 2.93 pp paired block-bootstrap DD SE** (idea 1511) and therefore unresolvable.
  **4a: 0 of 144.** 4b FULL 59, OOS 58, FULL-and-OOS 53 — every passer is a book the record
  already owns.

  **(4) THE CAP'S ONLY POSITIVE DIRECTION IS THE RECIPE ALREADY SHIPPED.** On the construction
  where caps bite (INBAND, U56, G = 0.75, c_G = inf) the twin gain is monotone in tightness and
  argmax sits at the grid EDGE: **+0.0734 (c_N 0.02) -> +0.0318 -> +0.0076 -> -0.0063 -> 0.0000**.
  Tightening further does not open a new book: by gate (2) the limit c_N -> gross/N IS
  `rules_v2_weights`. The gain is the exposure channel — constant per-name weight with a varying
  gross — not a concentration channel.

  **(5) RULE 8 — THE IS-FITTED CAP RUNS TO THE EDGE, AGAIN.** 28 picks (3 legal IS-only choosers
  x 12 (panel, book, gross) cells; 4 cells have no IS 4b pass), 2017-2026 read once. **24 of 28
  land on the tightest rung offered, 0 interior, 0 on the uncapped corner**; mean OOS dSharpe vs
  uncapped **+0.0103**; **9 of 28 clear 4b OOS, 0 of 28 clear 4a**. Same end-seeking already
  found on N (1639), gross (1590), cadence (1586) and phase (1694).

  **WHAT THE RECORD SHOULD DO.** Quote the mandate the book can be held under, not a cap study:
  **per name >= 2% of NAV is free, per group >= 45% is free, 30% costs ~0.01 of Sharpe and keeps
  4b, 20% costs the 4b pass.** Do NOT add a cap as a device. **No RULES change proposed.**
  Caveats: current-constituent survivorship on all three panels; SMALL is 665 names after
  dropping the 54 with `max_1d_move >= 1.0`; the SPY column enters the panel books as one name
  exactly as `baseline.rules_v2_weights` does.

## 2026-09-19 — idea 1690 (lane C): DOES THE 4b PASS SURVIVE DELETING ITS BEST CALENDAR YEAR OR ITS BEST k DAYS? **ANSWERED / KILL (capital) — THE PASS IS A ONE-DAY RESULT, AND THE DAY IS SPY's, NOT THE BOOK's. EVERY FLIP ON EVERY UNIT IS THE DD LEG. THE RETURN SIDE IS INDESTRUCTIBLE. NO NEW BOOK, NO RULES CHANGE.**

  **THE DEFECT THIS CLOSES.** Idea 1590 found the standing 2026-09-04 candidate cost-robust to
  120 bps yet dead to ONE day of execution LATENCY, so its 4b margins are thin in ways the cost
  axis cannot see. Idea 1511 measured its entire 4b drawdown margin at **1.10 pp against a paired
  bootstrap SE of 2.93 pp**. Nobody had asked how much TAPE it takes to spend that margin.

  **CONSTRUCTION.** The book is NOT rebuilt — positions are history. What is deleted is the
  SCORING WINDOW: a set of days is removed from the daily return stream of the BOOK, of SPY and of
  LIVE RULES v2 **identically**, so the 4b bar moves with the tape. Two dials: **UNIT {YEAR,
  DAY_BOOK, DAY_SPY, DAY_ADV} x k** (0..6 / 0..20 / 0..20 / 0..10). YEAR and DAY_ADV are
  ADVERSARIAL GREEDY on a scale-free objective (margin / |anchor margin|), so they answer the
  idea literally. Published, not dials: PANEL {U56, B136, SMALL665}, CONVENTION {SPLICE+DD_SEG,
  ZERO}, BAR {MOVES, FROZEN}, arena {FULL, IS, OOS}. **979 grid points, every one published.**
  Conventions: 1254's DD_SEG is right for a YEAR (one long cut) and WRONG for scattered days (the
  book's best days sit inside its deepest drawdowns, so a splice cuts the drawdown path exactly
  where it flatters), so DAY_* is headlined under ZERO — the day's return set to 0 in all three
  streams, calendar and drawdown path intact. Both are computed at every cell.

  **(1) THE SMALLEST DELETION THAT FLIPS THE VERDICT IS ONE TRADING DAY, AND IT IS NOT THE BOOK's.**
  Zeroing **2020-03-16** — SPY's worst session of the sample, **-10.94%**, on which the book lost
  only 6.66% — moves **SPY's MaxDD -33.72% -> -26.67%**, tightening the 60% cap from **-20.23% to
  -16.00%**, while **the book's own MaxDD moves -19.13% -> -19.10%**. DD margin **+0.0110 ->
  -0.0310**. One scale up, deleting the calendar year **2020** alone takes the cap to -14.70%;
  exhaustively, **17 of 18 single-year deletions KEEP the pass and only 2020 kills it**. This is
  idea 1254's OOS-arena finding (the drawdown side is carried by 2020, and not because 2020 was
  good for the book but because it was bad for SPY) confirmed on the FULL arena and localised to a
  **single session**.

  **(2) THE RETURN SIDE IS INDESTRUCTIBLE — AND THE BEST-DAY CUT MAKES IT BETTER.** Deleting the
  book's **20 best days** walks CAGR 15.80% -> **11.42%** and Sharpe 1.1537 -> **0.8994** and flips
  **no return leg**: H1 +0.2494 -> +0.2406, H2 +0.2952 -> **+0.3642**, OOS +0.3118 -> **+0.3792**,
  CAGR margin +0.0522 -> +0.0505. H2 and OOS WIDEN, because the same deletion costs SPY more than
  it costs the book. The cut cannot discriminate: **13 of the book's top-20 days are also SPY's
  top-20** (10 of 20 on the worst side) and both share one best session (2025-04-09, book +7.55% /
  SPY +10.50%). The ranked cuts flip only at **k = 9 (DAY_BOOK)** and **k = 7 (DAY_SPY)**, always
  on DD. **Of 979 grid points, every U56 4b failure names DD and 0 pass 4a.**

  **(3) THE FRAGILITY IS IN THE BAR, NOT THE BOOK — PUBLISHED IN BOTH DIRECTIONS.** With SPY's
  k=0 bar held FROZEN, DAY_SPY/SPLICE **never flips in 20** and DAY_BOOK/SPLICE flips only at 18
  (H2); but DAY_BOOK/ZERO flips at **3 instead of 9**, because a frozen cap no longer loosens as
  SPY's own drawdown deepens. Both directions say the same thing: **a 4b DD verdict is a statement
  about the benchmark's worst week as much as about the book.**

  **(4) THE OTHER TWO PANELS HAVE NO PASS TO LOSE.** B136 fails 4b at k=0 on DD alone (MaxDD
  **-20.74%** against a **-20.23%** cap, margin -0.0051) with every return leg positive;
  SMALL665 fails all five legs. Marked `NO_PASS_AT_K0`, never reported as fragility.

  **(5) RULE 8 — THE FRAGILITY MEASURE IS UNADJUDICABLE IN SAMPLE.** The book **fails 4b at k = 0
  in the 2009-2016 IS window on all three panels, on the DD leg** (U56 margin **-0.0072**, B136
  -0.0140), because that window holds no deep SPY drawdown (SPY IS MaxDD -22.06% -> cap -13.24%
  against a book at -13.95%) — the defect `2026-09-04_is-window-has-no-crash_C` already named. So
  every IS flip-depth is 0, the IS-only chooser is a **pure tie**, and the IS/OOS flip-depth rank
  correlation over the 12 (panel, unit) pairs is **undefined (nan)**. It degenerates to the
  do-nothing anchor U56, whose OOS flip depths are 1 / 1 / 6 / 5 against a 3-panel mean of
  0.33 / 0.33 / 2.00 / 1.67 and a worst panel (B136) of 0. OOS triples read once (2017-2026):
  BOOK **17.32% / 1.1857 / -19.13%**, LIVE v2 9.46% / 1.2769 / -12.05%, SPY 15.26% / 0.8738 /
  -33.72%.

  **GATES 4 of 5, AND THE FAILURE IS PUBLISHED RATHER THAN PATCHED.** G1b: on 1254's own tape
  (ending **2026-09-16**, 4,446 days) this book replays the committed U56 triple **0.1571 /
  1.1480 / -0.1913 exactly**. G4 is a cross-run gate reproducing 1254's **9-of-10** OOS-year
  count. G1, the same replay on THIS run's window, FAILS at 5e-3 (0.1580 / 1.1537 / -0.1913)
  for one reason: **the committed cache has grown by two trading sessions**, and SPY (0.8844 vs
  0.8815) and LIVE v2 (1.2011 vs 1.1982) drift the same +0.003 in the same direction. The
  tolerance was not loosened. **Any committed Sharpe quoted to 3 decimals is a statement about a
  tape vintage**, which is idea 1350's finding arriving by a second route.

  **WHAT THE RECORD SHOULD DO.** Quote a 4b DD verdict **with its deletion depth** — "DD passes,
  flip depth 1" is a different claim from "DD passes" — and quote the return legs separately from
  the DD leg, since on this book they are not remotely the same kind of evidence. Do NOT retune
  the 60% cap. **No RULES change proposed; the 2026-09-04 candidate is not promoted.**

## 2026-09-19 — idea 1694 (lane cloud): IS THE KEEP-4b PASS A REBALANCE-CALENDAR-PHASE ARTEFACT? **ANSWERED — THE PHASE IS THE LARGEST UNPRICED DIAL THE RECORD OWNS. THE STANDING U56 WEEKLY PASS SURVIVES ALL 5 WEEKDAYS; B136's SURVIVES ONLY 2 OF 5 AND NEITHER COMMITTED ANCHOR. 4a 0 OF 66. NO RULES CHANGE; A PROTOCOL NOTE IS PROPOSED.**

  **THE DEFECT THIS CLOSES.** Every book in this record rebalances on the LAST TRADING DAY of
  the period because that is what `engine.rebalance_mask` does. Nobody chose that anchor and no
  run had priced it. Idea 1590 found ONE day of execution LATENCY kills the standing 4b pass;
  this run holds latency fixed at t+1 and moves the day you LOOK.

  **CONSTRUCTION.** Two dials: CADENCE {W, M} x PHASE (W: weekday anchor MON..FRI, FRI being
  exactly `rebalance_mask(idx,'W')`; M: k-th trading day k in {1,5,10,15,20,L}, L being exactly
  `rebalance_mask(idx,'M')`). Not dials, published at every cell: PANEL {U56, B136, SMALL} and
  GROSS {0.75, 1.00} — both gross values PRE-REGISTERED from the committed record (0.75 live,
  1.00 the only gross at which the band book clears 4b FULL-and-OOS, ideas 1498/1649), neither
  chosen by this run. **66 cells, every one published.** Gates first: the FRI and L masks equal
  `engine.rebalance_mask` exactly, and the local backtester replays `engine.backtest` at W and M
  **bit-for-bit (max |d| 0.000e+00)**.

  **(1) THE PHASE MOVES THE BOOK BY MORE THAN ANY DEVICE THE RECORD HAS EVER CERTIFIED.** Within
  one (panel, gross, cadence) group — identical book, only the anchor moves — mean Sharpe spread
  **0.0737 (max 0.1639)**, mean MaxDD spread **4.33 pp (max 10.03 pp)**, mean OOS Sharpe spread
  **0.1005**. Weekly is the calm cadence (0.0416 Sharpe / 1.69 pp), monthly the violent one
  (0.1060 / 6.97 pp). The standing 4b candidate's Sharpe edge over its matched twin is **0.0089**
  (idea 1617) and its entire 4b drawdown margin is **1.10 pp** (idea 1511, paired SE 2.93 pp).
  **M/D15 is the worst phase at 6 of 6 monthly groups** — mid-month rebalancing of a 200d-band
  book is materially worse than month-end, which no run had said.

  **(2) THE 4b VERDICT IS PHASE-DEPENDENT AT 3 OF 12 GROUPS.** U56 G=1.00 weekly **5 of 5**
  (the reassuring half, checked for the first time); U56 G=1.00 monthly **5 of 6** (D15 fails);
  **B136 G=1.00 weekly 2 of 5 (TUE, WED) and monthly 2 of 6 (D1, D5) — and it fails at BOTH
  anchors the record actually quotes.** Any B136 4b claim that does not name its phase is
  unadjudicable. Corpus: **4a 0 of 66, 4b FULL 16, 4b FULL-and-OOS 14** — every passer is the
  already-committed G = 1.00 band book, not a new one.

  **(3) THE COMMITTED ANCHOR IS NOT A NEUTRAL DRAW.** Ranked by Sharpe inside its own phase set,
  the last-trading-day anchor has **mean rank 2.00 of a mean 5.5 phases against a uniform 3.25**,
  and rank 1 or 2 in **8 of 12 groups**. Every Sharpe the record has published is quoted at a
  mildly favourable point of a dial nobody declared. Small, but free to state.

  **(4) RULE 8 — THE IS-FITTED PHASE IS ACTIVELY HARMFUL.** 18 picks, three legal IS-only
  choosers, 2017-2026 read once. **0 of 18 land back on W/FRI**; mean OOS Sharpe of the picks
  **0.9188 vs the anchor's 0.9744 (-0.0555)**; **C_SHARPE picks M/D15 at all four U56 and B136
  cells**, the worst OOS phase (U56 G=1.00 **-0.1639**). 3 of 18 clear 4b OOS, 0 of 18 clear 4a.
  The same end-seeking failure already found on N (1639), gross (1590) and cadence (1586).

  **WHAT THE RECORD SHOULD DO.** Quote the PHASE beside every committed cadence or device
  verdict; use the cross-phase spread (0.0416 weekly, 0.1060 monthly) as the noise floor a
  cadence contrast must clear; do NOT re-tune the phase. **No RULES change proposed.**

## 2026-09-19 — idea 1664 (lane cloud): IS THE 27-of-27 MIXTURE CONVEXITY A DIVERSIFICATION FACT OR A SHARPE-ALGEBRA FACT? **ANSWERED — THE SIGN IS ALGEBRA (99.9% UNDER A NULL THAT CROSSES NOTHING), THE MAGNITUDE IS A rho FACT AND NOT A PANEL FACT. THE CONVEXITY COUNT SHOULD BE RETIRED. KILL STANDS FOR THE BLEND.**

  **THE DEFECT THIS CLOSES.** Idea 1649 reported blend Sharpe above the NAV-weighted average of
  its two corner Sharpes in **27 of 27 cells (mean +0.0535)** and read it as "real
  diversification". Sharpe is not linear in NAV weights, so some of that is arithmetic that holds
  for ANY two imperfectly correlated books — including two random halves of ONE panel.

  **CONSTRUCTION.** Two dials: **w {0.25, 0.50, 0.75} x G {0.50, 0.75, 1.00}**. Published, not
  dials: PAIR {U56xSMALL, U56xB136, B136xSMALL} x SLICE {FULL, IS, OOS} = **81 cross-panel
  cells**. Null: 40 random disjoint half-splits per panel, same book, same w, same G, seed
  20260919 = **3,240 null cells**. Book everywhere: live RULES v2 band 0.03, weekly, t+1, 10 bps.
  Gate: the (U56, G=0.75) corner replays `baseline.rules_v2_weights` bit-for-bit.

  **(0) THE ALGEBRA, ASSERTED NUMERICALLY.** C decomposes EXACTLY as `C = MIX + DIV`, where
  `MIX = (S_A - S_B) * w(1-w)(sd_A - sd_B) / (w*sd_A + (1-w)*sd_B)` is vol-mismatch re-weighting
  and `DIV = (w*mu_A + (1-w)*mu_B) * (1/sd_blend - 1/sd_lin)` is variance sub-additivity, **>= 0
  for ANY rho < 1 whenever the blend's mean is positive**. Identity holds to **5.1e-16** at all
  81 + 3,240 cells. Of 1649's number, replicated here at **+0.0536**, **93.1% is DIV** and only
  6.9% is MIX.

  **(1) THE SIGN CARRIES NO INFORMATION.** Random halves of ONE panel — same names, same gate,
  same regime, no panel crossed — give **C > 0 in 99.9% of 3,240 cells and 120 of 120 draw-means
  (100.0%)**. "k of k cells" is an algebraic near-certainty and must never again be published as
  evidence of diversification.

  **(2) THE MAGNITUDE SEPARATES — ON rho.** Shape-matched null (each draw's own mean over its 27
  cells): **0 of 120 draws reach +0.0536**; within-U56 reaches 65.6% of it, within-B136 24.0%,
  within-SMALL 12.4%. But **corr(C, 1 - rho) = +0.9528** over 1,107 even-split cells, and the
  ordering is decisive: **a random split of U56 (rho 0.865) yields C +0.0352 while the CROSS-PANEL
  U56xB136 pair (rho 0.964) yields only +0.0088**. Panel-crossing is not the operative property —
  U56 and B136 share 55 of 56 names (idea 536), so they are barely two books.

  **(3) THE CAPITAL ARM CONFIRMS 1649.** 15 cells published: **4a 0 of 15, 4b FULL 1, 4b OOS 2,
  4b FULL-and-OOS 1** — and that one is **w = 1.00**, the pure U56 corner at G = 1.00, i.e. no
  blend. **Of the 9 BLEND cells: 4a 0, 4b FULL 0, 4b OOS 1.** Rule 8, 2017-2026 read once: all
  three IS-only choosers leave the corner and every one is negative-value OOS (argmax IS Sharpe
  and IS Calmar **-0.1072**; **argmax IS CONVEXITY ITSELF is worst at -0.2752**). C is not a
  selection criterion.

  **WHAT THE RECORD SHOULD DO.** Retire the convexity COUNT; quote rho beside any convexity
  magnitude and price it against a within-panel split at the same rho. **No RULES change.**

## 2026-09-19 — idea 908 (lane B): WHY IS THE k/n 4b LEG-OVERLAP EMPTY ON EVERY SMALL BLOCK? **ANSWERED — THE QUESTION'S OWN PREMISE IS WRONG (THERE IS NO ONE LEG: THE LEG IS A PROPERTY OF THE CONSTRUCTION, NOT THE PANEL), THE GAP IS A PANEL FACT AND NOT A NAME-COUNT FACT, AND THE EMPTY OVERLAP ITSELF IS A GRID ARTEFACT OF 887's TWO CONSTRUCTIONS. KILL FOR CAPITAL (the one 4b cell dies at 25 bps and is reached by 0 of 108 legal IS-only picks). NO NEW BOOK, NO RULES CHANGE.**

  **THE DOUBT THIS CLOSES.** Idea 887 found the two LEVEL legs of path 4b — `L_CAGR` (CAGR >= 0.70
  x SPY) and `L_DD` (MaxDD >= 0.60 x SPY) — overlapping in 7 of 12 blocks but **0 of 4 on SMALL**,
  where 174 of 192 cells cleared NEITHER. It never said WHICH leg SMALL fails, nor whether the
  failure belongs to SMALL-CAP NAMES or merely to HOW MANY names a panel carries (U56 holds 55
  investable, SMALL 665). This run decomposes it leg by leg against SIZE-MATCHED RANDOM DRAWS
  from all three panels.

  **CONSTRUCTION.** 887's five families (MOM / MADIST / VOLLO / VOLHI / RAND) and its k/n dial
  (k_t = max(1, round(q x n_elig,t))), on random sub-panels of size m drawn from each panel's
  investable columns (SPY is the benchmark only, never held — 887 left it investable, and a
  size-matched draw must not sometimes contain the yardstick). **Tuned parameters: exactly 2
  (m, FAMILY), the queue's own.** Reported axes, every point published: panel x q {0.05 .. 1.00}
  x construction x cost rung {10, 25} bps x 8 seed draws. Weekly, t+1, gross 0.75 frozen at 887's
  headline. **29,880 cells, all committed.** One calendar for everything: the SMALL cache starts
  2010, so every book, every baseline and SPY are scored from **2011-01-13** (15.65 y) — without
  this a "SMALL misses the CAGR floor" reading could be nothing but U56 carrying 2008-09 and
  SMALL not. All three panels' SPY rows come out identical (n = 3,943; CAGR 14.01%, Sharpe
  0.8561, MaxDD -33.72%), so the cross-panel contrast is exact. 4a is judged against **RULES v2
  re-run on the same sub-panel** (a matched-universe baseline).

  **(1) THERE IS NO "THE LEG". THE FAILING LEG IS A PROPERTY OF THE CONSTRUCTION.** On SMALL,
  RESPREAD (always at full gross) clears `L_DD` in **0 of 1,230 cells** — every size, every seed,
  every family, every q — while clearing `L_CAGR` at 0.1537. DEGROSS (gross x k/n_e) inverts it
  exactly: `L_DD` 0.4423, `L_CAGR` **11 of 1,230**. The question asked which leg the small panel
  is failing; the honest answer is that it fails whichever leg its exposure is not paying for,
  and 887's two constructions sit at opposite ends of the exposure axis (realised mean gross
  median **0.2181 under DEGROSS against 0.7500 under RESPREAD**).

  **(2) THE GAP IS A PANEL FACT, NOT A NAME-COUNT FACT (pre-registered read, m = 55).** At the
  matched size the BOTH-rate is **SMALL 0.0000 against U56 0.1667 and B136 0.1313** — H_PANEL on
  both contrasts, the pre-registered bar being 0.10. Both legs are worse, not one: `L_CAGR` 0.0917
  vs 0.4167 / 0.3917, `L_DD` 0.2500 vs 0.6667 / 0.6542. The dilution-proof LEVEL statistic says the
  same thing and says it larger: **median Calmar at m = 55 is SMALL 0.1123 against U56 0.5251 and
  B136 0.4696, a factor 4.7.** Size is real but secondary and runs the same way on every panel
  (U56's BOTH-rate falls 0.1667 -> 0.0292 -> 0.0250 as m goes 55 -> 28 -> 14).

  **(3) A METHOD DEFECT, PUBLISHED BECAUSE IT WOULD HAVE FLIPPED THIS RUN'S OWN HEADLINE.** A
  pass RATE is a fraction over a construction set, so adding constructions that rarely pass
  anywhere shrinks every rate AND every difference between rates. Read over 887's two
  constructions, P2's m = 55 gap is **0.1667 / 0.1313 -> H_PANEL**; read over the six this run
  ends up with, the SAME cells give **0.1000 / 0.0708 -> H_SIZE**. Same data, opposite verdict,
  purely from the denominator. Both readings are published side by side and the pre-registered one
  decides. **Any "matched-control" verdict in this record that is a difference of pass rates is a
  function of its own construction set; the level statistic (here median Calmar) is not.**

  **(4) THE PRE-REGISTERED MECHANISM IS REFUTED, AND ITS NECESSITY HALF IS A TAUTOLOGY.** Clearing
  both level legs implies `Calmar >= (0.70 x SPY CAGR)/(0.60 x |SPY MaxDD|) = 1.1667 x SPY Calmar`
  **by algebra**, so its recall is 1.0000 by construction (FN 0 of 29,880) and publishing that as a
  finding would be publishing a tautology — this run says so before reading the number. The
  empirical half fails: precision is **0.1381** at 10 bps, and **SMALL's max Calmar is 0.6899,
  ABOVE the 0.4849 bar**, so the panel does reach over the ceiling and still never clears both
  legs. What the Calmar-clearing SMALL cells actually are: RESPREAD books at gross 0.75 with CAGR
  13-27% and MaxDD **-27% to -54%**, or DEGROSS books at a realised mean gross of **0.0375-0.15**
  with MaxDD -1.8% to -9.3% and CAGR 1.1-5.1%. Efficient at either end, never at a scale that
  clears the floor and a depth that clears the cap at once.

  **(5) AND THAT IS BECAUSE THE RUNG THAT WOULD IS NOT IN THE GRID (post-hoc arm, declared as
  post-hoc, not back-dated).** The k/n family offers only those two exposure regimes with nothing
  between, so the book that would clear both bars was never a cell 887 could have found. Adding it
  — the same selections held at a CONSTANT gross c {0.15, 0.25, 0.375, 0.50}, 887's own gross axis
  widened downward, every rung published — puts **4 of 7,380 SMALL cells over both level legs, all
  of them at c = 0.375 or c = 0.50**. The empty overlap is a **GRID ARTEFACT of 887's two
  constructions**, not a property of the small-cap panel.

  **(6) IT IS STILL A KILL FOR CAPITAL.** Exactly **1 of 7,380** SMALL cells clears the WHOLE of 4b
  at 10 bps — the full 665-name panel, MOM, c = 0.375, q = 0.05: 10.56% / 0.8930 / **-17.30%**,
  halves 1.0204 / 0.8529, OOS 11.73% / 0.8893 / -17.30%, against a SMALL RULES v2 baseline of
  4.26% / 0.6588 / -14.16% and SPY's 14.01% / 0.8561 / -33.72%. Every binding margin is inside the
  record's own measured noise: **CAGR +0.75 pp over the floor, H2 +0.0138, OOS Sharpe +0.0156**
  (idea 1639's paired bootstrap SE on Sharpe is 0.0666; idea 1511's on the DD leg is 2.93 pp). It
  **fails 4b outright at 25 bps** (CAGR 8.88% against the 9.81% floor) and it **fails 4a** on its
  own panel's baseline, on MaxDD. **RULE 8 closes it: 0 of 108 legal IS-only picks on SMALL clear
  4b, 0 of 108 beat SPY's OOS Sharpe (mean OOS Sharpe of the picks 0.4272 against SPY's 0.8737),
  and the 4b cell is reached by 0 of the 3 choosers that could name it.** No memo, no book, no
  RULES change.

  **BOTH KEEP PATHS OVER ALL 14,940 HEADLINE CELLS.** 4b: **216** (U56 68, B136 147, **SMALL 1**),
  falling to 57 at 25 bps. 4a: **129** (SMALL 89, B136 40, **U56 0**) — the one axis where the small
  panel leads, and 4a is blind to the CAGR it spends, which is the record's standing diagnosis
  restated on a third construction.

  **GATES 7/7 PASS.** G0/G1 this run's vectorised clone replays `engine.backtest` in returns and
  turnover to **3.82e-16 / 4.44e-16**; G2 it replays the LIVE RULES v2 book to **4.15e-16**; G3 at
  q = 1.00 RESPREAD is bit-identical to DEGROSS (k = n_elig, 0.0); G4 RESPREAD's realised gross is
  exact to 8.88e-16; G5 no leverage anywhere; G6 15.65 y (rule 1 min 10). Offline, deterministic,
  331 s. **SURVIVORSHIP (rule 9):** U56 / B136 are current-constituent lists and SMALL a current
  sub-$2B screen, so every LEVEL here is an upper bound — including SMALL's, which makes the
  panel's 4.7x Calmar deficit a floor on the true gap, not a ceiling.

  Script: `research/backtests/2026-09-19_why-is-the-k-over-n-4b-overlap-empty-on-every-SMALL-block_B.py`


## 2026-09-19 — idea 1639 (lane C): IS THE KEEP-4b TOP-20 BOOK'S N AN ARGMAX, A PLATEAU MEMBER, OR A POINT ON A MONOTONE RAY? **ANSWERED — (B) PLATEAU MEMBER, EVERYWHERE. N = 20 IS NOT AN INTERIOR ARGMAX ON ANY PANEL-GROSS CELL, 0 OF 36 NEIGHBOUR CONTRASTS REACH |t| > 2, AND 0 OF 12 LEGAL IS-ONLY CHOOSERS REACH IT. KILL AS A RE-TUNE AXIS; NO RULES CHANGE PROPOSED.**

  **THE DEFECT THIS CLOSES.** The standing 2026-09-04 KEEP-4b candidate (three-leg composite,
  N = 20, H = 126, MAXVOL 0.60, 200d gate, weekly, G = 0.75) has had its U56 cell replayed as a
  gate by dozens of runs, but no run had ever read N against its own neighbours at matched gross.
  A number nobody has laddered is an INHERITANCE, not a chosen parameter.

  **CONSTRUCTION.** Two dials and no more: N {10, 14, 20, 28, 40} x GROSS {0.50, 0.75, 1.00} on
  U56 / B136 / SMALL663 = **45 cells, every one published** at 10 bps, t+1, everything else frozen.
  A REFINED ladder N {8, 10, 12, 14, 17, 20, 24, 28, 34, 40} at G = 0.75 (30 further cells, all
  published) is a denser sampling of the SAME dial, not a third parameter — idea 1476 found coarse
  interior argmaxes relocate on refinement. The plateau SE is not asserted: it is a PAIRED
  circular-block bootstrap on the two books' own daily returns (block 65 rows, 1000 draws, seed
  20260919), so one resampled calendar prices both rungs.

  **(1) N = 20 IS A PLATEAU MEMBER AT 9 OF 9 PANEL-GROSS CELLS AND AN ARGMAX AT ONLY 3 (ALL U56).**
  U56 Sharpe N10/N14/N20/N28/N40 = 1.1081 / 1.1528 / **1.1537** / 1.0845 / 1.1349; B136 argmax is
  N = 28 (1.1077 vs 20's 1.0654); SMALL argmax is N = 14 (0.5739 vs 0.5092). **0 of 36 neighbour
  contrasts against N = 20 reach |t| > 2** — max |t| **1.28**, mean |dSharpe| 0.0306 against a mean
  paired SE of 0.0666. The ladder cannot tell 20 from the best rung on any panel, in either
  direction. **0 of 9 ladders are monotone in N**, so answer (C) is excluded outright.

  **(2) REFINEMENT RELOCATES THE ARGMAX ON 2 OF 3 PANELS — idea 1476 CONFIRMED.** U56 moves 20 ->
  **12** (1.1537 -> 1.1713, 17.68% / -20.17%, and it clears 4b FULL and OOS), B136 moves 28 -> 34,
  SMALL stays at 14. The fine ladder's Sharpe SPREAD (0.1154 U56 / 0.0989 B136 / 0.2129 SMALL) is
  wider than any neighbour gap the bootstrap can resolve, which is the whole finding: the dial has
  visible structure and none of it is significant.

  **(3) RULE 8 — REACHING FOR A DIFFERENT N ON IS ROWS IS NEGATIVE-VALUE OOS.** Four legal IS-only
  choosers (argmax IS Sharpe joint; argmax IS Sharpe over N at G = 0.75; argmax IS Calmar; argmax
  IS 4b-leg count) on 2009-2016 rows alone, 2017-2026 read ONCE. **0 of 12 (chooser, panel) picks
  reach N = 20.** Mean OOS Sharpe of the picks **0.8431 vs the N = 20 anchor's 0.8812 on the same
  panels (-0.0381)**; **1 of 12 picks clears 4b OOS, 0 of 12 clear 4a OOS**, while the anchor cell
  clears 4b FULL *and* OOS. The IS argmax runs to the ladder's ENDS (N = 40 on U56, N = 10 on B136,
  N = 28 on SMALL) — the same end-seeking failure the gross dial shows.

  **(4) BOTH KEEP PATHS OVER THE 45 COARSE CELLS: 4a 0, 4b FULL 8, 4b OOS 6, 4b FULL-AND-OOS 5.**
  The five: U56 N20 G0.75 (the anchor), U56 N14 G0.50, U56 N10 G0.50, B136 N20 G0.50, B136 N28
  G0.50. **SMALL passes 0 of 15.** Nothing here is a new book — every passer is the incumbent shape
  at a rung the bootstrap cannot distinguish from it.

  **WHAT THE RECORD SHOULD DO.** Stop quoting N = 20 as a chosen parameter; it is an UNRESOLVABLE
  dial at this sample length, and that is a defensible reason to leave it alone rather than a
  reason to move it. **No RULES change is proposed.** A re-tune to the ex-post argmax (N = 12 on
  U56) is exactly the reach rule 8 just priced at -0.0381 of OOS Sharpe.

  **GATES 8/8 PASS.** G0 16.7y min sample; **G1 the committed 2026-09-04 U56 anchor replayed to
  |dSharpe| 3.72e-05** (15.80% / 1.1537 / -19.13% full, 17.32% / 1.1857 OOS); G2 no leverage (max
  realised gross 1.000000, max drift above rung +0.0449); G3 exactly two dials; G4 every IS slice
  ends 2016-12-30; G5 60 of 60 cells published; G6 realised holding count non-decreasing in N
  (U56 10.0/13.9/19.8/27.6/38.5); G7 the three gross rungs are ONE exposure family (min corr of the
  G = 0.50 and G = 1.00 paths 0.9998 — which is why Sharpe barely moves with G and the 4b verdict
  moves only through the DD cap and the CAGR floor). Offline, deterministic, 12s.
  Survivorship (rule 9): U56 / B136 current-constituent, SMALL a current sub-$2B screen — every
  LEVEL is an upper bound; what survives is the SHAPE of Sharpe in N, since every rung inherits the
  identical bias.

  Script: `research/backtests/2026-09-19_top20-n-argmax-or-plateau_C.py`

## 2026-09-19 — idea 1666 (lane B): DOES THE BAND'S TIMING SURVIVE AN IN-BAND-SHARE-MATCHED PLACEBO GATE? **ANSWERED — THE *WHEN* IS A DRAWDOWN FACT AND ONLY A DRAWDOWN FACT. KILL FOR THE RETURN CLAIM (0 of 3 panels FULL, 1 of 3 OOS), CONFIRMED FOR THE DRAWDOWN CLAIM (3 of 3, against a null 1670's twin did not impose), AND A METHOD DEFECT THAT WOULD HAVE MANUFACTURED THE OPPOSITE ANSWER.**

  **THE DOUBT THIS CLOSES.** 1674 raced the live band against a static equity/SHY mix and 1670
  found the Sharpe half of that a U56 fact and the drawdown half 60 of 60. Both comparands are out
  of the market a DIFFERENT amount of the time than the band is, so neither can separate WHEN the
  band is out from HOW OFTEN — and the CHANGELOG's standing diagnosis is that every device family
  in the record is beaten at matched exposure by a plain constant de-gross, which is a HOW-OFTEN
  device. This run holds how often fixed to the day and destroys only the timing.

  **CONSTRUCTION.** CELL = live RULES v2 verbatim (200d +/-3% band with hysteresis, gross 0.75,
  weekly, gated weight to CASH), weights bit-identical to `baseline.rules_v2_weights` on U56
  (max |d| 0.000e+00). Three share-matched nulls, ordered by how much gate structure they keep:
  **ROT-COM** (primary) applies ONE common circular shift, each name permuted within its own
  priced rows, so per-name in-band share, run-length structure and cross-name synchrony survive
  exactly; **ROT-IND** shifts each name independently (synchrony destroyed); **IID** draws
  Bernoulli(p_i) per priced day, rejection-sampled to |share - p_i| <= tol (runs destroyed).
  Two tuned parameters and only two: seed count S {10, 25, 50} and tolerance tol {0.005, 0.02,
  0.05}; band pinned at the live 0.03 and gross at 0.75. **900 grid points, every one published**
  (3 panels x 5 null configurations x 3 S x 4 cost rungs x 5 windows), costs 0/10/25/50 bps off
  the exact two-rung reconstruction (gated at 0.000e+00 against the engine).

  **(1) THE DRAWDOWN CREDIT IS REAL AND IS NOT AN EXPOSURE ARTEFACT.** At 10 bps, S = 50, ROT-COM:
  cell MaxDD **-12.05% / -12.24% / -14.16%** (U56 / B136 / SMALL) against null means **-17.38% /
  -19.34% / -22.23%** — **+5.33 / +7.10 / +8.07 pp**, shallower than **49 / 49 / 48 of 50** draws
  (p 0.02 / 0.02 / 0.04) on FULL *and* OOS. ROT-IND and IID agree at p 0.00. This is the stronger
  form of 1670's 60-of-60: that twin was exposure-matched only in the mean of a fitted constant,
  this null is matched name-by-name and day-count-by-day-count.

  **(2) THE RETURN CREDIT IS NOT.** p(Sharpe) FULL **0.08 / 0.34 / 0.40**, OOS **0.04 / 0.22 /
  0.30**; dSharpe FULL **+0.1144 / -0.0254 / -0.0008**. On two of three panels a random gate of
  the same frequency earns MORE than the live band. The pre-registered bar (in the script header
  before any number was read) required FULL-Sharpe p <= 0.05 on >= 2 of 3, the same OOS, and
  MaxDD p <= 0.05 on >= 2 of 3: **0/3, 1/3, 3/3**. Two legs fail -> **KILL** for the timing claim
  on return.

  **(3) AND THE TRADE IS NOT CAPITAL-POSITIVE ON THE RECORD'S OWN BAR.** The cell fails path 4b
  **12 of 12** (3 panels x 4 rungs) — the DD cap is clear with room on every panel, the Sharpe legs
  pass on two, and the **CAGR floor (10.68% OOS) binds every time** (cell OOS CAGR 9.46% / 7.85% /
  3.63%). Meanwhile **10-14% of the ROT-COM draws on B136 and 6-8% on U56 CLEAR 4b** (S = 50; 10-20% on B136 across S), because
  scrambling the band's timing RAISES OOS CAGR (B136 9.96% null vs 7.85% cell) and the slack DD cap
  absorbs the deeper drawdowns. Path 4a against the panel's own RULES v2 baseline is a TIE by
  construction (the cell IS that baseline); the nulls clear 4a against the cell at 2-6% (ROT-COM)
  and at **0.00 at every IID cell**.

  **(4) THE NULL'S STRENGTH DECIDES THE ANSWER, AND THE WEAK NULL LIES IN THE BAND'S FAVOUR.**
  dSharpe FULL at 10 bps: ROT-COM +0.1144 / -0.0254 / -0.0008, ROT-IND +0.0671 / -0.0066 /
  **-0.0643** (SMALL beaten by 50 of 50, p 1.00), IID **+0.2338 / +0.1379 / +0.1389** with
  p = 0.00 at every FULL and OOS cell. An IID gate is out as often as the band but never in RUNS,
  so it pays the band's whole cost of being wrong without any of the persistence — a record that
  had priced the band against it alone would have published a decisive Sharpe win on the two
  panels where the honest null says the band LOSES. **Any future placebo gate in this record must
  match run-length structure, not just frequency.**

  **(5) RULE 8 (2017-2026 read ONCE).** The IS-only chooser is the (S, tol) cell maximising the
  NULL's mean IS Sharpe — the calibration most adverse to the cell — on rows <= 2016-12-31 only:
  it picks (50, 0.05) on B136, (10, 0.02) on SMALL, (10, 0.005) on U56. OOS at 10 bps, ROT-COM:
  U56 **1.2766** vs 1.0115 (p 0.00), B136 **1.1017** vs 1.0829 (p 0.22), SMALL **0.5447** vs 0.5202
  (p 0.30); OOS MaxDD -12.05 / -12.24 / -14.16% vs -18.25 / -19.34 / -21.47% (p 0.00 / 0.02 / 0.10).
  SPY OOS 15.26% / 0.8737 / -33.72%. The split is the same out of sample as in it.

  **(6) A METHOD DEFECT WORTH KEEPING, BECAUSE IT POINTED THE OTHER WAY.** The first draft failed
  its own exposure gate by **2.6 pp of mean gross** (null 0.5065 vs cell 0.5327 on U56): `band_state`
  is structurally OUT for a name's first 200 closes, those rows sit in the warm-up the cell is never
  scored over, and permuting across the whole history drags them INTO the scored window — docking
  the null ~5% of capital and handing the cell a Sharpe edge that read p = 0.00 everywhere.
  Restricting the share match and the permutation to priced rows INSIDE the scored window closes it
  to **0.00000 at 15 of 15 (panel x null) gates**; the residual constant rescale never exceeds
  1.0257 (max per-day gross 0.769, no leverage). **A share-matched permutation is not
  exposure-matched unless the warm-up is excluded**, and the un-excluded version produced exactly
  the answer the band's advocates would have wanted.

  **WHAT IS AND IS NOT PROPOSED.** Nothing is enacted; no KEEP candidate arises (4a is a tie, 4b
  fails 12 of 12) so no memo is filed. What the record gains is a sharper statement of the live
  clause 2: **it is a drawdown device, and its return content off U56 is indistinguishable from a
  coin-flip gate of the same frequency.** Survivorship (rule 9): U56 / B136 current-constituent
  lists, SMALL a current sub-$2B screen (665 kept of 719 priced; the mandated max_1d_move >= 1.0
  filter drops 54) carried back to 2010 — every absolute level is an UPPER BOUND; cell and null are
  the same names on the same days at the same mean gross, which the bias cannot manufacture. Script
  `research/backtests/2026-09-19_in-band-share-matched-placebo-gate_B.py`, full console
  `research/backtests/out/2026-09-19_in-band-share-matched-placebo-gate_B_log.txt`, grids
  `..._grid.csv` (900 rows), `..._cell.csv`, `..._keeppaths.csv`, `..._rule8.csv`, `..._gates.csv`.


## 2026-09-19 — idea 909 (lane B): IS THE 4b DD CAP A BETA CAP ON A PANEL THAT IS NOT U56? **ANSWERED — THE IDENTITY REPLICATES ON ALL THREE PANELS, ITS CONSTANT DOES NOT, AND THE EX-ANTE CAP IT LICENSES IS A KILL (4b 0 of 72, beaten by a plain de-gross on 56 of 72). NO NEW BOOK, NO RULES CHANGE.**

  **THE CLAIM UNDER TEST.** Idea 867 read agreement between PROTOCOL 4b's drawdown leg
  (MaxDD <= 60% of SPY's) and a single BETA THRESHOLD at **1.0000 on U56** (82 books, zero
  misclassifications, b\* = 0.596) but only **0.9146-0.9268 on SMALL**, and the record has since
  treated the DD leg as a beta leg. If that identity is real it is not a curiosity: it says the
  cap can be cleared EX ANTE by capping beta, which no committed book has tried.

  **(1) THE IDENTITY IS NOT A U56 ARTEFACT.** On a shelf this run BUILDS rather than recovers from
  prose — 14 frozen shapes (BAND x3, TOPN x4, MAXVOL x3, EQW, V1, VOLTGT x2) x 4 gross rungs =
  **56 books per panel, 168 in all, every one published** — the best single beta threshold
  reproduces the DD-cap label at **1.0000 / 1.0000 / 1.0000** on U56 / B136 / SMALL on the NARROW
  (BAND+TOPN, 28-book) shelf and **0.9821 / 0.9286 / 0.9464** on the WIDE (56-book) shelf, against
  majority-class base rates of **0.786 / 0.714 / 0.500** published beside every one. 867's SMALL
  number is reproduced in magnitude on an independent construction.

  **(2) BUT THE CONSTANT IS PANEL-SPECIFIC, AND THAT IS THE WHOLE VALUE OF THE IDENTITY.** b\* is
  **0.540 (U56) / 0.515 (B136) / 0.355 (SMALL)** and does not transfer: U56's b\* scores **0.7857**
  on SMALL, SMALL's scores **0.6964** on U56 and on B136. **867's OWN COMMITTED b\* = 0.596, applied
  verbatim, reads 0.9821 / 0.9286 / 0.7500** — on SMALL, 0.196 below SMALL's own refit and 0.250
  above a coin. The errors are a named family, not near-ties: U56 1 of 56 (VOLTGT @ gross 1.00,
  0.94 pp from the bar), B136 4 of 56 (V1 x2, MAXVOL, VOLTGT; 3.21 pp), **SMALL 3 of 56 at 7.46 pp**.
  Outcome (b) of the four pre-registered outcomes fires: real in FORM, useless as a CONSTANT.

  **(3) THE CAPITAL ARM — AN EX-ANTE BETA CAP — IS A KILL ON EVERY LEG THAT MATTERS.** The live
  RULES v2 band book (gross 0.75, weekly, 10 bps) de-grossed at each decision close by
  b / (weights x trailing-L-day name betas). Two dials and no more: **b {0.20..0.90} x L {63, 126,
  252}**, 24 cells x 3 panels, **all 72 published**. The cap buys drawdown (+6.26 / +6.83 / +3.50 pp
  at its best cell) by cutting mean gross from 0.533 to 0.23, and pays **-5.06 / -4.77 / -2.55 pp of
  CAGR** for it. **That purchase is worthless: the live book ALREADY clears the DD leg on all three
  panels** (-12.05% / -12.24% / -12.48% against a -20.23% bar). **4b passes 0 of 72 FULL and 0 of 72
  OOS, with the CAGR floor failing at 72 of 72.** Path 4a passes 13 of 72 (U56 7, B136 6, SMALL 0),
  every one with LOWER CAGR than the book it beats.

  **(4) RULE 8: NO IS-ONLY CHOOSER BEATS DOING NOTHING, ON 3 OF 3 PANELS.** Picks on
  warm-up..2016-12-31, 2017-2026 read once. C_SHARPE takes b=0.40/L=63 on U56 -> OOS **7.41% /
  1.275 / -10.23%** against the do-nothing anchor's **9.46% / 1.2769 / -12.05%**; B136 b=0.50/L=63 ->
  7.12% / 1.088 against **7.85% / 1.102**; SMALL b=0.50/L=252 -> 3.63% / 0.584 against **4.41% /
  0.647**. C_CAGR|DD selects an unbinding or near-unbinding cap on 3 of 3, i.e. it chooses the
  anchor. 0 of 6 chooser rows clears 4b OOS. SPY OOS on the same window: 15.26% / 0.8737 / -33.72%.

  **(5) AND THE DEVICE IS A WORSE DE-GROSS THAN A DE-GROSS.** Each cell raced against the same band
  book at a CONSTANT gross solved to reproduce that cell's own realised mean gross (31-rung ladder
  per panel, published; match error **1.08e-07**; no parameter added). **dSharpe > 0 in 16 of 72,
  mean -0.0209; OOS dSharpe > 0 in 5 of 72, mean -0.0308; MaxDD shallower than the twin in only 5 of
  72, mean -0.47 pp.** The cap's drawdown is typically DEEPER than a constant de-gross at the same
  exposure — the one thing a beta cap is supposed to be for. Its only win is **path 4a, 13 of 72
  against the twin's 0 of 72**, on a path blind to the CAGR it spends. This is the tenth consecutive
  2026-09-19 run in which a device is beaten at matched exposure by plain de-grossing.

  **GATES 11 of 11 PASS.** G0 samples 17.7y / 17.7y / 15.7y. G1 this script's simulator replays
  `baseline.compare`'s RULES v2 row to **2.220e-16** — published beside it, the ddof0-vs-ddof1 Sharpe
  convention gap on the same series is **1.350e-04**, larger than several credits the record calls
  findings. G2 the unbinding cap (b = 9.99) is **bit-identical** to the live book on 3 of 3 panels
  (0.000e+00). G3 max mean gross 0.5328, no leverage. G4 exactly two tuned parameters. G5 no chooser
  reads a row on or after 2017-01-01. Deterministic, offline, ~2 min.

  **CAVEATS (rule 9).** All three panels are current-constituent lists: every level is an upper
  bound. Arm 1's beta is a full-sample ex-post statistic — which is precisely why arm 2 exists, and
  arm 2 is the arm that fails. **NO RULES CHANGE, NO NEW BOOK, NOTHING ENACTED.**
## 2026-09-19 — idea 1602 (lane B): DOES THE SHY RESIDUAL CLAUSE SURVIVE A ZERO-DURATION CASH LEG? **ANSWERED — YES ON RISK, NO ON THE LICENSING. KEEP-4a CONFIRMATION FOR THE ACCRUAL RESTATEMENT (zero tuned parameters), KILL FOR THE ERA-HONEST FORM ON PATH 4a (0 of 492), AND A PROVED DEFECT IN PATH 4a AND RULE 8 THEMSELVES. NO NEW BOOK ENACTED, NO RULES CHANGE.**

  **THE DOUBT THIS CLOSES.** Ideas 1358 / 1498 / 1555 / 1547 credit the band's idle NAV with SHY
  and publish the result as a property of the RULE. SHY is not cash: it is a 1-3y Treasury ETF
  marked to market, own MaxDD **-5.71%**, **-3.88% in calendar 2022**, and idea 1555's own preamble
  flagged the gap in one line while idea 1547 found the 4a pass fails inside ERA_HIKE monotonically
  in F — i.e. exactly where duration was paid. The committed pass is a SUM of CARRY (idle NAV
  earning something instead of 0.00%/yr) and DURATION (a bond's own vol, drawdown and 2022 loss),
  never separated. A real book's idle NAV earns the first with none of the second.

  **CONSTRUCTION.** The sleeve asset is replaced by a SYNTHETIC ZERO-DURATION ACCRUAL: a daily
  return of exactly (1+a)^(1/252)-1, constant, never marked to market. Dials: **F {0.00, 0.25,
  0.50, 0.75, 1.00}** x **A {0, 1, 2, 3, 4, 5} %/yr**, and no more; gross FROZEN at G = 0.75 (the
  live value and the 2026-09-04 anchor value — 1498 already swept it). Reported, not tuned: SHAPE
  {FLAT, STEP}, where STEP pays 0 before **2022-03-16** (the FOMC's first hike of the 2022-23 cycle,
  a calendar fact fixed before any return was read, and idea 1547's own break) and a after;
  FRAME {LIVE, INC}; PANEL {U56, B136, SMALL}. Derived comparands with no free parameter: **SHY**
  (the committed sleeve), **MATCH1** (flat accrual at SHY's OWN realised CAGR), **MATCH2**
  (two-piece accrual at SHY's OWN era CAGRs). **450 cells, every one published**, plus a 492-cell
  break-even scan. **A pre-registered caveat: A IS NOT A DIAL A MANAGER OWNS** — a sweep rate is set
  by the money market — so the PRIMARY rule-8 chooser runs over F alone at each A and the joint
  (F, A) chooser is reported and labelled illegitimate.

  **(1) DURATION CONTRIBUTES NOTHING. THE CREDIT IS PURE CARRY.** SHY minus its carry-matched
  zero-duration twin at F = 1.00, over 6 panel-frames: **dCAGR -0.0024 pp, dSharpe +0.0009, dMaxDD
  +0.033 pp** (MATCH1); **dSharpe -0.0003** and **0 of 6 on the HIKE era** (MATCH2, mean -0.0316).
  The twins clear 4a on **3 of 6** panel-frames against SHY's **2 of 6** — SHY's duration COSTS the
  SMALL/LIVE pass outright, MaxDD **-13.78%** against the twin's **-11.46%**. Outcome (a) of the
  four pre-registered outcomes fires: the bond is along for the ride and clause 6 should be written
  as an accrual.

  **(2) THE RESTATED CLAUSE CLEARS 4a FULL *AND* OOS ON 3 OF 3 LIVE PANELS WITH ZERO TUNED
  PARAMETERS.** Break-even accrual a\*, solved on a 41-rung 0-10% ladder with every rung published:
  **U56 0.75%, B136 1.00%, SMALL 0.25%** (0.25% on all three if the sweep pays no transaction cost).
  At a flat 1.00%: U56/LIVE FULL **9.01% / 1.2522 / -12.04%** (H1/H2 1.282/1.229 against the live
  book's 1.228/1.181), OOS **9.85% / 1.3264 / -12.04%** against the live book's 9.46% / 1.2769.
  **F is NOT a free parameter**: OOS Sharpe is monotone non-decreasing in F on **78 of 78** (arm,
  panel, frame) cells, and a book has no reason to leave idle cash uncredited, so F = 1.00 is
  forced and the restated clause ships with **no tuned dial at all** — the rate is observed.
  **4b is UNMOVED at 5 of 30**: the CAGR floor still binds (9.01% against a 10.59% bar).

  **(3) BUT THE FLAT RATE IS A COUNTERFACTUAL, AND THE ERA-HONEST FORM IS KILLED: 0 OF 492.** A
  sweep paid ~0 through ZIRP; SHY's 0.9129%/yr there was ROLL and duration return, not a cash rate.
  Under the STEP shape, 4a passes **0 of 492** — 41 rungs to 10%/yr x 6 panel-frames x both cost
  conventions.

  **(4) AND THE REASON IS STRUCTURAL, PROVED RATHER THAN SCANNED (G10).** 4a's first leg is a
  STRICT inequality against the live book's FIRST-HALF Sharpe. This tape's halves split at ~2017,
  so the WHOLE first half sits in ZIRP; an honest sweep earns nothing there and the book is
  **BIT-IDENTICAL** to the live one — max |daily diff| **1.388e-17 / 2.082e-17 / 3.816e-17** on the
  three panels, H1 **1.2279 vs 1.2279**, **1.2298 vs 1.2298**, **0.8353 vs 0.8353**. *Equal is not
  greater.* **PATH 4a HAS NO WINDOW IN WHICH TO SEE A CASH-LEG RULE AT ALL**, and every 4a verdict
  the record has published about the cash leg — including idea 1498's headline pass — is a verdict
  about what the sleeve INSTRUMENT earned in 2009-2016, not about the rule.

  **(5) RULE 8 IS BLIND FOR THE SAME REASON.** The IS window (warm-up..2016-12-31) is entirely
  ZIRP, so the IS-Sharpe chooser over F picks **F = 0.00 on 18 of 18 era-honest cells**, at every
  rate to 5%/yr. Yet that same book at a 5% post-2022 sweep returns OOS **10.57% / 1.4167 /
  -12.07%** on U56/LIVE against the live book's **9.46% / 1.2769** — **+0.140 of Sharpe, +1.11 pp
  of CAGR** — and 1.2510 vs 1.1019 on B136, 0.8421 vs 0.6473 on SMALL. Over all legitimate choosers
  (78 picks): mean d_oSharpe **+0.0520**, beats the null 36/78, beats the live book OOS 25/78, picks
  F = 0.00 in 42/78. The illegitimate joint (F, A) chooser: mean **+0.0945** but beats the null only
  **9 of 24**. **Both licensing devices the record owns look only where the answer cannot appear.**

  **WHAT IS AND IS NOT PROPOSED.** The exact RULES wording for the accrual restatement, and the
  companion PROTOCOL clause this run earns ("a rule whose effect is confined to one monetary regime
  may not be adjudicated by path 4a's half-sample legs or by rule 8's 2009-2016 IS window"), are
  lines 8 and 9 of the memo. **Nothing is enacted**; PROTOCOL rule 6 gives the Sunday review that
  call. **GATES 10/10**, including G3's cross-script replay of ideas 1498/1555's committed U56 SHY
  cells to the decimal (LIVE 9.12% / 1.2675 / -11.48%, INC 16.16% / 1.1787 / -18.88%). Survivorship
  (rule 9): U56 / B136 current-constituent lists, SMALL a current sub-$2B screen (665 kept of 719
  priced; the mandated max_1d_move >= 1.0 filter drops 54) carried back to 2010 — every absolute
  level is an UPPER BOUND; the SHY-vs-twin contrast is same-names, same-days, same-frame and both
  arms carry the identical bias. Script
  `research/backtests/2026-09-19_zero-duration-cash-leg_B.py`, memo
  `research/backtests/2026-09-19_zero-duration-cash-leg_B.memo.md`.

## 2026-09-19 — idea 725 (lane cloud): DOES THE DAILY INVERSION OF IDEA 535's RETIREMENT GENERALISE? **ANSWERED: IT IS A CADENCE FACT, NOT A LOW-SIGNAL-REGIME FACT — AND THE IDEA'S OWN MECHANISM IS REFUTED IN ITS OWN DIRECTION. INCIDENTAL KEEP-CANDIDATE (4b) ON 2 OF 3 PANELS VIA THE DD-AWARE CHOOSER. NO RULES CHANGE (rule 6: Sunday review only).**

  **THE QUESTION.** Idea 535 retired idea 301's gate-FAMILY constant for the de-grossing timing
  residual in favour of a continuous predictor (CSD.is). Idea 539 found the retirement bar holds at
  every gross on {W,M,Q} and on {D,W,M,Q} but **INVERTS on the DAILY-only cells**, where CSD.is is
  23-27% WORSE than the label it retired — "the continuous predictor loses exactly where the residual
  is smallest". This run prices the retirement against the RESIDUAL'S OWN SCALE instead of cadence.
  **1,296 real books** (SMALL439 / U56 / B136 x {QUANTILE, MA-THRESH} x 9 levels x {D,W,M,Q} x gross
  {0.50,0.75,1.00} x {RESPREAD, DEGROSS}), **648 decomposition cells** on FULL/IS/OOS, both KEEP paths
  on every book, **gates 9/9**. The premise replicates: D-only OOS MAE ratio **1.3099 / 1.3187 / 1.3372**
  against 539's committed 1.2297 / 1.2492 / 1.2710.

  **(1) THE ANSWER.** Pre-registered **H_SCALE FALSE, H_CADENCE TRUE**. In the pooled bivariate fit of
  `d_err = |e_CSD| - |e_FAM|` on log IS residual scale and a D-cadence dummy (gross dummies included),
  the D dummy holds **+0.0231 (t +3.11)**; on the pool-stable panels alone (G8) **+0.0283 (t +2.92)**.
  Scale does not absorb it — corr(log IS scale, D dummy) is only **-0.1601**. Total explanatory power is
  small either way: pooled R² **0.0322** against a gross-dummy baseline of 0.0041.

  **(2) HOLD CADENCE FIXED AND THE IDEA'S CLAIM REVERSES.** Inside the **D-only** cells CSD.is is
  *better* than the family constant in the LOW-|resid| tercile (ratio **0.7569 / 0.6081 / 0.5412** at
  gross 0.50 / 0.75 / 1.00) and *worse* in MID (1.2835 / 1.2865 / 1.3884) and HIGH (1.0976 / 1.0956 /
  1.0888). Pooled, mean d_err across terciles runs -0.0020 / +0.0066 / -0.0218 (g 0.50), -0.0087 /
  +0.0082 / -0.0342 (0.75), -0.0163 / +0.0060 / -0.0454 (1.00) — **non-monotone**, negative at both ends
  and positive in the middle, so **no scale restatement of the retirement is available**. The confound
  was measured, not assumed: D cells are **37-40%** of the LOW tercile against 25% under a cadence-blind
  split, which is exactly why the marginal tables cannot settle it and the controlled fit can.

  **(3) THREE GATES FAILED AS FIRST DRAFTED, AND THE DIAGNOSIS IS A RECORD CORRECTION.** The first draft
  asserted a three-panel IS replay of 539, a reproduction of 535's published fit (-1.5722, t -6.32) and
  c_t gross-invariance to 1e-12. All three failed. **`SMALL439` IS NOT THE SAME PANEL: 439 names in 539,
  665 here** (ideas 706 / 1074), so one third of the cells are a different universe. On the
  **POOL-MATCHED** subset (U56 + B136) the replay is exact — 535's fit gives **-2.3811 (t -9.01)** here
  against **-2.3783 (t -9.02)** recomputed from 539's own committed decomposition, |d slope| **0.0028** —
  so the whole of the -1.5722 -> -1.6976 move in the all-panel level is the pool rebuild and none of it
  is method. And **539's own console already published "G4 FAIL — c_sd moves with gross"** (4.042e-3 /
  9.861e-3): asserting invariance inherited a claim the parent run had refuted, so the gate now
  REPRODUCES the documented failure (4.032e-3 / 9.112e-3). Per-panel drift is published with its cause:
  U56 IS 3.63e-3 pp (8 further trading days, inside the inherited allowance), B136 4.50e-2 pp
  (`prices_broad.csv` is re-cached weekly and restates adjusted closes), SMALL439 5.70e-1 pp (the pool).

  **(4) RULE 8 (2017-2026 read once).** Two IS-only choosers over each panel's 432 books.
  **ISSHARPE lands 0 of 3 panels on a KEEP path** — every pick fails the DD leg (B136 -37.77%,
  SMALL439 -39.18%, U56 -40.65%). **PREREG** (the 2026-09-03 memo's DD-aware IS rule) lands **2 of 3**:
  B136 `MA-THRESH / L=0.2 / M / g=0.50 / RESPREAD`, FULL 14.25%/1.1102/-18.98% (H1 1.305, H2 0.926), OOS
  **12.85%/1.0152/-18.98%**; U56 `QUANTILE / L=0.2 / Q / g=0.50 / RESPREAD`, FULL 12.01%/1.0683/-18.73%
  (H1 1.288, H2 0.921), OOS **11.73%/0.9627/-18.73%**. SPY OOS 15.26%/0.8737/-33.72% (DD cap -20.23%,
  CAGR floor 10.59%). **SMALL439's admitted set is EMPTY (0 of 432).**

  **(5) THE KEEP IS THIN AND THE RUN SAYS SO.** Both picks **fail 4a** (RULES v2 OOS 1.2766 on U56 and
  1.1017 on B136, at a third of the drawdown), both sit at the **lowest gross rung on the ladder**, and
  the corpus-wide rate is **4b 47 of 1,296 and 4a 16 of 1,296**. It is a replication, on an unrelated
  corpus, of the finding committed the same day under idea 1600.

  **(6) SURVIVORSHIP (rule 9).** All three panels are current-constituent lists with no delistings, so
  every CAGR level and every 4a/4b count is an upper bound. The headline `d_err` is an arm-minus-arm
  contrast on the same names and days (DEGROSS and RESPREAD share one gate mask), which the bias cannot
  manufacture; the KEEP columns inherit it whole.

  **GATES 9/9.** G0 >= 10y. G1 U56 IS replay of 539 (3.63e-3 pp). G2 pool-matched reproduction of 535's
  fit (|d slope| 0.0028). G3 exactly two tuned parameters (cadence set; residual-scale tercile) — panels,
  families, levels, gross, construction and lambda are inherited axes, every rung reported. G4 reproduces
  539's published G4 failure. G5 no scale bin, tercile edge, family mean or coefficient reads a row on or
  after 2017-01-01. G6 all 648 cells and 1,296 books published. G7 premise check (D-only ratio > 1 at all
  three grosses). G8 the headline survives dropping the changed panel. Script
  `research/backtests/2026-09-19_daily-inversion-of-the-retirement-as-a-residual-scale-fact_cloud.py`;
  memo `...cloud.memo.md`; grid / decomp / premise / bins / cadence_matched / fits / cells / walkforward
  / gates CSVs beside it.

## 2026-09-19 — idea 1592 (lane cloud): IS THE 4b DD CAP READABLE AT ALL AT ONE ARBITRARY LATENCY POINT? **ANSWERED: NO. 45% OF THE RECORD'S FULL-WINDOW 4b PASSES ARE POINT ARTEFACTS. KEEP-CANDIDATE (4b) ON ONE PANEL OF THREE. NO RULES CHANGE (rule 6: Sunday review only); a PROTOCOL 4b restatement is drafted for that review.**

  **THE QUESTION.** Idea 1590 found one trading day of execution timing moves MaxDD by 1.3-3.6 pp in
  EITHER direction and 1596 confirmed it at 144 books (sd 1.52 pp, range -3.28..+6.28 pp). That move is
  larger than the 1.10 pp DD margin every 4b verdict in this record is decided on — and EVERY published
  4b verdict is quoted at delay +0, one arbitrary point on the latency axis. This run re-reads the same
  bar on a LATENCY-AVERAGED statistic instead of a point. **96 real books** (U56 / B136 / SMALL x H
  {21,63,126,252} x cadence {W,M} x gross {0.50,0.60,0.75,1.00}) on the frozen incumbent frame, each at
  execution delay {+0,+1,+2} at 10 bps: **288 published cells, both KEEP paths under three readings
  (POINT / MEAN / WORST) at every one, gates 9/9.** G1 replays the committed 2026-09-04 U56 anchor to
  3.7e-5; G8 reproduces 1590/1596's -2.44 pp dMaxDD(+1) on it to **-2.4391 pp**.

  **(1) THE ANSWER, AND THE SIZE OF IT.** Of the 20 books clearing 4b on the FULL window at POINT,
  **only 11 survive the WORST-over-{0,1,2} reading**; OOS 17 -> 11; on FULL *and* OOS together
  **13 -> 7**. The MEAN reading is nearly harmless (80% of FULL and 88% of OOS POINT passes survive) —
  **it is the worst case that bites**, which is exactly why averaging is not a substitute for it.

  **(2) THE DD LEG IS THE LEG THAT BREAKS.** Among the 20 FULL POINT passers the DD leg flips
  POINT -> WORST in **6**, H2 Sharpe in 3, the CAGR floor in 3, H1 Sharpe in **0**. The mechanism is
  arithmetic, not a regime story: over D = {0,1,2} a book's MaxDD moves by mean **1.83 pp** (median 1.69,
  max 6.80) while the surviving DD-leg margin has median **1.29 pp** (min -1.94), and **64.6% of the 96
  books have a latency spread wider than the 1.10 pp margin the record decides DD verdicts on.**

  **(3) IT FLIPS A CAPITAL DECISION, NOT JUST CENSUS ROWS.** B136's PREREG pick (the 2026-09-03 memo's
  own DD-aware IS-only rule), M/H=21/g=0.50, reads 4b **TRUE** on FULL at POINT **and** at MEAN and
  **FALSE** at WORST: 11.00%/1.0910/-18.72% -> 10.44%/1.0432/-18.86% against the -20.23% cap.

  **(4) RULE 8 (2017-2026 read once).** Three IS-only choosers, admitted sets on warm-up..2016-12-31
  only. **LATWORST** — the memo's DD rule with the admission computed on the WORST-over-D IS statistics,
  i.e. the chooser held to the bar the idea proposes — picks U56 **W / H=126 / gross 0.60**, the
  incumbent's own cadence and brake de-grossed one rung, and it clears 4b FULL and OOS under **all three**
  readings: FULL 12.19%/1.1044/-17.54% (H1 1.1885, H2 1.0313), OOS **13.06%/1.1014/-17.54%** at WORST
  against SPY OOS 15.26%/0.8738/-33.72% (floor 10.68%, cap -20.23%) and live RULES v2 OOS
  9.46%/1.2769/-12.05%. Turnover 2.32x/yr.

  **(5) THE KEEP IS BOUNDED AND THE RUN SAYS SO.** It is **4b only and 4a fails everywhere** (the live
  book is higher-Sharpe and shallower on every panel), and it is **one panel of three**: 6 of 32 U56
  books survive WORST on both windows, **1 of 32 on B136, 0 of 32 on SMALL**, where the DD-aware admitted
  set is **EMPTY at both statistics**. Survivorship (rule 9): U56/B136 are current-constituent lists and
  SMALL a current sub-$2B screen carried back to 2010, so every pass count is an upper bound; the
  headline is a within-book contrast between three timings of the same names on the same days, which the
  bias cannot manufacture.

  **(6) THE PROPOSED PROTOCOL RESTATEMENT (Sunday review only; nothing changes today).** Add to rule 4b,
  verbatim: *"Every 4b leg is evaluated on the WORST value of its statistic over execution delays
  {+0, +1, +2} trading days beyond rule 2's decide-at-t / apply-at-t convention. A 4b pass quoted at a
  single delay is provisional and must be labelled POINT-READ."* It costs 45% of the record's FULL-window
  passes, and the books it removes are precisely those whose DD margin is inside their own latency spread.

  **GATES 9/9.** G0 >= 10y (16.7y min). G1 anchor replay 3.7e-5. G2 exactly two tuned parameters (the
  latency set; the statistic) — H / cadence / gross are a published ladder, every rung reported. G3 delay
  +0 is bit-for-bit PROTOCOL rule 2 against an independently rebuilt lag-1 frame (dev 0). G4 gross <= 1.0.
  G5 no chooser reads a row on or after 2017-01-01. G6 all 288 cells published. G7 reading nesting
  (WORST-pass => POINT-pass and MEAN-pass) 0 violations of 576. G8 cross-run replay of 1590/1596.
  Script `research/backtests/2026-09-19_is-the-4b-dd-cap-readable-at-one-latency-point_cloud.py`; memo
  `...cloud.memo.md`; grid / census / walk-forward / gates CSVs beside it.

## 2026-09-19 — idea 1596 (lane C): IS LATENCY FRAGILITY PREDICTABLE EX ANTE FROM TURNOVER OR HOLDING AGE? **ANSWERED: NO. PARK AS PRE-REGISTERED, KILL ON THE DEFLATED READING. THE SHORTCUT IS CLOSED; THE LATENCY AXIS MUST BE READ PER BOOK. NO RULES CHANGE (rule 6: Sunday review only).**

  **THE QUESTION.** Idea 1590 killed the standing 4b book because ONE trading day of execution delay
  moved MaxDD by 1.3-3.6 pp in EITHER direction — larger than the 1.10 pp DD margin every 4b verdict
  in this record is decided on — and idea 1600 then rescued a book at the (25 bps, +1 day) cell with a
  DD-aware IS-only chooser. Both readings LOOK at the latency axis. This run asks whether capital
  could have SKIPPED that look: if dSharpe(+1) and dMaxDD(+1) were a function of a book's OWN realised
  turnover path or its OWN realised mean holding age — both observable at delay +0, in-sample — a
  latency-robust book would be pickable ex ante. **144 real books** (3 panels x H {21,42,63,126,252,504}
  x cadence {W,M} x gross {0.50,0.60,0.75,1.00}), each at delay +0 and +1 at 10 bps: **288 published
  cells, both KEEP paths at every one, gates 48/48.** G1 replays the committed 2026-09-04 U56 anchor to
  2e-16 and reproduces 1590's -2.44 pp on that book exactly.

  **(1) THE ALARM IS CONFIRMED AT FOUR TIMES THE BOOK COUNT.** dSharpe(+1) sd 0.0419 (range
  -0.1276..+0.0912); dMaxDD(+1) sd **1.52 pp, range -3.28..+6.28 pp**, worse in 79 books and better in
  65. One day of timing **flips the 4b verdict in 7 of 144 books FULL and 11 of 144 OOS.**

  **(2) THE TWO REGRESSORS ARE ONE COLLINEAR AXIS.** corr(turnover/yr, mean holding age) = **-0.681**
  pooled (-0.766 per unit gross): a faster brake mechanically raises turnover AND lowers age. A
  coefficient **flips sign between its univariate and its bivariate fit in 7 of 48 (sample, Y,
  regressor) triples.** Both reach |t| > 2 on dMaxDD(+1) in the pre-registered reading (t[turn] -2.19,
  t[age] -2.69) — two collinear regressors splitting one axis, not two mechanisms.

  **(3) THE R² THAT CLEARS THE PRE-REGISTERED BAR IS MOSTLY PANEL DUMMIES.** Pooled R² = 0.431 on
  dMaxDD(+1), but **the dummies alone explain 0.297 on the same 36 rows, so the regressors buy
  dR² = 0.134**; on dSharpe(+1) they buy nothing (R² 0.093, no regressor at |t| > 2). The bar was
  written as a pooled R² BEFORE the run and is reported as written — hence the PARK — but the honest
  answer to "how much of the fragility either explains" is **13.4%**, and the run says so in its own
  verdict block rather than letting the PARK stand as a half-win.

  **(4) THE DECISIVE FACT, INDEPENDENT OF THE REGRESSION.** For the ex-ante claim to work, IS fragility
  must survive into the OOS window. It does not: **rho(IS dSharpe(+1), OOS dSharpe(+1)) = -0.18 pooled
  and NEGATIVE on all three panels** (-0.36 U56, -0.21 B136, -0.07 SMALL); rho(IS dMaxDD, OOS dMaxDD) =
  **-0.07**. In-sample latency fragility ANTI-PREDICTS out-of-sample latency fragility. No regressor and
  no model fit on IS rows can repair a transfer with the wrong sign.

  **(5) RULE 8.** PREDROBUST — the idea's own proposal, minimising the IS-fitted predicted |dMaxDD(+1)|
  inside the 2026-09-03 memo's admitted set — picks U56 M/H=42/g=0.60 (FULL 12.16%/1.1082/-20.88%, OOS
  13.41%/1.1230/-20.88%, **4b FALSE both windows at both delays**) and B136 W/H=21/g=0.75 (**OOS
  dMaxDD(+1) = -1.65 pp, the worst of the four choosers**): 4b FULL+OOS at delay +1 on **0 panels**, beats
  both rivals on **1 of 3** (bar 2). H_USABLE does not fire. REALROBUST (smallest REALISED IS |dMaxDD|,
  no model) does deliver B136 W/H=126/g=0.50 — FULL 10.69%/1.0632/-14.17% (H1/H2 1.279/0.894), **OOS
  10.80%/1.0155/-14.17%, 4b TRUE both windows at BOTH delays**, latency HELPING it (+0.95 pp) — against
  SPY FULL 15.12%/0.8845/-33.72% (DD cap -20.23%, CAGR floor 10.59%), SPY OOS 15.26%/0.8739/-33.72% and
  RULES v2 OOS 1.1019; but at rho = -0.07 one panel of three is a coin flip. **Path 4a fires 0 of 288.**

  **(6) A GATE THAT FAILED, RECORDED RATHER THAN DROPPED.** G7's first draft asserted the realised
  contiguous holding spell was <= H + one cadence gap and FAILED on all 144 books. The brake was not
  violated: it drops a name at age H, the screen may re-take it the same day, and **30.7% of fresh picks
  are such immediate re-entries**, so a spell runs **1.75x H on average (1.02-4.82x)** with no trade. G7
  now asserts the brake's true invariant (max age-since-entry among held names < H, holds on all 72
  frames) and the age regressor is documented as the ECONOMIC holding age.

  **WHAT IT CHANGES.** Nothing in RULES.md. It closes 1596's shortcut: a book's own turnover and its own
  holding age do not tell capital whether that book is latency-robust. **Idea 1592's route — restating
  PROTOCOL 4b on a latency-averaged or worst-case DD statistic read directly per book — is the surviving
  one, and this run supplies the reason it has to be:** 11 of 144 books change their OOS 4b verdict on
  one day of timing and no summary statistic sorts them. SURVIVORSHIP (rule 9): current-constituent
  panels, so levels are upper bounds; the headline is a DIFFERENCE between two timings over the same
  names on the same days, which the bias cannot manufacture.

## 2026-09-19 — idea 1600 (lane B): DOES A DD-AWARE IS-ONLY CHOOSER REACH THE 4b-PASSING GROSS RUNGS THAT ARGMAX IS SHARPE WALKS PAST? **ANSWERED: YES — 8 OF 12 CELLS AGAINST 0 OF 12, INCLUDING THE (25 bps, +1 DAY) CELL THAT KILLED THE INCUMBENT. KEEP-CANDIDATE UNDER PATH 4b. NO RULES CHANGE ENACTED (rule 6: Sunday review only).**

  **THE QUESTION.** Idea 1590 closed the same day with "0 of 48 legal IS-only choosers reach a
  4b-passing rung": argmax IS Sharpe took gross 0.95-1.00 at every one of its 48 cells and blew the
  DD cap, while every 4b pass in its grid sat at 0.50-0.75. That is a statement about the CHOOSER'S
  OBJECTIVE, not about rule 8, and the record already owns an untested alternative — the
  2026-09-03 RECOMMENDATION memo pre-registered, in writing, "smallest G whose MaxDD <= 60% of
  SPY's and CAGR >= 70% of SPY's". This run races five IS-only choosers over the same frozen book
  (N = 20, H = 126, MAXVOL 0.60, 200d gate, weekly), the same 13-rung gross ladder 0.40..1.00, on
  three panels x cost {10, 25} bps x execution delay {+0, +1}: **156 published books, 60 published
  picks, both KEEP paths at every one.**

  **(1) THE RETURN CHOOSERS DISCRIMINATE ON 0.0010 OF SHARPE AND PAY 10.9 pp OF DRAWDOWN.** Across
  the 13 rungs the IS Sharpe span is **0.0010 (U56), 0.0041 (B136), 0.0033 (SMALL)** while the IS
  MaxDD span is **10.86 / 11.41 / 18.77 pp**. Gross is a pure scale dial, so IS Sharpe is
  flat-to-increasing in it. Over the 12 cells: **ISSHARPE mean pick g 0.992, 4b 0/12; ISCALMAR
  0.983, 0/12; PREREG 0.617, 8/12; SHARPEDD (argmax IS Sharpe inside the memo's admitted set)
  0.700, 6/12; FROZEN 0.75, 4/12.** The failing OOS leg is **DD in 12 of 12 cells for both return
  choosers** and 4 of 12 for PREREG.

  **(2) THE HEADLINE BOOK.** U56, (10 bps, +0), PREREG picks **g = 0.60**: FULL **12.61% / 1.1532 /
  -15.51%** (H1 1.206, H2 1.120), **OOS 13.81% / 1.1851 / -15.51%**, 4b TRUE on BOTH windows,
  against SPY FULL 15.12% / 0.8844 / -33.72% (bars: DD cap -20.23%, CAGR floor 10.59%), SPY OOS
  15.26% / 0.8738 / -33.72% and RULES v2 OOS 9.46% / 1.2769 / -12.05%. B136 PREREG g = 0.50: FULL
  10.69% / 1.0632 / -14.17%, OOS 10.80% / 1.0155 / -14.17%, 4b TRUE both.

  **(3) IT SURVIVES THE CELL THAT KILLED THE INCUMBENT.** 1590's kill was one trading day of
  latency driving U56's g = 0.75 book from -19.13% to -21.57% through the -20.23% cap. The DD-aware
  pick is not exposed: at **(25 bps, +1 day)** U56 PREREG g = 0.60 reads FULL **11.80% / 1.0723 /
  -17.60%**, **OOS 12.66% / 1.0710 / -17.60%**, 4b TRUE both windows; B136 PREREG g = 0.50 FULL
  11.47% / 1.1214 / -13.33%, OOS 11.56% / 1.0679 / -13.33%, 4b TRUE both — while **FROZEN 0.75 and
  SHARPEDD 0.70 both FAIL there on U56, on the DD leg.** Three (panel, chooser) pairs hold 4b on
  both windows at the headline AND the realistic cell: **U56/PREREG, B136/PREREG, B136/SHARPEDD.**
  H_REACHABLE, pre-registered before the run, therefore FIRES.

  **(4) THE HONEST DEFLATION, STATED IN THE MEMO.** **rho(IS MaxDD, OOS MaxDD) = 1.0000 at all 12
  cells** (Sharpe 0.9835-1.0000). Every rung is the SAME holdings frame scaled by g, so a drawdown
  bar read in-sample pins the same ordering out-of-sample BY CONSTRUCTION. This is a
  **leverage-selection** result, not a forecasting one — which is exactly why it survives rule 8,
  and exactly why it is worth less than a signal discovery. **Path 4a fires 2 of 156 FULL and 0 of
  156 OOS: a 4b claim only.** SMALL passes nothing at any of its 4 cells (shelf size 0).

  **(5) GATES 10/10.** G0 16.7y; **G1 the committed 2026-09-04 U56 frozen anchor replayed at
  3.72e-05**; G2 exactly two tuned parameters (chooser objective, gross rung — cost and delay are
  published stress axes, every cell reported); G3 the cost ladder an exact identity on one turnover
  path (0.00e+00); G4 max realised gross 1.000000; **G5 every IS statistic recomputed on a
  hard-truncated array, 0.00e+00 — no chooser can see a 2017+ row even by accident**; G6 all 156
  ladder cells and all 60 picks published; G7 delay +0 == the protocol convention (0.00e+00); G8
  every PREREG / SHARPEDD pick re-derived from the published IS columns alone agrees with the pick
  taken in the loop. Deterministic, offline, 11.2s. **SURVIVORSHIP (rule 9):** U56 55 names, B136
  135, SMALL 665 investable after the `small_meta` max_1d_move filter; all current-constituent
  lists, so every absolute level is an UPPER BOUND and the headline is a CONTRAST BETWEEN CHOOSERS
  over the SAME books on the SAME days. **PROPOSED, NOT ENACTED** — memo at
  `research/backtests/2026-09-19_dd-aware-is-only-chooser_B.memo.md` carries the exact RULES
  clause-3 wording for the Sunday review.

## 2026-09-19 — idea 1590 (lane cloud, idea 2 of 2): DOES THE STANDING 4b BOOK SURVIVE 25 AND 50 bps AND EXTRA DAYS OF EXECUTION DELAY? **ANSWERED: IT SURVIVES COST TO 120 bps AND DIES TO ONE DAY OF LATENCY AT EVERY COST RUNG, 0 bps INCLUDED. KILL FOR CAPITAL. NO RULES CHANGE ENACTED.**

  **THE QUESTION.** Every 4b pass in this record is priced at exactly 10 bps with the decision
  taken at close t-1 and applied at t. Real capital pays neither. 624 cells: 3 panels x 13 gross
  rungs (0.40..1.00 step 0.05) x cost {0, 10, 25, 50} bps x execution delay {+0, +1, +2, +3}
  trading days ON TOP of rule 2's t-1 -> t, with delay +0 being the protocol convention itself
  (G7 verified bit-for-bit against an independently rebuilt lag-1 frame, 0.00e+00). The book is
  frozen throughout: N = 20, H = 126, MAXVOL 0.60, 200d MA gate, weekly.

  **(1) COST IS NOT WHAT KILLS IT.** U56, g = 0.75, delay +0, holds 4b FULL *and* OOS at ALL FOUR
  cost rungs: 0 bps **16.14% / 1.1750 / -19.08%**, 10 bps **15.80% / 1.1537 / -19.13%** (OOS
  17.32% / 1.1857), 25 bps **15.31% / 1.1217 / -19.20%** (OOS 16.81% / 1.1546), 50 bps **14.48% /
  1.0682 / -19.35%** (OOS 15.95% / 1.1028). Bisected on its own turnover path (2.87x/yr) its 4b
  verdict does not flip until **c* = 120.3 bps** (OOS median c* on U56 139.0). Pooled over the 11
  books that pass 4b FULL at 0 bps and delay +0, **median c* = 43.8 bps** (q25 42.9, q75 103.8;
  U56 103.8, B136 43.1, SMALL none) — the pre-registered 25 bps bar is cleared on the cost axis.

  **(2) ONE DAY OF EXECUTION LATENCY DOES, AT EVERY RUNG.** U56, g = 0.75, 10 bps, vs delay +0:
  **+1 day dSharpe -0.0487, dCAGR -0.54 pp, dMaxDD -2.44 pp (-19.13% -> -21.57%, straight through
  the 4b DD cap of -20.23%), dOOS Sharpe -0.0835, 4b True -> False FULL AND OOS**; +2 days -0.0334
  / -1.37 pp; +3 days -0.0418 / -2.79 pp. At delay +1 the g = 0.75 rung fails 4b even at 0 bps.
  **The binding 4b leg is a LATENCY object, not a cost object, and no cost convention in the
  record has ever tested it.**

  **(3) AND THE LATENCY AXIS IS NOT MONOTONE — IT IS A COIN FLIP THE SIZE OF THE MARGIN.** B136's
  frozen book goes the OTHER way: **+1 day turns a 4b FAIL into a 4b PASS** (dSharpe **+0.0907**,
  dCAGR +1.81 pp, dMaxDD **+1.32 pp**, OOS 16.19%/1.0180 -> 17.98%/1.1024), then loses it at +2
  (+0.0709, -0.88 pp) and +3 (-0.0013, **-3.61 pp**). SMALL moves +0.0480 / +0.0050 / +0.0131 and
  passes nothing anywhere. Grid-wide 4b BOTH-window counts by delay: **11 / 11 / 9 / 6 at 0 bps,
  10 / 10 / 4 / 3 at 10 bps** out of 39 books per cell. **One trading day of execution timing moves
  MaxDD by 1.3-3.6 pp in EITHER direction — larger than the DD margin every 4b verdict in this
  record is decided on, and every one is quoted at one arbitrary point on that axis.**

  **(4) THE CAPITAL ARM: NO IS-ONLY CHOOSER REACHES A PASSING RUNG, ANYWHERE.** Gross chosen by
  argmax IS Sharpe on warm-up..2016-12-31 only, separately at each (cost, delay) cell so the
  chooser pays the same cost and latency the book does; 2017-2026 read once. **0 of 48 picks clear
  4b on either window and 0 of 48 clear 4a.** The chooser lands on **g = 0.95-1.00 at every one of
  the 48 cells** (IS Sharpe is flat-to-increasing in gross) and those rungs blow the DD cap. At the
  realistic **(25 bps, +1 day)** cell: U56 pick g 0.95 OOS **20.07% / 1.0731 / -26.81%**; B136 pick
  g 1.00 OOS **23.16% / 1.0719 / -25.52%**; SMALL pick g 1.00 OOS **9.16% / 0.4742 / -45.48%** —
  all 4b False on both windows against SPY OOS 15.26% / 0.8738 / -33.72% and RULES v2 OOS
  9.46% / 1.2769 (U56). Over the whole grid **4a fires 5 times FULL and 0 times OOS**. The 4b
  passes that exist sit at gross 0.50-0.75 and every legal IS-only chooser walks past them.
  **NOT PROPOSED FOR ENACTMENT.**

  **(5) GATES 12/12, AND AN HONEST LIMIT.** G1 the frozen 2026-09-04 U56 anchor replayed at the
  (10 bps, +0) cell to **3.72e-05**; G2 exactly two tuned parameters (cost rung, execution delay);
  G3 cost ladder an exact identity on one turnover path (0.00e+00); G4 max realised gross
  1.000000; G5 no chooser reads a row on or after 2017-01-01; G6 all 624 cells published;
  G7 delay +0 == the protocol convention (0.00e+00); G8 all 38 interior c* bracketed (PASS at
  c*-0.02 bp, FAIL at c*+0.02 bp). Deterministic, offline, 23.0s. **THE LIMIT, stated in the
  memo:** delay is implemented by reading the signal at close t-1-d and trading at t, which ages
  the signal and holds the rebalance calendar fixed; a real latency would also move the intraday
  fill price, so the MaxDD move is a LOWER bound on what an execution study would find, not an
  upper one. **SURVIVORSHIP (rule 9):** U56 55 names, B136 135, SMALL 665 investable after
  dropping the 54 `max_1d_move >= 1.0` tickers in `data/small_meta.csv` — the cached small pool has
  grown well past the 439 / 483 figures older memos quote, so the LABEL is stale, not the run.
  All are current-constituent lists: every absolute level and every 4a/4b pass count is an UPPER
  BOUND; the headline is a DEGRADATION over the SAME names on the SAME days.

## 2026-09-19 — idea 1570 (lane cloud, idea 1 of 2): HOW LONG A TAPE WOULD RESOLVE THE RECORD'S TYPICAL DEVICE MARGIN, AND DOES POOLING RESOLVE IT? **ANSWERED: ~147 MORE YEARS FOR THE MEDIAN CONTRAST, 24.6% OF ROWS REACHABLE BEFORE 2050, AND POOLING RESOLVES NOTHING — 0 OF 6 COMBINATIONS. KILL FOR CAPITAL. NO RULES CHANGE ENACTED.**

  **THE QUESTION.** Eight-plus runs on 2026-09-19 ended "the margin is inside its own SE" (1562:
  0 of 36 contrasts reach |t| > 2; 1511: a 2.93 pp DD SE against a 1.10 pp margin). This run
  inverts it: how much tape *would* it take, and is any of it reachable?

  **(1) ARM A — THE CENSUS. THE MEDIAN UNRESOLVED CONTRAST NEEDS 10.98x ITS OWN WINDOW.** 287
  committed 2026-09-19 CSVs scanned. A `(d, se, t)` trio is admitted only if `se` is NAMED like a
  standard error, `t` like a t statistic, `d/se` reproduces `t` to 1e-6 on >= 98% of finite rows,
  and `t` takes >= 3 distinct values (G9 — constant/boolean columns cannot match by accident):
  **50 internally validated triples, 4,371 contrast rows.** |t| min 0.000 / q25 0.299 / **median
  0.712** / q75 1.237 / q90 2.110 / q95 2.885 / max 7.648. **Resolved today: 481 of 4,371 =
  11.00%.** Required multiple of its own window on the 3,890 unresolved rows: q25 3.82x / **median
  10.98x** / q75 57.22x / q90 624.81x — extra tape q25 43.8y / **median 147.1y** / q75 919.2y /
  q90 9,984.9y. **Reachable with tape available before 2050: 24.57% of all rows, 15.24% of
  unresolved rows.** FULL 12.22% resolved vs **OOS 2.41%**; U56 13.10% / B136 11.54% / SMALL 8.16%.

  **(2) ARM B — POOLING BUYS NOTHING, AND THE NAIVE ARITHMETIC WOULD HAVE MANUFACTURED THE
  OPPOSITE.** Idea 1562's two-state-gross family, 12 cells x 2 large-cap panels = the 24
  large-cap cells, each against the constant gross whose FULL-sample CAGR it matches (worst match
  0.01 bp). ONE circular-block index set per replicate applied to all 24 cells AND their 24 twins.
  Per-cell **0 of 24 reach |t| > 2 at every L** (max 1.2817 / 1.5224 / 1.7379 at L = 21 / 63 /
  126). Pooled EQ |t| 0.5937 / 0.7137 / 0.7944; pooled inverse-variance |t| 0.9103 / 1.0794 /
  1.2138, on a margin of +0.0191 (EQ) / +0.0125-0.0128 (PREC) of Sharpe. **0 of 6 (L, scheme)
  combinations resolve. THE METHOD FINDING: the PAIRED pooled SE is 3.52x-3.78x the
  independence-assuming one; under the naive arithmetic 5 of the 6 would have read |t| = 2.24 /
  2.61 / 2.83 / 3.36 / 3.89 / 4.28 — "RESOLVED". The cells share one tape and one holdings frame.
  Every future pooled claim in this record must publish the ratio of its paired pooled SE to its
  independence-assuming SE.**

  **(3) ARM C — THE CAPITAL ARM. TWO 4b PASSES, BOTH INDISTINGUISHABLE FROM A CONSTANT DE-GROSS.**
  Rule 8, cell chosen on warm-up..2016-12-31 only, 2017-2026 read once. **U56 (MA 100, g_low
  0.5625): FULL 14.65% / 1.1817 / -16.54% (H1/H2 1.2289/1.1508), OOS 16.15% / 1.2247 / -16.54%,
  4b TRUE full AND OOS on all four legs**; vs its own CAGR-matched twin OOS +0.0393, SE 0.0418,
  **|t| 0.94**. **B136 (MA 200, g_low 0.3750): FULL 14.23% / 1.0799 / -16.69%, OOS 14.29% /
  1.0254 / -16.69%, 4b TRUE full AND OOS**; vs twin +0.0082, **|t| 0.12**. **SMALL (MA 200, g_low
  0.3750): 4a and 4b FALSE on all legs and it LOSES to its twin (-0.0336).** 4a fires 0 of 3.
  Comparands: SPY 15.12% / 0.8844 / -33.72% (OOS 15.26% / 0.8738); live RULES v2 U56 8.62% /
  1.2011 / -12.05% (OOS 9.46% / 1.2769). **NOT PROPOSED FOR ENACTMENT:** the twin is one constant
  (g* = 0.6958 on U56, 0.6649 on B136) against a device with an MA length, a threshold and a
  second gross, and the tape cannot say the device is better — so the simpler book wins by default.

  **(4) GATES 13/13, AND TWO CROSS-SCRIPT REPLAYS.** G1 the frozen 2026-09-04 U56 anchor replayed
  to **3.72e-05** (15.80%/1.1537/-19.13%, OOS 1.1857); G2 idea 1562's own headline cell to
  **3.27e-04** (14.92%/1.1788/-18.05%, OOS 1.2250). G3 exactly two tuned parameters (block length,
  pooling scheme); G4 twin CAGR match 0.01 bp; G5 no chooser reads a row on or after 2017-01-01;
  G6 max realised gross 0.7769; G7 cost ladder an exact identity (0.00e+00); G8 all 144 cells
  published (3 panels x 4 MA x 3 g_low x 4 cost rungs). Deterministic, offline, 44.9s.
  **SURVIVORSHIP (rule 9):** U56/B136 current-constituent, SMALL a current sub-$2B screen back to
  2010 with `max_1d_move >= 1.0` dropped first — absolute levels are UPPER BOUNDS; ARM A is
  bias-free and ARM B is a same-names, same-days contrast.
## 2026-09-19 — idea 1574 (lane C): IS EVERY COMMITTED MACRO AND TIMING GAIN IN THE RECORD A ONE-OR-TWO-DAY OBJECT? **ANSWERED — YES, AND THE GENERALISATION IS WORSE THAN THE QUESTION ASSUMED. KILL (H_MICRO). NO NEW BOOK, NO RULES CHANGE.**

  **THE QUESTION.** Idea 1562 found its two-state SPY-trend gross gate worth +0.0238 of pooled Sharpe
  at 1 day of signal lag, +0.0275 at 2 and +0.0001 at 5 — a margin that evaporates over four trading
  days, which is not how a state variable behaves. Every macro gate, breadth gate, trailing stop and
  vol target the record owns is read at exactly one lag and none had ever been swept. Two tuned
  parameters only — **(device FAMILY, signal LAG)** — over LAG {1, 2, 3, 5, 10, 21} x 8 families x 3
  panels = **144 published cells**, every one scored against its OWN CAGR-matched constant-gross twin
  on the same weight frame (|CAGR gap| gated < 20 bp), the comparand idea 1574 specifies.

  **(1) THE PREMISE REPRODUCES EXACTLY, ON THE FRAME IT WAS MEASURED ON, AND THE HALF-LIFE IS 2.7
  TRADING DAYS.** The main grid rides idea 1534's base book, not idea 1562's, so a separate replay arm
  rebuilt the 2026-09-04 KEEP-4b incumbent frame (3-leg composite, min-hold H = 126, N = 20) and
  reproduced the committed anchor to **0.0002 of Sharpe** (15.80% / 1.1535 / −19.13% against the
  committed 15.80% / 1.1537 / −19.13%; G1b). On that frame the two-state gate's margin over its
  CAGR-matched twin reads **+0.0254 / +0.0231 / +0.0088 / +0.0000 / +0.0006 / −0.0229** at
  L = 1 / 2 / 3 / 5 / 10 / 21. Interpolated half-life **2.7 trading days**, and by lag 21 the gate is
  worth *less than doing nothing*. The queue's own numbers are confirmed, not overturned.

  **(2) BUT ACROSS THE CLASS THERE IS MOSTLY NO GAIN FOR A HALF-LIFE TO BE A PROPERTY OF.** On idea
  1534's frame, **13 of 15 timing (family, panel) cells have a NEGATIVE lag-1 margin**. On **U56, the
  panel the live book lives on, ALL FIVE timing families are negative at lag 1**: MACRO2 −0.0019,
  BREADTH −0.0014, VOLTGT −0.0241, SPYFILT −0.0786, STOP −0.1768. The only two positive cells are
  SMALL/MACRO2 **+0.0203** and SMALL/SPYFILT **+0.0511**, and both halve in **2.5 d** and **2.3 d**.
  H_MICRO fires; H_STATE does not fire anywhere. The three eligibility-side families carried as a
  control (BAND, MAXVOL, MADIST, made to read a stale tape) behave no better, so the short half-life
  is not a property of gross-path devices specifically.

  **(3) THE LEG THAT SHOULD CHANGE HOW THE RECORD QUOTES THESE NUMBERS: NO POSITIVE TIMING MARGIN
  ANYWHERE IS RESOLVABLE, AND EVERY RESOLVED ONE IS A COST.** Paired circular-block bootstrap, 500 reps
  x 65-day blocks, seed 20260919, identical block starts across both legs and across pairs. Only **2 of
  14** timing lag-1 margins reach |t| > 2 and **both are negative** (U56 STOP t = −2.00, B136 STOP
  t = −3.00). The two positive cells read t = **+0.80** and **+0.45**. The *decay* is equally
  unresolvable — m(1)−m(5) **1 of 24**, m(1)−m(21) **0 of 24** — and the mean SE of a margin, **0.0555**,
  is twelve times the pooled lag-1-to-lag-21 spread of −0.0046. So the half-life this run measures at
  2.7 days is a real feature of the point estimates and simultaneously a quantity the tape cannot
  resolve: **the honest reading is that these margins should not be quoted as findings at all.**

  **(4) RULE 8 AND BOTH KEEP PATHS.** 4a fires **0 of 144** cells; 4b **44 of 144** (U56 31, B136 13,
  SMALL 0). Both choosers read warm-up..2016-12-31 only; 2017-01-01..end read once. Picks and their
  untouched OOS: U56 **BAND L=2** 13.73% / 1.1109 / −18.32% against the frozen BASE's 13.43% /
  **1.1133** / −17.99%; B136 **STOP L=3** 7.63% / 0.6236 / −21.46% against 13.41% / **0.9498**; SMALL
  **MAXVOL L=21** 1.73% / 0.1877 / −38.10% against 6.90% / **0.4669**. **The chooser beats doing
  nothing in 0 of 6 cells**, mean OOS Sharpe **0.6407** against the anchor's **0.8433** — the same
  shape idea 1578 reported. SPY full 15.12% / 0.8843 / −33.72%, OOS 15.26% / 0.8737; live RULES v2 on
  U56 8.62% / 1.2010 / −12.05%. The best 4b passer (U56 MADIST L=5, 12.40% / 1.1337 / −15.80%, OOS
  15.22% / 1.2952 / −15.80%) is an *eligibility control* cell picked post hoc out of 144 and chosen by
  neither chooser — **not proposed for enactment**.

  **(5) METHOD FINDING — A DEVICE CAN FALL OFF THE BOTTOM OF ITS OWN COMPARAND FAMILY.** 8 of 144 cells
  (the SMALL trailing stop at every lag, plus SMALL/MAXVOL L=3 and SMALL/MADIST L=21) land BELOW the
  CAGR of the most de-grossed book in the constant-gross family (g = 0.20..1.00), so **no CAGR-matched
  twin exists**: the device destroyed more than *all* of the gross it was supposed to be timing. They
  are published with `matched = False` and a NaN margin, and excluded from every pooled statistic and
  from the bootstrap — never silently dropped. **G4 therefore FAILS by design (13/14 gates pass)**; the
  failure is the finding, not a solver defect.

  **DISCLOSURE (rule 7).** The pre-registration originally carried three verdict branches
  (H_STATE / H_MICRO / H_UNMEASURABLE). A 3-lag smoke test on U56 alone showed they were not
  exhaustive — every timing family's lag-1 margin came out negative, which none of the three covers —
  so a fourth branch, H_NOMARGIN, was added *before* the full run. Nothing measured, no parameter, no
  rung, no ladder and no ruler changed; only the verdict taxonomy was completed. In the event
  H_NOMARGIN did not fire (2 of 15 cells are positive) and the verdict is H_MICRO.

  **GATES.** 13/14. G1 replays idea 1534's BASE and its SPYFILT L=200 / STOP d=0.100 / VOLTGT v=0.12
  cells at 0.00e+00 / 1.11e-16 / 0.00e+00 / 2.22e-16. G1b replays the committed 2026-09-04 anchor to
  0.0002. G7 confirms lag 1 IS the record's convention (bit-identical books). G3 two tuned parameters.
  G5 no chooser row on or after 2017-01-01. G6 every multiplier in [0, 1]. G8 all 144 cells published.
  G4 fails as described in (5). **SURVIVORSHIP (rule 9):** U56 and B136 are current-constituent lists
  and SMALL a current sub-$2B screen carried back to 2011, so every absolute level is an UPPER BOUND;
  the headline is a contrast between two books over the same names on the same days differing only in
  *when* a multiplier is read, which survivorship cannot manufacture.

## 2026-09-19 — idea 718 (lane B): IS "WORSE THAN RANDOM" THE GENERAL SHAPE OF A disp SELECTOR ON THIS LADDER? **ANSWERED — AND THE ANSWER SPLITS BY OUTCOME. ON THE SHARPE PERCENTILE IT IS THE TWO CELLS; ON THE KEEP PATHS IT IS THE RULE. THE PREMISE IS ALSO MISATTRIBUTED (`evol`, NOT disp) AND HALF OF IDEA 714's READING IS A BASE ARTEFACT. NO RULES CHANGE ENACTED.**

  **THE QUESTION.** Idea 714's drawdown-directed selectors landed at the 1.8th percentile of 2,000
  random picks (return-directed at 55.1%), the same direction as idea 540's SEL-DISP|v below its own
  anchor in 2 of 3 arms. The queue asked whether sub-random is THE RULE or THE TWO CELLS. Two tuned
  dials only — SELECTOR (4 characteristics x 4 transforms x 2 directions x 3 arms = 96) and
  PERCENTILE BASE (EXACT / RESAMP2000 / STRAT / PERMSEL) — x 2 outcomes (Sharpe, MaxDD) x 2 ladders
  = **1,536 published percentile cells**, every one in `.grid.csv`.

  **(1) T1 — SUB-RANDOM IS *NOT* THE RULE ON THE SHARPE PERCENTILE.** Pre-registered bars (>= 18 of
  24 = RULE, <= 15 = TWO CELLS): **14 of 24** disp cells sit below the 50th percentile on the
  INHERITED ladder and **15 of 24** on an independently re-drawn LIVE one. Mean disp percentile
  0.3993 / 0.3480. Both readings land in the coin-flip band. The queue's own antecedent — 715's
  45-of-96 at mean 0.383 — is reproduced exactly (G3) and is what it looks like: mildly negative on
  the mean, a coin flip on the count.

  **(2) BUT ON THE KEEP PATHS IT *IS* THE RULE, AND THAT IS THE LEG THAT MATTERS.** 504 books built
  as real weights functions and priced here at 10 bps, next-day, weekly, gross 0.75. **Path 4a fires
  0 of 96 picks and 0 of 504 books, full sample and OOS.** Path 4b: picks FULL 4 / OOS 3 / **BOTH 2
  (2.1%)** against the population's FULL 44 / OOS 38 / **BOTH 30 (6.0%)**. **SELECTOR LIFT −3.9 pp.**
  Mean pick OOS Sharpe **0.5194** against the pool's **0.6727**. The selectors *rank* no better than
  chance and *choose* worse than it. The two arithmetic 4b passers (top10 SEL-evol−|ratio 13.82% /
  1.0150 / −18.99% full, 14.43% / 1.0305 / −18.99% OOS; top20 SEL-disp−|ratio 10.35% / 0.9544 /
  −18.15%, OOS 11.20% / 0.9982 / −18.15%) are beaten OOS by the pool's own best book (1.1848, which
  no selector found) and dominated on all three legs by the frozen 2026-09-04 incumbent. **Not
  proposed for enactment**; the memo states the four reasons.

  **(3) THE PREMISE IS MISATTRIBUTED — `evol`, NOT disp, AND THE TRANSFORM BEATS THE CHARACTERISTIC.**
  T3 gap disp vs non-disp **+0.0216 / −0.0290** against a 0.10 bar: not disp-specific. Sub-random
  counts out of 24, both ladders: **evol 17 / 17** (mean pct 0.2629 / 0.2944), disp 14 / 15, breadth
  11 / 14, corr 13 / 8. By transform: **residx 17, dm 16** (INHERITED) and **dm 19**, residx 14
  (LIVE) against none 11 / 9 and ratio 11 / 12. On the live ladder **`dm` is worse than `residx`**,
  so idea 540's "the CONTROL inverts the ranking" is really **"the WITHIN-STRATUM DE-MEANING inverts
  it"** — the vol leg of the control adds nothing.

  **(4) HALF OF 714's READING IS A BASE ARTEFACT — THE DRAWDOWN HALF.** 714's 2,000-draw base is NOT
  a sampling artefact: EXACT vs RESAMP2000 agree to mean |diff| **0.0048 / 0.0063** (max 0.0125 /
  0.0215). But the **STRATUM-MATCHED** base — the pick's own q rung — moves the **DRAWDOWN**
  percentile from 0.3684 → **0.5052** (INHERITED) and 0.4057 → **0.5065** (LIVE), to dead random,
  disp-only 0.3852 → **0.5833** and 0.4301 → **0.5938** (ABOVE random), while the **SHARPE**
  percentile barely moves (0.3831 → 0.3984, 0.3697 → 0.4349). **Sub-random drawdown is a statement
  about WHERE argmax lands (715's extreme-q capture), not about what it ranks on. Sub-random Sharpe
  is not.** Within-cell spread across the 4 bases: mean **0.3463 / 0.3047**, max 0.8310; the
  sub-random verdict is non-unanimous across bases on **50/96 (52.1%)** and **41/96 (42.7%)** of
  cells. **The base is a bigger dial than the selector.**

  **(5) METHOD FINDING — THE COMMITTED top-n CONSTRUCTION BREACHES ITS OWN NOMINAL GROSS ON RANK
  TIES.** `(rank <= n) * gross/n` with pandas' average-rank puts more than n names in the book
  whenever the score ties at the n-th rank: **332 of 504 books breach gross 0.75 on at least one
  day, max realised 0.9750 (1.30x nominal)**, touching 24.0 of 4,203 days per breaching book
  (**0.376%** of all book-days). EWall never breaches. **PROTOCOL rule 2 is NOT violated** (max
  weight sum 0.975 <= 1.0, G5 PASS) — but nominal gross is an unstated dial in every top-n number
  this ladder has published, and it is reported rather than clipped.

  **(6) REPRODUCIBILITY BOUND — THE LADDER IS NOT REBUILDABLE.** Idea 715's gate replayed idea 533's
  panels at machine precision off a **439**-name small pool; today's cache carries **665** (+226,
  1.51x), so `rng(seed=20260909).choice` lands on different tickers. Run both ways, the sub-random
  verdict agrees on **71 of 96 cells (74.0%)**, pearson **+0.4798**, spearman **+0.4545**. The
  aggregate answer replicates; **individual cells do not, and no single-cell reading on this ladder
  — 714's included — should be quoted without its draw.**

  **SURVIVORSHIP (rule 9):** both ladder ends are current-constituent lists carried back to 2010, so
  every LEVEL is an UPPER BOUND; what is read here is a within-ladder CONTRAST over the same panels
  on the same days. **Gates 6/6 PASS** (G1 540's 12 rows at 0.0e+00, G2 4a 0/504 + 4b 41/504, G3
  715's 45 beat-anchor and 0.3831 mean percentile, G4 vintage, G5 no leverage, G6 SPY one series at
  sd 1.1e-16 while RULES v2 varies per panel). **KILL for capital. RULES.md, PROTOCOL.md, scan.py,
  bot.py and baseline.py untouched.** Script
  `research/backtests/2026-09-19_is-WORSE-THAN-RANDOM-the-general-shape-of-a-disp-selector_B.py`.
## 2026-09-19 — idea 1566 (lane C): IS MIN-HOLD RETENTION SILENTLY DISARMING EVERY ELIGIBILITY DEVICE? **ANSWERED — YES IN SUBSTANCE, NO ON THE IDEA'S OWN CONJUNCTION: T1 AND T4 PASS, T2 FAILS ON 3 OF 12 LADDERS. ONE LIVE CLAUSE MEASURES AT EXACTLY ZERO ON ONE PANEL. NO NEW BOOK, NO RULES CHANGE.**

  **THE DEFECT PRICED.** Idea 1538 could not empty the book at ANY MAXVOL rung down to m = 0.06 and
  blamed the min-hold clause: H = 126 RETAINS a held name regardless of its eligibility. This run
  measured that claim directly for the first time, on 5 configs x 5 H rungs {0, 21, 63, 126, 252}
  x 3 panels = **75 books, every one published**, and 4 devices x 5 H x 3 panels = **60 contrasts**,
  each an ON book against an OFF twin differing in ONE eligibility clause with the SCORE KEY held
  bit-identical, so the contrast is eligibility and never ranking. Two dials only (device, H).

  **(1) THE CENSUS — T1 PASSES.** `OVRC_W` = mean share of BOOK WEIGHT in names THAT DEVICE'S OWN
  CLAUSE calls ineligible and H keeps anyway. At the live H = 126, U56 / B136 / SMALL:
  **MAXVOL 0.60 0.0428 / 0.0439 / 0.1750; MAXVOL 0.35 0.1474 / 0.1958 / 0.3600; the 200d MA gate
  0.1227 / 0.1191 / 0.1803; the +/-3% band 0.1122 / 0.1074 / 0.1747.** On a DAY basis the incumbent
  U56 book carries at least one overridden name on **47.4%** of days (MAXVOL 0.60), **69.7%** (MA
  gate) and **72.5%** (band); SMALL at MAXVOL 0.35 reads **95.8%**. G8 confirms the instrument:
  both override readings are EXACTLY 0.00e+00 at H = 0, where there is no retention to override.

  **(2) T2 FAILS AND THE FAILURE IS INFORMATIVE.** OVRC_W is non-decreasing in H on only **9 of 12**
  device x panel ladders. All three violations are the TOP rung (B136/MAXVOL060 -0.0035,
  SMALL/MAXVOL060 -0.0211, SMALL/MAXVOL035 -0.0109 from H 126 to 252): a year-long hold changes the
  book's COMPOSITION enough that fewer of its names are high-vol to begin with. **"More retention
  means more disarmament" is false at the long end**, and the record should stop assuming it.

  **(3) THE STRONGEST FORM IS TRUE AND EXACT, ON ONE PANEL.** On SMALL at H >= 63 the per-name 200d
  MA gate and the +/-3% band produce **BIT-IDENTICAL books to switching them off entirely**
  (ident_share **1.000**, dSharpe **0.0000**, dMaxDD **0.00%**) while their own clause is overridden
  on **7.6-27.6%** of book weight. The mechanism is plain: the score key carries the `0.5+0.5*above`
  MA tilt, so above-MA names already win every entry contest on a 665-name panel, and retention then
  holds them through the crossings the gate was meant to catch. **An eligibility clause that never
  binds at entry and is overridden afterwards is a live rule doing nothing** — here, exactly nothing.

  **(4) THE PRICE — T4 PASSES, T3 FAILS BY ONE PANEL.** |dSharpe| against the device's own OFF twin,
  H = 0 vs H = 126: **MAXVOL060 shrinks on 3/3 panels (0.0496->0.0176, 0.0556->0.0175,
  0.2134->0.1075), MAXVOL035 3/3 (0.0790->0.0381, 0.1084->0.0523, 0.3806->0.1487), MA200 2/3,
  BAND03 2/3** — retention roughly halves every device's measured effect (T4 PASS). T3 asked whether
  the LIVE MAXVOL 0.60 inheritance is INERT at H = 126 (|dSharpe| inside one paired-bootstrap SE on
  all three panels): U56 **+0.0176 (SE 0.0472, t 0.37) INSIDE**, B136 **-0.0175 (SE 0.0581, t 0.30)
  INSIDE**, SMALL **-0.1075 (SE 0.1071, t 1.00) OUTSIDE** and costing **-3.34 pp of CAGR**. So on the
  two large-cap panels the live ceiling moves Sharpe by less than a third of its own SE; on SMALL it
  is a drag, not a protection. **T3 FAIL** — and the honest reading is "near-inert where it is free,
  expensive where it is not", not "inert".

  **(5) CAPITAL — 4a 0/75, 4b 12/75 BOTH, AND NOTHING ENACTABLE.** Path 4a fires on **0 of 75** cells
  full and OOS. Path 4b: **12/75 full = OOS = BOTH, all twelve on U56, 0/25 on B136 and 0/25 on
  SMALL**; the binding leg is DD on U56 (12/25) while H1/H2/CAGR pass 25/25. Of the twelve, one IS
  the frozen incumbent, three are argmax-IS REACHABLE and **all three are strictly worse than it**
  (C_VOL035|H126 1.0980/1.0638, D_NOMA|H126 1.1306/1.1316, E_BAND03|H126 1.1288/1.1337 full/OOS
  Sharpe vs 1.1537/1.1857). The one cell beating the incumbent on both Sharpes — **U56 D_NOMA|H252,
  full 14.71%/1.1843/-18.87%, OOS 16.14%/1.2825/-18.87%** — has IS Sharpe 1.0641 against 1.1324 for
  H126 in its own ladder, so **no legal IS-only chooser reaches it. Recorded as HINDSIGHT; no memo.**

  **(6) RULE 8.** Chooser = argmax IS Sharpe on warm-up..2016-12-31 only, 2017-2026 read ONCE. U56 ->
  B_NOVOL|H21 OOS 16.76%/1.1450/-22.63%; B136 -> B_NOVOL|H63 16.38%/0.9491/-27.38%; SMALL ->
  A_INCUMBENT|H252 9.37%/0.5935/-35.37%. **Mean OOS Sharpe 0.8959 vs 0.8812 for doing nothing (T5
  PASS) — but the whole +0.0147 is SMALL's +0.1537; on BOTH large-cap panels the chooser LOSES to
  doing nothing.** Benchmarks: SPY 15.12%/0.8844/-33.72% full and 15.26%/0.8738/-33.72% OOS; RULES v2
  on U56 8.62%/1.2011/-12.05% full and 9.46%/1.2769/-12.05% OOS.

  **WHAT THE RECORD SHOULD CARRY FORWARD.** Every eligibility result in the record was measured at
  one H without naming H as the thing doing the work: at H = 126 between 4% and 36% of book weight
  sits in names the device itself rejects, and the device's Sharpe contrast is about half what the
  same device shows at H = 0. **9/9 construction gates PASS** (G1 replays the committed 2026-09-04
  U56 anchor to 3.7e-05; G5 no leverage; G6 determinism 0.0; G7 non-anticipation 0.0; G8 census 0.0).
  RULES.md, PROTOCOL.md, scan.py, bot.py and baseline.py untouched; **no RULES change enacted.**

## 2026-09-19 — idea 1538 (lane C): IS EXPOSURE-STATE DISAGREEMENT THE THIRD LADDER AXIS, AND IS TWO NUMBERS ENOUGH? **ANSWERED — NO. `flat_one` IS A REAL, LADDER-INDEPENDENT AXIS, BUT IT IS NOT ONE NUMBER: THE RULE FAILS TO TRANSFER TO A HELD-OUT FLAT LADDER BY A FACTOR OF THIRTY. ONE INCIDENTAL KEEP-4b CANDIDATE FALLS OUT. NO RULES CHANGE ENACTED.**

  **THE DEFECT REPAIRED.** Idea 1530 refuted the SCALE/COMPOSITION dichotomy and found, post-hoc,
  that adding `flat_one` (the share of days two adjacent rungs disagree about being INVESTED AT ALL)
  took the blend-gap fit from R² 0.0154 to 0.6094 while collapsing ladder identity's contribution
  from +0.3104 to +0.0053. That was measured on 78 pairs of which **exactly ONE ladder carried any
  `flat_one`** (the trailing stop, mean 0.3190; cadence 0.0015; the other six EXACTLY 0.0000). A
  regressor fitted on one ladder's variation describes that ladder. This run BUILT the axis into
  **three independent mechanisms** and re-fitted: **L_S own-equity drawdown stop (mean flat_one
  0.3055-0.3306 across panels), L_M SPY price vs its own MA {None,200,150,100} (0.0823-0.0916),
  L_R cross-sectional breadth {None,0.35,0.50,0.65} (0.0875-0.2370)**. Gate **G11 PASSES**, so the
  re-fit is a genuine three-mechanism fit. 9 ladders x 4 rungs = 36 rungs and 27 adjacent pairs per
  panel x 3 blend weights; **351 cells, every one published.** Two tuned parameters only.

  **(1) T1 FAILS, AND IN THE DIRECTION THAT MATTERS.** Pooled over 81 pairs at lambda = 0.50 the
  two-number fit reads **R² 0.5460 (OV_HOLD) / 0.5435 (OV_CAP)** against the pre-registered 0.80
  bar — and **BELOW 1530's committed 0.6094**. Measured on three mechanisms instead of one, the
  result gets WORSE. 1530's figure was flattered by being fitted on the single ladder it described.

  **(2) T4 — THE TEST 1530 COULD NOT RUN — IS WHAT KILLS THE RULE.** Fit the two numbers on the
  OTHER EIGHT ladders and predict the held-out one: **L_M +0.7652, L_S +0.1075, L_R -32.2242**
  (OV_CAP: +0.7631 / +0.1358 / -30.8471). A rule that never saw the breadth gate misprices it by a
  factor of thirty while pricing the SPY macro gate well. **The REASON two books are flat apart is
  load-bearing: breadth-driven disagreement and stop-driven disagreement do not open the same gap.**
  A third regressor is needed. (The large negatives on the non-flat ladders — L_G -3.9e4 at
  mean |D| 0.0001 — are division by a near-zero variance, and say only that those gaps are too
  small to predict by anything.)

  **(3) WHAT SURVIVES, AND IT IS NOT NOTHING.** **T2 PASSES**: adding ladder identity (9 dummies)
  raises R² by only **+0.0238 / +0.0259** (bar 0.05) with nine ladders and three flat mechanisms to
  explain — so `flat_one` is a real axis, not a description of the stop, which is a STRONGER reading
  of 1530's +0.0053 than 1530 could support. **T3 PASSES** (worst ladder mean residual |t| 1.25).
  **T5 (rule 8 on the rule itself)** fits coefficients on warm-up..2016-12-31 gaps ONLY and reads
  2017-2026 ONCE: **OOS R² +0.7317 for two numbers against -0.0398 for one** (OV_CAP +0.7284 vs
  +0.1461). FAIL at the 0.80 bar, but the TEMPORAL generalisation is real where the CROSS-LADDER one
  is not, and that asymmetry is the finding. Fitted slope: 10 pp of `flat_one` buys ~0.040 of Sharpe
  gap against ~0.007 for 10 pp of overlap — **a 5.6x axis.**

  **(4) THE THIRD ROUTE THE IDEA ITSELF PROPOSED DOES NOT BUILD.** 1538 named "a MAXVOL rung coarse
  enough to empty the book". Carried anyway at m {0.60, 0.12, 0.08, 0.06}: mean `flat_one`
  **0.0017-0.0101**. The **min-hold H = 126 RETAINS a held name regardless of its eligibility**, so
  tightening the ceiling SHRINKS the book without EMPTYING it — on U56 the eligible SET is empty on
  1.0% of days at m = 0.12 and 2.5% at 0.10 while the BOOK is flat on **0.00%** at every m down to
  0.10 and 1.39% at 0.08 and 0.06. **MAXVOL is an eligibility dial, not an exposure-state dial**,
  and the record should stop treating the two as interchangeable.

  **(5) CAPITAL — 4a 0/351, 4b 67/351 BOTH, AND THE UNRESTRICTED CHOOSER LOSES TO DOING NOTHING.**
  Path 4a fires on **0 of 351 cells** full and OOS, matching 1530's 0/336 and 710's 0/495. Path 4b:
  71/351 full, 74/351 OOS, **67/351 BOTH**, by ladder **L_M 19, L_R 15**, then L_G 8, L_S 7, L_N 6,
  L_B 5, L_H 3, L_X 2, L_C 2; per panel U56 53/117, B136 14/117, **SMALL 0/117**. **Mean OOS Sharpe:
  ARGMAX-IS chooser 0.7588 vs DO NOTHING 0.8812 — doing nothing wins**, because on two of three
  panels the chooser is captured by L_X's unbuildable extreme rungs, which post the run's highest IS
  Sharpe (U56 1.3176, SMALL 2.0234) and collapse OOS (0.6503, 0.4760). Putting a dead ladder on the
  grid has a measurable cost and it is reported, not hidden.

  **(6) RULE 8 — ONE INCIDENTAL KEEP-4b CANDIDATE, WITH ITS LIMITS STATED AS LOUDLY AS THE PASS.**
  The chooser restricted to the three flat ladders lands on **U56 `L_M blend None|200 @ lambda 0.75`**,
  which is algebraically a **TWO-STATE GROSS** because both sleeves share one selection frame: gross
  0.75 when SPY is above its 200d MA, **0.5625** when below. Gate **G12** re-runs it as a single book
  and gets max |dSharpe| **0.0002** against the blend over all 3 lambdas x 3 panels, so the enactable
  wording IS the measured book. IS 1.1207 (incumbent 1.1158) -> **FULL 14.92% / 1.1788 / -18.05%
  (4b PASS, halves 1.2196/1.1532)** -> **OOS 16.48% / 1.2250 / -18.05% (4b PASS)**, against the frozen
  2026-09-04 incumbent's 15.80%/1.1537/-19.13% and OOS 17.32%/1.1857/-19.13%, SPY OOS
  15.26%/0.8738/-33.72% and RULES v2 OOS 9.46%/1.2769/-12.05%. Turnover 3.24x/yr, charged. On B136 at
  lambda 0.50 the same cell passes 4b full AND OOS **where the anchor fails both**.
  **THE HONEST LIMITS.** It is **1 of 3 choosers**, and the one that reaches it restricts the pool to
  the three flat ladders — no OOS row is read, but a pool restriction is a choice. The OOS Sharpe
  contrast against the anchor is **+0.0393, t = +1.06** (U56) and +0.0127, t = +0.38 (B136), paired
  circular-block bootstrap L = 65, 400 reps — **not significant**, the regime idea 1511 measured.
  **Path 4a is FALSE**, and on SMALL the cell fails 4b on both windows. **NOT proposed for
  enactment**; PROTOCOL rule 6 gives the Sunday review that call, and the exact RULES wording is
  line 10 of the memo.

  **NO LEVERAGE (rule 2):** every device on every flat ladder DE-GROSSES to cash; max realised weight
  sum 1.000000 over all 351 cells (G6). **Survivorship (rule 9):** U56 / B136 / SMALL are
  current-constituent lists carried back to 2008/2010 — every LEVEL is an UPPER BOUND; what the fit
  reads is a CONTRAST between a blend and its own two rungs over the same names on the same days.
  **Gates 14/14 PASS**, including G1 (cross-script replay of the committed 2026-09-04 U56 anchor,
  max |dev| 3.72e-05), G9 (all three exposure-state devices non-anticipating on a truncated tape)
  and G11/G12 above. Script
  `research/backtests/2026-09-19_exposure-state-disagreement-third-ladder-axis_C.py`.

## 2026-09-19 — idea 710 (lane cloud, run 7): IS THE 4b GROSS WINDOW ON BSTK100 THE SAME WINDOW IDEA 677 MEASURED? **ANSWERED — THE WINDOW IS AN (n, g) RAY, 702's 0.75 IS A GRID ARTEFACT, 677's NEGATIVE MEDIAN WIDTH IS A CORPUS PROPERTY NOT AN AXIS PROPERTY, AND ONE RULE-8-CLEAN KEEP-4b CANDIDATE FALLS OUT. NO RULES CHANGE ENACTED.**

  **WHAT WAS WRONG WITH THE COMMITTED READING.** Idea 702 ran CAND-n on BSTK100 over a THREE-RUNG
  gross ladder {0.50, 0.75, 1.00} and reported its 4b passes as a GROSS window — five of six at
  exactly g = 0.75. A three-rung ladder cannot locate an edge: "the window is 0.75" was a statement
  about the ladder. This run re-cut the axis at **0.05 resolution** (15 rungs, 0.30..1.00) x idea
  702's own 11 n rungs on three panels: **495 cells, every one published.**

  **(1) THE EDGES, AS NUMBERS.** BSTK100 / FULL, 677's interpolated leg convention (g_min = the
  CAGR floor's crossing, g_max = the DD cap's, W = g_max - g_min): **g_min runs 0.4664 (n = 5) ->
  0.7716 (n = 75) and is UNREACHABLE at n = 100; g_max runs 0.6818 -> 0.9998**, right-censored at
  1.00 for n = 100. Both edges slide RIGHT, monotonically, with n, on **3 of 3 panels**, and
  **0 of 99** (panel, window, n) rows has a non-contiguous 4b pass set, so the interpolation is
  legitimate everywhere it was used. **The window is not a gross. It is an (n, g) ray.**

  **(2) 702's "FIVE OF SIX AT EXACTLY 0.75" IS A GRID ARTEFACT.** At 0.05 the modal passing rung
  on BSTK100 is **0.70** (6 of 11 n rungs), not 0.75 (4 of 11), and the pass mass spans
  **0.55..0.95**. 0.70 was simply not on 702's ladder.

  **(3) THE REPLAY IS EXACT WHERE IT CAN BE, AND ONE COMMITTED CLAIM BREAKS.** Re-read at 702's own
  three rungs this tape gives **0/11 at 0.50, 4/11 at 0.75, 0/11 at 1.00 = 4/33** — precisely 702's
  committed NATIVE-CALENDAR count (its 6/33 headline was on idea 694's 2010-start calendar; this is
  the 2008 native tape). The headline cell replays to **max|d| = 1.3e-03**. But 702's CAGR-floor
  claim — "every g = 0.50 cell tops out at 9.51%" — is **CALENDAR-SPECIFIC and fails here**: the
  best g = 0.50 cell reaches **11.34%** and 1 of 11 clears the floor. It is recorded as **gate G2a
  FAIL**, which is the finding, not a defect. 702's DD-cap claim replicates exactly (**9/9** g = 1.00
  cells at n <= 60 fail the DD leg).

  **(4) AGAINST IDEA 677 — A SCOPE CORRECTION, NOT A CONTRADICTION.** 677 committed a gate-book
  median **W = -0.0523** with `W >= 0` in 76/180 = **0.422**, i.e. the typical book has an EMPTY 4b
  window. On CAND-n this run reads **median W = +0.1709** (BSTK100 FULL), **+0.1564** pooled over
  three panels, `W >= 0` in **28/33 = 0.848** (OOS +0.1400, 29/33). These are DIFFERENT BOOK
  CORPORA, so 677's reading is a property of its 192 gate books, not of the gross axis, and should
  be quoted with its corpus from now on. The window's LOCATION is panel-dependent (median W:
  BSTK100 +0.1709, B136 +0.1210, U56 +0.2187); its SHAPE — the monotone right-slide in n — is not.

  **(5) PATH 4a IS 0 OF 165 ON BSTK100 AND 0 OF 495 OVERALL**, confirming 702's 0/33. CAND-n never
  beats the live RULES v2 book on both halves at any gross. This family is a 4b story or nothing.

  **(6) RULE 8 — ONE KEEP-4b CANDIDATE, AND CHOOSING THE WINDOW BEATS CHOOSING THE CELL.** Dials fit
  on warm-up..2016-12-31 only, 2017-2026 read ONCE, four choosers. **C_MIDWIN** — the MIDPOINT of the
  IS leg-window at the IS-best n — lands on **BSTK100 CAND-75 @ g = 0.85**: IS 11.97% / 1.1311 /
  -11.28% (4b PASS) -> FULL 11.67% / **1.1123** / -17.35% (4b PASS, halves 1.2834/0.9485) -> **OOS
  11.42% / 1.0966 / -17.35% (4b PASS, halves 1.3050/0.8489)**, against SPY OOS 15.26% / 0.8739 /
  -33.72% and RULES v2 OOS 8.73% / 1.1215 / -12.96%. Turnover 5.47x/yr, charged; realised gross
  0.7229 (n = 75 on 100 names de-grosses the book by 0.13 on its own).

  **THE HONEST LIMIT, STATED AS LOUDLY AS THE PASS.** It is **1 of 3 choosers**: C_SHARPE and C_4b
  both take **(n = 75, g = 1.00)**, which **FAILS 4b OOS** on the DD leg. And **0 of 3 choosers on
  any panel beat RULES v2's OOS Sharpe**. The candidate clears the capital bar while staying worse
  than the live book on Sharpe — which is what path 4b was added on 2026-09-04 to allow, and exactly
  why it must not be read as a 4a result. **NOT proposed for enactment**; PROTOCOL rule 6 gives the
  Sunday review that call, and the exact RULES wording is line 10 of the memo.

  **NO LEVERAGE (rule 2):** the ladder stops at g = 1.00 where 677 swept to 1.50; a g_max not reached
  by 1.00 is reported RIGHT-CENSORED, never extrapolated. **Survivorship (rule 9):** BSTK100 / B136 /
  U56 are current-constituent lists carried back to 2008 — every level is an UPPER BOUND; what
  survives is the edges' LOCATION on the gross axis and the cross-panel comparison. **Gates 12/13**,
  the one FAIL being G2a above. Script
  `research/backtests/2026-09-19_is-the-4b-GROSS-WINDOW-on-BSTK100-the-same-window-idea-677-measured_cloud.py`.

## 2026-09-19 — idea 1547 (lane cloud, run 7): DOES THE SHY SLEEVE'S 4a PASS SURVIVE A RATE-REGIME SPLIT? **ANSWERED — THE CREDIT IS NOT A ZIRP ARTEFACT, IT IS 2.5x LARGER AFTER THE FIRST HIKE. KEEP-4a CONFIRMATION (era-robust), RESTATEMENT OF THE COMMITTED "+0.50 pp", NO NEW BOOK, NO RULES CHANGE ENACTED.**

  **THE DOUBT THIS CLOSES.** Ideas 1358 / 1498 / 1555 all credit the band's idle NAV at SHY's
  realised TOTAL return and publish the result as a property of the RULE. But SHY is not a rate:
  it is a 1-3y Treasury ETF marked to market over a tape with two monetary regimes glued together
  — ~0 carry to 2022-03-15, 0.25% -> 5.33% after, with a capital loss on the way. A credit
  measured over both at once is an average of a free lunch and a loss.

  **THE SPLIT.** ERA_ZIRP = start..2022-03-15, ERA_HIKE = 2022-03-16..end. 2022-03-16 is the
  FOMC's first hike of the 2022-23 cycle — a CALENDAR fact chosen before any return was read, and
  NOT one of the run's two tuned dials. Dials: F {0.00, 0.25, 0.50, 0.75, 1.00} (fraction of idle
  NAV in SHY) x G {0.50, 0.60, 0.75, 0.90, 1.00} (gross). Frames (reported, not tuned): LIVE
  (`baseline.rules_v2_weights`) and INC (the frozen 2026-09-04 incumbent, N = 20, H = 126). Three
  panels. **150 cells, every one published.** Because the rule-8 OOS window STRADDLES the break,
  OOS is also read split at the same date.

  **(1) OUTCOME (b), NOT (a) — THE CREDIT IS BIGGER AT TODAY'S RATES.** Anchor cell (U56/LIVE,
  G = 0.75, F = 1.00) against its own 0%-cash twin: **dCAGR +0.36 pp/yr in ERA_ZIRP, +0.91 pp/yr
  in ERA_HIKE**, full-sample +0.50 pp. Over all 120 SHY cells: **+0.196 pp -> +0.553 pp**. SHY's
  own CAGR is **0.91% ZIRP / 2.48% HIKE**; realised mean idle share 0.372 / 0.400. The credit
  identity `F x mean_idle x r_SHY` reconciles: predicted +0.212 / +0.620 against realised
  +0.196 / +0.553, mean residual **-0.017 / -0.068 pp** (max |resid| 0.486 pp).

  **(2) OUTCOME (d) FIRES — "+0.50 pp/yr" IS NOW A RETIRED FORM.** It is the length-weighted
  average of two numbers 2.5x apart, and the shorter, higher era is the one that describes the
  rate environment the book would actually run in. Every future quotation of the sleeve credit
  states its era or states both.

  **(3) 4a SURVIVES ERA_ZIRP OUTRIGHT AND IS NOT UNIFORM INSIDE ERA_HIKE.** LIVE-frame SHY cells
  clear 4a **38/60 in ERA_ZIRP and 30/60 in ERA_HIKE** (INC frame 0/60 in both, unchanged from the
  record). The anchor passes ERA_ZIRP (halves **1.2210 / 1.2124** vs live 1.1701 / 1.1482) and
  **fails ERA_HIKE on the FIRST half alone** (**1.3346** vs live 1.3518) while its second half is
  the **largest win on the whole tape** (**1.5116** vs 1.3372). The failure is **monotone in F** —
  4a in ERA_HIKE is True at F = 0.25 / 0.50 and False at F = 0.75 / 1.00 — and it is exactly the
  duration risk the record already flagged: SHY's own 2022 mark-to-market loss, paid in full and
  then recovered. ERA_HIKE is 4.5y, so its halves are ~2.2y: **a WEAK test, stated as such, and
  not a KILL.**

  **(4) RULE 8 — WITH GROSS FROZEN, THE CHOOSER FINDS THE SLEEVE FOR THE FIRST TIME IN THE
  RECORD.** Restricting the same grid to the live G = 0.75 makes F the only dial: the IS-Sharpe
  chooser picks **F = 1.00 on 6 of 6 panel-frames** and **beats doing nothing OOS 6 of 6** — mean
  dOOS Sharpe **+0.0637**, mean dOOS CAGR **+0.643 pp**, and positive in **both** OOS eras
  (+0.0500 ZIRP, +0.0810 HIKE). Ideas 1358 and 1555 both concluded the axis was a KILL as a dial;
  this run shows those failures were their grids' **IEF / TLT decoys**, not an unlearnable F.
  **On the full two-dial grid the confounding returns**: C_SHARPE picks (G = 0.50, F = 1.00) 6/6
  for +0.1385 of Sharpe and **-2.37 pp of CAGR** — the de-gross ray, found for the ninth time;
  C_CAGR picks F = 1.00 at 5/6 for +0.0407 / +0.575 pp. **GROSS remains the dial that must not be
  tuned; F is the dial that may be.**

  **(5) 4b UNMOVED.** The anchor still fails the CAGR floor in both eras (9.12% full vs SPY's
  10.59% bar; OOS 10.14% vs 10.68%). 36/150 cells clear 4b full, all already-known high-gross
  books. This run moves no 4b verdict and proposes no rule change — PROTOCOL rule 6 gives the
  Sunday review that call. The exact RULES wording, if it is ever enacted, is line 10 of the memo.

  **GATES 15/15**, including G1 F = 0 invariance at **0.000e+00**, G2 replay of
  `baseline.compare`'s RULES v2 row at **1.7e-17**, and G3 replay of ideas 1498/1555's committed
  anchor (9.12% / 1.2675 / -11.48%) at **max|d| = 2.69e-05**. Survivorship (rule 9): U56 / B136
  current-constituent lists, SMALL a current sub-$2B screen (665 names kept of 719 priced; the
  mandated `max_1d_move >= 1.0` filter drops 54) carried back to 2010 — every absolute level is an
  UPPER BOUND; the SHY-vs-cash and era contrasts share one construction and survive it.
  Script `research/backtests/2026-09-19_does-the-SHY-SLEEVE-s-4a-PASS-SURVIVE-a-RATE-REGIME-SPLIT_cloud.py`.

## 2026-09-19 — idea 1555 (lane B): WHERE SHOULD GATED-OUT WEIGHT GO? **ANSWERED — INTO SHY, AND THE COMPETING FIX IS KILLED. KEEP-4a CONFIRMATION (U56 + B136 / LIVE, rule-8 clean as REALISM), KILL FOR THE DIAL, KILL FOR IDEA 1454's ABOLITION. NO NEW BOOK, NO RULES CHANGE ENACTED.**

  **THE DEFECT THIS CLOSES.** RULES v2 clause 2 sends band-gated weight to CASH at 0.00%/yr and
  "never re-spreads" it. That destination was never chosen — it is what the first implementation
  happened to do — and TWO INCOMPATIBLE FIXES for it stood in the record, filed four hours apart
  and never raced: idea **1454** (the live book fails 4b on the CAGR FLOOR ALONE, so ABOLISH the
  cash leg, G = 1.00) and ideas **1358 / 1498** (CREDIT the cash leg with SHY, the first device in
  twelve runs to clear path 4a at all). They cannot both be right. This run puts both — and five
  other destinations — on the same tape at IDENTICAL selection and IDENTICAL 100% of NAV.

  **CONSTRUCTION.** DEST {CASH, SHY, IEF, TLT, GLD, SPY, RESPREAD} x F {0.00, 0.25, 0.50, 0.75,
  1.00}, the two and only tuned dials. **GROSS IS FROZEN at G = 0.75** (the live value and the
  2026-09-04 anchor value) — 1498 already swept it and sweeping it again would be a third
  parameter. Frames (reported, not dials): **LIVE** = `baseline.rules_v2_weights`; **INC** = the
  frozen 2026-09-04 incumbent (N = 20, H = 126). Three panels. **210 cells, every one published.**
  RESPREAD is not an asset: the gated-out weight is re-spread pro rata over the names still inside
  the band, which at F = 1.00 IS idea 1454's abolition made conditional; an empty band leaves the
  book in 0% cash, stated not glossed. Every sleeve's returns come from the SAME reference tape on
  every panel, so the destination contrast is not confounded by which panel prices the sleeve.

  **(1) THE FRAMING CONTROL — 1498's READING SURVIVES.** 1358's ladder (SHY / IEF / TLT) was all
  bonds, so it could not distinguish "cash earns something" from "the band under-deploys". Adding
  an EQUITY sleeve does. **SPY clears path 4a at 0 of 30 cells.** On U56/LIVE it buys **+8.27 pp/yr
  of CAGR (8.51% -> 16.78%)** and pays **0.1516 of Sharpe and 18.24 pp of drawdown** for it,
  monotone in F at 4 of 4 rungs (Sharpe 1.2011 / 1.1788 / 1.1263 / 1.0764 / 1.0350). The band's
  de-gross is buying REAL risk reduction, and only a LOW-VOL residual keeps it. 1498's headline is
  therefore NOT a disguised under-deployment result.

  **(2) IDEA 1454's FIX IS KILLED OUTRIGHT BY IDEA 1498's.** RESPREAD at F = 1.00 against SHY at
  F = 1.00, same names, same days: **loses on Sharpe at 6 of 6 panel-frames (mean -0.0630 full,
  -0.0725 OOS)**, **loses on MaxDD at 6 of 6 (mean -12.20 pp DEEPER)**, and wins only on CAGR
  (6 of 6, +5.39 pp). U56/LIVE turnover goes **1.77 -> 5.68x/yr**. It is the de-gross ray the
  record has re-found eight times, paid for at full price. **1454's proposed G = 1.00 should not
  be enacted.**

  **(3) PATH 4a — 10 of 210 FULL, 8 FULL *AND* OOS, AND EVERY ONE OF THE 8 IS SHY ON THE LIVE
  FRAME.** All four F rungs on U56 **and** all four on B136, so the pass is a WHOLE LADDER, not a
  corner: U56/LIVE Sharpe 1.2190 / 1.2361 / 1.2523 / 1.2675 and MaxDD -11.91% / -11.77% / -11.63%
  / -11.48%, monotone in F on Sharpe, CAGR **and** drawdown at once. Best cell **U56/LIVE SHY
  F = 1.00: full 9.12% / 1.2675 / -11.48%, halves 1.278 / 1.264** against live 1.228 / 1.181, **OOS
  10.14% / 1.3560 / -11.48%** against live OOS 1.2769; turnover 1.77 -> 2.80x/yr, charged. **This
  is idea 1498's standing candidate, not a new one** — it is replayed here to the committed decimal
  (G3). **4a at F = 0.00 is 0 of 42**, all seven destinations bit-identical there (G1 = 0.000e+00).
  Mean dSharpe vs the cash twin by destination: **GLD +0.0715, IEF +0.0504, SHY +0.0327, SPY
  -0.0001, RESPREAD -0.0028, TLT -0.0242.**

  **(4) AS A TUNED DIAL THE AXIS IS A KILL, REPRODUCING 1358 ON AN INDEPENDENT GRID.** Dials fit on
  warm-up..2016-12-31 only, 2017-2026 read ONCE. **C_SHARPE picks IEF x3 and TLT x3 and NEVER finds
  SHY** — mean OOS dSharpe **-0.0274** against doing nothing, beats it **1 of 6**. **C_CAGR**
  picks TLT x3 / RESPREAD x2 / CASH x1 — **-0.0699, 0 of 6**. 1358 reached the same conclusion from
  a (SLEEVE, GROSS) grid; this run reaches it from a (DESTINATION, FRACTION) grid at frozen gross,
  so the failure is the chooser's, not the parameterisation's. The **ex-post best 4b cell of all
  210** — U56/LIVE **GLD F = 0.50**, full 11.51% / 1.2634 / -13.70%, OOS 13.26% / **1.4204** /
  -13.70% — is reached by NO chooser and clears 4a at 0 of 30. **H_HINDSIGHT fires again.**

  **(5) PATH 4b.** 40 of 210 full and 40 full AND OOS, **none of them a new book**: U56/INC SHY
  inherits the 2026-09-04 candidate's 5 passes, and the GLD / IEF / TLT passes are the hindsight
  cells of (4). The LIVE-frame book still fails 4b on the CAGR floor at every destination that does
  not buy it with beta — exactly what 1454 and 1498 found, now confirmed against five more
  destinations.

  **(6) WHAT THE BOOK ACTUALLY IS.** RULES v2's realised mean gross, published not asserted (G8c):
  **U56 0.5328 / B136 0.5322 / SMALL 0.4051**. The live rules leave nearly HALF of NAV idle, which
  is the only reason the destination matters at all. At F = 1.00 the 4a candidate holds a mean
  **46.7% of NAV in short Treasuries** — a half-bond book whose 4a win is **DIVERSIFICATION, NOT
  ALPHA** (CAGR +0.50 pp; vol falls).

  **THE HONEST LIMITS.** (a) There is **no zero-duration instrument in the committed cache** (no
  BIL, no SHV): SHY is the cheapest proxy available and is marked to market — own profile FULL
  1.31% / 0.958 / **-5.71%**, IS 0.81% / -1.08%, OOS 1.72% / -5.71%. Every "credit the cash" number
  in this record is optimistic for the ZIRP years and carries genuine duration risk afterwards.
  (b) The 4a pass is **LIVE frame and large-cap only**: 0 of 30 on SMALL, 0 of 30 on INC. (c) GLD
  beats SHY on Sharpe at F = 0.25 (1.2770 vs 1.2675) and still fails 4a on drawdown.

  **GATES 8/8**: G0 samples 18.7y / 18.7y / 16.7y (rule 1); **G1 destination invariance at F = 0,
  0.000e+00** over 6 dests x 6 panel-frames; **G2 LIVE/(CASH, 0.00) reproduces
  `baseline.rules_v2_weights` to 1.249e-16** on all three panels; **G3 U56 SHY F = 1.00 reproduces
  idea 1498's two committed cells exactly** (LIVE 9.12% / 1.2675 / -11.48%, INC 16.16% / 1.1787 /
  -18.88%); G4 no leverage (max deployed 1.000000000000); G5 exactly two tuned parameters; G6 no
  chooser input reads a row on or after 2017-01-01, tested by refit not asserted; G7 all 210 cells
  published. G8 publishes every sleeve's standalone profile and RESPREAD's realised mean gross
  (1.0000 at F = 1.00 on all six panel-frames).

  **SURVIVORSHIP (rule 9).** U56 / B136 are CURRENT-constituent lists and SMALL a CURRENT sub-$2B
  screen carried back to 2010; every absolute level is an UPPER BOUND. The headlines are CONTRASTS
  between destinations over the SAME names on the SAME days, so they are first-order immune; the
  4a / 4b pass counts are not.

  **VERDICT. KEEP-4a CONFIRMATION of idea 1498's candidate (U56 + B136 / LIVE, SHY), now carrying
  the equity control it lacked; KILL for idea 1454's abolition; KILL for the destination as a tuned
  dial (rule 8). Enact the residual instrument as REALISM with SHY FIXED, never as a knob.**
  Memo `research/backtests/2026-09-19_where-should-gated-out-weight-go_B.memo.md`. **No RULES
  change:** RULES.md, PROTOCOL.md, scan.py, bot.py and baseline.py untouched (rule 6 reserves
  enactment for the Sunday review).

## 2026-09-19 — idea 1511 (lane cloud): does a DOWNSIDE-ONLY VOLATILITY GATE beat the incumbent's TWO-SIDED vol20? **ANSWERED — NO, ON EVERY ARM, AND THE PREMISE IS FALSE BEFORE THE GATE STATISTIC IS EVEN CHANGED. KILL. ONE METHOD FINDING THAT INVALIDATES A WHOLE CLASS OF DRAWDOWN CLAIMS. NO RULES CHANGE PROPOSED.**

  **THE FRAME.**  Four gate statistics on the frozen 2026-09-04 incumbent: **VOL** (its own
  two-sided std, the control), **SEMI0** (downside semi-deviation about zero), **SEMIM** (about the
  window mean) and **UPM** (ABOVE the window mean — **the placebo**).  SEMIM and UPM are an EXACT
  decomposition of the control: gate **G10 asserts SEMIM^2 + UPM^2 = VOL^2 * (w-1)/w pointwise to
  2.8e-14** (the factor is pandas' ddof=1 in the INCUMBENT'S own rolling std, which VOL must keep —
  it is why G2 is bit-identical).  Two dials: window w {10, 20, 40, 60} and target pass rate
  q {0.70, 0.80, 0.90, p*, 1.00}, every threshold the q-quantile of ITS OWN statistic over
  IN-SAMPLE priced cells only, applied unchanged to 2017-2026.  **80 cells per panel, 240 in all,
  every one published.**  All **11 gates pass**: G1 replays the committed U56 anchor to
  **3.7e-05**, G2 recovers threshold **exactly 0.600000** and is **bit-identical (0.000e+00)**,
  G8 matches every pass rate to **3e-05**.

  **(0) THE PREMISE IS FALSE.**  The incumbent's own pass rate p* — the IS share of priced
  name-days with vol20 < 0.60 — is **96.68% (U56), 96.84% (B136), 88.13% (SMALL)**.  The screen
  this idea set out to improve excludes **3.3% / 3.2% / 11.9%** of name-days.  Removing it
  **entirely** costs U56 **0.0176 of Sharpe at t -0.37** while ADDING 0.08 pp/yr of CAGR, and on
  SMALL it **IMPROVES** Sharpe by **+0.1075** and drawdown by **+4.51 pp**.  A dial that barely
  turns cannot be improved by relabelling it.

  **(1) THE DRAWDOWN LEG DOES NOT WIDEN — B1 FAIL.**  Mean SEMI0 dMaxDD against the matched VOL
  control: **U56 +0.61 pp, B136 +0.74 pp** against a pre-registered +1.0 pp bar.  SEMIM is WORSE
  than the control on both (**-0.39 / -0.13 pp**).  SMALL's +3.00 pp is bought with -0.0099 of
  Sharpe and -0.38 pp/yr of CAGR on the panel where nothing passes 4b at all.

  **(2) THE PLACEBO KILLS THE STORY.**  Screening on UPSIDE dispersion does what screening on
  DOWNSIDE dispersion does.  Mean dMaxDD vs control: U56 **downside +0.11 pp vs upside +0.25 pp
  (the PLACEBO WINS)**, B136 +0.31 vs +0.12, SMALL +1.64 vs +0.61.  Mean dSharpe: U56 **+0.0015 vs
  +0.0020 (placebo wins again)**, B136 -0.0020 vs -0.0132, SMALL **-0.0099 vs +0.0023 (placebo
  wins)**.  What little these gates do, they do by being a dispersion screen at a given pass rate —
  not by which tail they read.

  **(3) THE METHOD FINDING — THE BINDING 4b DRAWDOWN LEG IS NOT MEASURABLE AT THIS SAMPLE LENGTH.**
  **0 of 240 cells reach |t| > 2 on dMaxDD** (max |t| anywhere **1.72**), and the paired
  circular-block bootstrap SE of the drawdown contrast averages **2.93 pp — 2.7x the anchor's
  ENTIRE 1.10 pp 4b margin** (-19.13% against a -20.23% cap).  Realised MaxDD spans **4.66 pp
  (U56) / 8.63 pp (B136) / 8.94 pp (SMALL)** across each panel's 80 cells.  **Any committed claim
  that a device MOVED the binding 4b drawdown leg by less than ~3 pp is inside its own SE and is
  not a finding.**  Ideas 1409 and 1515 each found a CONVENTION that swamps this leg; this run
  finds the leg is **unresolvable in principle** at 16.7 years, whatever the dial.  Filed as idea
  1542, with the constructive half attached (is there a drawdown-path statistic whose contrast SE
  can adjudicate a 1 pp move?).

  **(4) 5 OF THE 6 RESOLVED CELLS RUN THE WRONG WAY.**  Of 240 cells, six reach |t| > 2 on dSharpe
  and five are NEGATIVE (U56 VOL/w10 -0.0852, VOL/w40 -0.1091, **SEMIM/w20 -0.0775 at t -2.84**,
  UPM/w40 -0.1132 and -0.0899); the single positive (B136 SEMIM/w10/q0.90, +0.0959, t +2.26) does
  not survive rule 8.

  **(5) BOTH KEEP PATHS.**  **4a 0 of 240 full and 0 of 240 OOS** — another consecutive 4a zero.
  **4b 59 full / 58 OOS / 58 BOTH**: U56 43 of 80 (**UPM the PLACEBO produces the most, 13 of 20**,
  vs VOL 10 / SEMI0 11 / SEMIM 9), B136 16 of 80, **SMALL 0 of 80**.  DD is the binding leg on both
  surviving panels (U56 43/80, B136 17/80) while H1, H2 and the CAGR floor pass 80/80 on U56.
  **Sorted by OOS Sharpe the best 4b-BOTH cell in all 240 IS the frozen incumbent (1.1857); the
  best challenger is UPM/w60/q0.80 at 1.1832 — the placebo.**

  **(6) RULE 8 — B3 FAILS ON 3 OF 3 PANELS.**  Both dials AND every threshold fitted on
  warm-up..2016-12-31.  The downside-only chooser picks U56 SEMIM/w10/q0.80 -> OOS
  **14.88% / 1.0937 / -21.51%** vs the anchor's **17.32% / 1.1857 / -19.13%**; B136 SEMIM/w20/q0.80
  -> **13.19% / 0.8859 / -22.63%** vs **16.19% / 1.0180 / -20.74%**; SMALL SEMI0/w10/q0.70 ->
  **5.24% / 0.3790 / -33.14%** vs **6.70% / 0.4398 / -36.51%**.  **It loses OOS Sharpe 3 of 3 and
  OOS CAGR 3 of 3, by 2.44 / 3.00 / 1.46 pp/yr.**  Doing nothing wins.

  Script `research/backtests/2026-09-19_downside-only-volatility-gate_cloud.py`; `.grid.csv`
  (240 cells), `.matched.csv`, `.walkforward.csv`, `.gates.csv`, `.log.txt`, `.result.md`.
  SURVIVORSHIP (rule 9): U56/B136 current-constituent lists, SMALL a current sub-$2B screen carried
  back to 2010 (the protocol's max_1d_move >= 1.0 filter applied), so every absolute level is an
  UPPER BOUND — and the bias runs AGAINST a downside screen, since a survivor's drawdown was by
  selection one it recovered from.

## 2026-09-19 — idea 1530 (lane cloud): is SCALE vs COMPOSITION the RIGHT TAXONOMY for every LADDER the record owns? **ANSWERED — NO, AND THE REFUTATION IS DOUBLE-SIDED. KILL FOR CAPITAL. ONE CONSTRUCTIVE RESIDUE AND ONE METHOD FINDING. NO RULES CHANGE PROPOSED.**

  **WHY THIS IDEA.**  Idea 1509 found that a two-rung capital blend can differ from a single rung
  only when the two rungs HOLD DIFFERENT THINGS, and verified it on exactly TWO ladders: gross
  (SCALE) and min-hold (COMPOSITION).  Two ladders is not a taxonomy.  If holdings overlap really
  were a sufficient statistic, no ladder in the record would ever need re-cutting twice.

  **THE FRAME.**  8 ladders off the frozen 2026-09-04 incumbent, each moving ONE dial and nothing
  else: L_G gross, L_T vol target, L_S trailing-equity stop (**pre-registered SCALE**); L_N, L_H
  min-hold, L_C cadence, L_V MAXVOL, L_B MA band (**pre-registered COMPOSITION**).  34 rungs, 26
  adjacent pairs, 3 blend weights -> **112 cells per panel, 336 in all on U56 / B136 / SMALL, every
  one published**.  Two dials: blend weight lambda {0.25, 0.50, 0.75} and overlap statistic
  {OV_HOLD composition-only, OV_CAP capital-inclusive}.  All **10 gates pass**; G1 replays the
  committed anchor to **3.7e-05** and G2 shows it **bit-identical (0.000e+00)** on all 8 ladders.

  **(1) 1509'S MECHANISM REPLAYS EXACTLY.**  G7: the lambda-blend of gross 0.50 and 1.00 equals the
  single gross rung at the blended exposure to **|dSharpe| 0.000e+00**.  L_G max |D| **0.0002**,
  L_T max |D| **0.0031**.  Two SCALE ladders, confirmed.

  **(2) AND THEN THE COMPOSITION SIDE TURNS OUT TO BE EMPTY.**  D = Sharpe(blend) - the
  lambda-weighted rung Sharpes never becomes material on any pre-registered COMPOSITION ladder:
  max |D| **0.0074** (L_B), **0.0165** (L_N, L_V), **0.0249** (L_C), **0.0255** (L_H).  **93% of
  the 69 non-stop pairs sit below 0.02.**  The pre-registered label agrees on **26 of 78 pairs
  (33.3%)**, and all 26 are SCALE labels.

  **(3) THE ONE LADDER THAT DOES OPEN A GAP WAS PRE-REGISTERED AS SCALE.**  L_S (trailing stop) has
  OV_HOLD **1.0000** — whenever both rungs are invested they hold IDENTICAL portfolios — yet mean D
  **+0.1247**, max **+0.5421** (B136 0.15 -> 0.10: Sharpe -0.3802 and 0.8374 blend to 0.7707).
  **Overlap does not even ORDER the gaps**: the lowest-overlap pair in the run (SMALL L_C M -> Q,
  OV_HOLD **0.2915**) opens a gap 33x SMALLER than an overlap-1.0000 stop pair.

  **(4) ALL THREE PRE-REGISTERED SUFFICIENCY BARS FAIL, TWICE OVER.**  D ~ (1 - OV_HOLD): R^2
  **0.0154**, ladder identity adds **+0.3104**, L_S residual **t +4.30**.  D ~ (1 - OV_CAP): R^2
  **0.1117**, **+0.3326**, **t +4.65**.  S1 (R^2 >= 0.80), S2 (dR^2 < 0.05) and S3 (no ladder
  |t| > 2) all FAIL on both statistics.

  **(5) RULE 8 ON THE TAXONOMY: THE BINARY CUT IS WORSE THAN ASSUMING EVERY LADDER IS SCALE.**
  theta chosen on warm-up..2016 gaps only.  OV_HOLD: IS 93.6% (baseline 91.0%) -> **OOS 87.2%
  against an 89.7% majority-class baseline**; OV_CAP: IS 96.2% -> **OOS 82.1%**.  Used as a
  classifier the taxonomy DESTROYS information.

  **(6) THE CONSTRUCTIVE RESIDUE (POST-HOC, LABELLED AS SUCH): THE MISSING AXIS IS EXPOSURE STATE.**
  OV_HOLD is blind by construction to days when exactly one rung is flat, and L_S is the only
  ladder that has any (flat_one **0.3190** vs **0.0000-0.0015** everywhere else).  Adding flat_one:
  **R^2 0.0154 -> 0.6094**, ladder identity **+0.3104 -> +0.0053**, worst ladder **t +4.30 -> -0.49**.
  **Two numbers make ladder identity redundant; one does not.**  R^2 0.61 is still short of the
  0.80 bar and the second regressor is fitted on ONE ladder's variation, so this is a hypothesis,
  filed as idea 1538, not a finding.

  **(7) METHOD FINDING — THE RECORD'S NAIVE BLEND CHARGE UNDER-COSTS A REAL BLEND.**  The gate
  premise "netted <= naive" is **FALSE** (222 of 234 blends violate it) because the naive
  lambda-weighted charge omits the cost of RESTORING the capital split.  The correct bound,
  netted <= naive + split-restoration, passes **0 of 234**.  A daily constant-mix blend spends
  **0.57 bp/yr** on restoration and costs **+0.21 bp/yr MORE** than the naive ruler says:
  cross-sleeve netting saves LESS than restoration costs.  Small, and of the opposite sign to the
  one a blend ruler is usually assumed to have.

  **(8) BOTH KEEP PATHS.**  **4a 0 of 336 full and 0 of 336 OOS** — another consecutive 4a zero.
  **4b 76 full / 73 OOS / 70 BOTH of 336**: U56 53 of 112 (all INHERITED from the anchor, which
  passes both windows), B136 17 of 112 (all CREATED by de-gross devices, 10 on L_T alone, the B136
  anchor itself failing at -20.74% against a -20.23% cap), SMALL 0 of 112.  **DD is the binding leg
  everywhere.**  The one literal candidate, U56 L_T = 0.15 (a 15% vol target on the incumbent),
  is full **15.01% / 1.1806 / -16.61%** and OOS **15.99% / 1.2048 / -16.61%** — it beats the anchor
  on Sharpe and cuts 2.52 pp of drawdown, but by **+0.0192 of Sharpe at t +0.39** (UNRESOLVED) while
  giving up **1.33 pp/yr of OOS CAGR**.  Rejected: another de-gross-shaped near-miss.

  **(9) RULE 8 CAPITAL ARM.**  U56 picks L_V = 0.30 and **LOSES** (OOS 1.0163 vs anchor 1.1857,
  t -1.91); B136 picks L_B = 0.10 and wins (1.1502 vs 1.0180, t +1.31); SMALL picks L_H = 252 and
  wins (0.5935 vs 0.4398, t +0.95).  Mean 0.9200 vs 0.8812 for doing nothing — but the one panel it
  loses on is the ONLY panel where the anchor is a 4b passer, and no panel resolves at |t| > 2.
  **Doing nothing remains unbeaten where it matters.**

  Script `research/backtests/2026-09-19_scale-vs-composition-ladder-taxonomy_cloud.py`;
  `.grid.csv` (336 cells), `.pairs.csv` (78 pairs x 3 lambdas), `.fit.csv`, `.posthoc_fit.csv`,
  `.class.csv`, `.rule8_taxonomy.csv`, `.walkforward.csv`, `.gates.csv`, `.log.txt`,
  `.result.md`.  SURVIVORSHIP (rule 9): U56/B136 current-constituent lists, SMALL a current
  sub-$2B screen carried back to 2010 (the protocol's max_1d_move >= 1.0 filter applied), so every
  absolute level is an UPPER BOUND; the run reads CONTRASTS between books over the same names on
  the same days, which the bias cannot manufacture.

## 2026-09-19 — idea 1515 (lane B): does WINSORISING the MOMENTUM LEGS against SINGLE-DAY JUMPS change which names the incumbent holds? **ANSWERED — YES ON THE HOLDINGS, NO ON THE MONEY. KILL FOR CAPITAL. ONE METHOD FINDING: A SECOND UNDECLARED CONVENTION SWAMPS THE ONLY BINDING 4b LEG. NO RULES CHANGE PROPOSED.**

  **WHY THIS IDEA.**  The standing 2026-09-04 KEEP-4b incumbent ranks on three RAW CUMULATIVE
  RETURN legs — (skip 21, look 252), (0, 126), (0, 63).  A cumulative return is a product of daily
  returns, so ONE gap day enters every leg spanning it at full weight and can carry a name into the
  top 20 on a single print.  Nothing in this record had asked whether the incumbent's holdings are
  being SET by such days.

  **THE FRAME.**  Two dials and no more: CLIP c {1.5, 2.0, 2.5, 3.0, 4.0, inf} x SIGMA WINDOW w
  {20, 60, 126, 252}, where c = inf IS the frozen incumbent at every window.  **24 cells per panel,
  72 in all, every one published** in the .grid.csv.  ONLY the three ranking legs see the clipped
  tape; the 200d MA gate, the vol20 screen and all REALISED P&L are the real tape — a book that
  traded a clipped tape would be marking itself to a price that does not exist.  sigma_t is a
  rolling std through t-1, so the clip on day t reads only days strictly before it (G7 replays a
  truncated tape bit-identically).  All 10 gates pass; G1 replays the committed 2026-09-04 U56
  anchor (15.80% / 1.1537 / -19.13% full; 17.32% / 1.1857 / -19.13% OOS) to **3.7e-05**.

  **(1) THE PREMISE IS CONFIRMED, AND LARGER THAN EXPECTED.**  Clipping only **0.53%-14.54% of
  days** changes the held set at **86.1%-100.0% of rebalances**; Jaccard against the incumbent
  falls to **0.465**; up to **54.3% of name-days** change.  The incumbent's top-20 genuinely is
  jump-set.

  **(2) IT DOES NOT PAY, AND NOT ONE CELL RESOLVES.**  25 of 60 clipped books beat the frozen
  incumbent on full-sample Sharpe and 42 of 60 OOS, but **0 of 120 contrasts reach |t| > 2 in
  either direction** (max |t| anywhere **1.62**; paired circular-block bootstrap, 400 reps x 63-row
  blocks, seed 20260919, identical block starts).  Mean dSharpe **-0.0104**, mean dCAGR **-0.22
  pp/yr**.  As a capital device the clip is unresolved and therefore dead.

  **(3) THE DOSE-RESPONSE RUNS THE WRONG WAY, ON 3 OF 3 PANELS.**  The HIGH-reorder tercile has a
  LOWER mean dSharpe than the LOW-reorder tercile on U56 (**+0.0147 -> -0.0206**), B136 (**-0.0019
  -> -0.0165**) and SMALL (**-0.0067 -> -0.0638**) alike, and |dSharpe| rises with name-days
  changed at rho **+0.40 / +0.53 / +0.69**.  Pooled over 60 cells this is a real gradient even
  though no single cell carries it.  **The jump content of the three legs is NOT noise the ranking
  would be better off without** — removing it makes the book worse, monotonically in dose.  This is
  a finding against the idea's own hypothesis and is recorded as one.

  **(4) BOTH KEEP PATHS.**  **4a 0 of 72 — another consecutive 4a zero.  NO ORDINAL IS CLAIMED: lane cloud's idea 1523 landed its own 4a zero concurrently today and numbered it thirteenth, so the count is not well defined across lanes**, for the standing
  reason: a re-selection of the same eligible pool at the same gross cannot out-Sharpe the low-vol
  RULES v2 book in both halves while matching its -12.05% MaxDD.  **4b 14 full / 14 OOS / 14 BOTH
  of 72**: U56 8 of 24 (the frozen anchor passes; 4 of 20 clipped cells inherit it), **B136 6 of 24
  — all six CREATED by the clip, since the B136 anchor itself FAILS at -20.74% against a -20.23%
  cap** — SMALL 0 of 24.

  **(5) THE ONE LITERAL CANDIDATE, AND WHY IT IS REJECTED.**  B136, c = 3.0, w = 252, **rule-8
  selected**: full 15.90% / 1.0663 / -19.50% (halves 1.2906 / 0.8912), OOS 15.61% / 0.9959 /
  -19.50%; it passes 4b on BOTH windows where the anchor fails.  It is nonetheless **strictly worse
  than the anchor it perturbs** on OOS Sharpe (**-0.0220, t -0.62**) and OOS CAGR (**-0.58 pp/yr**).
  It passes on DRAWDOWN ALONE.

  **(6) AND THAT DRAWDOWN PASS IS A LOTTERY — THE METHOD FINDING.**  MaxDD across the 24 B136 cells
  spans **2.30 pp** (-21.80% .. -19.50%) around a cap at -20.23%; on U56 it spans **5.48 pp**
  (-24.46% .. -18.98%) against the anchor's ENTIRE **+1.10 pp** 4b margin; on SMALL **7.87 pp**.
  Every 4b verdict that moves in this run moves on the DD leg alone — the halves and the CAGR floor
  are decided identically at every clip on U56 and B136.  **This reproduces idea 1409's finding (the
  binding 4b leg is a LOOKBACK convention, 5.3173 pp span) on a SECOND, UNRELATED, NEVER-DECLARED
  convention: how much of a single day's return a leg is allowed to read.**  Two independent
  conventions now each swamp the only leg on which the standing incumbent's 4b pass rests.

  **(7) RULE 8** (dials fit on warm-up..2016-12-31, 2017-2026 read ONCE).  U56 picks c = 3.0,
  w = 60 -> OOS **18.15% / 1.2224 / -21.21%**, +0.0367 of Sharpe over the anchor at **t +0.68**, and
  **fails 4b_OOS on drawdown**.  B136 picks c = 3.0, w = 252 (item 5).  SMALL's unconstrained
  chooser **picks c = inf — no clip at all**.  Forced to clip, the chooser beats the anchor on OOS
  Sharpe at 2 of 3 panels and at |t| > 2 at **0 of 3**.  Comparands at every cell: RULES v2 live
  (U56 8.62% / 1.2011 / -12.05%) and SPY (15.12% / 0.8844 / -33.72%).

  SURVIVORSHIP (rule 9): U56 / B136 are current-constituent lists and SMALL a current sub-$2B
  screen carried back to 2010, so every absolute level is an upper bound.  Note the bias runs
  AGAINST the clip: a survivor's gap day is more likely to have been a real re-rating, which is one
  reading of (3).  Memo: `research/backtests/2026-09-19_winsorised-momentum-legs_B.MEMO.md`.

## 2026-09-19 — idea 1509 (lane C): should the record's DEVICE-vs-ANCHOR contrasts ALL be re-cut against a TWO-RUNG CAPITAL BLEND? **ANSWERED — NO, NOT AS A RECORD-WIDE RE-CUT. KILL. ONE CARVE-OUT PARKED: THE BLEND IS FREE ON RANK CLAIMS AND NOT ON LEVEL CLAIMS. NO RULES CHANGE PROPOSED.**

  **WHY THIS IDEA.**  1484 compared a turnover-capped book to the min-hold ladder AT MATCHED
  TURNOVER by blending the two BRACKETING RUNGS of the comparand's own dial — a capital split
  between two ladders, an IMPLEMENTABLE book and therefore a fairer anchor than any single rung.
  Every OTHER matched-X contrast in this record was cut against a SINGLE RUNG or an INTERPOLATED
  STATISTIC.  If the blend is the right ruler, ten runs of de-gross twins need re-reading.

  **THE CENSUS (mechanical, gate G13: every classification is a published regex over committed
  bytes).**  Across LEADERBOARD.md, CHANGELOG.md, every committed memo/result and every committed
  script docstring: **1,215 matched-X sentences.  8 (0.7%) name a BLEND.  1,207 (99.3%) name a
  single rung, an interpolated statistic, or nothing.**  Read as a LOWER BOUND on prevalence and
  nothing more — it counts sentences, not distinct claims, and an unstated anchor is counted
  UNSTATED, not miscut.

  **THE RE-CUT.**  45 device books per panel (STOP trailing-equity stop, MAGATE SPY-200d gate,
  VOLTGT vol target; DIAL 1 STRENGTH x DIAL 2 THRESHOLD) on U56 / B136 / SMALL — **135 books, every
  cell published** — each differenced against FOUR rulers (R_NEAR nearest rung, R_STAT interpolated
  statistic, R_BLEND two-rung capital blend, R_BLENDC the blend charged its OWN cross-sleeve
  turnover at 10 bps) on TWO anchor ladders (L_G gross, L_H min-hold) and THREE matching statistics
  (exposure, CAGR, turnover).  **432 contrasts, 337 bracketed, 95 unbracketed and published.**
  All 11 gates pass; G1 replays the committed 2026-09-04 U56 anchor to 3.7e-05.

  **(1) THE PRE-REGISTERED BAR WAS NOT MET.**  Written before any number was read: material only if
  >= 10% of biting contrasts on U56 AND B136 flip the SIGN of dSharpe or change their |t| > 2
  decision between R_NEAR and R_BLEND.  **Observed: 5.9% sign flips, 0.4% decision changes on 238
  bracketed contrasts.**

  **(2) THE MECHANISM, MEASURED RATHER THAN ASSERTED (gate G9).**  A blend differs from a rung ONLY
  IF THE TWO RUNGS HOLD DIFFERENT THINGS.  The gross ladder is a **SCALE** ladder — every rung holds
  the same names at the same relative weights — and on 27 real blends a two-rung gross blend and the
  single gross rung at the SAME realised exposure differ by at most **|dSharpe| 2.8e-05 and |dCAGR|
  6.1e-06**: **0 of 198 sign flips, 0 decision changes** on both L_G combos.  The min-hold ladder is
  a **COMPOSITION** ladder — which is exactly why 1484's blend mattered — and there the blend does
  move things: **11.1%** flips on X_TURN and **17.5%** on X_CAGR, but only **1 and 0** |t| > 2
  decision changes, and 14 of those 18 flips sit on contrasts whose dSharpe is ~0 under BOTH rulers,
  where a sign is not a finding.

  **(3) THE CARVE-OUT WORTH ADOPTING, AND THE ONLY THING HERE THAT CHANGES PRACTICE.**  Sharpe is
  scale-invariant, so rounding a matched-X anchor to the nearest rung is free on RANK claims (max
  |R_NEAR - R_BLEND| dSharpe **0.0004** on L_G).  **CAGR is not.**  The same rounding moves the
  LEVEL by up to **1.06 pp/yr on L_G and 2.01 pp/yr on L_H** — larger than the 4b CAGR-floor margins
  this record publishes (1498's razor-thin U56/INC G = 0.50 cell at **+0.07 pp**; the standing
  candidate at **+1.35 pp**).  **PARKED AS A REPORTING RULE: a committed CAGR- or MaxDD-LEVEL claim
  cut against a NEAREST RUNG should be re-cut against the blend or an exact continuous rung; rank
  claims need not be.**  Filed as idea 1526 to be censused and priced rather than adopted by
  assertion.

  **(4) NO RULER RESCUES ANY DEVICE.**  Of 337 bracketed contrasts, **0 are significantly POSITIVE
  (|t| > 2, dSharpe > 0) under the blend and 25 are significantly NEGATIVE.**  Ten previous runs
  found every drawdown-buying device beaten at matched exposure by a plain de-gross; a fairer,
  implementable anchor does not change that on a single cell.  The best cell any chooser reaches
  (U56 VOLTGT target 0.20, FRAC 0.50; full 14.94% / 1.1956 / -16.05%, OOS 15.76% / 1.2103 /
  -16.05%) sits at **dSharpe +0.042, t = +1.20** against its own matched-exposure blend —
  UNRESOLVED, not a win — and gives up **1.57 pp of OOS CAGR** to the frozen anchor whose Sharpe it
  beats.

  **(5) BOTH KEEP PATHS AND RULE 8.**  **4a 0 of 135** — the eleventh consecutive zero, for the
  reason 1498 made explicit: a de-gross is a near-pure ray and cannot beat the book it scales.
  **4b 50 full / 59 OOS / 50 BOTH**, all on U56 (35) and B136 (15), none on SMALL, and every one
  inherited from the frozen incumbent's standing pass rather than created by a device.  Dials fit on
  warm-up..2016-12-31 ONLY, 2017-2026 read ONCE: `C_RAW`, `C_NEAR`, `C_BLEND` and `C_STAT` pick the
  **IDENTICAL cell on all 3 panels**, so the ruler is **rule-8 unreachable** — the capital arm's
  pre-registered bar (C_BLEND beats both C_NEAR and the do-nothing anchor on OOS Sharpe at every
  panel) fails by construction, and the pick beats the do-nothing frozen anchor on OOS Sharpe at
  1 of 3 panels (U56 1.2103 vs 1.1857; B136 1.0167 vs 1.0180; SMALL 0.3129 vs 0.4398).

  SURVIVORSHIP (rule 9): U56 / B136 are current-constituent lists and SMALL a current sub-$2B screen
  carried back to 2010; every absolute level above is an upper bound.  What this run reads is a
  contrast between two RULERS on the same books on the same days, which the bias cannot manufacture.

  Script: `research/backtests/2026-09-19_two-rung-capital-blend-as-the-matched-X-anchor_C.py`
  (+ `.log.txt`, `.census.csv`, `.census_pivot.csv`, `.grid.csv`, `.recut.csv`, `.algebra.csv`,
  `.walkforward.csv`, `.gates.csv`, `.result.md`).

## 2026-09-19 — idea 1498 (lane B): does the record's 0%-CASH CONVENTION hide a 4b pass? **ANSWERED — IT IS WORTH 0.0–1.1 pp/yr, IT DOES NOT RESCUE THE LIVE BOOK'S CAGR FLOOR, AND IT IS THE ONLY DEVICE ON THIS GRID THAT CLEARS PATH 4a. KEEP-4a CANDIDATE (U56/LIVE, rule-8 clean) AND A STRICT 4b IMPROVEMENT TO THE STANDING CANDIDATE. NO RULES CHANGE ENACTED HERE.**

  **WHY THIS IDEA.**  Every de-gross in this record parks un-invested NAV at EXACTLY 0.00%/yr.  The
  convention was never declared, never tuned and never priced — and today it sits directly on two
  decisions.  Idea 1454 found the live RULES v2 book fails 4b on the **CAGR FLOOR ALONE** (-1.97 pp
  full, -1.22 pp OOS, all four other legs passing) and concluded the fix is G = 1.00, i.e. ABOLISH
  the cash leg because the cash leg earns nothing.  Eight runs (1405, 1413, 1429, 1433, 1436, 1461,
  1468, 1488) each found a drawdown-buying DEVICE beaten at matched exposure by a plain DE-GROSS — a
  contest in which the de-gross carries a 0%-yielding bucket.  Crediting that bucket is not a
  bookkeeping audit: it is an IMPLEMENTABLE RULE CHANGE.

  **THE GRID.**  Un-invested NAV placed in a real **SHY** sleeve that drifts with the book and pays
  10 bps on its OWN turnover.  Two dials: gross **G** {0.25, 0.375, 0.50, 0.625, 0.75, 0.875, 1.00} x
  sleeve fraction **F** {0.00, 0.25, 0.50, 0.75, 1.00}; **F = 0.00 IS the standing convention** and is
  a cell of the grid.  Two frames, reported not tuned: **LIVE** (`rules_v2_weights` band shape) and
  **INC** (the frozen 2026-09-04 incumbent, N = 20, H = 126).  Three panels.  **210 cells, every one
  published.**  All **25 gates pass**, including two cross-script replays: LIVE/U56 (0.75, 0.00)
  reproduces `baseline.compare`'s RULES v2 row to **2.2e-16** and INC/U56 (0.75, 0.00) the committed
  2026-09-04 anchor to **3.7e-05**.  SHY's own profile is published BEFORE anything is credited:
  FULL **1.31%/yr, Sharpe 0.958, MaxDD -5.71%**; IS 0.81%, OOS 1.72%.

  **(1) THE CREDIT IS SMALL, MONOTONE, AND NOT FREE ON DRAWDOWN.**  F = 1.00 minus F = 0.00 is
  **+0.000 .. +1.123 pp/yr of CAGR** (median +0.657), monotone non-decreasing in F at **42 of 42**
  (panel, frame, G) twins, largest at low G where the bucket is largest.  MaxDD is **WORSE** at
  F = 1.00 on **14 of 42** twins, worst **-3.56 pp** on SMALL/LIVE.  SHY is a 1-3y Treasury sleeve,
  not a sweep rate: it is marked to market and it lost 5.71% in 2022.  That is stated, not glossed.

  **(2) IT CANNOT RESCUE THE LIVE BOOK'S 4b CAGR FLOOR, SO 1454's READING STANDS.**  U56/LIVE at the
  live G = 0.75 moves from **-1.97 pp to -1.47 pp** full-sample and **-1.23 pp to -0.54 pp** OOS
  against the floor.  The OOS gap narrows by three quarters and still does not close.  **The
  convention is IMMATERIAL to that decision** — which is itself worth committing, because it retires
  a standing objection to every de-gross contest in the record.

  **(3) PATH 4a — THE FINDING.  68 of 210 CELLS CLEAR 4a FULL, 59 CLEAR 4a FULL *AND* OOS, AND EVERY
  ONE OF THEM CARRIES F > 0: 0 of 42 AT F = 0.00.**  The mechanism is visible in the grid, not
  asserted: at F = 0.00 the LIVE frame's Sharpe is **invariant in G to 4 decimal places**
  (1.20096 .. 1.20116 across all seven rungs) — a de-gross is a pure ray and cannot beat the book it
  scales, which is exactly why 1405 / 1413 / 1436 / 1446 / 1454 / 1461 / 1468 / 1488 returned 4a
  counts of 0/216, 0/90, 0/48, 0/42, 0/42, 0/225, 0/78 and 0/46.  **The cash sleeve is the first
  device in that run to lift Sharpe at all.**  The best cell is the LIVE BOOK WITH NOTHING ELSE
  CHANGED, its idle 25% in SHY: full **9.12% / 1.2675 / -11.48%**, halves **1.278 / 1.264** against
  the live book's **1.228 / 1.181**, MaxDD better than live's -12.05%; OOS **10.14% / 1.3560 /
  -11.48%** against live OOS **9.46% / 1.2769 / -12.05%**; turnover 1.77 -> 2.80x/yr, charged.
  **HONEST LABEL: this is DIVERSIFICATION, not alpha** — CAGR rises only +0.50 pp and vol falls.  It
  beats the live rules because the live rules leave a quarter of NAV in a hole.  It fails 4b on the
  CAGR floor (-1.47 pp), as the live book always has.

  **(4) PATH 4b — A STRICT IMPROVEMENT TO THE STANDING CANDIDATE, PLUS SIX FLIPS.**  INC/U56 at its
  OWN G = 0.75 goes **15.80% -> 16.16%** CAGR, **1.1537 -> 1.1787** Sharpe, **-19.13% -> -18.88%**
  MaxDD — the sole binding 4b leg's margin **+1.1028 -> +1.3544 pp** — and OOS **17.32% -> 17.80% /
  1.1857 -> 1.2148 / -19.13% -> -18.88%**: better on EVERY 4b leg, full and out of sample, for
  +0.18x/yr of turnover.  Separately **6 (panel, frame, G, F) cells flip 4b FULL *and* OOS** where
  their F = 0.00 twin fails: U56/INC G = 0.50 at all four F > 0 (full 10.66% / 1.172 / -12.93%, OOS
  11.70% / 1.207 / -12.93%, but the full-sample CAGR margin is only **+0.07 pp** — razor-thin, stated
  not glossed) and B136/LIVE G = 1.00 at F >= 0.75.  Totals: 4b FULL 34/210, OOS 37/210, BOTH 31/210.

  **(5) RULE 8 — F = 1.00 IS A CORNER, NOT A FITTED VALUE.**  Dials fit on warm-up..2016-12-31 only,
  2017-2026 read ONCE.  `C_SHARPE` picks **F = 1.00 at 6 of 6** panel-frames and `C_CAGR` at **6 of
  6**; **no chooser picks an interior F**.  `C_MEMO` reads F = 0.00 at 6 of 6, but that is a
  **TIE-BREAK ARTEFACT OF THIS RUN'S OWN EXTENSION**: the 2026-09-03 memo's rule names only G, every
  F rung at its chosen G clears its bars identically, so the memo is **SILENT on F** and the 0.00 is
  this script's, not the data's.  7 of 24 chooser picks clear 4b FULL and OOS.

  **(6) THE HONEST LIMIT — REPLICATION.**  B136/INC at (0.75, 1.00) closes **83%** of its DD deficit
  (**-0.5106 -> -0.0880 pp**) and still fails 4b; SMALL clears **0 of 70** 4b cells on either frame,
  and SMALL/LIVE is where the sleeve's drawdown damage is worst.  The 4a result is carried by U56 and
  B136 LIVE (20 + 20 of the 59) and SMALL/LIVE (16).

  **SURVIVORSHIP (rule 9).**  U56 / B136 are current-constituent lists and SMALL a current sub-$2B
  screen carried back to 2010; every absolute level is an upper bound.  What survives is the F-to-F
  CONTRAST on the same names and the same days.  SHY is itself a CONSTITUENT of U56 and B136, so the
  INC frame may already select it on momentum; that is left unchanged and the sleeve is additive.

  **VERDICT.  KEEP-4a CANDIDATE (U56/LIVE, G = 0.75, F = 1.00), rule-8 clean, labelled
  diversification not alpha; KEEP-4b CANDIDATE (U56/INC, G = 0.75, F = 1.00) as a strict improvement
  to the standing 2026-09-04 candidate.  No cell clears both paths (0 of 210).  Nothing enacted:
  PROTOCOL rule 6 reserves enactment for the Sunday review.**  Filed 1490 (charge SPY the candidate's
  own turnover before reading its bars) and 1494 (is realised mean gross a sufficient statistic for
  every device-vs-de-gross loss in the record).
  `research/backtests/2026-09-19_zero-percent-cash-convention_B.py`, memo `.memo.md`, 210 cells in
  `.grid.csv`, choosers in `.walkforward.csv`, gates in `.gates.csv`, transcript in `.log.txt`.

## 2026-09-19 — idea 1461 (lane C): is H = 126 the DD-per-CAGR OPTIMUM, or a GRID ARTEFACT? **ANSWERED — GRID ARTEFACT, BOTH WAYS. KILL (the claim). NO RULES CHANGE. One incidental KEEP-4b candidate PARKED, not recommended.**

  **WHY THIS IDEA.**  1444's finding #2 said the beta band's exchange rate (pp of MaxDD bought per pp
  of CAGR given up, against each rung's own c = 0 anchor) PEAKS at H = 126 on U56 (-0.901) and B136
  (-1.047) — the frozen incumbent's own min-hold — and concluded "the incumbent is already standing on
  the best rung".  That peak was read off a SIX-rung ladder {21, 63, 126, 189, 252, 378} whose nearest
  neighbours to 126 are a factor of 2 and 1.5 away, from a point estimate with NO standard error.

  **THE GRID.**  The same rule, same frozen incumbent (N = 20, gross 0.75, weekly, 10 bps, t+1), with
  the ladder REFINED to H {100, 112, 126, 142, 160} (126 interior, ~+/-12% and ~+/-27%) and c FROZEN at
  0.50; the second dial is the bootstrap block length L {21, 63, 126}, all three reported.  225 cells on
  U56 / B136 / SMALL, every one published.  Gate **G2 is a cross-script replay of the statistic under
  test**: re-forming 1444's coarse ladder here reproduces its six published U56 slopes and B136's H =
  126 slope to **4.2e-4**.  All 20 gates pass.

  **(1) THE PEAK MOVED — 126 IS THE ARGMIN ON NO PANEL.**  U56 reads -0.702 / -0.472 / **-0.901** /
  **-1.391** / -1.128 at H = 100 / 112 / 126 / 142 / 160, so the argmin is **142** and it is 54% steeper
  than 126; B136 reads +0.221 / -0.280 / -1.047 / -0.066 / **-1.050**, argmin **160**; SMALL's argmin is
  **160**.  The coarse ladder did not find an optimum, it found the best of six far-apart rungs.

  **(2) AND IT DISSOLVED — THE SLOPE CANNOT SEPARATE ANY RUNG FROM ANY OTHER.**  Under a paired
  circular-block bootstrap (400 reps; ONE shared block-start matrix per panel x L, so every rung-to-rung
  gap is paired), the slope's own SE is **0.61 .. 8.96** against a total five-rung spread of **0.92**
  (U56) and **1.27** (B136).  The 126-vs-best-rival gap reads **|t| 0.14..0.20** on U56 and **|t|
  0.01..0.09** on B136 at EVERY block length; P(argmin = 126) is **0.038..0.080** (U56) and
  **0.330..0.338** (B136); the NEW argmin is no better resolved (P(argmin = 142) 0.55..0.75 on U56,
  P(argmin = 160) 0.50..0.52 on B136).  All three pre-registered legs fail on both large-cap panels at
  all three block lengths.  **The exchange rate is a ratio of two sub-2-pp differences and carries no
  resolving power at this sample length.**

  **(3) THE LOOKBACK CONTROL.**  H = 126 also equals the beta lookback B and the composite's middle
  momentum leg, so the refined ladder was re-run with B decoupled to 252 (published, never selected on).
  U56's argmin STAYS at 142; B136's moves BACK to 126; SMALL's moves to 112.  A location that relocates
  when a frozen, non-selected lookback changes is noise, not a property of the min-hold.

  **CAPITAL AND RULE 8.**  4a **0 of 225**; 4b FULL and OOS **44 of 225** (U56 36, B136 8, SMALL 0).  H
  chosen on warm-up..2016-12-31 at c = 0.50 and 2017-2026 read ONCE under two pre-registered choosers
  (argmax IS Sharpe; steepest IS slope): neither picks H = 126 on any panel (**0 of 6**).  Both pick
  **H = 142** on U56 — full 15.47% / 1.2103 / -19.47%, halves 1.302 / 1.158, OOS **17.25% / 1.2350 /
  -19.47%** against the -20.23% cap (+0.76 pp) and the 10.68% floor (+6.57 pp), turnover 3.42x/yr.  It
  clears path **4b full sample AND out of sample** and is rule-8 clean, and it is still **PARKED, not
  recommended**: against the frozen incumbent (OOS 17.32% / 1.1857 / -19.13%) it buys **+0.049 of OOS
  Sharpe at t = +0.55** and **-0.07 pp of OOS CAGR** while NARROWING the binding 4b DD margin from +1.10
  to +0.76 pp and raising turnover from 2.87x/yr; its own c = 0 anchor FAILS 4b (-1.15 pp), so the pass
  is bought by exactly the band device 1436/1444 closed.  B136's picks fail 4b on drawdown (-26.6% and
  -27.0% against a -20.2% cap); SMALL fails every leg.  SPY OOS 15.26% / 0.8738 / -33.72%; live RULES v2
  OOS 9.46% / 1.2769 / -12.05%.

  **SURVIVORSHIP (rule 9).**  U56 / B136 are current-constituent lists and SMALL a current sub-$2B
  screen carried back to 2010; every absolute level is an upper bound and every 4b pass an optimistic
  one.  What this run reads is a CONTRAST between books over the same names on the same days.

  **CONSEQUENCE FOR THE RECORD.**  A "best rung" read off a ladder whose neighbours are a factor of 2
  apart, with no SE on the statistic, is not evidence — including 1444's own.  Filed 1468 (does the
  slope resolve on ANY device family), 1472 (de-gross twin for U56 H = 142) and 1476 (census and
  re-pricing of every committed best-rung claim).  `research/backtests/2026-09-19_is-H126-the-DD-per-CAGR-optimum_C.py`, memo `.memo.md`, 225 cells in `.grid.csv`, the bootstrap in `.bootstrap.csv` / `.peak.csv`.

## 2026-09-19 — idea 1454 (lane B): does the 2026-09-03 RECOMMENDATION memo's OWN G-CHOOSING RULE survive PROTOCOL rule 8? **ANSWERED — IT FIRES ITS OWN FALLBACK AND THAT IS WHY THE LIVE BOOK FAILS 4b. KEEP-4b CANDIDATE (U56, rule-8 clean), 4a FAIL 0 of 42, NO RULES CHANGE ENACTED HERE.**

  **WHY THIS IDEA.**  Five consecutive runs today (1405 trailing equity stop 216 of 216 cells, 1413
  breadth throttle 90 of 90, 1433 intra-book inverse-vol on CAGR, 1429 beta-keyed floor-and-cap, 1436
  its beta-matched twin 48 of 48) each found a DRAWDOWN-BUYING DEVICE beaten, at matched exposure, by a
  plain DE-GROSS of the same anchor.  The record's repeated WINNER is therefore the gross scalar itself
  — and it had never been scored as a candidate, nor had the rule that SET the live G = 0.75 ever been
  read out of sample.  That rule is written down, pre-registered, in the recommendation memo:
  *"gross G chosen ONLY from idea 28's three reported values by the pre-stated rule 'smallest G whose
  MaxDD <= 60% of SPY's and CAGR >= 70% of SPY's'; if none, keep 75%"*.

  **THE GRID.**  The LIVE RULES v2 shape unchanged (`baseline.rules_v2_weights`: 200d +/-3% hysteresis
  band, hold every IN name, de-gross to cash, never re-spread) with its ONE sizing number walked over
  G {0.25, 0.375, 0.50, 0.625, 0.75, 0.875, 1.00} x cadence {W, M}: 14 cells per panel on U56 / B136 /
  SMALL485, **42 cells, every one published**.  Two tuned parameters exactly.  No leverage — the ladder
  stops at G = 1.00 (PROTOCOL rule 2).  G = 0.75 & W IS the live book and reproduces
  `baseline.compare`'s baseline row to **1e-9** on Sharpe and MaxDD (gate G3).

  **(1) THE LIVE BOOK IS UNDER-GROSSED, AND ON ONE LEG ONLY.**  At the live weekly cadence on U56,
  **G = 1.00 clears all five 4b legs FULL-SAMPLE AND OUT-OF-SAMPLE**: CAGR **11.53%** against the
  10.59% floor (**+0.94 pp**), Sharpe **1.201**, MaxDD **-15.91%** against the -20.23% cap (**+4.32
  pp**), halves 1.228 / 1.180 against SPY's 0.957 / 0.825; OOS **12.67% / 1.276 / -15.91%** against
  SPY OOS 15.26% / 0.874 / -33.72%.  Turnover 2.35x/yr.  The live G = 0.75 fails 4b on the **CAGR floor
  alone** — the single bar RULES.md itself names — by **-1.97 pp full-sample and -1.22 pp OOS**, with
  all four other legs already passing.  The CAGR floor binds at every rung G <= 0.75 on both cadences;
  the DD cap binds NOWHERE on U56 up to G = 1.00.

  **(2) RULE 8 IS CLEAN AND THE MEMO GOT ITS OWN RULE BACKWARDS.**  Fit on 2009-2016 alone and read
  once on 2017-2026, **both** IS-only choosers pick G = 1.00 on U56; the licensable G set is
  **{0.875, 1.00}** at the 2017 split, **{0.875, 1.00}** at 2015 and **{1.00}** at 2019.  The memo's
  literal rule, applied to IS at weekly, finds that NO rung clears the IS CAGR floor (best 10.16% at
  G = 1.00 vs 10.47%), so **its own fallback fires and keeps 0.75** — that is how the live book came to
  sit below its own bar.  On the full sample the same rule picks **1.00**.  Honest label: C_BUDGET is
  **DEGENERATE** — the IS DD cap binds at **0 of 7 rungs on all three panels**, so "spend the risk
  budget" reduces to "take the ladder's ceiling", and the ceiling is 1.00 only because PROTOCOL forbids
  leverage.  The recommendation keeps the live cadence W; the joint chooser's M pick (11.90% / 1.173 /
  -18.81%, a DD margin of only +1.42 pp) is reported and NOT recommended.

  **(3) IT IS A RISK-BUDGET FINDING, NOT AN ALPHA ONE.**  Sharpe is **1.201 at all seven weekly rungs**
  on U56, invariant to 3 dp, and turnover per unit of gross is constant to cv <= 1.1e-2 (gate G2) with
  MaxDD monotone in G at 6 of 6 panel-cadences (gate G1).  G buys nothing risk-adjusted; it moves the
  book along its own ray.  **4a fails at 0 of 42 cells** — more gross is strictly deeper MaxDD at an
  unchanged Sharpe, so this book never beats the book.  4b-only candidate.

  **(4) COST-ROBUST TO 25 bps; THE 0.75 MISS IS NOT FRICTION.**  4b holds FULL and OOS at 0, 5, 10 and
  25 bps and fails FULL at 50 bps by 0.10 pp (10.49% vs 10.59%) while OOS still passes.  The live 0.75
  fails the CAGR leg at **every** rung **including 0 bps** (8.81% vs 10.59%), so its failure is
  exposure, not cost.  Caveat retained (idea 1063): the ladder is one-sided — SPY pays no turnover, so
  the floor and cap it sets never move.

  **(5) REPLICATION FAILS OFF THE PROTOCOL PANEL — the honest limit.**  **0 of 14** cells clear the two
  level legs on B136 and **0 of 14** on SMALL485, at all three splits.  B136's G = 1.00 W passes 4b
  full-sample but misses the OOS CAGR floor by **0.21 pp** (10.47% vs 10.68%); B136 at G = 1.00 M
  **BREACHES** the OOS DD cap (-20.50% vs -20.23%), as does SMALL485 at G = 1.00 M (-21.66%).  U56 is a
  current-constituent list (idea 54) and a full-gross long book is the most exposed to that bias.

  **(6) THE CAP ITSELF MOVED, AND THE LUCK RAN THE RIGHT WAY.**  SPY's MaxDD is -22.06% on IS and
  -33.72% on OOS, so the 4b DD cap loosened **-13.24% -> -20.23% (+6.99 pp)** between the window the G
  was chosen in and the window it was judged in.  Budgeting against the IS cap was conservative by
  luck here; a shallower SPY decline would tighten it.  This is filed as idea 1450 for a proper pricing.

  **VERDICT.  KEEP-4b CANDIDATE on U56, rule-8 clean, with the §5 replication limit and the §2
  degeneracy stated.  4a FAIL.  Nothing enacted: PROTOCOL rule 6 reserves enactment for the Sunday
  review, and RULES.md / bot.py / scan.py / baseline.py are untouched by this run.**  Exact one-number
  RULES wording (clause 4 `0.75 / N` -> `1.00 / N`, clause 5's reset line likewise, everything else
  unchanged) is in `research/backtests/2026-09-19_memo-G-chooser-under-rule-8_B.memo.md`, together with
  the G = 0.875 fallback if the review declines the survivorship exposure.
## 2026-09-19 — idea 1436 (lane cloud): is the BETA BAND's 4b DD GAIN anything more than a BETA-MATCHED EXPOSURE DIAL? **ANSWERED NO — KILL (capital), NO NEW BOOK, NO RULES CHANGE.**

  Idea 1429's PARK memo named the repair and did not run it ("a BETA-MATCHED twin").  This run
  is that twin, with 1429's committed script IMPORTED rather than re-typed: G1a replays the
  committed U56 anchor to 3.7e-05 of Sharpe, G1b replays its +1.1028 pp DD margin exactly.
  Each of 1429's 60 cells gets two controls holding the IDENTICAL names on the IDENTICAL rows,
  solved SEGMENT BY SEGMENT to the cell's OWN realised NAV beta b* = sum_i w_i beta_i:
  **TWIN-G** (beta-matched DE-GROSS: equal weights, gross scaled to g = b*/mean(beta); ZERO bits
  of the ranking, no leverage) and **TWIN-B** (beta-matched BARBELL: two-point weights at FIXED
  gross 0.75 hitting the same b*; ONE bit of the ranking).  At c = 0 both are bit-identical to
  the incumbent to 4.5e-17 by algebra (G3); beta match exact to 8.9e-16 (G2); TWIN-B's gross
  pinned to 3.3e-16 (G7a) and clips 0 of 56,520 segments, TWIN-G clips 2,895 (5.12%).

  **(1) THE PURE EXPOSURE DIAL WINS THE DRAWDOWN LEG 48 OF 48.**  Given the cell's own beta and
  nothing else, a plain de-gross of the anchor draws down LESS at EVERY biting cell on all three
  panels.  U56: cell DD margin **+1.8329 .. +4.4039 pp** vs TWIN-G's **+2.0664 .. +7.0996 pp** —
  the band recovers at most 62% of what its own beta reduction is worth, while deploying MORE
  capital (mean gross 0.7500 vs 0.4538–0.6981) and trading MORE (3.02–9.89 vs 2.24–3.61
  turnover/yr).  The band is the trailing stop (1405), the breadth throttle (1413) and the
  convention blend (1423) again — an exposure dial in costume — only more expensive: it pins
  DOLLAR gross and spends the cut in BETA, which the 4b DD cap cannot tell apart.

  **(2) ONE BIT OF BETA REPRODUCES ALL n BITS.**  TWIN-B beats the CELL on Sharpe at 16 of 16
  U56 cells (1.0784–1.1666 vs 1.0585–1.1568) and on OOS Sharpe at 16 of 16 (1.1690–1.2303 vs
  1.1222–1.2040), matches it on drawdown (cell ahead 10 of 16), and **|t| on MaxDD is 0 of 16 on
  U56 and 0 of 16 on B136**.  The fine n-way ranking is worth nothing over a median split.

  **(3) THE BAR AND RULE 8.**  Pre-registered before any number was read: (i) cell's DD margin
  beats BOTH twins at a majority of the 16 biting cells — **0 of 16**; (ii) |t| > 2 on MaxDD vs
  TWIN-B at >= 1 cell — **0 of 16**; (iii) 4b full and OOS there — 16/16.  Rule 8 (argmax IS
  Sharpe, 2017–2026 read ONCE, the same chooser over all three arms) picks **c = 0, the frozen
  anchor, for CELL, TWIN-G and TWIN-B alike on U56 AND B136** (OOS 17.32% / 1.1857 / -19.13% vs
  SPY 15.26% / 0.8738 / -33.72%).  **4a 0 of 180.**

  **(4) WHAT SURVIVES, AND WHERE IT CANNOT BE SPENT.**  The band's only non-beta content is on
  SMALL, on RETURN not drawdown: at matched beta the cell beats TWIN-G on Sharpe by +0.0517 ..
  +0.2340 with |t| > 2 at 12 of 16 — on the one panel whose 4b DD leg fails by 16.28 pp.  Beta
  information resolves only where it cannot carry capital, exactly as 1433's vol information did.
  **The beta family is closed on the drawdown leg.**  Result:
  `research/backtests/2026-09-19_beta-matched-twin-for-the-beta-band_cloud.result.md`.
  Survivorship (rule 9): U56/B136 current-constituent lists, SMALL a current sub-$2B screen back
  to 2010; every level an upper bound, though a contrast between three weightings of the SAME
  names on the SAME days at the SAME beta is not something the bias can manufacture.

## 2026-09-19 — idea 704 (lane cloud): price the CAP CHANNEL against a MATCHED-VOL control. **ANSWERED — ALL OF IT SURVIVES AND THE CONFOUND RUNS THE WRONG WAY. KILL (capital), NO NEW BOOK.**

  Idea 694 published CAP = rho(q, OOS Sharpe) = -0.7709 at matched width and matched selection
  ratio and the queue asked whether it is a name-vol story in disguise.  Three arms at k = 90,
  r in {0.05, 0.10, 0.25, 0.50}, every definition imported from ideas 276/286/525.  **ARM CAP**
  reproduces the channel on this run's own seed: **CAP -0.8009**, mean OOS Sharpe 0.8973 ->
  0.4150, **span -0.4823**.  **ARM VOLTWIN** draws each panel's twin from the POOLED universe
  with ORIGIN IGNORED, hill-climbed to the same mean IS name vol within TOL in {0.02, 0.05}
  (0 of 640 twins outside TOL).  **ARM VOLRUNG** pins the cap mix exactly and splits each pool
  into its LOW and HIGH IS-vol half.  Every matching vol is measured on warm-up..2016-12-31 only
  (G6), which narrows the pools to SMALL 478 / BSTK 97 and the width to k = 90 — stated, and it
  removes the post-2016 listings, making SMALL older and working AGAINST a small-cap penalty.

  **(1) THE MATCHED-VOL CONTROL CARRIES NONE OF IT.**  Over the same realised vol range (twins
  0.276–0.434 vs the cap arm's 0.259–0.430), the twin ladder's OOS Sharpe spans +0.0220 /
  +0.0672 / +0.0098 / -0.0377 (TOL 0.02) and -0.0393 / +0.1302 / +0.1419 / +0.0816 (TOL 0.05)
  against the cap arm's -0.4542 / -0.2919 / -0.4714 / -0.7116.  **SURVIVAL = -0.1278.**  The
  twins' realised cap share is 0.644–0.900 (mean 0.785) because the admissible pool is 83% small
  — published, because it is why this arm moves cap and vol together and lands flat.

  **(2) AT PINNED CAP MIX, HIGH VOL WINS 12 OF 12.**  q=0.50: 0.2884 -> 0.7875; q=0.75: 0.2159 ->
  0.7142; q=1.00: 0.0356 -> 0.5387; every (q, r) span positive, +0.3233 .. +0.6783.  (The rho
  column reads +0.8729 at all 12 cells because a two-level Spearman with 4+4 draws and perfect
  separation saturates there; the SPAN is the statistic.)

  **(3) THE POOLED DECOMPOSITION.**  On ARM CAP alone q and name vol are +0.9694 collinear —
  stated in the script header, not discovered after.  Pooling the three arms drops it to +0.5715
  and the standardised rank OLS reads **beta_q -0.4603 / -0.5304 / -0.7604 / -0.8839 against
  beta_vol +0.3973 / +0.5142 / +0.5024 / +0.4477** (pooled partial rho q -0.5446, vol +0.4274).
  **Cap is a PENALTY, vol is a PREMIUM, they are positively correlated and partly CANCEL — so
  694's raw ladder UNDERSTATES the pure cap penalty.**  The pre-registered bar calls MIXED and
  the run prints both numbers rather than rounding to a verdict.

  **(4) CAPITAL.**  4a **0 of 576**, 4b 20 of 576 (16 on ARM CAP all at q <= 0.25, 4 on VOLRUNG,
  **0 of 320 on VOLTWIN**).  Rule 8: CAP picks q=0.00 r=0.10 -> OOS 12.24% / 0.7697 / -21.68%;
  VOLTWIN picks q=0.00 r=0.50 -> 4.10% / 0.4591 / -16.95%; VOLTWIN@0.05 -> 3.45% / 0.3888 /
  -18.81%.  **0 of 3 arms beat SPY OOS (15.26% / 0.8737 / -33.72%), so nothing here is a book.**
  NAMED FOLLOW-UP, not filed: the +0.50 OOS-Sharpe HIGH-minus-LOW name-vol premium at PINNED cap
  mix is a channel the record has priced only as a confound and never as a book.  Result:
  `research/backtests/2026-09-19_cap-channel-vs-matched-vol-control_cloud.result.md`.

## 2026-09-19 — idea 1429 (lane C): does a BETA-KEYED FLOOR-AND-CAP REDISTRIBUTION buy the BINDING 4b DD LEG at IDENTICAL NAMES and IDENTICAL GROSS? **ANSWERED YES ON THE LEG AND MORE CHEAPLY THAN 1433 — BUT PARK (capital), NO NEW BOOK, NO RULES CHANGE.**

  The queue's premise (1429) is exact: the 2026-09-04 incumbent is EQUAL WEIGHT, so a max-weight
  CAP alone is inert — a cap can only bite if something is redistributed INTO a floor.  This run
  prices that mirror.  Rank the n held names by their own trailing beta to SPY (ascending) and
  set `z = 1 - 2(rank - 0.5)/n` (sum EXACTLY 0), `w = (G/n)(1 + c*z)`, G = 0.75: LOWEST beta
  takes the cap `(G/n)(1 + c(1-1/n))`, HIGHEST takes the floor.  c = 0 IS the frozen incumbent.

  **THE GRID.** C {0, 0.25, 0.50, 0.75, 1.00} x B {20, 63, 126, 252} beta lookback.  20 cells per
  panel, 60 in all, every one published.  Selection is built ONCE per panel before any dial, so
  every cell holds the IDENTICAL names on the IDENTICAL rows (G8); every cell's realised mean
  gross matches the anchor's to **< 1e-12** and every rebalance sums to 0.75 exactly (G7/G7b);
  the realised max/min weight equals the analytic cap/floor at every rebalance (G11).  Because
  the multiset is a function of (n, c) alone, every cell at the same c has an IDENTICAL
  effective-N and Herfindahl path — the ONLY thing any dial moves is WHICH NAME GETS WHICH SLOT.

  **(1) IT BUYS THE BINDING LEG, AND IT KEEPS THE CAGR FLOOR 1433 BROKE.**  U56's 4b DD margin
  widens from the anchor's **+1.1028 pp to +1.8329 .. +4.4039 pp at 16 of 16 biting cells**
  (MaxDD -19.13% -> **-15.83%**), at identical gross, identical names and identical name count.
  Unlike 1433's inverse-vol mirror, whose four widest cells LOST 4b full-sample on the CAGR
  floor, **4b here passes FULL AND OOS at 16 of 16** with the floor intact (CAGR margin +1.4276
  .. +4.3802 pp).  **B136 crosses the leg outright: the anchor FAILS at -0.5106 pp, the band
  passes at 15 of 16 full and 14 of 16 OOS (+0.3821 .. +2.2726 pp).**  Across all panels: 4b full
  35 of 60, 4b OOS 34, both 34.

  **(2) THE ORDERING IS REAL IN SIGN, UNRESOLVED IN SIZE WHERE THE MONEY IS.**  Two exact
  controls.  The **ANTI-BETA MIRROR** runs the same band at -c (highest beta takes the cap):
  identical multiset, identical gross, identical names, identical effective-N path, EXACTLY
  reversed ordering — the sharpest available null.  The beta ordering draws down LESS than its
  mirror at **48 of 48 cells** (+1.633 .. +12.951 pp of MaxDD).  The **RANK-PERMUTATION TWIN**
  (K = 12 seeded shuffles of the cell's own multiset) is beaten on Sharpe at 47 of 48 and on
  MaxDD at 44 of 48; median percentile 1.000 on both.  But a paired 63-day circular-block
  bootstrap (400 reps, seed 20260919, identical block starts) puts **|t| > 2 on MaxDD at 0 of 48
  against the mirror and 1 of 48 against the shuffle**.  On Sharpe it resolves at 2 of 16 on U56
  (t +1.27 .. +2.25), 7 of 16 on B136 and **16 of 16 on SMALL** (t +2.44 .. +3.98) — and SMALL
  fails 4b at every cell (DD margin -15.41 .. -9.92 pp).  Beta information resolves only on the
  panel that cannot carry capital, exactly as 1433's vol information did.

  **(3) THE PRE-REGISTERED BAR FAILS ON LEG (iii) AND RULE 8 LEAVES THE ANCHOR.**  Bar stated in
  the script header before any number was read: capital only if U56 (i) DD margin > +1.1028 pp
  AND (ii) 4b passes FULL and OOS AND (iii) |t| vs its own twin > 2.  **(i) 16/16, (ii) 16/16,
  (iii) 2 of 16 — ALL THREE 2 of 16**, and neither cell was named in advance.  Rule 8 (argmax IS
  Sharpe on warm-up..2016-12-31, 2017-2026 read ONCE) picks **c = 0, the frozen anchor, on U56
  AND on B136**; on SMALL it picks (1.00, 126) — OOS Sharpe 0.6385 vs the anchor's 0.4398
  (+0.1987, t +2.25), OOS MaxDD -31.38% vs -36.51% — on a book that fails every 4b leg.
  **4a 0 of 60.**

  **(4) THE CAVEAT THAT KEEPS IT OUT OF THE BOOK.**  The rule shuts the DOLLAR exposure channel
  to machine precision and OPENS the BETA one.  Realised book beta falls **1.0162 -> 0.6516 ..
  0.9330**, CAGR falls MONOTONICALLY in c (-0.84 .. -3.79 pp vs the anchor) and turnover rises
  2.87 -> 3.02 .. 9.89 (drag 30.2 .. 98.9 bp/yr).  A plain rotation down the security market line
  predicts every headline above; the 48/48 mirror sign says the direction is not free, but
  nothing here resolves that it is more than a beta dial.  The repair is named, not run: a
  BETA-MATCHED twin, and a rule-8 chooser keyed on the 4b DD margin rather than on Sharpe.

  **VERDICT: PARK (capital).**  No new book, no RULES change, RULES.md / scan.py / bot.py /
  baseline.py untouched.  Memo:
  `research/backtests/2026-09-19_beta-keyed-floor-and-cap_C.memo.md`.
  Survivorship (rule 9): U56/B136 are current-constituent lists, SMALL a current sub-$2B screen
  carried back to 2010; every level is an upper bound and every 4b pass an optimistic one — what
  the run reads is a CONTRAST between two orderings of the SAME weights over the SAME names on
  the SAME days, which the bias cannot manufacture.

## 2026-09-19 — idea 1433 (lane B): does INTRA-BOOK INVERSE-VOL SIZING buy the BINDING 4b DD LEG at IDENTICAL NAMES and IDENTICAL GROSS? **ANSWERED YES ON THE LEG AND NO ON THE MONEY. KILL (capital), NO NEW BOOK, NO RULES CHANGE — with the month's first non-exposure DD finding logged as a caveat.**

  The standing 2026-09-04 KEEP-4b incumbent (U56, N = 20, H = 126, gross 0.75, weekly Fri-decide /
  Mon-trade, 10 bps, t+1) passes 4b on ONE leg by +1.1028 pp of MaxDD. Every attack on that leg
  this month — a trailing equity stop (1405), a breadth throttle (1413), a convention ensemble
  (1423) — died the SAME death: each shallowed drawdown by HOLDING LESS STOCK or HOLDING MORE
  NAMES, and each failed against its own exposure-matched twin. This run closes that channel BY
  CONSTRUCTION and asks whether anything is left.

  **THE GRID.** P {0, 0.5, 1.0, 1.5, 2.0} x L {20, 63, 126, 252}: size the SAME held names by
  `(1/vol_L)^p` at the SAME gross. P = 0 IS the frozen incumbent, present at every L. 20 cells
  per panel, 60 in all, every one published. Selection is built ONCE per panel before any dial,
  so all 60 cells hold the IDENTICAL names on the IDENTICAL rows (G8), and every cell's realised
  mean gross matches the anchor's to **1.11e-16** (G7). The vol floor is not a third dial: it is
  inherited from the live `baseline.score` clip at 0.08 annualised.

  **(1) THE BINDING LEG MOVES, AND IT IS NOT AN EXPOSURE DIAL.** U56's 4b DD margin widens from
  the anchor's **+1.1028 pp to +2.2897 .. +5.6306 pp at 16 of 16 biting cells** — MaxDD -19.13%
  -> **-14.60%** at p = 2.0 / L = 20, +4.53 pp of headroom — at identical gross, identical names
  and identical name count. B136's margin crosses from **-0.5106 pp (FAIL) to +1.3995 .. +2.4541
  pp (PASS) at 16 of 16**. This is the first result this month to move that leg without touching
  exposure.

  **(2) IT IS AN EXCHANGE, NOT A FREE LUNCH.** Every U56 biting cell is WORSE than the anchor on
  full-sample Sharpe (**-0.1944 .. -0.0225**) and on CAGR (**-6.41 .. -1.80 pp**; 15.80% ->
  9.39-14.00%). Turnover runs 2.91-9.07 against 2.87 (drag 29.1-90.7 vs 28.7 bp/yr) and effective
  N falls 18.69 -> 10.30-17.78. At **p = 2.0 the 4b CAGR FLOOR BREAKS** (margin -0.46 .. -1.19 pp),
  so the four cells with the WIDEST DD margins in the whole run LOSE 4b full-sample. 4b full 12 /
  12 / 0 of 16 and 4b OOS 16 / 14 / 0 on U56 / B136 / SMALL. **4a 0 of 60.**

  **(3) THE ORDERING IS REAL IN SIGN, UNRESOLVED IN SIZE WHERE THE MONEY IS.** Every cell is
  scored against its OWN **WEIGHT-PERMUTATION TWIN**: the cell's own weight multiset re-assigned
  to the same held names in seeded random order (K = 12), matching gross, names, name count AND
  the entire weight distribution — identical effective-N path to 2.8e-14 (G9) — so the ONLY
  difference is WHICH name gets WHICH weight. The real ordering wins at **48 of 48 cells
  full-sample and 48 of 48 OOS**, a systematic sign. But paired 63-day circular-block bootstrap
  (400 reps, seed 20260919, identical block starts) puts **|t| > 2 at 0 of 16 on U56** (t +0.57 ..
  +1.97), **0 of 16 on B136** (+0.47 .. +1.18) and **12 of 16 on SMALL** (+1.48 .. +2.85). Vol
  information resolves only where cross-sectional vol dispersion is large — and that panel fails
  4b at every cell (DD margin -9.94 .. -15.47 pp, OOS MaxDD -30.17% .. -35.70%).

  **(4) THE PRE-REGISTERED BAR, AND RULE 8.** The bar was stated in the script header before any
  number was read: capital only if U56 (i) DD margin > the anchor's +1.1028 pp AND (ii) |t| vs its
  own permutation twin > 2. **(i) 16 of 16. (ii) 0 of 16. BOTH: 0 of 16.** Rule 8 — (p, L) by
  argmax IS Sharpe on warm-up..2016-12-31, 2017-2026 read ONCE — **picks p = 0.0, the frozen
  incumbent itself, on BOTH U56 and B136**, so the OOS book is bit-identical to the anchor
  (17.32% / 1.1857 / -19.13%, dSharpe +0.0000) against SPY OOS 15.26% / 0.8738 / -33.72%. SMALL
  picks p = 2.0 / L = 20 for +0.1182 of OOS Sharpe (t +1.40, unresolved) on a book that fails all
  four OOS 4b legs at MaxDD -32.61%. **A Sharpe chooser declines this trade, so no deployable rule
  reaches it.**

  **WHAT THE RECORD SHOULD CARRY FORWARD.** The 4b DD cap is NOT un-buyable at fixed exposure —
  1405/1413/1423 established only that it is un-buyable with exposure. It is buyable with CAGR, at
  roughly **0.4-0.8 pp of CAGR per pp of DD headroom** on U56, and the exchange is Sharpe-negative
  in sample at every rung tested. That is a caveat for any future run tempted to read the
  incumbent's +1.1028 pp as a structural floor.

  **GATES** all PASS: G0 >= 10y (16.68); G1 cross-script replay of the committed U56 anchor
  (|dSharpe| 3.7e-05); G2 P=0 bit-identical across all four L (0.0); G3 P=0 permutation twin
  bit-identical to the P=0 cell (0.0); G4 60 of 60 cells published; G5 exactly two tuned
  parameters; G6 no chooser row on or after 2017-01-01; G7 mean gross equals the anchor's to
  1.11e-16 and G7b no leverage (max weight sum 0.750000); G8 selection untouched; G9 twin
  effective-N match 2.8e-14; G10 bit-identical recompute (0.0). Survivorship stated (rule 9):
  U56 / B136 are current-constituent lists and SMALL a current sub-$2B screen, so every absolute
  level is an upper bound; what this run reads is a CONTRAST between two sizings of the SAME names
  on the SAME days. RULES.md, PROTOCOL.md, scan.py, bot.py and baseline.py NOT modified.
  Script: `research/backtests/2026-09-19_intra-book-inverse-vol-sizing_B.py`.

## 2026-09-19 — idea 1182 (lane C): how many committed LADDER claims name a RUNG the record has measured FEWER THAN TEN TIMES? **ANSWERED: 204 of 4,614 (0.0442) — AND THE RESTRICTION BUYS NOTHING. KILL (capital), no new book.**

  Idea 1174 built the measurement histogram for the hold axis H and found the record's "finer"
  hold evidence is two runs wearing seven rung labels. This run does the same for the four axes
  that actually price a book — N, GROSS, COST, CADENCE — and then turns the answer into a
  capital decision instead of leaving it as bookkeeping.

  **THE CENSUS.** 35,216 committed text units (LEADERBOARD.md + CHANGELOG.md + 1,204
  `*.result.md` / `*.memo.md`, 15,178,975 bytes off HEAD). A MEASUREMENT is a DISTINCT RUN naming
  a rung through that axis's own token; a CLAIM is a unit with the token, >= 1 named rung AND a
  shape verb. At the queue's single-digit bar T = 10: **N 42 of 776 (0.0541), GROSS 23 of 966
  (0.0238), COST 139 of 2,078 (0.0669), CADENCE 0 of 794 (0.0000)** — 204 of 4,614 overall. Every
  bar published, none tuned: T = 3 / 5 / 10 / 20 / 50 gives 107 / 149 / 204 / 337 / 484.
  **The H axis's alarm does not generalise.**

  **WHY NOT — AND THE DEFECT THAT IS REALLY THERE.** The thin tail is small because the mass sits
  on ONE rung per axis: **N = 20 holds 0.4568 of all run-mass** (51 rungs, HHI 0.2384, 10 rungs
  cover 90%); **GROSS = 0.75 holds 0.4467**, top two 0.7016; **COST = 10 bps holds 0.4236**, top
  two 0.6406; **CADENCE = W holds 0.5473**, top two 0.7903. A committed ladder claim is rarely
  standing on a rung nobody measured — it is usually standing on the rung everybody measured, and
  no thinness bar can detect that. **The record's axis defect is CONCENTRATION, not thinness.**

  **THE CAPITAL LEG.** 126 real books — N {5,10,15,20,25,30,40} x GROSS {0.35,0.45,0.55,0.65,
  0.75,1.00} on the frozen 2026-09-04 incumbent frame (H = 126, MAXVOL 0.60, MA gate ON, weekly,
  10 bps, t+1), three panels, every cell published with both KEEP paths. **4a 0 of 126. 4b 28 of
  126 full-sample, 20 OOS, 19 both.** The U56 anchor replays to |dSharpe| 3.7e-05.

  **RULE 8 KILLS THE PREMISE.** (N, GROSS) by argmax IS Sharpe on warm-up..2016-12-31, 2017-2026
  read ONCE, in two variants: C_ALL over all 42 cells, C_THICK restricted to cells both of whose
  rungs the census measures >= T times, at every T. **14 of 15 (panel x bar) arms pick the
  IDENTICAL cell**; mean OOS dSharpe **+0.0052**. The one differing arm (SMALL, T = 50, menu 12 of
  42) gains +0.0782 OOS Sharpe on a book with OOS MaxDD **-49.88%** that fails every 4b leg, and
  against 40 SIZE-MATCHED RANDOM menus sits at the 0.9625 mid-rank percentile — 1 of 9 arms above
  the 95th at a draw resolution of 0.025; median arm 0.425, mean tied share 0.575 (a random menu
  of the same size usually picks the SAME cell). **"The record has barely measured this rung"
  carries no out-of-sample information about the cell.**

  **DOCUMENTED CAVEAT (not a KEEP).** U56 **N15 g0.75** passes 4b full-sample AND OOS and beats
  the frozen incumbent on every headline (CAGR 17.14% vs 15.80%, Sharpe 1.1722 vs 1.1537, OOS
  1.1971 vs 1.1857) — but its 4b DD margin is **+0.0858 pp against the anchor's +1.1028 pp**,
  12.8x thinner, and its edge is **+0.0185 Sharpe, t +0.34** (paired 63-day circular-block
  bootstrap, 400 reps). **0 of 27 4b-passing non-anchor cells resolve |t| > 2 on full-sample
  Sharpe and 0 on OOS Sharpe.** Rule 8's chooser never reaches it: the argmax-IS-Sharpe chooser
  goes to the **gross corner g = 1.00 on all three panels** and lands OOS-4b-FAIL on all three,
  while 19 of 126 cells pass 4b both full and OOS. PARK-not-KEEP, per rule 8.

  **GATES** all PASS: G0 >= 10y (16.68); G1 cross-script replay of the committed anchor; G2 126 of
  126 cells; G3 corpus stamp; G4 no chooser row >= 2017-01-01; G5 no leverage (1.000000); G6 every
  BOOK rung appears in the census histogram; G7 bit-identical recompute. Two tuned parameters per
  leg and no more (census: axis set, thinness bar — the bar reported at every value; book: N,
  GROSS). Survivorship stated (rule 9). RULES.md, scan.py, bot.py, baseline.py NOT modified.
  Script: `research/backtests/2026-09-19_rung-thinness-census-and-well-measured-rung-chooser_C.py`.

## 2026-09-19 — idea 1423 (lane B): does a CONVENTION-ENSEMBLE beat the SINGLE COMMITTED CELL on the BINDING 4b DD LEG? **ANSWERED NO — THE BLEND IS A CONCENTRATION DIAL IN A COSTUME. KILL (capital), NO NEW BOOK, NO RULES CHANGE — WITH ONE CAVEAT LOGGED.**

  Idea 1409 (this morning) proved the standing 2026-09-04 KEEP-4b incumbent (U56, N = 20, H = 126,
  gross 0.75, weekly Fri-decide / Mon-trade, 10 bps, t+1) is **ONE DRAW from a 5.3173 pp DD-margin
  band** across its 12-1 leg's (skip, long) convention. The textbook antidote to a convention
  artefact is to stop choosing and AVERAGE the member books — zero tuned lookback parameters, the
  band's centre instead of its lucky tail. This run prices that antidote, and the trap in it.

  **THE GRID.** BLEND {WAVG (mean of the member weight frames), VOTE (top N = 20 of that blended
  frame, same H = 126 rule)} x SPAN {SKIP5 = skip {0,5,10,21,42} at long 252; LONG2 = long
  {189,252} at skip 21; BOTH10 = the full 5 x 2 grid}. Members are the idea-1409 books exactly;
  only their COMBINATION is new. Three panels, **all 18 cells published**.

  **THE CONTROL IS THE WHOLE POINT.** A blended book shallows drawdown by HOLDING MORE NAMES
  (WAVG runs **23.5 .. 43.8** names against the anchor's 19.8) — the same plain exposure dial that
  killed idea 1405 (trailing equity stop) and idea 1413 (breadth throttle). Every cell is therefore
  paired against its **OWN CONCENTRATION-MATCHED CONTROL**: the frozen anchor convention re-run at
  that cell's realised name count, DERIVED from the cell and not chosen (worst match 0.450 names,
  G7). Gaps scored by a PAIRED circular-block bootstrap (400 reps x 63-row blocks, seed 20260919,
  identical block starts).

  **THE BAR WAS PRE-REGISTERED AND IT FAILS ON BOTH LEGS.** Stated in the script header before the
  numbers: worth capital only if on U56 (i) the DD margin exceeds the anchor's own **+1.1028 pp**
  AND (ii) the Sharpe edge over its own control resolves **t > +2**. **(i) 0 of 6 cells** (range
  -1.5448 .. **+0.2120** pp). **(ii) 0 of 6** (t range -1.12 .. +0.48). **BOTH: 0 of 6.**

  **AND NOTHING RESOLVES ANYWHERE.** Against the concentration-matched twin, **0 of 18 cells
  resolve |t| > 2 on Sharpe and 0 favour the ensemble**; median dSharpe **-0.0143**, median |t|
  0.48. On the BINDING leg — MaxDD, bootstrapped on the same blocks as a REPORTED DIAGNOSTIC added
  after the first pass, which moves no bar — **0 of 18 resolve and 0 are SHALLOWER**; median gap
  **-0.54 pp**, U56 median **-1.00 pp**. Against the frozen anchor, 1 of 18 resolves and **0 BEAT
  it**; median dSharpe -0.0185, median dMaxDD -1.45 pp. **4a 0 of 18.**

  **THE CAVEAT, LOGGED HONESTLY.** U56 **WAVG SKIP5** is the grid's only 4b pass (U56 1 of 6, B136
  0 of 6, SMALL 0 of 6): 15.71% / **1.1477** / **-20.02%**, halves 1.166 / 1.144, DD margin
  **+0.2120 pp** — a pass **5.2x THINNER** than the anchor's own. Rule 8 lands on exactly this cell
  on U56, and it is **the record's first DD-leg attack to come out OOS-POSITIVE against the frozen
  anchor**: OOS 17.76% / **1.2061** / -20.02% against 17.32% / 1.1857 / -19.13%, **dSharpe +0.0204**,
  **OOS 4b PASSES**. It is still a KILL, because against its own N = 24 twin that edge is
  **+0.0164 of Sharpe (t +0.48)** and **+1.00 pp of MaxDD (t +0.88)** — unresolved on both, i.e.
  buyable by turning one exposure dial and nothing more.

  **RULE 8 (IS = warm-up..2016-12-31, 2017-2026 read ONCE).** Picks WAVG SKIP5 on U56 (+0.0204 of
  OOS Sharpe vs the anchor, -0.89 pp of MaxDD, OOS 4b PASS) and WAVG BOTH10 on B136 (+0.0442,
  -1.36 pp, 4b FAIL) and SMALL (-0.0692, -3.32 pp, 4b FAIL). Mean OOS Sharpe minus the frozen
  anchor **-0.0015**, 2 of 3 positive; **minus its OWN control -0.0297, 1 of 3 positive**. OOS 4b
  1 of 3, 4a 0 of 3. **Convention-averaging buys nothing the concentration dial does not already
  sell — so it is not a route to the binding leg.**

  GATES all pass: G0 min sample 16.68y; G1 cross-script replay of the committed U56 anchor
  **|dSharpe| 3.72e-05** (15.80% / 1.1537 / -19.13% full, 1.1857 OOS); G2 18 of 18 published; G3
  two tuned parameters; G4 max realised weight sum **0.750000** (no leverage, no shorting); G5 the
  chooser reads no row on or after 2017-01-01; G6 the ensembles genuinely differ from the anchor
  book — max |W_ens - W_anchor| **7.27e-02**, published rather than asserted, so a null reading
  could not have been a silent no-op; G7 the concentration match is real, worst |gap| **0.450
  names**. Survivorship (rule 9): U56/B136 are current-constituent lists and SMALL a current
  sub-$2B screen (54 tickers with max_1d_move >= 1.0 dropped, 665 kept), so every level is an upper
  bound; what is read here is a GAP between a book and its own twin on identical names and days.

  **NO RULES CHANGE.** Script `research/backtests/2026-09-19_convention-ensemble-vs-concentration-matched_B.py`.

## 2026-09-19 — idea 1409 (lane cloud): is the incumbent's 4b DD MARGIN a LOOKBACK-SKIP ARTEFACT? **ANSWERED YES — THE COMMITTED PASS IS A LOOKBACK CONVENTION. KILL (capital), NO NEW BOOK, NO RULES CHANGE — AND A CONFIRMED CAVEAT ON THE STANDING 2026-09-04 INCUMBENT.**

  Idea 1257 priced the composite's leg SUBSETS but froze each leg's own (skip, length). The 12-1
  leg's **21-day skip** decides whether the book buys what has just fallen or what has just risen —
  whether it runs INTO or AWAY FROM a crash — which is exactly where a −19.13% is made. It had
  never been walked.

  **THE GRID.** SKIP {0, 5, 10, 21, 42} x LONG {189, 252} on the composite's FIRST leg only; the
  other two legs (0, 126) and (0, 63), N = 20, H = 126, gross 0.75, MAXVOL 0.60, the 200d MA gate,
  the weekly cadence, 10 bps and t+1 all frozen. Three panels, **all 30 cells published**.

  **THE BAR WAS PRE-REGISTERED AND IT IS EXCEEDED BY 4.8x.** Stated in the script header before the
  numbers: if the U56 DD margin's spread across the 10 cells exceeds the incumbent's own
  **+1.1028 pp**, the committed pass is a convention. **The spread is 5.3173 pp** (−4.2145 at
  (21, 189) to +1.1028 at (21, 252)). Holding LONG at the incumbent's own 252 and moving the SKIP
  ALONE, the spread is still **1.5635 pp** — larger than the whole margin.

  **THE INCUMBENT'S CELL IS THE ONLY ONE OF THE TEN THAT PASSES 4b.** U56 **1 of 10**, B136 0 of 10,
  SMALL 0 of 10; **4a 0 of 30**. On U56 the CAGR, H1 and H2 legs pass at 10 of 10 and the DD leg at
  1 of 10 — the same one-leg story the record has told eight times, now localised to a lookback
  convention.

  **AND THE PERFORMANCE EVIDENCE DOES NOT SELECT IT.** At LONG = 252 the five skips run Sharpe
  **1.1322 .. 1.1556** at **89-91% name overlap** with the anchor book, and the full-sample argmax
  is **skip 10, not 21**. The four non-anchor skips fail the DD cap by 0.18-0.46 pp. **Two of them
  BEAT the anchor out of sample and still fail on drawdown**: skip 10 (OOS 18.17% / **1.2261** /
  −20.67%) and skip 42 (OOS 18.40% / **1.2329** / −20.41%) against the anchor's 17.32% / 1.1857 /
  −19.13%.

  **WHAT RESOLVES AND WHAT DOES NOT.** Under a PAIRED circular-block bootstrap (400 reps x 63-row
  blocks, seed 20260919, identical block starts), **4 of 27 non-anchor cells resolve |t| > 2 against
  the anchor and 0 of the 4 beat it**; median |t| 0.62. All four are LONG = 189 cells — dropping the
  long leg to 189 costs U56 a mean **−3.18 pp** of DD margin. **The SKIP dial at LONG = 252 is
  UNRESOLVED (all |t| <= 0.60)** and is reported as such: the record has no evidence that 21 is
  better than 0, 5, 10 or 42, only that it is the one that happens to clear the cap.

  **RULE 8 (IS = warm-up..2016-12-31, 2017-2026 read ONCE).** The IS-Sharpe chooser lands on the
  anchor **(21, 252)** on U56 and loses on the other two panels — **(0, 252)** on B136 (−0.0326 of
  OOS Sharpe, −0.62 pp of MaxDD) and **(10, 189)** on SMALL (−0.1788, −7.37 pp). Mean OOS Sharpe
  minus the frozen anchor **−0.0705**, **0 of 3 panels positive**; OOS 4b 1 of 3, 4a 0 of 3.
  **Touching the lookback convention buys nothing out of sample — so freeze it — but the committed
  +1.10 pp should be read as ONE DRAW FROM A 5.32 pp BAND, not as a property of the strategy.**

  GATES all pass: G1 cross-script replay of the committed anchor **|dSharpe| 3.7e−05** (15.80% /
  1.1537 / −19.13% full, 1.1857 OOS); G2 skip < long at all 30 cells; G3 30 of 30 published; G4 two
  tuned parameters; G5 the chooser reads no row on or after 2017-01-01; G6 max realised weight sum
  **0.750000** (no leverage, no shorting); G7 the legs genuinely differ — max |score − anchor score|
  **3.31e−01**, published rather than asserted, so a null reading could not have been a silent
  no-op. Survivorship (rule 9): U56/B136 are current-constituent lists and SMALL a current sub-$2B
  screen (54 tickers with max_1d_move >= 1.0 dropped, 665 kept), so every level is an upper bound;
  what is read here is a SPREAD across one dial on identical names and identical days.

  **NO RULES CHANGE.** Script `research/backtests/2026-09-19_lookback-skip-artefact_cloud.py`.

## 2026-09-19 — idea 1405 (lane cloud): does a TRAILING EQUITY STOP on the incumbent's OWN BOOK buy the BINDING 4b DD LEG? **ANSWERED NO — THE BRAKE IS REAL, IT SHALLOWS THE BINDING LEG, AND AT MATCHED EXPOSURE IT IS WORTH NOTHING ON 216 OF 216 CELLS. KILL (capital), NO NEW BOOK, NO RULES CHANGE.**

  The standing 2026-09-04 KEEP-4b incumbent (U56, N = 20, H = 126, gross 0.75, weekly Fri-decide /
  Mon-trade, 10 bps, t+1) passes on one leg's margin: MaxDD −19.13% against a −20.23% cap, **+1.10
  pp**, with only 0.046 of gross of headroom (idea 1194). Every prior attack went at the SIGNAL.
  An equity-curve brake goes at the leg itself: it predicts nothing, it reacts to the book's own
  realised loss.

  **THE GRID.** DEPTH {0.05, 0.075, 0.10, 0.125, 0.15, 0.20} x FRAC {0, 0.25, 0.50, 0.75, 1.00} at
  the frozen incumbent, on three panels. RESTORE {SAME, HALF, PEAK} is a REPORTED axis, not a third
  dial — rule 8 runs separately inside each convention, so no arm has more than two free parameters.
  **All 270 cells published** in `.grid.csv`. The brake decides at rebalance row t from the book's
  own NET equity through row t−1 only, on an already-lagged grid; it touches EXPOSURE, never
  selection, so the frame is built once and scaled.

  **THE BRAKE WORKS — AND THAT IS NOT THE QUESTION.** U56's 4b DD margin runs **+1.10 pp frozen to
  +13.62 pp** at (SAME, 0.05, 1.00). 4b passes **59 of 90** U56 cells, 6 of 90 B136, **0 of 90**
  SMALL. **4a: 0 of 270.**

  **THE CONTROL DECIDES IT.** A brake that shallows drawdown by holding less stock is a gross dial
  in a costume, so every one of the 216 biting cells is scored against its OWN **exposure-matched
  FLAT gross cut** (fine ladder 0.20..0.75 by 0.01, controls not dials), gap scored by a PAIRED
  circular-block bootstrap (400 reps x 63-row blocks, seed 20260919, identical block starts).
  Against that twin the brake's **median MaxDD edge is −0.01 pp** (U56 −0.002, B136 −0.165, SMALL
  +0.105) and its **median Sharpe edge −0.1009**. **90 of 216 biting cells resolve |t| > 2 and
  0 of the 90 favour the brake**; OOS, 31 resolve and 0 favour it. Only **7 of 216** cells show any
  positive Sharpe gap at all. Of U56's 41 biting 4b passes, median Sharpe gap vs twin **−0.0274**,
  best MaxDD gap **+3.01 pp**, and the 7 that resolve all resolve AGAINST the brake.

  **THE ONE HONEST CELL, REPORTED AS UNRESOLVED.** U56 / SAME / depth 0.05 / frac 0.25: CAGR 14.02%,
  Sharpe 1.1522, MaxDD **−16.54%** (DD margin **+3.69 pp** against the frozen +1.10 pp), OOS Sharpe
  **1.2024** against the anchor's 1.1857. It buys **+1.15 pp** of MaxDD over its g = 0.69 twin for
  **−0.0013** of Sharpe at **t = −0.04**. Inside its own SE. Not an edge. At depth 0.20 the brake
  **never fires on U56** at all — the book's own weekly-grid peak-to-trough never reaches −20%.

  **RULE 8 (IS = warm-up..2016-12-31, 2017-2026 read ONCE).** The IS chooser picks **FRAC = 0 — the
  frozen incumbent — on 7 of 9 (panel, restore) arms**, including all three U56 and all three B136
  arms. Mean OOS Sharpe minus the frozen anchor **−0.0020**; the two SMALL arms that do brake land
  −0.0189 and +0.0012. U56 OOS anchor **17.32% / 1.1857 / −19.13%** against SPY 15.26% / 0.8738 /
  −33.72% and live RULES v2 9.46% / 1.2769 / −12.05%. OOS 4b among the 9 arms: 3 of 9, all the
  untouched anchor; 4a 0 of 9.

  GATES all pass: G1 cross-script replay of the committed 2026-09-04 U56 anchor **|dSharpe| 3.7e−05**
  (15.80% / 1.1537 / −19.13% full, 1.1857 OOS); G2 the FRAC = 0 cell is bit-identical to the frozen
  book at all 18 (depth, restore) cells, max |dret| **0.000e+00**; G3 270 of 270 published; G4 two
  tuned parameters per arm; G5 the chooser reads no row on or after 2017-01-01; G6 max realised
  weight sum **0.750000** (no leverage, no shorting); G7 feed-lag sensitivity published.
  Survivorship (rule 9): U56/B136 are current-constituent lists and SMALL a current sub-$2B screen
  (54 tickers with max_1d_move >= 1.0 dropped, 665 kept), so every absolute level is an upper bound;
  what is read here is a CONTRAST between a braked book and its own twin on identical names and days.

  **NO RULES CHANGE.** Script `research/backtests/2026-09-19_trailing-equity-stop-on-the-incumbent_cloud.py`.

## 2026-09-19 — idea 1194 (lane C): how many committed 4b PASSES COLLAPSE under a GROSS-FREE KEY? **ANSWERED NO — THE RE-KEY IS NOT A DE-DUPLICATION, IT ERASES THE DIAL THAT DECIDES THE VERDICT. KILL (re-key), KILL (dial), NO NEW BOOK, NO RULES CHANGE — AND ONE CONFIRMED CAVEAT ON THE STANDING INCUMBENT.**

  Idea 1189 recommended keying a 4b pass on `(panel, N, cadence, H)` with GROSS as an ATTRIBUTE,
  and that re-key collapsed its own 14 passes to 8 (0.43 duplicated). The re-key is sound only if
  a 4b PASS is INVARIANT to gross within a book. **It is not, and the reason is mechanical.**

  **SHARPE IS FLAT IN GROSS AND THE TWO 4b LEVEL LEGS ARE NOT.** On 270 real books — 3 panels x
  6 N {10,15,20,25,30,40} x **15 gross rungs 0.30..1.00**, every other byte the frozen 2026-09-04
  incumbent (H = 126, weekly Fri-decide/Mon-trade, 10 bps, t+1, 260-row warm-up), **all 270
  published** — U56 N=20 moves **Sharpe 1.1520 -> 1.1542 across the WHOLE ladder (swing 0.0022;
  OOS swing 0.0029)** while CAGR runs 6.26% -> 21.14% and MaxDD −7.99% -> −24.93%. The 4b CAGR
  floor therefore binds from BELOW and the 4b DD cap from ABOVE, and a pass is a contiguous
  **INTERVAL IN GROSS** — contiguous at **18 of 18 families** (G7 tested, not asserted).

  **SO THE KEY CANNOT DROP GROSS.** 4b passes at **49 of 270** cells; median interval width is
  **2.5 of 15 rungs** (large-cap families 4.5, widest 7); and **only 26 of 49 passing cells (53.1%)
  still pass at BOTH g−0.05 and g+0.05**. Two cells sharing `(panel, N, cadence, H)` and differing
  only in gross hold the SAME NAMES ON THE SAME DAYS and return opposite 4b verdicts. Collapsing
  them does not remove a duplicate; it removes the only field that distinguishes a pass from a fail.
  **4a: 0 of 270.**

  **AND THE RE-KEY IS UNAPPLICABLE TO 99.3% OF THE RECORD ANYWAY.** Mechanical census of
  LEADERBOARD.md (7,805 table rows; regexes and recall limits published in the script, counts a
  LOWER bound): **1,295** rows assert a 4b PASS. Of those, **322 (24.9%) state their gross** and
  only **9 (0.7%) state the full `(panel, N, cadence, H)` key**. The record cannot be re-keyed
  mechanically because it was never stamped.

  **THE CAPITAL FINDING — THE FROZEN INCUMBENT IS THE LAST PASSING RUNG OF ITS OWN LADDER.** U56
  N=20: 4b DD margin **+1.1028 pp at g = 0.75** and **−0.0797 pp at g = 0.80**. The slope is
  **−24.19 pp per unit gross**, so the headroom is **0.0456 of gross — 0.91 of ONE 0.05 rung.**
  Symmetrically the CAGR floor is 0.96 pp away at g = 0.55 and fails at 0.50. In **ALL FOUR**
  large-cap families whose passing interval contains 0.75, **0.75 is the TOP EDGE**; no large-cap
  family in this grid passes 4b above it. Eight prior runs localised the binding DD leg; this one
  prices its remaining travel in the one dial that moves it.

  **RULE 8 (IS = warm-up..2016-12-31, 2017-2026 read ONCE).** Letting a chooser touch gross buys
  nothing: OOS Sharpe(C_FULL, N and g free) − OOS Sharpe(C_NFREE, g frozen at 0.75) =
  **−0.0003 / +0.0041 / −0.0001** on U56 / B136 / SMALL. Because Sharpe is flat in gross the
  IS-Sharpe chooser picks **g = 1.00 on all three panels** and then **fails 4b on DD everywhere**.
  The frozen anchor (N=20, g=0.75) beats both choosers OOS on U56 — **17.32% / 1.1857 / −19.13%**
  against C_FULL 18.93% / 1.1213 / −29.09% and C_NFREE 14.17% / 1.1216 / −22.46% (SPY OOS
  15.26% / 0.8738 / −33.72%, live RULES v2 OOS 9.46% / 1.2769 / −12.05%) — and is the only U56 arm
  of the three that passes 4b. **Freeze both dials.**

  SMALL663 is **0 of 90** and fails H1, H2 and OOS at every rung.

  GATES all pass: G1 incumbent replay 15.80% / **1.1537** / −19.13% against the committed
  15.80% / 1.1537 / −19.13% (|dSharpe| **3.7e-05**, floor 5e-3); G2 max |gross deviation| 3.3e-16;
  G3 270 of 270 cells published; G4 exactly two tuned parameters (N, gross); G5 the chooser reads
  no row on or after 2017-01-01; G6 bit-identical recompute; G7 contiguity tested; G8 census
  regexes and recall published. Survivorship (rule 9): U56/B136 are current-constituent lists and
  SMALL a current sub-$2B screen, so every absolute level is an upper bound and every 4b pass an
  optimistic one; the headline is a WIDTH read over one panel on one set of days.

  **NO RULES CHANGE.** Script `research/backtests/2026-09-19_gross-free-key_C.py`.

## 2026-09-19 — idea 1413 (lane B): does a PANEL-BREADTH THROTTLE on GROSS buy the BINDING 4b DD LEG, against its OWN EXPOSURE-MATCHED FLAT CUT? **ANSWERED NO — THE SIGNAL IS REAL, THE REPAIR IS REAL, AND AT MATCHED EXPOSURE IT IS WORTH NOTHING ON 90 OF 90 CELLS. KILL (capital), NO NEW BOOK, NO RULES CHANGE.**

  The standing 2026-09-04 KEEP-4b incumbent (U56, N = 20, H = 126, gross 0.75, weekly, 10 bps,
  next-row) passes on one leg's margin: MaxDD −19.13% against a −20.23% cap, **+1.10 pp**. Eight
  consecutive runs found the DD leg is the only one that ever binds, and idea 1399 localised it to
  **34 short-fill rebalance rows**. Short fill is a breadth signal read at its last possible moment —
  the pool must fall below TWENTY names before the book holds a cent of cash. This run asks whether
  reading breadth EARLIER buys the leg.

  **THE PREMISE IS FACTUALLY TRUE.** On U56's 923 post-warm-up decision rows, panel breadth (the
  share of priced, investable names above their 200d with vol20 < 0.60) is below 0.50 at **162** rows
  and below 0.30 at **73**, against **98** short-fill rows, and the low-breadth rows sit exactly where
  the drawdown is made (2009: 14, 2022: 28, 2020: 5). A throttle at b0 = 0.70 bites on **41.0%** of
  rows against short fill's 3.7%.

  **AND THE REPAIR WORKS, ON ITS FACE.** Scaling gross by `min(1, (b_s/b0)**p)`, read at the decision
  row and applied the next row: **all 25 biting U56 cells have a SHALLOWER MaxDD than the incumbent**
  (−19.13% → **−13.55%** at p = 3.0 / b0 = 0.70), the 4b DD margin goes +1.10 pp → **+6.68 pp**, and
  **4b passes at 30 of 30 U56 cells**. Two dials and no more (p, b0); 30 cells per panel, **90 in
  all, every one published**.

  **THEN THE CONTROL EATS IT, AND THE CONTROL IS THE WHOLE EXPERIMENT.** Idea 1189 established that
  Sharpe is flat in gross, so any de-grossing slides one book along a fixed-Sharpe CAGR-vs-drawdown
  line. So every throttled cell here is judged against a **FLAT-GROSS book at that cell's OWN realised
  mean target gross**, same weight frame, same tape, same cost. **Paired circular-block bootstrap
  (400 × 63 rows, seed 20260919, identical blocks): of the 75 biting cells across three panels,
  dSharpe is inside 2 SE at 75 and dMaxDD is inside 2 SE at 75. The largest |t| ANYWHERE in the grid
  is 1.59 on Sharpe and 1.93 on MaxDD.** U56 means: dSharpe **−0.0003**, dMaxDD **+1.08 pp**, dCAGR
  **−0.57 pp**. The matched flat cut reaches −15.33% on U56 with no signal at all and also passes 4b
  at 30 of 30.

  **THE TIMING IS NOT FREE — IT IS STRICTLY DEARER.** U56 annualised turnover runs **2.77 → 4.27
  turns/yr** across the throttle grid while the matched flat control runs **2.77 → 2.20**. At the most
  aggressive cell the throttle trades **94% more than its own control** to reach a drawdown 1.78 pp
  shallower — a gap inside 0.50 SE — and gives up 0.79 pp of CAGR and 0.024 of Sharpe doing it.

  **B136 IS THE CLEANEST STATEMENT: THE CONTROL WINS OUTRIGHT.** The throttle passes 4b at **6 of 30**
  B136 cells; its own exposure-matched flat cut passes at **24 of 30**. On the second large-cap panel,
  de-grossing on a breadth signal is strictly worse than de-grossing on nothing. SMALL663 is **0 of 30
  both ways** and fails all five 4b legs. **4a 0 of 180 books.**

  **RULE 8: THE AXIS IS NULL TO AN OPERATOR TOO.** (p, b0) chosen on warm-up..2016-12-31 ONLY by IS
  net Sharpe, ties to the lowest p (do nothing), with a declared IS-Calmar control; 2017-2026 read
  ONCE. **Both choosers pick p = 0 — the incumbent — on U56, OOS delta +0.000000.** On B136 the
  IS-Sharpe chooser moves and loses **−0.0335** of OOS Sharpe; on SMALL both move and lose **−0.3195**
  and **−0.2471**. The ex-post best OOS U56 cell (p = 3.0 / b0 = 0.60, OOS 14.54% / **1.2538** /
  −13.48% against the incumbent's 17.34% / 1.1862 / −19.13%) is **reported, not claimed**: no declared
  chooser reaches it and its full-sample gap over its own matched flat is 0.09 SE.

  **GATES 6/6.** G1 p = 0 is b0-invariant, worst spread **0.000e+00**. G2 the p = 0 cell replays the
  committed incumbent to **2.51e-03** — inside the tape-vintage floor, OUTSIDE 5e-4, published rather
  than smoothed (`data/prices.csv` is restated daily, idea 1272). G3 at p = 0 the matched flat control
  IS the throttled book, **0.000e+00**. G4 the chooser reads no row ≥ 2017-01-01, asserted in code.
  G5 mean target gross non-increasing in p at **15 of 15** ladders. G6 exactly two tuned parameters.
  Deterministic, offline, 28s.

  **SURVIVORSHIP (rule 9).** U56/B136 are current constituents; SMALL is the current sub-$2B screen
  less 54 tickers with `max_1d_move >= 1.0`. Delisted, acquired and bankrupt names are absent from
  every panel, which flatters the books **and the breadth series itself** — a name that collapsed is
  not in breadth's denominator — so the throttle is measured on an OPTIMISTIC signal and this null is
  if anything generous. Every 4b pass count is an upper bound.

  **WHAT THIS ADDS.** A ninth consecutive mechanism that cannot move the incumbent's sole binding leg
  on its own account. The new content is the **control**: this is the first run to price an
  exposure-TIMING mechanism against an exposure-MATCHED flat cut rather than against the incumbent.
  **ONE RECOMMENDATION IS LOGGED FOR THE SUNDAY REVIEW, NOT APPLIED (rule 6): a 4b pass bought by
  de-grossing — timed or untimed — should be published beside its own exposure-matched flat control,
  because at matched exposure the timing was worth nothing on 90 of 90 cells here.**

## 2026-09-19 — idea 1198 (lane C): how many committed RUNNER-EQUIVALENCE GATES were read through a SKIPNA MAX, and did the skip cover any cell OUTSIDE the warm-up? **ANSWERED — THE MAJORITY BASIS IS GENUINELY BLIND, AND IT COVERED NOTHING PUBLISHED. KILL as a dial, CONFIRM the infrastructure.**

  Idea 1191's G1b found `engine.backtest` emits NaN in `returns`, because `engine.py`'s
  `weights.reindex(...).fillna(0.0).shift(1)` never fills the row the shift vacates: the engine
  rebalances unconditionally at i = 0, reads an all-NaN target, carries `cur = NaN` to the first
  scheduled rebalance, and NaNs the turnover at both rows. 1191 observed that both rows sit inside
  the 260-row warm-up, but also that **no gate has ever checked it**, because `pandas.Series.max()`
  SKIPS NaN while `ndarray.max()` PROPAGATES it. This run settles both halves.

  **THE CENSUS IS REAL. 279 of 459 engine-equivalence gate lines (60.8%), across 341 of 1,209
  committed scripts, are on the SKIPNA_PANDAS basis; 127 (27.7%) are STRICT_NUMPY and 53 (11.5%)
  NaN-aware. 219 of 341 scripts (64.2%) carry NO NaN-propagating gate at all.** C2 runs the
  blindness rather than asserting it: a CLEAN difference reads 2.776e-17 on both bases; inject ONE
  NaN at post-warm-up row 3000 and the skipna basis still reads **2.776e-17, unchanged**, while the
  strict basis reads **nan**. And the record's OWN gate vector (FAST runner minus engine.backtest)
  **already carries 2 NaN cells** — every skipna gate in the record has been reading past NaN all
  along and reporting a clean 1e-17.

  **BUT THE SKIP COVERED NOTHING PUBLISHED, AND THAT IS NOW MEASURED RATHER THAN ASSUMED.** The
  canonical gate re-run on ndarray at 3 panels x 4 cadences x 2 pairs gives **0 of 24 readings with
  a post-warm-up NaN**, and post-warm-up max |FAST − ENGINE| of **8.327e-17** over the whole grid.
  The C1 census puts every NaN at row 0 and the first rebalance-application row at **24 of 24**
  (panel, cadence, book) cells — max index **61**, the Q cadence, against a 260-row warm-up — and
  the NaN'd turnover charge is **0.00 bps at all 24**, because no book holds a position that early
  in its own tape. The only way a NaN can reach a published window is a window starting at row 0 of
  its own `backtest()` call: **1 of 2,511 committed call sites** passes a pre-sliced frame
  (`2026-09-11_is-n_elig-...-mislabelling_cloud.py`) and it reads from row 260 of that slice.

  **SECONDARY FINDING, AND IT IS NEW: the defect's REACH is wider than 1191 read it.** G3 as
  pre-declared ("ENGINE == REPAIRED bit-for-bit after the last NaN row") **FAILS at 4.857e-17**, and
  the failure is published rather than swapped out. The cause is not the book: pandas'
  `DataFrame.sum(axis=1)` switches accumulation kernel when the frame carries a NaN **anywhere**, so
  the engine's NaN weight rows (56 to 43,920 cells per run) perturb **every other row too**. G3b
  demonstrates the kernel switch on a synthetic frame. The magnitude is 15 orders of magnitude below
  any published digit — G3a, the exact restatement (≤ 1e-15), PASSES on all 24 cells.

  **CAPITAL. The frozen 2026-09-04 incumbent (N = 20, H = 126, gross 0.75, weekly, 10 bps, t+1)
  priced through all three runners — engine.backtest as committed, a NaN-REPAIRED local copy, and
  the record's segment FAST runner — is ONE BOOK on all three panels**: worst within-panel
  full-sample Sharpe spread **2.220e-16**, identical 4a and 4b verdicts at 9 of 9 cells. U56
  **15.80% / 1.1537 / −19.13%**, OOS 17.32% / 1.1857 / −19.13%, **4b PASS**; B136 16.06% / 1.0654 /
  −20.74%, **4b FAIL:DD**; SMALL 7.81% / 0.5092 / −36.51%, 4b FAIL on all five legs. **4a 0 of 9.**
  G1 replays idea 1350's committed head-vintage U56 anchor at dev **+0.0000 / −0.0000 / +0.0000**.
  So the standing U56 4b pass is **runner-independent**: it is not an artefact of which runner
  produced it, and the record's fast runners are certified against the engine to 1e-16.

  **RULE 8: KILL AS A TUNED DIAL — the axis is exactly null.** The IS chooser (RUNNER by argmax IS
  net Sharpe on warm-up..2016-12-31, ties to ENGINE = do nothing, 2017-2026 read ONCE) picks ENGINE
  on 3 of 3 panels and the OOS delta is **+0.000000** on every one. A dial that cannot move a book
  is not a dial. (SMALL's ex-post best OOS reads FAST, at a 1e-16 tie — reported, not claimed.)

  **GATES 19/20**, the one failure being G3 in its pre-declared form, published with two exact
  restatements that pass. G2 REPAIRED carries 0 NaN at all 24 cells; G7 determinism 0.000e+00; G6
  the chooser reads no row ≥ 2017-01-01; G5 exactly two tuned parameters (RUNNER, BASIS), with
  PANEL / CADENCE / GROSS / COST reported at every value and never chosen on.

  **NO NEW BOOK AND NO RULES CHANGE.** `engine.py` is NOT modified — the repair exists only as a
  local copy so the defect could be priced; on this evidence installing it would change no published
  figure and would reset every committed replay anchor, so it should ride a RULES change rather than
  lead one. **ONE RECOMMENDATION IS LOGGED HERE FOR THE SUNDAY REVIEW, NOT APPLIED** (PROTOCOL.md
  untouched): a runner-equivalence gate should state its comparison basis and read the difference on
  `.values`, i.e. `float(np.abs((a - b).values).max())` with an explicit NaN count, so that a future
  fast runner that diverges by NaN cannot pass. Offline, deterministic, ~210s. Survivorship (rule 9):
  U56 / B136 are current-constituent lists and SMALL a current sub-$2B screen, so the absolute levels
  quoted are upper bounds — the bias is orthogonal to this run's question, which is a property of the
  arithmetic and not of the names.

## 2026-09-19 — idea 1403 (lane B): does the 2026-09-04 KEEP-4b BOOK SURVIVE the LIVE BOOK's OWN NO-RE-SPREAD SIZING CONVENTION? **YES ON U56 — AND ON B136 THE RE-SPREAD WAS BREAKING THE DD LEG ALL ALONG. KILL as a tuned dial.**

  RULES v2 clause 4 is explicit — "Do NOT re-spread the gross over the IN names: a re-grossed book
  is a different, unpriced book (idea 81)". The standing 2026-09-04 KEEP-4b candidate (N=20 slots,
  H=126, gross 0.75, weekly, 10 bps, t+1), on which every capital run of the last fortnight is
  built (1350, 1358, 1366, 1369, 1373, 1377), does the OPPOSITE: its slot is `gross / n`, not
  `gross / N`. **G9's census puts a number on it — 34 of 922 U56 rebalance rows (3.69%) fill fewer
  than 20 slots, min n = 8, and they are 2009:14 / 2020:5 / 2022:15**, i.e. exactly the three
  episodes that make the drawdown the record calls this book's SOLE binding 4b leg. At the worst
  row the candidate puts 9.38% of NAV on each of eight names. No run had priced that.

  One dial interpolates the two conventions: `w_i = gross*(f/n + (1-f)/N)`, f=1 the committed
  candidate, f=0 the live book's fixed slot with the shortfall in CASH at 0%/yr. 5 rungs x 3 panels
  x gross {0.60, 0.75} = 30 cells, all published. **G1 replays idea 1350's committed head-vintage
  U56 anchor 15.80% / 1.1537 / -19.13% at dev +0.0000 / -0.0000 / +0.0000.**

  **H_PASS CONFIRMED — the pass is not an artefact of re-grossing.** U56 gross 0.75 at f=0 reads
  **15.49% / 1.1482 / -19.10%**, OOS **16.82% / 1.1731 / -19.10%**, clearing every 4b leg FULL and
  OOS (DD room +1.13 pp, CAGR room +4.91 pp, OOS Sharpe against SPY's 0.8738). Obeying the live
  rule costs **-0.31 pp of CAGR and -0.0055 of Sharpe** and buys 0.02 pp of drawdown.

  **THE SECONDARY FINDING IS THE BIGGER ONE. On B136 at gross 0.75 the committed 4b FAIL is a
  CONVENTION ARTEFACT:** f=1 draws down **-20.74%** against the -20.23% cap (FAIL:DD by 0.51 pp),
  f=0 draws down **-18.78%** and PASSES with +1.45 pp of room. Over all 30 cells the fixed slot
  passes 4b at **4 of 6** against the re-spread's **3 of 6** — it weakly dominates everywhere and
  is beaten nowhere. SMALL is the null control: **0 short-fill rows of 818**, so all five rungs are
  bit-identical (d = 0.0000).

  **H_DD REFUTED on U56** (predicted >= 0.5 pp shallower, actual +0.02 pp) **and confirmed on B136**
  (+1.96 pp). **H_CAGR half-refuted**: f=0 does cost CAGR, but the 4b CAGR floor never binds
  (+4.91 / +5.35 pp of room at f=0). **H_RES CONFIRMED** — paired 63-row block bootstrap, 400 reps,
  seed 20260919: U56 t **-1.79** FULL / **-1.69** OOS, B136 **-0.85 / -0.83**, SMALL exactly 0:
  unresolved on 3 of 3 panels, so obeying the live rule is FREE within the tape's resolution.
  **H_PICK CONFIRMED — rule-8 KILL as a dial**: the IS chooser picks f=0.00 on U56 and B136 and
  loses **-0.0126** and **-0.0050** of OOS Sharpe, and the ex-post best OOS rung is f=1.00 on both.
  `f` is a convention the rule book fixes, never a parameter to fit. **4a KILL at 30 of 30.**

  **GATES 18/20, with both failures PUBLISHED rather than swapped.** G3 as pre-declared ("all five
  rungs bit-identical on every full-fill row") FAILS on U56 (1.03e-04) and B136 (3.69e-04) by a
  known mechanism: the turnover charge on the FIRST day of a full-fill segment FOLLOWING a short
  one depends on the drifted weights carried out of that short segment. The exact restatements both
  pass on all three panels — **G3a** slot weight identical on every full-fill rebalance row
  (6.9e-18, double rounding on gross/N), **G3b** returns bit-identical on every full-fill day after
  the segment-start row (0.000e+00) — bounding the leak at 4 of 4448 days on U56 and 2 of 4448 on
  B136. G2 deployed-gross identity worst |dev| 2.2e-16; G4 30 of 30 cells; G5 exactly two tuned
  parameters (f, panel — GROSS reported at both 0.60 and 0.75); G6 chooser reads no row >=
  2017-01-01; G7 determinism exact; G8 mean deployed gross monotone in f on all three panels.

  Memo `research/backtests/2026-09-19_no-re-spread-sizing-convention_MEMO.md` carries the exact
  RULES wording. **NO RULES CHANGE THIS RUN**: the clause changes no selection and no exposure
  target, so it rides the next RULES change (the posture 1358 took). RULES.md, PROTOCOL.md,
  scan.py, bot.py and baseline.py untouched. Offline, deterministic, ~10s. Survivorship (rule 9):
  U56/B136 are current-constituent lists and the bias runs AGAINST the re-spread column — the eight
  names still eligible in Jan 2009 are eight names that survived to be listed today — so f=1 is an
  upper bound and the -0.31 pp cost of f=0 is itself an upper bound. Cash is priced at 0%/yr
  deliberately: idea 1358's SHY correction would flatter f=0, which carries the most cash.

## 2026-09-19 — idea 1377 (lane cloud): RANK-HYSTERESIS BUFFER in place of the 126-day MINIMUM HOLD. **ANSWERED NO — THE BUFFER KEEPS THE FAILURES OUT AND CANNOT BUY THE TURNOVER. KILL.**

  Idea 1366 put a number on the incumbent's calendar immunity: 14.48% / 15.57% / 30.61% of all held
  name-weeks on U56 / B136 / SMALL sit on names FAILING the book's own eligibility test at H=126. The
  queue's proposed repair was SIGNAL immunity — keep a name while it still passes the screen and its
  composite rank is inside b*N, evict it otherwise — on the argument that it should cut the same
  turnover without carrying failures. It does the first thing and not the second.

  Everything but the hold rule is byte-identical to the frozen 2026-09-04 book (same raw 3-leg
  composite, same above-200d and vol20 < 0.60 entry test, N=20, equal weight gross/n at 0.75, weekly,
  10 bps, t+1, 260-row warm-up). H=126 and H=0 are carried as control rows on every panel. G1 replays
  idea 1350's head-vintage anchor 15.80% / 1.1537 / -19.13% at max|dev| 3.7e-05; G3 shows b=1.0 under
  E+R is bit-identical to the H=0 control on all three panels; **G8 independently reproduces idea
  1366's failing-share triple (0.1514 / 0.1520 / 0.3009 against its 0.1448 / 0.1557 / 0.3061).**

  **H_FAIL CONFIRMED, H_TURN REFUTED — and that is the answer.** Under E+R (retain only while ELIGIBLE
  and inside b*N) the failing share is **0.00% at all 18 cells**. But turnover never returns to the
  incumbent's **2.75/yr**: the cheapest clean U56 rung is **4.44/yr (+61%)**, with b=1.0/1.5/2.0 at
  10.13 / 5.49 / 4.67. The mechanism is mechanical, not tuning — losing eligibility ALONE evicts 0.73
  names per rebalance, and the rank test evicts on top of that. The permissive mode R does reach
  1.96/yr at b=2.0, but only by letting failures back in (13.08% of held name-weeks). **Calendar
  immunity is buying a turnover reduction that signal immunity cannot replicate at any b.**

  **WHAT IT DOES BUY, AND THE PRICE.** This is the first mechanism in the record to shallow the U56
  MaxDD at scale: **+1.63 / +1.90 / +3.87 pp** at b = 1.5 / 2.0 / 3.0 (E+R), widening the 4b DD margin
  **+1.10 -> +2.73 / +3.01 / +4.97 pp**. It is still not worth buying: the exchange rate is **0.58 /
  0.58 / 0.97 pp of drawdown per pp of CAGR** on a leg U56 ALREADY PASSES, CAGR falls **15.80% ->
  12.99 / 12.54 / 11.80%**, the CAGR-floor margin falls **5.22 -> 2.40 / 1.95 / 1.21 pp**, and
  **Calmar FALLS at every rung (0.826 -> 0.742 / 0.728 / 0.773)**. PARK for U56 E+R as a drawdown
  instrument; not a KEEP.

  **THE DIAL SATURATES, AND THE PRETTIEST CELL IS AN ARTEFACT.** U56 has 55 investables, so b*N = 60
  exceeds the whole pool and the rank test CANNOT BIND at b >= 2.75: b = 3.0 / 4.0 / 6.0 are
  bit-identical at both modes. Under mode R that cell evicts **0.00 names per rebalance** — a literal
  BUY-AND-NEVER-SELL book, not a hysteresis buffer. It posts the run's best headline (Sharpe **1.3216**,
  MaxDD -16.91%, turnover 0.91/yr, 4b PASS) and it is published as an artefact: the paired circular-block
  bootstrap (400 reps x 63-row blocks, seed 20260919, identical blocks both sides) makes its return
  difference **NEGATIVE and resolvable — FULL t -2.34, OOS t -2.20** — so the +0.168 of Sharpe is pure
  denominator. Saturation thresholds, now on the record: **U56 2.75, B136 6.75, SMALL 33.25.**

  **BOTH KEEP PATHS.** 4a **0 of 42**. 4b **11 of 42 and all 11 on U56** (2 of them the H=126 and H=0
  controls). **B136 0 of 14** — under mode R the buffer makes its drawdown WORSE (-22.7% to -27.8%
  against -20.7%). **SMALL 0 of 14.** Binding legs across the 31 failures: DD 23, H2 14, OOS 13.

  **RULE 8 (b chosen on warm-up..2016-12-31, ties to the LARGEST b, 2017-2026 read ONCE).** The
  saturation makes the chooser pick b=6.0 on 5 of 6 (panel, mode) cells. **U56 E+R loses -0.0314 of OOS
  Sharpe** and never finds the ex-post best rung (b=2.0); **B136 E+R loses -0.1204**. The two positive
  deltas are both unusable: U56 mode R's +0.0562 IS the never-sell artefact, and SMALL's +0.1077 /
  +0.1038 sit on a panel that fails 4b at 0 of 14. **Fifth dial in a row to fail rule 8 on the live
  panel** (1358 sleeve, 1362 N, 1366 H, 1369 cluster cap, 1373 inverse-vol).

  Gates **7/7**, offline, deterministic, 11 s, 42 rows + 42 bootstrap rows + 6 rule-8 rows all
  published. **No memo and no RULES change** (KILL).

## 2026-09-19 — idea 1369 (lane cloud): CLUSTER CAP on the incumbent's top 20. **THE DIVERSIFICATION DEFECT IS REAL AND THE OBVIOUS REPAIR IS A KILL — CAPPING A CLUSTER MAKES THE DRAWDOWN DEEPER.**

  Selection inputs, eligibility, slot count (N=20), min-hold (H=126), gross (0.75), cadence and costs
  held byte-identical to the frozen 2026-09-04 book; gate G1 replays idea 1350's committed head-vintage
  anchor 15.80% / 1.1537 / -19.13% at max|dev| 3.7e-05, and G3 shows cap=20 is bit-identical across both
  RHO controls on all three panels. Convention FILL: a candidate whose cluster is full is SKIPPED and the
  slot goes to the next name down the SAME ranking, so the cap changes WHICH names are held and nothing
  else — not N, not gross, not the eligibility test, not the equal weighting. Clustering is causal and
  deterministic (leader algorithm at correlation >= RHO on the trailing 252 rows ending at the decision
  row, refreshed the first rebalance of each calendar year, labels frozen between refreshes; RHO
  published at 0.50 and 0.65 as a control, never chosen on).

  **H_BIND CONFIRMED — the incumbent really is a one-theme book.** The mean largest cluster among its 20
  slots is **9.20 names at RHO 0.65 and 13.63 at RHO 0.50** on U56 (7.77 / 12.93 on B136), and the book
  spends **78.4% / 98.2%** of held days with some cluster over 5 slots. On SMALL the statistic is inert
  (1.55 / 3.37 of 20) — small caps do not co-move enough for the cap to bite, and cap=6 is bit-identical
  to uncapped there.

  **H_DD FAILS AT EVERY RUNG. U56 KILL.** Against the uncapped -19.13%, MaxDD is **DEEPER** at cap
  2/3/4/5/6 by **-1.62 / -0.28 / -2.53 / -1.43 / -3.40 pp** (RHO 0.65), taking the 4b DD margin from
  **+1.10 pp to negative at 9 of the 10 capped cells**, while CAGR falls **15.80% -> 12.68-14.25%** and
  Sharpe **1.1537 -> 1.0456-1.1531**. The mechanism is not subtle: the cap forces the book down its own
  ranking into weaker names without removing the market beta that actually produces the drawdown. The
  paired circular-block bootstrap (400 reps x 63-row blocks, seed 20260919, identical blocks both sides)
  puts the return difference **NEGATIVE at 10 of 10 U56 cells and resolvable at 7** (FULL t -1.59..-2.88,
  OOS t -1.95..-3.25; cap=4 OOS **t -3.25**). B136 and SMALL are unresolved at 20 of 20 (|t| <= 1.49).

  **BOTH KEEP PATHS.** 4a **0 of 36** (live RULES v2's -12.05% MaxDD stays out of reach for a growth
  book). 4b **5 of 36** — and **2 of the 5 are the uncapped incumbent itself**. The only capped survivors
  are U56 cap=4/RHO 0.50 (DD margin +0.10 pp) and cap=3/RHO 0.65 (+0.83) — both strictly worse than the
  incumbent's +1.10 — plus B136 cap=6/RHO 0.65 at +0.02 pp. The binding leg is the DD cap at **27 of 31**
  failures. SMALL fails all five legs at every cap.

  **RULE 8 (cap chosen on warm-up..2016-12-31, ties to the LOOSEST cap, 2017-2026 read ONCE).** U56 picks
  **cap=6 (RHO 0.50) and cap=5 (RHO 0.65) and LOSES -0.1156 / -0.1211 of OOS Sharpe**; the ex-post best
  OOS cap is **20, i.e. no cap, at both RHOs**. The dial is anti-selected on the live panel. B136 picks
  cap=2 for +0.0880 at RHO 0.50, but that cell fails 4b on the DD cap by **0.046 pp** and RHO is a
  control, not a third dial. SMALL's +0.02 is on a panel that fails 4b at 0 of 12.

  **WHAT THE RECORD SHOULD CARRY:** the incumbent's concentration is now a measured number rather than a
  worry, and the standard fix is priced and rejected. Gates **8/8**, offline, deterministic, 12 s, 36
  cells + 30 bootstrap rows + 6 rule-8 rows all published. **No memo and no RULES change** (KILL).

## 2026-09-19 — idea 1373 (lane C): INVERSE-VOL SLOT WEIGHTING on the incumbent's 20 slots. **A DRAWDOWN INSTRUMENT, NOT A SHARPE ONE — AND ON THE LIVE PANEL THE DRAWDOWN IS NOT FOR SALE AT A PRICE WORTH PAYING.**

  Selection, eligibility and slot count held byte-identical to the frozen 2026-09-04 book (gate G3:
  p=0 reproduces it exactly, and G1 replays idea 1350's committed head-vintage anchor 15.80% /
  1.1537 / -19.13% at max|dev| 3.7e-05); gross stays 0.75; only the 20 slot weights move, w
  proportional to vol^-p. This is NOT the SCORE vol scaler the 2026-09-04 KEEP killed.

  **U56 KILL.** p=1 shallows MaxDD **+2.64 pp** (-19.13% -> -16.49%), widening the 4b DD margin
  **+1.10 -> +3.74 pp** — a leg U56 already PASSES — and pays for it at **0.78 pp of drawdown per pp
  of CAGR**: CAGR 15.80% -> 12.40%, the CAGR-floor margin 5.22 -> **1.81 pp** (0.52 pp at p=1.5),
  Calmar monotonically **0.826 -> 0.752 -> 0.718**, turnover 2.75 -> 5.56/yr. The paired circular-block
  bootstrap (400 reps x 63-row blocks, seed 20260919, identical blocks both sides) puts the return
  difference **NEGATIVE and resolvable at 20 of 30 cells** (U56 p=1 FULL **t -4.49**, OOS **t -2.51**);
  the +0.021 OOS Sharpe is pure denominator. The dial swaps a 5 pp margin for a 1 pp one.

  **B136 is the one place the leg binds, and rule 8 cannot reach it.** At equal weight B136 fails 4b
  on the **DD cap alone** (margin **-0.51 pp**); every rung p = 0.25..1.00 flips it to a full 4b PASS
  **full AND OOS**, the drawdown bought **cheaper than 1:1** (1.69 / 1.65 pp per pp of CAGR) with
  Calmar RISING (0.7743 -> 0.7942 full, 0.7805 -> 0.8101 OOS). But the IS chooser picks **p=0** there.
  **PARK**, not KEEP: a non-live panel, and not IS-choosable.

  **The split the record should carry: the DRAWDOWN gain is vol INFORMATION, the SHARPE is DISPERSION.**
  Against a dispersion-matched SHUFFLE null (200 seeds, the identical weight vector dealt to the held
  names in permuted order), MaxDD percentile reads **1.000 at 4 of 6 (panel, p) cells** (0.875 / 0.955
  on SMALL), but Sharpe reads **only 0.890-0.910 on B136** against 0.995-1.000 on U56 and SMALL.

  **RULE 8 (p chosen on warm-up..2016-12-31, 2017-2026 read once).** U56 picks p=0 (**+0.0000**), B136
  picks p=0 (**+0.0000**, leaving its DD fail standing), SMALL picks p=1.5 (+0.0942 but 4b **0 of 12**).
  H_HINDSIGHT does not even get a chance: the dial is **un-choosable on both 4b-passing panels**.
  4b: U56 **12/12**, B136 **9/12**, SMALL **0/12**. 4a **0 of 36** (live RULES v2's -12.05% MaxDD stays
  out of reach for a growth book). Gates **8/8**, offline, deterministic, 63 s, 36 cells + 30 bootstrap
  rows + 6 nulls all published. **No memo and no RULES change** (PARK, not KEEP).

## 2026-09-19 — ideas 1358 + 1366 (lane cloud): two attacks on the incumbent's SOLE binding 4b leg (the MaxDD cap). **ONE WORKS AND IS NOT ALPHA; ONE BUYS THE DRAWDOWN AND CANNOT AFFORD IT.**

  **1358 — PAY THE RESIDUAL A COUPON, NOT ZERO. 4b KEEP-CANDIDATE for the SUBSTITUTION, rule-8
  KILL for the DIAL.** Every de-grossed book in the record (1296, 1346, 794, 1297) parks its
  uninvested gross in CASH at 0%/yr. Routing it to **SHY** instead moves U56 at the frozen gross
  0.60 from **13.67% / 1.1717 / −16.38%** to **14.24% / 1.2182 / −16.00%**, OOS **15.15% / 1.1965**
  to **15.91% / 1.2500** — strictly dominating the incumbent on Sharpe, CAGR and MaxDD at once and
  passing every 4b leg full AND OOS. It is the ONLY resolvable effect on the axis: against
  vol-matched CASH twins drawn from a 14-rung 0.35–1.00 control ladder, a paired 63-row block
  bootstrap (400 reps, seed 20260919) puts SHY beyond 2 SE at **9 of 9** cells FULL and **9 of 9**
  OOS; IEF **0 of 9 / 0 of 9**; TLT **0 of 9** and OOS-NEGATIVE at **9 of 9**. But it is a
  MEASUREMENT CORRECTION, not an edge: SHY is what idle cash earns, the gain scales with
  (1 − gross) (+0.069 / +0.047 / +0.023 of Sharpe at g 0.50 / 0.60 / 0.75) and vanishes at gross
  1.00. **As a tuned dial the axis is a rule-8 KILL**: the IS chooser picks IEF / IEF / TLT and
  loses **0.0082** of mean OOS Sharpe against doing nothing, never finding SHY — which is the
  ex-post best OOS cell on **3 of 3** panels. Duration is a 2009–2016 mirage: TLT costs the U56
  book **−14.9% in 2022** against cash's −1.6%, and its own standalone OOS Sharpe is **0.0005**.
  4a KILL (H2 1.177 vs the live book's 1.1808). SMALL fails 4b at 0 of 12 with or without a
  sleeve. Memo `research/backtests/2026-09-19_bond-sleeve-residual_MEMO.md` with exact RULES
  wording; **not recommended for enactment on its own** (it changes no selection and no exposure,
  so it can ride the next RULES change), but the record needs the note that every published
  de-grossed book understates itself by (1 − gross) x the T-bill return.

  **1366 — RELEASE THE H=126 HOLD ON LOSS OF ELIGIBILITY. KILL on U56, PARK for MA on B136.**
  The incumbent makes a name immune from replacement for 126 trading days whatever it does, and
  that exposure is now a number: **HOLD carries 14.48% / 15.57% / 30.61% of ALL held name-weeks on
  names that FAIL the book's own eligibility test** on U56 / B136 / SMALL at H=126, rising to
  19.61% / 20.40% / 36.47% at H=189 (gate G2 confirms ELIG carries 0). Removing it works exactly
  as advertised on drawdown — **mean +5.59 pp SHALLOWER MaxDD** against turnover-matched HOLD
  twins on an 11-rung H 21–252 control ladder, U56's room to the 4b DD cap going +3.85% → +7.02% —
  **and that is the problem**: it pays in CAGR, and the CAGR floor is the leg that then binds
  (U56 ELIG@H126 **10.17%** against the 10.59% floor). As a Sharpe effect it is **UNRESOLVED**:
  |t| > 2 at **3 of 18** cells full and **1 of 18** OOS, and that one sits on SMALL, which fails 4b
  at 0 of 9 regardless. Rule 8 picks HOLD@H189 / MA@H126 / ELIG@H189 for **+0.0537** mean OOS
  Sharpe but **−0.0394 on U56**, where the ex-post best OOS cell IS the incumbent. 4a 0 of 27.
  **The one robust secondary finding: an MA-ONLY release dominates a full-eligibility release
  everywhere (4b full+OOS 6 of 9 vs 2 of 9) — the vol20 < 0.60 gate ejects names in high-vol
  RALLIES and belongs to ENTRY, not to EXIT.** No memo (not a KEEP), no RULES change.

  **BOTH RUNS:** offline, deterministic, ~10s each; 36 + 27 cells, 42 + 33 controls, 27 + 18
  bootstrap rows, all published. Gates 7/7 each, including a cross-script replay of ideas
  1296/1346's committed (gross 0.60, W) anchors to **4.4e-16 / 1.1e-16 / 8.3e-17** on U56 / B136 /
  SMALL. RULES.md, PROTOCOL.md, scan.py, bot.py and baseline.py untouched. Survivorship (rule 9):
  U56 / B136 / SMALL are current-constituent lists; for 1366 that bias runs AGAINST the clause
  (names delisted after breaking down are absent), so the value of exiting is understated, not
  overstated.

## 2026-09-19 — idea 1196 (lane C): should a committed MC FIGURE state its PAIR FORM before its SEED? **YES — AND THE MIGRATION IS FREE.**

  **VERDICT: ANSWERED (schema) + KILL as a capital finding.** The record holds **470 committed pair
  statistics**, of which **76 (0.1617) are recoverable today**. The binding leg is the KERNEL, not the
  seed and not the artefact: every LINEAR pair statistic is recoverable from pooled means by
  construction (1191 G2, re-confirmed here at 5.55e-17) although only 0.108 of them ever stated a
  seed, while only **11 of 145 NONLINEAR ones (0.076)** still own the per-draw CSV they would need.
  **0.553 of pair units cannot be classified from their own text at all.** No RULES change, no
  PROTOCOL edit (rule 6); RULES.md, PROTOCOL.md, scan.py, bot.py and baseline.py untouched. Offline,
  deterministic, 327 s.

  **THE INSTRUMENT.** Two dials (rule 4, both named by the queue): **CLAIM SET {C_STRICT, C_PROX,
  C_ALL} x KERNEL CLASS {LINEAR, NONLINEAR, UNCLASSIFIED}**, all 9 cells published. Corpus 35,100
  committed text units; 6,950 CSVs, 479 with a per-draw column. Capital arm: 24 real books
  (3 panels x N {10,12,20,30} x cadence {W,M}, gross 0.75, 10 bps, next-day execution) each against
  a 200-draw gross-matched null pool read IS-only — 4,800 null backtests.

  **1. DIAL 1 MOVES THE DENOMINATOR AND THEN STOPS MOVING THE NUMERATOR.** MC-derived units run
  3,215 / 6,695 / 27,046 across the three claim sets, but **C_PROX and C_ALL hold the SAME 470 pair
  units**, because the pair test itself requires a generator or null token. The same shape as 1191's
  "39 at every claim set", reached from the other side.

  **2. THE CAPITAL ANSWER: RETIRING THE UNRECOVERABLE FORM CHANGES NO PURCHASE.** Four choosers
  fitted on warm-up..2016-12-31, 2017-2026 read ONCE. **CH_DIFF (linear, recoverable) and CH_PCT
  (the record's percentile, not recoverable) pick the same book at 14 of 15 (panel, K) cells and
  read the same mean modal OOS Sharpe to four decimals — 0.8481 both**; the single disagreement is
  SMALL at K=200 and is worth **0.0003** of OOS Sharpe. Class means read LINEAR 0.8984 vs NONLINEAR
  0.8511, but that gap is carried **entirely by CH_Z** (0.9488 against 0.8481 / 0.8481 / 0.8541), the
  only chooser that divides by the pool's own SD. **Published as a standardisation fact, not as a
  kernel-class fact.**

  **3. THE RECORD'S PERCENTILE FORM CANNOT RANK.** CH_PCT is tied at its maximum on **5.76 of 8**
  anchors (U56) and **6.93 of 8** (B136) — 1191's saturation — so its "pick" is the deterministic
  first-wins tie-break; the linear forms tie at 1.00 of 8 everywhere. Tied counts published; a random
  tie-break would have manufactured the instability being measured.

  **4. WHAT RE-PUBLICATION COSTS.** Pooled/linear form 10.4 us, exact-pair form 101.4 us (9.8x), the
  200-draw pool **28.4 s = 2.8e5x the pairing**. The 39 C_STRICT linear units cost **nothing** (already
  exact); the 11 recoverable nonlinear ones **0.0011 s**; the 79 lost ones need their pools rebuilt at
  **0.62 compute-hours**. **The record's irreproducibility was never bought with compute; it was bought
  with a missing sentence.**

  **5. A GATE THAT FAILED, PUBLISHED NOT ABSORBED.** G3 — two mirrored pools with identical mean and
  sd whose percentile against the same book differs — was pre-declared at the incumbent cell
  U56/N=20/W and reads exactly **0** there: that book beats all 200 draws, so both pools read
  percentile 1.000. The gate failed on **saturation**, not on the mathematics, which is the same
  defect section 3 prices. The proposition was then tested where it is testable (G3b, interior cell
  chosen mechanically as argmin|pct-0.5|; G3c, a synthetic pair needing no tape: identical mean 0.000
  and sd 1.154701, percentiles 0.50 vs 0.75) and both hold.

  **6. BOOKS.** 3 of 24 clear 4b full+OOS, 0 of 24 clear 4a: U56 N=20/W (the standing 2026-09-04
  incumbent, 14.23%/1.1448/-19.39%, halves 1.217/1.100, OOS 15.65%/1.1660/-19.39%), U56 N=30/W (OOS
  14.02%/1.2276/-18.31%) and U56 N=30/M (OOS 14.43%/1.2180/-18.13%). The only rule-8-reachable pass
  is the incumbent, reached by CH_Z — **confirmatory, not generative**, and no chooser's pick beats
  the live book's OOS Sharpe (1.2769 on U56). SURVIVORSHIP (rule 9): U56/B136 are current-constituent
  lists and SMALL is a current screen output, so every LEVEL is optimistic and every 4a/4b count an
  UPPER bound.

  **RECOMMENDATION (not enacted — rule 6).** A committed MC figure should state its **kernel class**
  before its seed, and a LINEAR one should be published as its pooled means: *"Any figure computed
  from paired draws states its kernel. A kernel whose pair-mean is a function of the pooled means is
  published AS those pooled means (no seed, no draw order). Any other kernel publishes its per-draw
  artefact."* Priced here at 0.62 compute-hours and 0.0003 of OOS Sharpe.

## 2026-09-19 — idea 1298 (lane C): how STALE can the incumbent's SIGNAL be before its 4b PASS dies? **THREE DAYS — AND IT DIES ON DRAWDOWN, NOT ON RETURN.**

  **VERDICT: ANSWERED, with a standing CAVEAT on the 2026-09-04 book and a KILL of the lag as a
  dial.** The frozen incumbent (U56, N=20, H=126, gross 0.75, weekly, 10 bps) clears 4b when traded
  1, 2 or 3 rows late and FAILS at 5, 10 and 21 — with the MaxDD cap the SOLE binding leg at every
  failing rung. Its drawdown room runs **+1.101 / +0.156 / +0.160 / -0.365 / -0.839 / -0.870 pp**
  at d = 1 / 2 / 3 / 5 / 10 / 21 while the CAGR leg never binds (+4.9 to +5.3 pp) and the Sharpe
  legs never bind on U56. **The whole 4b pass rests on 1.10 pp of drawdown room, and one week of
  trading late costs 1.47 pp of drawdown.** Staleness does not stop this book earning; it makes it
  take a deeper drawdown, and 4b's cap is where that lands. No RULES change, no PROTOCOL edit
  (rule 6); RULES.md, PROTOCOL.md, scan.py, bot.py and baseline.py untouched. Offline,
  deterministic, 11s.

  **THE INSTRUMENT.** Two dials (rule 4): **LAG {1, 2, 3, 5, 10, 21} x PANEL {U56, B136, SMALL}**,
  18 cells per construction, **all 36 published** in `.grid.csv`, everything else frozen at the
  incumbent. d = 1 IS PROTOCOL rule 2.

  **1. THE DECAY IS NOT RESOLVABLE, SO THE PASS/FAIL FLIPS ARE NOT FINDINGS.** A paired
  circular-block bootstrap (400 reps x 63-row blocks, seed 20260919, both books resampled on
  IDENTICAL blocks) puts **0 of 36 rungs beyond 2 SE** of d = 1 in Sharpe. Worst |t| on the anchor
  ladder is -1.25 (U56/LATE, d = 5); worst anywhere +1.92. The U56 ladder IS ordered — rho
  **-0.886**, OLS **-0.00156** Sharpe per day of staleness — but its entire spread (0.0333) is
  **1.49x** the median rung SE. Pre-declared outcome **(C) UNRESOLVED**. The honest reading is NOT
  "the book survives three days": the tape cannot resolve what staleness costs in Sharpe, while
  what it costs in drawdown is monotone (-0.95 / -0.94 / -1.47 / -1.94 / -1.97 pp) and is enough to
  break 4b by d = 5. Every 4b flip along this axis — **idea 1287's included** — is a coin flip.

  **2. A RECORD DEFECT, FOUND BY TRYING TO REPLAY 1287.** The record now contains TWO incompatible
  definitions of "execution lag": **LATE** (decide on the weekly close, TRADE d rows later — this
  idea's own wording) and **SNAP** (trade on the fixed next row with a d-row-old snapshot — idea
  1287's `build1`). They are identical at d = 1 and different books at d >= 2, by **up to 0.1051
  of Sharpe (B136, d = 21)** against a median rung SE of 0.0498 — **2.1x the measurement noise and
  larger than either ladder's own spread**. U56's 4b verdicts disagree rung for rung: LATE passes
  at d = 1, 2, 3; SNAP passes at d = 1 and 5 only. SNAP replays 1287's committed rows to **3.4e-2**
  (most cells ~1e-3) against LATE's **1.0e-1**, a factor 3.0, which settles the attribution: 1287's
  non-monotone ladder was its CONSTRUCTION plus unresolved noise, not the tape. **A committed lag
  claim that does not name its construction is uninterpretable** — filed as a schema finding, both
  arms published whole, nothing selected on the convention (it is a replication control, not a
  third dial).

  **3. RULE 8 — THE LAG IS A KILL AS A DIAL.** Chosen on warm-up..2016-12-31 by IS Sharpe (ties to
  the lower lag), 2017-2026 read ONCE, against PROTOCOL's frozen d = 1: IS picks d = 21 / 2 / 10
  (LATE) and 10 / 3 / 10 (SNAP) on U56 / B136 / SMALL. **Chooser-minus-do-nothing: mean -0.0114 OOS
  Sharpe over the six arms, worst -0.0618, positive on 3 of 6**, and the IS pick is the ex-post best
  OOS lag on **0 of 6**. Every selecting IS margin (+0.0066 .. +0.1164) is inside its own rung SE.
  PROTOCOL rule 2's frozen d = 1 stands, and not because it is safe — because nothing else is
  choosable.

  **4. THE ANCHOR GATE, REPORTED NOT EXPLAINED AWAY.** (U56, d=1) reads 15.82% / 1.1543 / -19.13%,
  OOS 17.34% / 1.1862 against the committed 15.79% / 1.1529 / -19.13%, OOS 17.30% / 1.1837 — worst
  |diff| **2.5e-3**, which MISSES a 5e-4 exact replay and sits INSIDE the tape-vintage floor (idea
  1335 measured ~7e-3 of half-sample movement from one daily rewrite; commit 4e19a80 rewrote
  `data/prices*.csv` on 2026-09-18). Every cell here is on ONE tape, so the within-run comparisons
  are unaffected; only cross-run comparisons carry the floor and are labelled where they appear.
  4a fails at 36 of 36 cells; 4b passes 3 of 18 under each construction.

  **WHAT THIS DOES TO THE STANDING BOOK.** It does not refute the 2026-09-04 candidate at d = 1; it
  prices how thin that pass is. 1.10 pp of drawdown room is less than the drawdown one week of late
  trading adds, and is itself the same order as what a single tape rewrite has been shown to move.
  Survivorship (rule 9) makes it worse, not better: U56 is a current-constituent list, so the
  drawdown is flattered and 1.10 pp is an upper bound on the room a real account would have.

## 2026-09-18 — idea 1354 (lane cloud): is WEEKLY still the CADENCE ARGMAX at EVERY N? **ONLY AT 15 — and the run turned up a KEEP-4b CANDIDATE.**

  **VERDICT: ANSWERED — the cadence argmax MOVES WITH N on 3 of 3 panels and W holds it in only
  4 of 12 (panel, N) cells, so idea 1335's "weekly wins" is an N=15 FACT, NOT a cadence fact.
  PLUS a KEEP-4b candidate: U56 (N=30, QUARTERLY) at gross 0.60 passes 4b on every full-sample
  AND every OOS leg, replicates on B136, and is the rule-8 IS argmax on U56 — but the IS margin
  that selects it is +0.00031, so it is MEMO'd and PARKED, not swapped.** SELECTION: every
  numbered item still standing at the bottom of '## Open' (903 / 896 / 895 / 894 / 877 / 876,
  and above them 353, 429 and the 687..532 block) is a census of committed TEXT or NUMBERS with
  no book to price, or needs live / local data this sandbox has no network for, so none can carry
  the mandatory rule-8 walk-forward or either KEEP path; each of the bottom eight is annotated
  SKIP in place. This run therefore filed 3 new price-only ideas stress-testing the KEEP-4b
  candidate — **1346** (gross x cadence, to buy back B136's monthly DD leg), **1350** (is the
  standing pass TAPE-VINTAGE robust), **1354** (N x cadence) — and claimed the LAST of them.
  No RULES change, no PROTOCOL edit (rule 6); RULES.md, PROTOCOL.md, scan.py, bot.py and
  baseline.py untouched. Offline, deterministic, 17s. (The run crossed into 2026-09-19 UTC while
  writing up; every file is stamped 2026-09-18, the date of the claim and of the tape's last row.)

  **THE INSTRUMENT.** Two dials (rule 4): **N {10, 15, 20, 30} x CADENCE {D, W, 2W, M, Q}** = 20
  cells per panel, **all 60 published** in `.grid.csv`, at the frozen incumbent (3-leg composite,
  above-200d AND vol20 < 0.60, equal weight, H=126 min hold, gross 0.60, t+1) with COST frozen at
  PROTOCOL's 10 bps — 1335 had already shown the cadence ranking is invariant to the cost rung on
  all three panels, so re-sweeping it would add a third dial and no information. Gate **G1: the
  (N=15, W) cell replays 1335's committed U56 W/10bps row to < 5e-6 on all eight statistics
  including turnover; 9 of 9 asserted gates pass**, plus 3 published tape stamps.

  **1. THE ANSWER.** Full-sample Sharpe argmax over the 5 cadences, at N = 10 / 15 / 20 / 30:
  **U56 M, W, W, Q** (1.1210 / 1.1717 / 1.1532 / 1.2097); **B136 M, M, M, W**; **SMALL M, W, 2W,
  2W**. Moves on **3 of 3 panels**; W holds it in **4 of 12** (panel, N) cells and, out of sample,
  ranks 1 of 5 in only **2 of 12**. Against 1335's finding that the SAME argmax is perfectly
  stable across the whole 0-50 bps cost ladder on all three panels, the reading is sharp: **the
  cadence coordinate is robust to what the tape charges and fragile to how wide the book is.**
  U56 N=20 is the one near-tie (W 1.153200 vs Q 1.151634, +0.00157, and it REVERSES out of
  sample: Q 1.188840 vs W 1.185065) — below resolution, so read as indistinguishable.

  **2. WHICH DIAL BINDS.** Mean within-panel Sharpe spread, CADENCE vs N: **U56 0.1490 / 0.0974
  (1.53x), B136 0.1062 / 0.0661 (1.61x), SMALL 0.2112 / 0.1465 (1.44x)**; OOS 1.43x / 1.45x /
  2.11x. Cadence commands 1.4-1.6x the spread N does on every panel and in both windows — and yet
  WHICH cadence wins is decided by N. **The two dials interact; neither is a nuisance parameter
  for the other**, which is exactly how the record keeps producing coordinates nobody chose.

  **3. THE KEEP-4b CANDIDATE — U56 (N=30, QUARTERLY), gross 0.60, 10 bps.** Three cells beat the
  frozen (15, W) incumbent on full-sample Sharpe AND pass 4b full+OOS: U56 (30, Q) +0.0380,
  B136 (30, W) +0.0264, B136 (20, W) +0.0011. Only the first also wins out of sample, and it is
  the rule-8 IS argmax on U56. **U56 (30, Q): 12.23% / 1.2097 / -18.21%, halves 1.2543 / 1.1945;
  OOS 13.93% / 1.2610 / -18.21%.** All four 4b legs pass full sample with **2.02 pp of drawdown
  room** (-18.21% vs the -20.23% cap) and **1.64 pp of CAGR room** (12.23% vs the 10.59% floor)
  against SPY's 15.12% / 0.8844 / -33.72%, and all four hold out of sample. **+0.0645 of OOS
  Sharpe over the frozen incumbent for -1.22 pp of OOS CAGR.** It **replicates on B136** (11.50% /
  1.0332 / -18.81%, OOS 12.49% / 1.0461 / -18.81%, 4b all four legs full and OOS) and carries the
  **lowest turnover in the entire grid, 1.05/yr** against the incumbent's 2.46 — by 1335's cost
  ladder, the cell least exposed to the cost rung. It is **not an isolated cell**: the U56 Q
  ladder rises monotonically in N in both windows (Sharpe 0.9528 -> 1.0292 -> 1.1516 -> 1.2097;
  OOS 0.9611 -> 1.0110 -> 1.1888 -> 1.2610). **H_HINDSIGHT does NOT fire on U56** — the IS pick IS
  the ex-post best OOS cell, which is rare in this record.

  **WHY IT IS PARKED AND NOT SWAPPED, stated plainly.** (i) **The selection is not decidable**:
  its IS Sharpe is 1.148502 against the incumbent's 1.148194, a margin of **+0.00031**, roughly
  1/23rd of the ~7e-3 half-sample resolution floor idea 1335 measured TODAY from a single daily
  tape rewrite — rule 8's argmax here is a coin flip, and the N-gradient along Q is the only real
  evidence. (ii) It **fails outright on SMALL** (0 of 4 legs, -30.41% MaxDD), so this is a
  large-cap fact. (iii) It is **1 cell of 60** with no multiplicity correction. (iv) It **buys
  Sharpe with 1.44 pp of full-sample CAGR** (12.23% vs 13.67%). (v) **Quarterly means 75
  rebalance decisions in 18.7 years and the PHASE inside the quarter is unpriced** — a larger dial
  at Q than at W, which is what idea 1253 is currently asking of the weekly book. The memo's
  recommendation is therefore: price the quarterly phase dial and re-confirm on a second tape
  vintage BEFORE any Sunday swap; if both hold, this is the strongest 4b candidate the record has,
  because it buys Sharpe with LESS trading rather than more risk.

  **4. RULE 8 (the (N, CADENCE) PAIR chosen on warm-up..2016-12-31 by argmax IS Sharpe; 2017-2026
  read ONCE).** U56 picks **(30, Q)** -> OOS 13.93% / 1.2610 / -18.21% (4b OOS PASS, +0.0645 vs
  the frozen incumbent); B136 picks (10, W) -> 13.48% / 0.9186 / -16.41% (4b OOS PASS but
  **-0.1201** vs the incumbent); SMALL picks (30, M) -> 3.89% / 0.3317 / -29.55% (4b FAIL on
  Sharpe, DD and CAGR, -0.1411). The IS chooser lands on the frozen incumbent on **0 of 3**
  panels; choosing the pair is worth a mean **-0.0656 of OOS Sharpe** and -1.42 pp of OOS CAGR and
  beats the incumbent on **1 of 3**. 4b on every OOS leg after rule 8: **2 of 3**.

  **5. KEEP-PATH CENSUS.** **4a 0 of 60.** **4b 22 of 60 full-sample and 22 of 60 full AND OOS**
  (U56 16/20, B136 6/20, SMALL 0/20). By cadence: D 2/12, W 8/12, 2W 2/12, M 4/12, Q 6/12 — **W
  still passes 4b most often even where it is not the argmax**, because the cells that out-Sharpe
  it mostly do so by taking drawdown.

  **SURVIVORSHIP (rule 9).** U56 / B136 / SMALL are CURRENT-constituent lists; SMALL is a sub-$2B
  screen carried back to 2010 with the mandated 52 `max_1d_move >= 1.0` tickers dropped (663 of
  715 kept) and fails 4b on all 20 of its cells. A current-constituent large-cap list flatters a
  WIDE momentum book, so the (30, Q) candidate's CAGR is the number the bias inflates most; its
  drawdown margin, which the memo leans on, is the less affected leg.

  **TAPE STAMP (published, not asserted).** U56 4708 rows and B136 4708 rows,
  2008-01-02..2026-09-18; SMALL 4203 rows, 2010-01-04..2026-09-18. Every number above is on this
  vintage of `data/prices*.csv` and on no other.

## 2026-09-18 — idea 1335 (lane cloud): is WEEKLY the CADENCE ARGMAX for the INCUMBENT, or just PROTOCOL's DEFAULT? **IT IS THE ARGMAX. KILL as a dial.**

  **VERDICT: ANSWERED, and the queue's own rationale FALSIFIED — the cadence argmax does NOT
  move with the cost rung on ANY of the three panels, so the committed numbers in this family
  are NOT a 10-bps artifact.** SELECTION: 1335 was the FIRST numbered item standing in '## Open';
  price-only, eligible, claimed and pushed before any compute. No RULES change, no PROTOCOL edit
  (rule 6); RULES.md, PROTOCOL.md, scan.py, bot.py and baseline.py untouched. Offline,
  deterministic, 35s.

  **THE INSTRUMENT.** Two dials (rule 4): CADENCE {D, W, 2W, M, Q} x COST {0, 10, 25, 50} bps =
  20 cells per panel, **all 60 published** in `.grid.csv`, at the record's frozen incumbent
  (3-leg composite, above-200d AND vol20 < 0.60, N=15 equal weight, H=126 min hold, gross 0.60,
  t+1). Gross returns and turnover are cadence properties, so each (panel, cadence) is run ONCE
  and every rung is read off the same pair — the grid is exact, not interpolated. 2W is the
  engine's own W array subsampled every second entry, never a phase shift.

  **1. THE ARGMAX IS STABLE ACROSS THE WHOLE COST LADDER.** Full-sample Sharpe argmax at
  0 / 10 / 25 / 50 bps: **U56 W, W, W, W** (1.1931 / 1.1717 / 1.1394 / 1.0855); **B136 M, M, M,
  M**; **SMALL W, W, W, W**. Moves on **0 of 3 panels**; W is the argmax in **8 of 12** (panel,
  rung) cells. The rung moves every LEVEL and no RANKING. What it does move is the size of
  B136's M-over-W gap, monotonically in M's favour: **+0.0261 / +0.0320 / +0.0408 / +0.0554** —
  the rebate reading, priced, and still not enough to flip an argmax anywhere.

  **2. WEEKLY IS EARNED ON THE PANEL THAT MATTERS.** OOS Sharpe order at 10 bps: U56 **W 1.1965**
  > 2W 1.1251 > M 1.0902 > D 1.0769 > Q 1.0110 (**W ranks 1 of 5**); B136 M 1.1196 > W 1.0387
  (2 of 5); SMALL 2W 0.5750 > W 0.4728 (2 of 5). PROTOCOL's inherited default is simultaneously
  the full-sample argmax at every rung and the OOS argmax on U56 — the only panel this family
  has ever cleared 4b on. Idea 1305's W->M sign reproduces on all three panels (-0.1061 /
  +0.0320 / -0.1427 against its -0.1053 / +0.0283 / -0.0796, gate G2); turnover is monotone
  D >= W >= 2W >= M >= Q on all three (G3), U56 3.39 / 2.46 / 2.12 / 1.86 / 1.41 per year, with
  the W->M refund +6.0 bp/yr at 10 bps and +30.2 at 50.

  **3. B136's BETTER CADENCE IS UNBUYABLE.** M beats W on B136 at every rung full-sample and by
  +0.0809 out of sample, and is the ex-post best OOS cadence there — but it **fails 4b on the
  drawdown leg at every rung, MaxDD -22.76% against the -20.23% cap (0.60 x SPY's -33.72%), a
  2.53 pp miss**, while W on B136 passes all four legs at -15.97%. D and 2W fail the same leg.
  **4a 0 of 60. 4b 23 of 60 full-sample and 23 of 60 full AND OOS** (U56 19/20, B136 4/20,
  SMALL 0/20), and every U56 pass is the incumbent or a slower version no cell dominates.

  **4. RULE 8 (cadence chosen on warm-up..2016-12-31 by argmax IS Sharpe AT EACH RUNG,
  2017-2026 read ONCE).** The IS chooser picks PROTOCOL's W in only **4 of 12** cells. Choosing
  costs a mean **-0.0746 of OOS Sharpe** (min -0.2268, max +0.0010) and -0.75 pp of OOS CAGR,
  and beats W in **1 of 12** (B136 @50 bps, +0.0010). At 10 bps: U56 picks W -> 15.15% / 1.1965 /
  -16.38% (4b OOS PASS); B136 picks 2W -> 15.17% / 1.0230 / -21.85% (4b FAIL, DD); SMALL picks
  M -> 2.85% / 0.2525 / -32.36% (4b FAIL on Sharpe, DD and CAGR) against W's 6.38% / 0.4728.
  **4b on every OOS leg after rule 8: 4 of 12 — all four are the U56 rungs where the pick IS W**,
  so every surviving pass comes from NOT choosing. H_HINDSIGHT fires in **8 of 12**: the ex-post
  best OOS cadence is not the IS pick.

  **5. A RECORD-WIDE TAPE-VINTAGE CAVEAT, MEASURED BECAUSE A GATE FAILED.** The U56 W@10bps cell
  IS idea 1305's committed flat control and idea 1339's PROTOCOL_DEFAULT cell. This run replays
  its **MaxDD to 1e-8 and its IS-window Sharpe to 6.6e-7** (G1a — the construction is identical),
  but the tape-sensitive statistics land off the committed values: dCAGR +0.000129, dSharpe
  +0.001096, **dH1 -0.006378, dH2 +0.006984**, dOOS Sharpe +0.001826. Cause: commit **4e19a80
  "Daily close 2026-09-18" rewrote data/prices.csv, prices_broad.csv and prices_small.csv.gz
  wholesale (9410 lines replaced, +6 net rows) AFTER 1305 was committed** — 1305 ran on a tape
  ending 2026-09-17 / 09-11 / 09-11 (4707 / 4703 / 4198 rows), this run on 2026-09-18
  (4708 / 4708 / 4203) with the whole history re-adjusted (G1c). The declared 3e-3 replay
  tolerance **FAILS at 6.98e-3 and is published as a failure rather than widened**:
  cross-run replay of a HALF-SAMPLE Sharpe in this repo is resolution-limited to ~7e-3 by daily
  re-adjustment of `data/prices*.csv`, and **no committed number in this family carries a tape
  stamp.** The committed cell's verdict is unaffected (G1d: 4b PASS on all four legs, Sharpe
  1.1717 vs SPY 0.8844, MaxDD -16.38% inside the cap). Gates 11 of 12, the twelfth diagnosed.

  **SURVIVORSHIP (rule 9).** U56 / B136 / SMALL are CURRENT-constituent lists; SMALL is a
  sub-$2B screen carried back to 2010 with the mandated 52 `max_1d_move >= 1.0` tickers dropped
  (663 of 715 kept), so its LEVELS are an upper bound and only its cadence CONTRASTS are read —
  its best cell (2W, OOS Sharpe 0.5750) still fails all four 4b legs.

  **NOTHING PROMOTED, NOTHING RETRACTED.** Weekly stays because it wins, not because nobody
  looked.

- 2026-09-18 (lane cloud, idea 1327 is-the-CHOOSER-STATISTIC-or-the-RE-PICK-CADENCE-the-binding-dial)
  — **VERDICT: KILL for real-time (N, H) re-selection, and the queue's premise FALSIFIED — the
  binding dial is the CHOOSER STATISTIC, not the cadence, and the switch-turnover bill is ~0.1
  pp/yr and often NEGATIVE.** SELECTION: 1327 is the LAST numbered item standing in '## Open';
  price-only, no eligibility descent taken. It is filed as conditional on 1323, which is still
  Open and unrun, so this run BUILDS 1323's real-time book itself (cell SHARPE x 1y) rather
  than assuming its result. No RULES change, no PROTOCOL edit (rule 6); RULES.md, PROTOCOL.md,
  scan.py, bot.py and baseline.py untouched. Offline, deterministic, 28.7s.

  **THE INSTRUMENT.** Two dials, STATISTIC {SHARPE, CAGR, MAXDD, MARGIN4B} x CADENCE
  {1y, 2y, 3y, 5y, NEVER} = 20 stitched books per panel, **all 60 published**, chosen over the
  record's own 24-cell N {5,10,15,20,30,40} x H {21,63,126,252} grid at the incumbent's frozen
  gross 0.60, weekly, 10 bps, t+1. The chooser reads an EXPANDING window of already-realised
  returns ending at the re-pick date; NEVER reproduces 1321's once-and-for-all pick. Switches
  are costed INSIDE the runner (drifted weights traded into the new cell's targets). MARGIN4B
  maximises min(Sharpe - SPY Sharpe, MaxDD - 0.60*SPY MaxDD, CAGR - 0.70*SPY CAGR) — a chooser
  aimed at what PROTOCOL actually grades. Comparands: frozen anchor N=15/H=126, GRIDAVG (the
  parked no-choice book), the unattainable full-sample ORACLE, RULES v2, SPY. Gates G0-G3 PASS
  (the grid contains its anchor bit-for-bit; 1321's N=5/H=63 replays as 15.22% / 1.0091 /
  -21.46%, 4b FAIL).

  **1. THE STATISTIC BINDS.** Mean OOS-Sharpe spread across STATISTICS vs across CADENCES:
  **U56 0.3665 vs 0.1675 (2.19x), B136 0.1214 vs 0.0505 (2.40x), SMALL663 0.6428 vs 0.4304
  (1.49x)**; sum-of-squares share stat **81.8 / 81.2 / 68.6%** against cadence 5.9 / 7.4 /
  11.2%. What the chooser maximises decides the book; how often it revisits is second order on
  every panel. On B136 the SHARPE and CAGR choosers pick the SAME cell at every cadence.

  **2. THE BILL IS NOT THE STORY.** Switch bill (cost drag minus the same statistic's drag at
  NEVER): **-0.096 / +0.012 / -0.082 pp/yr** (U56 / B136 / SMALL663), every cell inside
  ±0.27 pp/yr, **negative on two of three panels** — re-picking often lands on a LOWER-turnover
  cell, refunding cost rather than charging it. 1.7-3.4 switches per book over 7.2 picks.

  **3. THE BOOKS DO NOT EARN THEIR KEEP.** 4a **0 of 60**. 4b **10 of 60 full sample and 10 of
  60 OOS, all ten on U56**, and all ten under a grading-aligned statistic (MAXDD 4/5, MARGIN4B
  4/5, SHARPE 2/5, CAGR 0/5); B136 and SMALL are 0 of 20 each. **Exactly one of the 60 beats the
  frozen anchor's OOS Sharpe** — U56 MAXDD/3y, 14.43% / 1.1979 / -16.90% vs anchor 15.12% /
  1.1947 / -16.38%, a +0.0032 edge for -0.69 pp of CAGR — and rule 8 does not pick it.

  **4. RULE 8 (2017-2026 READ ONCE).** (STATISTIC, CADENCE) by argmax IS Sharpe on
  warm-up..2016-12-31. U56 picks MARGIN4B/1y -> OOS 13.70% / 1.0455 / -16.90% (4b PASS but
  **-0.1492 of OOS Sharpe against doing nothing**); B136 picks SHARPE/3y -> 16.43% / 0.9095 /
  -23.42%, **4b FAIL** on the DD cap, -0.1360 vs anchor; SMALL picks CAGR/1y -> 21.30% / 1.0517
  / **-38.27%**, buying +14.90 pp of OOS CAGR by missing the -20.23% cap by 18 pp. GRIDAVG stays
  the least-bad no-choice book (U56 OOS 13.48% / 1.1732 / -16.62%, still -0.0215 behind frozen).

  **5. IT ALSO ANSWERS 1323, IN THE NEGATIVE,** on 1323's own arm (SHARPE/1y): U56 OOS 12.48% /
  1.0017 / -16.63%, **-0.1929 of OOS Sharpe against the frozen cell it replaces**. 1323 stays
  Open for its own lane to claim; this is evidence filed against it, not a claim on it.

  **SURVIVORSHIP (rule 9).** U56 / B136 / SMALL663 are current-constituent lists; SMALL663 is a
  sub-$2B screen carried back to 2010 — its 21.30% OOS CAGR under a CAGR chooser concentrating
  into N=5 is precisely the number that bias inflates most, a further reason not to read that
  cell as an opportunity.


## 2026-09-18 — idea 1323 (lane B): does the 4b PASS survive ANNUAL REAL-TIME RE-SELECTION of (N,H)? **NO. KILL.**

  **The question, answered directly.** 1323 asked for the book an implementer could actually
  have run: re-pick (N,H) from the committed 24-cell grid (N {5,10,15,20,25,30} x H
  {21,63,126,252}, MAXVOL 0.60, GROSS 0.75, weekly, 10 bps, t+1) on an EXPANDING window every
  January, stitch the real equity curve with switch turnover costed, and score both KEEP paths
  and rule-8 OOS against the frozen anchor, RULES v2 and SPY. The literal book (ANNUAL /
  EXPANDING / argmax) fails 4b at every chooser statistic on every panel: U56 FAIL(H1,DD) at
  SHARPE, FAIL(DD) at CALMAR, FAIL(H2,OOS,DD) at CAGR; B135 and SMALL663 fail at all three.

  **Rule 8 (two dials, K and WINDOW, picked on 2011-2016 IS only; STAT held at SHARPE).**
  U56 picks k=24/EXPANDING (IS Sharpe 1.0992, top of the full 18-point ladder): OOS 17.18% /
  1.1703 / -20.56%, 4b FAIL on the DD leg alone, missing the -20.23% cap (0.60 x SPY's -33.72%)
  by 0.33 pp, against the frozen anchor's 17.28% / 1.1832 / -19.13% and SPY's 15.28% / 0.8747 /
  -33.72%. B135 picks k=1/EXPANDING: OOS 20.43% / 0.9144 / -28.62%, 4b FAIL(H2,DD). SMALL663
  picks k=16/EXPANDING: OOS 10.16% / 0.6308 / -37.31%, 4b FAIL(H1,H2,OOS,DD) — worse than SPY
  OOS on Sharpe and CAGR both.

  **THE NEW RESULT — churn is not the cause; selection variance is.** The run's content beyond
  1327 and 1331 is the K-LADDER that bridges their two extremes: k=1 is 1323's argmax, k=24 is
  1331's no-choice GRIDAVG (reproduced bit-identically, gate G7). Across all 54 rungs (9 K x 2
  WINDOW x 3 STAT) on every panel the switch-turnover bill never exceeds 0.089 pp/yr and is
  0.000 at k=24 — the real-time book is not being eaten by trading costs. What it is being
  eaten by is the variance of the pick itself: at STAT=SHARPE on U56, OOS Sharpe rises
  monotonically in k, 0.9583 (k=1) -> 1.0876 -> 1.1021 -> 1.1132 -> 1.1238 -> 1.1420 -> 1.1703
  (k=24), i.e. every unit of real-time choosing subtracts return. The monotone shape is
  CHOOSER-CONDITIONAL, not universal: it holds at 1 of 6 (WINDOW, STAT) pairs strictly and
  collapses under CALMAR/CAGR on SMALL663, where k=1 is the best rung. This is the same
  direction 1327 found (the STAT is the binding dial) measured on a different axis.

  **H_HINDSIGHT fires.** The frozen N=20/H=126 anchor beats ALL 54 real-time books on U56 OOS
  Sharpe (1.1832). Taken with 1321 and 1331, the record's position is now: every committed
  KEEP-4b is reachable only by freezing a cell nobody could have named in 2011, and the best
  implementable approximation (hold the whole grid, choose nothing) lands 0.33 pp of drawdown
  short of the 4b cap.

  **Four rungs do pass 4b on U56** — k=3/EXPANDING/CALMAR, k=4/EXPANDING/CAGR, k=1 and
  k=2/ROLL1260/SHARPE — and NONE of them is the rule-8 pick. Each passes the DD leg by at most
  0.33 pp of margin (-19.90% to -19.97% against the -20.23% cap) and they sit at scattered,
  non-adjacent (K, WINDOW, STAT) coordinates with no shared structure. They are reported, not
  banked: a 4-of-54 pass rate at sub-0.4 pp margins on a razor-edge leg is what selection noise
  looks like, and PROTOCOL rule 8 exists precisely so that such rungs are not promoted.
  B135 and SMALL663 pass 0 of 54.

  **GATES 11/11.** Including G1 (anchor replays the committed 15.7147% / 1.14804 / -19.1276%
  U56 triple to 6.0e-5 when vintage-pinned to 2026-09-16), G3 (chooser scores unchanged under
  IS-truncation), G6 (no row at or after a re-pick date is read), G7 (k=24 == GRIDAVG to 0.0),
  G8 (k=1 == plain argmax) and G10 (the switch cost is actually charged: the k=1 book's
  turnover/yr, 4.289, strictly exceeds the mean of its own held cells', 3.936).

  **SURVIVORSHIP (rule 9).** U56 / B135 / SMALL663 are current-constituent lists. Every absolute
  level is optimistic and every 4b pass is an upper bound. The headline is a DIFFERENCE between
  books built from the SAME names on the SAME days, so the k-ladder shape is first-order immune;
  the 4-of-54 pass count is not.

  **No RULES change.** RULES.md, PROTOCOL.md, scan.py, bot.py and baseline.py untouched.


## 2026-09-18 — idea 904 (lane B): which committed PLACEBO numbers are below their own SEED FLOOR? **ANSWERED (almost none can be scored at all) / CAPITAL ARM KILL.**

  **Why this run has a price leg.** Four lanes had skipped 904 as "a census, no book". Lane B's
  own idea 1265 overturned that premise, so this run gave 904 a real capital arm: a placebo-
  differenced statistic IS a selector, and the floor IS a licensing gate on it. 24 committed
  (N,H) books per panel (N {5,10,15,20,25,30} x H {21,63,126,252}, MAXVOL 0.60, GROSS 0.75,
  weekly, 10 bps, t+1) were scored against a gross-matched RAND null — the same machine with
  only the ORDERING randomised — at S = 5/10/20/50 seeds, and the pick was gated on k x the
  arm's own floor, k in {0, 0.5, 1, 2}. 48 cells, every one published.

  **THE FLOOR CONSTANT IS WRONG BY A FACTOR OF 1.95.** Idea 885's arithmetic assumed
  sigma ~ 0.067 of Sharpe. Measured here on 3,600 null books (24 arms x 50 seeds x 3 panels),
  the per-arm null-Sharpe dispersion is **sigma_hat = 0.1307** (panel means 0.1077 U56 / 0.1086
  B136 / 0.1759 SMALL). Every floor the record computed from 0.067 is understated about
  two-fold, so every "this number is resolvable" claim built on it is optimistic by the same
  factor. The typical per-arm floor is 0.0733 / 0.0518 / 0.0366 / 0.0232 of Sharpe at
  S = 5/10/20/50, and 3 to 8 of each panel's 24 arms have a placebo excess smaller than their
  own floor even at 50 seeds.

  **THE CENSUS ANSWER — the record cannot ask 904 of itself.** Over research/backtests/*.md and
  CHANGELOG.md (LEADERBOARD.md and QUEUE.md excluded by declaration: their 4-dp numbers are
  Sharpe LEVELS): 306 placebo-cued sentences under the NARROW cue, of which 19 carry a >=4 dp
  decimal, 13 are DIFFERENCES (|x| < 0.1), and **1** carries both a seed count and an arm count.
  Under the WIDE cue: 386 -> 22 -> 17 -> **2**. So 7.7% (NARROW) / 11.8% (WIDE) of the record's
  committed placebo-differenced numbers are scoreable against their own floor AT ALL; the rest
  are unstamped, and imputing counts for them would be inventing the answer. Of those that can
  be scored, 1 of 1 and 2 of 2 sit INSIDE k = 1 x their own floor. The funnel IS the finding:
  the defect is not that the record's placebo numbers are below the floor, it is that they do
  not carry the two integers needed to find out.

  **THE CAPITAL ANSWER — KILL, on both the statistic and the gate.** Rule 8 (S, k picked on
  warm-up..2016 by argmax IS Sharpe of the selected book; 2017-2026 read ONCE):
  U56 S=5/k=0.0 -> (5,63), OOS 17.95% / 0.8996 / -26.26%; B136 S=10/k=0.0 -> (5,63), OOS
  20.43% / 0.9144 / -28.62%; SMALL S=10/k=0.0 -> (10,252), OOS 17.35% / 0.8590 / -42.63%.
  4a 0 of 48, 4b 0 of 48, OOS 4b 0 of 48 — the DD leg fails everywhere. Against the RAW
  IS-Sharpe chooser the placebo chooser wins 16 of 48 cells OOS, and all 16 are SMALL
  (0 of 16 on U56, 0 of 16 on B136).

  **THE FLOOR GATE IS AN INERT DIAL.** k changes the pick in **0 of 12** (panel, S) groups and
  0 of 48 cells ever fell back to the raw chooser, although the licensed set shrinks from 18-22
  arms at k=0 to 9-20 at k=2 (SMALL 7-9 down to 2-4). Only S moves the pick, and it moves it
  between exactly two arms per panel. Gating a chooser on its own resolution buys nothing
  because the arms the gate removes are never the argmax.

  **THE MECHANISM — placebo-differencing is a CONCENTRATION BIAS, not a neutral correction.**
  Mean placebo excess falls monotonically in N (U56 +0.1913 at N=5 -> +0.0289 at N=30; B136
  +0.2919 -> +0.0627) while mean OOS Sharpe RISES monotonically in N (U56 0.9456 -> 1.1237;
  B136 0.9301 -> 1.0254). A random 5-name portfolio is a terrible null, so subtracting it
  rewards exactly the arms that lose out of sample. Spearman(IS placebo excess, OOS Sharpe)
  over the 24 arms is **-0.765** on B136 and **-0.274** on U56 (raw IS Sharpe: -0.724 and
  +0.192); only on SMALL, where the composite's mean excess is NEGATIVE (-0.0419, i.e. the
  live score loses to coin-flipping on that panel), does the statistic help (+0.582) — and
  even there it is beaten by the raw IS Sharpe (+0.803). The record's standing habit of
  reporting a gross-matched null difference as the "clean" number is therefore not clean: on
  a grid that contains a size dial it imports a size preference of its own.

  **H_HINDSIGHT fires again.** The frozen N=20/H=126 anchor on U56 — 15.78% / 1.1522 / -19.13%
  full, OOS 17.28% / 1.1832 / -19.13%, 4b PASS on all four legs — beats all 16 placebo-chooser
  cells, the raw chooser (0.8996) and the no-choice GRIDAVG (1.1676) out of sample. Consistent
  with 1321 / 1323 / 1331: every chooser the record builds loses to the cell nobody had to
  choose. Reported, not claimed.

  **GATES 5/5**: G0 sample >= 10y; G1 the null shares every argument with its real arm except
  the ordering; G2 the chooser reads no row at or after 2017-01-01 (null frames built with
  stop=i_oos); G3 sigma measured, not assumed; G4 all 48 cells published; G5 exactly two tuned
  parameters (S, k).

  **SURVIVORSHIP (rule 9).** U56 / B136 / SMALL are current-constituent lists, so every absolute
  level is an upper bound. The headline is a DIFFERENCE between choosers built from the SAME
  names on the SAME days and the N-monotonicity is a within-panel shape, so both are
  first-order immune; the 4b pass count is not.

  **No RULES change.** RULES.md, PROTOCOL.md, scan.py, bot.py and baseline.py untouched.


## 2026-09-19 — idea 1350 (lane B): is the 2026-09-04 KEEP-4b pass TAPE-VINTAGE ROBUST? **ANSWERED — YES within the post-fix era / KEEP-4b CONFIRMATION (U56), no new book.**

  **The defect this closes.** Idea 1335's gate G1b replayed a committed cell to 1e-8 on the full
  sample but FAILED by 6.98e-3 on its HALVES, because commit 4e19a80 rewrote data/prices*.csv
  wholesale after idea 1305 had committed the same cell. No committed number in this family
  carries a TAPE STAMP, and the standing candidate sits only 1.10 pp inside a hard DD cap.
  14 vintages of data/prices.csv are recoverable from this repo's own history (14 DISTINCT
  blobs, 2026-09-03..2026-09-18, read offline with `git show`, with prices_broad.csv /
  prices_small.csv.gz taken as of the same commit). 3 panels x 2 readings x N {10,16,20,25} x
  H {63,126,252} = **912 books**, every one published.

  **THE VERDICT SURVIVES THE TAPE.** The frozen 2026-09-04 book (N=20, H=126, gross 0.75,
  weekly, 10 bps, t+1) clears 4b on **12 of 12** post-fix vintages on both readings. Head
  vintage (4e19a80d): 15.80% / 1.1537 / -19.13%, halves 1.2067 / 1.1203, OOS 17.32% / 1.1857 /
  -19.13%; SPY 15.12% / 0.8844 / -33.72%, OOS 0.8738. Across the 12 the anchor spans
  15.71..15.82% CAGR and 1.1480..1.1544 Sharpe at a MaxDD of -19.13% (spread 8.2e-7).

  **THE MARGINS BARELY MOVE, AND THE BINDER MOVES LEAST.** Restatement-only (V_TRUNC, every
  vintage cut to the common end date, so only rewrites of overlapping rows can act): every 4b
  margin spreads by <= **1.05e-4** and full Sharpe by **5.2e-6**. The drawdown-cap margin — the
  leg the record calls the modal binder — is **+1.1028 pp against a 1.05e-4 pp spread**, a
  margin-to-spread ratio of **10,521**. The 2020/2022 drawdown sits deep inside every tape.

  **IDEA 1335's RESIDUAL IS THE TAPE'S NEW ROWS, NOT ITS REWRITES.** Letting each vintage keep
  its own sample (V_RAW, up to 11 extra sessions) spreads full Sharpe by **6.4e-3**, the H2
  margin by 1.2e-2, the OOS margin by 1.2e-2 and the CAGR margin by 0.09 pp — the size of the
  6.98e-3 G1b residual, and ~1,000x the V_TRUNC spread. **Cross-run replay in this repo is
  resolution-limited to ~6e-3 of Sharpe unless both runs name the same tape blob**, and that
  limit comes from the extra week of data, not from the restatement.

  **THE VERDICT DOES FLIP — ON 2 OF 14, BOTH A FIXED BUG.** The two vintages below commit
  c006b439 ("Fix calendar-day index bug: align crypto to equity") carry ~6,060 calendar rows
  against ~4,700 trading rows and give 11.85/11.87% CAGR, 1.0028/1.0044 Sharpe, -20.89% MaxDD,
  DD margin **-0.66 pp** -> 4b FAIL. Published, but counted as a data bug, not as tape noise.

  **THE MECHANISM — PRICE CHURN IS AN UPPER BOUND ON WHAT A BOOK FEELS.** 9.2% of overlapping
  U56 price cells restate per daily step (auto_adjust back-adjusts the whole history on every
  ex-dividend), but the median |delta daily return| is **1.1e-6** (CSV formatting), only
  **0..699** return cells per step move by more than 1 bp, and the largest single move (5.1 pp)
  is in the two CRYPTO columns universe.json excludes. Reporting a restated-cell share without
  converting it to return space overstates the exposure by three orders of magnitude.

  **RULE 8 — THE CHOOSER IS VINTAGE-STABLE AND STILL LOSES.** Dials chosen on warm-up..2016-12-31
  only, 2017-2026 read ONCE, the chooser re-run SEPARATELY ON EACH VINTAGE: argmax IS Sharpe
  picks (16, 63) on **12 of 12** post-fix U56 vintages and loses to the do-nothing anchor by
  **-0.0400** of mean OOS Sharpe (pick 1.1388..1.1462 vs anchor 1.1759..1.1870); the pick clears
  4b **0 of 12**, the anchor **12 of 12**. H_HINDSIGHT fires again — the cell nobody had to
  choose is the one that passes. On SMALL the pick DOES move ((20,63) -> (10,252), 0.43 of OOS
  Sharpe) but only at the commit where the cached panel went from **445 to 665 names**: that is a
  universe rebuild, so on SMALL the vintage dial is confounded and is reported as such.

  **KEEP-path census.** 4a **0 of 912** at every cell (live RULES v2: full Sharpe 1.2011,
  MaxDD -12.05%). 4b 65 of 912 — U56 28/336, BROAD 37/312, **SMALL 0 of 264**.

  **GATES 8/8**: G0 every vintage >= 10y; G1 the 2026-09-16 vintage replays the committed U56
  anchor 15.7147% / 1.14798 / -19.1276% against 1.14804 (deviation **6e-5** of Sharpe) — the
  committed anchor IS reproducible once the tape is named; G2 determinism 0.0; G3 14 distinct
  blobs; G4 all 912 cells published; G5 exactly two tuned parameters (vintage, panel); G6 OOS
  starts on or after 2017-01-01 everywhere; G7 one V_TRUNC end date per panel.

  **SURVIVORSHIP (rule 9).** U56 / BROAD are current-constituent lists and SMALL a current
  sub-$2B screen, so every absolute level is an upper bound. The headline is a SPREAD of the
  SAME book over the SAME names across tapes, so it is first-order immune; the 4b pass count
  is not.

  **No RULES change.** RULES.md, PROTOCOL.md, scan.py, bot.py and baseline.py untouched. The
  memo (`2026-09-19_tape-vintage-certified-incumbent_B.memo.md`) carries the exact RULES wording
  and adds one reporting clause: publish the price tape's git blob beside every committed number.

## 2026-09-19 — idea 903 (lane B): is the per-arm 20-seed MEDIAN a biased estimator of every null-minus-BLOCK headline? **ANSWERED (yes, and it explains nothing) / CAPITAL ARM KILL / SCHEMA FIX PROPOSED.**

  **Why this run has a price leg.** Three lanes had skipped 903 as "a census / a null contrast,
  no book". Lane B's own 1265 and its 904 run (2026-09-18) overturned that premise, and 903's
  own second clause — "re-price the record's committed 20-seed placebo numbers against it" — is
  a question about money. 7,200 null books were built and every per-seed Sharpe STORED (the
  thing 885 could not do, and the reason 903 exists): 3 panels x 6 arms (N {5,10,15,20,25,30} at
  the frozen H=126, MAXVOL 0.60, GROSS 0.75, weekly, 10 bps, t+1) x 2 gross-matched null kinds
  (RAND, and a BLOCK circular bootstrap of the real key at LB=13 rebalance rows) x 200 seeds.
  Dials: S {5,10,20,50,100,200} x estimator {median, mean, trimmed10} — 18 cells per panel, all
  published.

  **THE DECLARED TEST, AND 885 IS RIGHT.** The sample mean is unbiased at every S by
  construction, so if the 20->200 drift vanishes under the MEAN, the drift IS the median's
  small-sample bias. It vanishes. Bias at S=20 (mean over 2,000 random size-S subsets minus the
  all-200 read, averaged over the 6 arms, RAND null): **median +0.002693 / -0.002938 / -0.003307
  (U56/B136/SMALL) against mean +0.000019 / -0.000184 / -0.000267.** Scored per (panel, kind)
  row against that row's own Monte-Carlo floor, the median clears at **4 of 6** and the mean at
  **0 of 6**. Mean |bias| at S=20: median **0.001779**, trimmed10 **0.000315**, mean **0.000168**.

  **AND IT EXPLAINS NOTHING. The per-arm SD of ONE 20-seed read is 0.027829 of Sharpe, so
  bias/noise = 0.0639** — the systematic error is **15.7x smaller** than the random error on the
  very number it biases. 885 measured a real effect and drew the wrong lesson from its size.

  **885's TWO SUPPORTING CLAIMS BOTH FAIL.** (1) "9 of 9 shift the same way": over this run's 36
  (panel, kind, arm) cells the sign is **15 positive / 21 negative**, consistent WITHIN a panel
  on RAND (U56 +, B136 -, SMALL -) and different ACROSS them — the unanimity is a property of
  885's one corpus, not of the median. (2) "cancels between same-construction nulls": true only
  in the trivial BLOCK-vs-BLOCK direction. The form the record actually publishes is
  **null-minus-BLOCK**, and there the contrast's median bias at S=20 is **+0.002049 / -0.002728
  / -0.002471 — 76% to 102% of the RAND arm's own bias** — because BLOCK's own median bias is
  3.6x to 8.3x smaller. A cross-construction contrast inherits the biased side nearly in full.

  **THE FIX IS FREE AND THE MEDIAN IS STRICTLY DOMINATED.** median -> mean removes the bias AND
  cuts the per-arm 1-read SD by **-20.3% (U56) / -24.1% (B136) / -21.4% (SMALL)**: the
  null-Sharpe distribution is near-symmetric, so the median's robustness buys nothing while it
  pays the usual efficiency penalty. Measured per-arm sigma = **0.0707 / 0.0759 / 0.1021**,
  between 885's assumed 0.067 and 904's 0.1307 (904's grid included H=21, which disperses more).
  **RECOMMENDED SCHEMA CHANGE, NOT ENACTED:** a committed placebo statistic should aggregate
  seeds with the arithmetic MEAN and quote its seed count and its per-arm 1-read SD. PROTOCOL
  rule 6 confines rules changes to the Sunday review; this run modifies no rule file.

  **THE CAPITAL ANSWER — KILL, NO NEW BOOK.** 108 chooser cells (S x estimator x null kind x
  panel), every one published: among the 6 arms pick argmax of Sharpe_IS - E_{s<=S}[null], read
  on IS rows only. **4a 0 of 108; 4b full 0 of 108; 4b full+OOS 0 of 108**, binding legs L_DD
  108 > L_H2 72 > L_H1 36 = L_CAGR 36. **THE DIAL IS ALL BUT INERT:** distinct picks over the 18
  RAND cells are **U56 1, B136 1, SMALL 2** — every seed budget and every estimator picks N=5 on
  two of three panels. Rule 8 (S, estimator picked on warm-up..2016 by argmax IS Sharpe of the
  selected book; 2017-2026 read ONCE): U56 (S=5, median) -> N=5, OOS 17.32% / 0.9118 / -25.85%;
  B136 (S=5, median) -> N=5, OOS 14.67% / 0.7513 / -28.12%; SMALL (S=20, median) -> N=25, OOS
  8.84% / 0.5236 / -36.87%. Mean d(OOS Sharpe) **-0.1536** vs doing nothing, beats it 1 of 3;
  **-0.0951** vs the raw IS-Sharpe chooser, beats it 0 of 3.

  **THE MECHANISM, INDEPENDENTLY REPRODUCING 904.** Placebo-differencing is a CONCENTRATION
  BIAS: a random 5-name portfolio is a terrible null, so subtracting it rewards exactly the arms
  that lose out of sample. U56's pick N=5 reads OOS 0.9118 against ARM-N15's 1.1971 and the
  frozen ANCHOR-N20's 1.1857. 904 found this at 50 seeds on a 24-book N x H grid; it is
  unchanged at H=126 with a 200-seed budget, so it is not a seed-budget artefact.

  **H_HINDSIGHT fires again.** Six comparand books clear 4b full AND OOS and **none is reachable
  by any chooser in this run** — U56 ARM-N15 (17.14% / 1.1722 / -20.14% full, OOS 19.01% /
  1.1971 / -20.14%), U56 ANCHOR-N20 (15.80% / 1.1537 / -19.13%, OOS 17.32% / 1.1857), B136
  ARM-N15 (OOS 1.0405), B136 ARM-N10 (OOS 0.9212). Consistent with 1321 / 1323 / 1331 / 904.

  **THE RE-PRICING (903's second clause) — THE PROBLEM IS SEEDS, NOT ESTIMATORS.** Mechanical
  harvest over research/backtests/*.md + CHANGELOG.md (LEADERBOARD.md and QUEUE.md excluded by
  declaration, 904's rule): **1,262 files -> 410 placebo-cued sentences -> 24 carrying a >=4-dp
  decimal -> 18 DIFFERENCES (|x| < 0.1) -> 4 stamped with a seed count -> 1 stamped S=20
  exactly.** 12 of 18 sit inside the per-arm 1-read 20-seed SD and only 3 of 18 inside the bias.
  The record's committed placebo numbers are not wrong because the median is biased; they are
  UNRESOLVED, and the fix for that is seeds.

  **A GATE THIS SCRIPT FAILED FIRST, KEPT IN THE RECORD.** G3 as originally written
  ("|bias_mean| <= 1e-12") FAILED at **1.824e-03**. The mean IS unbiased in expectation, but the
  measurement of it is a Monte-Carlo average with SE = sd/sqrt(R), ~3e-3 at S=5 and R=400 — the
  gate was measuring its own noise. Fixed by publishing the MC SE beside every bias, raising R
  400 -> 2000, and reading the three estimators on COMMON RANDOM NUMBERS so the median's bias is
  readable net of the mean arm's residual (bias_net 0.001648). No dial, book or verdict changed.
  Final gates **10/10**, including G2 (the IS slice of a full-sample build is bit-identical,
  0.000e+00, to a build stopped at IS_END, which licenses the build-once-slice-twice
  construction) and G8 (the frozen U56 anchor replays at 15.8028% / 1.1537 / -19.1276%,
  consistent with idea 1350's committed head anchor).

  **SURVIVORSHIP (rule 9).** U56 / B136 / SMALL are current-constituent lists. Every absolute
  level is optimistic. The bias headline is a difference between estimators computed on the SAME
  books and the SAME seeds, so it is first-order immune; the 0-of-108 pass count is not.

  **No RULES change.** RULES.md, PROTOCOL.md, scan.py, bot.py and baseline.py untouched.

## 2026-09-19 — idea 1534 (lane C): does ANY ruler ever rescue a DEVICE, or is the device side of the record simply EMPTY? **ANSWERED — THE SIDE IS EMPTY AND THE NUMBER IS -0.0727 ± 0.0291 OF SHARPE / KILL for capital, no new book.**

  **The defect this closes.** Eleven runs had returned 4a = 0 and the record's standing claim
  "no device beats a de-gross" was a COUNT OF FAILURES, not an effect size. A count cannot be
  compared to anything, cannot be pooled, and cannot say how big the loss is. This run states
  the number.

  **CONSTRUCTION.** BASE = the committed 2026-09-04 anchor shape: top-N by H-day momentum among
  names above their 200d MA with vol20 < 0.60, equal weight at gross 0.75, weekly, 10 bps, t+1.
  Exactly two tuned parameters, (N, H) = (20, 126), FROZEN at the committed anchor and not
  searched. DEVICE = any overlay that withdraws exposure: six families x five rungs x three
  panels = **90 device books**, every rung published. ANCHOR = the SAME base book de-grossed by a
  CONSTANT chosen so its realised mean gross equals the device's, to **1.92e-07** over all 90
  pairs (G1). Families: BAND (200d hysteresis band), STOP (trailing equity stop, re-entry
  fraction 0.50 frozen from idea 1468), VOLTGT (gross scaled to a vol target, no leverage),
  MAXVOL (name-level vol ceiling), MADIST (distance above the 200d MA), SPYFILT (index MA gate).

  **THE HEADLINE.** Pooled over all 90 pairs the device costs **-0.0727 of Sharpe, SE 0.0291,
  t -2.50, 95% CI [-0.1298, -0.0157]**; pooled dCAGR **-0.69 pp/yr**; pooled dMaxDD **-1.55 pp**,
  i.e. the device is **DEEPER** than the plain de-gross twin, not shallower. SEs come from a
  circular block bootstrap, LB = 65 trading days (~ the record's LB = 13 rebalance rows), B = 500,
  with the SAME blocks drawn for every book and every panel in a replicate, so cross-book and
  cross-panel dependence is carried rather than assumed away.

  **NO RULER EVER RESCUES A DEVICE.** Scored book by book against its OWN bootstrap SE:
  **0 of 90 significantly POSITIVE, 17 significantly NEGATIVE, 73 indeterminate.** This
  reproduces 1509's 337-contrast reading (0 positive / 25 negative) on an independent
  construction — paired matched-exposure twins rather than bracketed contrasts.

  **AND THE POOLED SIGNIFICANCE IS ONE FAMILY.** STOP carries it: **-0.2522, SE 0.0718, t -3.51,
  0 of 15 wins, dMaxDD -7.23 pp**. Ex-STOP the pooled effect over the remaining 75 books is
  **-0.0368, SE 0.0244, t -1.51 — indistinguishable from zero.** By family: BAND -0.0013
  (t -0.12), VOLTGT -0.0249 (t -0.62), MAXVOL -0.0508 (t -1.18), MADIST -0.0568 (t -2.42),
  SPYFILT -0.0504 (t -0.71). By panel: U56 -0.0684 (t -2.41), B136 -0.0800 (t -2.91), SMALL
  -0.0698 (t -1.49). **The record's sentence should be "STOPS LOSE, THE REST ARE FREE AND
  POINTLESS", not "devices lose".**

  **THE ONE FAMILY THAT BUYS ANY DRAWDOWN.** VOLTGT is alone in a POSITIVE pooled dMaxDD at
  matched exposure (**+0.97 pp**, against BAND -0.56, MADIST -0.54, MAXVOL -0.53, SPYFILT -1.40,
  STOP -7.23) and pays -0.56 pp/yr of CAGR for it. Filed as idea 1537.

  **BOTH KEEP PATHS.** **4a 0 of 93** — the twelfth consecutive 4a zero (live RULES v2 on U56:
  8.62% / 1.2010 / -12.05%, halves 1.228 / 1.181). **4b 31 of 93**, but **6 of the 31 are the
  frozen BASE itself** at degenerate rungs (MAXVOL m=0.60 and MADIST k=0.00 ARE the BASE;
  G2 |dSharpe| = 0.00e+00) and the remainder are inherited from it — no device CREATES a 4b pass
  its own de-gross twin does not already have.

  **RULE 8.** Device and rung chosen by argmax Sharpe on warm-up..2016-12-31 only, 2017-2026 read
  ONCE. The chooser picks the **LOOSEST** rung (MAXVOL m=0.80, i.e. the least device) on BOTH U56
  and B136, and MAXVOL m=0.25 on SMALL. Against its own matched-exposure anchor it runs
  **-0.0021 / +0.0626 / -0.1953**, mean **-0.0449** of OOS Sharpe, beating it **1 of 3**; against
  the do-nothing frozen BASE, mean -0.0450, **1 of 3**. H_HINDSIGHT fires again. The one book that
  beats both (B136 MAXVOL m=0.80, OOS 15.07% / 1.0124 / -19.37%) wins by REMOVING device, which is
  the thesis, not a counterexample — filed as idea 1541.

  **GATES 7/7**: G1 exposure match 1.92e-07 over all 90 pairs; G2 the two degenerate rungs replay
  the BASE at 0.00e+00; G3 samples 17.7y / 17.7y / 15.6y (rule 1); G4 all 93 books published in
  the script's output and in `2026-09-19_pooled-device-vs-degross_C.csv`; G5 exactly two tuned
  parameters, both frozen; G6 OOS starts 2017-01-01 on every panel and the chooser reads no row
  at or after it; G7 10 bps per unit turnover, t -> t+1, no shorting, gross <= 0.75.

  **SURVIVORSHIP (rule 9).** U56 / B136 / SMALL are CURRENT-constituent lists, so every absolute
  level is an upper bound. The headline is a DIFFERENCE between two books over the SAME names on
  the SAME days, so it is first-order immune; the 4a / 4b pass counts are not.

  **No RULES change.** RULES.md, PROTOCOL.md, scan.py, bot.py and baseline.py untouched. No memo:
  this run produces no KEEP candidate.

## 2026-09-19 — idea 708 (lane B): is the per-r COST DRAG INVERSION a record-wide fact or a CAND-n GROSS/n CONVENTION? **ANSWERED — IT IS A CONVENTION, AND THE RAW CLAIM IS NOT EVEN SIGN-STABLE. KILL (capital), NO NEW BOOK, NO RULES CHANGE — with a METHOD FINDING and a self-logged statistic correction.**

  **The claim under test.** Idea 703 (lane C, 2026-09-11) measured cost drag on OOS Sharpe
  monotone DECREASING in the selection ratio at every width (k = 400: −0.1219 / −0.1168 /
  −0.0981 / −0.0805 at r = .05/.10/.25/.50) and committed the sentence *"holding more names is
  CHEAPER, not dearer"*, which inverts the record's recurring cost-of-breadth reasoning and has
  been quoted since. Every book in that ladder sizes at GROSS/n, so one replacement costs 2G/n
  of NAV: turnover per unit NAV is a replacement FRACTION, and a fraction falls as its
  denominator grows even when the book churns the same number of slots.

  **CONSTRUCTION.** DIAL 1 FAMILY {CAND, MADIST, BAND, ADAPT, EWALL}; DIAL 2 COST RUNG {0, 5,
  10, 25, 50} bps, 10 binding. Exactly two tuned parameters. NOT dials, published at every
  value: breadth n {5, 10, 20, 40, 80, ALL} (the axis the question is about) and PANEL {U56,
  B136, SMALL}. Gross frozen at the live 0.75, weekly, t+1, no shorting, no leverage. **25 books
  per panel, 75 in all, × 5 rungs = 375 cells, every one published.** Costs are RECONSTRUCTED
  from the turnover identity, not re-fitted (G1 proves the reconstruction exact at 0.000e+00).

  **THE PRE-REGISTERED DISCRIMINATOR, AND IT IS UNANIMOUS.** Drag re-cut in three currencies:
  T_nav (per unit NAV, the record's), T_gross (per unit deployed capital), T_slot (NAME SLOTS
  replaced per year = T_nav · nbar / gbar). Meaned over three panels: **rho(n, T_nav) −0.9952
  (CAND) / −0.9952 (MADIST) / −0.9952 (BAND) / −0.9804 (ADAPT) against rho(n, T_slot) +0.9952 /
  +0.9952 / +0.8216 / +0.9804.** H_CONVENTION legs 4 of 4 and 4 of 4; **H_GENERAL 0 of 4.** Per
  unit NAV a wide book looks far cheaper (U56 CAND 23.67 → 8.20 ×/yr, n = 5 → ALL); in slots it
  churns **more than twice as much** (157.7 → 408.7 on U56, 196 → 1006 on B136, 223 → 4152 on
  SMALL). Nothing got stabler — GROSS/n shrank the slot.

  **THE DRAG IS T_nav/vol AND NOTHING ELSE.** Over the 75 books, **drag(10 bps) = +0.000167 +
  0.999786 × (10/1e4)·T_nav/vol_0, R² 0.999983, max |residual| 0.000735 against a mean |drag| of
  0.106382, Spearman 0.999516.** Slope 1.000, intercept 0.0002. Any ordering of books by drag is
  an ordering by T_nav, so the inversion restates without residue as "T_nav falls with n" — the
  convention written down.

  **AND 703's RAW CLAIM DOES NOT REPLICATE WITH A STABLE SIGN. 3 of 12 arms run the other way.**
  rho(n, drag) is −0.81 / −0.75 / −0.81 / −0.94 on U56 and −1.00 / −0.83 / −0.60 / −1.00 on B136
  (CAND / MADIST / BAND / ADAPT), but **+0.26 (CAND) / +0.43 (BAND) / +0.60 (ADAPT) on SMALL**,
  where drag RISES from n = 5 to n = 40 (CAND +0.0810 → +0.1860) before falling. "Monotone
  decreasing at every width" is a property of 703's one panel.

  **METHOD FINDING (G8): THE RECORD HAS TWO CURRENCIES, NOT THREE.** Every count family
  re-spreads the full gross over the names it holds, so gbar is constant and T_gross is a fixed
  multiple of T_nav: their rank correlations against n agree on **12 of 12 arms at max |Δrho|
  0.000e+00**. "Per unit deployed capital" is not an independent reading of anything on any
  GROSS/n ladder in this record.

  **BOTH KEEP PATHS.** **4a 0 of 75** — another consecutive 4a zero (live RULES v2 on U56 8.62% /
  1.2010 / −12.05%, halves 1.2276 / 1.1805). **4b 13 of 75** (U56 3 / B136 10 / SMALL 0), binding
  legs CAGR 34 < H2 38 < DD 39 < OOS 40 < H1 46. **Not one of the 13 is a new book:** they are the
  wide/ALL ends — idea 1454's re-spread book (U56 BAND-ALL 12.19% / 1.1567 / −17.71% full, OOS
  1.1950) and its neighbours, already killed as a dial by idea 1555 (RESPREAD loses to the SHY
  sleeve on Sharpe 6 of 6 and MaxDD 6 of 6). **H_HINDSIGHT fires again:** all 13 clear 4b full AND
  OOS and none is reachable by any chooser in this run.

  **RULE 8** (params on warm-up..2016-12-31 only, 2017–2026 read ONCE). **C_DRAG — "pick the
  cheapest book", this idea's own dial made into a real selector — picks EWALL-ALL on 3 of 3
  panels and loses to doing nothing on 2 of 3, mean dOOS Sharpe −0.0430.** C_SHARPE picks BAND-5
  on U56 and B136 and EWALL-ALL on SMALL. Both choosers pooled: mean **−0.0556** vs LIVE (beats it
  2 of 6) and **+0.0793** vs SPY (4 of 6). The cheapest book in the grid is the one with no
  selection in it at all.

  **A CORRECTION THIS RUN MADE TO ITSELF, LOGGED RATHER THAN HIDDEN.** The per-slot currency was
  first written `T_nav / nbar`, which divides by breadth TWICE (a GROSS/n book already carries one
  factor of 1/n inside T_nav) and forces rho(n, ·) = −1 by construction. The first pass printed
  rho(n, T_nav) == rho(n, T_gross) == rho(n, T_name) to four decimals on 12 of 12 arms — the
  signature of exactly that degeneracy — and read **H_GENERAL** off it. Corrected to
  `T_nav · nbar / gbar`, the verdict **REVERSED to H_CONVENTION, 4 of 4 against 0 of 4.** Both the
  erroneous reading and the fix stand in the script docstring and the result memo.

  **GATES 91/91**, including G1 cost identity 0.000e+00 over 9 spot cells; G2 this script's own
  band machinery replays `baseline.rules_v2_weights` at exactly 0.0 on all three panels; G3
  ADAPT-ALL == CAND-ALL at 0.000e+00 (degeneracy checked, not assumed); G5 no chooser reads a row
  on or after 2017-01-01; G6 gross in [0, 1] on all 75 books; G7 all 375 cells published.

  **SURVIVORSHIP (rule 9).** U56 / B136 / SMALL are CURRENT-constituent lists, so every absolute
  level is an upper bound. The headline is a set of within-book turnover decompositions and a
  difference between two cost rungs on the SAME book over the SAME days, so it is first-order
  immune; the 4a / 4b pass counts are not.

  **WHAT THE RECORD SHOULD SAY INSTEAD.** *The cost drag of a GROSS/n book falls with n because
  the convention shrinks each slot to G/n, not because wide books churn less: in name-slots per
  year, breadth RAISES turnover monotonically on 4 of 4 families and 3 of 3 panels. Drag is
  T_nav/vol to R² 0.99998 and carries no information of its own. The sign of drag-vs-breadth is
  panel-dependent, so "holding more names is cheaper" should not be quoted unqualified.*

  **No RULES change.** RULES.md, PROTOCOL.md, scan.py, bot.py and baseline.py untouched. No memo:
  this run produces no KEEP candidate.

## 2026-09-19 — idea 766 (lane B): is the DAILY-CADENCE WIN of the MOMENTUM SLICE an EDGE the IS SELECTOR is MISSING? **ANSWERED — NO. IT IS REAL INFORMATION PRICED AT 2.62 bps ON A 10 bps TAPE. KILL for capital, no new book, no RULES change.**

  **THE CLAIM UNDER TEST.** Idea 563 (cloud, 2026-09-11) committed two sentences side by side:
  MOM-D (the daily-depth-matched 12-1 momentum slice) beats the MA slice on Sharpe in **66.7%**
  of pairs at cadence D and **13.0%** at Q, *and* the IS-Sharpe selector picks cadence D in **0
  of 54** MA-THRESH cells and 4 of 54 MOM-D cells. Read together those say the record's own
  selector systematically refuses the one cell where the momentum slice wins. Either it is an
  edge left on the table, or it is churn the selector is right to avoid. Nobody had priced it.

  **BOTH CLAUSES OF THE PREMISE REPRODUCE.** On this run's independent grid (5 theta x 3 gross,
  3 panels) MOM-D beats MA-THRESH on Sharpe in **0.6667** of pairs at D (mean **+0.1063**),
  0.6778 at W, 0.4000 at M and **0.2000** at Q (mean −0.0275) — 563's 66.7% is hit to four
  decimals and its 13.0% at Q lands at 20.0% on the wider gross axis. The selector picks D in
  **0 of 90** MA-THRESH cells and **3 of 90** MOM-D cells. The premise is not the problem.

  **CONSTRUCTION.** Idea 563's, verbatim, so the premise is tested rather than re-invented.
  MA-THRESH = `px > MA200*(1+theta)`; MOM-D = top k_t by 12-1 momentum with k_t = |MA-THRESH_t|
  pinned EVERY DAY, so the two arms hold the same NUMBER of names each day and only the NAMES
  differ. DIAL 1 CADENCE {D, W, M, Q}; DIAL 2 SELECTOR {S_SHARPE, S_CAGR, S_FORCE_D}. Exactly
  two tuned parameters. NOT dials, published at every value: PANEL {U56, B136, SMALL439} x THETA
  {0.12, 0.06, 0.00, −0.06, −0.12} x ARM x CONSTRUCTION {RESPREAD, DEGROSS} x GROSS {0.50, 0.75,
  1.00}. **720 books, every one in `.grid.csv`.** S_ORACLE (argmax OOS Sharpe) is printed as an
  UNREACHABLE upper bound, never as a verdict.

  **LEG 2 — THE TURNOVER-MATCHED CONTROL, AND IT IS THE WHOLE ANSWER.** Because the engine's
  cost is exactly `turnover x c / 1e4` in return space, the rung at which the daily book's
  advantage over the same cell at a slower cadence crosses zero is computable EXACTLY off one
  held path. Bisected over 540 daily-vs-slower pairs: **at 0 bps the daily cell genuinely wins
  for the momentum arm** — MOM-D takes 0.80 (vs M) / 0.86 (vs Q) / 0.69 (vs W) of pairs on
  Sharpe and **1.0000 of them on SMALL439** — and **at 10 bps that collapses to 0.12 / 0.41 /
  0.03.** Median break-even **c\* = 2.62 bps for MOM-D** (IQR 0.52–7.89, p90 16.90) and **0.00
  bps for MA-THRESH**, whose daily book is behind before a single basis point is charged. Only
  **0.1278 of 540 pairs** have c\* above the protocol's binding 10. Median daily turnover
  8.99x/yr against the weekly twin's 3.76x.

  **LEG 1 — RULE 8, AND IT AGREES.** Cadence chosen on IS Sharpe (start..2016-12-31) ONLY,
  2017–2026 read ONCE, over 180 (panel, theta, arm, construction, gross) cells. **S_FORCE_D beats
  S_SHARPE on OOS Sharpe in 0.1111 of 180 cells, mean −0.1033** (MA-THRESH 0.0556 / −0.1422;
  MOM-D 0.1667 / −0.0645). Mean OOS Sharpe: S_FORCE_D **0.8242**, S_CAGR 0.9054, S_SHARPE
  **0.9275**, unreachable S_ORACLE 0.9538 — **the selector the record already uses banks 97.2%
  of the oracle, and forcing the daily cell throws away a tenth of a Sharpe.** It beats RULES v2
  OOS in 0.15 of cells against the selector's 0.38, and SPY OOS in 0.55 against 0.67.

  **THE CLEANEST FORM OF THE FINDING.** Pooled over the 180 cells, the WEEKLY twin beats the
  DAILY twin of the SAME cell on full Sharpe in **0.9833** and on OOS Sharpe in **0.9944** —
  while at ZERO cost that falls to 0.5889 overall and **0.3111 on the MOM-D arm**. The daily
  book picks better names and hands the difference back at the tape. Nothing is left on the table.

  **BOTH KEEP PATHS.** **4a 15 of 720, 4b 31 of 720, and the two sets are DISJOINT (0 books pass
  both)** — the twenty-somethingth consecutive 4a/4b disjunction in this record. All 15 4a passes
  are DEGROSS books that fail 4b on the CAGR floor. **Only 3 of the 31 4b passes sit at cadence
  D, and all 3 are dominated by their OWN weekly twin on full Sharpe, OOS Sharpe AND turnover
  (3 of 3)**: the best, U56 theta −0.06 MA-THRESH DEGROSS g1.00, runs 12.29% / 1.1271 / −18.83%
  (OOS 1.1926) at 6.61x/yr against its weekly twin's 12.97% / 1.1664 / −18.29% (OOS 1.2090) at
  2.97x. Live RULES v2 @10bps for reference: U56 8.62% / 1.2010 / −12.05% (halves 1.2276/1.1805,
  OOS 1.2766); B136 1.0972 (1.2296/0.9669); SMALL439 0.6596 (0.8057/0.5480). SPY 15.12% / 0.8843
  / −33.72% (0.9570/0.8249), OOS 0.8737.

  **GATES 8/8**: G0 fast_run vs `engine.backtest` (returns AND turnover) 0.000e+00 on every panel
  at D and W; G1 derived 25 bps rung vs a fresh engine run at 25 bps 0.000e+00; G2 daily depth
  match exact on 0.9694..1.0000 of days, mean |dk| <= 0.031, max |dk| = 1 — REPORTED, not assumed
  away, since 12-1 momentum needs 252 closes where the 200d MA needs 200; G3 the live baseline row
  is produced by the committed `baseline.rules_v2_weights` through `engine.backtest`, unmodified;
  G4 target-gross identity between the two arms 0.000e+00 on exact-match days; G5 no selector reads
  a row on or after 2017-01-01; G6 720 of 720 books published; G7 10 bps per unit turnover,
  t -> t+1, no shorting, max realised gross 1.0000.

  **SURVIVORSHIP (rule 9).** U56 / B136 / SMALL439 are CURRENT-constituent lists, so every absolute
  level is an upper bound. The headline is a cadence-minus-cadence and arm-minus-arm difference
  INSIDE one panel over the SAME names on the SAME days at identical daily depth, so it is
  first-order immune; the 4a / 4b pass counts are not.

  **WHAT THE RECORD SHOULD SAY INSTEAD.** *The daily cadence win of the momentum slice is real
  and it is not alpha the selector is missing. At zero cost the daily book holds better names
  (MOM-D wins 0.69–0.86 of daily-vs-slower pairs, 1.0000 on SMALL439); the advantage breaks even
  at a median 2.62 bps and the protocol charges 10. Forcing it costs 0.1033 of OOS Sharpe against
  the IS selector, which already banks 97.2% of the unreachable oracle. Idea 563's two sentences
  are both true and their juxtaposition is not evidence of a missed edge.*

  **No RULES change.** RULES.md, PROTOCOL.md, scan.py, bot.py and baseline.py untouched. No memo:
  this run produces no KEEP candidate.

## 2026-09-19 — Research C (idea 1586): the weekly cadence and the MAXVOL 0.60 gate, priced together at 10 and 25 bps

  **No RULES change.** RULES.md, PROTOCOL.md, scan.py, bot.py and baseline.py untouched. One memo
  written (`2026-09-19_weekly-cadence-x-maxvol-gate-at-25bps_C.memo.md`) for an INCIDENTAL 4b
  passer that is explicitly NOT adopted.

  **WHAT WAS RUN.** 192 real books: 3 panels (U56 55 / B136 135 / SMALL 665) x 2 frames (LIVE =
  the live RULES v2 band shape at gross 0.75; INC = the frozen 2026-09-04 anchor, N = 20, H = 126)
  x cadence {D, W, M, Q} x MAXVOL {0.45, 0.60, 0.80, none} x cost {10, 25} bps, every one
  published. Two dials only. Cost is NOT a dial: weights are cost-independent, so
  `r(c) = r_gross - turnover * c / 1e4` is EXACT, and **G2 checks the derived 25 bps rung against
  a fresh 25 bps engine run at 0.000e+00**. That exactness is what makes the headline possible.

  **LEG 1 — THE GATE IS A DE-GROSS IN DISGUISE, AND IT IS SEPARABLE FROM THE CADENCE.** The 2x2
  interaction `[S(W,0.60) - S(W,none)] - [S(c,0.60) - S(c,none)]` has mean |I| **0.0482** over 36
  readings and **0.0121 on the LIVE frame**, against the record's own W->M step of 0.1053: the two
  inheritances are separable and "jointly" is the wrong word for them. The gate's own sign is
  one-directional — re-adding MAXVOL 0.60 to the live book costs **-0.0505 / -0.0352 / -0.1253**
  of Sharpe on U56 / B136 / SMALL at 10 bps (-0.0564 / -0.0391 / -0.1449 at 25) and
  **-0.85 / -0.54 / -1.41 pp/yr** of CAGR. It DOES buy 0.55-1.74 pp of drawdown, and **G10 shows
  how: mean realised gross falls 0.5317 -> 0.5192 (U56), 0.5306 -> 0.5214 (B136), 0.4124 -> 0.3670
  (SMALL).** It is a de-gross wearing an eligibility filter's clothes — the family eight
  2026-09-19 runs already found beaten at matched exposure. **RULES v2 clause 2's decision to drop
  the volatility filter is vindicated on all three panels.**

  **LEG 2 — THE COST INVERSION IS REAL AND ONE-DIRECTIONAL.** Over the 24 (panel, frame, MAXVOL)
  groups the full-sample cadence argmax moves between 10 and 25 bps in **5 of 24** and the OOS
  argmax in **4 of 24** — and **9 of 9 of those moves go SLOWER, not one goes faster.** Argmax
  distribution FULL: 10 bps {M 11, W 10, D 3} -> 25 bps {M 15, W 7, Q 1, D 1}. Idea 1009's
  0-vs-10 inversion is therefore not a zero-cost artefact; the ordering is still sliding at rungs
  a real book pays.

  **LEG 3 — THE SHARPEST NUMBER: c\* = 12.4 bps.** Because the cost axis is exact, the break-even
  rung at which a slower rival overtakes W is readable by bisection for all 72 (panel, frame,
  MAXVOL, rival) pairs with no extra backtest. **For the frozen anchor's own cell (U56, INC,
  MAXVOL 0.60), W vs Q: c\* = 12.4 bps.** At 25 bps the quarterly twin already wins on full Sharpe
  (1.1329 vs 1.1217) AND OOS (1.1706 vs 1.1546), at 1.64x/yr against 2.87x/yr of turnover, passing
  4b FULL and OOS at both rungs. Across all 72 pairs: 58 finite c\*, 14 never overtake W; of the
  58, **25 are already ahead at 10 bps, 7 cross between 10 and 25, 26 cross above 25**; median c\*
  **19.2 bps**. **The live weekly cadence is optimal by 2.4 bps of cost, not by a margin.**

  **BOTH KEEP PATHS.** At the binding 10 bps: **4a 0 of 96** (3 of 96 on OOS alone), **4b 7 of 96
  FULL, the same 7 OOS, 7 BOTH**, and **4a n 4b = 0** — the umpteenth consecutive disjunction. All
  7 sit on the INC frame; the LIVE frame passes 4b **0 of 48**, still failing on the CAGR floor.
  **The best of the seven is the frozen 2026-09-04 anchor itself** (15.80% / 1.1537 / -19.13%,
  OOS 17.32% / 1.1857): it is its own grid's argmax. The same 7 pass at 25 bps.

  **RULE 8.** Three IS-only choosers x 3 panels x 2 frames x 2 rungs = 36 walk-forwards, 2017-2026
  read once. Pooled mean OOS Sharpe **C_ANCHOR (change nothing) 0.9081 > C_MEMO 0.9001 > C_SHARPE
  0.8466**; C_SHARPE beats the anchor in **2 of 12** and costs **-0.0615** of OOS Sharpe (-0.0625
  at 10 bps, -0.0605 at 25). Tuning these two dials is negative-value out of sample at both rungs.
  Live RULES v2 OOS for reference: U56 1.2769 / B136 1.1019 / SMALL 0.6473; SPY OOS 0.8738.

  **GATES 20/20.** G1 fast_run vs `engine.backtest` (returns AND turnover) 0.000e+00 over 12
  panel x cadence runs; G2 as above; G3 LIVE (W, none) replays `baseline.compare`'s RULES v2 row
  to **2.220e-16** (the `none` rung reduces the frame exactly); G4 INC (W, 0.60) replays the
  committed 2026-09-04 anchor to **3.718e-05**; G5 two dials; G6 no chooser reads a row on or
  after 2017-01-01, TESTED on truncated IS input; G7 192 of 192 published; G8 max realised target
  gross 0.7500, no shorting; G9/G10 turnover, realised gross and names held published per cell.

  **SURVIVORSHIP (rule 9).** U56 / B136 are current-constituent lists and SMALL a current sub-$2B
  screen carried back to 2010, so every absolute level is an UPPER BOUND. The headline is a
  cadence-minus-cadence and rung-minus-rung contrast inside one panel over the same names on the
  same days, so it is first-order immune; the 4b pass counts are not.

  **WHAT THE RECORD SHOULD SAY.** *Neither inheritance is jointly anything: the two dials are
  separable, and the MAXVOL gate is a de-gross that costs Sharpe and CAGR on every panel at every
  rung. The weekly cadence survives, but only just — its margin over a quarterly twin on the
  frozen anchor's own cell is 12.4 basis points of trading cost. Quote cadence verdicts as a
  break-even rung, not as a delta at one rung.*

## 2026-09-19 — idea 1617 (lane C): is EVERY eligibility filter a de-gross in disguise?

  **THE QUESTION, AND WHY IT IS NOT THE USUAL ONE.** Eight 2026-09-19 runs found every
  POSITION-SIZING device (trailing stops, breadth throttles, vol targeting, MA-distance gates,
  SPY filters, the drawdown-budget ladder) beaten at matched exposure by a plain constant
  de-gross. Idea 1586's G10 showed the inherited MAXVOL 0.60 gate has the same signature: it
  lowers REALISED mean gross and buys drawdown for CAGR. This run asks whether the whole
  ELIGIBILITY-FILTER family — a SELECTION claim, not an exposure claim — falls the same way.

  **DESIGN.** Two dials and no more: FAMILY {MAXVOL, BAND, RANKCUT} x RUNG, 12 cells including
  the common BASE anchor (hold every priced name at 0.75/N_priced, weekly, t+1, gate-out to
  cash). Each non-BASE cell is paired with a constant de-gross of the SAME unfiltered book,
  scaled by a k solved by 60-step bisection so the twin carries the same **REALISED** mean gross
  — not the same target gross, which is the distinction the idea turns on (the live band runs at
  a realised 0.533 against a target 0.750). 3 panels x 4 cost rungs, **144 of 144 rows published**.

  **THE ANSWER IS SPLIT, AND THE SPLIT IS THE FINDING.** On the SHARPE axis the null holds:
  dSharpe > 0 in **13 of 33** at 10 bps, mean **-0.0273**, decaying monotonically with cost
  (17/33 at 0, **5/33 at 25, 2/33 at 50**), mean dCAGR **-1.12 pp/yr**. On the DRAWDOWN axis the
  null is **REJECTED**: **30 of 33** filters are SHALLOWER than their matched twin, mean
  **+3.67 pp**, holding at every cost rung (30/30/30/29) and out of sample (30 of 33, +4.09 pp).
  This is the opposite sign from every position-sizing device the record has priced.

  **BY FAMILY (10 bps).** BAND dMaxDD **+5.00 pp** (dSharpe > 0 in 6 of 12, mean -0.0006);
  MAXVOL **+4.95 pp** (4 of 12, -0.0389); **RANKCUT +0.19 pp** (3 of 9, -0.0474) — and on SMALL
  all three RANKCUT rungs are DEEPER than their twin, the only 3 negative dMaxDD cells in the
  run, at 2.7-3.8x/yr turnover against the twin's 0.2-1.1x. **The momentum screen's own rank cut
  IS a pure de-gross in disguise; the price-vs-MA and volatility gates are not.**

  **CAPITAL.** 4a **0 of 36** at 10, 25 and 50 bps (4 of 36 at 0 bps only, cost-matched
  comparand). 4b FULL 4 of 36, FULL+OOS **3 of 36**, twins **0 of 36** on every reading: all
  three passers' twins miss the DD cap (-21.69% / -22.22% / -24.55% against -20.23%), so the
  passes are bought ENTIRELY with drawdown the twin cannot buy. Leg failures over 36 cells:
  **CAGR 26**, H2 12, DD 10, H1 9 — the CAGR floor binds the whole family, as it binds the live
  book. Incidental **PARK** (memo written, NOT adopted): vol20 < 0.60, no band, no ranking —
  U56 11.52% / 1.1279 / -16.88%, **OOS 12.04% / 1.1765 / -16.88%**, B136 12.24% / 1.1291 /
  -18.70% (OOS 11.80% / 1.1058), clearing 4b FULL and OOS at 0/10/25/50 bps.

  **RULE 8.** Four legal IS-only choosers x 3 panels, 2017-2026 read once. Pooled mean OOS
  Sharpe **C_LIVE 0.9745 > C_BASE 0.9365 > C_MEMO 0.9324 > C_SHARPE 0.8534**; **0 of 12 picks
  pass 4b OOS**; **0 of 12 reach the PARK cell**; C_SHARPE minus C_BASE = **-0.0831**. Choosing
  an eligibility filter on in-sample rows is negative-value out of sample. Live RULES v2 OOS for
  reference: U56 1.2769 / B136 1.1019 / SMALL 0.6473; SPY OOS 0.8738.

  **GATES 15/15.** G1/G1b fast_run vs `engine.backtest` (returns AND turnover) **0.000e+00**;
  G2 the derived 25 bps rung vs a fresh 25 bps engine run **0.000e+00**; G3 BAND 0.03 on U56
  replays `baseline.compare`'s RULES v2 row to **2.220e-16**; **G4 the realised-gross match, max
  |gap| 1.443e-15 over 66 twins x 2 windows**; G5 two dials; G6 no chooser reads a row on or
  after 2017-01-01, TESTED on truncated IS input; G7 144 of 144 published; G8 max realised target
  gross 0.7500; G9/G10 turnover, realised gross and names held published per cell, filter AND twin.

  **SURVIVORSHIP (rule 9).** U56 / B136 are current-constituent lists and SMALL a current sub-$2B
  screen carried back to 2010, so every absolute level is an UPPER BOUND. The headline is a
  filter-minus-twin contrast inside one panel, same names, same days, same realised exposure, so
  it is first-order immune; the 4b pass counts and the PARK's CAGR leg are not.

  **WHAT THE RECORD SHOULD SAY.** *Eligibility filters are not de-gross in costume — but only on
  the drawdown axis, and only the price-and-volatility gates. Their Sharpe and CAGR are fully
  explained by the exposure they remove, and the effect gets worse with cost. The momentum
  screen's own rank cut is explained by exposure on BOTH axes and should be priced as a gross
  dial from now on. And since the +3.67 pp drawdown gap sits at ~1.25 of idea 1511's paired
  DD-contrast SE, the one surviving axis is not yet significant — idea 1624 is filed to settle it.*

## 2026-09-19 — idea 1653 (lane B): does a CONSTANT-GROSS U56 x SMALL NAV SPLIT clear 4b against its OWN CORNERS and a MATCHED-DE-GROSS TWIN? **NO — THE REALLOCATION DIRECTION IS THE TENTH DE-GROSS IN COSTUME, AND THE FIRST FAMILY BEATEN ON THE DRAWDOWN AXIS TOO. KILL (capital), NO NEW BOOK FROM THE DEVICE — but the appendix turns up a 4b KEEP-CANDIDATE THE RECORD ALREADY OWNED AND NEVER PRINTED.**

  **THE QUESTION, AND WHY IT IS NOT THE USUAL ONE.** Nine consecutive 2026-09-19 runs found every
  device family — trailing stops, breadth throttles, vol targeting, MA-distance gates, SPY filters,
  the drawdown-budget ladder, correlation-cluster caps, the momentum rank cut, the MAXVOL gate —
  beaten at matched exposure by a plain constant de-gross. Every one of those devices **REMOVES**
  exposure. A cross-panel NAV split only **MOVES** it, at constant total gross: it is the one
  direction the record has never priced, and the only lever that can lift CAGR, the 4b leg that
  binds 26 of 36 cells in idea 1617 and kills the live book on its own.

  **DESIGN.** Two dials and no more: `w` (NAV share to the live U56 band book) x `G` (total target
  gross), 11 x 3 = 33 cells, each at 10 / 25 / 50 bps, **99 of 99 rows published**. The other
  sleeve is the identical band book (200d +/-3% hysteresis, no ranking, no vol filter, gate-out to
  cash, weekly, t+1) run on the 665-name SMALL panel. `w = 1` is the live book exactly (G3 replays
  `baseline.rules_v2_weights` to 0.000e+00); `w = 0` is the SMALL book alone. Window
  2011-01-13..2026-09-18 (15.6y, the SMALL panel's intersection). Each cell is paired with a
  constant de-gross of the **U56 book alone**, bisected to carry the blend's OWN **realised** mean
  gross — idea 1617's method, pointed for the first time at the additive direction.

  **THE ANSWER IS NO, AND IT IS THE CLEANEST OF THE TEN.** **dSharpe > 0 in 0 of 30** paired cells
  at 10 bps (mean **-0.2316**), 0 of 30 at 25 and 50 (**-0.2445 / -0.2661**), mean dCAGR
  **-1.08 pp/yr**, and **OOS dSharpe > 0 in 0 of 30** (mean **-0.3448**). CAGR, Sharpe and OOS
  Sharpe are **monotone increasing in `w` at all three G**: every dollar moved out of the incumbent
  costs money on every axis, at every rung, in both windows.

  **AND IT IS THE FIRST FAMILY BEATEN ON THE DRAWDOWN AXIS AS WELL.** Mean **dMaxDD -1.05 pp**
  (18 of 30 shallower, the mean negative), widening to **-1.28 / -1.70 pp** at 25 / 50 bps. That is
  the **opposite sign** from idea 1617's eligibility filters (+3.67 pp), the one family a matched
  de-gross did not dominate. The reallocation direction buys nothing a scalar could not buy cheaper.

  **WHY.** corr(U56 book, SMALL book) daily = **0.7375** (IS 0.8597, OOS 0.6808), and the SMALL
  corner reads **4.26% / 0.6588 / -14.16%** against the incumbent's **8.14% / 1.1636 / -12.05%**.
  A 0.74-correlated sleeve with half the Sharpe and 1.18x the drawdown cannot lift a blend.

  **BOTH KEEP PATHS.** **4a 0 of 33 at 10, 25 and 50 bps.** 4b FULL **3 / 2 / 1 of 33** and 4b OOS
  **3 / 2 / 2** — and **every passer sits at w >= 0.8 with G = 1.00**, maximised at **w = 1.00**,
  i.e. at no split at all. **4a n 4b = 0**, the umpteenth consecutive disjunction. The pass belongs
  to the inherited gross dial and survives DESPITE the device, never because of it.

  **RULE 8.** Four IS-only choosers fitted on 2011..2016-12-31, 2017-2026 read once. C_LIVE
  (w 1.00, G 0.75) OOS **1.2766**; C_PREREG (1.00, 0.75) **1.2766**; C_CALMAR (1.00, 1.00)
  **1.2759**; C_SHARPE (0.80, 1.00) **1.1952**. **C_SHARPE minus C_LIVE = -0.0814**, and **0 of 4
  choosers picks any w below 0.8**. The two that clear 4b OOS get there by raising G, not by
  splitting. Live RULES v2 OOS on this window 9.46% / 1.2766 / -12.05%; SPY OOS 0.8737.

  **THE APPENDIX, AND IT IS THE RUN'S REAL FINDING.** Because every passer sat at G = 1.00 on a
  window whose SPY CAGR bar is 9.81%, the inherited dial was re-read on the LIVE frame's OWN 17.7y
  history (bars MaxDD >= -20.23%, CAGR >= 10.59% FULL / 10.68% OOS). **The live RULES v2 book with
  gross 0.75 -> 1.00 and nothing else changed clears 4b on BOTH windows at 10 AND 25 bps:** FULL
  **11.53% / 1.2008 / -15.91%**, halves **1.2282 / 1.1798** against SPY's 0.9570 / 0.8249; **OOS
  12.67% / 1.2759 / -15.91%**. At the live G = 0.75 the same book reads **8.62% / 1.2010 / -12.05%**
  and fails on the **CAGR floor ALONE** — exactly idea 1454's reading, which is a statement about
  **0.75**, not about the book.

  **PUBLICATION GAP, NOT A DISCOVERY.** Idea 1498's committed grid ALREADY carries
  `keep4b=True, keep4b_oos=True` for (U56, LIVE, G=1.00, F=0.00); its memo §4 and this CHANGELOG say
  the floor "does not close". Both are true — it does not close at 0.75 and it does close two rows
  down the same table. **G11 replicates that committed cell from an independently built frame to
  2.614e-04.** The record computed this on 2026-09-19 and printed the opposite sentence.

  **HONEST LABEL ON THE CANDIDATE: A DE-GROSS REVERSAL, NOT ALPHA.** Sharpe is invariant in G to
  3 dp (**1.2010 / 1.2010 / 1.2009 / 1.2008** across 0.50 / 0.75 / 0.85 / 1.00) because the book is
  never levered and un-invested NAV earns 0.00%/yr; raising G only stops throwing return away. Idea
  1600's deflation applies in full — rho(IS MaxDD, OOS MaxDD) is 1 **by construction** on a pure
  scale dial, so this survives rule 8 as **leverage selection, not forecasting**, and is worth less
  than a signal discovery. Max realised gross **0.7165**; no shorting, no leverage.

  **GATES 12/12.** G0 15.65y; G1 fast_run vs `engine.backtest` (returns AND turnover) **0.000e+00**
  with identical NaN masks; G2 the derived 25 bps rung vs a fresh 25 bps engine run **0.000e+00**
  (cost axis exact); **G3 the w=1, G=0.75 corner replays `baseline.rules_v2_weights` to 0.000e+00 —
  the corner IS the live book**; G4 target gross an exact convex combination of the two corners'
  (2.720e-14) and never above G (0.000e+00); G5 two dials, cost/window/panel published axes; **G6 no
  chooser reads a 2017+ row, TESTED on a hard-truncated array (0.000e+00)**; G7 99 of 99 published;
  G8 max realised gross 0.7165, no shorting; **G9 realised-gross match 3.331e-16 over 90 twins**;
  G10 turnover and realised gross published per cell AND per twin; **G11 independent replication of
  idea 1498's committed G=1.00 cell, 2.614e-04**. Deterministic, offline, 232s.

  **SURVIVORSHIP (rule 9).** U56 is a current-constituent list and SMALL a current sub-$2B screen
  carried back to 2010, so every ABSOLUTE level — including the appendix's 11.53% and its 4b pass —
  is an **UPPER BOUND**. The kill is a blend-minus-twin contrast inside one frame over the same
  names on the same days at the same realised exposure and is first-order immune; the appendix's
  pass is **NOT**.

  **WHAT THE RECORD SHOULD SAY.** *The reallocation direction is not an escape from the de-gross
  result — it is the tenth member of the same family, and the first one a matched de-gross beats on
  the drawdown axis too. The only thing on this grid that clears 4b is the gross dial, and the
  record has owned that number in a committed CSV since this morning while printing the opposite
  sentence. Before any new device is priced, the live book should be re-read at the exposure it was
  never actually run at.* **PROPOSED, NOT ENACTED** (rule 6: Sunday review only) — memo at
  `research/backtests/2026-09-19_cross-panel-nav-split_B.memo.md` carries the exact clause-2 wording.

## 2026-09-19 — idea 1660 (lane C): the matched-exposure twin is a CLOSED FORM, and the record can stop solving for it

**KEEP (method), with a boundary stated in the same breath.** Idea 1649 reported two panels at
in-band shares 0.7051 / 0.5482 and realised gross 0.5293 / 0.4113 at the same target 0.75 — ratios
0.7507 and 0.7503. This run asked whether that is a law, and priced the answer as real books rather
than as gross numbers. Two dials (band c {0.00, 0.01, 0.03, 0.05, 0.10} x target gross G {0.25,
0.50, 0.75, 1.00}); PANEL {U56, B136, SMALL}, CADENCE {W, M, Q}, SLICE {FULL, IS, OOS} and COST
{0, 10, 25, 50} bps published at every value. **8640 rows published.**

**THE FORM HOLDS.** `R / (G * mean in-band share)` over 540 points: U56 mean **0.998846**
(0.975495-1.015020), B136 0.997280, SMALL 1.005391. Realised gross IS target gross times the gate-out
complement, to within 0.12% on the live weekly cadence.

**AND IT IS A WEEKLY FACT, NOT A LAW.** The residual is monotone in the rebalance interval and grows
**16x**: mean absolute error 0.0253 pp weekly, 0.1504 monthly, 0.4137 quarterly (max 0.1253 / 0.8869
/ **1.7249** pp). A held-target-path refinement, also free, halves the tail to 0.6437 pp but is
biased +0.1638 pp rather than centred. The whole cadence term is the stale-weight effect.

**PRICED, THE SUBSTITUTION IS INVISIBLE.** Against pre-registered bars — |dSharpe| < 0.0089 (idea
1617's smallest committed device margin) and |dMaxDD| < 2.93 pp (idea 1511's measured paired
circular-block SE), both fixed before the run — replacing the 44-step bisection with `k = G * mean s`
moves the control by max |dSharpe| **0.000496** and max |dMaxDD| **0.5632 pp** over 180 cells x
FULL/OOS at 10 bps, 18x and 5x inside the bars, and does not drift at 0 / 25 / 50 bps. Using the
cell's own measured realised gross instead (`k = R_cell`, also bisection-free) is tighter still:
0.000169 and 0.2295 pp. **Same-slice KEEP-verdict flips: 0 of 540 on 4a and 0 of 540 on 4b.**

**THE BOUNDARY, PUBLISHED NOT BURIED.** Rule 8 fits the twin on IS rows and reads it OOS, and there
the 1.5 pp of gross the formula adds tips a knife-edge: on U56 quarterly, band 0.00 / G 1.00 — picked
by BOTH C_SHARPE and C_MEMO — TWIN_BISECT (k 0.689525) posts OOS MaxDD **-20.118%** and PASSES the
-20.230% cap, while TWIN_R (0.693907, -20.240%) and TWIN_A (0.704109, -20.523%) FAIL. **2 of 27
chooser rows flip.** The passing margin is 0.11 pp — **1/27th of the 2.93 pp SE the record itself
measured for a MaxDD contrast**. That is not a formula failure; it is a verdict that was never
adjudicable. The memo's proposed rule-4 wording says so: a twin whose gross is fitted on one slice
and read on another, or whose verdict turns on a sub-2.93 pp drawdown margin, MUST still be bisected.

**CAPITAL ARM.** 4b at 10 bps: 13 of 180 CELL books pass FULL, 11 pass OOS, **11 pass both — and all
11 sit at G = 1.00, the top gross rung**, while the band rung wanders freely across 0.00-0.10 among
them. On this grid the 4b pass is an EDGE-OF-GRID GROSS claim, the same sentence the rest of the
2026-09-19 record has written all day. The rule-8 legitimate pick on U56 weekly (C_SHARPE and C_MEMO
agree, IS rows only, 2017-2026 read exactly once) is **band 0.10 / G 1.00**: FULL 11.72% / 1.1726 /
-16.30% (halves 1.247 / 1.107), **OOS 12.14% / 1.1940 / -16.30%**, against SPY FULL 15.12% / 0.8844 /
-33.72% and OOS 15.26% / 0.8738 / -33.72%. It clears **4b on FULL and OOS at 0 / 10 / 25 / 50 bps**,
and its own realised-gross-matched twin FAILS 4b on both slices — at 1.7x the turnover. 4a fails
(live RULES v2 draws -12.05%; path 4a cannot adjudicate a growth book).

**THE HONEST HALF.** Pooled over all 180 cells at 10 bps, the band CELL beats its realised-gross-
matched twin on Sharpe in only **76 of 180 FULL** (mean dSharpe **-0.0407**) and **64 of 180 OOS**
(mean **-0.0469**), while running shallower in 104 of 180 (mean +0.62 pp). The de-gross result
survives a fourth family; the headline cell is one of the 76, not the rule.

**GATES 12/12.** G0 18.68y / 18.68y / 16.68y; G1 fast_run vs `engine.backtest`, returns
**2.776e-17** and turnover 1.943e-16; G2 the derived 25 bps rung vs a fresh 25 bps engine run
**1.735e-17** (cost axis exact); **G3 the (U56, W, c=0.03, G=0.75) cell replays
`baseline.rules_v2_weights` to 1.735e-17 — that cell IS the live book**; G4 bisection quality
**2.900e-14** over every twin; G5 two dials; **G6 no chooser reads a 2017+ row, TESTED on a
hard-truncated array (0.000e+00, argmax identical)**; G7 8640 of 8640 published; G8 max realised
gross 0.982143, no shorting, no leverage, **0 twins infeasible**; G9/G10 turnover, realised gross
and in-band share published per cell and per twin. Deterministic, offline, 695s.

**SURVIVORSHIP (rule 9).** U56 and B136 are current-constituent lists and SMALL a current sub-$2B
screen carried back to 2010, so every ABSOLUTE level — including the 4b pass — is an **UPPER BOUND**.
The twin-minus-twin contrast that carries the method result is inside one frame over the same names
on the same days at the same realised exposure and is first-order immune; the 4b pass counts are NOT.

**WHAT THE RECORD SHOULD SAY.** *The control the record has been paying 44 runs a cell for is one
multiplication, and has been since the convention was written: gated-out weight goes to cash, so
realised gross is target gross times the in-band share. Retire the bisection for same-slice
contrasts. Keep it for the two cases that actually bite — a gross fitted on one window and read on
another, and any verdict whose margin is under the record's own 2.93 pp drawdown SE — and note that
the second case is really an argument for not quoting such a verdict at all.* **PROPOSED, NOT
ENACTED** (rule 6: Sunday review only) — exact wording in
`research/backtests/2026-09-19_band-gate-out-rate-predicts-realised-gross_C.memo.md`.

## 2026-09-20 — idea 1628 (lane cloud): DOES THE MAXVOL 0.60 PARK SURVIVE A BAND CROSS AND A CAGR-FLOOR-CHARGED SPY? **ANSWERED — KILL THE CROSS. PARK CONFIRMED AND STRENGTHENED, BUT RULE 8 DENIES KEEP. NO NEW BOOK.**

  **THE CONSTRUCTION.** Equal weight over the priced constituents passing (vol20 < m) AND the 200d
  MA band of width c, gross 0.75, weekly, 10 bps, t+1, de-gross to CASH. Dials: m in {0.45, 0.60,
  0.80, 1.00, 1.50, inf} x c in {NOBAND, 0.00, 0.03, 0.10} — exactly TWO tuned parameters — on
  U56 / B136 / SMALL. **72 books, every rung published.** The cost axis is not a third dial: 1586's
  identity r(c) = r_gross − turnover*c/1e4 is EXACT (gate G3 = 0.000e+00 against the engine at
  c = 25), so 0/10/25/50 bps are restatements, not refits.

  **Q1 — SUBSTITUTES, NOT ADDITIVE.** The MAXVOL ceiling's Sharpe gain over its OWN no-ceiling twin
  is **+0.0176 with no band and −0.0422 / −0.0420 / −0.0403 once the band is on** (c = 0.00 / 0.03 /
  0.10). INTERACTION = [gain with band] − [gain without] is **negative in 37 of 45 band-on cells,
  mean −0.0590**, and on U56 and B136 the gain flips sign outright (U56 m = 0.45: +0.1141 → −0.0464;
  B136 m = 0.45: +0.1501 → −0.0347). The retired v1 vol gate buys nothing live clause 2 has not
  already bought. Same sign at 25 bps.

  **AND THE CROSS IS WORSE THAN EITHER ALONE.** **0 of 54 band-on cells clear 4b on any panel, FULL
  or OOS**, against 4 of 18 NOBAND cells on FULL. The mechanism is that the two devices fix
  DIFFERENT 4b legs and cannot be held at once: the band de-grosses to ~0.52 mean gross and fails
  the CAGR floor (band OOS CAGR 6.7–9.5% against SPY's 15.26%, floor 10.68%), while the ceiling
  alone holds 0.72 gross and clears it but pays drawdown. Binding legs over all 72 cells: SH 48,
  DD 60, CAGR 12.

  **THE PARK CELL REPLICATES — AND BREAKS AN EIGHT-RUN STREAK.** MAXVOL m = 0.60, no band, U56:
  full **11.52% / 1.1277 / −16.88%**, OOS **12.04% / 1.1762 / −16.88%**; 4b clears FULL *and* OOS at
  0/10/25/50 bps (Sharpe 0.9920 / 0.9774 / 0.9554 / 0.9188). B136 the same. Against the record's
  standing killer — a plain de-gross twin (no ceiling, band unchanged, gross re-scaled so realised
  mean gross MATCHES to 1e-4) — this is the **first device family in the record to survive**:
  **device 4b passes 4 of 60 cells, the matched de-gross twin 0 of 60**, and on the NOBAND cells the
  device is +0.0963 (U56) / +0.0983 (B136) of Sharpe and **+4.81 pp / +5.85 pp SHALLOWER**.

  **BUT THE SURVIVAL IS A CORNER, NOT A LAW.** With the band on the device loses to its matched twin
  in **44 of 45** cells; on SMALL it loses in **15 of 15** (NOBAND −0.1043, mean −0.0855). Pooled over
  all 60 cells the device wins on Sharpe only **11 of 60**, mean dSharpe **−0.0267**. The de-gross
  dominance finding stands everywhere except the un-banded large-cap corner.

  **Q2 — IDEA 1490'S WORRY IS A NO-OP HERE.** Charging SPY the candidate's OWN realised turnover
  moves **0 of 72** 4b verdicts on FULL (4 → 4) and gains exactly **1** on OOS (4 → 5, U56 m = 0.45
  NOBAND). Binding-leg counts are IDENTICAL under both conventions. At 10 bps the 4b bar is not a
  costless-SPY artefact; the re-read is worth publishing but is not a blocker.

  **RULE 8 (2017-2026 read ONCE).** Two IS-only choosers x 3 panels over the joint (m, c) grid:
  **0 of 6 reach the PARK cell** (IS rank #12 / #9 of 24 on U56, #2 / #2 on B136, #11 / #17 on
  SMALL), and the 6 picks clear **4a OOS 0 of 6** and **4b OOS 0 of 6** costless (1 of 6 charged).
  U56's Sharpe chooser takes m = inf, c = 0.10 → OOS 9.08% / 1.1944 / −12.35% against the live book
  at 9.46% / 1.2766 / −12.05% and SPY at 15.26% / 0.8737 / −33.72%. The exposure dial is
  unresolvable in sample, exactly as 1713 found, so PROTOCOL rule 8 forbids KEEP.

  **RESIDUE, not a rules change (rule 6; RULES.md and PROTOCOL.md untouched):** the ceiling and the
  band should never be written into the same clause — they are one device measured twice — and the
  matched-exposure de-gross twin should be a REQUIRED control beside any device claim, since it is
  the only ruler that separates this PARK from the eight families it killed. Gates 3/3.
  Survivorship: U56 / B136 / SMALL are CURRENT constituents; SMALL worst (delisted sub-$2B names
  absent), so every absolute level is optimistic.

## 2026-09-20 — idea 907 (lane cloud): IS THE DELAY-1 DRAWDOWN MOVE A GROSS FACT OR A WIDTH FACT? **ANSWERED — NEITHER OF 887'S TWO READINGS. IT IS A WIDTH FACT, AND ON DRAWDOWN IT IS NOT RELIABLY A COST AT ALL. KILL THE GROSS READING. NO NEW BOOK.**

  **THE DEFECT THIS CLOSES.** Idea 887's reached 4b cell lost 4.51 pp of MaxDD to one further day of
  execution delay at g = 1.00 and 3.50 pp at g = 0.75 on the same width, and the record has been
  reading that pair as evidence that the delay cost SCALES WITH EXPOSURE — i.e. that de-grossing
  buys execution risk back. It is one cell, and it does not replicate.

  **THE CONSTRUCTION.** Names inside the live 200d +/-3% band, ranked by `baseline.score`'s
  composite, top N held equal-weighted at gross g, shortfall to CASH; weekly, 10 bps. Axes:
  **d in {0, 1, 2, 3} EXTRA days beyond the engine's own t+1** x g in {0.50, 0.75, 1.00} x
  N in {5, 10, 20, 40, 80}, on U56 / B136 / SMALL = **180 books, every rung published**. Delay is
  an execution-realism axis and is NEVER tuned: only (g, N) are ever chosen, and only on IS rows,
  which is stricter than the idea's own "max 2 params (delay, gross)" allowance. Gate G2 proves
  `delay=d` is identical to pre-shifting weights AND the rebalance mask by d (0.000e+00).

  **(A) GROSS CARRIES NOTHING.** Regressing dMaxDD(d=1) on nominal gross gives **R² = +0.0012**
  pooled over 45 cells, and **+0.0005 / +0.0062 / +0.0016** within U56 / B136 / SMALL — with the
  slope the WRONG SIGN (−0.40 pp per unit of gross: more exposure, *less* drawdown cost). Realised
  mean gross is no better (+0.0014). Turnover carries +0.1351 pooled and is unstable across panels
  (+0.8063 on U56, +0.0408 on B136), so it is collinearity with width, not a carrier.

  **(B) WIDTH CARRIES IT — AND REVERSES SIGN.** N alone gives **R² = +0.4665**. Mean dMaxDD(d=1) by
  width: N=5 **−0.08 pp**, N=10 **+2.20**, N=20 **+0.83**, N=40 **−2.03**, N=80 **−3.10**. Narrow
  books lose drawdown to a stale trade; wide books GAIN it. A delay cost quoted without its width
  is unreadable.

  **(C) AND ON DRAWDOWN IT IS A COIN FLIP.** Mean dMaxDD(d=1) = **−0.437 pp** (one extra day makes
  drawdown SHALLOWER on average) against an SD of **2.427 pp**; only **21 of 45** cells get worse,
  and 32 of 45 move less than one SD. Same at d=2 (−0.54 pp, 21/45) and d=3 (−0.79 pp, 17/45).
  **887's pair does not replicate: g=1.00 loses more than g=0.75 at matched width in 8 of 15
  pairs.**

  **THE ONE LEG THAT DOES HAVE A SIGN IS SHARPE.** dSharpe(d=1) is negative in **37 of 45** cells,
  mean **−0.0357** (SD 0.0456); dCAGR −0.285 pp. Delay is a real RETURN cost and a non-cost on
  drawdown, so the two must never be collapsed into one "execution realism" number.

  **DELAY DOES NOT BREAK 4b — IT ADDS PASSES.** 4b FULL passes run **3 / 2 / 4 / 4** across
  d = 0/1/2/3 and 4b OOS **4 / 3 / 4 / 4**, with a NEW pass appearing at d=2 and d=3. Of the 3 cells
  clearing 4b FULL at d=0, 2 survive d=1 and 3 survive d=2 and d=3.

  **RULE 8 (2017-2026 read ONCE, at every delay).** Two IS-only choosers x 3 panels, (g, N) fixed on
  2009-2016 at d=0: the 6 picks clear **4a OOS 0 of 6 at every delay**, and 4b OOS runs
  **1/6 → 0/6 → 1/6 → 1/6** as d goes 0 → 3. U56's Calmar pick (g = 1.00, N = 10) clears 4b OOS at
  d=0 (12.59% / 0.8888 / −18.78%), LOSES it at d=1, and regains it at d=2 and d=3 against a live
  book at 9.46% / 1.2766 / −12.05% and SPY at 15.26% / 0.8737 / −33.72%. A 4b pass that blinks with
  one day of execution delay is noise, not robustness. Mean OOS Sharpe move at d=1: −0.1357.

  **RESIDUE, not a rules change (rule 6; RULES.md and PROTOCOL.md untouched):** any published delay
  or execution-realism cost must carry its WIDTH and its dispersion, and must quote the Sharpe and
  the MaxDD legs separately — the first has a sign, the second does not. Gates 3/3. Survivorship:
  U56 / B136 / SMALL are CURRENT constituents; SMALL worst (delisted sub-$2B names absent), so
  every absolute level is optimistic.

## 2026-09-20 — idea 775 (lane B): IS THE U56 FLOOR ADVANTAGE A DRAW-OVERLAP ARTEFACT? **ANSWERED / SPLIT — KILL THE U56 READING. THE SIGN OF THE ADVANTAGE IS SET BY THE MATCHING CONVENTION. NO NEW BOOK.**

  **THE DEFECT THIS CLOSES.** Idea 567's per-parent draw floor (U56 0.050224, B136 0.099511,
  SMALL439 0.094077, max/min 1.9813) has been used as a BAR: a cross-panel margin counts as
  evidence only if it clears its parent's floor, and 558 of the 607 census claims name U56, whose
  floor is the narrowest. But U56's floor is measured by drawing k = 36 of M = 55 names, so two
  draws share 65% of their constituents by construction against B136's 27% and SMALL's 5%.

  **THE CONSTRUCTION.** Idea 567's module is IMPORTED, not copied: its crc32 draw seeds, its
  EWall / MA-RS books at gross {0.50, 0.75, 1.00} x cadence {W, M}, 10 bps, t+1, warm-up 260, and
  its floor estimator (mean over the six cells of the sd across draws). Only the DRAW SCHEME moves:
  **K RULE {FIXED_K, RATIO_K (k = phi*M, overlap matched), DISJOINT (partitioned draws, overlap
  EXACTLY 0)} x LEVEL (k {12,24,36} / phi {0.0541, 0.2667, 0.6545})** = 8 cells x 3 parents x 24
  draws, every rung published.

  **(A) THE PAIRWISE ANSWER — ARTEFACT.** The **U56/B136 floor ratio runs 0.6517 .. 1.5874** across
  the eight schemes. At 567's own rung (k = 36 fixed) U56 is **0.652** of B136 with P(U56 narrower)
  **0.994**; at MATCHED expected overlap (phi 0.2667 and 0.6545) U56 is **1.504x and 1.587x WIDER**
  with P **0.025 / 0.005**. Its bootstrap interval covers 1.0 in **5 of 8** cells; U56 is the
  narrowest-floor parent in **4 of 8** and the **WIDEST in 2**.

  **(B) THE THREE-PARENT SPREAD SURVIVES — BUT IT IS SMALL, NOT U56.** Mean max/min over the
  matched- and zero-overlap arms is **1.5924** against 567's 1.9813, so the pre-registered
  H_OVERLAP (< 1.25) is FALSIFIED and H_PANEL (>= 1.50) HOLDS as written. The noise null the
  statistic needs: three sd estimates of ONE true floor at dof 23 give max/min **1.2680 median,
  1.6601 at the 95th**, and only **4 of 8** cells' bootstrap intervals (2,000 resamples of the
  draws, of the partitions on DISJOINT) exclude even that median.

  **(C) WHY — THE FINITE-POPULATION LAW.** implied `sigma_p = floor / sqrt((M-k)/(k(M-1)))` reads
  **U56 0.4417, B136 0.4618, SMALL665 0.7046**: U56/B136 = **0.9565**, 4.4% apart. Pooled
  log(floor) on log(scale) has slope **+0.6545** (the iid law predicts +1 — names inside a parent
  are correlated) at **R2 0.7549**; parent dummies add **dR2 +0.1278**, carried by SMALL665
  **+0.3887** against B136 +0.0509. The one genuine panel fact is that sub-$2B names are ~57% more
  dispersed than large caps.

  **(D) CAPITAL — KILL.** 6,912 books at 10 bps, t+1: **4a 11, 4b FULL 340, 4b OOS 362, BOTH 1**;
  **SMALL665 passes 0 of 2,304** on every path; the binding 4b leg is DD (1,958 rows) then CAGR
  (983). Rule 8 (fitted <= 2016-12-31, 2017-2026 read ONCE): **4a OOS 0/15, 4b OOS 4/15**, and the
  floor is ANTI-informative as a selector — **C_FLOORMIN mean OOS Sharpe 0.8987 against its mirror
  C_FLOORMAX 0.9624** (d -0.0637, narrower floor wins 1 of 3 parents), both below do-nothing
  **C_LIVE 0.9747**. U56's C_FLOORMIN book clears 4b FULL and OOS (11.86% / 1.1212 / -17.76%,
  H1/H2 1.207/1.059; OOS 12.65% / 1.1340 / -17.76%) against SPY 15.12% / 0.8843 / -33.72% and live
  RULES v2 8.62% / 1.2010 / -12.05% — but so does C_FLOORMAX, so nothing was chosen, and the book
  underneath is the record's existing MA-RS gate at gross 0.75, prior art idea 774 already declined
  to claim. No candidate, no memo.

  **PUBLISHED, NOT REPAIRED (gates 22 of 24; the two failures ARE the finding).** 567's committed
  floors do not reproduce even on **567's own tape end dates** (G2b max |dev| **4.770e-04**; G2 on
  today's tape **2.147e-03**) although the RATIO does (1.9855 vs 1.9813) — so the construction is
  verbatim and the drift is DATA: cache restatement plus 5-10 extra trading days. The SMALL parent's
  2026-09-11 rebuild (439 -> 665 names) moved its floor **0.094077 -> 0.063317, -32.7%**.

  **RESIDUE, not a rules change (rule 6; RULES.md and PROTOCOL.md untouched):** a per-parent draw
  floor must carry its **k/M** or be quoted in overlap-free units, and a max/min over parents must
  be quoted against its own chi/bootstrap null. Survivorship: U56 / B136 are CURRENT constituents
  and SMALL665 a CURRENT sub-$2B screen, so every absolute level is optimistic; the headline is a
  within-parent dispersion and is first-order immune, the 4b counts are not.

## 2026-09-20 — idea 906 / slug `...ADMISSION-HAIRCUT` (lane B): DOES THE k/n OVERLAP SURVIVE A POINT-IN-TIME-SHAPED ADMISSION HAIRCUT? **ANSWERED / SPLIT — THE U56 OVERLAP SURVIVES, THE B136 ARM IS KILLED, AND THE BINDING DIAL IS BREADTH, NOT SURVIVORSHIP. KEEP-4b CANDIDATE REAFFIRMED, NO RULES CHANGE.**

  **THE DEFECT THIS CLOSES.** Idea 887 found 60 of 576 cells clearing both 4b level legs on the k/n
  (ratio-width) axis and left a standing KEEP-4b candidate (MEMO_887: U56, monthly, r = 0.35,
  gross 0.75/1.00, PASS full AND OOS). Every panel underneath it is a CURRENT-CONSTITUENT list, so
  the whole overlap could be an artefact of holding names that are in the file because they won.

  **THE CONSTRUCTION.** Admission is masked at the WEIGHTS level, never in the price history: an
  unadmitted name cannot be held, but its 200d MA, vol20 and 3/6/12m composite are computed on its
  full series exactly as the live book does — point-in-time membership with no rolling-window
  blindness artefact. Two tuned params: `d` (annual drop rate) in {0.00, 0.05, 0.10, 0.20} x `kind`
  in {RANDOM, WINNERCUT (drop highest full-sample total return — the survivorship windfall),
  LOSERCUT}. One CONTROL axis, both arms always reported: SHRINK (dropped names are gone, breadth
  falls) vs ROTATE (one-year exile then re-admission, so one cohort is out at a time and breadth is
  flat — RANDOM at the same d is then an exactly breadth-matched null for WINNERCUT). 182 panel-cells
  x 8 books (r x gross) = **1,456 book-cells**, 910 chooser-cells, 5 seeds, 10 bps, t+1, all published.
  SPY is the benchmark and is never dropped. GATES: local `bt()` == `engine.backtest` max|d|
  **0.000e+00**; `v2_weights(adm=None)` == `baseline.rules_v2_weights` max|d| **0.000e+00**;
  MEMO_887 reproduces to max |published − reproduced| **0.0037** (tape drift since 2026-09-14).

  **(A) THE U56 ANSWER — SURVIVES.** At matched breadth the candidate (r = 0.35, g = 0.75) is flat
  through d = 0.10 in every cut kind, 5 of 5 seeds clearing 4b FULL **and** OOS: WINNERCUT d = 0.05
  **10.88% / 1.0923 / −12.82%**, d = 0.10 **10.73% / 1.0873 / −12.78%** (OOS Sharpe 1.0946 / 1.0856)
  against uncut 11.65% / 1.1468 / −12.92%, SPY 15.12% / 0.8843 / −33.72% (bars −20.23% and 10.59%)
  and live RULES v2 8.62% / 1.2010 / −12.05%. Exiling the ex-post winners at 10%/yr costs 0.06 of
  Sharpe and 0.9 pp of CAGR and changes no verdict. Seed sd <= 0.0046 of CAGR, <= 0.046 of Sharpe.

  **(B) AND THE DAMAGE THAT DOES APPEAR IS NOT DIRECTIONAL.** Ladder-wide 4b FULL+OOS rate on U56 at
  d = 0.20, matched breadth: RANDOM **0.625**, WINNERCUT **0.375**, LOSERCUT **0.375**. Dropping the
  best and dropping the worst cost exactly the same, so what bites at a high exile rate is the
  PERSISTENT ABSENCE of a fixed subset, not the fact that the absent subset won.

  **(C) THE BINDING DIAL IS BREADTH — AND NO COMMITTED 4b CLAIM IN THIS RECORD QUOTES IT.** Drop-only
  haircuts take the admitted count **55 -> 39.9 -> 27.1 -> 15.3** and the ladder's 4b rate
  **0.750 -> 0.700 -> 0.475 -> 0.100**; the leg that goes is the **DD cap** (pass share 0.875 ->
  0.750 -> 0.575 -> 0.200). Rule 8 (params on 2009–2016 only, 2017–2026 read ONCE), frozen cell's
  OOS 4b pass rate: **0.867 breadth-matched vs 0.333 drop-only**, the three IS-only choosers
  0.689–0.844 vs 0.067–0.178, do-nothing RULES v2 0.111.

  **(D) B136 — KILL.** Breadth-matched WINNERCUT clears **0 of 120** book-cells at d = 0.05 / 0.10 /
  0.20 against RANDOM's 0.100 / 0.175 / 0.175 and LOSERCUT's 0.025 / 0.025 / 0.000 at identical
  admitted counts; no chooser reaches 4b OOS on more than 0.111 of its breadth-matched cells. 887's
  cross-panel reading of the overlap does not survive; the U56 reading does. **4a: 2 of 1,456.**

  **THE CANDIDATE, WITH ONE NEW FRAGILITY.** MEMO_887's U56 cell stands at g = 0.75, now stressed:
  at a **20%/yr** winner exile it falls through the 4b **CAGR floor** (9.73% against 10.59%) while
  g = 1.00 holds (12.99%) — under this stress the margin that dies first is CAGR, not drawdown.

  **WHAT THE TEST CANNOT DO (stated, not repaired).** A haircut can only REMOVE names the cached
  panel contains; it cannot ADD index members deleted before today, whose series are not in `data/`.
  So this bounds the overlap's dependence on the ex-post WINNERS and says nothing about the absence
  of the FAILED names — that direction needs a point-in-time constituent file (LOCAL/Actions, not
  cloud). `universe.json` / `universe_broad.json` are CURRENT constituents, so every absolute level
  here is optimistic and both 4b bars are easier than on a point-in-time panel.

  **RESIDUE, not a rules change (rule 6; RULES.md, scan.py, bot.py and baseline.py untouched):** a
  committed 4b drawdown claim should carry the **admitted-name count** it was measured at, the same
  way idea 775's residue asked a draw floor to carry its k/M.

## 2026-09-20 — idea 894 / slug `census-denominator-ladder-stamp` (lane B): REQUIRE A TREE-STAMP BESIDE EVERY PUBLISHED CENSUS DENOMINATOR. **ANSWERED / THE CLAUSE IS LOAD-BEARING FOR CAPITAL — BUT THE THING THAT HAS TO BE STAMPED IS THE LADDER'S *REACH*, NOT ITS *COUNT*. KILL ON THE UNQUALIFIED LADDER-READ VERDICT. NO NEW KEEP, NO RULES CHANGE.**

  **THE DEFECT THIS CLOSES.** Idea 889 found idea 871's census, byte-for-byte unchanged, reading
  70 / 79 / 85 / 86 at four committed trees, and idea 880 dividing by a 70 that was already 79.
  As prose the fix (print sha + file count) is unfalsifiable hygiene. It becomes a CAPITAL question
  once you notice that every rule-8 verdict in this record is also a quotient with an unprinted
  denominator: the chooser reads a LADDER and publishes the argmax, and the ladder's length is as
  unstamped as a file count. Idea 1799 saw the symptom at ONE ladder length; this run moves the
  denominator and holds everything else fixed.

  **THE CONSTRUCTION.** Book family = the live book's own two dials, `rules_v2_weights(px, band,
  gross)`, band {0.00, 0.01, 0.02, 0.03, 0.05, 0.08, 0.12, 0.20} x gross {0.50, 0.75, 1.00} = a
  24-cell ladder per panel. Two tuned params: `stat` (the IS-only chooser) in {IS_SHARPE, IS_CAGR,
  IS_MINMARG, IS_LEGS} x `order` (the ladder order rule) in {GRID, REVERSE, RAND x 20 seeds}.
  Published-not-tuned: m = 2..24 (nested prefixes — THE AXIS), panel {U56, B136}, cost {0, 10, 25,
  50} bps. CONTROL at every prefix: a uniform random pick from the SAME prefix, same seeds. 192
  book-rows, **20,240 chooser-cells**, 704 streams, weekly, t+1, 10 bps primary. GATES 8/8:
  `v2w == baseline.rules_v2_weights` max|d| **0.000e+00**, local `bt()` == `engine.backtest`
  max|d| **6.9e-18**.

  **(A) THE ANSWER — THE DENOMINATOR MOVES THE VERDICT.** With tape, panel, cost, cadence and
  chooser all fixed, **421 of 704 streams (59.8%)** do not hold a constant 4b-OOS verdict across
  m; median 1 verdict flip and 2 pick flips per stream (max 6 and 19); OOS Sharpe spread within a
  stream median **0.0430**, p90 0.1227, max 0.1761. V1's pre-stated bar was 0.20. By order rule:
  GRID **0.875** unstable, RAND 0.614, REVERSE **0.000**.

  **(B) AND IT IS A REACH FACT, NOT A COUNT FACT.** 4b-OOS pass rate is **0.000** when the prefix
  contains no passing cell (n = 4,224) and **0.880** when it contains at least one (n = 11,968);
  corr(verdict, prefix passing share) **+0.5863**. The first passing rung sits at ladder position
  **17** under GRID, **3** (median) under RAND and **1** under REVERSE — which is exactly why
  REVERSE never flips. So a bare (sha, file-count) stamp would have caught NONE of this: the
  number that decides the verdict is where the passing block starts, not how many rungs were shown.

  **(C) THE PRINTED DENOMINATOR OVERSTATES THE REAL ONE BY 8x.** On U56 at 10 bps all **8** gross
  = 1.00 cells clear 4b FULL *and* OOS and **0 of 16** cells at gross 0.75 / 0.50 do — at Sharpe
  that is identical across gross inside a band (1.167 / 1.167 / 1.167 at band 0.00, 1.113 across
  band 0.20). Effective ladder size is **3** (the gross rungs), not the 24 that would be printed.
  Binding leg is the 4b **CAGR floor**: sole cause of **146 of 150** FULL and **149 of 151** OOS
  failures across the grid; the DD cap binds 4 times and the H1 Sharpe leg never.

  **(D) THE CHOOSERS ARE NOT THE PROBLEM, AND 1799's WALK IS NOT A DENOMINATOR ARTEFACT.** Paired
  against a uniform pick from the IDENTICAL prefix (matched on panel x cost x order x seed x m),
  every statistic beats its control: IS_CAGR **+0.536** (2,175 W / 6 L, z +46.4), IS_MINMARG +0.525
  (z +45.9), IS_LEGS +0.433 (z +39.5), IS_SHARPE +0.340 (1,572 W / 197 L, z +32.7). The unpaired
  "inside +/-2 sd of the control" reading (0.65-0.78 of m) is a 20-seed underpowered artefact and
  is retired here — this run's own V3 is corrected by its own V3b. Top-2-rung pick share tracks
  chance (mean lift **+0.0282**) and at the full ladder sits BELOW it (0.045 vs 0.083).

  **(E) RULE 8, 2017-2026 READ ONCE.** The IS-only meta-choice ("highest IS-window Sharpe of that
  stream's full-ladder pick", 2009-2016 only) lands on `band 0.08 / gross 1.00` on BOTH panels.
  U56 OOS **12.00% / 1.1627 / -19.05%** (FULL 11.37% / 1.1445 / -19.05%, halves 1.2387 / 1.0677),
  clearing 4b on halves AND OOS and surviving 0/10/25/50 bps (Sharpe 1.178 -> 1.102). B136 OOS
  10.98% / 1.0923 / -19.50%, clearing at 0/10/25 and dying at 50 bps on the CAGR floor. **4a fails
  0 of 2 panels and 4 of 192 grid rows.** Comparands: live RULES v2 U56 FULL 8.62% / 1.2011 /
  -12.05% (OOS 9.46% / 1.2769), SPY FULL 15.12% / 0.8844 / -33.72% (OOS 15.26% / 0.8738).

  **NO NEW KEEP IS FILED, FOR TWO STATED REASONS.** (1) The cell REPRODUCES a result the record
  already carries ("band 0.08 is the IS pick at EVERY gross and beats SPY's OOS Sharpe at every
  gross") — this is a cross-check, not a discovery. (2) By this run's own finding, the SAME legal
  chooser publishes 4b-OOS PASS at only **3 of 23** denominators, so the pass is a full-ladder
  statement and nothing weaker. Filing it as a candidate would be the exact error idea 894 names.

  **(F) THE LITERAL CENSUS LEG.** `research/backtests/*.py` reads **1328 .. 1339** across the last
  12 commits touching that directory (+0.8%), one file per commit — the record's most-used
  denominator drifts monotonically and by construction, so any census quoting it without a stamp is
  stale the moment the next lane pushes.

  **WHAT THIS TEST CANNOT DO (stated, not repaired).** It moves the denominator of ONE book family
  (the live book's own two dials) on CURRENT-CONSTITUENT panels, so every absolute 4b level here is
  optimistic and the 24-cell ladder is not a random sample of the ladders this record publishes on.
  It bounds the SIZE of the denominator effect on this family; it does not certify the effect's
  magnitude on the voltgt / drift families.

  **RESIDUE, not a rules change (rule 6; RULES.md, PROTOCOL.md, scan.py, bot.py and baseline.py
  untouched):** idea 894's clause should be adopted at the Sunday review in the form this run
  measured, not the form it was filed in — a published ladder-read verdict carries the ladder's
  **REACH** (the position of its first passing rung, and the count of passing rungs) alongside its
  length, because the length alone is the one number that demonstrably does not decide the verdict.

## 2026-09-22 — idea 914 / slug `b136-trend-agg-dd-margin-vs-offset-spread` (lane B): PRICE THE 0.70 pp DD MARGIN OF THE B136 TREND/AGG KEEP-CANDIDATE AGAINST ITS OWN OFFSET SPREAD. **ANSWERED = NO. KILL OF IDEA 910's STANDING 4b KEEP-CANDIDATE, OF ITS ENSEMBLE REPAIR, AND OF THE IS-ONLY OFFSET CHOOSER. NO NEW KEEP, NO RULES CHANGE.**

  **THE DEFECT THIS CLOSES.** Idea 910 filed a B136 4b candidate (band 0.03 / threshold 0.20 /
  gross 0.75, weekly, t+1, 10 bps) that clears 4b on FULL, IS and OOS and is reachable by two
  independent IS-only choosers. Its DD leg is held by **0.70 pp** (−19.53% against 0.60 × SPY's
  −33.72% = −20.23%), and the memo's own line 8 flagged that idea 806's standing criterion — *a 4b
  margin smaller than the book's own rebalance-offset spread is a date, not a book* — had never
  been evaluated for it. This run evaluates it.

  **THE CONSTRUCTION.** Nothing re-tuned: the committed book, the committed panel. Two tuned
  parameters, both named by the idea, all points published: `offset d ∈ {0..4}` (rebalance d
  sessions before the week's last, d=0 ≡ `engine.rebalance_mask(·,'W')`, gate G2 = 0 differing
  rows) × `cost ∈ {0,10,25,50}` bps. Published-not-tuned: panel {B136, U56}, construction {AGG,
  parameter-free 5-offset ENSEMBLE}, windows {FULL, IS 2009–2016, OOS 2017–2026}. **144 grid
  rows**, all committed. GATES 4 of 5: local runner ≡ `engine.backtest` max|d| **0.000e+00**;
  memo reproduced within tape drift (12.62% / 1.121 / −19.53% vs 12.66% / 1.124 / −19.53%).

  **(A) THE ANSWER — THE MARGIN IS 6.0x SMALLER THAN ITS OWN SCHEDULING NOISE.** With tape, panel,
  names, cost and cadence all fixed and only the WEEKDAY moving, FULL MaxDD runs **−19.53% ..
  −23.71%**: an offset spread of **4.18 pp** against a **0.70 pp** margin. The same on OOS (4.18 vs
  0.70). The clip-free offset subset {0,1,2} gives the identical 4.18 pp, so the verdict does not
  rest on the two offsets whose masks clip holiday weeks (G4b, published as a failure rather than
  widened). IS is the **one** window where the margin survives its spread (0.62 vs 0.40 pp) — the
  defect is invisible in sample by construction.

  **(B) AND IT IS LITERALLY A DATE.** All five offsets draw their full-sample maximum from the
  **same 2020-02-19 peak**. Only the published weekday de-grosses in time to end its decline on
  **2020-03-12** (16 sessions); d=1, d=2 and d=4 are carried into the April leg and trough on
  **2020-04-21** (43 sessions), d=3 on 2020-03-16. The 0.70 pp is the width of one March-2020
  scheduling accident and nothing else.

  **(C) THE PASS SURVIVES AT NO COST RUNG, AND THE FAILURE IS ENTIRELY OUT OF SAMPLE.** All four 4b
  legs hold at **1 of 5** offsets on FULL and **1 of 5** on OOS, and that count is **1/1/1/1** at
  0/10/25/50 bps on both windows — while in sample it is **5/5/5/5** at every rung. 4a passes **0
  of 60** B136/AGG grid points, confirming idea 910's own line 6.

  **(D) RULE 8, 2017–2026 READ ONCE — THE IS-ONLY CHOOSER LANDS ON THE WORST OOS OFFSET.** IS
  Sharpe is **monotone increasing in the offset** (1.2015 / 1.2033 / 1.2157 / 1.2276 / **1.2521**
  for d=0..4), so any IS-Sharpe chooser picks **d=4** — the offset with the deepest OOS drawdown —
  on both panels and at all four cost rungs. B136 OOS **10.82% / 0.953 / −23.03%** (DD margin
  −2.80 pp) against RULES v2 OOS Sharpe **1.102** and SPY OOS **15.33% / 0.874 / −33.72%**; U56
  pick d=4 OOS 11.87% / 1.037 / −22.53%. **0 of 8 walk-forward cells clear 4a or 4b.** So the
  candidate's IS-reachability, which was idea 910's whole contribution, is OOS-anticorrelated on
  the one dial this run moves.

  **(E) THE REPAIR FAILS TOO.** The parameter-free 5-offset equal-weight ENSEMBLE — the standard
  de-dating device, no free parameter — does not restore the pass: B136 FULL 12.29% / 1.096 /
  **−21.02%** (margin −0.79 pp) and OOS 11.05% / 0.994 / −21.02%, 4b FAIL at all four rungs on FULL
  and OOS while passing IS at all four. U56 ENS: FULL 12.09% / 1.095 / −22.47%, 4b FAIL throughout.

  **(F) THE SPREAD IS A B136 FACT.** The same construction on U56 has a 0.84 pp offset spread and a
  −2.30 pp margin: 4b FAIL at **0 of 5** offsets on FULL and OOS. It never had the pass to lose,
  which is why the candidate was filed on B136 and why the B136 spread is the number that matters.

  **WHAT THIS TEST CANNOT DO (stated, not repaired).** B136 and U56 are current-constituent lists,
  so every absolute level here is survivorship-optimistic; the contrast is within-tape (same names,
  same dates, only the weekday moves), which is the comparison the idea asks for and does not
  repair the level. The offset family is the 5 weekly ones the idea names — monthly and phase
  families are not priced here. The run bounds the size of the scheduling channel on THIS book; it
  does not certify that every other committed 4b DD margin in the record is as fragile.

  **RESIDUE, not a rules change (rule 6; RULES.md, PROTOCOL.md, scan.py, bot.py and baseline.py
  untouched).** (1) Idea 910's B136 TREND/AGG candidate should be struck from the standing
  candidate list at the Sunday review: its sole distinguishing leg is 6.0x smaller than its own
  scheduling noise, its repair fails, and its IS-only chooser is OOS-anticorrelated. (2) A rule-4b
  clause this run earns in the exact form it was measured: *a 4b DD or CAGR margin must exceed the
  book's own rebalance-offset spread over the offsets of its cadence, and that spread must be
  published beside the margin* — evaluated on the **OOS** window, because this run shows a margin
  that survives the test in sample (0.62 vs 0.40 pp) and dies out of sample (0.70 vs 4.18 pp).

## 2026-09-22 — idea 935 / slug `ew-premium-regime-object-or-constant` (lane B): IS THE RSP-MINUS-SPY EQUAL-WEIGHT PREMIUM A REGIME OBJECT OR A CONSTANT? **ANSWERED — A CONSTANT, AND THE CONSTANT IS ZERO. KILL OF THE REGIME-OBJECT READING, OF ALL THREE EX-ANTE CONDITIONERS, AND OF THE RSP/SPY SWITCH AS A BOOK. NO NEW KEEP, NO RULES CHANGE.**

  **THE DEFECT THIS CLOSES.** Idea 924 measured the only SURVIVORSHIP-FREE leg of U56's +0.2006
  of Sharpe — RSP vs SPY, two traded ETFs, no name selection — at **+0.0750 (2009–2013),
  −0.0863 (FULL), −0.1797 (OOS)**. It changes sign on the window the record quotes it in, and
  every committed citation quotes a single number. Two readings fit that: the premium is a
  CONSTANT near zero, or it is a REGIME OBJECT whose sign an ex-ante observable can call — in
  which case a conditioning book is worth capital and the record's constant is a mis-statement.

  **THE CONSTRUCTION.** Two tuned parameters, every grid point published: `v ∈ {BREADTH, DISP,
  RATE} × q ∈ {0.00, 0.20, 0.40, 0.50, 0.60, 0.80, 1.01}`, where **q=0.00 is always-RSP and
  q=1.01 is always-SPY** — the two CONSTANT controls, kept inside the grid so conditioning is
  scored against "do not condition at all". Published-not-tuned: panel {U56, B136} × gross
  {1.00, 0.75} × cost {0,10,25,50} bps (headline 10) × windows {FULL, IS 2009-12-30..2016-12-31,
  OOS 2017-01-01..2026-09-18} = **68 capital cells**. BREADTH = share of the panel above its own
  200d MA; DISP = cross-sectional stdev of trailing 63d returns; RATE = 63d change in IEF. RSP
  and SPY are excluded from the cross-section so the signal cannot read its own legs, and each
  variable is an **expanding percentile rank** (min 504 sessions) — causal by construction, no
  full-sample quantile anywhere. **Direction fixed a priori** (rank ≥ q buys RSP) and declared
  before any number was read, so a premium running the other way is a KILL, not a re-fit.
  Weekly, t+1 (engine), 10 bps, long-only, no leverage. **GATE G1**: the two-column runner ≡
  `engine.backtest` on the full panel, max|d| **0.000e+00** on both panels.

  **(A) THE PREMIUM IS NOT A REGIME OBJECT — 0 OF 18 TERCILE CONTRASTS REACH |t| = 2.** Across 3
  variables × 3 windows × 2 panels the largest hi-minus-lo t is **1.398**. The tercile LEVELS are
  no better: over all 54 readings **max |t| = 1.969** — not one tercile of any variable in any
  window carries a premium distinguishable from zero. The one contrast that looks like something
  in sample reverses out of it (BREADTH hi−lo **+4.88 → −1.75 pp/yr** on U56, **+6.71 → +2.67**
  on B136), which is idea 924's own instability reproduced one level down, in the conditioning.

  **(B) 0 OF 68 CAPITAL CELLS CLEAR EITHER KEEP PATH, ON FULL OR OOS.** 4a **0 of 68**; 4b **0 of
  68** on FULL and **0 of 68** on OOS; **0 of 60** conditioned cells beat SPY's OOS Sharpe
  (0.8751). Best conditioned cell anywhere: B136/BREADTH/q=0.80/gross 1.00, OOS 13.45% / 0.785 /
  −34.15%. The 4b DD leg fails structurally at every always-invested cell (cap −20.23%,
  shallowest cell −26.20%) — idea 1699's "an always-invested ladder passes at 0 of 12 rungs"
  reproduced on a family it had not been tested on.

  **(C) RULE 8, 2017–2026 READ ONCE — THE IS CHOOSER REFUSES TO CONDITION AT ALL.** At **4 of 4**
  (panel × gross) the IS-Sharpe chooser picks the CONSTANT control **always-SPY** (IS 0.845 /
  0.842) over every conditioning cell. Forced to condition (CONSTANT cells removed) it picks
  BREADTH q=0.20 on both panels: U56 OOS **11.14% / 0.663 / −36.25%**, B136 OOS **10.80% / 0.651
  / −36.25%**, against RULES v2 OOS 9.46% / 1.277 / −12.05% (U56) and 7.85% / 1.102 / −12.24%
  (B136) and SPY OOS 15.29% / 0.8751 / −33.72%. 4a FAIL and 4b FAIL at both gross rungs; OOS
  Sharpe is monotone in cost (0.691 / 0.663 / 0.621 / 0.550 at 0/10/25/50 bps), so no rung
  rescues it.

  **(D) AND THE REGIME IS BEATEN BY A COIN FLIP AT ITS OWN SWITCHING RATE.** 200 circular
  block-21 draws preserving the pick's on-fraction exactly (0.911 U56, 0.916 B136): the REAL
  breadth regime lands at OOS-Sharpe percentile **0.320** (U56) and **0.235** (B136) against null
  medians 0.678 / 0.679. Conditioning on real breadth is worse than switching at random at the
  same rate — the third independent way this run says the same thing.

  **WHAT THIS TEST CANNOT DO (stated, not repaired).** Three observables, one direction, one
  threshold family; a different variable could still carry the premium, and this run only bounds
  three standard ones at |t| = 2. Both panels are current-constituent lists, so the
  breadth/dispersion SIGNAL is survivorship-bearing and every absolute level is optimistic — but
  the RSP-vs-SPY CONTRAST is survivorship-free by construction, which is exactly why idea 924
  singled it out and why the (A) reading does not depend on the panel.

  **RESIDUE, not a rules change (rule 6; RULES.md, PROTOCOL.md, scan.py, bot.py and baseline.py
  untouched).** (1) The record's committed quotations of the equal-weight premium as a single
  number are **acquitted**, but they should carry their interval: on this tape **+0.0750** and
  **−0.1797** are the same measurement, not a sign change, and no committed citation says so.
  (2) Idea 924's mega-cap-sleeve finding gets no regime repair from this direction. (3) The
  always-invested 4b DD failure is now confirmed on a second, independent family; a future run
  proposing any fully-invested single-instrument switch should expect the DD leg to bind first.

## 2026-09-22 — idea 2119 / slug `4b-margin-vs-own-offset-spread-band-gross-ladder` (lane B): HOW MANY 4b PASSES ON A BAND × GROSS LADDER SURVIVE THEIR OWN REBALANCE-OFFSET SPREAD? **ANSWERED / SPLIT — IDEA 914's WEEKDAY FRAGILITY DOES NOT GENERALISE ON THE DD LEG (12 OF 16 SURVIVE) AND DOES GENERALISE ON THE VERDICT (7 OF 16 SURVIVE). THE ONE CELL RULE 8 CAN REACH IS, ON BOTH PANELS, A WEEKDAY-CONTINGENT PASS. KILL FOR CAPITAL; NO NEW KEEP, NO RULES CHANGE.**

  **THE DEFECT THIS CLOSES.** Idea 914 killed idea 910's B136 TREND/AGG KEEP-4b candidate
  because its 0.70 pp DD margin is smaller than the same book's spread across the five weekly
  rebalance offsets, and stated in its own residue that it "does not certify that every other
  committed 4b DD margin in the record is as fragile." That certification is what this run
  supplies, on a population rather than an anecdote.

  **THE CONSTRUCTION.** Two tuned parameters, every grid point published: `band b ∈ {0.00,
  0.02, 0.03, 0.05, 0.08} × gross g ∈ {0.50, 0.60, 0.75, 0.85, 1.00}` on the LIVE book's own
  form (`baseline.band_state` + equal weight + de-gross to cash), 25 cells per panel. The
  centre cell (0.03, 0.75) IS `baseline.rules_v2_weights` — gate G3, max|d| **0.000e+00**, so
  the ladder literally contains the live book. Published-not-tuned: offset d ∈ {0,1,2,3,4}
  (a NOISE MEASUREMENT, never selected on — the reported book is always d=0), panel {U56,
  B136}, cost {0,10,25,50} bps (headline 10), windows {FULL, IS ..2016-12-31, OOS 2017-01-01..}
  = **3,000 published rows**. Weekly, t+1, long-only, no leverage. Gates 4 of 5: G1 local
  runner ≡ `engine.backtest` **0.000e+00** over 4,706 rows; G2 `offset_mask(idx,0)` ≡
  `engine.rebalance_mask` 0 differing rows; G4a every offset trades 52.3×/yr. **G4b FAILS
  STRUCTURALLY** — 2 weeks cannot carry d=3 and 175 cannot carry d=4 — so every headline is
  re-read clip-free on {0,1,2} (B1c) instead of the bar being widened; no conclusion moves.

  **(A) THE DD LEG IS ACQUITTED, THE VERDICT IS NOT.** Of the **16** cells that pass 4b at the
  published offset (FULL+OOS, both panels, 10 bps), **12 have a DD margin bigger than their own
  5-offset spread**. But only **6 of 16** clear the spread on EVERY leg and only **7 of 16** are
  still a 4b PASS at 5 of 5 offsets. Per leg: H1 **16/16**, H2 **16/16**, DD **12/16**, CAGR
  **9/16** — the Sharpe legs never bind (idea 1695 reproduced on a new family) and the carrier
  of the fragility is CAGR.

  **(B) EVERY PASS SITS AT GROSS = 1.00, AND THE BAND AXIS TRADES ONE BINDING LEG FOR THE
  OTHER.** No de-grossed cell (g ≤ 0.85) clears 4b at any band on either panel: the CAGR floor
  kills them and the DD leg never does. Small bands (0.00–0.05) buy a large DD margin (+2.91 to
  +4.58 pp) and a razor-thin CAGR margin (+0.02 to +0.94 pp); the widest band (0.08) reverses it
  (DD +0.73 to +1.18 pp, CAGR +0.30 to +1.30 pp). The cost ladder is monotone and rescues
  nothing (U56 FULL passes 5/5/4/1, B136 OOS 4/1/1/0 at 0/10/25/50 bps) while the DD-survival
  share is stable, so none of this is a cost story.

  **(C) RULE 8, 2017–2026 READ ONCE — THE PICK PASSES 4b AND THE PASS IS A WEEKDAY.** IS-Sharpe
  argmax lands on `band 0.08 / gross 1.00` on BOTH panels. U56 OOS **12.00% / 1.1625 / −19.05%**
  (H1 1.267, H2 1.048), B136 OOS **10.98% / 1.0921 / −19.50%**, against RULES v2 OOS 9.46% /
  1.2767 / −12.05% (U56) and 7.85% / 1.1017 / −12.24% (B136) and SPY OOS 15.29% / 0.8751 /
  −33.72%. **4b PASS on FULL, IS and OOS on both panels; 4a FAIL on both.** And the binding
  margin is inside its own scheduling noise: DD **+1.180 pp vs a 2.136 pp spread** (U56) and
  **+0.730 vs 2.078** (B136). Rebalance one trading day earlier and MaxDD goes **−19.05% →
  −20.32%** (U56) and **−19.50% → −20.65%** (B136) against the −20.23% cap: **4b FAIL at 1 of 5
  weekdays, on both panels, on FULL and OOS alike**, at every cost rung. That is exactly the
  condition under which 914 killed 910's candidate this morning, so it is killed here too.

  **(D) THE CHOOSER CANNOT SEE THE DIAL THAT DECIDES THE VERDICT.** IS Sharpe moves **0.0013**
  (U56) / **0.0026** (B136) across the WHOLE gross ladder at a fixed band, against 0.0684 /
  0.0874 across the grid. Gross is invisible to the IS objective — yet at band 0.08 only
  gross = 1.00 clears 4b, the four lower rungs all failing the CAGR floor while their DD margins
  run +3.9 / +5.8 / +8.6 / +10.5 pp. Rule 8 resolves BAND, coin-flips GROSS, and lands on the
  single cell whose DD margin is smaller than its own weekday noise. Idea 1713/1715's "the IS
  objective cannot see the dial it is picking" on a new family.

  **(E) TWO CELLS SURVIVE EVERYTHING AND NEITHER CAN BE LICENSED.** `U56 / band 0.02 / gross
  1.00` (OOS 12.53% / 1.2784 / −15.65%) and `U56 / band 0.03 / gross 1.00` (OOS 12.67% / 1.2760
  / −15.91%) are the only 2 of 50 cells that pass 4b at d=0, clear every leg's own spread, and
  stay a PASS at 5 of 5 offsets on FULL *and* OOS. Both **FAIL 4b in the IS window** and rank
  11th and 6th of 25 on IS Sharpe, so selecting either requires having read 2017–2026. PARK,
  reported not proposed.

  **(F) THE LIVE BOOK, RE-PRICED ON ITS OWN GRID.** band 0.03 / gross 0.75 fails 4b on the
  **CAGR floor alone** on both panels in every window (margins −1.98 / −1.25 pp on U56
  FULL/OOS, −2.63 / −2.83 pp on B136) while its DD margin is **+8.18 / +7.99 pp against a
  1.80 / 1.70 pp offset spread** — 4.5× outside the scheduling noise. Idea 1454's reading is
  confirmed on a fresh grid, and the unspent drawdown budget is shown to be real rather than a
  weekday artefact. 4a is 0 of 25 on U56 in every window, 2 of 25 on B136 (IS and OOS).

  **WHAT THIS RUN CANNOT DO (stated, not repaired).** One book FORM, one cadence (weekly), one
  offset family (the 5 weekday phases of a weekly rebalance); monthly and quarterly books carry
  their own spreads and are not priced here. The 16-pass population is this ladder's, not a
  harvest of the record's committed passes, so (A) bounds THIS family and re-scores no
  previously published verdict. **SURVIVORSHIP (rule 9):** U56 and B136 are current-constituent
  lists, so every absolute level is optimistic; the offset contrast is within-tape — same names,
  same dates, only the weekday moves — and does not repair the level.

  **RESIDUE, not a rules change (rule 6; RULES.md, PROTOCOL.md, scan.py, bot.py and baseline.py
  untouched).** (1) A PARK memo is filed for the rule-8 pick with exact RULES wording
  (`…_B.memo.md`); it should NOT be adopted. (2) The clause idea 914 earned is strengthened in
  the form measured here — *a 4b DD or CAGR margin must be published beside the book's own
  rebalance-offset spread on the same window, and a margin inside that spread is not a pass* —
  and on this ladder it changes **10 of 16** verdicts. (3) The complementary reading is worth
  a line of its own: the clause is NOT a blanket DD-margin killer, since 12 of 16 DD margins
  clear their own spread comfortably; a Sunday review adopting it should expect it to bite the
  CAGR leg first.

## 2026-09-22 — idea 2221 / slug `spend-the-idle-NAV-on-a-beta-sleeve-instead-of-cash` (lane B): CAN THE LIVE BOOK'S UNSPENT DRAWDOWN BUDGET BE SPENT ON A BETA SLEEVE RATHER THAN ON MORE OF THE SAME BOOK? **ANSWERED = YES ON THE MECHANISM, NO ON THE RULE. KILL OF THE T-BILL SWEEP AS A RULES CHANGE (IT FAILS THE COST LADDER v2'S OWN ACCEPTANCE REQUIRES) AND KILL OF THE HABITUAL IS-SHARPE CHOOSER ON THIS DIAL (IT IS ANTI-CORRELATED WITH THE DECIDING LEG, NOT MERELY BLIND TO IT). ONE KEEP-4b CANDIDATE, RECORDED NOT RECOMMENDED. NO RULES CHANGE.**

  **THE DEFECT THIS ATTACKS.** Idea 2119 (F) left the live band book failing 4b on the CAGR
  floor ALONE in every window (-1.98 pp U56 FULL, -2.83 pp B136 OOS) while its drawdown margin
  is +8.18 / +7.99 pp, 4.5x outside its own weekday noise, and (B) showed no de-grossed cell
  clears 4b anywhere on the band x gross grid for exactly that reason. Every device the record
  has priced spends that unspent budget by buying MORE OF THE SAME BOOK (gross, leverage 2085,
  re-spread 2081, concentration, VOLTGT), all of which slide along one Sharpe ray. This run
  tests the one direction nothing had priced: `engine.backtest` pays **0%** on the uninvested
  residual, and on the live book that residual is **46.7% of NAV on average** (min 26.3%, max
  93.3%) while its 4b comparand SPY is fully invested.

  **THE CONSTRUCTION.** The idle NAV is held in a BENCH sleeve `phi*SPY + (1-phi)*SHY`, so the
  book is always exactly 100% invested, long-only, never levered. Two tuned parameters, all 25
  grid points published: `phi in {0.00,0.25,0.50,0.75,1.00} x band c in {0.00,0.02,0.03,0.05,0.08}`.
  Gross is FIXED at the live 0.75 and is not a third dial. Control arm NOSLEEVE (the live 0%-cash
  form) at each band. Published-not-tuned: panel {U56,B136} x offset d in {0..4} (a NOISE
  measurement; the reported book is always d=0) x cost {0,10,25,50} bps (headline 10) x window
  {FULL, IS ..2016-12-31, OOS 2017-01-01..} = **3,618 published rows**. Weekly, t+1, 10 bps.
  GATES 6 of 6: local runner == `engine.backtest` **6.9e-18**; exact cost reconstruction from the
  turnover series **6.9e-18**; `offset_mask(idx,0)` == `engine.rebalance_mask` **0 differing rows**;
  NOSLEEVE at c=0.03 == `baseline.rules_v2_weights(px,0.03,0.75)` at **0.000e+00**, so the ladder
  literally contains the live book. **175 weeks cannot carry d=4** (2119's G4b reproduced
  independently), so every margin is also re-read clip-free on d in {0,1,2}.

  **(A) THE BUDGET IS SPENDABLE, AND phi = 0.25 IS THE ONLY RUNG THAT CLEARS THE CAGR FLOOR
  BEFORE IT BREAKS THE DD CAP.** At the live band c=0.03 on U56 FULL, CAGR walks **8.62% ->
  9.12% -> 11.10% -> 13.05% -> 14.94% -> 16.79%** (NOSLEEVE / phi 0.00 / 0.25 / 0.50 / 0.75 /
  1.00) and MaxDD walks **-12.05% -> -11.48% -> -15.53% -> -20.66% -> -25.57% -> -30.28%**
  against a 10.60% floor and a -20.23% cap. The NOSLEEVE control reproduces 2119 exactly: **0 of
  5 bands pass 4b on either panel in any window, on the CAGR floor alone.** With the sleeve the
  binding leg FLIPS — among 4b fails at d=0/10 bps the DD leg binds **15 of 26** per panel-window
  against CAGR 10-14, and the Sharpe legs bind **0 of 26** everywhere.

  **(B) KILL OF THE T-BILL SWEEP AS A RULES CHANGE.** phi=0.00 (idle NAV in SHY, no beta added)
  is a pure accounting-honesty fix and is worth **+0.50 pp CAGR / +0.067 Sharpe / +0.57 pp of
  MaxDD** on U56 and +0.52 / +0.070 / +0.59 on B136 — i.e. a quarter of the CAGR shortfall the
  record attributes to the book is an artefact of paying 0% on half of NAV. It is the ONLY 4a
  passer in the run (3 of 30 cells per panel, every one phi=0; the live band c=0.03 clears 4a on
  BOTH panels in ALL THREE windows at 10 bps / d=0). It is still **not adoptable**: the sleeve
  lifts turnover **1.92x -> 3.03x/yr**, and 4a is **0 of 5 offsets at 25 bps and 0 of 5 at 50 bps
  on both panels**, against RULES v2's own acceptance record, which holds at 5/10/25/50 bps. At
  10 bps it already fails 2 of 5 offsets on U56 FULL. SHY's own numbers, stated: CAGR 1.31%
  (IS 0.81%, OOS 1.72%), MaxDD -5.71%, **-3.90% in 2022** — the sweep is a real allocation with
  real duration risk, not free money.

  **(C) RULE 8, 2017-2026 READ ONCE — THE HABITUAL CHOOSER IS ANTI-CORRELATED WITH THE DECIDING
  LEG.** Mean IS Sharpe over the five bands FALLS monotonically **1.134 / 1.137 / 1.097 / 1.054 /
  1.019** as phi goes 0 -> 1 on U56 (1.136 -> 1.006 on B136) while the deciding leg, CAGR, RISES
  **7.76% -> 15.99%** (8.40% -> 16.43%). Argmax IS Sharpe therefore picks **phi=0.00 / c=0.08 on
  BOTH panels** — U56 OOS 9.83% / 1.2619 / -13.96%, B136 OOS 9.03% / 1.1901 / -14.33%, **4b FAIL
  on the CAGR floor alone at 5 of 5 offsets and 4 of 4 cost rungs on both panels.** This is
  2119(D) sharpened: on this dial the record's habitual objective does not merely fail to see the
  dial that decides 4b, it walks AWAY from the passing region.

  **(D) ONE KEEP-4b CANDIDATE, REACHED BY A LEGAL IS-ONLY CHOOSER ON 1 OF 2 PANELS.** C2 (argmax
  IS Sharpe among cells that pass 4b IN SAMPLE) picks **B136 / phi=0.25 / c=0.08**: FULL 11.06% /
  1.1520 / -17.34%, IS 11.11% / 1.1668 / -10.48%, **OOS 11.01% / 1.1399 / -17.34%** against SPY
  OOS 15.29% / 0.8751 / -33.72% and RULES v2 OOS 7.85% / 1.1017 / -12.24% — 4b PASS in FULL, IS
  and OOS, at **5 of 5 offsets** and at 0/10/25 bps (FAIL at 50). The SAME chooser on U56 picks
  phi=0.50 / c=0.08 and **FAILS OOS on the DD cap** (-22.06% vs -20.23%) at 5 of 5 offsets, so
  across panels the chooser is a coin flip. On U56 the cells that DO pass 4b in FULL+OOS
  (phi=0.25 at c=0.02/0.03/0.05/0.08, 5 of 5 offsets, DD margin +4.70 pp against a 1.56 pp
  spread — 3.0x outside its own scheduling noise) all **fail 4b IS on the CAGR leg alone**
  (9.98% vs the 10.47% IS floor), so no honest chooser reaches them. **4a is 0 of 30 for every
  sleeved cell on both panels.** PARK, memo filed with exact RULES wording, NOT recommended.

  **WHAT THIS RUN CANNOT DO (stated, not repaired).** One sleeve composition (SPY/SHY), one
  cadence (weekly), one gross (the live 0.75), one offset family. The sleeve's beta leg is SPY,
  which is also a gated universe name, so at phi=1 with every name out of band the book is 100%
  SPY; the sleeve ADDS to any core SPY holding and this is by construction, not a bug. The SHY
  leg's contribution is regime-bound: 0.81% IS against 1.72% OOS, so the accounting gain is
  larger in the OOS window than in the IS one and would be larger still at today's front-end
  yields — a forward-looking version of this book is NOT the same object this backtest prices.
  **SURVIVORSHIP (rule 9):** U56 and B136 are current-constituent lists, so every absolute level
  is optimistic; the NOSLEEVE-vs-sleeve contrast is within-tape and does not repair the level.

  **RESIDUE, not a rules change (rule 6; RULES.md, PROTOCOL.md, scan.py, bot.py and baseline.py
  untouched).** (1) A PARK memo is filed for the B136 candidate with exact RULES wording; it
  should NOT be adopted. (2) A publishing note is earned and stated, not enacted: **every
  committed CAGR-floor margin in the record is computed against a book that earns 0% on its idle
  NAV while its comparand SPY is fully invested, and on the live book that idle NAV is 46.7% of
  capital** — 0.50 pp of the live book's 1.98 pp shortfall is an accounting convention. A Sunday
  review adopting that note should expect it to move CAGR-floor margins only, never Sharpe or DD
  rankings, and should expect the 25/50 bps rungs to take the gain straight back in turnover.

### 2026-09-22 — research run, lane B, idea 948 (gross-dial Sharpe neutrality band) — ANSWERED = PARTIAL, no rules change

  Script `research/backtests/2026-09-22_gross-sharpe-neutrality-band_B.py` (+ .grid.csv / .pairs.csv
  / .gates.csv / .walkforward.csv / .console.txt).  Gross ladder **0.25 / 0.50 / 0.75 / 1.00 / 1.25
  / 1.50** on the record's own committed books, weekly and monthly, t+1, at 0/10/25/50 bps, with a
  RAW arm (the engine's free 0% borrow, the record's convention) and a FIN arm (idea 997's 200
  bps/yr on the levered fraction).  Two tuned dials and no more: GROSS LADDER and CLAIM (book) SET;
  panel, cadence, cost and arm are reported, never selected on.  **1,056 published cells, 2,640
  pairwise gross moves, 7 of 7 gates exact.**

  **GATES.**  G1 cost reconstruction from the turnover series == `engine.backtest` at **0.000e+00**
  on 3 of 3 panels, so one simulation serves all four rungs exactly.  G2 the dial is a pure scalar
  on target weights (**8.7e-19 .. 3.5e-18**).  G3a the live RULES v2 book's OOS leg reproduces
  CHANGELOG's 7.85% / 1.1017 / -12.24% to **2.7e-05**; G3b the record's only 4a+4b book monthly
  reproduces 12.06% / 1.3171 / -10.35% (halves 1.3256/1.3109, OOS 12.71% / 1.3591 / -10.35%) to
  **3.6e-05**; G3c the same book weekly reproduces the Sunday review's idea-142 re-run to
  **3.8e-04**.  G6 **`RULESV2` IS `EWall` under band3-dg** — max|dSharpe| **0.000e+00** over 288
  matched cells, so the four-label claim set holds **three distinct books**.  G7 the live book's
  own annual turnover reads **1.7736x** against the Sunday review's committed 1.77x.

  **(A) THE ANSWER IS PARTIAL: idea 945's +/-0.005 IS NOT A RESOLUTION LIMIT, IT IS A CADENCE-AND-
  FINANCING ARTEFACT OF ITS OWN SETUP.**  Over all 2,640 moves **40.9%** exceed the band (median
  |dSharpe| 0.00386, max 0.05594).  But the exceedances are structured: **RAW / WEEKLY — the live
  book's own cadence — is 11.2% over the band at a median of 0.00104**, against RAW / MONTHLY 48.8%
  (median 0.00478) and the financed arm 51.7% (max 0.05594).  De-duplicated over the three distinct
  books the rate is 46.7%, and by book **RULESV2 25.3% vs S3-50 59.6% vs TOP20 59.6%** — the band
  holds on the low-turnover book and fails on the two high-turnover ones.  A published gross-Sharpe
  gain in the record is safely called noise **only if it was measured weekly, unlevered, on a
  low-turnover book**; every other gross claim sits outside the band and must be read as real,
  however small.

  **(B) MECHANISM — THE WHOLE EFFECT IS A BETWEEN-REBALANCE NAV-RENORMALISATION ARTEFACT.**  Target
  weights scale exactly with gross and so do both legs of the net return (the gross return and
  `bps * turnover`), so under DAILY rebalancing the net path at gross g is exactly (g/0.75)x the
  path at 0.75: **G5a max|r_g - (g/0.75) r_0.75| = 6.939e-18 on 3 of 3 panels — the dial cannot move
  Sharpe at all.**  `engine.backtest` drifts between rebalances and renormalises the held vector by
  TOTAL NAV including cash (`tot = growth.sum() + (1 - cur.sum())`), so the cash cushion damps the
  drift below gross 1 and amplifies it above, where it is a free 0% borrow.  **G5b: the same
  deviation is 1.2e-03 / 3.5e-03 / 3.7e-03 at W and 3.2e-03 / 4.9e-03 / 6.3e-03 at M — non-zero and
  LARGER at the slower clock on 3 of 3 panels**, which is what the artefact predicts and what the
  ladder spread shows (RAW/W 0.00308 median, RAW/M 0.00997, FIN/M 0.01873, FIN/W 0.02381).  **What
  the dial moves instead:** median |dSharpe| 0.00386 against median |dCAGR| **5.62 pp** and median
  |dMaxDD| **10.19 pp** — **26.4 pp of drawdown per unit of Sharpe**, with dCAGR > 0 and dMaxDD < 0
  in **100.0% of 2,640 moves**.  Gross is a pure sizing dial that buys return with drawdown one for
  one, and a Sharpe-based reading of it is reading the residue.

  **(C) BOTH KEEP PATHS — NO NEW KEEP.  4a AND 4b ARE OPPOSED ON THIS DIAL AND 0.75 IS THE ONLY RUNG
  WHERE THEY OVERLAP.**  4a passes **124 of 1,056**, monotone falling in gross: **56 / 44 / 24 / 0 /
  0 / 0**.  4b passes **166 of 1,056**, running the other way: **0 / 10 / 28 / 62 / 58 / 8**.
  **BOTH: 22 of 1,056, and every one is gross 0.75 on the already-committed `S3-50 + band3-rw`
  book** (u56 and broad) — the ladder produces no new both-paths book at any rung.  Binding leg over
  the 890 4b FAILs: **CAGR sole 296, DD sole 215**, the rest joint.

  **(D) RULE 8, 2017-2026 READ ONCE — KILL OF THE IS-SHARPE CHOOSER ON THE GROSS DIAL.**  Gross
  picked by argmax IS Sharpe on 2009-2016 alone, per (panel, book, cadence, cost, arm) = 176
  families.  The IS-Sharpe spread across the six rungs is **0.01471 median / 0.05653 max**, with a
  median of **3 of 6 rungs tied with the argmax to within 0.005** — and the pick is not
  directionless: **1.50 at 80 of 176, 1.00 at 72, and the committed default 0.75 at 2 of 176
  (1.1%), BELOW the 16.7% a uniform draw over six rungs would give.**  Out of sample the pick buys
  **+0.00148 of median Sharpe (better in 70.5% of families) and +4.17 pp of median CAGR for -10.09
  pp of median MaxDD, deeper in 97.7% of families**; it lifts 4b FULL 28 -> 41 and 4b OOS 28 -> 43
  and **destroys 4a outright, 24 -> 0**.  This is idea 953's law at its worst: the chooser reads a
  dial that is nearly flat in its objective and decisive in the leg it ignores.

  **WHAT THIS RUN CANNOT DO (stated, not repaired).**  Six gross rungs, two cadences, one gate
  (band3), one band width (3%), one execution delay (t+1), one blend for the sleeve book (0.50), one
  financing rate (200 bps/yr flat).  Gross > 1.00 is LEVERAGE, admitted only because idea 948 names
  the 0.25..1.50 ladder; arm RAW prices it at the engine's free 0% borrow and is reported for
  continuity with the record, **not recommended**.  The NAV-renormalisation finding is a property of
  `engine.backtest`'s drift convention, which is the record's own convention; it is not a claim
  about how a real book drifts under a different cash accounting.  **SURVIVORSHIP (rule 9):** u56 /
  broad / small are current-constituent lists, so every absolute CAGR level is optimistic and both
  4b bars are easier than on a point-in-time panel; the gross CONTRASTS are same-tape / same-names
  and first-order immune, the pass counts are not.

  **RESIDUE, not a rules change (rule 6; RULES.md, PROTOCOL.md, scan.py, bot.py and baseline.py
  untouched).**  (1) No KEEP memo is filed: the 22 both-paths cells are the incumbent book at its
  committed gross, already disqualified by the 2026-09-20 Sunday review on turnover.  (2) A
  publishing note is earned and stated, not enacted: **a gross-Sharpe gain should be published with
  its CADENCE, its FINANCING arm and its book's TURNOVER, because those three fix the resolution,
  and the record's habit of quoting one number against idea 945's band is only safe in the
  weekly / unlevered / low-turnover corner.**  (3) The gross dial should never be chosen by IS
  Sharpe: on this grid that chooser costs 24 of 24 4a passes and 10 pp of out-of-sample drawdown.

### 2026-09-22 — research run, lane B, idea 2284 (gate clock on weekly bars) — ANSWERED = NO, KILL, no rules change

  Script `research/backtests/2026-09-22_gate-clock-weekly-bars_B.py` (+ .grid.csv / .walkforward.csv
  / .gates.csv / .console.txt).

  **THE DEFECT THIS PRICED.**  RULES v2 clause 2 computes the 200-day moving average and the +/-3%
  hysteresis band on DAILY closes; clause 5 trades WEEKLY.  The gate is therefore SAMPLED FOUR TIMES
  FINER THAN IT IS EVER EXECUTED — a name can cross both edges inside one week and the book acts on
  whichever daily state happens to stand at the Friday close.  Nothing in this record had ever moved
  the gate's SAMPLING CLOCK: a grep of all 1,430 committed backtests finds `resample(` in exactly two
  files, neither of them a gate.  The reason to look is the standing CHANGELOG diagnosis — every
  device priced against the binding 4b CAGR floor (gross, leverage 2085, re-spread 2081, the idle-NAV
  sleeve 2221, VOLTGT) is a SIZING dial and slides along one Sharpe ray.  **GROSS IS FIXED AT THE LIVE
  0.75 throughout this run and is never a parameter**, so the clock is off that ray by construction.

  **THE CONSTRUCTION.**  Two tuned dials and no more: the weekly MA length **L in {20,30,40,50,60}
  weekly bars** and the band half-width **c in {0.00,0.02,0.03,0.05,0.08}**.  Reported, never selected
  on: panel {U56, B136}, cost {0,10,25,50} bps (headline 10), window {FULL, H1, H2, IS ..2016-12-31,
  OOS 2017-01-01..}, and the DAILY-CLOCK CONTROL (the live clause 2) at each of the same five bands.
  Weekly cadence, t+1 execution, equal weight across in-band names, gated-out weight to CASH and never
  re-spread.  **240 published rows** (2 panels x 30 cells x 4 cost rungs).  A common 320-row warm-up is
  used so that every cell, including L=60, is scored on an identical sample.

  **GATES, 6 of 6.**  G1 the daily-200d control's weights == `baseline.rules_v2_weights(px,0.03,0.75)`
  at **0.0** on both panels, so the ladder literally contains the live book.  G2 weekly bar ends ==
  `engine.rebalance_mask(idx,'W')` at **0 differing rows**.  G3a at a week-end date the state equals
  the state recomputed from a tape TRUNCATED at that date, **0.0 at 4 of 4 dates on both panels**
  (truncating MID-week is not a valid look-ahead test: the partial week becomes a complete bar and the
  truncated state is then more current, not future — the first cut of this gate got that wrong and is
  corrected here).  G3b **0 mid-week state changes**, so the daily index carries no information beyond
  the last completed weekly bar.  G4 cost reconstruction from the turnover series == a fresh
  `engine.backtest(cost_bps=25)` at **8.7e-19 / 2.2e-19**, so one simulation serves all four rungs
  exactly.  G5 the committed live-book OOS triple **7.85% / 1.1017 / -12.24%** reproduces on **B136** at
  7.8473% / 1.1017 / -12.2411%; **U56's own live-book OOS is 9.4559% / 1.2767 / -12.0549%** — worth
  recording, because that committed triple is quoted in the record without its panel.

  **(A) THE ANSWER IS NO.  4b IS 0 OF 240 AND THE CAGR FLOOR BINDS ALONE IN 225 OF 240.**  No cell on
  either clock, either panel, any band, any cost rung clears 4b in FULL, IS or OOS.  Over the 240 4b
  FAILs the binding leg is **CAGR alone 225, DD alone 0, Sharpe alone 0, joint 15** — the drawdown and
  Sharpe legs are never the problem on this dial, which is the record's standing picture and is
  unchanged by moving the clock.

  **(B) MECHANISM — THE CLOCK IS A MONOTONE COARSENESS DIAL AND THE LIVE 200 DAYS SITS AT ITS FLAT
  POINT.**  Averaged over the five band widths at 10 bps, WEEKLY-minus-DAILY reads dCAGR_FULL /
  dSharpe_FULL / dMaxDD_FULL / dTurnover of **-1.34pp / -0.1298 / +2.28pp / +0.57x** at L=20, **-0.43 /
  -0.0379 / +0.86 / +0.12** at L=30, **-0.01 / -0.0047 / +0.21 / -0.13** at L=40, **+0.04 / -0.0175 /
  -0.27 / -0.27** at L=50 and **-0.11 / -0.0640 / -0.84 / -0.38** at L=60 on U56 (B136 runs -0.95 /
  -0.0815 / +1.99 / +0.55 at L=20 through +0.07 / -0.0442 / -1.40 / -0.42 at L=60).  **dSharpe_FULL is
  negative at 10 of 10 (L, panel) rungs and dSharpe_OOS at 10 of 10.**  Coarsening the gate never pays;
  at L=40, the weekly twin of the live 200 days, it costs essentially nothing either.  The finer daily
  sampling is FREE INFORMATION the live book is neither wasting nor exploiting — which is the honest
  answer to the defect as filed.

  **(C) 4a IS 1 OF 240 AND IT IS A COST-RUNG ARTEFACT.**  The only 4a passer is B136 / WEEKLY L=40 /
  c=0.03 **at 50 bps**: FULL 7.3849% / 1.0158 / -12.1502%, halves 1.2060 / 0.8263 against the live
  book's 1.1800 / 0.8208 at that rung, OOS 7.00% / 0.9920 / -12.15%, 1.77x/yr.  The same cell FAILS 4a
  at 0, 10 and 25 bps, against RULES v2's own acceptance record, which holds at 5/10/25/50.  The
  near-miss is exact: at c=0.03 the weekly twin is **+0.45pp (U56) / +0.21pp (B136) shallower on MaxDD
  and -0.19x / -0.25x per year lower on turnover**, with dSharpe_H1 **+0.0066 / +0.0119** but
  dSharpe_H2 **-0.0341 / -0.0085** at 10 bps.  H2 is the leg that kills it, and the H2 gap closes
  monotonically as costs rise (U56 -0.0341 -> -0.0247 from 10 to 50 bps) — the signature of a TURNOVER
  REBATE rather than a gate fact.  Idea 931 already priced that null on the cadence dial; **idea 2280
  is filed to price it here** before any coarser-clock gain in this record is called real.

  **(D) RULE 8, 2017-2026 READ ONCE — THE HABITUAL CHOOSER LOSES TO THE SHIPPED DEFAULT ON BOTH PANELS,
  AND THE LEGAL CHOOSER IS UNDEFINED.**  Argmax IS Sharpe over the 25 weekly cells picks the WIDEST
  band on both panels: U56 L=40 c=0.08 (IS Sharpe 1.1741) -> OOS **8.82% / 1.1372 / -14.32%**; B136
  L=30 c=0.08 (IS 1.1876) -> OOS **7.69% / 1.0433 / -14.10%**.  Against the live RULES v2 book's OOS
  (9.46% / 1.2767 / -12.05% on U56; 7.85% / 1.1017 / -12.24% on B136) the chooser is beaten on **CAGR,
  Sharpe AND drawdown on 2 of 2 panels**, and the same chooser run on the DAILY control ladder also
  picks c=0.08 and also loses (U56 OOS 8.97% / 1.1635 / -14.47%).  Chooser C2 — argmax IS Sharpe among
  cells passing 4b IN SAMPLE — is **UNDEFINED on both panels because no cell passes 4b in sample**, so
  no honest chooser reaches a capital book on this dial at all.  This is the record's chooser law
  (ideas 953 / 2221(C) / 948(D)) reproduced on a dial that is not a sizing dial.

  **WHAT THIS RUN CANNOT DO (stated, not repaired).**  One trading cadence (weekly, the live book's),
  one gross (0.75), one rebalance phase (Friday — idea 2274's phase question is not re-opened here),
  one gate family (MA + symmetric hysteresis band), one execution delay (t+1), two panels.  The weekly
  bar is the ISO-week last close, which is the same object `engine.rebalance_mask(freq='W')` fires on;
  a Monday-anchored or month-anchored weekly bar is a different tape and is not priced.  L is measured
  in weekly bars, so L=40 is only the APPROXIMATE twin of 200 trading days (they differ in how holiday
  weeks are counted); the +/-0.01pp CAGR gap at L=40 should not be read finer than that.  **SURVIVORSHIP
  (rule 9):** U56 and B136 are current-constituent lists held from 2008, so every absolute CAGR level is
  optimistic and both 4b bars are easier than on a point-in-time panel; the weekly-vs-daily CLOCK
  CONTRAST is same-tape, same-names and first-order immune, the pass counts are not.

  **RESIDUE, not a rules change (rule 6; RULES.md, PROTOCOL.md, scan.py, bot.py and baseline.py
  untouched).**  (1) **No KEEP memo is filed** — nothing on this grid is a capital candidate, and the
  lone 4a passer lives at one cost rung out of four.  (2) A publishing note is earned and stated, not
  enacted: **the record quotes the live-book OOS triple 7.85% / 1.1017 / -12.24% without naming its
  panel; it is the B136 number, and the U56 book's own OOS is 9.46% / 1.2767 / -12.05%.**  Any future
  comparison against "the live book's OOS" should state which panel it means.  (3) The gate's SAMPLING
  CLOCK can now be closed as a research direction at the weekly cadence: it is flat where the live book
  sits and negative everywhere else.  Ideas **2276** (the same question at the monthly cadence, where
  the stale-state window is four times longer) and **2280** (re-read any clock gain against idea 931's
  matched-turnover null) are filed as the two remaining live branches.

## 2026-09-22 — lane cloud run 27 (two ideas, both CLOSED, neither a KEEP)

**IDEA 1457 (paired-vs-marginal SE ruler) — ANSWERED / KILL OF THE CAPITAL CLAIM, DEFECT CONFIRMED AND SIZED.**
Real books (RULES v2's band book over a 5-band x 3-gross ladder) on U56 / B136 / SMALL, every pairwise
contrast scored under BOTH rulers from the SAME 1,000 circular-block draws, block length L in
{5,10,21,63,126}.  (A) The marginal ruler is **3.52-4.32x wider on CAGR and 10.35-25.00x wider on Sharpe**
at 15 of 15 (panel, L) cells — idea 1444's 9.1 / 10.8 / 11.6x is reproduced in kind, and the Sharpe
blow-up is far larger than the CAGR one it was measured on.  (B) **1,282 of 2,946 marginal-MATCHED
contrasts (43.5%) are DISTINGUISHABLE under the paired ruler; 0 flip back** (one-way by construction).
By statistic: CAGR flips 62.5-78.1%; Sharpe flips 0% on B136, 8.6% on U56, 50.5-57.1% on SMALL.  So the
record's "matched to within its own SE" verdicts ARE ruler artefacts at scale.  (C) **BUT NOTHING REACHES
CAPITAL.**  Turned into a rule-8 chooser (shallowest IS MaxDD among books inside 2*SE of the IS Sharpe
leader, chosen on 2009-2016, 2017-2026 read ONCE), the ruler moves the matched set from 15 books to 6-14
and **moves the PICK at 0 of 15 (panel, L) cells** — the OOS triples are equal to four decimals (U56
6.20% / 1.2798 / -7.99%; B136 5.22% / 1.1028 / -8.24%; SMALL 2.73% / 0.5868 / -9.90%), because shrinking
the set never removes the shallowest-DD survivor.  (D) Neither pick clears 4b anywhere: **4b 0 of 120
FULL and 0 of 120 OOS** over 4 cost rungs; 4a is 0 of 120 FULL and 40 of 120 OOS, all 40 on SMALL where
the live baseline is weakest and the pick's OOS H2 Sharpe is 0.05-0.19 — a first-half artefact, not a book.
**PUBLISHING NOTE EARNED (stated, not enacted):** a neutrality claim should name its SE basis; 43.5% of
them change under the other one.  A VERDICT-level defect is not automatically a CAPITAL-level defect,
and on this record it is not one.

**IDEA 1017 (cadence argmax cost crossing) — ANSWERED / KILL, plus a RECORD DEFECT ON PROTOCOL RULE 2.**
The live band book (0.03 / 0.75) at D / W / M / Q on a 20-rung cost ladder, three panels, cost applied
EXACTLY rather than re-simulated.  (A) **Crossings: U56 W[0,40] -> M[50]; B136 D[0,7.5] -> W[9,20] ->
M[25,50]; SMALL M[0,50].**  **Q is never the argmax at any rung on any panel**, so idea 1009's
"D -> M -> Q" does not reproduce on a fine ladder.  (B) **10 bps sits at relative position 0.09 of W's
plateau on B136 — 1.5 bps above the D->W inversion** — and is interior only on U56 (0.25 of [0,40]) and
SMALL (0.20, no inversion at all).  On the 4b-pass-count criterion the B136 argmax is **NON-MONOTONE in
cost** (D -> W -> D -> W) and 10 bps sits 2.5 bps below an inversion on both U56 and B136.  The 4a-count
ladders are degenerate (0 passes at nearly every rung) and are reported as ties, not read as argmaxes.
(C) **RULE 8:** the IS cadence chooser's own flip straddles the protocol rung (W->M between 7.5 and 9 bps
on U56, between 15 and 17.5 on B136); at 10 bps it picks M on U56 and **LOSES to the shipped weekly
default** (OOS 9.55% / 1.2245 / -14.38% vs 9.46% / 1.2770 / -12.05%), reproduces the default on B136, and
on SMALL buys +0.0313 of Sharpe and +0.35 pp of CAGR for -2.90 pp of drawdown.  The record's chooser law
holds on one more dial.  (D) **BOTH KEEP PATHS: 4a 0 of 240 FULL / 0 of 60 OOS; 4b 0 of 240 FULL / 0 of
60 OOS.**  All 12 of the ladder's 4b passes at 10 bps sit at **gross 1.00** (8 U56, 4 B136, 0 SMALL),
reproducing idea 2119 on a dial that is not a sizing dial.

**RESIDUE, not a rules change (rule 6; RULES.md, PROTOCOL.md, scan.py, bot.py and baseline.py untouched).**
(1) No KEEP memo is filed from either idea.  (2) PROTOCOL rule 2's 10 bps convention should no longer be
described as a safe interior choice: on B136 it is 1.5 bps from a cadence inversion and the 4b-count
ladder there is non-monotone in cost, so any cadence verdict quoted at 10 bps on B136 should state the
rung it is sensitive to.  (3) SURVIVORSHIP (rule 9): U56 / B136 are current-constituent lists held from
2008 and SMALL is a current sub-$2B screen from 2010 (54 tickers with max_1d_move >= 1.0 dropped, 665
kept), so absolute levels are optimistic in both runs; the ruler contrast and the crossing locations are
same-tape, same-book and first-order immune, the pass counts are not.

## 2026-09-22 — lane B run 28 (idea 2304, CLOSED, no rules change)

**IDEA 2304 (gross x cash-sweep against the 4b CAGR floor) — PREMISE KILLED; the 4b cell it reaches is
a family already recorded, and at the live band it is weaker than the version on record.**
The live RULES v2 band book (band 0.03, weekly, t+1) walked on two dials and no more — GROSS
{0.75, 0.85, 1.00} x SWEEP FRACTION phi {0.00, 0.50, 1.00} of the residual `1 - sum(w)` into SHY, the
instrument fixed a priori by idea 2294's duration finding — on 2 panels x 4 cost rungs = **72 cells, all
published**.  (A) **THE TWO CHANNELS ARE NOT A JOINT DEVICE.**  At 10 bps the shipped book's 4b CAGR gap is
+1.9783 pp (U56) / +2.6270 pp (B136); **GROSS alone buys +2.9130 / +2.6683 pp and clears it, SWEEP alone
buys +0.5012 / +0.5161 pp and clears nothing.**  Joint is +3.1093 / +2.8838 pp against a sum-of-parts of
+3.4142 / +3.1844 — **INTERACTION -0.3049 / -0.3006 pp**, and the mechanism is exact: raising gross
CONSUMES the idle cash the sweep is funded from (realised mean gross 0.5327 -> 0.7102 on U56, idle NAV
0.4673 -> 0.2898).  This is the run's one genuinely new fact and it is a negative one.  (B) **BOTH KEEP
PATHS, AND THEY ARE DISJOINT: 4a 12 of 72, every pass at gross 0.75 WITH a sweep (idea 2294 reproduced
exactly); 4b_FULL 15 of 72, every pass at gross 1.00 (idea 2119 reproduced on a second dial pair); no cell
passes both**, because 4a is scored against the live book's -12.24% drawdown while every 4b passer runs
-15.6% to -16.2%.  The 4b DD cap binds in **0 of 72** and CAGR alone in **56 of 57** fails — idea 2284's
picture on a grid built specifically to spend that slack.  (C) **RULE 8, both dials chosen on 2009-2016
ONLY and 2017-2026 read ONCE:** the **zero-parameter default (gross 1.00, phi 1.00, nothing fitted)** gives
U56 OOS **12.9685% / 1.3013 / -15.6411%** and B136 OOS **10.8251% / 1.1327 / -15.8616%**, 4b_OOS PASS on
both, against the shipped book's 9.4559% / 1.2767 / -12.0549% (U56) and 7.8473% / 1.1017 / -12.2411%
(B136) and SPY's 15.2870% / 0.8751 / -33.7173%.  But **`C_ISSHARPE` cannot reach that cell** — it picks
gross 0.75 / phi 1.00, the 4a book, and fails 4b_OOS on both panels; `C_IS4b` is UNDEFINED on U56.  The
record's chooser law holds on one more dial pair: fitting IS Sharpe buys the 4a book and loses the 4b one.
(D) **WHY IT IS NOT SHIPPED.**  The cell is the family idea 2213 already recorded-not-recommended at band
0.08, and at the **LIVE band 0.03 it is strictly weaker**: 4b_FULL at 3 of 4 cost rungs on U56 and **2 of 4
on B136** (dies at 25 bps, -0.4162 pp on the CAGR leg) against 2213's 4 of 4, with a B136 OOS margin of
**+0.1451 pp** while 2213 measured a **1.13-1.86 pp weekday-offset spread on that same binding leg**.  The
MMF variant (sweep turnover rebated) moves **no** FULL verdict.  (E) **CORROBORATION:** lane C's idea-1476
gross-1.00 figures are reproduced independently to 4 dp (U56 11.5319% / 1.2009 / -15.9110%; B136 10.6273%
/ 1.0971 / -16.1581%), which is an honest cross-lane check on the plumbing of both runs.

**RESIDUE, not a rules change (rule 6; RULES.md, PROTOCOL.md, scan.py, bot.py and baseline.py untouched).**
(1) **No KEEP memo recommending capital is filed** — a 10-line memo is written and it argues AGAINST the
cell (`2026-09-22_gross-x-cash-sweep-4b-floor_B_MEMO.md`).  (2) A publishing note is earned and stated,
not enacted: **"gross 1.00 + cash sweep" should not be described as a joint device.**  Any future row
combining an exposure dial with a cash-management dial should publish the interaction term, because on
this book it is negative and roughly a tenth of the joint effect.  (3) Idea **2294's clause-7 cash sweep
remains the standing 4a proposal and is untouched by this run**; ideas **2296** (a DD-budget re-gross that
spends the slack leg directly) and **2300** (re-reading the record's de-gross-beats-device verdicts once
cash earns carry) are filed as the two live branches.  (4) **SURVIVORSHIP (rule 9):** U56 and B136 are
current-constituent lists held from 2008, so every absolute CAGR is optimistic and both 4b bars are easier
than they should be; the channel decomposition and the interaction term are same-tape, same-names and
first-order immune, the pass counts are not.

## 2026-09-22 — lane cloud run 30, idea 1 of 2 (idea 2307, CLOSED, no rules change)

**IDEA 2307 (is the band book's IDLE-CASH SHARE a market-level object or a cross-sectional one?) —
ANSWERED, AND THE ANSWER IS MARKET-LEVEL: the 56 name gates are ONE market gate with extra turnover.**
The live gate matrix `1{IN_it}` was decomposed exactly into the in-band SHARE `S_t` (one number a day) and a
zero-mean cross-sectional residual, and both halves priced as books on two dials and no more — band c
{0, 0.02, 0.03, 0.05, 0.08} x decomposition window L {1, 5, 21, 63, 126} — over 3 panels (U56 / B136 / SMALL)
x 4 cost rungs = 360 published book-rungs.  `LVL1` (every priced name at `(0.75/N) * S_t`) matches the live
book's gross BIT-FOR-BIT on every row (gate G3, max|d| 1.4e-14), so the contrast is pure cross-section.

(A) **THE LEVEL EXPLAINS ALMOST EVERYTHING.** rho(NAME, LVL1) = 0.9633 / 0.9747 / 0.9747 at the live band on
U56 / B136 / SMALL; R^2 0.9260-0.9579 across all 15 (panel, band) cells; the residual carries 4.22-7.50% of
daily return variance.  (B) **AND IT IS NOT PAID FOR.**  At 10 bps the name gates buy +0.29 pp of CAGR
(Sharpe +0.0353) on U56 and LOSE 0.43 pp (B136) and 0.68 pp (SMALL), while churning 1.77 / 2.01 / 2.57 x per
year against the twin's 1.25 / 1.25 / 1.30.  At the ZERO-cost rung the same reading is +0.35 / -0.35 / -0.55
pp, so this is not a cost artefact: on 2 of 3 panels the cross-section is return-negative before costs.
(C) **PRE-REGISTERED BAR FAILS 3 OF 3**: majority-of-cells 4 of 15; paired 63-day block bootstrap t > +2 at
0 of 15 (largest +0.65; the only |t| > 2 at 10 bps is SMALL c=0 at -2.13, against the name gates); survives
25 bps at 4 of 15.  (D) **BOTH KEEP PATHS: 4b 0 of 90 at every rung; 4a 0 of 90 at 0 and 10 bps, 8 of 90 at
25, 11 of 90 at 50** — every 4a pass is a slow-window level book whose merit is not trading.  The 4b CAGR
floor binds at 90 of 90 cells at 10 bps.  (E) **RULE 8** (c, L chosen on <= 2016-12-31, 2017-2026 read once):
on B136 and SMALL BOTH IS-only choosers pick a LEVEL book over every name-gate book, and beat the live
construction out of sample (1.1194 / 1.1416 vs 1.1017; 0.5463 vs 0.5447).

**TWO GATE FAILURES PUBLISHED AS FINDINGS.**  G9: mean in-band share is NOT monotone in band width on any
panel (hysteresis delays entry AND exit), and on B136 the whole 0-8% width ladder moves mean exposure by
0.0081 — band width is not an exposure dial.  G10: var(mean_L(S))/var(S) is non-monotone at 2 of 15 cells
(c = 0.08, L = 5); the share is slow, a 126-day mean still keeps 65-88% of its variance.

**RESIDUE, not a rules change (rule 6; RULES.md, PROTOCOL.md, scan.py, bot.py and baseline.py untouched).**
(1) No KEEP memo is filed.  (2) Any future device that spends the band book's idle cash should be priced
against the LVL1 twin, not only against the name-gate book: the twin is the cheaper way to hold the same
exposure path and it is not distinguishable from the live book at this tape's resolution.  (3) SURVIVORSHIP
(rule 9): U56 / B136 are current-constituent lists held from 2008 and SMALL is a current sub-$2B screen from
2010 (tickers with max_1d_move >= 1.0 dropped, 665 kept), so absolute levels are optimistic; the decomposition
is a same-tape, same-gross, same-day contrast and is first-order immune, the KEEP counts are not.

## 2026-09-22 — lane cloud run 30, idea 2 of 2 (idea 2300, CLOSED, no rules change)

**IDEA 2300 (is the band gate's DE-GROSS still the right side once CASH EARNS CARRY?) — ANSWERED = YES, AND
CARRY STRENGTHENS IT.  A 4b KEEP-CANDIDATE falls out of the same grid, and it is a RE-GROSS book.**
Every committed `de-gross beats the device` verdict in this record was scored with idle cash at exactly 0%.
The canonical contrasts were re-run with a SHY sweep attached to BOTH arms, on two dials and no more — device
set {DG, RG50, RG100, BETA, EWALL, GROSS100} x sweep fraction phi {0, 0.25, 0.50, 0.75, 1.00} — over 3 panels
x 4 cost rungs x traded/MMF sleeve = 720 published book-rungs.  phi = 0 reproduces the record's basis exactly
(gate G5) and DG at phi = 0 is bit-identical to `baseline.rules_v2` (gate G1).  43 gates, 0 failures.

(A) **DIRECTION, AS PRE-REGISTERED.**  d(Sharpe) = DG - DEVICE rises monotonically with phi at **15 of 15**
(panel, device) cells at 10 bps; the sweep pays the arm holding the most idle NAV and that is always DG.
(B) **WHICH VERDICTS MOVE: 9 of 60 on Sharpe and 13 of 60 on Calmar at 10 bps, 0 of 60 on CAGR and 0 of 60 on
MaxDD.**  DG's win rate over the ladder goes 11/15 -> 14/15 (Sharpe) and 10/15 -> 14/15 (Calmar) as phi goes
0 -> 1.  Every move at 0 / 10 / 25 bps is INTO de-gross's favour; the only three against it are at 50 bps
(U56/EWALL Sharpe, B136/RG50 and B136/EWALL Calmar), where DG's own sweep turnover (2.79 vs 1.77 /yr) is the
cost being paid.  (C) **THE SWEEP ALONE IS A 4a PASSER OUT OF SAMPLE ON 3 OF 3 PANELS**: DG + phi = 1.00 at
10 bps reads U56 9.12% / 1.2675 / -11.48% (OOS 10.14% / 1.3560), B136 8.48% / 1.1669 / -11.65%, SMALL 5.00% /
0.7645 / -13.49%, and still misses 4b on the CAGR floor — idea 2294 reproduced.  (D) **A 4b KEEP-CANDIDATE:**
`RG100 + phi = 1.00` (every IN name at 0.75/N_in, residual NAV in SHY) clears 4b FULL and OOS on **U56 and
B136 at 0 / 10 / 25 bps** (U56 10 bps 12.55% / 1.1896 / -17.39%, OOS 13.77% / 1.2332), fails at 50 bps, and
clears nothing on SMALL.  Under rule 8 `C_ISCALMAR` picks exactly that cell on U56 and it passes 4b out of
sample; `C_ISSHARPE` picks RG50/phi=1 (OOS 11.99% / 1.3072 / -14.21%), also a 4b OOS pass.  On B136 and SMALL
no chooser reaches a 4b passer.  Memo: `research/backtests/2026-09-22_degross-vs-devices-with-cash-carry_cloud.memo.md`.
(E) **INDEPENDENT REPRODUCTION OF 2304:** the GROSS100 + phi = 1.00 cell clears 4b FULL at 0/10/25 bps on U56
and 0/10 bps on B136 — 2304's committed reading, cell for cell, from a different construction.  The MMF
variant (sweep turnover rebated) moves the 10 bps flip counts 9/13 -> 10/17 of 60 and 4a 12 -> 14 of 90 and
flips no conclusion.

**RESIDUE, not a rules change (rule 6; RULES.md, PROTOCOL.md, scan.py, bot.py and baseline.py untouched).**
(1) The KEEP memo is FILED, NOT ADOPTED: adopting it would be two changes at once (clause 4's de-gross ban
from idea 81, plus a new cash sleeve) and it needs >= 8 weeks of live tracking under PLAN Tier 3.
(2) CONCENTRATION is the risk the candidate adds and it is published: the per-name weight `0.75 / N_in` is
1.79% of NAV at the median but 10.1% at the 99th percentile and 15.0% on the worst day (5 names IN); the live
book never exceeds 1.34%.  (3) Any future `device vs de-gross` claim should state its cash convention: at 0%
cash the ladder's Sharpe verdicts are 11 of 15, at full carry 14 of 15.  (4) SURVIVORSHIP (rule 9): U56 and
B136 are current-constituent lists from 2008, SMALL a current sub-$2B screen from 2010 (max_1d_move >= 1.0
dropped, 665 kept); the verdict census is a same-tape, same-day, two-arm contrast and is first-order immune,
but the 4b CAGR leg is an ABSOLUTE bar and is the most contaminated reading in the run.

## 2026-09-22 — lane B run 31 (idea 2296, CLOSED, no rules change)

**IDEA 2296 (does the 4b DRAWDOWN SLACK buy its CAGR FLOOR under a DRAWDOWN-BUDGET RE-GROSS?) —
ANSWERED = YES THE SLACK BUYS THE FLOOR, AND NO THE DEVICE DOES NOT. KILL of the two-dial budget
re-gross; the thing that buys the floor is CONSTANT GROSS, with zero parameters.**
The live band book's -12.05% MaxDD sits 8.18 pp inside the 4b budget (-20.23% = 60% of SPY's
-33.72%). Target gross G_t was set each day from the live book's OWN trailing realised vol (VOL) or
its OWN peak-to-trough (DD) against a budget, hard-capped at 1.00. TWO TUNED DIALS AND NO MORE:
budget target B and lookback L. Signal kind {VOL, DD}, allocation {SCALE = the RULES v2 de-gross
kept, FILL = re-spread}, panel {U56, B136} and cost rung {0, 10, 25, 50} bps were REPORTED at every
grid point, never selected on: 880 published book-rungs, 220 distinct books. **14 of 14 gates**:
static 0.75 / SCALE is bit-identical to `baseline.rules_v2`; max TARGET and HELD gross are exactly
1.0000 (no leverage at any grid point); both signals recomputed on a truncated tape are identical
up to the cut (no look-ahead); the matched control's mean gross matches the dynamic book's to 0.0.

(A) **THE PRE-REGISTERED FALSIFIER KILLS THE DEVICE.** Against a constant-gross book at its OWN
realised mean gross — a zero-parameter competitor — dSharpe median is NEGATIVE at **8 of 8**
(panel x rung) cells (U56 -0.0055 / -0.0083 / -0.0111 / -0.0176; B136 -0.0007 / -0.0035 / -0.0089 /
-0.0111) and dCAGR median is NEGATIVE at **8 of 8** (-0.44 to -0.54 pp; the device wins CAGR at only
7-17 of 100 cells per rung). Pooled over 800 dynamic cells: dSharpe < 0 at 501, dCAGR < 0 at 707,
dOOS-Sharpe < 0 at 458. Its one real gain is DRAWDOWN — better at 659 of 800, median +0.96 to
+1.83 pp — which converts 51 of 200 cells at 10 bps from a matched-static 4b fail to a pass (losing
14 the other way). That is a DD-cap effect, not a return effect.
(B) **BOTH KEEP PATHS AT EVERY GRID POINT: 4a 0 of 880, 4b 297 of 880** (283 of 800 dynamic, 14 of
80 static). Nothing beats the live book on 4a at any rung: raising gross always costs drawdown and
the live -12.05% is the tightest DD in the file.
(C) **RULE 8 — THE IS CHOOSER IS PICKING A GROSS LEVEL, NOT A BUDGET, AND IT RUNS TO THE EDGE.**
(B, L) chosen on 2009-2016 ALONE by C_ISSHARPE and C_ISCALMAR, 2017-2026 read ONCE, 64 picks.
**54 of 64 sit on a grid ENDPOINT**; the DD chooser picks B = 0.30, the LARGEST budget (device
nearly off), at **32 of 32**. OOS the picks beat the LIVE book on Sharpe at **1 of 64**, SPY at 63
of 64, and the frozen static 0.75 / static 1.00 comparands at 18 of 64 each.
(D) **THE ZERO-PARAMETER LADDER BEATS THE TUNED DEVICE ON ITS OWN WALK-FORWARD.** Gross chosen on
2009-2016 ONLY by the Sep-3 memo's PRE-STATED rule passes full 4b at **8 of 16** IS-only picks
against the device's 17 of 64 — the two dials LOWER the walk-forward pass rate.
(E) **PUBLISHED CORRECTION TO IDEA 2284.** Its `the 4b DD cap binds in 0 of 240 cells` holds only
while gross is pinned at 0.75. Spend the slack and the DD leg fails at **34 / 40 / 53 / 61 of 200**
dynamic cells at 0 / 10 / 25 / 50 bps; the 4b failing-leg census reads `-none-` 109/91/58/25 and
`CAGR` 57/67/83/69. The CAGR floor stops being the sole binding leg the moment gross moves.
(F) **BY-PRODUCT 4b KEEP-CANDIDATE, FILED NOT ADOPTED:** RULES v2 at gross **1.00**, de-gross ban
untouched (clause 4's `0.75 / N` -> `1.00 / N`, nothing else changes). U56 @10bps 11.53% / 1.2009 /
-15.91%, halves 1.2282 / 1.1799, OOS 12.67% / 1.2760 / -15.91%, turnover 2.35x/yr; B136 10.63% /
1.0971 / -16.16%, OOS 10.47% / 1.1006 / -16.16%. 4b FULL+OOS at 0/10/25 bps on U56 and 0/10 on
B136; fails at 50 bps on the CAGR floor; fails 4a everywhere. Memo:
`research/backtests/2026-09-22_drawdown-budget-regross_B_MEMO.md`.

**RESIDUE, not a rules change (rule 6; RULES.md, PROTOCOL.md, scan.py, bot.py and baseline.py
untouched).** (1) The memo is FILED, NOT ADOPTED, and carries its own rule-8 caveat: the IS-only
selection rule reaches gross 1.00 on B136 but FALLS BACK to 0.75 on U56, so the U56 pass is real out
of sample but not reachable by an IS-only chooser. (2) **Sharpe is INVARIANT in gross on this book**
(U56 10 bps: 1.2011 at g=0.75, 1.2009 at g=1.00): gross buys CAGR and drawdown in the same
proportion and buys no risk-adjusted return, so any future claim that a gross device "improves" the
book must state which of the two it moved. (3) This is a THIRD independent sighting of ideas 2304 /
2300's GROSS100 cell, here with NO cash sleeve — the two readings agree cell for cell at the same
rungs. (4) SURVIVORSHIP (rule 9): U56 and B136 are current-constituent lists held from 2008, so
absolute CAGR levels are optimistic; the falsifier is a same-tape, same-day, matched-gross contrast
and is first-order immune, but the 4b CAGR leg is an ABSOLUTE bar and is the most contaminated
reading in the run.

## 2026-09-22 — lane C run 30, idea 2322 (CLOSED, no rules change)

**IDEA 2322 (does a PER-NAME WEIGHT CAP keep the KEEP-4b candidate's pass while removing the CONCENTRATION it
adds?) — ANSWERED = YES, AND THE CAP IMPROVES THE CANDIDATE.  A 4b KEEP-CANDIDATE is filed, and it is the
capped book, not the uncapped one.**  Idea 2300 filed `RG100 + phi = 1.00` as the record's standing 4b
candidate and published, as the one risk it adds, a per-name weight of 1.79% at the median but 10.1% at the
99th percentile and 15.0% on the worst day.  This run prices the one-line fix `w_i = min(gross / N_in, cap)`
on IN names, with the uncapped residual falling to the SHY sweep that phi = 1.00 already collects — two dials
and no more, the per-name cap {DG = gross/N_t, 1.5, 2, 3, 4, 6, 10%, INF} and gross {0.75, 1.00}, over 3
panels x 4 cost rungs = 192 published rows.  The cap is a CONTINUOUS DIAL between the live de-grossed book
(cap = gross/N_t) and the candidate (cap = INF), so one sweep prices the whole family.  14 gates, 0 failures.

(A) **THE HEADLINE.**  U56 / gross 0.75 / 10 bps at cap 2.0%: **11.58% / 1.2643 / -14.81%**, halves 1.3042 /
1.2363, **OOS 2017- 12.70% / 1.3243 / -14.81%**, 4b legs 1 1 1 1 1.  Against the uncapped candidate (12.55% /
1.1896 / -17.39%, OOS 13.77% / 1.2332) the cap costs **0.97 pp of CAGR** and buys **+0.0747 Sharpe, +2.58 pp
of MaxDD, +0.0911 of OOS Sharpe**, cutting the worst-day position from 15.00% to 2.00% and the 99th percentile
from 5.77% to 2.00%.  B136 confirms: 11.82% / 1.1180 / -17.10%, OOS 11.65% / 1.0936, 4b PASS.
(B) **PLATEAU, NOT RIDGE.**  Every cap from 2.0% to INF clears 4b on U56 and from 1.5% to INF on B136 (0/10/25
bps); the two tighter U56 rungs fail on **L_CAGR alone** (9.78% and 9.12% against a 10.60% floor), so the
family's floor is bracketed to **(1.5%, 2.0%]**.  (C) **BOTH KEEP PATHS OVER 192 ROWS: 4b 48, 4a 6**; by rung
4b **16 / 16 / 15 / 1** of 48 at 0 / 10 / 25 / 50 bps.  Every 4a pass is the de-grossed `cap = gross/N_t` book
at 0/10 bps — 2300's phi=1 sweep, reproduced on 3 of 3 panels; no re-gross book, capped or not, passes 4a
anywhere.  **Cost, not concentration, is what kills this family.**  (D) **RULE 8** (both dials chosen on
<= 2016-12-31, 2017-2026 read once): **0 of 24 IS-only picks land on the uncapped book.**  On U56 `C_ISSHARPE`
picks cap 2.0% at every rung (OOS 12.70% / 1.3243 at 10 bps) and `C_ISCALMAR` picks 10%; on B136 they pick
1.5% / 2.0%; on SMALL both retreat to the de-grossed book.  The U56 pick beats the live book OOS (1.3243 vs
1.2767) and SPY OOS (0.8751) at a third of SPY's drawdown.  (E) **PUBLISHED KILLS: SMALL is 0 of 64 at any
cap** (the cap barely binds — max per-name weight 5.36% uncapped — and MaxDD runs -32.15% to -45.71%, so L_DD
fails), **and 50 bps is 1 of 48.**

**RESIDUE, not a rules change (rule 6; RULES.md, PROTOCOL.md, scan.py, bot.py and baseline.py untouched).**
(1) The KEEP memo is FILED, NOT ADOPTED, with exact RULES wording for clause 4 (`min(0.75 / N_in, 0.02)` of
NAV, residual in SHY): adopting it is still two changes at once (clause 4's de-gross ban from idea 81 plus a
new cash sleeve) and needs >= 8 weeks of live tracking under PLAN Tier 3; turnover rises from the live book's
1.77x/yr to 3.51x/yr.  (2) The record's standing 4b candidate should from here be quoted **with** its cap: the
uncapped cell is dominated on Sharpe, MaxDD, OOS Sharpe and concentration by the 2.0% cell, and no legal
IS-only chooser picks it.  (3) GATES worth carrying: cap = gross/N_t is bit-identical to the live de-grossed
book + sweep (0.00e+00), cap = INF is bit-identical to an independent RG100 + phi=1 construction (4.44e-16),
and idea 2300's committed U56 headline reproduces from a different construction to **4.2e-05**.
(4) SURVIVORSHIP (rule 9): U56 / B136 are current-constituent lists held from 2008 and SMALL is a current
sub-$2B screen from 2010 (max_1d_move >= 1.0 dropped, 665 kept), so the absolute 4b levels are optimistic; the
cap-vs-no-cap contrast is same-tape, same-day, same-gross and is first-order immune, but the CAGR floor leg is
an ABSOLUTE bar and is the most contaminated reading in the run.

## 2026-09-23 — lane B run 39, idea 2391 (CLOSED, no rules change)

**IDEA 2391 (does PARTIAL-ADJUSTMENT TRADE-FRACTION DAMPING cut the CAPPED candidate's turnover where the
DEADBAND and the HOLD FLOOR could not?) — ANSWERED = YES. A 4b KEEP-CANDIDATE is filed: CAP2 with a linear
damper at `lam = 0.40`.**  The record had killed both DISCRETE turnover devices on this book — idea 2328's
weight-drift no-trade band (3.51 -> 3.07 turns/yr only at broken held-set fidelity) and idea 2351's minimum
holding period — and both fail the same way, by having to break the held set before they cut anything.  The
third classical device is LINEAR and had never been priced anywhere in this record: at each weekly rebalance
move every risk name a fraction `lam` of the way from held to target, SHY absorbing the residual.  Two dials
(`lam` {1.00, 0.85, 0.70, 0.55, 0.40, 0.25, 0.10} and gross {0.75, 1.00}) over 2 books x 2 panels x 4 cost
rungs = 224 published rows.  `lam = 1.00` IS CAP2 and is bit-identical to `engine.backtest` (max|d| 1.39e-17).
19 gates, 0 failures.

(A) **THE HEADLINE.**  U56 / gross 0.75 / 10 bps at `lam = 0.40`: **11.79% / 1.2538 / -16.92%**, halves
1.2922 / 1.2294, **OOS 2017- 12.98% / 1.3091**, 4b legs 1 1 1 1 1.  B136: **12.04% / 1.1189 / -19.52%**,
halves 1.2604 / 0.9978, OOS 12.03% / 1.0947, 4b PASS.  Turnover falls **3.51 -> 2.34x/yr on U56 (-33.2%)**
and **4.68 -> 2.97x on B136 (-36.5%)**, i.e. the device does what neither deadband could.
(B) **THE RESULT THAT MATTERS IS AT 50 bps, THE RUNG THIS FAMILY HAS ALWAYS DIED ON.**  The undamped
candidate FAILS 4b at 50 bps on BOTH panels (U56 10.07% / 1.1113, `L_CAGR` against a 10.66% floor; B136
9.75% / 0.9379, `L_H2` 0.8029 AND `L_CAGR`).  At `lam = 0.40` both PASS: U56 10.75% / 1.1515 / -17.13%,
B136 10.72% / 1.0069 / -19.89%.  Idea 2322's published complaint — "cost, not concentration, is what kills
this family" — is answered for the first time.
(C) **THE BILL.**  CAGR **+0.17 / +0.22 pp** (the un-traded distance is un-charged), Sharpe -0.0149 /
+0.0009, **MaxDD -2.11 / -2.43 pp**.  `L_DD` is the binding leg on **29 of 29** sub-50bps 4b FAILs across all
224 rows, and B136's `lam = 0.40` DD margin is **0.71 pp at 10 bps and 0.34 pp at 50 bps** against the
-20.23% cap.  That thinness is why this is filed and not adopted.
(D) **RULE 8 ENDORSES DAMPING AND DOES NOT PICK THIS `lam`.**  32 IS-only picks (<= 2016-12-31, 2017-2026
read once): damped in **25 of 32**, beat SPY OOS **32 of 32**, beat the undamped book OOS **19 of 32**,
panels agree on (lam, gross) in **10 of 16** cells — but the pick distribution is `lam=0.10` **19**,
`lam=1.00` 7, `lam=0.85` 3, `lam=0.70` 1, `lam=0.25` 2 and **`lam=0.40` ZERO**, and `lam=0.10` fails
full-sample 4b on B136.  The filed `lam` is NOT IS-reachable; its only defence is the PLATEAU (every `lam` in
[0.40, 1.00] keeps joint both-panel 4b at 0/10/25 bps), and the record must quote it as a turnover constraint
chosen inside a flat region, never as an optimum.
(E) **PUBLISHED KILLS AND COUNTS: 4b 96 of 224, 4a 0 of 224** (by rung 27 / 27 / 27 / 15 of 56 — damping is
what holds the 50 bps column up); only **2 of 32** rule-8 picks beat live RULES v2's OOS Sharpe, so no claim
is made that this book beats the live book.

**RESIDUE, not a rules change (rule 6; RULES.md, PROTOCOL.md, scan.py, bot.py and baseline.py untouched).**
(1) The KEEP memo is FILED, NOT ADOPTED, with exact RULES wording for clause 4 (trade 40% of the distance to
`min(0.75 / N_in, 0.02)` of NAV each week, residual in SHY): adopting it is a THIRD simultaneous change on
top of CAP2's own two and needs >= 8 weeks of live tracking under PLAN Tier 3.
(2) **A CORRECTION THE RECORD SHOULD CARRY (G10):** measured on this tape, this weekly cadence and the same
`sum|dw|` convention as every book in the run, the LIVE RULES v2 book runs **2.79x/yr (U56) / 3.03x (B136)**,
NOT the **1.77x** quoted since idea 2322.  "Cut the candidate's turnover toward the live book" is therefore a
smaller gap than published, and `lam = 0.40` already sits BELOW the live rate on U56 (2.34x < 2.79x).
(3) **THE DEVICE'S OWN COST IS MEASURED, NOT ASSUMED.**  A gated-OUT name is only ever sold fractionally, so
post-trade stub NAV runs 1.84% (U56) / 2.52% (B136) at `lam = 0.40`, held-set fidelity falls to 76.1%, mean
names held RISES 37.6 -> 50.7 and 92.3 -> 125.1, and max per-name weight moves only 2.74% -> 2.83%: the stub
DILUTES and does not undo what the 2% cap exists to do.  The DAILY stub at `lam = 1.00` (0.63% / 0.92%) is
pure weekly-cadence drift and is published separately so the two are never conflated.
(4) SURVIVORSHIP (rule 9): U56 / B136 are current-constituent lists held from 2008, so absolute 4b levels are
optimistic; the damped-vs-undamped contrast is same-tape, same-day, same-gross and first-order immune, but
`L_CAGR` is an ABSOLUTE bar and is the most contaminated reading in the run.

## 2026-09-23 — lane B run 42, idea 2412 (CLOSED, no rules change)

**IDEA 2412 (is the damper's bill ASYMMETRIC — does SLOW-IN / FAST-OUT keep the turnover cut and restore
the held set?) — ANSWERED = NO AS FILED, YES AS A DOMINANCE. KILL as a turnover device; an AMENDMENT
memo is filed against idea 2391's clause 4.**  Run 39's damper shrinks EVERY trade with one fraction, so
a name the 200d band gates OUT decays as `(1 - lam)^k` and never reaches zero (post-trade stub 1.84% /
2.52% of NAV, held-set fidelity 76.1%, mean names held 37.6 -> 50.7).  Two dials — `lam_in` {1.00, 0.85,
0.70, 0.55, 0.40, 0.25, 0.10} and the exit rule E {SYM (run 39's book), FASTEXIT (`lam_out` = 1.00 for
band-gated-OUT names), FASTDOWN (`lam_out` = 1.00 for any reduction)} — over 2 books x 2 panels x 2 gross
x 4 cost rungs = 672 published rows.  Gross was FIXED at the live 0.75 for every selection and verdict;
gross 1.00 is published beside it.  21 gates, 0 failures: `lam_in` = 1.00 is bit-identical to
`engine.backtest` under ALL THREE exit rules (max|d| < 1e-12), and ideas 2336 / 2300-2332 / 2391's three
committed headlines all reproduce to < 1e-3.

(A) **THE KILL IS THE FILING'S OWN PREMISE.**  The idea argued exits are a MINORITY of a long-only book's
turnover and so are cheap to un-damp.  Measured: the buy/sell split is **exactly 50% SELL at every
`lam_in`, every exit rule, every book and both panels** (U56/CAP2 1.36B/1.35S; B136/CAND 2.37B/2.39S) —
a book held to `gross / N_in` must buy what it sells.  Un-damping the exit therefore returns roughly half
the cut by construction: U56/CAP2 **3.51 -> 2.34x/yr (SYM, -33.2%) but only 3.51 -> 2.81x (FASTEXIT,
-19.8%)**; B136 4.68 -> 2.97x vs 4.68 -> 3.68x.  And the rung that made run 39's case is lost: **SYM
`lam` = 0.40 is the ONLY row in the whole CAP2 grid with joint both-panel 4b at 50 bps; no FASTEXIT or
FASTDOWN row reaches it.**  4a is **0 of 672**.
(B) **THE DOMINANCE IS REAL AND IS THE RESULT WORTH KEEPING.**  At every matched `lam_in` < 1, on both
panels and both books — **56 of 56 matched pairs** — FASTEXIT minus SYM is positive on Sharpe, OOS
Sharpe, MaxDD, held-set fidelity and stub.  U56/CAP2 at `lam_in` = 0.40: **dSharpe +0.0354, dMaxDD
+2.96 pp, dOOS_Sharpe +0.0706, dfidelity +23.89 pp (76.1% -> EXACTLY 100%, asserted as gate G13),
dstubNAV -1.78 pp (-> 0, gate G12), dnames -13.1**, paid for with **dCAGR -0.43 pp**.  The headline row:
**11.36% / 1.2891 / -13.96%**, halves 1.2888 / 1.2954, **OOS 12.73% / 1.3797** — a SHALLOWER drawdown and
a HIGHER OOS Sharpe than the UNDAMPED candidate itself (-14.81%, 1.3318).
(C) **IT RELIEVES EXACTLY THE LEG THAT BINDS.**  `L_DD` is the binding leg on **57 of 67** 4b FAILs at
10 bps (`L_CAGR` 10; `L_H1`/`L_H2`/`L_OOS` 0), confirming run 39's diagnosis from an independent grid.
The DD margin against the 0.60 x SPY cap widens **U56 +3.31 -> +6.27 pp and B136 +0.71 -> +4.08 pp** —
B136's 0.71 pp thinness was the stated reason run 39 filed rather than adopted.  At 50 bps the mix flips
to `L_CAGR` 69 / `L_DD` 61 / `L_H2` 32: cost, not drawdown, is what kills that column.
(D) **RULE 8 DOES NOT ENDORSE THE ASYMMETRIC RULE.**  32 IS-only picks (<= 2016-12-31, 2017-2026 read
once) land **SYM 24 / FASTEXIT 8 / FASTDOWN 0**, all eight FASTEXIT picks coming from C_ISCALMAR and none
from C_ISSHARPE; `lam_in` distribution 1.00:2 / 0.85:3 / 0.70:7 / 0.55:0 / 0.40:0 / 0.25:2 / 0.10:18, so
**`lam_in` = 0.40 is again NOT IS-reachable (0 of 32)**, exactly as in run 39.  32 of 32 beat SPY OOS,
24 of 32 the undamped book, 20 of 32 run 39's SYM 0.40, but only **2 of 32 beat live RULES v2's OOS
Sharpe**, so no claim is made that this book beats the live book.  The amendment below is therefore filed
on DOMINANCE (a same-`lam_in`, same-tape contrast), never on an IS pick.

**RESIDUE, not a rules change (rule 6; RULES.md, PROTOCOL.md, scan.py, bot.py and baseline.py untouched).**
(1) The AMENDMENT memo carries exact RULES wording for idea 2391's clause 4 and applies ONLY IF that
damper is ever adopted: *a name the 200d +/-3% band gates OUT is EXEMPT from the damper and is sold in
FULL at that week's rebalance; the damper applies to purchases and to re-sizings of names the band still
holds, and never delays an exit.*  It is a SAFETY clause, not a return claim, and it is not a candidate
in its own right.
(2) **THE RECORD'S 50/50 BUY-SELL FACT SHOULD BE CARRIED FORWARD:** any future turnover device on this
family that argues from "exits are the cheap half" is arguing from a premise this run measured and
falsified.  Half of every turn is a sale, at every dial.
(3) Live RULES v2 turnover re-measured here on the same tape, cadence and `sum|dw|` convention:
**2.79x/yr (U56) / 3.03x (B136)** — run 39's correction (2) reproduces exactly; the record's older 1.77x
is again not reproduced.
(4) SURVIVORSHIP (rule 9): U56 / B136 are current-constituent lists held from 2008, so absolute 4b levels
are optimistic.  The FASTEXIT-vs-SYM contrast is same-tape, same-day, same-gross, same-`lam_in` and is
first-order immune; `L_CAGR` is an ABSOLUTE bar and is the most contaminated reading in the run.

## 2026-09-23 (lane cloud, run 44) — two KILLs, no rule change
- **idea 2395, volatility-scaled cost model — ANSWERED = NO / KILL as a re-pricing device, CONFIRM of the record.**
  With `k` pinned so the scaled model spends exactly the flat rung's total bill, the highest 4b-passing rung is
  identical at p = 0.0/0.5/1.0/1.5 in 16 of 16 (panel, book, gross) cells and 0 of 192 scaled rows flip their 4b
  verdict. SHY's share of the bill collapses 22.87% -> 0.25% while max |dSharpe| is 0.0070. The record's "dies at
  50 bps" verdicts are statements about the LEVEL, not the convention. Rule 8: 192/192 picks beat SPY OOS under
  every cost model, 0 verdict flips. 384 rows, 14/14 gates.
- **idea 2408, calendar tranching — ANSWERED = NO / KILL as a turnover device.** The rota's structural claim is
  true (traded-name stub exactly 0 at every one of 104 books) and buys nothing: book-level stale-OUT NAV runs
  0.76/2.00/3.90% at k=2/4/8. Scale-free, the rota saves a median 0.282 turnover-x/yr per pp of MaxDD given up
  against the damper's 0.769, and loses Sharpe (-0.0074) where the damper gains (+0.0050). G5 FAILED and is
  reported: on the uncapped U56 book k=2 costs MORE turnover than k=1. Joint both-panel 4b k=8: 0 of 64. Rule 8
  sends 27 of 64 in-sample picks to k=8, the single worst 4b setting. 544 rows, 14/15 gates.
- **Queue hygiene:** ideas 2373 and 2381 had run and closed earlier today but were never marked in '## Open'; their
  markers were added this run so a positional eligibility descent cannot re-run them. Nothing was deleted.
- No change to RULES.md, scan.py, bot.py or baseline.py. The standing 4b candidate and its blockers are unchanged.

## 2026-09-23 (lane cloud, run 46) — idea 2415 KILL, no rule change
- **idea 2415, per-name trailing-peak stop on the capped candidate — ANSWERED = NO / KILL.** The record's first
  PER-NAME, TIME-SERIES device against the binding `L_DD` leg behaves exactly like the CROSS-SECTIONAL dials it was
  filed to escape. Over all 480 stopped cells against their own `q = INF` anchor (same panel, book, gross, `H`, rung):
  **dCAGR > 0 in 0 of 480, dSharpe > 0 in 10 of 480, dOOS_Sharpe > 0 in 18 of 480**; median exchange rate 1.12 pp of
  CAGR per pp of drawdown, with 4 of 58 resolvable live-gross cells making drawdown WORSE. There is no middle setting:
  at `q` = 0.30 the stop moves U56/CAP2 MaxDD by **exactly 0.00 pp** while costing 0.80 pp of CAGR (it never fires
  inside the drawdown-making episode), and by the time it does bite (`q` = 0.10, MaxDD -14.81% -> -9.11%) the 4b CAGR
  margin has gone +0.96 pp -> -5.40 pp and `L_CAGR` fails. It also NARROWS cost-reach — at 25 bps and the live gross
  `q` = INF passes 12 of 12 and every stopped rung passes 0 of 12 bar `q` = 0.30 at 2 of 12 — and it is not a turnover
  device (3.51 -> 3.50x/yr at the passing end). **Rule 8 is the independent kill:** both dials fitted on <= 2016-12-31
  only, 2017-2026 read ONCE, 64 picks; the IS chooser takes a stopped book in **46 of 64** and **0 of those 46 beat
  their own cell's `q` = INF anchor out of sample** (median dOOS_Sharpe -0.0585). 576 rows, **14 of 14 gates**, with
  `q` = INF bit-identical (max|d| 1.4e-17) to an independent CAP2 construction through `engine.backtest`.
- **Carry forward:** the per-name/time-series family is now priced and lands where the cross-sectional family landed.
  `L_DD` on this book is not reachable by REMOVING exposure of any shape, because every removal device pays `L_CAGR`
  faster than it buys `L_DD`. `H` is the weaker dial but not free: a 252d peak is worse than a 63d one at every fixed
  `q`, on both panels and both books, because it keeps a name stopped through the recovery it would have been paid for.
- No change to RULES.md, PROTOCOL.md, scan.py, bot.py or baseline.py. The standing 4b candidate and its blockers are unchanged.

## 2026-09-23 (lane cloud, run 46, second idea) — idea 2435, two candidates recorded, neither recommended, no rule change
- **idea 2435, ETF-member attribution on the capped candidate — ANSWERED = YES, AND THE SIGN IS THE OPPOSITE OF THE
  PREMISE.** The idea was filed on the suspicion that a book permitted to hold SPY answers "does it beat SPY" by
  construction. Measured: the committed U56 book does park **41.2% of NAV in ETFs** (SPY itself only 1.42%; B136
  18.4%), but those members are a **DRAG, not the carrier**. Over all 192 exclusion cells against their own NONE
  anchor (same panel, book, convention, gross, rung): **dSharpe > 0 in 192 of 192, dOOS_Sharpe > 0 in 192 of 192**,
  dMaxDD shallower in 168 of 192. **Rule 8: 0 of 64 IS-only picks land on NONE, 64 of 64 beat their own NONE anchor
  out of sample, 53 of 64 beat the live RULES v2 book.** 256 rows, 12 of 12 gates, NONE bit-identical under both
  conventions to an independent `engine.backtest` construction.
- **TWO KEEP-CANDIDATES RECORDED, NEITHER RECOMMENDED** (memo: `research/backtests/2026-09-23_etf-member-attribution_MEMO.md`,
  which carries the exact RULES wording for the 4a one). **A (path 4a, U56 only):** `CAP2` + `NOEQETF`, g = 0.75 —
  9.24% / 1.5728 / -8.08%, halves 1.6271 / 1.5606, OOS 10.62% / 1.6284, turnover **2.44x/yr**; better than live
  RULES v2 (8.65% / 1.2052 / -12.05%, 2.79x/yr) on CAGR, Sharpe, both halves, MaxDD AND turnover, with 4a holding at
  0/10/25/50 bps. **B (path 4b, joint both-panel at 0/10/25 bps):** `CAND` + `NOEQETF`, g = 0.75 — U56
  15.52% / 1.4628 / -14.92%, OOS 16.99% / 1.4743; B136 12.65% / 1.1558 / -17.38%.
- **WHY NEITHER IS ADOPTED — rule 9 is decisive here and is stated, not buried.** The tranche stripped away, index
  funds, is the ONE part of these panels that is not survivorship-selected, so excluding it mechanically raises the
  NAV share of a current-constituent stock list held from 2008: the measured gain runs in exactly the bias's
  direction and the committed caches cannot separate them. The reductio is published: U56 / CAND / STOCKS reads
  21.90% CAGR from twenty current mega-caps. Candidate B also makes the family's one stated adoption blocker WORSE
  (turnover 4.18x/yr vs 3.51x), and Candidate A runs a 59% SHY sleeve and is not confirmed on B136 (4a 0 of 8).
  The claim that needs no point-in-time panel to be true is the negative one: **the ETF sleeve does not carry the
  4b pass; it costs Sharpe in 192 of 192 cells.**
- **Mechanism located by the two conventions:** DEGROSS shows the equity-ETF sleeve was contributing return AND more
  than its share of variance (U56/CAP2 dCAGR -1.10/-3.19/-3.53 pp against dSharpe +0.0992/+0.3503/+0.3880); RESPREAD
  recovers the CAGR on the uncapped book but not the capped one, because a 2% ABSOLUTE cap cannot re-spread over a
  21-name eligible set (mean SHY 34.4% -> 58.9% -> 72.1%). **The cap, not the exclusion, is what turns Candidate A
  into a cash fund**, and that is its single failing 4b leg.
- No change to RULES.md, PROTOCOL.md, scan.py, bot.py or baseline.py (rule 6). The live book is unchanged.

## 2026-09-23 (lane C, run 48) — idea 2427 KILL as a tuning dial / CONFIRM of the committed gate, no rule change
- **idea 2427, the 200d MA LOOKBACK itself walked on the capped candidate — ANSWERED = YES IT MOVES, AND EVERY
  DIRECTION IS DOWNHILL.** The last untouched dial of RULES v2 clause 2 (idea 2343 moved the band WIDTH, idea 2383
  split its two EDGES; the LOOKBACK `L` had never been priced on this family). Walking `L` in {100, 150, 200, 250,
  300} x gross {0.75, 1.00} on both panels and both books, Sharpe is **SINGLE-PEAKED at the committed `L = 200`**:
  the headline cell (U56/CAP2/g0.75/10 bps) reads CAGR **9.67 / 11.00 / 11.62 / 11.57 / 11.27%**, Sharpe **1.0998 /
  1.2281 / 1.2687 / 1.2453 / 1.1811**, OOS Sharpe **1.1314 / 1.2412 / 1.3318 / 1.2893 / 1.2464**, turnover **5.34 /
  4.14 / 3.51 / 3.19 / 3.04x/yr**. `dSharpe@10 <= 0` at every `L != 200` on both U56 books.
- **The short end is CHURN, not signal.** L=100 vs L=200 costs **+52.4 / +58.3 / +48.7 / +48.0%** of turnover for
  **-1.96 / -1.05 / -0.84 / -0.50 pp** of CAGR at 10 bps and **-0.2004 / -0.2506 / -0.1312 / -0.1397** of OOS Sharpe,
  with MaxDD worse in 3 of 4; the penalty GROWS with the rung (-1.76 -> -2.72 pp over 0 -> 50 bps). The long end buys
  only ~13-18% of turnover and is Sharpe-negative in 7 of 8 readings. The single cell where any `L != 200` improves
  both Sharpe and OOS Sharpe is **B136/CAP2 at L=250 (+0.0150 / +0.0213)**, and that same setting LOSES on U56
  (-0.0233 / -0.0426): no one `L` beats 200 on both panels.
- **RULE 8 IS THE VERDICT AND IT IS NEGATIVE.** 32 IS-only picks (2 choosers x 2 panels x 2 books x 4 rungs, fitted
  on <= 2016-12-31, 2017-2026 read once) land on L=200 only **5 of 32** (distribution L100 3 / L150 **19** / L200 5 /
  L250 3 / L300 2), beat the committed gate's OOS Sharpe in **3 of 32**, and average **1.0691 OOS Sharpe against the
  committed 1.1435 (-0.0744)**. An operator who had walked this dial in-sample would have moved to L=150 and given up
  OOS Sharpe. 31 of 32 still clear SPY OOS (0.8831 / 0.8737) — the book survives the dial; the dial adds nothing.
- **`L_DD` is the binding leg on every 4b failure at every rung and every `L`** (17 / 17 / 19 / 21 of the fails at
  0 / 10 / 25 / 50 bps), so the lookback does not touch the leg that blocks adoption. **4a is 0 of 320** at every `L`,
  consistent with idea 2326's 0-of-180 and idea 2431's 0-of-808.
- **G11 FAILED AND IS PUBLISHED.** Every row was priced on BOTH the committed window (cache row 260, where an L=300
  mean does not exist for its first **39** in-window rows) and a fully-warmed window (row 360), so the short end
  could not be handed a head start. **6 of 160 cells flip their 4b verdict**, 5 of the 6 at the 50 bps rung and 4 of
  the 6 flipping toward a pass; mean |dSharpe| **0.0187**, mean dCAGR **+0.09 pp**, and the headline cell does not
  flip at any rung. The ladder's shape and this run's verdict are window-invariant.
- Breadth rises monotonically with `L` (U56 35.66 -> 38.32 names, B136 87.12 -> 95.25) while turnover falls
  monotonically (8 of 8 cells): a longer mean holds MORE names for LESS trading. 320 rows, **16 of 17 gates**; G1
  asserts `band_state_L(200)` is bit-identical to `baseline.band_state` (0 of 263,760 and 0 of 640,288 cells differ),
  G2/G3 reproduce the committed CAP2 and CAND headlines to 4e-5 and 3e-6, G5 cost linearity exact.
- **No new KEEP-candidate.** The standing 4b candidate, its `L_DD` blocker and its turnover blocker are unchanged, and
  the committed `L = 200` is confirmed as the right default rather than an unexamined inheritance.
- No change to RULES.md, scan.py, bot.py or baseline.py.

## 2026-09-23 (lane cloud, run 49) — idea 2423 ANSWERED: the 4b margin is the RISK BOOK, not the sweep; no rule change
- **idea 2423, the SWEEP INSTRUMENT priced as a CHOICE for the first time.** The standing candidate parks its
  whole un-invested residual in SHY at phi = 1.00 — a residual that averages **32.8% of NAV on U56/CAP2 and
  peaks at 90.0%**, and is largest exactly on the days that set `MaxDD`. Re-priced with the residual in
  {**ZERO** (un-remunerated cash, the pessimal bound), SHY (committed), IEF, TLT, LQD, TIP} x gross {0.75, 1.00}
  on both panels, both books, four rungs and two conventions (INCL = the committed panel; EXCL = the five
  fixed-income ETFs removed from the risk sleeve so the sweep leg is isolated). 384 rows, **13 of 13 gates**.
- **THE ANSWER IS (b): THE RISK BOOK CARRIES IT.** U56/CAP2/INCL/g0.75/10 bps with a **ZERO** sweep reads
  **11.30% / 1.2343 / -15.18%, OOS 12.33% / 1.2914 — and PASSES 4b** (SPY 15.23% / 0.8897 / -33.72%, OOS 0.8831),
  against the committed SHY cell's 11.62% / 1.2687 / -14.81%, OOS 12.77% / 1.3318. **The entire sweep leg is
  worth +0.33 pp of CAGR and +0.0343 of Sharpe** and contributes 3.17% of total return. The candidate is not a
  disguised bond fund, and the honest number to ship owes nothing to a bond market.
- **DURATION AND CREDIT DESTROY THE PASS.** 4b over 64 rows per instrument: ZERO **26** / SHY **28** / IEF **30**
  / TIP **19** / TLT **1** / LQD **0**, and `L_DD` binds on **63 of 64** TLT failures and **64 of 64** LQD ones.
  At the headline cell, dMaxDD against the same book's own ZERO row is +0.37 (SHY) / -2.23 (IEF) / -3.05 (TIP)
  / -9.18 (LQD) / **-14.41 pp (TLT)**: reaching for yield buys CAGR (+1.54 pp on LQD) and pays in exactly the leg
  that already blocks adoption.
- **RULE 8 IS THE VERDICT AND IT IS NEGATIVE FOR THE DIAL.** 64 IS-only picks (2 panels x 2 conv x 2 books x
  4 rungs x 2 choosers, fitted on <= 2016-12-31, 2017-2026 read once) land on **IEF 25 / TLT 20 / TIP 11 /
  LQD 8 / SHY 0 / ZERO 0** — the in-sample operator reaches for duration every single time — and average
  **1.0922 OOS Sharpe against the committed 1.1383 (-0.0461)**, beating it in only 3 of 64. 62 of 64 still clear
  SPY OOS: the book survives the dial; the dial adds nothing. The committed SHY is confirmed as the right
  default rather than an unexamined inheritance.
- **THE PESSIMAL BOOK IS ALSO THE CHEAPER ONE.** The sweep leg is itself traded, so removing it removes turnover
  the book never needed: U56/CAP2 **2.72x/yr vs 3.51x (-22.4%)**, B136/CAP2 4.31 vs 4.68, U56/CAND 4.31 vs 4.39,
  B136/CAND 4.80 vs 4.91 — against the live book's 1.77x. The candidate's single stated adoption blocker is
  22% smaller in the ZERO construction, and still 1.54x the live book, so it is reduced and not solved.
- **One 4b KEEP-candidate filed, not adopted** (the ZERO-sweep variant of the standing candidate; memo on disk
  with exact RULES wording). 4a **0 of 384**, consistent with 2326's 0-of-180, 2427's 0-of-320, 2431's 0-of-808.
- No change to RULES.md, PROTOCOL.md, scan.py, bot.py or baseline.py (rule 6). The live book is unchanged.

## 2026-09-23 (lane cloud, run 49) — idea 2447 KILL of the admission-side turnover device, no rule change
- **idea 2447, the FIRST device this record has ever aimed at ADMISSION rather than exit or re-size.** The
  candidate's four killed turnover devices (no-trade band 2328, minimum hold 2351, partial-adjustment damper
  2391/2404, calendar rota 2408) all act after a name is already held. This one refuses a name up front:
  count its 200d band-state flips over the trailing `W` sessions and hold nothing with `k` or more. `k = INF`
  is the committed book EXACTLY (G3, max|d| 5e-5 against both published headlines). Dials: `k` in
  {INF, 6, 4, 3, 2} x gross {0.75, 1.00}; conventions W in {252 headline, 504}; 320 rows, **13 of 13 gates**.
- **THE PRIOR WAS STATED BEFORE COMPUTE AND IT HELD.** Idea 1745 KILLED the reading that a name's own
  200d-crossing rate predicts the band's return cost, so the expectation was LESS TURNOVER AND NO GAIN.
  Turnover falls in **256 of 256** (k vs its own INF row) — the device does what it says — but CAGR falls in
  **246 of 256**, Sharpe in **229 of 256** and OOS Sharpe in **189 of 256**. Mean dCAGR at k = 6 / 4 / 3 / 2:
  **-1.42 / -2.47 / -3.72 / -6.08 pp**; mean dSharpe **-0.0680 / -0.1017 / -0.1795 / -0.3411**.
- **THE EXCHANGE RATE IS THE WHOLE ANSWER: ~0.1 pp OF CAGR PER 1% OF TURNOVER SAVED.** At 10 bps / W252 /
  gross 0.75, U56-CAP2 gives up **-0.106 / -0.114 / -0.153 / -0.132 pp** of CAGR per 1% of turnover bought back,
  B136-CAP2 -0.105 / -0.060 / -0.058 / -0.088. One cell of 16 is positive (B136-CAND k=2, +0.029) and it does
  not reproduce on U56 (-0.101). Turnover only reaches the live book's **1.77x** at k=2 on U56-CAP2 (**1.99x**),
  where CAGR has already fallen from **11.62% to 5.92%** and Sharpe from 1.2687 to 1.0295 — the cheapest cell
  is the one that has stopped being an equity book.
- **IT TRADES THE DD LEG FOR THE CAGR LEG, WHICH IS THE WRONG TRADE.** `dMaxDD > 0` (shallower) in **236 of
  256**, so the filter really does cut drawdown; but the binding leg on the 4b failures migrates from `L_DD`
  (24 / 21 / 12 / 16 / 28 at k = INF / 6 / 4 / 3 / 2) to `L_CAGR` (8 / 25 / 36 / 42 / 50), and 4b passes
  collapse **32 / 19 / 15 / 8 / 5 of 64**; joint both-panel 4b **12 / 6 / 5 / 3 / 2 of 32**.
- **RULE 8 REFUSES THE DIAL BY ITSELF.** 64 IS-only picks (2 panels x 2 windows x 2 books x 4 rungs x 2
  choosers, fitted on <= 2016-12-31, 2017-2026 read once) land on **k = INF in 50 of 64** and average
  **1.1470 OOS Sharpe against the committed 1.1435 (+0.0035)**, beating it in 5 of 64, at 4.29x turnover
  against the committed 4.37x. 64 of 64 still clear SPY OOS: the book survives the dial; the dial buys
  ~2% of turnover and 0.003 of Sharpe. The unfiltered admission rule is confirmed as the right default.
- **THE CONVENTION IS PUBLISHED, NOT SELECTED ON, AND IT MATTERS:** W252 passes 4b in **53 of 160** against
  W504's **26 of 160** — a longer flip window refuses more names for longer and is strictly worse. 4a is
  **0 of 320**, consistent with 2326's 0-of-180, 2423's 0-of-384, 2427's 0-of-320 and 2431's 0-of-808.
- **No new KEEP-candidate.** The standing 4b candidate, its `L_DD` leg and its 3.51x turnover blocker are
  unchanged; the admission side is now closed alongside the exit and re-size sides.
- No change to RULES.md, PROTOCOL.md, scan.py, bot.py or baseline.py (rule 6). The live book is unchanged.

## 2026-09-23 (lane B, run 50) — idea 2457 KILL of the fixed per-name notional, by identity; no rule change
- **idea 2457 aimed at the ONE part of the turnover bill no device had touched: the re-size TRIGGER.**
  The record's five killed devices — admission (2447), exit (2351, 2328), re-size magnitude (2391 /
  2404 damper, 2408 rota) — all refuse a trade the signal asked for, and all were measured at
  ~0.1 pp of CAGR per 1% of turnover saved. The filed hypothesis: the candidate's SHARED denominator
  `N_in(t)` moves weekly, so every held name is re-priced even when nothing about it changed, and
  replacing it with a CONSTANT per-name notional `w*` would cut that churn for nothing. Dials:
  `w*` in {0.0125, 0.0150, 0.0200, 0.0250, 0.0300} x gross ceiling {0.75, 1.00}; FLOAT (the committed
  `min(g/N_in, 2%)` book) carried as a labelled comparand arm. 192 rows, **15 of 15 gates**.
- **THE HYPOTHESIS IS REFUTED BY AN IDENTITY, NOT BY A CLOSE CALL.** `min(0.75/N, 2%)` and
  `2% x min(1, 0.75/(2% x N))` are the same function: **G11 reads max|d| 3.5e-18 on BOTH panels.**
  The live candidate ALREADY IS a fixed 2% per-name notional, scaled only by the no-leverage
  ceiling, which binds on **70.3% of scored days** on U56. The `FIX0.0200 / g0.75` arm is bit-equal
  to FLOAT at every rung (dTurnover +0.0%, dCAGR +0.00%, dSharpe 0.0000). There is no denominator
  churn to harvest, and the 2% cap — filed by idea 2322 as a concentration control — turns out to
  be doing the sizing job this idea proposed to give it.
- **WHAT THE DIAL ACTUALLY IS: AN EXPOSURE DIAL.** G7 confirms every arm holds the IDENTICAL name
  set on every day (0 differing cells over 12 weight paths), so the only thing `w*` moves is gross.
  CAGR per unit of realised risk gross across w* = FLOAT / 0.0125 / 0.0150 / 0.0200 / 0.0250 /
  0.0300: **U56 17.29 / 17.48 / 17.06 / 17.29 / 17.14 / 17.10%**, **B136 16.07 / 15.90 / 16.05 /
  16.07 / 16.08 / 16.04%**; turnover per unit of risk gross **5.22 / 5.24 / 5.21 / 5.22 / 5.43 /
  5.57** and **6.35 / 6.12 / 6.23 / 6.35 / 6.42 / 6.45**. Both ratios move under 2% while risk gross
  moves 0.481 -> 0.711. Raw turnover DOES fall (U56 3.51x -> 2.52x, -28.2% at w*=0.0125) at
  **-0.114 / -0.125 pp of CAGR per 1% saved** — the same exchange rate the five killed devices paid.
- **RULE 8 REFUSES THE DIAL.** 32 IS-only picks (2 panels x 2 sweeps x 4 rungs x 2 choosers, fitted
  on <= 2016-12-31, 2017-2026 read once) land on **FLOAT in 17 of 32** and average **1.1555 OOS
  Sharpe against the committed cell's 1.1489 (+0.0066)** at **4.07x turnover vs the committed
  3.80x** — the in-sample operator pays MORE turnover for 0.007 of Sharpe. 32 of 32 clear SPY's OOS
  Sharpe; only 11 of 32 clear the live book's.
- **ONE 4a KEEP-CANDIDATE, FILED AND NOT ADOPTED — AND IT IS THE FIRST 4a PASS IN FIVE RUNS** (2326
  0/180, 2423 0/384, 2427 0/320, 2431 0/808, 2447 0/320). `FIX w* = 0.0125` on U56: **8.40% /
  1.2946 / -10.43%**, halves **1.3076 / 1.2947** against live RULES v2's 1.2262 / 1.1897, OOS
  9.56% / 1.3808, turnover **2.52x** (1.60x under a ZERO sweep, BELOW the live book's 1.77x); 10 of
  192 rows, at 0 / 10 / 25 bps under both sweeps. It fails 4b on **`L_CAGR` alone** (8.40% against
  the 10.66% floor, -2.26 pp), rule 8 picks it in **0 of 8** U56 cells, and it carries **0 of 16**
  joint both-panel 4b. Memo on disk with exact RULES wording. **Recommendation: do not adopt** — a
  4a pass bought by holding less is a gross decision, not a rule change, and is strictly dominated
  by lowering G on the committed rule, which needs no new clause.
- **4b 83 of 192; 4a 10 of 192** — the first non-zero 4a count in this stretch, and it comes from
  de-grossing rather than from a device. The sweep convention is published, not selected on:
  SHY 42/96 vs ZERO 41/96. Gross 0.75 59/96 vs gross 1.00 24/96.
- No change to RULES.md, PROTOCOL.md, scan.py, bot.py or baseline.py (rule 6). The live book is
  unchanged, and so are the standing candidate's `L_DD` leg and its 3.51x turnover blocker.

## 2026-09-23 — idea 2463 (lane C, run 54): the candidate family's CAGR-per-turnover FRONTIER
- **idea 2463 put the record's eleven closed turnover devices on ONE axis for the first time.**
  Nine of them — DRIFT (2328), PARTIAL (2391/2404), HOLD (2351), ROTA (2408), WIDTH (2467),
  BANDW (2343/2318), AGE (2439), WHIP (2447) and the null device SCALE (2443/2457) — were
  re-implemented inside a single engine on a single object (idea 2322's CAP2), each forced
  through an IDENTITY rung gated bit-identical to the committed book (**0.000e+00 on all nine**).
  38 (device, strength) points x 2 gross x 2 panels x 4 cost rungs = **608 rows, 25 of 25 gates**.
- **THE RECORD'S EXCHANGE RATE IS REFUTED AS A TURNOVER RATE.** Pooled median pp of CAGR per 1%
  of turnover saved: **SCALE -0.115, WHIP -0.112, WIDTH -0.195, AGE -0.064** against
  **PARTIAL +0.005, ROTA +0.008, BANDW +0.009, DRIFT +0.020, HOLD +0.085**. The split is by
  EXPOSURE, not by device: every device quoted near the record's `-0.10` cuts turnover by
  HOLDING LESS (mean risk gross 0.656 -> 0.263 at SCALE@0.40, 0.080 at WIDTH@4), and every
  device that leaves risk gross alone cuts turnover for nothing or for a gain. **The eleven
  closed devices were each priced against a rate that belongs to de-grossing, not to trading.**
- **IDEA 2431's ADOPTION BAR IS FREE.** The bar (3.51x -> 2.42x, -31.0%, at unchanged returns)
  is cleared by **44 of 152 points, 30 of them at dCAGR >= 0**; on the EXPOSURE-NEUTRAL subset
  (risk gross within +/-2% of the committed book) it is cleared by **25 of 85 points and dCAGR
  is >= 0 in 25 of 25**. Frontier holders at the bar: U56 g0.75 ROTA@6 +1.02 pp at -43.5%,
  B136 g0.75 BANDW@0.12 +1.45 pp at -54.9%.
- **ONE 4b KEEP-CANDIDATE, FILED AND NOT ADOPTED: CAP2 with the 200d band widened 0.03 -> 0.08.**
  U56 g0.75 10 bps **11.76% / 1.2168 / -17.16%**, halves 1.3087 / 1.1504, OOS **12.60% / 1.2318**,
  turnover **2.20x (-37.4%)**; B136 **12.56% / 1.1512 / -18.08%**, OOS 12.27% / 1.1070, **2.70x
  (-42.2%)**. 4b legs `11111` on BOTH panels at **0 / 10 / 25 and 50 bps** — the undamped
  candidate FAILS 4b at 50 bps on both (U56 `L_CAGR`; B136 `L_H2` + `L_CAGR`). Exposure, breadth
  and concentration are unmoved (risk gross 0.656 -> 0.659, names 37.56 -> 36.63, max weight
  2.74% -> 2.62%). It is ONE constant in the live clause 2, not a new clause. **Recommendation:
  do not adopt this week** — rule 8 never picks the rung (below), MaxDD gives up 2.35 pp, and
  rule 6 reserves the change for a Sunday review.
- **RULE 8 REFUSES THE RUNG AND EXPOSES THE SHARPE CHOOSERS.** 48 IS-only picks (<= 2016-12-31,
  2017-2026 read once): **0 of 48 land on the undamped book**; distribution **WIDTH 31, BANDW 9,
  DRIFT 8**, everything else 0. `C_ISSHARPE` / `C_ISCALMAR` average OOS Sharpe 1.4108 / 1.3343
  against the undamped 1.1497 but OOS CAGR **5.10% / 4.96%** against 12.79% — they buy Sharpe by
  shrinking the book to 4-8 names. The pre-stated adoption chooser `C_ISADOPT` reads OOS
  **14.45% / 1.1566** against 12.79% / 1.1497: **+1.66 pp of CAGR for +0.007 of Sharpe**, 9 of 16
  beating the undamped book. All 48 beat SPY's OOS Sharpe; 25 of 48 beat the live book's.
- **THE ROTA HOLDER IS PART PHASE ARTEFACT AND THE RUN SAYS SO.** All 56 (panel, k, phase) rota
  books were re-priced (gate G7): U56 ROTA@13 family **median +0.20%** against phase 0's
  published **+0.89%** (85th percentile of its own family, spread 1.94 pp, 4b in 6 of 13 phases);
  B136 median +1.10% vs phase 0 +1.38% (92nd pct, 4b in 1 of 13). The family median stays >= 0 at
  every rung on both panels, so the FRONTIER claim survives the phase check while the ROTA
  headline does not — which is why the filed candidate is the phase-free band, not the rota.
- **CROSS-LANE REPRODUCTION, SAME DAY, INDEPENDENT ENGINES.** G2 idea 2336's CAP2 U56 headline to
  **3.95e-05** (and its 3.51x turnover to 3.5064x); G10 lane B idea 2391's `lam = 0.40` memo on
  BOTH panels to **3.69e-05 / 4.52e-05**; G11 lane B idea 2328's DRIFT d=0.0175 row to **1.63e-03**.
- **A CORRECTION THE RECORD SHOULD CARRY (second lane to measure it today):** on this tape and
  convention the LIVE book runs **2.79x/yr (U56) / 3.03x (B136)**, not the 1.77x quoted since idea
  2322. Idea 2431's 2.42x bar is therefore BELOW the live book's own turnover, and the filed
  candidate at 2.20x / 2.70x trades LESS than the book it would replace.
- No change to RULES.md, PROTOCOL.md, scan.py, bot.py or baseline.py (rule 6). The live book is
  unchanged.

## 2026-09-23 — lane C run 57, idea 2484: the standing 4b candidate under the tape's own short rate
- **THE RECORD'S SHARPE HAS NEVER SUBTRACTED A RISK-FREE RATE, AND THE BOOK IT GRADES IS PAID ONE.**
  The sweep instrument SHY is a PRICED COLUMN of both committed panels, so `run_book`'s residual
  already EARNS the realised short rate every day, while `sharpe()` and `cagr()` subtract nothing
  from the book OR the benchmark. The record's two prior rf runs (idea 406 and the cloud's
  PROTOCOL-amendment run, both 2026-09-10) priced a FLAT 150 / 300 bps credit on the OLD gross
  ladder. This run prices the realised, time-varying rate on the STANDING capped candidate.
- **THE CANDIDATE SURVIVES.** Under the textbook EXCESS numeraire `r - r_SHY`, applied
  SYMMETRICALLY to book, live RULES v2 and SPY, the committed CAP2 cell (cap 2%, g 0.75, weekly,
  10 bps) clears all five 4b legs on BOTH panels: U56 **10.15% / 1.1046 / -16.19%**, halves
  1.1757 / 1.0463, OOS **10.83% / 1.1386** (SPY EXCESS 13.68% / 0.8053, OOS 13.45% / 0.7820);
  B136 **10.34% / 0.9766 / -18.02%**, halves 1.1505 / 0.8162, OOS 9.74% / 0.9231.
- **BUT THE COMMITTED CONVENTION IS A SUBSIDY TO THE DE-GROSSED BOOK, AND THE SIZE WAS PREDICTED
  BEFORE COMPUTE.** The hit is `rf / sigma`: the candidate runs risk gross 0.656 with a **34.4%
  SHY sleeve** at sigma 8.99% against SPY's fully-invested 17.5%. Realised Sharpe loss **-0.1640
  (book) vs -0.0844 (SPY)**, net **-0.0797**, and the book is hit harder in **32 of 32** cells
  (mean -0.0660, worst -0.1047). Predicted-vs-realised corr **+0.9956**. The swing is monotone in
  the cash sleeve: -0.1041 at cap 1.5% (43.7% in SHY), -0.0567 at cap INF (26.9%). All three of
  4b's Sharpe legs are book-minus-SPY, so the most de-grossed books have been graded on a curve.
- **`L_OOS` IS THE LEG THAT BREAKS, AND THE REASON IS IN THE RATE PATH.** SHY paid **0.81%/yr
  across the whole rule-8 IS window and 1.73%/yr out of sample (2.13x)** — the free carry sits in
  exactly the sample rule 8 reads ONCE. Record-wide 4b falls **25 -> 22 of 64**; per-leg
  `L_OOS` **64/64 -> 56/64 (8 pass->fail)**, `L_CAGR` 49 -> 46, and `L_H1` / `L_H2` / `L_DD` flip
  NOTHING. Joint both-panel 4b 9 -> 8 of 32. 4a is **0 -> 0 of 64**: the live book's -12.05%
  MaxDD is unreachable by this family either way, which is why 4b exists.
- **ONE COMMITTED CLAIM DIES: the U56 headline's "survives 25 bps" stamp**, by **0.0038 pp** of
  CAGR (+0.38% -> -0.00% against the 0.70 x SPY floor). Treat 10 bps as the candidate's true cost
  ceiling on U56. B136's 25 bps pass survives (m_CAGR +0.07%), so this is a U56 fact.
- **RULE 8 IS NOT NUMERAIRE-STABLE — 12 OF 16 TRIPLES MOVE.** TOTAL and EXCESS choosers agree on
  **4 of 16** (panel, rung, chooser) triples. Under TOTAL the picks pin to gross 0.75 in 16 of 16;
  under EXCESS they defect to **gross 1.00 in 11 of 16** and abandon the tight cap (0.015: 4 -> 0).
  Their full-sample 4b rate collapses **12/16 -> 3/16** and they beat SPY's OOS Sharpe 16/16 ->
  14/16. The one place the correct numeraire FLATTERS them: they beat the LIVE book's OOS Sharpe
  **5/16 -> 11/16**, because RULES v2 holds even more cash (46.8%) than the candidate. **The sign
  of the bias depends on which book holds more cash, so no committed rule-8 conclusion in this
  record is numeraire-independent.**
- **PROPOSED REPORTING STAMP (not a rule change, for the Sunday review):** every Sharpe and CAGR
  quoted for a book holding a cash or T-bill sleeve should be reported in excess of the sweep
  instrument's own realised return, alongside the total-return figure.
- 128 published rows (2 panels x 2 gross x 4 caps x 4 rungs x 2 numeraires), **12 of 12 gates**,
  incl. reproduction of the committed CAP2 and CAND U56 headlines to **4.98e-05**, a bit-identical
  `baseline.band_state` eligible set, an exact-linearity cost check (3.47e-18) and a replica
  matching `engine.backtest` to 0.000e+00.
- SURVIVORSHIP (rule 9): U56 / B136 are CURRENT constituents held from 2008; `L_CAGR` is the
  contaminated leg. The TOTAL-vs-EXCESS contrast is same-tape, same-weights and first-order immune.
- No change to RULES.md, PROTOCOL.md, scan.py, bot.py or baseline.py (rule 6). The live book is
  unchanged.

## 2026-09-23 — lane C run 60, idea 2495: noise in the decision price itself
- **THE RECORD HAS MOVED THE THRESHOLD EVERY WAY BUT ONE — IT HAD NEVER PERTURBED THE PRICE THE
  THRESHOLD IS READ FROM.** The standing candidate is a threshold rule on one number, the close
  against its own 200d MA. Band width, MA length, Donchian, MA slope and asymmetric entry/exit
  edges all move the THRESHOLD; leave-one-out and random name drops move the PANEL. A close is not
  an exact quantity — the auction print, a second vendor's adjusted close and a different
  back-adjustment convention disagree by basis points — and `band_state` is HYSTERETIC, so a
  spurious close RATCHETS a name into the book instead of washing out on the next bar.
- **DESIGN: DECISION-ONLY PERTURBATION.** `p~ = p x exp(sigma_k z)`, i.i.d. per name-day, seeded,
  k in {0, 10, 25, 50, 100, 200, 400} bps with 8 seeds at every k > 0, driving the band state, the
  eligible set, `N_in` and every weight. **P&L, SPY and the live RULES v2 baseline are earned on
  the TRUE tape at every k** — G7 reads the comparand spread at **0.000e+00 over all 3,136 rows** —
  so anything that moves is a decision movement and nothing else.
- **THE VERDICT IS INVARIANT AT EVERY PLAUSIBLE k. CONFIRM of the standing candidate.** The
  committed U56 CAP2 cell (cap 2%, g 0.75, weekly, 10 bps) passes 4b on **8 of 8 seeds at every k
  out to 200 bps and 7 of 8 at 400**; B136's on 8 of 8 including 400. Across the 25 of 64 cells
  passing 4b at k = 0: 4b survives in **100.0% of (cell x seed) draws at 10 and 25 bps, 99.5% at
  50, 96.0% at 100, 86.5% at 200, 63.5% at 400**; 15 of 25 never flip on any seed and the median
  first-flip k is **300 bps — larger than the 3% band itself**.
- **THE FRAGILITY MARGIN, PUBLISHED.** U56 committed cell at k = 0/10/25/50/100/200/400 bps: CAGR
  11.62 / 11.56 / 11.59 / 11.56 / 11.50 / 11.09 / 10.78%; Sharpe 1.2687 / 1.2631 / 1.2665 / 1.2643
  / 1.2579 / 1.2172 / 1.1899; MaxDD -14.81 / -14.81 / -14.80 / -14.75 / -14.75 / -14.62 / -14.36%;
  OOS Sharpe 1.3318 / 1.3263 / 1.3327 / 1.3358 / 1.3217 / 1.2872 / 1.2563. Out to 100 bps the whole
  eight-seed RANGE of Sharpe (1.2517..1.2760) lies within 0.02 of the committed value.
- **WHAT BREAKS IS TURNOVER, AND THE MECHANISM IS MEASURED NOT ASSUMED.** The same cell trades
  **3.51 / 3.52 / 3.55 / 3.64 / 4.00 / 5.50 / 9.34x per year** across k (+14% at 100 bps, +166% at
  400) for 0.84 pp of CAGR. Gate-state disagreement runs 0.25 / 0.70 / 1.48 / 3.25 / 5.67 / 9.38%
  and G12 reads the mean LENGTH of a disagreement at **4.8 / 5.7 / 6.6 / 8.0 / 6.2 / 3.0 trading
  days** — the hysteresis ratchet is real, worth about a week, and self-limiting once the noise
  exceeds the band. Realised risk gross moves by under 0.002 of NAV across the whole ladder, so
  this is a pure decision effect, not the exposure confound that killed twelve turnover devices.
- **THE CAVEAT THE RECORD SHOULD CARRY: THE RULE-8 PICK IS FAR MORE FRAGILE THAN THE VERDICT.**
  Over 784 picks, the (cap, gross) fitted on warm-up..2016-12-31 matches its k = 0 pick in only
  **91.4% of draws at 10 bps**, 85.2% at 25, 82.0% at 50, 80.5% at 100, 46.9% at 200, 35.9% at 400.
  About one committed rule-8 triple in twelve would have been a different triple under a 10 bps
  decision error, at a noise level at which not one 4b verdict flips. Every published rule-8 pick
  should be read as one draw from that distribution, not as a determinate choice. OOS of the picks:
  U56 12.81% / 1.2417 / -16.19% at k = 0, 12.71% / 1.2337 at 10 bps; B136 11.00% / 1.0484 /
  -17.36% and 11.01% / 1.0459; benchmarks read ONCE, SPY OOS 15.45% / 0.8831 / -33.72%, live RULES
  v2 OOS 9.51% / 1.2839 / -12.05%.
- **4a is 4 of 3,136 rows and all four appear ONLY at k = 400 bps on the cap-1.5% U56 arm** — noise
  artefacts, not candidates. The live book's -12.05% MaxDD stays unreachable by this family.
- 3,136 published rows, **14 of 14 gates**, incl. G3 reproducing the committed CAP2 and CAND U56
  headlines to **4.98e-05**, a bit-identical k = 0 `baseline.band_state` eligible set, an
  exact-linearity cost check (3.47e-18) and a replica matching `engine.backtest` to 0.000e+00.
- SURVIVORSHIP (rule 9): U56 / B136 are CURRENT constituents held from 2008; `L_CAGR` is the
  contaminated leg. The k-vs-k contrast is same-tape, same-days, same-names and first-order immune.
- No change to RULES.md, PROTOCOL.md, scan.py, bot.py or baseline.py (rule 6). The live book is
  unchanged.

## 2026-09-23 — lane B run 68, idea 2528: does the EWBH gap close at higher gross, or is it a rule deficit?
- **THE QUESTION.** Idea 2516 replaced rule 4b's SPY comparand with the panel's own equal-weight
  buy-and-hold (EWBH) and every committed capped-family 4b pass vanished; idea 2532 matched the
  blend to the candidate's realised gross and found it ahead on MaxDD in 128 of 128 rows and
  behind on CAGR in 128 of 128. Both comparisons charge the candidate with an EXPOSURE
  difference — the capped books run gross 0.75-1.00 and park the rest in SHY while EWBH runs
  1.00 all day. **So sweep the candidate's gross UP and ask where its CAGR reaches EWBH's.**
- **THE ANSWER IS NOWHERE, AND IT IS UNANIMOUS. 0 of 32 (panel x cap x rung) cells reach EWBH's
  CAGR at any gross on the ladder, and 0 of 128 book-rows are ahead of EWBH on CAGR.** Best CAGR
  anywhere at 10 bps: U56 **16.37%** (cap INF, g >= 1.00) against EWBH's **24.97%**, a **-8.60 pp**
  shortfall; B136 **15.52%** against **22.21%**, **-6.69 pp**. The shortfall is smallest at the
  loosest cap and widest at the tightest, and grows monotonically with the cost rung.
- **THE LADDER HAS TWO DISTINCT RUNGS, NOT FOUR, AND THAT IS AN IDENTITY (G9).** Above g = 1.00
  either the per-name cap binds (`min(g/N_in, cap) = cap` once `g >= cap x N_in`) or the
  no-leverage clip binds (cap INF), so **g = 1.25 and g = 1.50 are numerically identical to
  g = 1.00 at 8 of 8 (panel, cap) pairs** (max abs daily return difference 0.000e+00 to
  3.05e-16). This is run 50's `min(g/N_in, cap) == cap x min(1, g/(cap x N_in))` identity read on
  the gross axis: **the book cannot run above 1.00 of NAV without leverage, and PROTOCOL rule 2
  forbids leverage.** The idea's ladder is exhausted at its second rung, by construction.
- **THE LEVERAGE COUNTERFACTUAL, PUBLISHED AND NOT PROPOSED.** What multiple L of the book's
  daily return reaches EWBH's CAGR, financing charged at ZERO (generous to the book)? **Median
  1.53x** — U56 2.50 / 1.95 / 1.62 / 1.52x at caps 0.015 / 0.020 / 0.030 / INF, B136 1.54 / 1.48
  / 1.45 / 1.44x. MaxDD at that leverage: U56 -29.57 / -31.59 / -31.86 / -33.82% (EWBH -43.97%),
  B136 -33.03 / -31.81 / -31.23 / -33.69% (EWBH **-32.95%**). **On B136 the levered book is worse
  than EWBH on drawdown in 2 of 4 caps while merely MATCHING it on return.** The drawdown
  advantage the record calls this family's edge is bought entirely with de-grossing and is repaid
  in full the moment the gross is put back. Sharpe is invariant to L by construction and is
  reported unchanged, which is the point: the family's whole claim is a Sharpe claim, and Sharpe
  is not what rule 4b's CAGR floor asks for.
- **BOTH KEEP PATHS OVER ALL 128 ROWS: 4a 0, 4b-vs-SPY 33 (U56 21 / B136 12), 4b-PROTO-vs-EWBH 0,
  4b-STRICT-vs-EWBH 0, 4b-STRICT-vs-EWBH_NOSWEEP 0.** Every 4b-vs-SPY pass sits at **g = 0.75** and
  none above it — raising gross destroys the DD leg, binding in **72 of 95** SPY-fail rows
  (L_H2 16, L_CAGR 23, L_H1 0, L_OOS 0). Against EWBH the binding leg is **L_CAGR in 128 of 128**
  fail rows with **L_DD in 0**: the book never loses on drawdown and never wins on return.
- **RULE 8** ((g, cap) fitted on warm-up..2016-12-31 ONLY by two pre-stated IS-only choosers,
  2017-2026 read ONCE, 16 picks over panel x rung): **16 of 16 picks beat SPY's OOS Sharpe, 10 of
  16 beat EWBH's OOS Sharpe, 5 of 16 beat the live book's, and 0 of 16 beat EWBH's OOS CAGR.**
  U56 / 10 bps: C_ISSHARPE picks (cap 0.020, g 0.75) -> OOS 12.77% / 1.3318 / -14.81%; C_ISCAGR
  picks (INF, 1.00) -> 17.92% / 1.2011 / -23.14%. B136 / 10 bps: (0.015, 0.75) -> 11.52% / 1.1053
  / -16.66%; (0.030, 1.25) -> 15.05% / 1.0541 / -22.38% — and **1.25 is a duplicate of 1.00, so
  the IS chooser is choosing between numerically identical books**, a fresh instance of idea
  2495's caveat that a committed rule-8 triple is one draw and not a determinate choice.
  Benchmarks read ONCE: SPY OOS 15.45% / 0.8831 / -33.72%, EWBH OOS 30.15% / 1.1203 / -43.97%
  (U56) and 24.24% / 1.0848 / -32.95% (B136), live RULES v2 OOS 9.51% / 1.2839 / -12.05%.
- **THE DIAGNOSIS THIS LEAVES THE RECORD.** Idea 2528 was filed with its own verdict written in
  advance: "if no attainable gross closes the CAGR gap at a MaxDD the 4b DD leg would accept, the
  deficit is in the RULE and the capped family is finished." No attainable gross closes it at any
  MaxDD at all. Taken with 2516 (the EWBH comparand removes every committed 4b pass) and 2532
  (the candidate loses to its own gross-matched blend on CAGR 128 of 128), **the capped band
  family is established as a de-grossing product: it converts return into drawdown at roughly
  fair odds and adds nothing a lower constant exposure would not.** The open question the record
  should now carry is no longer "which turnover device" or "which gross" but whether ANY member
  of this family beats holding its own panel — and three independent runs today say no.
- 128 published book-rows + 32 gap rows + 16 walk-forward rows, **56 of 56 gates**, incl. G3
  reproducing the committed U56 CAP2 headline to 4 decimals (11.6230% / 1.2687 / -14.8091% vs
  11.62% / 1.2687 / -14.81%), G4 no-leverage (max book gross 1.000000 on all 32 books), G7 EWBH
  trading exactly once at inception, G8 exact cost linearity (0.000e+00 on both panels) and G9
  the ladder-saturation identity.
- SURVIVORSHIP (rule 9): U56 / B136 are CURRENT constituents held from 2008, and BOTH CAGR legs
  (the book's and EWBH's alike) are contaminated — EWBH is the MORE contaminated of the two, which
  makes this a conservative reading of the gap, not a flattering one. The gross-vs-gross contrast
  is same-tape, same-names, same-days and first-order immune.
- No change to RULES.md, PROTOCOL.md, scan.py, bot.py or baseline.py (rule 6). The live book is
  unchanged. No new KEEP candidate.

## 2026-09-27 — Sunday review: rules decision — NO CHANGE, RULES v2 STANDS
- Strongest KEEP-candidate by min(H1,H2) meeting its path's drawdown bar: idea 2435 **Candidate A** (`CAP2 + NOEQETF`,
  g = 0.75, RESPREAD, path 4a, U56). **Re-ran `2026-09-23_etf-member-attribution_cloud.py` (12/12 gates): it
  reproduces** on the current tape — U56 10 bps 9.25% / 1.5735 / -8.08%, halves 1.6269 / 1.5621, OOS 1.6295, turnover
  2.44x/yr, vs live v2 on the same tape 8.63% / 1.2032 / -12.05%, OOS 1.2805. On U56 it beats live in both halves and OOS.
- **Not promoted.** The same rule on B136 fails 4a at every cost rung: 10 bps 12.43% / 1.1821 / **-16.59%** (H2 1.0382)
  vs live -12.24% — a universe-specific pass. Its only change vs the record's CAP2 incumbent is dropping the equity ETFs,
  the one non-survivorship-selected tranche (PROTOCOL rule 9; the memo itself declines it on this ground), and it holds
  ~59% SHY. A rule that flips on the broader panel and moves in the bias's direction is not adopted.
- Next object to beat: idea 2443 `CAP2 / g = 0.40` (4a, halves 1.3510 / 1.3350, MaxDD -8.15%) — needs a B136 read first.
- Committed output files of the re-run were restored (no content change to the record). No edit to RULES.md, baseline.py,
  bot.py or scan.py.

## 2026-10-04 — Sunday review: rules decision — NO CHANGE, RULES v2 STANDS
- No new LEADERBOARD rows since 2026-09-23, so the candidate shelf is the same as last week. Strongest KEEP-candidate by
  min(H1,H2): idea 2435 A `CAP2 + NOEQETF` (4a, U56). **Re-ran it on the current tape (4717 rows, 7 more than last week):**
  9.22% / 1.5699 / -8.08%, halves 1.6177 / 1.5625, OOS 1.6232. Live v2 on the same tape (`python research/baseline.py`):
  8.6% / 1.198 / -12.1%, halves 1.219 / 1.183, OOS 1.2712. 11 of 12 gates pass. The one failure, G10, is a hard-coded
  headline check that misses by 1.55e-03 only because the tape is a week longer. It reproduces on U56.
- **Not promoted, same reason as 2026-09-27:** on B136 the same rule gets MaxDD -16.59% with H2 1.0362 and fails 4a. Its
  gain comes from dropping equity ETFs, which is the one tranche that is NOT survivorship-selected (PROTOCOL rule 9).
- **Next in line, re-run this week:** idea 2443 `CAP2 / g = 0.40` (min half 1.33). At 10 bps it reads U56 7.12% / 1.3304 /
  -8.15%, halves 1.34 / 1.33, OOS 1.3946 and B136 6.95% / 1.1994 / -11.28%, halves 1.30 / 1.11. 4a holds on both panels up to
  65 bps on U56 and 40 bps on B136. It is a clean, both-panel 4a pass. It is not the strongest, so under the mandate
  it is not this week's pick, and it cuts CAGR by about 1.5 pp, which moves the book further from the 4b CAGR floor.
  Raised with David as a question rather than adopted. G2/G3 headline-reproduction gates fail on tape length only (|d| ~1.5e-03).
- Re-run output files restored. No edit to RULES.md, baseline.py, bot.py or scan.py.

## 2026-10-11 — Sunday review: rules decision — NO CHANGE, RULES v2 STANDS
- Still no new LEADERBOARD rows since 2026-09-23, so the shelf is unchanged. Strongest KEEP-candidate by min(H1,H2): idea
  2435 A `CAP2 + NOEQETF` (4a, U56). **Re-ran `2026-09-23_etf-member-attribution_cloud.py` on the current tape (4722 rows):**
  U56 10 bps 9.24% / 1.5742 / -8.08%, halves 1.6222 / 1.5666, OOS 1.6301. Live v2 on the same tape (`python
  research/baseline.py`): 8.6% / 1.201 / -12.1%, halves 1.226 / 1.182. G10 (hard-coded headline) misses by 1.09e-03 on tape
  length only; every other gate passes. It reproduces on U56.
- **Not promoted, same reason as the last two weeks:** on B136 it reads 12.41% / 1.1824 / **-16.60%**, H2 1.0384, and fails 4a.
  Its gain comes from dropping the equity ETFs, the one tranche that is NOT survivorship-selected (PROTOCOL rule 9).
- Idea 2443 `CAP2 / g = 0.40` (clean both-panel 4a pass, about -1.5 pp CAGR) is still waiting on David's answer from
  2026-10-04; not adopted without it. Re-run output files restored. No edit to RULES.md, baseline.py, bot.py or scan.py.

## 2026-10-18 — Sunday review: rules decision — NO CHANGE, RULES v2 STANDS
- No new LEADERBOARD rows since 2026-09-23 (fourth week). Strongest KEEP-candidate by min(H1,H2): idea 2435 A
  `CAP2 + NOEQETF` (4a, U56). **Re-ran `2026-09-23_etf-member-attribution_cloud.py` on the current tape (4728 rows):**
  U56 10 bps 9.26% / 1.5782 / -8.08%, halves 1.6358 / 1.5637, OOS 1.6366, vs live v2 on the same tape (`python
  research/baseline.py`) 8.6% / 1.200 / -12.1%, halves 1.237 / 1.171, OOS 1.2751. G10 (hard-coded headline) misses by
  1.24e-03 on tape length only; every other gate passes. It reproduces on U56.
- **Not promoted, same reason as the last three weeks:** on B136 it reads 12.41% / 1.1828 / **-16.60%**, H2 1.0306, vs live
  MaxDD -12.24%, and fails 4a. Its gain comes from dropping the equity ETFs, the one tranche that is NOT
  survivorship-selected (PROTOCOL rule 9).
- Idea 2443 `CAP2 / g = 0.40` still waits on David's answer (asked 2026-10-04); not adopted without it. Re-run output
  files restored. No edit to RULES.md, baseline.py, bot.py or scan.py.

## 2026-10-25 — Sunday review: rules decision — NO CHANGE, RULES v2 STANDS; rebalance-day bug fixed
- No new LEADERBOARD rows since 2026-09-23 (fifth week). Strongest KEEP-candidate by min(H1,H2) is still idea 2435 A
  `CAP2 + NOEQETF` (4a, U56). **Re-ran `2026-09-23_etf-member-attribution_cloud.py` (11 of 12 gates; G10 misses by
  1.21e-03 on tape length only):** U56 10 bps 9.27% / 1.5792 / -8.08%, halves 1.6389 / 1.5631, OOS 1.6381, vs live v2 on
  the same tape 8.60% / 1.2009 / -12.05%, halves 1.241 / 1.168 (`research/baseline.py`), OOS 1.2758. Reproduces on U56.
- **Not promoted, same reason as the last four weeks:** B136 reads 12.44% / 1.1858 / **-16.60%**, H2 1.0320 vs live MaxDD
  -12.24% — fails 4a; the gain comes from dropping the one non-survivorship-selected tranche (PROTOCOL rule 9). Idea 2443
  still waits on David (asked 2026-10-04). Re-run output files restored.
- **Implementation bug fixed (not a rules change):** `paper/apply_rules.py` and `products/bot/bot.py` decided "rebalance
  day" from the wall clock (`date.today().weekday() == 4`). The daily Action is scheduled 21:30 UTC but has been running
  at 23:47-00:31 UTC, so the run that started 2026-10-23 00:06 UTC traded **Thursday 10-22's close as a Friday
  rebalance** (ledger SELL XLI 7, BUY COST 1; Alpaca BUY EEM 2, GOOGL 1, COST 1, SELL XLI 6), and the true Friday run
  rebalanced again — an off-schedule trade against clause 5. Both scripts now key on the date of the last close in
  `data/prices.csv`. Verified: `apply_rules.py --dry-run` (with and without `--force-rebalance`) gives no trades on the
  10-23 book; `bot.py --dry-run --force-rebalance` runs clean. `ledger.py mark` still labels NAV rows with the wall-clock
  date (cosmetic; the dedupe-keep-last endpoint is right).

## 2026-11-01 — Sunday review: rules decision — NO CHANGE, RULES v2 STANDS; Friday rebalance missed (data lag)
- No new LEADERBOARD rows since 2026-09-23 (sixth week). Strongest KEEP-candidate by min(H1,H2) is still idea 2435 A
  `CAP2 + NOEQETF` (4a, U56). **Re-ran `2026-09-23_etf-member-attribution_cloud.py` — 12 of 12 gates pass this time:**
  U56 10 bps RESPREAD 9.27% / 1.5809 / -8.08%, halves 1.6317 / 1.5710, OOS 1.6406, vs live v2 on the same tape 8.63% /
  1.2046 / -12.05%, OOS 1.2822 (`research/baseline.py`: 8.6% / 1.205 / -12.1%, halves 1.241 / 1.176). Reproduces on U56.
- **Not promoted, same reason as the last five weeks:** B136 reads 12.45% / 1.1870 / **-16.60%**, H2 1.0348 vs live B136
  MaxDD -12.24% — fails 4a; the gain comes from dropping the one non-survivorship-selected tranche (PROTOCOL rule 9).
  Idea 2443 still waits on David (asked 2026-10-04). Re-run output files restored. No edit to RULES.md, baseline.py,
  bot.py or scan.py.
- **Operational finding (not changed this review):** every daily run of 10-27..10-31 UTC cached prices only through the
  PRIOR session's close (`data/prices.csv` ends 2026-10-29; the run at 2026-10-31 00:56 UTC, i.e. Friday 20:56 ET, had no
  10-30 bar). Because clause 5 is keyed on the close's date (`asof.weekday() == 4`), the **Friday 10-30 rebalance did not
  run** in either the ledger or Alpaca (no rows in trades.csv / orders.csv after 10-23). If the lag persists, Monday's
  run sees 10-30 as `asof` and rebalances one session late; if the lag clears, the 10-30 rebalance is skipped entirely.
  The same test also skips any week whose Friday is a market holiday. A catch-up rule ("rebalance on the first run whose
  last close is in a later week than the last rebalance close") needs a live-data test before it ships.

## 2026-11-15 — Sunday review: rules decision — NO CHANGE, RULES v2 STANDS; two Friday rebalances skipped (data lag)
- No new LEADERBOARD rows since 2026-09-23 (eighth week; the 2026-11-08 review did not run). Strongest KEEP-candidate by
  min(H1,H2) is still idea 2435 A `CAP2 + NOEQETF` (4a, U56). **Re-ran `2026-09-23_etf-member-attribution_cloud.py`: 11 of
  12 gates** — G10 (reproduce the 09-23 headlines to 1e-3) now FAILS at 3.07e-3 because `data/prices.csv` has grown by the
  weak Nov-2026 tape, not because the construction changed (G1/G2/G3 bit-identity with the live book still pass). On the
  current tape, U56 10 bps RESPREAD: 9.19% / 1.5663 / -8.08%, halves 1.6248 / 1.5508, OOS 1.6166 vs live v2 8.53% / 1.1903 /
  -12.05%, OOS 1.2566 — 4a PASS. B136: 12.42% / 1.1831 / **-16.64%**, H2 1.0333 vs live MaxDD -12.24% — **4a FAIL**.
  Not promoted, same reason as the prior six weeks. Re-run output files restored to the committed versions. No edit to
  RULES.md, baseline.py, bot.py or scan.py. `baseline.py` self-check: v2 8.5% / 1.190 / -12.1%, halves 1.235 / 1.154.
- **Operational:** the T-1 price lag persisted through the 2026-11-07 run (`data/prices.csv` ended 11-05 there; 11-04 at
  the 11-06 run), so clause 5 skipped BOTH the 10-30 and 11-06 Friday rebalances. The lag had cleared by the 11-10 run
  (ended 11-09) and the 11-13 rebalance ran (14 ledger trades, 15 Alpaca orders). The catch-up rule proposed 11-01 is
  still unshipped. Ledger vs Alpaca net quantity now differs on AAPL (+1 Alpaca), EEM (Alpaca still holds 1, band=OUT),
  KRE (-1), XLV (-1, Alpaca sold 1 on 11-13 that the ledger did not), XLY (-1).

## 2026-11-22 — Sunday review: rules decision — NO CHANGE, RULES v2 STANDS
- No new LEADERBOARD rows since 2026-09-23 (ninth week). Strongest KEEP-candidate by min(H1,H2) is still idea 2435 A
  `CAP2 + NOEQETF` (4a, U56). **Re-ran `2026-09-23_etf-member-attribution_cloud.py`: 11 of 12 gates** — G10 fails at
  9.18e-3 (was 3.07e-3 last week) only because `data/prices.csv` grew through the 11-16..11-20 sell-off; bit-identity
  gates G1/G2 pass. Current tape, U56 RESPREAD 10 bps: 9.03% / 1.5387 / -8.08%, halves 1.6247 / 1.5026, OOS 1.5713 vs
  live v2 (`research/baseline.py`) 8.3% / 1.162 / -12.1%, halves 1.235 / 1.100 — 4a PASS on U56. B136: 12.17% / 1.1617 /
  **-16.65%** vs live B136 MaxDD -12.24% — **4a FAIL**. Not promoted, same reason as the prior seven weeks. Re-run outputs
  restored to the committed versions. No edit to RULES.md, baseline.py, bot.py or scan.py.
- **Operational:** no price lag this week; the Fri 11-20 rebalance ran (13 exits + AMD buy in the ledger; 15 Alpaca
  orders). Alpaca now holds 1 share each of five OUT names the ledger sold in full (EFA, ITB, IWM, TSLA, XLB), 1 extra
  AAPL, 1 fewer AMD (no Alpaca AMD buy on 11-21) and 1 fewer XLV. EEM residual from last week is cleared.

## 2026-12-20 — Sunday review (no rules change)
- RULES v2 unchanged; idea 2435 candidate re-verified 11/12 gates, fails 4a on B136 (OOS MaxDD -16.64% vs live -12.24%).
- Bug fix (not a rules change): `products/bot/bot.py` clause-5 exits now sell the full Alpaca share count (float floor of mv/price left 1 share of XLE/XLB/UNG on 12-19, TSLA/USO on 12-12).
- Bug fix: `research/deepvalue/fetch_all.py` always polls published IDEA tickers (NLCP had dropped out of the screen universe and was unpolled since 10-29).

## 2026-12-27 — Sunday review (no rules change)
- RULES v2 unchanged; idea 2435 re-run: 11/12 gates (G10 miss 9.53e-3), Candidate A (CAP2+NOEQETF, 10 bps, g=0.75) U56 H1/H2 1.62/1.50, OOS 1.56, MaxDD -8.08% passes 4a; B136 OOS MaxDD -16.64% fails 4a. Not adopted.
- Bug fix (not a rules change; brings code into line with clause 5 "last trading day of each week" and the backtester's W-period mask): `products/bot/bot.py` and `paper/apply_rules.py` rebalanced only when the close's date was a Friday, so the holiday week of 12-25 (last session Thu 12-24) skipped its rebalance (missed buys per `apply_rules.py --dry-run --force-rebalance`: XLE 20, XLC 10, USO 9, MSFT 2), and 2027-01-01 would have skipped again. New `is_last_session_of_week()` (NYSE holidays by rule) plus `rebalance_due()`, which also requires the run's US/Eastern date to equal the close's date, so a cron run on the holiday itself cannot rebalance twice or duplicate queued Alpaca orders. Next rebalance: close of Thu 2026-12-31.
