# Synthetic test cases for spec v0.2

Hand-worked examples for the rules in `spec/ZONE_QUALITY_TEST_v0.2.md`, written before the seal to check that each rule can be read only one way. There is no code here and no market data: every price is invented. Where this file and the spec differ, the spec wins.

Test numbers T1 to T29 come from the Phase 0 audit. Phases follow `spec/IMPLEMENTATION_PLAN.md`. Cases marked **Open** wait for one of the decisions below.

## Decisions needed before sealing

None of these is in the spec yet. The suggested text is a proposal, not a decision.

| # | Question | Why it matters | Suggested text |
|---|---|---|---|
| Q1 | May a zone confirmed before a stage starts be traded in it? | Decides the first trades of 2022 and of the prospective stage. F14 covers January 2010 only | Each stage uses only zones confirmed on or after its first session. Earlier bars serve as warm-up, as in section 2. |
| Q2 | Where in a trade's daily path does the power analysis add its shift? | Moves the simulated drawdown limit | The shift is added on the exit session. |
| Q3 | Can a zone that a bar breaks still win the overlap rule on that bar? | Decides whether some bars give a trade. In T12.6 the literal reading gives none. Dropping the broken zone first gives a long from the lower zone | Eligibility is checked at the start of the session. A zone broken at that close still takes part in the overlap rule. |
| Q4 | What is the first true range of 2009, with no prior close? | Two programs would differ in the last decimals. The effect on 2010 levels is far below one cent | The first bar's true range is its high minus its low. |
| Q5 | Does a signal on a symbol already held compete for a slot? | Decides which trades are taken. In T19.8 it could leave the last slot empty | A signal is checked in this order: period end, symbol already open, capacity, gap at the next open. It is recorded under the first reason that applies. Only signals that pass the first two compete for slots. |
| Q6 | How are random entries drawn and placed? | Without an order, one seed can give two results | Every eligible session has the same chance. Random trades are placed in the order of the real trades' entry sessions, then in section 2 symbol order. |
| Q7 | How does a power sample end, and how many samples set part (b) and the drawdown limit? | Moves required N and the drawdown limit | A sample stops at its N-th kept trade. Its blocks, in the order drawn, form its calendar, and each daily path runs on across the joins. Position limits are not applied again. Its bootstrap draws circular 21-session blocks from that calendar. Part (b) uses 2,000 samples and the drawdown limit 10,000, both at the available trade count. |
| Q8 | When one symbol is removed, are its trades deleted or is the portfolio run again? | A second run could fill the freed slots and change that gate | Its trades are deleted from the list. The portfolio is not run again. |
| Q9 | Which PF and which trades do the later gates use? | Section 10 says only PF for the quarantine. Several trades can close with the 200th prospective trade | Quarantine: net PF >= 1.10 and mean net R > 0. Prospective: every high-quality trade closed by the end of the session in which the 200th closes. |
| Q10 | Which venues and hours do the provider's bars cover, and how does it record in-kind distributions? | Section 3 asks for a SIP feed and one adjustment basis | Waits for the provider's written answer. |

## Fixtures

| Name | Values |
|---|---|
| SUP | Support zone. Pivot low 100.00, ATR14 at the pivot 4.00. Edges 99.00 and 101.00. A close below 97.00 ends it. Long stop 98.00 |
| RES | Resistance zone. Pivot high 120.00, ATR14 at the pivot 4.00. Edges 119.00 and 121.00. A close above 123.00 ends it. Short stop 122.00 |
| LONG | Trade from SUP. Entry 102.00, stop 98.00, R 4.00, target 108.00 |
| SHORT | Trade from RES. Entry 118.00, stop 122.00, R 4.00, target 112.00 |

Bars list only the values that matter, as O, H, L and C. Session 1 of a zone is the first session after its confirmation. Session 1 of a trade is its entry session.

## Phase 1. Foundation

