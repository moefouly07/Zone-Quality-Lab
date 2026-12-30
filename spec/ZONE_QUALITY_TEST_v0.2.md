# Zone Quality Test v0.2 — Pre-registration (ready to seal)

Status: hypothesis approved by Bob 2026-12-30. ATLAS closed as product.
Research only, Python first, daily swing, rejection only. No Pine, no UI,
no fourth quality factor, no rescue filters.
Queue: W1 -> Box Theory -> Zone Quality v0. No code before sealing,
no run before its queue turn and Bob's go-ahead.
v0.2 closes GPT's four pre-seal objections (universe definition, power
analysis endpoint, portfolio drawdown reproducibility, mechanical details)
and corrects the Alpaca adjustment fact (section 3).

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
| SPY | Broad index (S&P 500) | Largest US equity ETF, desk primary | 1993-01-22 | 2010-01-04 |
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

All 12 funds predate the primary period, so every symbol has full
2010-01-04 (first session of 2010) onward coverage; no symbol enters
late. The data manifest must still record each symbol's first returned
bar and bar count, and any gap vs the exchange calendar, before any run.
Warm-up: indicators (ATR14, pivots, volume averages) may use bars from
2009-01-01 so the first testable zone can confirm in January 2010;
warm-up bars produce no trades and are excluded from all statistics.

## 3. Data (frozen)
- Single historical source, recorded with feed, API version, pull date
  and dataset hash in the manifest. Dataset frozen at pull; provider
  retroactive revisions after the pull do not enter the test.
- Feed: SIP consolidated. Timezone: America/New_York. Daily RTH bars.
- Price OHLC: split-adjusted only (NOT dividend-adjusted), so historical
  zone/stop/target levels match tradable prices.
- Volume: split-adjusted.
- Dividends: separate cash-flow accounting. A long position held over an
  ex-dividend date receives the cash dividend; a short position pays it.
  Dividends never move zone, stop, or target prices.
- Alpaca adjustment fact (corrected v0.2): Alpaca's official historical
  API default is adjustment=raw; official options are raw / split /
  dividend / spin-off / all, and the official default feed is SIP. Our
  local desk CLI wraps this with its OWN default adjustment=split
  (bin/alpaca_quotes.py) — a local setting, not Alpaca's default. The
  pull must therefore explicitly pass adjustment=split and feed=sip and
  the manifest must record both values as sent, never rely on either
  layer's default. Raw or dividend-adjusted prices invalidate the run.
- Missing/duplicate bars: audited and reported in manifest; no silent fills.
- Earnings days of constituent companies are NOT excluded (ETFs, not
  single stocks); constituent earnings are part of normal ETF movement.

## 4. Periods
- Primary (training/test): 2010-01-01 to 2021-12-31.
- Quarantined historical validation: 2022-01-01 to 2026-12-29. NOT a clean
  independent holdout: the team has studied these symbols and run other
  strategies on this period. Opened only after primary passes all gates.
- Forward paper validation: 2027+ after spec freeze. Strongest later
  confirmation; required before any options paper phase.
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
  entry.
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

## 6. Rejection signal (mathematical)
- Support rejection: Low <= Zone Upper AND Close > Zone Upper.
- Resistance rejection: High >= Zone Lower AND Close < Zone Lower.
- Signal confirmed at that daily close. Entry: next session open.
- If next open is already beyond the stop level, no trade (signal void,
  recorded as skipped-gap, not a loss).
- One open position per symbol maximum; a new signal on a symbol with an
  open position is recorded but not traded (no overlapping trades/symbol).

## 7. Trade execution (frozen)
- Long stop: Zone Lower - 0.25 x ATR14(pivot).
- Short stop: Zone Upper + 0.25 x ATR14(pivot).
- R = |entry - stop|. Target: 1.50R from actual entry price.
- Time exit counting (frozen): entry session = session 1; exit at the
  close of session 10, i.e. the 9th session after the entry session.
  Stop/target are live from the entry session onward, including session 1
  (entry at open, stop/target checked against that session's range; if
  both touched in any session, stop first).
- Same-bar stop+target touch: stop fills first.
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

