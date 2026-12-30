# Zone Quality Test v0.2 — Pre-registration (amended, not sealed)

Status: hypothesis approved by Bob 2026-12-30. ATLAS closed as product.
Amended 2026-12-31 with decisions F1-F16 (spec/DECISIONS.md).
Open: the data provider's name (F1, section 3).
Research only, Python first, daily swing, rejection only. No Pine, no UI,
no fourth quality factor, no rescue filters.
Queue: W1 -> Box Theory -> Zone Quality v0. No code before sealing,
no run before its queue turn and Bob's go-ahead.
v0.2 closes GPT's four pre-seal objections (universe definition, power
analysis endpoint, portfolio drawdown reproducibility, mechanical details).

## 1. Hypothesis
Confirmed daily support/resistance zones with higher pre-registered quality
score produce better rejection-trade outcomes than lower-quality zones, and
beat a matched random-entry benchmark after costs.

## 2. Universe (frozen) — 4 broad indices + 8 sectors, NOT 12 sectors
The universe is 12 ETFs by construction: 4 broad-market indices plus 8
Select Sector SPDRs. It is not the 11 GICS sectors and must never be
described as "12 sector ETFs". The 8 sectors are the liquid, long-history
SPDR sectors; the 3 omitted GICS sectors (Materials XLB, Real Estate XLRE,
Communication XLC) are omitted because XLRE (2015) and XLC (2018) lack
full primary-period history and XLB was excluded to keep the frozen count
at 12 with broad-index representation. This choice was made 2026-12-30
before any results; survivorship/choice bias is declared as a limitation.
No symbol swaps after sealing.

| Symbol | Role | Selection criterion | Fund inception | Data start in test |
|---|---|---|---|---|
| SPY | Broad index (S&P 500) | First US-listed ETF, desk primary | 1993-01-22 | 2010-01-04 |
| QQQ | Broad index (Nasdaq-100) | Desk primary tech index | 1999-03-10 | 2010-01-04 |
| IWM | Broad index (Russell 2000) | Small-cap representation | 2000-05-22 | 2010-01-04 |
| DIA | Broad index (Dow 30) | Blue-chip representation | 1998-01-14 | 2010-01-04 |
| XLK | Sector: Technology | Select Sector SPDR, liquid | 1998-12-22 | 2010-01-04 |
| XLF | Sector: Financials | Select Sector SPDR, liquid | 1998-12-22 | 2010-01-04 |
| XLE | Sector: Energy | Select Sector SPDR, liquid | 1998-12-22 | 2010-01-04 |
| XLV | Sector: Health Care | Select Sector SPDR, liquid | 1998-12-22 | 2010-01-04 |
| XLI | Sector: Industrials | Select Sector SPDR, liquid | 1998-12-22 | 2010-01-04 |
| XLY | Sector: Consumer Discretionary | Select Sector SPDR, liquid | 1998-12-22 | 2010-01-04 |
| XLP | Sector: Consumer Staples | Select Sector SPDR, liquid | 1998-12-22 | 2010-01-04 |
| XLU | Sector: Utilities | Select Sector SPDR, liquid | 1998-12-22 | 2010-01-04 |

All 12 funds predate the primary period, so no symbol enters late. Full
coverage from 2010-01-04 (first session of 2010) onward depends on the
provider chosen in section 3. The data manifest must still record each
symbol's first returned bar and bar count, and any gap vs the exchange
calendar, before any run.
Warm-up: indicators (ATR14, pivots, volume averages) may use bars from
2009-01-01 so the first testable zone can confirm in January 2010;
warm-up bars produce no trades and are excluded from all statistics.
Only zones confirmed on or after 2010-01-04 enter the test. Earlier zones
are ignored, including in the overlap rule. Pivots from 2009 can still
serve as opposite pivots for prominence.

## 3. Data (frozen)
- Source: [provider], for both bars and dividends. It must cover all 12
  symbols from 2009-01-01 and offer split-only prices, or raw prices with
  split factors from the same provider. A source that fails this is
  rejected before any run. OPEN (F1): Bob names the provider before sealing.