| Case | Spec | Input | Expected |
|---|---|---|---|
| T1.1 | 2, 5-11 | Read the run settings | 12 symbols in section 2 order. Pivot 2 left and 2 right. Zone 0.25, decisive close 0.50, stop 0.25 ATR. Life 120 sessions. Target 1.50R. Exit session 10. Limits 1 per symbol and 6 per book. Costs 0.02% and 0.05%. Blocks of 21 sessions. 10,000 resamples and 10,000 random runs |
| T1.2 | 2, 12 | Change one of those values, or add a symbol | Run refused |
| T1.3 | manifest | The spec file's hash differs from the manifest | Run refused |
| T1.4 | 3 | A signal falls on an earnings day of a fund constituent | Kept. There is no earnings filter |
| T2.1 | 4 | The primary stage asks for the bar of 2022-01-03 | Refused |
| T2.2 | 2 | The primary stage asks for the bar of 2009-01-02 | Allowed, as warm-up |
| T2.3 | 9 | The verdict is UNDERPOWERED, then someone asks to open 2022-2026 | Refused |
| T2.4 | 4 | The spec is sealed on 2027-01-13 during trading hours | The prospective stage starts on 2027-01-14 |
| T29.1 | 9 | A run stops with an error | The trial log still records it |
| T29.2 | 9 | A run ends UNDERPOWERED | Logged with trade counts and required N, without outcome statistics |

## Phase 2. Data

| Case | Spec | Input | Expected |
|---|---|---|---|
| T4.1 | 3 | The manifest does not show the request settings as sent | Data rejected |
| T4.2 | 3 | Prices adjusted for dividends | Run invalid |
| T4.3 | 3 | Raw prices used without the provider's split factors | Run invalid |
| T4.4 | 3 | Raw close 200.00, then a 2-for-1 split at the next open | The close becomes 100.00 |
| T4.5 | 3 | Dividend of 0.60, then a later 2-for-1 split | Booked as 0.30, on the same basis as prices |
| T4.6 | 3 | In-kind distribution of fund shares | Earlier prices are scaled and no cash entry is made. How the factor is obtained: **Open** (Q10) |
| T4.7 | 3 | A second pull returns different prices | The first pull stays the dataset |
| T5.1 | 3 | One symbol lacks one exchange session | Reported, never filled. The data gate fails until Bob rules |
| T5.2 | 3 | One session appears twice | Same as T5.1 |
| T5.3 | 2 | Any pull | The manifest holds each symbol's first bar, bar count and gaps against the exchange calendar |

## Phase 3. Zones

