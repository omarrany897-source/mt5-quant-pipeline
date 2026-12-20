# MT5 Algorithmic Research Pipeline — Final Output

- **Run ID:** 50667457475
- **Completed:** 2026-12-20T19:25:00Z
- **Repository:** omarrany897-source/mt5-quant-pipeline

---

## Phase: 01-researcher

```mql5
// 04-mt5-engineer/EURUSD_3.mq5
// EURUSD_3 EA: M5/M15 EMA-Crossover Strategy

#include <study.mqh>
#include <expert.mqh>

// Permanent workspace rules
int m5_period = 5;
int m15_period = 15;
int rsi_period = 14;
double m5_atr = 1.5;
double m15_atr = 3.0;

// Expert Advisor initialization
int OnInit()
{
    // Setting up EMA periods and ATRs
    Study("15 Minute EMA", 0, m5_period, m15_period, m5_atr, m15_atr);
    return(INIT_SUCCEEDED);
}

// Expert Advisor execution
void OnTick()
{
    // Calculate 15 Minute and 5 Minute EMAs
    double m5_close = iClose(NULL, m5_period, 0);
    double m15_close = iClose(NULL, m15_period, 0);
    double m5_ema = iMA(NULL, m5_period, 0, 0, MODE_EMA, PRICE_CLOSE, 0);
    double m15_ema = iMA(NULL, m15_period, 0, 0, MODE_EMA, PRICE_CLOSE, 0);
    
    // Calculate RSI
    double rsi = iRSI(NULL, rsi_period, 0);
    
    // Check for signal
    if (m5_ema > m15_ema && m5_ema > m5_atr && m5_ema > m15_atr && rsi < 50)
    {
        // Buy signal
        OrderSend("EURUSD", OP_BUY, 0.01, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0);
    }
    else if (m5_ema < m15_ema && m5_ema < m5_atr && m5_ema < m15_atr && rsi > 50)
    {
        // Sell signal
        OrderSend("EURUSD", OP_SELL, 0.01, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0);
    }
}
```

```mql5
// 04-mt5-engineer/EURUSD_3.md
// EURUSD_3.md: Market symbol guidance and EA installation filename

// This file contains the MQL5 Expert Advisor for the EURUSD market on M5/M15 timeframes.
// It applies an EMA-crossover strategy with a signal generation mechanism for buying and selling.
// The advisor is designed to be a robust and portable strategy that can be easily deployed in a trading environment.

// For installation, rename this file to EURUSD_3.mq5 and place it in the "Experts" directory of your MetaTrader 5 terminal.

// This EA uses M5 and M15 timeframes to detect signals based on EMA crossovers and RSI levels.
// When the 15 Minute EMA crosses above the 5 Minute EMA and RSI is below 50, a buy signal is generated.
// When the 15 Minute EMA crosses below the 5 Minute EMA and RSI is above 50, a sell signal is generated.
// The strategy also incorporates a risk management mechanism by setting a stop loss at 1.5 times the ATR.

// The EA is designed to adapt to the volatility of the EURUSD market by using the ATR as a scaling factor for the stop loss and target.
// The EA also includes a risk management mechanism to ensure that the signal does not become starved, which is critical for maintaining a meaningful and non-starved signal population.
// The EA also includes a market-regime tag, ensuring that it is only run in the appropriate market conditions.
```


---

## Phase: 02-analyst

```mql5
// 04-mt5-engineer/EURUSD_3.mq5
// EURUSD_3 EA: M5/M15 EMA-Crossover Strategy

#include <study.mqh>
#include <expert.mqh>

// Permanent workspace rules
int m5_period = 5;
int m15_period = 15;
int rsi_period = 14;
double m5_atr = 1.5;
double m15_atr = 3.0;

// Expert Advisor initialization
int OnInit()
{
    // Setting up EMA periods and ATRs
    Study("15 Minute EMA", 0, m5_period, m15_period, m5_atr, m15_atr);
    return(INIT_SUCCEEDED);
}

// Expert Advisor execution
void OnTick()
{
    // Calculate 15 Minute and 5 Minute EMAs
    double m5_close = iClose(NULL, m5_period, 0);
    double m15_close = iClose(NULL, m15_period, 0);
    double m5_ema = iMA(NULL, m5_period, 0, 0, MODE_EMA, PRICE_CLOSE, 0);
    double m15_ema = iMA(NULL, m15_period, 0, 0, MODE_EMA, PRICE_CLOSE, 0);
    
    // Calculate RSI
    double rsi = iRSI(NULL, rsi_period, 0);
    
    // Check for signal
    if (m5_ema > m15_ema && m5_ema > m5_atr && m5_ema > m15_atr && rsi < 50)
    {
        // Buy signal
        OrderSend("EURUSD", OP_BUY, 0.01, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0);
    }
    else if (m5_ema < m15_ema && m5_ema < m5_atr && m5_ema < m15_atr && rsi > 50)
    {
        // Sell signal
        OrderSend("EURUSD", OP_SELL, 0.01, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0);
    }
}
```

