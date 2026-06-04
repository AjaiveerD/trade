# Development Roadmap: Quant Research Platform

Generated: 2026-05-31

---

## Audit Findings

### What Exists (solid — do not break)

| Component | File | Quality |
|---|---|---|
| Bar / TradeSignal / TradePlan / TradeResult models | `models.py` | Immutable, fully typed |
| BacktestEngine | `backtest/engine.py` | No-lookahead, next-bar fill, slippage, commission |
| PropFirmRiskManager | `prop_rules.py` | Trailing DD, daily gates, closed-trade lockout |
| PositionSizer | `risk.py` | Dynamic sizing from stop distance, commission folded in |
| SessionWindow | `sessions.py` | Timezone-aware time-window filter |
| detect_swings | `analysis/structure.py` | Confirmed swing H/L (both-side confirmation) |
| detect_structure_breaks | `analysis/mss.py` | MSS / BOS labeling from swing closes |
| detect_fair_value_gaps | `analysis/fvg.py` | 3-candle geometry, bullish / bearish |
| build_external_liquidity_levels | `analysis/liquidity.py` | Equal H/L, swing pools, range extremes |
| detect_liquidity_sweeps | `analysis/liquidity.py` | Wick-through + close-back confirmation |
| is_displacement_bar / atr_values | `analysis/volatility.py` | Body size + close location |
| ICTFVGReversalStrategy | `strategy/ict_fvg.py` | Sweep → MSS → displacement → FVG → retrace |
| LiquiditySweepReversalStrategy | `strategy/liquidity_sweep.py` | Second scaffold |
| MonteCarloResult | `validation/monte_carlo.py` | Trade-order shuffle, seeded RNG |
| SlippageStress | `validation/slippage.py` | Multi-slippage wrapper |
| CSV loader | `data/csv_loader.py` | Tick-precision validation |
| 26 regression tests | `tests/` | All passing |

### Gaps Identified

**ICT Analysis — missing modules:**
- Order Blocks — no module exists
- Premium / Discount calculation — no Fibonacci equilibrium
- CHoCH (Change of Character) — `detect_structure_breaks` labels first break as MSS but never separately identifies CHoCH vs BOS vs MSS precisely
- Session highs/lows tracker — `sessions.py` is time-filter only, no price tracking
- Killzone labeling — no per-bar killzone membership flags

**Validation — missing:**
- Walk-forward framework — completely absent
- MFE / MAE tracking — engine tracks intrabar equity range only for trailing DD, never records per-trade high/low excursion
- Event studies — absent
- Statistical significance testing — absent
- Regime analysis — absent

**Feature engineering — absent**

**Market microstructure — absent:**
- VWAP, Volume Profile
- CVD / Volume Delta (requires buy/sell split volume — Bar only has total volume)

**Data:**
- `Bar.buy_volume` / `Bar.sell_volume` not modeled — limits delta modules
- `target_risk_dollars` in config but never used by PositionSizer

---

## Architecture Changes

### Model extensions (non-breaking, additive)

**`Bar`** — add optional `buy_volume: int = 0` and `sell_volume: int = 0` fields. Default 0 = graceful degradation when data unavailable.

**`TradeResult`** — add `mfe_ticks: int = 0` and `mae_ticks: int = 0`. Backtest engine records intrabar extremes per trade.

**`BacktestEngine`** — extend `_maybe_close_position` and drawdown check to accumulate intrabar H/L per open position, write into `TradeResult`.

### New package structure