## 8. Quality factors (3, equal weight, each 0-2, known at decision time)
All inputs known no later than zone confirmation, except freshness whose
rule is frozen here; score never updated with later price reaction.
1. Pivot prominence: distance from pivot price to the nearest opposite
   pivot within prior 60 sessions, in ATR14(pivot) units.
   <1.0 ATR = 0; 1.0-2.0 ATR = 1; >2.0 ATR = 2.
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
- Power analysis BEFORE the primary run, simulated on primary-period data
  only, with frozen assumptions recorded in the trial log: power >= 80%,
  one-sided alpha 5%, target effect +0.15R, return distribution taken
  from primary-period rejection trades (all quality groups) resampled by
  joint calendar blocks (below). The simulation estimates BOTH (a) power
  for the primary endpoint test and (b) the probability of passing ALL
  acceptance gates in section 10 jointly; required N is the smallest N
  achieving >= 80% on (a), and (b) is reported alongside.
- Required N = MAX(200, N_from_power_analysis) high-quality trades.
- If available high-quality trades < required N: verdict UNDERPOWERED —
  neither pass nor fail. Forbidden responses: opening the quarantined
  period, loosening thresholds, adding factors/filters, extending into
  validation data to top up sample.
- Matched random benchmark: 10,000 simulations preserving symbols,
  direction mix, trade count, holding rules, stop/target rules, overlap
  constraints and calendar constraints; only entry timing randomized.
- Block bootstrap (frozen design): resample JOINT calendar blocks — the
  same calendar block is drawn for all 12 symbols together, preserving
  cross-symbol correlation and same-day clustering. Block length frozen
  at 21 sessions (one trading month), circular blocks over the primary
  period, 10,000 resamples, seed recorded in the trial log. Confidence
  intervals for PF, mean net R and the high-vs-low difference all come
  from this joint block bootstrap, never iid trade resampling.
- Secondary tests (declared now, reported regardless): high-vs-low quality
  gradient with joint block-bootstrap CI; per-symbol results;
  delete-best-trade robustness; 0.05% cost sensitivity. No other tests
  may be promoted after seeing results.
- Trial log: every run, including failures and UNDERPOWERED, recorded.
  Desk-level multiple comparisons acknowledged: this is not the desk's
  first hypothesis, so a marginal pass is weaker evidence than nominal 5%.

## 10. Acceptance gates (primary period, all required)
- High-quality trades >= required N (section 9).
- Point net PF >= 1.30.
- 95% joint block-bootstrap lower bound of net PF > 1.00.
- Mean net R >= +0.15 (primary endpoint).
- Max portfolio drawdown <= 10R (section 11 definition).
- Delete best trade: PF remains > 1.00.
- Beats 95th percentile of matched random (10,000 sims).
- High-quality mean net R exceeds low-quality by >= 0.10R/trade, with
  joint block-bootstrap CI reported.
- No single symbol or single trade manufactures the pass (per-symbol table).
Then, and only then, quarantined validation 2022-2026:
- PF >= 1.10 and mean net R > 0. Labeled quarantined, never "clean holdout".
Forward paper validation 2027+ follows before any options phase.
Stock/ETF PF is not options PF: theta, IV and spread can erase a real
underlying edge; options only as a later paper phase (Ask entry/Bid exit).

## 11. Portfolio accounting and drawdown (reproducible definition)
- Risk allocation (frozen): every trade risks exactly 1R of portfolio
  risk units, regardless of symbol or concurrent positions. No
  compounding, no resizing, no leverage inside the test.
- Exposure cap (frozen): maximum 6 concurrent open positions across the
  universe (one per symbol already enforced). A signal arriving while 6
  positions are open is recorded as skipped-capacity, not traded, and
  counted in the report. Cap binds rarely by design; its purpose is a
  bounded, reproducible portfolio, not return optimization.
- Daily equity curve: E(t) = sum over all trades of realized net R for
  trades exited on or before t, plus unrealized net R (mark to that
  session's close, costs charged at entry only until exit) for open
  trades. Computed every session of the primary period, in R units.
- Drawdown: max over t of (running peak of E up to t) - E(t), in R.
  Gate: <= 10R. Because each trade is 1R and concurrency is capped at 6,
  portfolio R has a fixed meaning independent of trade ordering.
- Per-symbol and per-trade statistics remain as in sections 9-10; the
  portfolio curve is the sole drawdown source.

## 12. Closure rule
Failure of any primary gate closes v0. No retuning weights, thresholds,
definitions, or universe on the same data. Any material change is a new
hypothesis requiring new validation data. Success permits only the next
validation stage — never a claim of a proven profitable strategy.

## 13. Remaining decisions for Bob at sealing
- Seal v0.2 as-is, or amend any frozen number above before sealing (after
  sealing, amendments = new version, validation period not reusable).
- Queue position confirmed behind W1 and Box Theory.
