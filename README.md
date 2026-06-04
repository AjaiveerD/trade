# Futures Prop Firm Quantitative Research Platform

Professional quantitative research platform for discovering, validating, and
deploying statistically robust futures trading strategies for Apex Trader
Funding evaluations.

## Strategy Verdicts

| Strategy | Expectancy | Significance | DD Safe | Status |
|----------|-----------|-------------|---------|--------|
| **ORB Fade (bearish)** | **+2.913R** | n=3 (need 30) | YES | **promising** |
| Killzone Sweep (relaxed) | -1.000R | NO | YES | rejected |
| Killzone Sweep (default) | -1.000R | NO | YES | rejected |
| ICT FVG (scaffold) | unknown | NO | NO | rejected |

See `STRATEGY_LOG.md` for full quantitative details.

## Current Default Profile

Apex 25K Full Size Intraday Evaluation:
- Starting balance: $25,000
- Profit target: $1,500
- Trailing drawdown: $1,000
- Max contracts: 4 (eval) / 2 (funded)
- Daily loss limit: $175 (soft)
- Daily target: $300 (soft)

## Project Layout

```text
config/
  default.toml                      Account, risk, market, and session settings
src/futures_prop_framework/
  analysis/
    structure.py                    Swing highs/lows
    mss.py                          CHoCH / BOS detection
    fvg.py                          Fair Value Gaps
    liquidity.py                    Liquidity pools and sweep detection
    equal_levels.py                 Equal Highs/Lows clusters
    displacement.py                 Multi-bar displacement legs
    order_blocks.py                 Order Block detection and mitigation
    premium_discount.py             Premium/Discount arrays, OTE zone
    session_stats.py                Session H/L tracker, killzone labeling
    volatility.py                   ATR, displacement bar classification
  microstructure/
    vwap.py                         Session and anchored VWAP
    volume_profile.py               POC, VAH, VAL, LVN, HVN
    delta.py                        CVD, delta divergence
    footprint.py                    Footprint imbalances
  features/
    extractor.py                    Bar -> DataFrame feature pipeline
    store.py                        Parquet persistence
  research/
    event_study.py                  Forward returns after events
    expectancy.py                   Win rate, R-multiples, expectancy
    mfe_mae.py                      Maximum Favorable/Adverse Excursion
    significance.py                 Permutation test, Sharpe significance
    regime.py                       Trend/range regime labeling
  walkforward/
    splitter.py                     Rolling/expanding window generator
    runner.py                       Per-window BacktestEngine runner
    aggregator.py                   OOS equity curve, aggregate metrics
  strategy/
    base.py                         Strategy interface
    registry.py                     Central strategy factory
    orb_fade.py                     Opening Range Breakout Fade
    killzone_sweep_reversal.py      NY AM sweep reversal
    ict_fvg.py                      ICT FVG reversal scaffold
    liquidity_sweep.py              Liquidity sweep scaffold
  backtest/engine.py                No-lookahead, next-bar fill engine
  risk.py                           Dynamic position sizing
  prop_rules.py                     Apex trailing DD, daily gates
  validation/                       Monte Carlo, slippage stress
  execution/tradovate.py            Tradovate adapter placeholder
scripts/
  run_full_research.py              Full pipeline: walk-forward + verdict
  run_sample_backtest.py            Synthetic smoke test
  event_study_sweeps.py             Sweep event study
  event_study_orb.py                ORB event study
  diagnose_strategy.py              Gate-rejection funnel
docs/
  RESEARCH_WORKFLOW.md              End-to-end recipe
  ICT_MODULES.md                    ICT detector reference
  MICROSTRUCTURE.md                 Microstructure module reference
tests/
  test_*.py                         183 tests, all passing
```

## Quick Start

```bash
# Run all tests (183)
python -m unittest discover -s tests

# Smoke test with synthetic data
python scripts/run_sample_backtest.py

# Full research pipeline on real data
python scripts/run_full_research.py --csv data/nq_1m_yahoo.csv --symbol NQ --strategy orb_fade

# Event studies
python scripts/event_study_orb.py --csv data/nq_1m_yahoo.csv --symbol NQ --or-minutes 15
python scripts/event_study_sweeps.py --csv data/nq_1m_yahoo.csv --symbol NQ --killzone-only

# Strategy diagnostics
python scripts/diagnose_strategy.py
```

## Design Principles

1. **No lookahead** — all detectors consume only bars at or before the current index
2. **Next-bar fill** — signals on bar N execute on bar N+1 open
3. **Structure-based risk** — stops/targets from market structure, not arbitrary dollars
4. **Statistical validation** — walk-forward + permutation test + Monte Carlo
5. **Negative results are evidence** — failed strategies stay in `STRATEGY_LOG.md`

## Validation Gates

A strategy passes when ALL hold:
1. OOS expectancy > 0 R
2. Permutation p-value < 0.05
3. MC worst DD < Apex trailing DD ($1,000)
4. OOS trades >= 30
5. >= 50% positive walk-forward windows

## Next Steps

- Source 60+ trading days of NQ data for ORB Fade statistical significance
- If ORB Fade validates: tune stop/target geometry, add regime filter
- Wire Tradovate adapter for paper trading
