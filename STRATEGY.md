# Strategy: Sortino-Normalized Multi-Horizon Dual Momentum

## Problem Framing & Objective Analysis

The `btc-ledger/v1` harness replays 72 hours (288 × 15-minute bars) of unseen post-deadline `ETH/BTC`, `SOL/BTC`, and `RAY/BTC` candles starting from `1.0 BTC` (`10^12 pBTC`), with:

- **0.30% fee per side (0.60% round-trip)**, minimum order size **20% of total holdings**, and next-step open fills.
- **Scoring function**: `score = floor(F * (1 - D))`, where `F` is final BTC after end-of-window liquidation and `D` is worst peak-to-trough drawdown across the entire equity curve.
- **Minimum bar**: at least 1 filled trade of the bot's own (`min_trades: 1`).

For a fractional allocation `w` on a trade with net return `mu` and intra-trade drawdown `d`:

`Score(w) ≈ (1 + w * mu) * (1 - w * d) = 1 + w * (mu - d) - w^2 * mu * d`

This objective creates two strong structural pressures:
1. **High selectivity beats high turnover**: Paying 0.60% round-trip fees on marginal signals erodes both `F` and `(1 - D)` quadratically. Staying in BTC cash during bear drifts or range-bound noise preserves ~`1.000` equity with ~`0%` drawdown.
2. **Upside participation with controlled drawdown**: Staying permanently in cash scores ~`0.998` and loses decisively whenever altcoins trend up against BTC. Winning across unknown live regimes requires staying flat in bear/noise regimes while deploying decisively into clean, persistent uptrends and locking in profits before inverted-V reversals wipe out gains.

## Signal Architecture (100% Causal, Deterministic, Zero Lookahead)

### 1. Low-Pass Smoothed Log Prices
15-minute crypto pair closes exhibit negative short-lag autocorrelation (microstructure bounce noise), whereas multi-hour horizons exhibit positive trend persistence. Each asset's log close is filtered through a short 4-bar EMA (`smooth = 4`) before measuring multi-horizon returns, reducing false triggers from single-bar wicks without introducing excessive lag.

### 2. Sortino-Weighted Slow Volatility (`dvol` & `svol`)
Standard EWMA total volatility spikes during strong bullish breakout candles, which perversely shrinks both breakout z-scores and volatility-targeted position sizes right when a genuine trend starts. We maintain:
- A 56-bar slow total volatility (`svol`) for stop/trail calibration and anti-chase limits.
- A 56-bar **downside-weighted volatility** (`dvol`, weighting negative log returns `1.4x` and positive log returns `0.6x`) as the denominator of our momentum z-scores and inverse-volatility sizing. Upside breakouts are not self-penalized, while choppy or downward-volatile assets (such as higher-beta `RAY/BTC`) are naturally penalized and sized smaller.

### 3. Multi-Horizon Blended TSMOM (`z_blend`)
For each asset, we compute volatility-normalized returns across four horizons:
- Fast confirmation (`hf = 10` bars = 2.5h)
- Short trend (`h1 = 24` bars = 6h, weight `0.35`)
- Medium trend (`h2 = 48` bars = 12h, weight `0.40`)
- Slow trend (`h3 = 84` bars = 21h, weight `0.25`)

The blended trend score `zb = 0.35*z1 + 0.40*z2 + 0.25*z3` requires alignment across both shorter breakouts and broader multi-hour drift, plus positive fast confirmation (`z1 >= 0.70`, `zf >= 0.25`) and an anti-chase cap rejecting entries immediately after an extreme 2-bar spike.

### 4. Adaptive Cross-Asset Basket Regime & Relative Momentum (Dual Momentum)
An equal-weighted log-return index of the 3 assets (`ETH`, `SOL`, `RAY`) measures broad altcoin-vs-BTC trend (`b_z`):
- **Broad Alt Uptrend (`b_z >= 0.55`)**: Entry threshold is `z_in = 1.95` and up to the **top 2** risk-adjusted leaders may be held, diversifying single-asset drawdown.
- **Decoupled Rotation (`b_z < 0.55`)**: A stricter solo threshold (`z_in + 0.35 = 2.30`) applies and only the **top 1** leader is allowed, capturing single-asset breakouts while avoiding bleeding laggards.
- **Bear / Flat Noise**: Neither gate triggers; the bot remains in BTC cash.

## Position Sizing, Pyramiding & Drawdown Protection

