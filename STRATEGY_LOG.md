# Strategy Verdict Log

Running record of every strategy hypothesis tested, with quantitative
verdicts. Failed experiments are evidence, not rework — they stay.

---

## 1. ICT FVG Reversal (scaffold)

| Field | Value |
|-------|-------|
| Strategy | `ict_fvg` (scaffold) |
| Dataset | NQ 1m, 25,294 bars, May 4-29 2026 |
| Hypothesis | Sweep -> MSS -> displacement -> FVG retrace reversal |
| Trade count | 13 |
| Win rate | 7.7% |
| Total PnL | +$422.90 |
| Max DD | $733.60 |
| MC worst DD | $1,270.40 |
| Apex compliant | NO (trailing DD breach) |
| **Verdict** | **Scaffold only — no validated edge** |

---

## 2. Killzone Sweep Reversal (default config)

| Field | Value |
|-------|-------|
| Strategy | `killzone_sweep` (default) |
| Dataset | NQ 1m, 25,294 bars, May 4-29 2026 |
| Hypothesis | Bearish sweep of prior-session H during NY AM -> CHoCH -> FVG retrace -> SHORT |
| Event study | Bearish sweep 15b edge: +0.0453% (n=167 events, all hours); +0.0453% NY AM only |
| OOS trades | 1 |
| OOS PnL | -$131.70 |
| Permutation p | 1.0000 |
| Gate funnel | 3,210 bars -> 104 setup -> 12 confirm -> 12 signals, 1 trade |
| **Verdict** | **NO VALIDATED EDGE — structurally too selective** |

---

## 3. Killzone Sweep Reversal (relaxed config)

| Field | Value |
|-------|-------|
| Strategy | `killzone_sweep` (swing_strength=1, max_bars=60, no bearish close req, RR=1.2) |
| Dataset | NQ 1m, 25,294 bars, May 4-29 2026 |
| OOS trades | 2 |
| OOS PnL | -$263.40 |
| OOS win rate | 0.0% |
| Permutation p | 1.0000 |
| Gate funnel | 2,928 -> 290 setup -> 54 confirm -> 54 signals, 3 single-backtest trades |
| **Verdict** | **NO VALIDATED EDGE — still too few OOS trades** |

---

## 4. ORB Fade — bearish only (15min OR)

| Field | Value |
|-------|-------|
| Strategy | `orb_fade` (or_minutes=15, fade_direction=bearish) |
| Dataset | NQ 1m, 25,294 bars, May 4-29 2026 |
| Hypothesis | Bearish 15min-ORB breakouts mean-revert. Fade with LONG. |
| Event study | Bearish ORB 30b: +0.22%, 73% pos rate (n=11 days) |
| OOS trades | 3 |
| OOS PnL | +$1,179.90 |
| OOS win rate | 33.3% |
| OOS expectancy | **+2.913R** |
| Avg win R | 10.74R |
| Avg loss R | 1.00R |
| MC worst DD | $73.40 |
| Apex DD safe | YES |
| Permutation p | 0.5005 |
| **Verdict** | **PROMISING BUT UNVALIDATED — positive expectancy, DD safe, but n=3 insufficient for significance. Need 30+ trades (60+ trading days of data).** |

---

## 5. ORB Fade — both directions (15min OR)

| Field | Value |
|-------|-------|
| Strategy | `orb_fade` (or_minutes=15, fade_direction=both) |
| Dataset | NQ 1m, 25,294 bars, May 4-29 2026 |
| OOS trades | 3 |
| OOS PnL | -$300.10 |
| OOS win rate | 0.0% |
| **Verdict** | **NO EDGE — fading bullish breakouts destroys the bearish-only edge** |

---

## Summary

| Strategy | Expectancy | Significance | DD Safe | Trade Count | Status |
|----------|-----------|-------------|---------|-------------|--------|
| ict_fvg (scaffold) | unknown | NO | NO | 13 | rejected |
| killzone_sweep (default) | -1.000R | NO | YES | 1 OOS | rejected |
| killzone_sweep (relaxed) | -1.000R | NO | YES | 2 OOS | rejected |
| **orb_fade (bearish)** | **+2.913R** | NO (n=3) | YES | 3 OOS | **promising** |
| orb_fade (both) | -1.000R | NO | YES | 3 OOS | rejected |

**Next step:** Source more NQ data (60+ trading days) and re-run ORB fade
bearish-only. If expectancy holds with n>=30, this graduates to "validated".
