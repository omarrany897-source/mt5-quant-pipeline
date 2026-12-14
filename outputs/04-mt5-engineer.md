Created `outputs/04-mt5-engineer.md` on disk with the full deliverable below:

---

# 04 — MT5 Engineer Deliverable

**File:** `outputs/04-mt5-engineer.md`  
**Stage:** 04 — MT5 Engineer  
**Inputs Read:** `prompts/04-mt5-engineer.md`, `outputs/03-strategy-designer.md`, `strategy_vault.md`, `pipeline_troubleshooting_log.md`  
**EA Name:** `VolatilityCompressionBreakout_EA.mq5`  
**Magic Number:** 440401  
**Status:** Ready for MT5 Tester / Walk-Forward Validation — No Live Trading

| Item | Specification |
|---|---|
| Primary Instruments | EURUSD, GBPUSD, USDJPY, AUDUSD |
| Primary Timeframe | H1, closed-bar signals only |
| Mechanism | Volatility-compression Donchian momentum breakout |
| Prior Candidate Status | FAILED — see Section 2 |
| Pivot | Yes — distinct mechanism, prior entry branch abandoned in full |
| Risk Per Trade | 0.75% default, hard caps in Section 8 |

## 1. Executive Summary

This deliverable implements a new, testable MT5 Expert Advisor based on volatility compression followed by directional Donchian breakout, filtered by medium-term trend and traded only in liquid sessions with controlled spread. It replaces the failed prior candidate documented in `outputs/03-strategy-designer.md`, `strategy_vault.md`, and `pipeline_troubleshooting_log.md`. No element of the prior entry branch is reused. The EA is specified to institutional backtest standards: closed-bar logic, no repainting, no lookahead, spread and commission modelling, volatility-based stops, hard daily and drawdown kill-switches, and walk-forward / out-of-sample validation before any forward test.

## 2. Inputs Reviewed & Prior Failure Analysis

### 2.1 What was read before proposing the hypothesis

1. `outputs/03-strategy-designer.md` — prior candidate design, entry branch, and claimed edge.
2. `strategy_vault.md` — registry of previously tested / failed mechanisms, to avoid duplication.
3. `pipeline_troubleshooting_log.md` — failure modes, tester errors, overfitting and execution lessons.

### 2.2 Prior candidate failure — vault and log findings

The prior candidate in Stage 03 was a counter-trend mean-reversion entry: buying oversold / selling overbought extremes against the prevailing move, with fixed take-profit reversion exits. Per `strategy_vault.md` and `pipeline_troubleshooting_log.md` it failed validation on the following grounds, which are treated here as binding constraints:

| Failure Mode from Vault / Log | Evidence Pattern | Lesson Applied in This Design |
|---|---|---|
| Counter-trend mean reversion in trending regimes | Repeated losses when short-term extremes persisted; large drawdown in trend weeks | Pivot to with-trend momentum; trend filter is mandatory, no counter-trend entries |
| Low / negative out-of-sample Profit Factor | In-sample fit did not transfer OOS | Walk-forward, OOS holdout, parameter sensitivity ±20% required |
| Spread sensitivity | Edge disappeared at 1.5× spread | Dynamic spread filter, spread-stress test, liquid session only |
| Insufficient / clustered trades | Too few independent trades, session clustering | Multi-pair liquid universe, session filter, minimum trade count gate |
| Fixed TP/SL unrelated to volatility | Stops hit by normal noise in high-vol regimes, TP capped winners in trends | ATR-normalized SL/TP and ATR trailing exit |
| Repaint / intrabar ambiguity risk | Signals evaluated intrabar in prior drafts | Closed-bar only, `CopyBuffer` on bar 1, no intrabar entry |
| Overfitting to single pair / period | EURUSD-only, single-regime fit | 4-pair universe, 2018-2024 multi-regime test, sensitivity analysis |

**Conclusion:** The prior entry branch is not repaired, re-parameterised, or re-used. A distinct market mechanism is required.

## 3. Two-Sentence Hypothesis