| Case | Spec | Input | Expected |
|---|---|---|---|
| T3.1 | 2 | Swing low on 2009-12-29, confirmed on 2009-12-31 | The zone is ignored, also in the overlap rule. The pivot can still serve as an opposite pivot |
| T3.2 | 2 | Swing low on 2009-12-30, confirmed on 2010-01-04 | The zone enters the test |
| T3.3 | 2, 4 | A zone confirmed in 2021 is still untouched on 2022-01-03 | **Open** (Q1) |
| T6.1 | 5 | First 14 true ranges are 1, 2, ... 14 | First ATR14 is 7.50 |
| T6.2 | 5 | T6.1, then a true range of 14.50 | ATR14 is (13 x 7.50 + 14.50) / 14 = 8.00 |
| T6.3 | 5 | Prior close 100, H 106, L 101 | True range 6.00, from the prior close to the high |
| T6.4 | 5 | ATR14 is 4.00 at the pivot, 4.40 at confirmation, 5.00 at the touch | Zone, stop and scores all use 4.00 |
| T6.5 | 5 | First bar of 2009, with no prior close | **Open** (Q4) |
| T7.1 | 5 | Lows 103, 102, 100, 101, 102 | Bar 3 is a swing low at 100 |
| T7.2 | 5 | Lows 103, 100, 100, 101, 102 | Bar 3 is not a pivot, because of the tie |
| T7.3 | 5 | Highs 117, 118, 120, 119, 118 | Bar 3 is a swing high at 120 |
| T7.4 | 5 | Highs 108, 109, 112, 110, 109 and lows 103, 102, 100, 101, 102 | Bar 3 forms one support zone and one resistance zone |
| T8.1 | 5 | T7.1 with the data cut after bar 4 | No pivot and no zone yet |
| T8.2 | 5 | T7.1 with ATR14 8.00. The zone is 98.00 to 102.00, so bars 4 and 5 reach into it | Not a touch. The first session that can touch is the one after bar 5 |
| T8.3 | 5, 8 | Any bars, cut after any session | Every zone, score and signal dated up to the cut is unchanged |
| T9.1 | 5 | Pivot low 100.00, ATR14 4.00 | Support from 99.00 to 101.00 |
| T9.2 | 5 | Pivot high 120.00, ATR14 4.00 | Resistance from 119.00 to 121.00 |
| T9.3 | 5 | Pivot low 100.00, ATR14 3.33 | Support from 99.1675 to 100.8325, not rounded |
| T10.1 | 5 | SUP is first touched on session 120 | Counts as its first touch |
| T10.2 | 5 | SUP is untouched through session 120 | Expired, with no observation |
| T10.3 | 5 | SUP, bar O 98.50 H 98.60 L 97.00 C 97.00 | The zone survives. It was not touched, and 97.00 is not below 97.00 |
| T10.4 | 5 | T10.3 with L and C at 96.99 | The zone ends untouched, with no observation |
| T10.5 | 5 | RES, two bars above the zone, closing at 123.00 and then 123.01 | It survives the first and ends at the second |
| T11.1 | 5 | SUP, L 101.00 | Touch |
| T11.2 | 5 | SUP, L 101.01 | No touch |
| T11.3 | 5 | SUP, first touch closes at 100.50. A later bar meets every rejection rule | No signal from either bar |
| T11.4 | 5, 6 | T10.3, then O 97.50 H 102.00 L 97.40 C 101.50 | First touch used, no signal. The prior close of 97.00 is below 99.00 |
| T12.1 | 5 | Supports at pivots 100.00 and 97.00, both ATR14 4.00. Prior close 104.00, bar L 97.50 C 102.00 | Pivot 100.00 is nearer the close (2.00 against 5.00), so it gives a long signal. The other zone is used up without a trade |
| T12.2 | 5 | Support 100.00 confirmed 2015-03-02 and resistance 104.00 confirmed 2015-03-05, both ATR14 4.00. Prior close 102.00, bar H 103.50 L 100.50 C 102.00 | Equal distances, so the earlier confirmation wins: a long signal and no short |
| T12.3 | 5 | T12.2 with both zones from one pivot bar | Support comes first: a long signal |
| T12.4 | 5 | Steps 3 and 5 of the tie-break order | They never decide on real bars. One confirmation date means one pivot bar, with at most one zone of each type. Tested on the sorting function alone |
| T12.5 | 5 | Any order of the input zones | The same zone is chosen |
| T12.6 | 5 | Support at pivot 108.00 with ATR14 4.00, plus SUP. Prior close 109.50, bar O 109.20 H 109.40 L 100.50 C 104.50 | **Open** (Q3). The bar touches both zones and breaks the nearer one, because 104.50 is below 105.00 |

## Phase 4. Quality

| Case | Spec | Input | Expected |
|---|---|---|---|
| T20.1 | 8 | SUP, opposite swing high at 103.99, 104.00, 108.00, 108.01 | Prominence 0, 1, 1, 2 |
| T20.2 | 8 | RES, opposite swing low at 116.01, 116.00, 112.00, 111.99 | Prominence 0, 1, 1, 2 |
| T20.3 | 8 | SUP, swing highs at 103.00 (5 sessions before) and 112.00 (30 before) | The most recent one counts: 0 |
| T20.4 | 8 | The only opposite pivot is 60 sessions before | It counts |
| T20.5 | 8 | The only opposite pivot is 61 sessions before | 0, and the case is logged |
| T20.6 | 8 | SUP, opposite swing high at 99.50 | Negative distance: 0 |
| T20.7 | 8 | Average volume 1,000,000 over the 20 sessions before the pivot bar. Pivot-bar volume 799,999, 800,000, 1,200,000, 1,200,001 | Volume 0, 1, 1, 2. The pivot bar is not in the average |
| T20.8 | 8 | First touch on session 20, 21, 60, 61 | Freshness 2, 1, 1, 0 |
| T20.9 | 8 | One bar is a swing high and a swing low, as in T7.4 | Neither is the other's opposite pivot. The search starts one session before the bar |
| T21.1 | 8 | Total scores 2, 3, 4 | Low, middle, high |
| T21.2 | 8 | Price falls hard after the signal | The score does not change |

