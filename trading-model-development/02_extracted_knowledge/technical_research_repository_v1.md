# TECHNICAL RESEARCH REPOSITORY — HANDOVER FOR TECHNICAL REVIEW & IMPLEMENTATION
**Project:** Quantitative Forex/Index Trading Model Development
**Version:** 1.0 | **Date:** 2026-12-06
**Prepared per:** Master Prompt — Trading Model Research Extraction, Consolidation & Technical Specification
**Status of research phase:** CLOSED (no further collection required). This document is the consolidated handover.

---

# PART A — CONSOLIDATED KNOWLEDGE BASE (Phases 1–2)

## A.1 Evidence Classification Legend (applied throughout)
| Tag | Meaning |
|---|---|
| **[FACT]** | Established, verifiable (verified track record, mechanical definition, documented microstructure phenomenon) |
| **[FINDING]** | Research finding from a credible source, not independently re-verified |
| **[THEORY]** | Internally coherent framework with plausible mechanism; lacks rigorous statistical validation |
| **[HYPOTHESIS]** | Proposed, testable, unproposed-for-now claim |
| **[CLAIM]** | Unverified practitioner assertion; treat as marketing noise until tested |

## A.2 Source Index
| ID | Source | Type | Tier |
|---|---|---|---|
| S1 | ICT-Trading-Strategy-1.pdf | Educational summary of ICT methodology | Secondary |
| S2 | Market-Structure-Shift.pdf | Educational article on MSS | Secondary |
| S3 | MarketStructure.pdf — Larry Williams Part 1 (MQL5 swing indicator, 42pp) | Primary-derived, complete code | High |
| S4 | Williams Part 2 (MQL5 Expert Advisor, 52pp) + MQL5 forum thread | Primary-derived, complete code; thread contains no corrections | High |
| S5 | ICT MMXM/AMD article (theinnercircletraders.com) | ICT canon, updated July 2026 | Medium |
| S6 | TradingFinder MMXM indicator page (Pine source described) | Practitioner implementation | Medium |
| S7 | TradingFinder FVG Setup 01 indicator page | Practitioner implementation w/ full parameter list | Medium |
| S8 | FluxCharts + VaultX premium/discount guides | Definition sources | Medium |
| S9 | Malaysian SnR Daytrading.pdf + December situational notes | Practitioner heuristic | Low-Medium |
| S10 | Purple Trading "Legends of Trading Part 2" (Williams fact-check) | Verified journalism | High (for the record only) |
| S11 | FundedNext playbook screenshots (daily/hourly/M15 buy programs) | Practitioner checklists | Low-Medium |
| S12 | ~44 concept screenshots (PD array taxonomy, sweeps vs runs, OTE, killzones) | Study notes | Low-Medium |
| S13 | pandas 3.1.2 docs (incl. Time Series/Date Functionality, 174pp) + VectorBT Features | Stack reference | Documentation |
| S14 | TradingFinder "Learn Trading Strategy" (TA/FA education) | Generic risk-framework source | Low |

## A.3 Established Decisions (DO NOT REVISIT without new evidence)
1. **Stack:** Python pandas 3.1.2 + vectorbt (S13). Execution semantics: signals at close N execute at close N+1 (vectorbt default; mirrored in all specs).
2. **Timeframe hierarchies (preserved exactly as established):**
   - M > D > H (monthly context, daily intermediate, hourly execution)
   - W > 4H > 15m
   - D > H > 5m
   - 4H > 15m > 1m
   These are NOT interchangeable; each maps a specific context→execution chain (see model specs).
3. **Timezone convention:** data stored tz-aware UTC; analysis/display America/New_York; killzone hours anchored to NY local time, DST-tested.
4. **Instrument scope (initial):** EURUSD + US100 (NQ) — most represented in corpus.
5. **Corpus freeze:** knowledge collection is closed; remaining work is engineering, data, measurement.

## A.4 Consolidated Concept Taxonomy