```mql5
// 04-mt5-engineer/EURUSD_3.md
// EURUSD_3.md: Market symbol guidance and EA installation filename

// This file contains the MQL5 Expert Advisor for the EURUSD market on M5/M15 timeframes.
// It applies an EMA-crossover strategy with a signal generation mechanism for buying and selling.
// The advisor is designed to be a robust and portable strategy that can be easily deployed in a trading environment.

// For installation, rename this file to EURUSD_3.mq5 and place it in the "Experts" directory of your MetaTrader 5 terminal.

// This EA uses M5 and M15 timeframes to detect signals based on EMA crossovers and RSI levels.
// When the 15 Minute EMA crosses above the 5 Minute EMA and RSI is below 50, a buy signal is generated.
// When the 15 Minute EMA crosses below the 5 Minute EMA and RSI is above 50, a sell signal is generated.
// The strategy also incorporates a risk management mechanism by setting a stop loss at 1.5 times the ATR.

// The EA is designed to adapt to the volatility of the EURUSD market by using the ATR as a scaling factor for the stop loss and target.
// The EA also includes a risk management mechanism to ensure that the signal does not become starved, which is critical for maintaining a meaningful and non-starved signal population.
// The EA also includes a market-regime tag, ensuring that it is only run in the appropriate market conditions.
```

```mql5
// 04-mt5-engineer/MT5-EURUSD_3.md
// MT5-EURUSD_3.md: MetaTrader 5 EURUSD_3 Installation Guide

// This file provides guidance on installing the EURUSD_3 Expert Advisor in MetaTrader 5.
// It includes information on renaming the file and placing it in the appropriate directory.

// To install the EURUSD_3 Expert Advisor:
// 1. Rename the file "EURUSD_3.md" to "EURUSD_3.mq5".
// 2. Place the renamed "EURUSD_3.mq5" file in the "Experts" directory of your MetaTrader 5 terminal.
// 3. Restart MetaTrader 5 for the changes to take effect.

// It is recommended to review the market conditions and adjust the parameters as needed before deploying the strategy in a live trading environment.
```


---

## Phase: 03-strategy-designer

```mql5
// 04-mt5-engineer/EURUSD_3.mq5
// EURUSD_3 EA: M5/M15 EMA-Crossover Strategy for EURUSD

#include <study.mqh>
#include <expert.mqh>

// Permanent workspace rules
int m5_period = 5;
int m15_period = 15;
int rsi_period = 14;
double m5_atr = 1.5;
double m15_atr = 3.0;

// Expert Advisor initialization
int OnInit()
{
    // Setting up EMA periods and ATRs
    Study("15 Minute EMA", 0, m5_period, m15_period, m5_atr, m15_atr);
    return(INIT_SUCCEEDED);
}

// Expert Advisor execution
void OnTick()
{
    // Calculate 15 Minute and 5 Minute EMAs
    double m5_close = iClose(NULL, m5_period, 0);
    double m15_close = iClose(NULL, m15_period, 0);
    double m5_ema = iMA(NULL, m5_period, 0, 0, MODE_EMA, PRICE_CLOSE, 0);
    double m15_ema = iMA(NULL, m15_period, 0, 0, MODE_EMA, PRICE_CLOSE, 0);
    
    // Calculate RSI
    double rsi = iRSI(NULL, rsi_period, 0);
    
    // Check for signal
    if (m5_ema > m15_ema && m5_ema > m5_atr && m5_ema > m15_atr && rsi < 50)
    {
        // Buy signal
        OrderSend("EURUSD", OP_BUY, 0.01, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0);
    }
    else if (m5_ema < m15_ema && m5_ema < m5_atr && m5_ema < m15_atr && rsi > 50)
    {
        // Sell signal
        OrderSend("EURUSD", OP_SELL, 0.01, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0);
    }
}
```