- Single historical source, recorded with feed, API version, pull date
  and dataset hash in the manifest. Dataset frozen at pull; provider
  retroactive revisions after the pull do not enter the test.
- Feed: SIP consolidated. Timezone: America/New_York. Daily RTH bars.
- Price OHLC: NOT dividend-adjusted, so historical zone/stop/target levels
  match tradable prices. Prices are adjusted for splits and for in-kind
  distributions of fund shares, and for nothing else. Known case: XLF,
  ex-date 2016-09-19. In-kind distributions create no cash entry.
- Volume: split-adjusted.
- Dividends: separate cash-flow accounting. A long position held over an
  ex-dividend date receives the cash dividend; a short position pays it.
  Dividends never move zone, stop, or target prices. Dividends come from
  the same provider as prices and use the same split basis. A trade
  receives or pays a dividend if it is still open after the close of the
  session before the ex-date. The amount is booked on the ex-date.
- Pull settings: the pull must explicitly pass the adjustment and feed
  settings and the manifest must record the values as sent, never rely on
  a default. Dividend-adjusted prices invalidate the run, and so do raw
  prices used without the provider's split factors.
- Missing/duplicate bars: audited and reported in manifest; no silent
  fills. Any missing or duplicate session fails the data gate until Bob
  rules on it.
- Earnings days of constituent companies are NOT excluded (ETFs, not
  single stocks); constituent earnings are part of normal ETF movement.

## 4. Periods
- Primary (training/test): 2010-01-01 to 2021-12-31. The last entry
  session of the primary period is 2021-12-17, so session 10 falls on or
  before 2021-12-31. Later signals are recorded as skipped-period-end.
  Every later stage ends the same way.
- Quarantined validation runs from 2022-01-01 to 2026-12-31. Historical,
  NOT a clean independent holdout: the team has studied these symbols and
  run other strategies on this period. Opened only after primary passes
  all gates.
- Prospective validation starts at the first session after the seal, and
  not before 2027-01-04. Forward paper only. Strongest later confirmation;
  required before any options paper phase.
- Power analysis uses primary-period data only.

## 5. Zone definition (deterministic)
- Pivot: swing high/low with 2 left bars + 2 right bars (strictly higher/
  lower than all four; ties = no pivot).
- Confirmation: close of the second right bar. Zone is knowable only after
  confirmation; no retroactive use of the pivot bar date.
- ATR reference (frozen for ALL uses): Wilder ATR14 computed at the pivot
  bar, using bars up to and including the pivot bar only. Zone width,
  decisive-close margin, stop margin and quality prominence all use this
  same ATR14(pivot). ATR is never recomputed at confirmation, touch or
  entry. The only exception is the random benchmark (section 9).
- ATR start: simple average of the first 14 true ranges of 2009.
- Zone: pivot price +/- 0.25 x ATR14(pivot).
  Support zone from a swing low; resistance zone from a swing high.
- Age/expiry: 120 sessions counted from confirmation (confirmation session
  = session 0; zone eligible sessions 1..120 after confirmation), or
  earlier decisive close (below), whichever first.
- Decisive close ending a zone: daily close beyond the far edge by more
  than 0.50 x ATR14(pivot) — support: close < zone_lower - 0.50 ATR;
  resistance: close > zone_upper + 0.50 ATR. Fixed margin, no discretion.
- First touch: first session after confirmation whose range intersects the
  zone. The first touch is CONSUMED whether or not a rejection signal
  occurs. No second chance on the same zone.
- Overlap / tie-break rule (deterministic, total order): if one bar touches
  multiple eligible zones of the same symbol, only ONE zone is evaluated,
  chosen by this exact order: (1) smallest |pivot price - bar close|;
  (2) earlier confirmation date; (3) earlier pivot date; (4) support
  before resistance; (5) lower pivot price. All other touched zones have
  their first touch consumed by that bar as well (same price movement is
  never counted as multiple independent observations), but produce no trade.