### A.4.1 Market Structure (Williams mechanical system — [FACT] as definition; predictive value [HYPOTHESIS])
- STH/STL: bar high exceeds adjacent bars' highs (STH); lowest bar between two higher lows (STL). Fractal, parameter-free except confirmation delay.
- ITH/ITL: ST point sticking out between two ST points of the same type.
- ITR: range between ITH and ITL. STR: range after a swing point leaving an FVG.
- Confirmation: ITH/ITL confirmed after **2 STRs**.
- Holding rule: ITH/ITL holds if Fair Value Area respected; FVGs created *into* the range (disrespect) ⇒ level likely fails, becomes target.
- Cycle: institutions always seeking liquidity OR offering fair value — two-state machine.
- Signal timing: evaluated **only at new-bar open** (swings fully formed).

### A.4.2 ICT / SMC Concept Set ([THEORY] as a system; individual elements tagged)
- Liquidity: buy-side above swing/old highs; sell-side below swing/old lows; equal highs/lows = pools. Sweep (raid→reversal) vs Run (trend continuation through liquidity) — distinguished by post-event structure reaction [FINDING-level pattern, base rates unknown].
- Structure events: Displacement (forceful move leaving FVGs) → BOS (continuation) / CHoCH (reversal) / MSS (reversal with displacement) / CISD (change in state of delivery).
- PD Array variants (definitions from S12/S6/S7): FVG/BISI/SIBI; Volume Imbalance; Liquidity Void; Order Block; Breaker Block; Inversion (IFVG); Propulsion Block; Suspension Block; Rejection Block; Immediate Rebalance; Balanced Price Range (overlapping BISI+SIBI); NWOG/NDOG; ORG; Old Highs/Lows.
- Premium/Discount [now quantified, S8]: dealing range = Fib 0→1 anchored swing low→high; 0–0.5 discount, 0.5–1.0 premium, 0.5 equilibrium. Buys in discount, sells in premium.
- OTE: 61.8–78.6% Fib retracement of expansion [CLAIM — no demonstrated superiority over control bands].
- DOL/ERL/IRL/LRL: draw on liquidity; external/internal range liquidity; low-resistance liquidity (failure swings) = preferred targets.
- MMXM/AMD: six phases on the PO3 skeleton; Origin Consolidation (curve origin) → staged distribution → Smart Money Reversal (curve end); entry **only on 2nd distribution leg**; buy model IRL→ERL, sell ERL→IRL. Turtle Soup vs SMR vs Rejection Block distinguished by origin condition.
- Time model: killzones London 2–5 / NY 7–10 / London close; Silver Bullet 8:30–9:30; lunch macro 11:50–12:10; Judas Swing; Asian range; midnight open; weekly PO3; NFP manipulation pattern. [THEORY/CLAIM — time rules lack encoded liquidity-regime conditioning; December notes warn of degradation in thin liquidity S9]

### A.4.3 FVG Reference Parameters (from S7 — practitioner defaults, to be transcribed & treated as free parameters)
- FVG Detector Multiplier Factor (gap = ATR × factor)
- FVG Validity Period (bars) — expiry
- Mitigation Level — partial-fill definition
- Pivot Period (market structure detector)
- Demand/Supply FVG classification; Low-Risk Zone flag; major CHoCH/BOS lines
- Setup logic: FVG near key S/R; buy on retest after high break + volume; sell after prior-low break.

## A.5 Overlaps, Conflicts, Resolutions
| # | Issue | Positions | Resolution path |
|---|---|---|---|
| 1 | Discretionary (ICT) vs mechanical (Williams) structure | Same swing foundations; Williams is codable, ICT requires narrative | Use Williams as the operational layer; ICT elements only where formalizable (Tier-2 specs) |
| 2 | Immediate entry (Liquidity Sweep) vs patient entry (MMXM 2nd leg) | Different trade types | Model as separate strategies S2 vs S3, never merged |
| 3 | MSS vs liquidity grab | Both break structure; distinction only visible ex-post | Acknowledged epistemic limit; test post-break behavior as a feature, not a label |
| 4 | OB/FVG role ambiguity (retracement vs reversal) | MassCRT: retracement tools; ICT PDF: also entries/targets | Classify by context in labeling convention; do not assume one role |
| 5 | Killzone stability vs December degradation | Time rules asserted as stable; same corpus warns of regime dependence | Killzones as testable features with liquidity-regime interaction term |
| 6 | OTE Fib optimality | 61.8–78.6% conventional | Ablate vs. control bands in Tier 3 |