## Phase 5. Signals

| Case | Spec | Input | Expected |
|---|---|---|---|
| T13.1 | 6 | SUP, prior close 103.00, bar L 100.50 C 101.50 | Long signal at this close |
| T13.2 | 6 | T13.1 with C 101.00 | No signal, touch used |
| T13.3 | 5, 6 | T13.1 with L 101.00 | Long signal. An exact touch counts |
| T13.4 | 6 | SUP, prior close 98.50, bar L 98.40 C 101.50 | No signal. The zone was reached from below |
| T13.5 | 6 | SUP on session 1, prior close 100.40, bar L 100.20 C 101.50 | Long signal. The prior close may be inside the zone |
| T13.6 | 6 | RES, prior close 117.00, bar H 119.50 C 118.50 | Short signal at this close |
| T13.7 | 6 | T13.6 with C 119.00 | No signal, touch used |
| T13.8 | 6 | RES, prior close 121.50, bar H 121.60 C 118.50 | No signal. The zone was reached from above |

## Phase 6. Trades

R results are before costs unless they say net.

| Case | Spec | Input | Expected |
|---|---|---|---|
| T14.1 | 6, 7 | SUP signal, next open 102.00 | Long at 102.00, stop 98.00, R 4.00, target 108.00 |
| T14.2 | 6 | SUP signal, next open 98.99 | skipped-gap |
| T14.3 | 6, 7 | SUP signal, next open 99.00 | Long at 99.00, R 1.00, target 100.50 |
| T14.4 | 6, 7 | RES signal, next open 118.00 | Short at 118.00, stop 122.00, R 4.00, target 112.00 |
| T14.5 | 6 | RES signal, next open 121.01 | skipped-gap |
| T14.6 | 6, 7 | RES signal, next open 121.00 | Short at 121.00, R 1.00, target 119.50 |
| T14.7 | 4 | Signal at the close of 2021-12-16 | Entry on 2021-12-17. Session 10 is 2021-12-31 |
| T14.8 | 4 | Signal at the close of 2021-12-17 | skipped-period-end |
| T14.9 | 4 | Quarantine stage, which ends on 2026-12-31 | The last entry session is 2026-12-17 |
| T15.1 | 3 | LONG is open after the close before the ex-date. Dividend 0.60 | +0.15R, booked on the ex-date |
| T15.2 | 3 | SHORT, same dates and dividend | -0.15R, booked on the ex-date |
| T15.3 | 3 | Entry at the open of the ex-date | No dividend |
| T15.4 | 3 | Time exit at the close before the ex-date | No dividend |
| T15.5 | 3 | LONG is carried into the ex-date and stopped at that open | Still +0.15R |
| T15.6 | 3 | A dividend is booked while LONG is open | Stop 98.00 and target 108.00 do not move |
| T16.1 | 7 | LONG touches neither level through session 10, which closes at 104.00 | Exit at 104.00, +0.50R |
| T16.2 | 7 | LONG, session 10 has L 98.00 and C 104.00 | Stop at 98.00, not the time exit |
| T16.3 | 7 | A time exit and a new signal on the same symbol, at one close | The exit comes first, so the new signal can trade |
| T17.1 | 7 | LONG, O 103.00 H 108.20 L 97.90 | Stop at 98.00, -1.00R |
| T17.2 | 7 | LONG, O 108.50, then L 97.50 | Target at 108.00, +1.50R |
| T17.3 | 7 | LONG, O 97.00 | Exit at 97.00, -1.25R |
| T17.4 | 7 | LONG, O 109.00 | Exit at 108.00, +1.50R |
| T17.5 | 5, 7 | LONG, H exactly 108.00 and L above 98.00 | Target fills |
| T17.6 | 5, 7 | LONG, L exactly 98.00 and H below 108.00 | Stop fills |
| T17.7 | 7 | LONG, entry session O 102.00 L 97.90 | Stopped in session 1 |
| T17.8 | 7 | SHORT, O 118.00 H 122.10 L 111.90 | Stop at 122.00, -1.00R |
| T17.9 | 7 | SHORT, O 123.00 | Exit at 123.00, -1.25R |
| T17.10 | 7 | SHORT, O 111.50, then H 122.30 | Target at 112.00, +1.50R |
| T18.1 | 7 | LONG exits at 108.00 | Cost 0.0420, or 0.0105R. Net +1.4895R |
| T18.2 | 7 | LONG exits at 98.00 | Cost 0.0400, or 0.0100R. Net -1.0100R |
| T18.3 | 7 | SHORT exits at 112.00 | Cost 0.0460, or 0.0115R. Net +1.4885R |
| T18.4 | 7 | T18.1 at 0.05% per side | Cost 0.1050, or 0.02625R. Net +1.47375R |
| T18.5 | 3, 7 | T18.1 plus the dividend of T15.1 | Net +1.6395R |