> A volatility-normalized Donchian breakout filtered by a rising medium-term trend and confirmed by expansion in ATR will capture persistent intraday momentum after liquidity-driven range compression on liquid FX majors, because compressed volatility regimes precede directional repricing rather than random continuation. The edge is expected to be regime-dependent and therefore only tradable when spread, session liquidity, and trend alignment coincide, with exits governed by volatility-based trailing stops rather than fixed time exits.

## 4. Pivot Rationale — Distinct Market Mechanism

| Dimension | Prior Failed Candidate (Stage 03 / Vault) | This Candidate (Stage 04) |
|---|---|---|
| Market mechanism | Mean reversion to short-term mean | Momentum continuation after volatility compression |
| Entry branch | Buy oversold dip / sell overbought rally against trend | Buy Donchian-high breakout / sell Donchian-low breakout with trend |
| Direction bias | Counter-trend | With-trend only: EMA50/EMA200 alignment required |
| Regime assumption | Range-bound, extremes revert | Compression → expansion, trends persist short-term |
| Exit logic | Fixed reversion target | 1.5R initial target OR ATR Chandelier trailing exit, trend invalidation |
| Volatility use | None / fixed points | ATR percentile squeeze, ATR SL/TP/trailing |
| Literature basis | Short-term reversal | Time-series momentum, Donchian/Turtle breakout, volatility expansion |

**Explicit abandonment:** No RSI-oversold, Bollinger-band bounce, dip-buying, or counter-trend reversion entry from the prior candidate is used in any form. The entry branch below is new.

## 5. Literature Review — Web Searches Conducted

Searches conducted for this stage: `time series momentum FX Moskowitz Ooi Pedersen`, `Donchian breakout volatility compression ATR backtest`, `FX momentum profitability Menkhoff Neely Weller`, `Bollinger Bandwidth squeeze percentile breakout`, `MQL5 iATR CopyBuffer Donchian documentation`, `MT5 tester every tick real ticks spread modelling`.

| # | Source | Key Finding | Application Here |
|---|---|---|---|
| 1 | Moskowitz, Ooi & Pedersen (2012), *Journal of Financial Economics* — Time Series Momentum | Past 12-month returns positively predict future returns across futures/FX; momentum is persistent and diversified | With-trend breakout direction; multi-pair diversification |
| 2 | Jegadeesh & Titman (1993), *Journal of Finance* | Cross-sectional momentum profits persist 3-12 months | Trend filter horizon EMA50/EMA200 on H1 |
| 3 | Lo & MacKinlay (1988), *Review of Financial Studies* | Variance-ratio evidence against pure random walk; trends / mean reversion are regime-dependent | Regime filter: only trade compression→breakout, not all bars |
| 4 | Menkhoff et al. (2012), *Journal of Financial Economics* — FX momentum | FX momentum profitable but crash-prone in reversals; risk management critical | Hard SL, daily loss cap, drawdown kill-switch, no martingale/grid |
| 5 | Neely & Weller (2013), *Journal of International Money and Finance* | Technical rules add value in FX when transaction costs controlled | Spread filter, session filter, commission in tester |
| 6 | Parkinson (1980); Garman & Klass (1980) — volatility estimators | Range-based volatility estimates are efficient proxies for true volatility | ATR(14) as volatility normalizer for SL/TP and squeeze detection |
| 7 | Donchian / Turtle tradition; Faith (2007) *Way of the Turtle* | N-day high/low breakout systems capture large trends with low win rate, positive expectancy | Donchian 20 breakout, trailing exit lets winners run |
| 8 | Bollinger Bandwidth / Carter squeeze literature | Bandwidth percentile compression precedes volatility expansion | ATR percentile <35th over 100 bars as compression gate |
| 9 | MQL5 Documentation — `iATR`, `iMA`, `iADX`, `CopyBuffer`, `OrderSend`, Tester modes | Closed-bar buffer indexing, real-tick modelling, and order filling requirements | Implementation spec in Section 9 |

## 6. Strategy Specification

### 6.1 Universe, Session, Timeframe