- A zone that expires untouched produces no observation.
- Exact touches: a price exactly at a zone edge, stop or target counts as
  a touch.
- Rounding: levels, scores and ratios are never rounded.

## 6. Rejection signal (mathematical)
- Support rejection: Low <= Zone Upper AND Close > Zone Upper AND prior
  session's Close >= Zone Lower.
- Resistance rejection: High >= Zone Lower AND Close < Zone Lower AND prior
  session's Close <= Zone Upper.
- The prior-close condition excludes zones reached from the wrong side: a
  rise through support from below is not a rejection.
- Signal confirmed at that daily close. Entry: next session open.
- If the next open is below zone_lower for a long, or above zone_upper for
  a short, no trade is taken and the signal is recorded as skipped-gap.
  R is therefore never less than 0.25 x ATR14(pivot). The signal is void,
  not a loss.
- One open position per symbol maximum within each book (section 11); a
  new signal on a symbol with an open position is recorded but not traded
  (no overlapping trades/symbol).

## 7. Trade execution (frozen)
- Long stop: Zone Lower - 0.25 x ATR14(pivot).
- Short stop: Zone Upper + 0.25 x ATR14(pivot).
- R = |entry - stop|. Target: 1.50R from actual entry price.
- Time exit counting (frozen): entry session = session 1; exit at the
  close of session 10, i.e. the 9th session after the entry session.
  Stop/target are live from the entry session onward, including session 1
  (entry at open, stop/target checked against that session's range; if
  both touched in any session, the same-bar rule below applies).
- Time exit and new signal at one close: the exit comes first, so the
  symbol and slot are free.
- Same-bar stop+target touch: stop fills first. Exception: if a session
  opens at or past the target and touches the stop later, the target
  fills, because the open comes first.
- Gap through stop: fill at that session's open.
- Gap through target: conservative fill at target price (no windfall).
- Costs (frozen): 0.02% per side is the TOTAL assumed cost per side,
  inclusive of commission, half-spread and slippage, applied to entry and
  exit notional. Dividends accounted separately per section 3.
- Cost sensitivity (mandatory report, not a gate): rerun the identical
  trade list at 0.05% per side total cost and report PF and mean net R.
  If the edge exists only at 0.02%, that fragility is stated in the
  verdict; the sensitivity run never replaces the primary result.
- Results recorded in R multiples net of costs and dividends.
- Net PF (profit factor): total winning net R divided by total losing net
  R, taken as a positive number.

## 8. Quality factors (3, equal weight, each 0-2, known at decision time)
All inputs known no later than zone confirmation, except freshness whose
rule is frozen here; score never updated with later price reaction.
1. Pivot prominence: distance from pivot price to the nearest opposite
   pivot within prior 60 sessions, in ATR14(pivot) units.
   <1.0 ATR = 0; 1.0-2.0 ATR = 1; >2.0 ATR = 2.
   The nearest opposite pivot is the most recent one whose bar falls 1 to
   60 sessions before this pivot's bar. Distance is the opposite swing
   high minus this swing low for support, and this swing high minus the
   opposite swing low for resistance. A negative distance scores 0. If the
   window holds no opposite pivot, the score is 0 and the case is logged.
2. Relative volume: pivot-bar volume / 20-session average volume ending
   the session before the pivot bar.
   <0.80 = 0; 0.80-1.20 = 1; >1.20 = 2.
3. Zone freshness: sessions from confirmation to first touch.
   >60 = 0; 21-60 = 1; <=20 = 2.
- Total score 0-6. High quality: 4-6. Low quality: 0-2. Middle: 3.
- Primary portfolio: high-quality trades only.
- Low-quality trades: comparison sample for the quality-gradient test.
- Middle group (score 3): recorded and reported, excluded from both the
  primary portfolio and the high-vs-low test (no post-hoc reassignment).

## 9. Statistical protocol (binding)
- Primary endpoint (single, pre-declared): Mean Net R per high-quality
  trade, net of 0.02%/side costs and dividends.