## Phase 7. Portfolio

Held positions and signals belong to the high book unless a case says otherwise.

| Case | Spec | Input | Expected |
|---|---|---|---|
| T19.1 | 11 | 6 held. A signal comes on a seventh symbol | skipped-capacity |
| T19.2 | 11 | 5 held. Signals on XLK (score 4) and XLU (score 5) | XLU trades, XLK is skipped-capacity |
| T19.3 | 11 | 5 held. Signals on QQQ and XLK, both score 4 | QQQ trades, because it comes first in the section 2 table |
| T19.4 | 11 | 6 held, and one exits at this close. One new signal | It trades |
| T19.5 | 6, 11 | T19.3, then QQQ opens past the zone's far edge | QQQ is skipped-gap. XLK stays skipped-capacity |
| T19.6 | 11 | The high book holds SPY. A new SPY signal has score 2 | It trades in the low book |
| T19.7 | 6, 11 | The high book holds SPY. A new SPY signal has score 5 | Recorded, not traded. That zone's first touch is used |
| T19.8 | 6, 11 | 5 held, including SPY. Signals on SPY (score 6) and XLK (score 4) | **Open** (Q5) |
| T19.9 | 11 | The high book is up 20R when a new signal comes | The trade still risks exactly 1R |
| T22.1 | 11 | LONG closes at 104.00, then 100.00, then the target fills | Equity +0.4949R, -0.5051R, +1.4895R |
| T22.2 | 11 | T22.1 | Maximum drawdown 1.0000R |
| T22.3 | 11 | Two trades like LONG are open, both marked at 100.00 | Equity -1.0102R |
| T22.4 | 11 | The low book has a deeper drawdown than the high book | The drawdown gate uses the high book only |
| T22.5 | 3, 11 | LONG closes at 101.40 on the ex-date of a 0.60 dividend | Equity -0.0051R. A booked dividend counts while the trade is open |

## Phase 8. Statistics