```
src/futures_prop_framework/
  analysis/
    order_blocks.py          # M2 — bullish/bearish OBs, mitigation detection
    premium_discount.py      # M2 — range equilibrium, PD array classification
    session_stats.py         # M2 — session H/L tracker, killzone labeling
  microstructure/
    __init__.py              # M6
    vwap.py                  # M6 — anchored and session VWAP
    volume_profile.py        # M6 — POC, VAH, VAL, LVN, HVN
    delta.py                 # M6 — CVD, volume delta (requires buy_volume data)
  walkforward/
    __init__.py              # M3
    splitter.py              # M3 — rolling / expanding window generator
    runner.py                # M3 — runs BacktestEngine per window
    aggregator.py            # M3 — OOS equity curve, aggregate metrics
  research/
    __init__.py              # M4
    mfe_mae.py               # M4 — MFE/MAE distribution analysis
    expectancy.py            # M4 — expectancy, edge ratio, R-multiple distribution
    event_study.py           # M4 — forward returns after labeled events
    significance.py          # M4 — permutation test, t-test, Sharpe significance
    regime.py                # M4 — trend/range regime labeler, conditional stats
  features/
    __init__.py              # M5
    extractor.py             # M5 — Bar list → pandas DataFrame of ICT features
    store.py                 # M5 — parquet read/write, feature versioning
```

### Dependencies to add

```toml
dependencies = [
  "tzdata; platform_system == 'Windows'",
  "numpy>=1.26",
  "pandas>=2.2",
  "scipy>=1.13",
]
```

scikit-learn is NOT added now — listed as optional dev dependency only (avoids mandatory install). ML experimentation is documented but not required for core pipeline.

---

## Milestones

Each milestone ends with a `git commit`. No code for a later milestone written until the earlier one is committed and tested.

---

### M1 — Foundation: Dependencies + Model Extensions

**Goal:** Wire new dependencies; extend models without breaking existing 26 tests.

**Files changed:**
- `pyproject.toml` — add numpy, pandas, scipy
- `src/.../models.py` — add `buy_volume`, `sell_volume` to Bar; add `mfe_ticks`, `mae_ticks` to TradeResult
- `src/.../backtest/engine.py` — track per-trade intrabar H/L, write into TradeResult
- `tests/test_mfe_mae.py` — unit tests verifying MFE/MAE recorded correctly for longs and shorts

**Acceptance:** All 26 existing tests pass; new MFE/MAE tests pass.

---

### M2 — ICT Analysis: Order Blocks, Premium/Discount, Session Stats, CHoCH

**Goal:** Complete the ICT concept quantification layer.

**Components:**

`analysis/order_blocks.py`:
- `OrderBlock` dataclass: index, direction, open, close, high, low, mitigated flag
- `detect_order_blocks(bars, swings)` — last candle before a displacement that produced an MSS/BOS
- `is_order_block_mitigated(ob, bar)` — price trades back into OB body

`analysis/premium_discount.py`:
- `PremiumDiscountZone` dataclass: equilibrium, premium_threshold, discount_threshold
- `classify_price(price, zone)` → `"premium" | "discount" | "equilibrium"`
- `compute_range_zone(bars, lookback)` — uses Fibonacci 0.5 of the swing range

`analysis/session_stats.py`:
- `SessionStats` dataclass: date, session_name, high, low, open, close, volume
- `build_session_stats(bars, sessions)` — group bars by date+session, extract H/L/O/C
- `label_killzone(bar, killzone_windows)` → killzone name or None

`analysis/mss.py` update:
- Distinguish `CHoCH` (first close through opposite swing = character change before trend established) vs `BOS` (continuation) vs `MSS` (higher-TF label)
- `break_type` becomes `"CHoCH" | "BOS"` — remove ambiguous "MSS" label from per-bar classification

**Tests:** unit tests for each new module, covering edge cases (empty bars, mitigated OBs, price exactly at equilibrium).

**Acceptance:** All prior + new tests pass.

---

### M3 — Walk-Forward Framework

**Goal:** Rolling OOS validation wrapping existing BacktestEngine without modifying its core.

**Components:**

`walkforward/splitter.py`:
- `WalkForwardConfig` dataclass: train_bars, test_bars, step_bars, min_train_bars
- `generate_windows(bars, config)` → iterator of `(train_slice, test_slice)` tuples
- Supports both rolling (fixed train window) and expanding (growing train window) modes

