# Decision log
Dates are in UTC+2, the offset of the repository's commits.

- 2026-12-30 Bob approved Zone Quality v0 hardened protocol; ATLAS rejected as product.
- 2026-12-30 GPT amendments adopted (zone birth, next-open entry, stop-first, matched random, block bootstrap, UNDERPOWERED).
- 2026-12-31 v0.2 closed: universe 4 broad + 8 sectors, power endpoint Mean Net R, portfolio cap 6, ATR at pivot, cost sensitivity.
- Implementation: Claude Code lead, Codex independent reviewer, Ninja team decision authority. Phase 0 read-only first.
- 2026-12-31 Phase 0 audit approved; findings F1-F16 and the recommended decisions accepted. Approver: Bob.
- 2026-12-31 Governance: no Codex subscription. The Ninja team is the independent reviewer and Bob is the final approver. Replaces the roles in the Implementation entry above. Approver: Bob.
- 2026-12-31 F1 Data source: Alpaca dropped because its data starts in 2016. One provider supplies bars and dividends from 2009-01-01. OPEN: provider name. Spec section 3. Approver: Bob.
- 2026-12-31 F2 Too few trades: counts are checked first; UNDERPOWERED parks v0 and is not a failure. Spec sections 9, 10, 12. Approver: Bob.
- 2026-12-31 F3 Gates against the target edge: +0.15R mean gate kept. The fixed 10R drawdown limit is replaced by a simulated limit, frozen before the primary run. Spec sections 9-11. Approver: Bob.
- 2026-12-31 F4 End of 2021: last primary entry session is 2021-12-17. Spec section 4. Approver: Bob.
- 2026-12-31 F5 Trade books: separate high, middle and low books, with position limits inside each. Spec sections 6, 11. Approver: Bob.
- 2026-12-31 F6 Signal priority: higher quality score first, then section 2 symbol order. Spec section 11. Approver: Bob.
- 2026-12-31 F7 Prominence: most recent opposite pivot, 1 to 60 sessions back; none in the window scores 0. Spec section 8. Approver: Bob.
- 2026-12-31 F8 Random benchmark: same symbol, direction and calendar year; stop distance carried over in ATR units; mean net R compared. Spec section 9. Approver: Bob.
- 2026-12-31 F9 Bootstrap: trades assigned by entry session, 3,021-session resamples, percentile intervals; gates use the 5th percentile. Spec sections 9, 10. Approver: Bob.
- 2026-12-31 F10 Power analysis: returns shifted to +0.15R and actual results kept hidden. Spec section 9. Approver: Bob.
- 2026-12-31 F11 Near-zero R: no trade when the open is past the zone's far edge. Spec section 6. Approver: Bob.
- 2026-12-31 F12 Loose gates: net PF above 1.00 without any one symbol; at least 100 low-quality trades. Spec section 10. Approver: Bob.
- 2026-12-31 F13 Corporate actions: prices adjusted for splits and in-kind distributions only; dividends on the same split basis, booked on the ex-date. Spec section 3. Approver: Bob.
- 2026-12-31 F14 Warm-up zones: only zones confirmed from 2010-01-04 enter the test. Spec section 2. Approver: Bob.
- 2026-12-31 F15 Later stages: quarantine to 2026-12-31; prospective starts after the seal and is judged once, at 200 high-quality trades. Spec sections 4, 10. Approver: Bob.
- 2026-12-31 F16 Ten readings: missing bars stop the data gate until Bob rules (section 3); ATR start, exact touches, no rounding (5); prior-close condition (6); time exit before a new signal, open past the target, PF definition (7); only trades taken are counted, one master seed set at sealing (9). Text fixes in spec sections 2 and 11, this log and the implementation plan. Approver: Bob.