- Hypotheses: H0: Mean Net R <= 0. H1 (target effect): Mean Net R =
  +0.15R, the minimum economically meaningful edge.
- Sample-size checks run first and use trade counts only. If one fails,
  the verdict is UNDERPOWERED, no outcome statistic is reported, and
  section 12 does not apply. v0 is then parked until a new version is
  approved. All other gates are evaluated only after the sample-size
  checks pass.
- Power analysis BEFORE the primary run, simulated on primary-period data
  only, with frozen assumptions recorded in the trial log: power >= 80%,
  one-sided alpha 5%, target effect +0.15R, return distribution taken
  from primary-period rejection trades (all quality groups) resampled by
  joint calendar blocks (below). The simulation estimates BOTH (a) power
  for the primary endpoint test and (b) the probability of passing the
  acceptance gates in section 10 jointly; required N is the smallest N
  achieving >= 80% on (a), and (b) is reported alongside.
- Power method: Input is the net R of every rejection trade in the primary
  period, with its entry session and daily R path. The pooled mean is
  subtracted and +0.15R is added to each trade. Samples are built from
  joint 21-session blocks until N trades are reached. Each drawn trade is
  kept with probability equal to the high-quality share of all trades. N
  rises from 200 in steps of 25, with 2,000 samples per step and 1,000
  bootstrap resamples per sample.
- Part (b) covers every gate that trade records allow. It leaves out the
  random benchmark and the high-vs-low gate, so it is reported as an upper
  limit.
- Power blinding: The module outputs only trade counts, required N, power,
  part (b) and the drawdown limit. It never shows or saves the pooled mean,
  PF, win rate or any group result.
- Power report: The +0.15R gate is deliberately stricter than the power
  target. The power report shows the chance of passing at true edges of
  +0.15R, +0.20R, +0.25R and +0.30R.
- Required N = MAX(200, N_from_power_analysis) high-quality trades. Every
  sample count includes only trades actually taken, after all skips.
- If available high-quality trades < required N: verdict UNDERPOWERED —
  neither pass nor fail. Forbidden responses: opening the quarantined
  period, loosening thresholds, adding factors/filters, extending into
  validation data to top up sample.
- Matched random benchmark: 10,000 simulations preserving symbols,
  direction mix, trade count, holding rules, stop/target rules, overlap
  constraints and calendar constraints; only entry timing randomized.
  Each run replaces every high-quality trade with one random entry in the
  same symbol, direction and calendar year, within the date limits of
  section 4. Entry is at the drawn session's open. The stop distance is
  the real trade's entry-to-stop distance in ATR14(pivot) units, applied
  to ATR14 as of the prior session. Target, time exit, gap, cost and
  dividend rules are unchanged. A draw that breaks the one-per-symbol or
  six-position limit is redrawn. The gate compares mean net R with the
  95th percentile of the 10,000 run means.
- Block bootstrap (frozen design): resample JOINT calendar blocks — the
  same calendar block is drawn for all 12 symbols together, preserving
  cross-symbol correlation and same-day clustering. Block length frozen
  at 21 sessions (one trading month), circular blocks over the primary
  period, 10,000 resamples. Confidence intervals for PF, mean net R and
  the high-vs-low difference all come from this joint block bootstrap,
  never iid trade resampling.
- Bootstrap details: A trade belongs to the session of its entry. Each
  resample joins random circular 21-session blocks until it has 3,021
  sessions, cutting the last block to fit. Intervals are percentile
  intervals, reported two-sided at 95%. Gates use the one-sided 95% lower
  bound, the 5th percentile. The net PF bound is also the test of H0,
  because net PF is above 1 exactly when mean net R is above 0.
- Random seeds: one master seed for every simulation, written into this
  spec at sealing and recorded in the trial log.
  Master seed: [set at sealing].
- Secondary tests (declared now, reported regardless): high-vs-low quality
  gradient with joint block-bootstrap CI; per-symbol results;
  delete-best-trade robustness; 0.05% cost sensitivity. No other tests
  may be promoted after seeing results.
