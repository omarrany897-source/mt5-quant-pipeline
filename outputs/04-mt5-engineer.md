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