## A.6 Williams Fact-Check (S10) [FACT with caveats]
1987 U.S. Investment Championship: $10,000 → $1.1M+ (11,300%) in 12 months, real money. Michelle Williams: 1,000% at 17 (3rd all-time). Caveats on record: extreme risk (est. up to 4× risk per trade), win rate unknown (must have been well above 50%), **not a replicable risk profile** — verified achievement, not a transferable strategy.

---

# PART B — INDIVIDUAL MODEL SPECIFICATIONS (Phase 3)

## MODEL S1 — Williams Market Structure EA (the reference implementation)
**A. Identification:** S1-WilliamsStructure | Classification: mechanical trend-following structure system | Principle: trade confirmed swing structure breaks | Market: any liquid FX/index | Conditions: trending regimes.
**B. Foundation:** Williams fractal swing hierarchy (A.4.1). Variables: OHLC bars only. Dependencies: none beyond bar data. Parameters: swing confirmation delay (new-bar evaluation), direction filter, R:R setting, trailing-stop step, sizing mode.
**C. Logic:** Entry long at new-bar open when a short-term swing low is confirmed (mirror for short). Stop: below/above the confirming swing point (structure-based). Target: configurable fixed R:R. Optional step trailing stop. Sizing: fixed-fraction (default 2% risk) or manual.
**D. Multi-timeframe:** single execution timeframe by design; structure read on execution TF. Hierarchy mapping: D>H for swing version; 4H>15m or 15m>1m for intraday variant (to be validated).
**E. Assumptions:** swings mark real turning points [HYPOTHESIS]; execution at next bar open [assumption to match vectorbt]; no gaps/slippage beyond cost model.
**F. Testing:** 5–10 yr 1-min data aggregated to test TFs; metrics: expectancy, PF, max DD, win rate, tail ratio; benchmarks: buy&hold, random-entry same-risk; robustness: parameter ±50% sweep, regime split (trend/range), December exclusion/inclusion; OOS: final 30%.
**G. Evidence:** S3, S4 (complete code); S10 (author credibility [FACT]); predictive logic itself [HYPOTHESIS — never been backtested in corpus].

## MODEL S2 — Liquidity Sweep Reversal
**A. Identification:** S2-SweepReversal | Classification: mean-reversion liquidity event | Principle: single-candle HTF sweep of prior structure extreme → reversal | Market: FX majors, indices | Conditions: defined liquidity pool (prior day high/low, equal highs/lows), killzone preferred.
**B. Foundation:** Sweep vs run taxonomy (A.4.2). Variables: swing extremes (from Williams engine), candle body/wick extents. Formulas: sweep := low < prior_structure_low AND close > prior_structure_low (bullish variant). Parameters: sweep validity candle (next candle must not exceed/close beyond), buffer size.
**C. Logic:** Conditions: HTF single-candle sweep. Entry: after LTF CHoCH (structure detector pivot period param), limit order at OB or FVG or combined midpoint. Stop: beyond OB + spread buffer. Target: next opposite swing / LRL. Sizing: 2% risk default.
**D. Multi-timeframe:** HTF sweep on D or 4H (context) → execution on H/15m/5m/1m per established chains (D>H>5m; 4H>15m>1m).
**E. Assumptions:** sweeps precede reversals at above-chance rates [HYPOTHESIS]; CHoCH confirms [HYPOTHESIS]; stops cluster at obvious extremes [FINDING-level].
**F. Testing:** event-based backtest; base rate first (3.1): sweep→reversal frequency by instrument/session; then full spec; ablations: killzone on/off, entry zone variants; OOS 30%.
**G. Evidence:** S1, S12; win rate "high" [CLAIM]; no statistics exist.

## MODEL S3 — MMXM Second-Leg Model
**A. Identification:** S3-MMXM | Classification: reversal model on institutional delivery curve | Principle: trade the 2nd distribution leg toward HTF draw | Market: FX, indices, gold | Conditions: HTF bias + defined DOL + completed sweep of HTF liquidity.
**B. Foundation:** MMXM phases (A.4.2); PD array ranking; premium/discount. Variables: bias (HTF structure state), DOL (nearest un-raided ERL), phase state machine. Parameters: origin consolidation definition (max bars/height vs ATR — GAP, see Part E), leg-counting rule (GAP), PD array selection order.
**C. Logic:** Entry: only on 2nd distribution leg, at Breaker/OB/FVG-CE on correct side of curve. Stop: beyond origin consolidation / FLOD-LLOD trigger to breakeven. Target: HTF DOL. Sizing: 2% risk.
**D. Multi-timeframe:** HTF narrative M>D>H or W>4H>15m; execution at chain bottom (5m/1m).
**E. Assumptions:** curve phases repeat fractally [THEORY]; 2nd leg offers best location [CLAIM]; smart-money narrative [THEORY]. Known weaknesses: phase classification discretionary → must be state-machine formalized before coding.
**F. Testing:** same harness; ablations: leg-1 vs leg-2 entries, phase definitions sensitivity.
**G. Evidence:** S5, S6, S11, S12; fully unverified.