`walkforward/runner.py`:
- `WalkForwardRunner(engine_factory, config)` — engine_factory is a callable that builds a fresh BacktestEngine given a set of bars (allows parameter variation)
- `run(bars)` → `WalkForwardResult` with per-window in-sample and out-of-sample `BacktestReport`

`walkforward/aggregator.py`:
- `aggregate_oos(wf_result)` → combined OOS equity curve, aggregate metrics
- `parameter_stability(wf_result)` → per-window metric table for stability analysis
- `efficiency_ratio(wf_result)` → OOS/IS performance ratio per window

**Tests:**
- Splitter: correct window counts, no overlap, correct bar counts
- Runner: OOS trades only use bars in test slice (no lookahead across windows)
- Aggregator: equity curve concatenation correct

**Acceptance:** Can run ICTFVGReversalStrategy through walk-forward on NQ data; OOS report produced.

---

### M4 — Edge Discovery Framework

**Goal:** Statistical tools to measure and validate whether setups have genuine edge.

**Components:**

`research/mfe_mae.py`:
- `MFEMAEReport` dataclass: distributions, mean, median, percentiles
- `analyze_mfe_mae(trades)` → distribution analysis of MFE/MAE in ticks
- `compute_optimal_target(trades, stop_ticks)` — where does MFE peak before reverting?

`research/expectancy.py`:
- `ExpectancyReport`: win_rate, avg_win_r, avg_loss_r, expectancy_r, edge_ratio
- `compute_expectancy(trades)` — R-multiple distribution, expectancy in R
- `sample_size_warning(n)` — flag if n < 30

`research/event_study.py`:
- `EventStudy(events, bars, forward_bars)` — measure forward returns after labeled events (e.g., after liquidity sweep detected)
- `run()` → mean / median / distribution of forward returns at 1/5/10/20/60 bars
- Baseline comparison (random events same size)

`research/significance.py`:
- `permutation_test(strategy_trades, n_permutations)` — shuffle trade PnL, measure p-value of observed total vs null
- `sharpe_significance(returns, benchmark_sharpe)` — t-test on Sharpe
- `min_trades_for_significance(win_rate, confidence)` — helper for sample size planning

`research/regime.py`:
- `RegimeLabel`: "trending_up" | "trending_down" | "ranging"
- `label_regimes(bars, atr_period, trend_strength_threshold)` — ATR-based classification
- `conditional_stats(trades, regimes)` — performance breakdown by regime

**Tests:**
- Expectancy: known R-distribution produces correct expectancy
- Permutation: p-value is 1.0 for randomized input
- Event study: forward return mean is correct on synthetic data

---

### M5 — Feature Engineering Pipeline

**Goal:** Transform raw bars + ICT analysis into a pandas DataFrame of numerical features for ML / statistical research.

**Components:**

`features/extractor.py`:
- `FeatureExtractor(instrument, config)` — configured with which ICT modules to run
- `extract(bars)` → `pd.DataFrame` with one row per bar and columns:
  - `atr_14`, `atr_5` — ATR at multiple periods
  - `displacement_bullish`, `displacement_bearish` — bool flags
  - `fvg_bullish_open`, `fvg_bearish_open` — nearest open FVG bounds
  - `swing_high_distance_ticks`, `swing_low_distance_ticks`
  - `structure_break_type` — "CHoCH" / "BOS" / None at each bar
  - `liquidity_sweep_direction` — "bullish" / "bearish" / None
  - `session_killzone` — active killzone name or None
  - `premium_discount_zone` — "premium" / "discount" / "equilibrium"
  - `order_block_bullish_distance`, `order_block_bearish_distance` — ticks to nearest unmitigated OB
  - `bar_of_week`, `hour_of_day`, `minute_of_hour` — time features

`features/store.py`:
- `save_features(df, path)` — parquet output
- `load_features(path)` → `pd.DataFrame`
- `feature_version()` → hash of extractor config for cache invalidation