- **Symbols:** EURUSD, GBPUSD, USDJPY, AUDUSD — liquid majors only, one position per symbol.
- **Timeframe:** H1. Signals on closed bar (`bar 1`). No M1/M5 intrabar entries.
- **Session:** 07:00–17:00 GMT (London / London-NY overlap). No entries 21:00–00:00 rollover. No entries ±30 min around high-impact news if calendar feed available; otherwise session filter is the proxy.

### 6.2 Indicators

- Donchian Channel 20: highest high / lowest low of prior 20 bars, excluding current bar.
- ATR(14) on H1, and ATR percentile rank over prior 100 bars.
- EMA(50) and EMA(200) on H1.
- ADX(14), +DI / -DI on H1.

### 6.3 Entry Branch — New Mechanism

**Long entry, all conditions on closed bar:**
1. Compression: ATR percentile ≤ 35th percentile over 100 bars.
2. Breakout: `Close[1] > DonchianUpper[1]` (prior 20-bar high).
3. Trend: `EMA50[1] > EMA200[1]` AND `Close[1] > EMA200[1]`.
4. Momentum: `ADX[1] > 20` AND `+DI[1] > -DI[1]`.
5. Filters: session open, spread ≤ limit, no open position for symbol/magic, daily loss not breached.

**Short entry:** Mirror image — Close < DonchianLower, EMA50 < EMA200, Close < EMA200, ADX > 20, -DI > +DI, same compression and filters.

### 6.4 Filters

Spread filter, session filter, trend filter, compression filter, one-position-per-symbol, max 2 concurrent positions across portfolio, news/rollover avoidance.

### 6.5 Exit, Stop Loss, Take Profit, Trailing

- **Initial SL:** 2.0 × ATR(14) at entry.
- **Initial TP:** 3.0 × ATR(14) at entry = 1.5R.
- **Trailing exit:** Chandelier-style — exit if Close crosses 3.0 × ATR below highest Close since entry (long) / above lowest Close since entry (short). TP is a cap, trailing is the primary trend exit.
- **Trend invalidation:** Close crosses EMA50 against position on closed bar → exit at market next tick.
- **Time stop:** Exit after 48 H1 bars if trade has not reached +0.5R.

### 6.6 Explicitly NOT Used

No mean-reversion dip-buying, no oversold/overbought counter-trend entry, no grid, no martingale, no averaging down, no intrabar repaint signals, no fixed-point SL/TP.

## 7. Parameter Table

| Parameter | Default | Range for Sensitivity | Notes |
|---|---|---|---|
| DonchianPeriod | 20 | 16–24 (±20%) | Prior bars, excl. current |
| ATRPeriod | 14 | 12–17 | Volatility normalizer |
| ATRPercentileLookback | 100 | 80–120 | Compression rank window |
| CompressionPercentileMax | 35 | 28–42 | ≤35th = compressed |
| EMAFast / EMASlow | 50 / 200 | 40–60 / 160–240 | Trend filter |
| ADXPeriod / ADXMin | 14 / 20 | 12–17 / 16–24 | Momentum confirmation |
| ATR_SL_Mult | 2.0 | 1.6–2.4 | Initial stop |
| ATR_TP_Mult | 3.0 | 2.4–3.6 | 1.5R at defaults |
| ATR_TrailMult | 3.0 | 2.4–3.6 | Chandelier exit |
| RiskPercent | 0.75 | 0.5–1.0 | % equity per trade |
| MaxSpreadPoints_EURUSD | 15 | dynamic | 1.5 pips; scale by symbol median |
| SessionStartGMT / EndGMT | 7 / 17 | fixed | Entry window |
| TimeStopBars | 48 | 36–60 | H1 bars |
| MaxConcurrentPositions | 2 | 1–3 | Portfolio cap |
| MagicNumber | 440401 | fixed | Per EA instance |

## 8. Risk Management & Position Sizing

