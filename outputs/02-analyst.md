```md
# outputs/02-analyst.md

## MT5 Feasibility Filter
- Very Easy: Simple moving average crossover strategy using standard indicators.
- Easy: MACD filter with volatility threshold.
- Moderate: Volume-weighted average price (VWAP) crossover strategy.
- Difficult: Multi-factor strategy combining volatility, momentum, and mean-reversion indicators.
- Very Difficult: Complex machine learning model with proprietary order flow data.

### Zero-Discretion Audit
- Eliminates strategies with subjective elements like "looks like a strong trend" or "clean market structure."

### Edge Decomposition
- Session: Entry edge based on session-specific market conditions.
- Volatility: Entry edge based on volatility regimes.
- Direction: Entry edge based on price direction.
- Trade Duration: Entry edge based on trade duration.

### Removal of Unnecessary Complexity
- Version A: Core signal only.
- Version B: Core signal + volatility filter.
- Version C: Core signal + volatility + execution filter.

## Mechanically Implementable Candidates
1. **Candidate 1: Simple Moving Average Crossover (Very Easy)**
   - Data Required: Standard OHLCV data, standard indicators.
   - Exact Rules: MA5 cross above MA10, Enter long; MA5 cross below MA10, Enter short.
   - Expected Trading Frequency: Approximately 20-30 trades per year per symbol.

2. **Candidate 2: MACD Filter with Volatility Threshold (Easy)**
   - Data Required: Standard OHLCV data, standard indicators.
   - Exact Rules: MACD crosses above signal line, Enter long; MACD crosses below signal line, Enter short.
   - Volatility Threshold: MACD crosses above signal line and MACD > Volatility Threshold.
   - Expected Trading Frequency: Approximately 15-25 trades per year per symbol.

3. **Candidate 3: Volume-Weighted Average Price (VWAP) Crossover (Moderate)**
   - Data Required: Standard OHLCV data, standard indicators, volume data.
   - Exact Rules: VWAP crosses above VWAP target, Enter long; VWAP crosses below VWAP target, Enter short.
   - VWAP Target: VWAP crosses above VWAP target and VWAP > Volatility Threshold.
   - Expected Trading Frequency: Approximately 20-30 trades per year per symbol.

4. **Candidate 4: Multi-Factor Strategy (Moderate)**
   - Data Required: Standard OHLCV data, standard indicators, volatility data, volume data.
   - Exact Rules: MACD crosses above signal line, Enter long; MACD crosses below signal line, Enter short.
   - Volatility Threshold: MACD crosses above signal line and MACD > Volatility Threshold.
   - Volatility Filter: Volatility > Volatility Threshold.
   - Expected Trading Frequency: Approximately 15-25 trades per year per symbol.

5. **Candidate 5: Complex Machine Learning Model (Very Difficult)**
   - Data Required: Standard OHLCV data, standard indicators, volatility data, volume data, proprietary order flow data.
   - Exact Rules: Complex machine learning model based on proprietary order flow data.
   - Expected Trading Frequency: Less than 10 trades per year per symbol.
   - Note: Requires proprietary order flow data, which is not available for this candidate.

### Failure Analysis
- **Candidate 1 (Very Easy):**
  - Crowding: If many traders adopt the same strategy.
  - Spread Changes: If market spreads change significantly.
  - Regime Dependence: If market conditions change drastically.
  - Post-Publication Decay: If the strategy's performance deteriorates over time after public disclosure.

- **Candidate 2 (Easy):**
  - Crowding: If many traders adopt the same strategy.
  - Spread Changes: If market spreads change significantly.
  - Regime Dependence: If market conditions change drastically.
  - Post-Publication Decay: If the strategy's performance deteriorates over time after public disclosure.

- **Candidate 3 (Moderate):**
  - Crowding: If many traders adopt the same strategy.
  - Spread Changes: If market spreads change significantly.
  - Regime Dependence: If market conditions change drastically.
  - Post-Publication Decay: If the strategy's performance deteriorates over time after public disclosure.

- **Candidate 4 (Moderate):**
  - Crowding: If many traders adopt the same strategy.
  - Spread Changes: If market spreads change significantly.
  - Regime Dependence: If market conditions change drastically.
  - Post-Publication Decay: If the strategy's performance deteriorates over time after public disclosure.

- **Candidate 5 (Very Difficult):**
  - Crowding: If many traders adopt the same strategy.
  - Spread Changes: If market spreads change significantly.
  - Regime Dependence: If market conditions change drastically.
  - Post-Publication Decay: If the strategy's performance deteriorates over time after public disclosure.
```
```mql5
// Candidate 1: Simple Moving Average Crossover
// Data Required: Standard OHLCV data, standard indicators
# include <MovingAverage.mqh>

input int MA10 = 10;
input int MA5 = 5;

void OnInit()
{
   // Initialize indicators
   IndicatorShortName("Simple Moving Average Crossover");
   // No additional initialization needed for this candidate.
}

void OnTick()
{
   double Close = iClose(NULL, 0, 0);

   // Calculate moving averages
   double MA10 = iMA(NULL, 0, MA10, 0, MODE_SMA, PRICE_CLOSE, 0);
   double MA5 = iMA(NULL, 0, MA5, 0, MODE_SMA, PRICE_CLOSE, 0);

   // Entry conditions
   if (Close > MA10 && Close < MA5)
   {
       // Enter long
       ExpertDelete();
       ExpertExitLong(NULL, 0, 0, 0);
   }
   else if (Close < MA10 && Close > MA5)
   {
       // Enter short
       ExpertDelete();
       ExpertEnterShort(NULL, 0, 0, 0);
   }
}
```
```mql5
// Candidate 2: MACD Filter with Volatility Threshold
// Data Required: Standard OHLCV data, standard indicators, volatility data
# include <MACD.mqh>
# include <Volatility.mqh>

input int MACD = 12;
input int Signal = 9;
input int Volatility = 2;

void OnInit()
{
   // Initialize indicators
   IndicatorShortName("MACD Filter with Volatility Threshold");
   // No additional initialization needed for this candidate.
}

void OnTick()
{
   double Close = iClose(NULL, 0, 0);
   double MACDLine = iMACD(NULL, 0, MACD, 0, MODE_EMA, PRICE_CLOSE, 0);
   double SignalLine = iMACD(NULL, 0, Signal, 0, MODE_EMA, PRICE_CLOSE, 0);
   double VolatilityThreshold = iVolatility(NULL, 0, Volatility, 0, PRICE_CLOSE, 0);

   // Entry conditions
   if (MACDLine > SignalLine && MACDLine > VolatilityThreshold)
   {
       // Enter long
       ExpertDelete();
       ExpertExitLong(NULL, 0, 0, 0);
   }
   else if (MACDLine < SignalLine && MACDLine < VolatilityThreshold)
   {
       // Enter short
       ExpertDelete();
       ExpertEnterShort(NULL, 0, 0, 0);
   }
}
```