**Tests:**
- Extractor: output has expected columns, no future data (all lookback-safe)
- Store: round-trip parquet preserves dtypes and values

---

### M6 — Market Microstructure

**Goal:** Add VWAP, Volume Profile, and CVD for sessions where volume data is available.

**Constraint:** Standard OHLCV data (Yahoo/Databento free) provides total volume per bar only. CVD requires bid/ask split. Implement CVD defensively — requires `buy_volume > 0` else raises `InsufficientDataError`.

**Components:**

`microstructure/vwap.py`:
- `compute_session_vwap(bars)` — typical price × volume cumulative / volume cumulative, reset per session
- `compute_anchored_vwap(bars, anchor_index)` — from any bar forward

`microstructure/volume_profile.py`:
- `VolumeProfile(bars, price_buckets)` — POC, VAH, VAL computation
- `classify_price_vs_profile(price, profile)` → "above_value_area" / "inside" / "below"
- `find_low_volume_nodes(profile, threshold)` — LVN gaps (fast travel zones)

`microstructure/delta.py`:
- `compute_cvd(bars)` — requires `buy_volume` and `sell_volume` per bar; raises `InsufficientDataError` if absent
- `detect_delta_divergence(bars, cvd, lookback)` — price new extreme but CVD doesn't confirm

**Tests:**
- VWAP: known bars → expected output
- Volume profile: POC at highest-volume bucket
- Delta: raises error gracefully when buy_volume absent

---

### M7 — Research Workflow Orchestration

**Goal:** Single unified research script that runs full pipeline end-to-end.

**Script:** `scripts/run_full_research.py`

Flow:
1. Load bars from CSV (existing)
2. Run FeatureExtractor → save features.parquet
3. Run WalkForwardRunner with chosen strategy
4. Run MFE/MAE analysis on all OOS trades
5. Run ExpectancyReport on OOS trades
6. Run permutation significance test on OOS PnL
7. Print PropComplianceReport for full OOS period
8. Print regime-conditional stats

All outputs to stdout + optional `--output-dir` for JSON/parquet dumps.

**Config extension (`config/default.toml`):**
```toml
[walkforward]
train_bars = 5000
test_bars = 1000
step_bars = 500
min_train_bars = 2000
mode = "rolling"  # or "expanding"
```

---

## Testing Strategy

- Every new module ships with tests in `tests/test_<module>.py`
- No mock of financial logic — all tests use deterministic synthetic Bar sequences
- Minimum bar sequence length chosen to exercise lookback periods
- All 26 existing tests must remain green after every milestone
- Walk-forward OOS isolation verified: no train-window bars appear in OOS trades

---

## Known Technical Debt (do not fix in this roadmap)

- `target_risk_dollars` in config unused by PositionSizer — document or remove in M1 cleanup
- Tradovate adapter is placeholder only (41 lines) — out of scope
- No contract rollover logic — out of scope for research
- No partial fills — out of scope
- No news filter — regime analysis in M4 partially addresses this

---

## Success Criteria

A strategy passes validation when ALL of the following hold:

1. OOS expectancy > 0 R across ≥ 3 walk-forward windows
2. Permutation test p-value < 0.05 on OOS PnL
3. Monte Carlo worst-case drawdown stays within Apex trailing DD limit
4. Slippage stress at 3× normal still produces positive expectancy
5. Apex compliance report: no trailing DD breach, no daily limit breach
6. Min 30 OOS trades (sample size threshold)

---

## Addendum 2026-06-01 — Post-M7 audit

M1–M7 shipped (commits `13b9417` → `842924d`). Subsequent work added a
KillzoneSweepReversal strategy + event study (`b89a7eb`). First verdict:
1 OOS trade, NO VALIDATED EDGE, permutation p = 1.0. Gaps remaining vs
the eight requirement groups:

* Req 3 (ICT modules): Equal Highs/Lows and Displacement still need
  standalone modules — currently embedded inside `liquidity.py` and
  `volatility.py`.
* Req 6 (Microstructure): Footprint imbalances missing.
* Primary objective: no validated edge yet — needs strategy iteration loop.

### M8 — Equal Highs/Lows module (req 3)

`analysis/equal_levels.py`. `detect_equal_level_clusters(bars, *,
tolerance_ticks, min_cluster_size, lookback_bars)` returning
`EqualLevelCluster` dataclasses (`kind`, `price`, `bar_indices`, `strength`).
Tolerance instrument-aware via tick size. Tests cover equal-high cluster,
equal-low cluster, tolerance boundary, empty input. Wire into
`features/extractor.py` as `equal_high_distance_ticks`,
`equal_low_distance_ticks`, `equal_level_cluster_strength`.

### M9 — Displacement module (req 3)

`analysis/displacement.py`. `detect_displacements(bars, *, atr_window,
body_atr_multiple, range_atr_multiple)` returns `DisplacementLeg`
(direction, start_index, end_index, body_atr, range_atr). Reuses ATR from
`analysis/volatility.py`. Tests cover strong displacement, noise rejection,
threshold sensitivity. Wire into extractor as `is_displacement_bar`,
`displacement_body_atr`.

### M10 — Footprint imbalance module (req 6)

`microstructure/footprint.py`. `compute_footprint_imbalances(bars, *,
price_bins, imbalance_ratio)` returns DataFrame indexed by
`(bar_index, price_level)` with `bid_volume`, `ask_volume`,
`imbalance_flag`. Requires `Bar.buy_volume` / `Bar.sell_volume`; emits
`InsufficientDataError` when absent (same pattern as `delta.py`). Tests
include synthetic imbalance and graceful degradation.

### M11 — Strategy diagnostic instrumentation

Add per-gate counters to `KillzoneSweepReversalStrategy.on_bar_close`
(`killzone_pass`, `prior_levels_pass`, `sweep_pass`, `choch_pass`,
`fvg_pass`, `confirm_pass`). Expose via `last_diagnostics` dict.
`scripts/diagnose_strategy.py` runs a single full-history backtest and
prints the funnel. Document findings in `STRATEGY_LOG.md`.

### M12 — Strategy iteration

Per M11 funnel, loosen the most restrictive gates first (likely candidates:
drop the bearish-close requirement on the retrace bar; widen
`max_bars_from_sweep_to_entry`; allow any swing low for CHoCH within window).
Re-run full research pipeline. If verdict still NO EDGE, pre-registered
fallbacks in priority order:

1. **NY AM Opening Range Breakout** (5/15-bar OR break + HTF bias filter)
2. **Session H/L mean reversion** with displacement filter (M9)
3. **HTF continuation** via Premium/Discount arrays (London → NY AM)

Each candidate: event study → strategy module → tests → walk-forward
verdict. Stop at first validated edge.

### M13 — Strategy registry + verdict log

`STRATEGY_LOG.md` — running ledger: hypothesis, dataset, gate config,
trade count, expectancy R, permutation p, MC worst DD, Apex compliance,
verdict. Entry per strategy variant. Failed verdicts kept as evidence.
`strategy/registry.py` — central factory keyed by strategy name; used by
`run_full_research.py` (replaces ad-hoc if/else).

### M14 — Documentation pass

`docs/RESEARCH_WORKFLOW.md` (end-to-end recipe for adding a new strategy),
`docs/ICT_MODULES.md`, `docs/MICROSTRUCTURE.md`. Update `README.md` with
verdict status of each registered strategy.

### Execution discipline

* One milestone per commit. Prefix `M<N>:`.
* Every milestone leaves `python -m unittest discover -s tests` green.
* No new strategy ships without an upstream event study.
* Negative verdicts logged to `STRATEGY_LOG.md`; failed experiments stay
  in the registry as evidence, not deleted.