| Case | Spec | Input | Expected |
|---|---|---|---|
| T23.1 | 7, 9 | Net R of +1.49, +0.50, -1.01, -0.30 | Mean +0.17R. Net PF 1.99 / 1.31 = 1.519 |
| T23.2 | 10 | T23.1 without its best trade | Net PF 0.50 / 1.31 = 0.382, so that gate fails |
| T23.3 | 10 | Net PF is exactly 1.00 without one symbol | That gate fails |
| T23.4 | 10, 11 | Removing one symbol would have freed a slot for a skipped signal | **Open** (Q8) |
| T24.1 | 9 | 3,021 sessions in blocks of 21 | 144 blocks, the last one cut to 18 sessions |
| T24.2 | 9 | A block starts at session 3,015 | Sessions 3,015 to 3,021, then 1 to 14 |
| T24.3 | 9 | A trade enters on a block's last session and exits 5 sessions later | It counts whole, with that block |
| T24.4 | 9 | One drawn block | The same sessions for all 12 symbols |
| T24.5 | 9 | The same data and master seed, run twice | Identical results |
| T24.6 | 9 | Any resample | Net PF is above 1.00 exactly when mean net R is above 0 |
| T25.1 | 9 | Real trade LONG with ATR14 4.00 at the pivot. Random long entry at 50.00, prior-session ATR14 1.20 | Stop 48.80, R 1.20, target 51.80 |
| T25.2 | 9 | Real XLE long entered in 2015 | Every random version is an XLE long entered in 2015 |
| T25.3 | 4, 9 | Real trade entered in 2021 | No random entry after 2021-12-17 |
| T25.4 | 9 | A draw overlaps an open trade in the same symbol, or would be the seventh open position | Redrawn |
| T25.5 | 9 | Two random trades want the same free slot | **Open** (Q6) |
| T26.1 | 9 | The pooled mean is -0.05R | Each trade gets +0.20R, so the new mean is +0.15R |
| T26.2 | 9 | The same shift, inside a trade's daily path | **Open** (Q2) |
| T26.3 | 9 | Power is 78% at N = 325 and 81% at N = 350 | Required N is 350 |
| T26.4 | 9 | Power is 90% at N = 200 | Required N is 200 |
| T26.5 | 9 | Independent normal net R with standard deviation 1.00 | The closed form gives N = 275. The code must land near it, within a margin fixed when it is built |
| T26.6 | 9 | The last block of a power sample | **Open** (Q7) |
| T26.7 | 9 | The power module's output | Trade counts, required N, power, part (b) and the drawdown limit. Anything else fails the test |
| T26.8 | 9 | The power report | It shows the chance of passing at true edges of +0.15R, +0.20R, +0.25R and +0.30R |
| T26.9 | 9 | 60 of 240 trades are high quality | Each drawn trade is kept with probability 0.25 |
| T27.1 | 9, 10 | Required N is 200, with 199 high-quality trades taken | UNDERPOWERED, with no outcome statistic. v0 is parked, not closed |
| T27.2 | 9 | Required N is 200. 230 high-quality signals, 35 of them skipped | 195 trades count: UNDERPOWERED |
| T27.3 | 10 | Required N is reached, with 99 low-quality trades | UNDERPOWERED |
| T27.4 | 10, 12 | Every outcome gate passes except one, for each in turn | Fail, and v0 closes |
| T27.5 | 10 | Net PF 1.30, mean net R +0.15, high minus low 0.10, drawdown equal to its limit | All four gates pass |
| T27.6 | 10 | PF lower bound 1.00, PF 1.00 without the best trade, mean net R equal to the random 95th percentile | All three gates fail |
| T27.7 | 10 | Quarantine: net PF 1.10 and mean net R +0.01 | Pass, labeled quarantined, if the gate means net PF: **Open** (Q9) |
| T27.8 | 10 | Prospective: 199 high-quality trades have closed | Only trade counts are reported |

## Phase 9. Reports

| Case | Spec | Input | Expected |
|---|---|---|---|
| T28.1 | 8-11 | Any finished run | Every gate and secondary test is shown, pass or fail. Also the per-symbol table, the middle group, the skip counts and the 0.05% rerun |
| T28.2 | 7 | The edge holds at 0.02% per side and disappears at 0.05% | The verdict states it. The primary result stands |

## Checks on generated bars

| Case | Change | Must stay the same |
|---|---|---|
| G1 | Multiply one symbol's prices and dividends by a constant | Its scores, signals and net R |
| G2 | Replace every price p with K - p | R before costs and dividends. Support and resistance swap, and so do long and short. Exact ties in the overlap rule are left out |
| G3 | Change one symbol's bars | Zones, scores and signals of the other 11 |