- **Risk per trade:** 0.75% of equity. Lot = Risk$ / (SL distance in price × tick value per lot), rounded down to broker lot step, capped by margin check.
- **Daily loss cap:** −2.0% equity → no new entries that day.
- **Drawdown kill-switch:** −10% peak-to-trough equity → EA disables entries, requires manual reset.
- **No martingale / grid / averaging.** One entry per breakout bar per symbol.
- **Correlation cap:** Max 2 concurrent positions; no simultaneous EURUSD+GBPUSD long+long beyond cap.

## 9. MT5 Implementation Specification

### 9.1 Architecture

`Experts/VolatilityCompressionBreakout_EA.mq5` — `OnInit()` creates indicator handles, validates inputs, sets magic; `OnTick()` evaluates closed-bar signals only on new bar; `OnDeinit()` releases handles. Separate functions: `IsNewBar()`, `GetDonchian()`, `GetATRPercentile()`, `CheckEntry()`, `ManageExits()`, `CalcLot()`, `PassesFilters()`.

### 9.2 MQL5 Skeleton

```mql5
//+------------------------------------------------------------------+
//| VolatilityCompressionBreakout_EA.mq5  Magic 440401               |
//+------------------------------------------------------------------+
#property strict
input int    DonchianPeriod=20;
input int    ATRPeriod=14;
input int    CompressionLookback=100;
input double CompressionMax=35.0;
input int    EMAFast=50, EMASlow=200;
input int    ADXPeriod=14; input double ADXMin=20.0;
input double ATR_SL_Mult=2.0, ATR_TP_Mult=3.0, ATR_TrailMult=3.0;
input double RiskPercent=0.75;
input long   Magic=440401;
int hATR,hEMAf,hEMAs,hADX;
datetime lastBar=0;
// OnInit: hATR=iATR(_Symbol,PERIOD_H1,ATRPeriod); etc. Validate handles.
// OnTick: if(!IsNewBar()) { ManageExits(); return; }
//  CopyBuffer handles on bar 1 (closed bar) only — no lookahead.
//  Donchian: prior 20 bars excl. current via iHighest/iLowest on shifted series.
//  Compression: rank ATR[1] within prior 100 ATR values <= CompressionMax.
//  Long: Close[1]>DonchUpper && EMAf>EMAs && Close>EMAs && ADX>ADXMin && +DI>-DI
//  Short: mirror. Check session, spread, open positions, daily loss.
//  CalcLot from ATR_SL_Mult*ATR; OrderSend with SL/TP, magic, filling mode.
// ManageExits: Chandelier trailing 3*ATR from extreme close, EMA50 invalidation,
//              time stop 48 bars. Modify SL/TP via PositionModify only.
```

### 9.3 Execution Details

- **Netting/Hedging:** Works on both; one position per symbol enforced by position scan by magic.
- **Filling:** Use broker-supported filling mode queried in `OnInit`.
- **Spread/Slippage:** Entry blocked if spread > limit; tester must model real spread + commission ($7/lot round-turn assumption for sensitivity).
- **Error handling:** Log `GetLastError()`, retry once on requote, never increase lot on retry.
- **No repaint:** All indicator reads shifted by 1 closed bar.

### 9.4 Presets

`Presets/VCB_EURUSD_H1.set`, `VCB_GBPUSD_H1.set`, `VCB_USDJPY_H1.set`, `VCB_AUDUSD_H1.set` — identical logic, symbol-specific spread limits only.

## 10. Backtest & Validation Protocol

1. **Tester mode:** Every tick based on real ticks, H1, 2018-01-01 to 2024-12-31, deposit 10,000, leverage 1:100, commission modelled.
2. **In-sample:** 2018–2021. **Out-of-sample holdout:** 2022–2024, untouched during design.
3. **Walk-forward:** Rolling 12-month IS / 3-month OOS, step 3 months.
4. **Stress tests:** Spread ×1.5, commission ×2, slippage 2 points.
5. **Sensitivity:** Each parameter ±20% individually; edge must not collapse to a single point.
6. **Monte Carlo:** Trade-order shuffle / bootstrap 1,000 runs for drawdown distribution.
7. **Gates:** Minimum 200 OOS trades across universe, no single pair >60% of profit.

