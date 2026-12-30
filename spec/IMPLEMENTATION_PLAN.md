# Zone Quality Lab — Implementation plan (GPT proposal, saved at Bob's order 2026-12-31)
Amended 2026-12-31 for decisions F1-F16 and the new review roles. This is a summary: where it differs from the spec, the spec wins.
Roles: Claude Code lead engineer (builds to frozen spec), Ninja team independent reviewer, GPT reviews test logic/results, Bob final approver. Principle: code adapts to frozen spec, never reverse.
Queue: W1 -> Box Theory -> Zone Quality v0.2. Phase 0 read-only audit may start before implementation slot; no files/data touched.
Product: ZONE QUALITY LAB v0.2, Python, daily swing, one question (quality factors improve rejection outcomes?). Out of scope: Pine, options backtest, live/broker, intraday, new factors, optimization, ML.
Universe: SPY QQQ IWM DIA + XLK XLF XLE XLV XLI XLY XLP XLU. Warmup 2009, primary 2010-2021, quarantined 2022-2026, prospective 2027+.
Data: one provider for bars and dividends, name open (F1, spec section 3); pin the API version, pass feed SIP and the adjustment setting explicitly, America/New_York, 1Day. Dividends separate cash ledger (long credit/short debit, ex-date). Manifests + SHA256, data/runs not in Git. Data quality gate before any engine.
Engines: zones (pivot 2/2, confirm close 2nd right bar, ATR14 at pivot, width +-0.25ATR, max age 120 sessions after confirmation, invalidation close beyond far boundary >0.50ATR, lifecycle states, overlap tie-breaks verbatim from spec), quality (3 equal factors 0-2, medium reported not in primary comparison), signals/trades (first touch consumed, rejection close, next-open entry, stop far boundary+0.25ATR, target 1.50R, time exit close session 10, stop-first same bar, gap rules, skip entry past the zone's far edge), portfolio (separate high/middle/low books; per book 1R/trade, max 6 concurrent, max 1/symbol, skipped-capacity, daily equity incl unrealized+costs+dividends, drawdown from running peak), statistics (power, matched random 10k, block bootstrap 21-session joint blocks 10k, CIs, per-symbol), reports (manifests/ledgers/equity/final decision, every criterion pass/fail shown).
Acceptance gates: engineering (synthetic) -> data -> primary run -> quarantine review (only after primary pass + approval) -> prospective 2027+ -> options separate project.
Repo layout and phases 0-10 are listed below (Phase 0 read-only audit with traceability matrix; test-first each phase; no parallel agents writing same files; read-only auditors; Ninja team diff review per phase; deterministic checks over agent hooks).
Build rules: tests before logic; key tests no-lookahead, pivot timing, first-touch, invalidation/expiry, overlap, factor boundaries, signal/entry/gaps/stop-target/time-exit, dividends, capacity/concurrent/equity, block resampling, deterministic seed. Repo guards: frozen spec read-only, no data commit, keys env only, no live/broker, quarantine, no threshold change/optimization, no primary run just because code ready.
Stack: Python, uv, pandas/numpy/pyarrow/httpx, pytest/hypothesis, ruff/mypy, versions locked uv.lock; CI synthetic only.
Phase 0 prompt: full text in chat 2026-12-31 (read-only audit, stop if frozen files unavailable, report A-J, wait approval). After Phase 0: send report to GPT, review rule comprehension/ambiguity/lookahead, then Phase 1 only. Signal priority at full capacity: implement recorded rule; if absent in frozen source, raise as decision before portfolio engine.

## Repo layout
```
zone-quality-lab/
├── CLAUDE.md
├── README.md
├── pyproject.toml
├── uv.lock
├── .gitignore
├── spec/
│   ├── ZONE_QUALITY_TEST_v0.2.md
│   ├── preregistration/
│   ├── MANIFEST.json
│   └── DECISIONS.md
├── config/
│   ├── universe.yaml
│   └── frozen_run.yaml
├── src/
│   └── zone_quality/
│       ├── domain/
│       ├── data/
│       ├── zones/
│       ├── signals/
│       ├── execution/
│       ├── portfolio/
│       ├── statistics/
│       ├── reporting/
│       ├── governance/
│       └── cli.py
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── synthetic/
│   ├── property/
│   └── acceptance/
├── scripts/
│   ├── fetch_data.py
│   ├── validate_data.py
│   ├── run_research.py
│   └── verify_run.py
├── data/
│   ├── raw/
│   ├── processed/
│   └── manifests/
└── runs/
    ├── reports/
    └── audit/
```
`data/` and `runs/` stay out of Git. Required hashes and reports are kept in dedicated places.

## Phases
Each phase closes its acceptance tests before the next one starts.

| Phase | Work | Required output | Moves on when |
|---|---|---|---|
| 0. Repository and spec audit | Read the repo, frozen spec and decision log; no edits, no data | Audit report and gap list | Spec and files match |
| 1. Project foundation | Layout, Python setup, libraries, governance rules, tests | A project that runs and tests | Environment pinned, first tests pass |
| 2. Data engine | Download the provider's data, store it, audit it, record its hashes | Data files and manifest | Every data check passes |
| 3. Zone engine | Pivots, confirmation, zones, lifecycle, overlap | Zone ledger | No-lookahead tests pass |
| 4. Quality engine | The three factors and the frozen classes | Quality ledger | Factor bounds match the spec |
| 5. Signal engine | First touch, rejection conditions, signal log | Signal ledger | Touch and rejection rules match the spec |
| 6. Trade simulator | Entry, exit, gaps, stop, target, costs, dividends | Trade ledger | Every synthetic execution case passes |
| 7. Portfolio engine | Concurrent positions, capacity, equity curve, drawdown | Equity curve | Concurrent positions measured correctly |
| 8. Statistical engine | Power, matched random, resampling | Statistical results | Same hash and seed reproduce the run |
| 9. Reports and audit | Reports, reproduction of a run, independent review | Audit package | Independent review finds no critical errors |
| 10. Controlled research run | Primary period only, after every gate is approved | Final research report | Pass, Fail or Underpowered decision |