- Trial log: every run, including failures and UNDERPOWERED, recorded.
  Desk-level multiple comparisons acknowledged: this is not the desk's
  first hypothesis, so a marginal pass is weaker evidence than nominal 5%.

## 10. Acceptance gates (primary period, all required)
Sample-size checks, run first:
- High-quality trades >= required N (section 9).
- The high-vs-low gate needs at least 100 low-quality trades. With fewer,
  the verdict is UNDERPOWERED.

Outcome gates:
- Point net PF >= 1.30.
- One-sided 95% joint block-bootstrap lower bound (5th percentile) of net
  PF > 1.00.
- Mean net R >= +0.15 (primary endpoint).
- Maximum portfolio drawdown must not exceed the 95th percentile of
  simulated maximum drawdown for a true mean of +0.15R at the available
  trade count. The limit is computed in the power analysis and frozen in
  the trial log before the primary run. (Drawdown: section 11.)
- Delete best trade: PF remains > 1.00.
- Mean net R beats 95th percentile of matched random (10,000 sims).
- High-quality mean net R exceeds low-quality by >= 0.10R/trade, with
  joint block-bootstrap CI reported.
- Net PF stays above 1.00 when any one symbol is removed, checked for all
  12 symbols. (Per-symbol table reported.)

Then, and only then, quarantined validation 2022-2026:
- PF >= 1.10 and mean net R > 0. Labeled quarantined, never "clean holdout".

Prospective (forward paper) validation follows before any options phase:
- It is judged once, when 200 high-quality trades have closed. It passes
  if net PF is at least 1.10 and mean net R is above 0. Until then only
  trade counts are reported.

Stock/ETF PF is not options PF: theta, IV and spread can erase a real
underlying edge; options only as a later paper phase (Ask entry/Bid exit).

## 11. Portfolio accounting and drawdown (reproducible definition)
- Risk allocation (frozen): every trade risks exactly 1R of portfolio
  risk units, regardless of symbol or concurrent positions. No
  compounding, no resizing, no leverage inside the test.
- Trade books: High, middle and low trades run in three separate books.
  The one-position-per-symbol rule and the six-position cap apply within
  each book. Only the high book is the primary portfolio.
- Exposure cap (frozen): maximum 6 concurrent open positions per book
  across the universe (one per symbol already enforced). A signal arriving
  while 6 positions are open is recorded as skipped-capacity, not traded,
  and counted in the report. Cap binds rarely by design; its purpose is a
  bounded, reproducible portfolio, not return optimization.
- Signal priority: Slots are counted at the signal close, after that
  session's exits. If signals outnumber free slots, they are taken by (1)
  higher quality score, then (2) symbol order in the section 2 table. The
  rest are recorded as skipped-capacity. A slot freed later is not
  refilled from that session's signals.
- Daily equity curve: E(t) = sum over all trades in the book of realized
  net R for trades exited on or before t, plus unrealized net R (mark to that
  session's close, costs charged at entry only until exit) for open
  trades. Computed every session of the primary period, in R units.
- Drawdown: max over t of (running peak of E up to t) - E(t), in R.
  Gate: the section 10 limit, on the high book. Because each trade is 1R
  and concurrency is capped at 6, portfolio R has a fixed meaning. Results
  still depend on which signals get the slots.
- Per-symbol and per-trade statistics remain as in sections 9-10; the
  portfolio curve is the sole drawdown source.

## 12. Closure rule
Failure of any primary gate closes v0. UNDERPOWERED is not a failure
(section 9). No retuning weights, thresholds, definitions, or universe on
the same data. Any material change is a new hypothesis requiring new
validation data. Success permits only the next validation stage — never a
claim of a proven profitable strategy.

## 13. Remaining decisions for Bob at sealing
- Name the data provider in section 3 (F1).
- Write the master seed into section 9 (F16).
- Seal v0.2 as amended, or amend any frozen number above before sealing
  (after sealing, amendments = new version, validation period not
  reusable).
- Queue position confirmed behind W1 and Box Theory.
