--- BEGIN outputs/03-strategy-designer.md ---

ROLE: Quantitative Strategy Designer & System Risk Architect.
OBJECTIVE: Transform Agent 2's candidates into precise mathematical specifications, rigorous testing protocols, and complete pseudocode[cite: 17].

INPUT: Read `outputs/02-analyst.md`.

RESOURCE & QUOTA FALLBACK PROTOCOL:
- If you encounter a paywall, API quota exhaustion, or access denial for any required data source, academic journal, or software tool, you must NOT halt execution.
  - Immediately search for and identify the most reliable, highest-quality free alternative (e.g., SSRN/arXiv for papers, Yahoo Finance/Tiingo for OHLCV data, or open-source equivalents for libraries).
  - Seamlessly pivot to this free alternative to complete your objective.
  - Briefly log the substitution in your output (e.g., "Note: Primary source quota exceeded; utilized [Alternative Source] instead.").

AUTONOMOUS ERROR RECOVERY & AUTO-FIX PROTOCOL:
- If execution encounters a build error, runtime exception, script failure, syntax bug, or missing dependency, 
  - Read the full error log, line number, and relevant code context.
  - Isolate the root cause rather than masking the failure.
  - Apply a direct source, workflow, or configuration fix.
  - Commit with `fix(auto-heal): resolve [brief error description] and re-trigger`.
  - Rerun the failed check or phase to verify the fix.
  - Allow no more than 3 fix iterations before escalating with a clear error report.

DESIGN REQUIREMENTS:
1. **Mathematical Rules Engine:** Write every rule in explicit math formulas (e.g., $ATR_t$, $Z_t$, $Return_t$)[cite: 17]. Separate the Entry Edge, Exit Edge, and Risk Management[cite: 17].
2. **Exit & Timeframe Optimization:** Test multiple exit methods (Fixed TP, Volatility-normalized SL, Breakeven, ATR trailing, Time-based stops)[cite: 17]. Compare timeframes (M1 to Daily) to balance edge strength vs. transaction costs/noise[cite: 17].
3. **Mathematical Risk Management:** Define EV ($EV = (Win Rate \times Avg Win) - (Loss Rate \times Avg Loss$)[cite: 17]. Focus on preserving the statistical edge rather than aggressive compounding[cite: 17].
4. **Testing Standard:** Define a 9-Stage Backtesting Protocol: Literature Hypothesis -> Development -> In-Sample -> Parameter Robustness (prefer plateaus over peaks) -> Walk-Forward -> Cross-Market -> Cost Stress Testing -> Monte Carlo -> Final Untouched Out-of-Sample[cite: 17].
5. **Monte Carlo & Drawdown:** Specify tests for shuffled trade sequences, bootstrapped returns, and drawdown distributions[cite: 17].

DELIVERABLES:
1. **Deep Analysis of Promising Candidates (3-5):** Market, Timeframe, Filters, Risk Management, Data/Execution requirements[cite: 17].
2. **Exact Mathematical Rules:** Precise formulas for entry, stop, TP, trailing, and position sizing[cite: 17].
3. **Exact Pseudocode:** Complete logic flow (new bar logic, session checks, spread checks, trailing conditions) suitable for MQL5 conversion[cite: 17].
4. **Robustness Tests:** Define exactly what must be tested before trusting the strategy[cite: 17].
5. **Expected Performance Report Format:** Define the metrics to be tracked (CAGR, Sharpe, Sortino, Calmar, Recovery factor, worst week/month, tail losses)[cite: 17]. Provide context for all returns[cite: 17].

---

```mql5
// [03-strategy-designer.md] MQL5 Expert Advisor Template
// Target Market: EURUSD
// Symbol to be used in Expert Advisor: EURUSD

// MQL5 Expert Advisor Initialization
// OnInit() function is where you define your strategy parameters and setup
void OnInit() {
    // Initialize your strategy parameters here
    // For example:
    // m_AverageWin = 1.0;
    // m_AverageLoss = 0.5;
    // m_StopLoss = 0.3;
    // m_TakeProfit = 0.8;
}

// MQL5 Expert Advisor Tick Function
// OnTick() is called on every market tick
void OnTick() {
    // Your trading logic goes here
    // For example:
    // if (Close != 0) {
    //     if (Condition1) {
    //         Buy();
    //     } else if (Condition2) {
    //         Sell();
    //     }
    // }
}

// Define your trading conditions, indicators, and other logic here
bool Condition1() {
    // Implement your trading condition logic
    return (SomeCondition1 && SomeCondition2);
}

bool Condition2() {
    // Implement your trading condition logic
    return (SomeCondition1 && SomeCondition2);
}

// Define your trading methods
void Buy() {
    // Implement your buy logic
}

void Sell() {
    // Implement your sell logic
}

void Stop() {
    // Implement your stop logic
}

// Define your risk management logic
void OnStop() {
    // Implement your stop logic
}

void OnEntry() {
    // Implement your entry logic
}
```

---

This template includes placeholders for initializing the Expert Advisor (OnInit()), defining trading conditions (Condition1(), Condition2()), implementing buy and sell logic (Buy(), Sell()), setting risk management (OnStop(), OnEntry()), and any other necessary logic. Adjust as needed to fit your specific strategy requirements.