## MODEL S4 — FVG Retest (TradingFinder setup)
**A. Identification:** S4-FVGRetest | Classification: imbalance-reversal continuation | Principle: displacement FVG near key S/R, retest entry after structure break | Market: FX, gold, indices | Conditions: displacement + CHoCH/BOS + volume confirmation.
**B. Foundation:** FVG math (3-candle imbalance; ATR-multiplier variant per S7). Parameters: multiplier factor, validity period (bars), mitigation level, pivot period.
**C. Logic:** Entry: retest of demand/supply FVG after CHoCH in trend direction; stop beyond FVG extreme; target next liquidity/3R. Sizing: 2% risk.
**D. Multi-timeframe:** D>H>5m or 4H>15m>1m.
**E. Assumptions:** FVGs act as S/R and fill at above-chance rates [HYPOTHESIS — partial empirical support for imbalance effects].
**F. Testing:** fill-probability study first (3.2) by size/age/session/location; then strategy.
**G. Evidence:** S7 (full param set); S12; unverified performance.

---

# PART C — IMPLEMENTATION-READY SPECIFICATIONS (Phase 4)

## C.1 Mathematical Definitions
```
SWING_HIGH(i) := high[i] > high[i-1] AND high[i] > high[i+1]        # Williams STH (2-bar fractal)
SWING_LOW(i)  := low[i]  < low[i-1]  AND low[i]  < low[i+1]
ITH := STH[i] where exists STH[a]<STH[i], a<i and STH[b]<STH[i], b>i  # sticks out between two lower STHs
ITR := (ITH, ITL) pair; STR := range leaving FVG after swing point
CONFIRMED(ITH/ITL) := count(STR formed off level) >= 2

FVG_BULL(i) := low[i] > high[i-2]                                     # 3-candle imbalance (BISI)
FVG_BEAR(i) := high[i] < low[i-2]                                     # SIBI
FVG_MITIGATED := trade price enters gap beyond MitigationLevel param

SWEEP_BULL := low[j] < min(prior swing lows in lookback L) AND close[j] > that low   # single-candle raid
DISPLACEMENT(bar) := body(bar) > k * ATR(n) AND wick_ratio(bar) < w_max              # k,w_max free params

PREMIUM_DISCOUNT(price) := position of price in Fib(0..1) anchored at last confirmed swing low->high
DOL := nearest un-raided external liquidity (equal highs/lows, old highs/lows, PDH/PDL) per lookback L2  # GAP: L2, equality tolerance undefined
```

## C.2 Pseudocode — Core Pipeline
```
INPUT: bars(DataFrame tz-aware UTC), params(registry)
1. structure = williams_engine(bars)          # STH/STL/ITH/ITL/ITR/STR + confirmation + cycle state
2. fvg = fvg_detector(bars, params.fvg)       # with validity expiry + mitigation tracking
3. sweeps = sweep_detector(bars, structure, params.sweep)
4. displacement = displacement_flag(bars, params.disp)
5. pd_arrays = rank_arrays(fvg, structure)    # ordered premium->discount
6. context = htf_state(structure, pd_arrays)  # bias, DOL, premium/discount position
7. events = LABELS.merge(all detectors)       # Tier 0.7 labeling schema
8. signals = strategy_modules[S1..S4](events, params)   # vectorized, next-bar execution
9. portfolio = vbt.Portfolio.from_signals(bars, signals.entries, signals.exits,
                 sl_stop=signals.sl, tp_stop=signals.tp, fees=cost.fees, slippage=cost.slip)
OUTPUT: labeled dataset, trades, metrics
```