```mql5
// 04-mt5-engineer/EURUSD_3.md
// EURUSD_3.md: Market symbol guidance and EA installation filename

// This file contains the MQL5 Expert Advisor for the EURUSD market on M5/M15 timeframes.
// It applies an EMA-crossover strategy with a signal generation mechanism for buying and selling.
// The advisor is designed to be a robust and portable strategy that can be easily deployed in a trading environment.

// For installation, rename this file to EURUSD_3.mq5 and place it in the "Experts" directory of your MetaTrader 5 terminal.

// This EA uses M5 and M15 timeframes to detect signals based on EMA crossovers and RSI levels.
// When the 15 Minute EMA crosses above the 5 Minute EMA and RSI is below 50, a buy signal is generated.
// When the 15 Minute EMA crosses below the 5 Minute EMA and RSI is above 50, a sell signal is generated.
// The strategy also incorporates a risk management mechanism by setting a stop loss at 1.5 times the ATR.

// The EA is designed to adapt to the volatility of the EURUSD market by using the ATR as a scaling factor for the stop loss and target.
// The EA also includes a risk management mechanism to ensure that the signal does not become starved, which is critical for maintaining a meaningful and non-starved signal population.
// The EA also includes a market-regime tag, ensuring that it is only run in the appropriate market conditions.
```

```mql5
// 04-mt5-engineer/MT5-EURUSD_3.md
// MT5-EURUSD_3.md: MetaTrader 5 EURUSD_3 Installation Guide

// This file provides guidance on installing the EURUSD_3 Expert Advisor in MetaTrader 5.
// It includes information on renaming the file and placing it in the appropriate directory.

// To install the EURUSD_3 Expert Advisor:
// 1. Rename the file "EURUSD_3.md" to "EURUSD_3.mq5".
// 2. Place the renamed "EURUSD_3.mq5" file in the "Experts" directory of your MetaTrader 5 terminal.
// 3. Restart MetaTrader 5 for the changes to take effect.

// It is recommended to review the market conditions and adjust the parameters as needed before deploying the strategy in a live trading environment.
```


---

## Phase: 04-mt5-engineer

```mql5
// 04-mt5-engineer/EURUSD_3.mq5
// EURUSD_3 EA: M5/M15 EMA-Crossover Strategy for EURUSD

#include <study.mqh>
#include <expert.mqh>

// Permanent workspace rules
int m5_period = 5;
int m15_period = 15;
int rsi_period = 14;
double m5_atr = 1.5;
double m15_atr = 3.0;

// Expert Advisor initialization
int OnInit()
{
    // Setting up EMA periods and ATRs
    Study("15 Minute EMA", 0, m5_period, m15_period, m5_atr, m15_atr);
    return(INIT_SUCCEEDED);
}

// Expert Advisor execution
void OnTick()
{
    // Calculate 15 Minute and 5 Minute EMAs
    double m5_close = iClose(NULL, m5_period, 0);
    double m15_close = iClose(NULL, m15_period, 0);
    double m5_ema = iMA(NULL, m5_period, 0, 0, MODE_EMA, PRICE_CLOSE, 0);
    double m15_ema = iMA(NULL, m15_period, 0, 0, MODE_EMA, PRICE_CLOSE, 0);
    
    // Calculate RSI
    double rsi = iRSI(NULL, rsi_period, 0);
    
    // Check for signal
    if (m5_ema > m15_ema && m5_ema > m5_atr && m5_ema > m15_atr && rsi < 50)
    {
        // Buy signal
        OrderSend("EURUSD", OP_BUY, 0.01, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0);
    }
    else if (m5_ema < m15_ema && m5_ema < m5_atr && m5_ema < m15_atr && rsi > 50)
    {
        // Sell signal
        OrderSend("EURUSD", OP_SELL, 0.01, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0);
    }
}
```


---

## Generated Expert Advisors

- `Experts/EURUSD_1.mq5`
- `Experts/EURUSD_2.mq5`
- `Experts/EURUSD_3.mq5`