- **Inverse Downside-Volatility Sizing**: Initial position size scales inversely with `dvol` (base `50%`, boosted `1.12x` in broad uptrends, capped at `62%` initially and `98%` total exposure). Lower-volatility leaders (`ETH`, `SOL`) receive higher weight than noisier assets (`RAY`, capped at `58%`).
- **House-Money Pyramiding**: At most one add per position is permitted, strictly after `>= 8` bars held and confirmed unrealized profit (`>= max(2.0%, 5.5 * svol)` from initial entry and `>= 1.4%` from average entry) while trend momentum remains intact and principal drawdown is `< 2.5%`.
- **Principal Drawdown Circuit Breaker**: New entries pause if account equity drops `>= 2.6%` below starting `1.0 BTC`.
- **Four-Layer Exit Discipline**:
  1. Volatility-scaled catastrophic stop-loss (`clamp(8.0 * svol, 2.5%, 4.2%)`).
  2. Profit-lock trailing stop once peak gain reaches `+4.5%` (trail `clamp(6.8 * svol, 2.2%, 3.6%)`, tightening to `0.80x` at `+6%` and `0.65x` at `+9%`) to protect inverted-V rallies.
  3. Structural momentum turn exit (`zb <= -0.15` and `zf <= -0.45` after `>= 6` bars held).
  4. Sharp rollover exit when already up `>= +3.2%` and short-term momentum collapses (`zf <= -1.30`, `z1 <= 0.15`).

## Exact Integer Ledger Mirror & Protocol Safeguards

- `main.py` mirrors the exact `pBTC` integer accounting of `btc-ledger/v1` (`SCALE = 10^12`, `9970 // 10000` fee floor, same-step `pending_buy_spend` reservation, next-step open fills with gap checks `t == prev_t + 900_000`, and a conservative buffer when prior-step fills on later assets have not yet arrived in the current step).
- Tracks elapsed 15-minute slots from the first candle timestamp (`(t - t_first) // STEP_MS`) to handle missing candles gracefully:
  - Stops submitting new orders on the final step (`elapsed >= 287`), avoiding unfillable end-of-window rejections.
  - Guarantees the `min_trades >= 1` qualification bar via a single minimal `20%` BTC entry near the end of the window (`elapsed >= 283`) if and only if zero trades occurred during the session.
- Pure Python 3.13 standard library (`json`, `math`, `sys`), strict lockstep stdin/stdout JSONL with defensive U64 parsing, deterministic execution, zero external files or network calls.
- If a late fallback order fails to fill because the chosen asset is missing on the following step, `trades` remains `0` and the bot retries automatically on the next eligible step.

## Local & Out-of-Sample Validation Summary

Because live grading evaluates unseen post-deadline candles (`2026-12-11T12:15Z` to `2026-12-14T12:00Z`), parameters were selected at the center of a broad stability plateau across **840 synthetic multi-regime out-of-sample windows** (3 × 160 block-bootstrapped 8-regime suites + 3 × 120 pure parametric GARCH/heavy-tailed 6-regime suites with zero dev-candle reuse), rather than tuned to the practice window:

| Benchmark | Bot Score (BTC) | Avg Worst DD | Avg Trades | Rejected | AlwaysCash+1T | BuyHold 33%×3 |
|---|---:|---:|---:|---:|---:|---:|
| Practice Dev (`grade-local`, 2 runs byte-identical) | **1.010327** | 1.69% | 2.0 | 0 / 864 | 0.9987 | 1.0544 (2.45% DD) |
| Bootstrapped OOS `S1` (160 × 8 regimes) | **1.0008** | 1.46% | 2.5 | 0 | 0.9976 | 0.9371 |
| Bootstrapped OOS `S2` (160 × 8 regimes) | **0.9979** | 1.59% | 2.6 | 0 | 0.9975 | 0.9326 |
| Parametric GARCH `H1` (120 × 6 regimes) | **1.0006** | 1.35% | 2.2 | 0 | 0.9972 | 0.9307 |
| Parametric GARCH `H2` (120 × 6 regimes) | **1.0008** | 1.15% | 2.0 | 0 | 0.9973 | 0.9164 |
| Untouched Holdout `F1` (160 × 8 regimes) | **0.9985** | 1.47% | 2.5 | 0 | 0.9974 | 0.9295 |
| Untouched Holdout `F2` (120 × 6 regimes) | **1.0027** | 1.02% | 1.9 | 0 | 0.9975 | 0.9139 |
| **Grand Mean (840 OOS scenarios)** | **1.0000** (`p10 0.9601`, `p90 1.0549`) | **1.36%** | **2.3** | **0 / 840** | 0.9974 | 0.9276 |

Regime breakdown across all 840 OOS windows: `v_recov 1.0330`, `bull_late 1.0218`, `bull 1.0085`, `bull_steady 1.0076`, `rotation 1.0005`, `noise 0.9968`, `inv_v 0.9916`, `pure_noise 0.9911`, `bear 0.9904`, `chop_wave 0.9439`. House baseline `momentum-python` scores `0.620892 BTC` (`21.20%` DD, 440 trades) on the practice window.