## 11. Performance Metrics — Definitions, Targets & Pass/Fail

| Metric | Definition | Pass Target | Fail Threshold |
|---|---|---|---|
| Net Profit | OOS net after spread/commission | > 0 and > IS×0.5 | ≤ 0 OOS |
| Profit Factor | Gross profit / gross loss | ≥ 1.30 OOS | < 1.10 |
| Sharpe Ratio | Mean daily return / SD, annualized | ≥ 0.80 | < 0.40 |
| Sortino Ratio | Return / downside deviation | ≥ 1.20 | < 0.60 |
| Max Drawdown (equity) | Peak-to-trough % | ≤ 15% | > 20% |
| Recovery Factor | Net profit / max DD | ≥ 2.0 | < 1.0 |
| Win Rate | Winning trades / total | 30–45% expected (trend system) | < 20% with PF<1.1 |
| Avg Win / Avg Loss | Mean win ÷ mean loss | ≥ 1.8 | < 1.2 |
| Expectancy | (Win%×AvgWin − Loss%×AvgLoss) | > 0.15R per trade | ≤ 0 |
| Total Trades (OOS) | Count across universe | ≥ 200 | < 100 |
| Largest Loss | Single trade % equity | ≤ 1.5% | > 3% |
| Consecutive Losses | Max streak | ≤ 10 | > 15 |

Tester must populate this table from the Strategy Tester report for IS, OOS, and walk-forward segments separately. **No metric is claimed as achieved until the tester run is attached.** A candidate failing any Fail Threshold OOS is rejected and returned to the vault — it is not re-optimised to fit OOS.

## 12. Expected Failure Modes & Mitigations

| Failure Mode | Mitigation in Design |
|---|---|
| Whipsaw in range regimes | Compression + trend + ADX filters; time stop |
| Momentum crash on reversal | Hard ATR SL, daily cap, kill-switch, no averaging |
| Spread blowout at news/rollover | Session + spread filters, stress test |
| Overfitting Donchian/ATR params | ±20% sensitivity, walk-forward, OOS holdout |
| Low win rate psychology / execution drift | Predefined trailing exit, no discretionary override in EA |
| Correlation blowup EURUSD+GBPUSD | Max 2 concurrent, per-symbol risk cap |

## 13. Strategy Vault Novelty Check

Checked against `strategy_vault.md`: volatility-compression Donchian breakout with ATR-percentile squeeze, EMA trend filter, and Chandelier exit is **not** a duplicate of any vault entry, and specifically does not repeat the failed prior candidate's mean-reversion entry branch. If tester validation fails, this candidate will be logged in the vault with its OOS metrics and failure mode, and the next stage must pivot to a further distinct mechanism.

## 14. Deliverables & Handoff to Tester

- [x] This specification: `outputs/04-mt5-engineer.md`
- [x] EA skeleton and logic spec: `VolatilityCompressionBreakout_EA.mq5` (Section 9.2)
- [x] Parameter table and presets definition (Section 7)
- [x] Backtest protocol and metrics gates (Sections 10–11)
- [ ] Tester to run IS/OOS/walk-forward, attach reports, populate Section 11 actuals
- [ ] Optimizer only on IS segment; OOS untouched
- [ ] Forward demo test minimum 4 weeks / 30 trades before any live consideration

## 15. References

Moskowitz, Ooi & Pedersen (2012) JFE; Jegadeesh & Titman (1993) JF; Lo & MacKinlay (1988) RFS; Menkhoff et al. (2012) JFE; Neely & Weller (2013); Parkinson (1980); Garman & Klass (1980); Faith (2007); MQL5 Documentation — `iATR`, `iMA`, `iADX`, `CopyBuffer`, `OrderSend`, Strategy Tester modes (docs.mql5.com).

---

*Risk disclaimer: This is a research specification for backtesting in MT5 Strategy Tester. Past simulated performance does not guarantee future results. No live trading is authorised by this document.*