## C.3 Parameter Registry (free parameters — defaults from corpus, ALL to be sensitivity-tested)
| Param | Default source | Notes |
|---|---|---|
| fvg.atr_multiplier | S7 (transcribe from indicator) | free |
| fvg.validity_bars | S7 | free; also test ∞ (no expiry) |
| fvg.mitigation_level | S7 (e.g., CE midpoint) | free |
| structure.pivot_period | S7 | affects CHoCH/BOS detection |
| sweep.lookback_L | corpus undefined | GAP — propose 20 bars, mark proposed |
| sweep.buffer_ticks | "spread buffer" | from cost model |
| displacement.k, w_max | corpus qualitative | proposed 1.5 ATR, 30% — mark proposed |
| risk.per_trade | 2% (S14 convention) | fixed for research, not optimized |
| rr.target | 1:2 min, 3R examples | test both |

## C.4 I/O Definitions
- **Input:** `ohlcv[t]` DataFrame per instrument; calendar feed (economic events); session calendar (NY tz, DST).
- **Output:** `labels[t]` (boolean/mask columns per Tier 0.7 schema); `trades` DataFrame (entry_time, entry_price, direction, size, sl, tp, exit_time, exit_price, r_multiple, mfe, mae, regime_tags); `metrics` (expectancy, PF, Sharpe, maxDD, win rate, tail ratio, exposure).
- **Labeling schema v1 (to be authored — GAP):** required columns: `is_sweep`, `sweep_side`, `is_fvg*`, `fvg_state{open|mitigated|expired}`, `swing_level{STH|STL|ITH|ITL}`, `structure_state{trend_up|trend_dn|range}`, `pd_zone{premium|discount|equilibrium}`, `killzone{id}`, `regime{normal|thin}`.

## C.5 Data Requirements
1-min bars (or tick) EURUSD + US100, 5–10 years including ≥3 December periods; economic calendar; session/DST calendar; spread/slippage by session. **None acquired yet — see Part D.**

---

# PART D — GAP ANALYSIS & DEVELOPMENT PRIORITIES (Phase 5)

## D.1 Critical Gaps (block model development)
1. **Market data absent** — acquire 1-min EURUSD + US100, 5–10 yrs (incl. Decembers). *Largest single dependency.*
2. **Labeling convention v1 unwritten** — author before any labeling (C.4).
3. **Economic calendar feed + session/DST calendar** — required to test all time-based claims.
4. **Transaction-cost model** — spread/slippage by session; sweep-stop slippage is the dominant unknown.
5. **TradingView Pine source not in corpus** — only renderings; parameter defaults must be transcribed from S6/S7 pages or re-implemented as free parameters (C.3).
6. **Undefined rules in models:** origin consolidation definition, leg counting, DOL lookback/equality tolerance, killzone timezone anchoring (NY assumed), SMT divergence definition, Williams %R details.

## D.2 Development Priorities (dependency order)
| Priority | Task | Unblocks |
|---|---|---|
| P0 | Author labeling convention + parameter registry file (C.3–C.4) | everything downstream |
| P0 | Acquire market data + calendars; build pandas schema (tz-aware UTC index) | Tier 1 |
| P1 | Port Williams engine (A.4.1) to pandas; unit-test vs 20 hand-annotated charts | S1, all structure labels |
| P1 | Implement FVG/sweep/displacement detectors (C.1) | S2–S4 labels |
| P2 | Base-rate studies: sweep→reversal frequency; FVG fill probability; structure transition stats; killzone effect; December regime | evidence layer (converts [THEORY/CLAIM] to findings) |
| P3 | Backtest S1 (fully specified) → S2 → S4 → S3 (increasing formalization need) | candidate models |
| P4 | Ablations: killzone on/off; OTE vs control bands; leg-1 vs leg-2; FVG validity sweeps | robustness |
| P5 | OOS validation (final 30%), regime splits, prop-firm constraint layer if applicable | deployment readiness |

## D.3 Standing Constraints (from Master Prompt, to be honored by implementer)
- Never present hypothesis as fact; tag everything per A.1.
- Do not invent missing rules — mark GAPs and proposals explicitly.
- Do not merge contradictory approaches; document per A.5.
- Preserve timeframe hierarchies exactly (A.3.2).
- Separate established decisions from open proposals in all code/docs.

**END OF REPOSITORY — v1.0**
