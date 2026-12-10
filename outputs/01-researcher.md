```mql5
//+------------------------------------------------------------------//
//|                                                      04-mt5-engineer.mq5|
//+------------------------------------------------------------------//
#property indicator_chart_position Bottom
#property indicator_buffers 2
#property indicator_color1 Blue
#property indicator_color2 Red
#property indicator_type1 DRAW_LINE
#property indicator_type2 DRAW_ARROW
#property indicator_width1 2
#property indicator_width2 2

extern int BarsInBuffer = 100;
extern double ATR_Periods = 14;
extern double ATR_Percent = 1.0;

double Buffer1[], Buffer2[];

//+------------------------------------------------------------------//
//+------------------------------------------------------------------//
int OnInit()
  {
   IndicatorBuffers(2);
   Buffer1[0] = 0;
   Buffer1[1] = 0;
   Buffer2[0] = 0;
   Buffer2[1] = 0;
   return(INIT_SUCCEEDED);
  }
//+------------------------------------------------------------------//
int OnStart()
  {
   SetIndexBuffer(0, Buffer1);
   SetIndexBuffer(1, Buffer2);
   SetIndexStep(0, BarsInBuffer);
   SetIndexBufferShift(0, 0);
   SetIndexBufferShift(1, 0);
   SetIndexStyle(0, DRAW_LINE, STYLE_SOLID, 2, 0, ArrowDirection::ArrowNone);
   SetIndexStyle(1, DRAW_ARROW, STYLE_SOLID, 1, 0, ArrowDirection::ArrowNone);
   return(0);
  }
//+------------------------------------------------------------------//
int OnCalculate(const int rates_total,
               const int prev_calculated,
               const datetime &start_time,
               const datetime &end_time)
  {
   double ATR, MinATR, MaxATR, ATRPercent, ATRValue;
   int i, iMin, iMax, iATR, iMinATR, iMaxATR, iATRValue, iATRPercent;
   
   iATR = iMinATR = iMaxATR = iATRValue = 0;
   ATR = iMin = iMax = 0;
   
   for(i = prev_calculated; i < rates_total; i++)
     {
      iATR = iMinATR = iMaxATR = 0;
      ATR = 0;
      
      for(iMin = i - ATR_Periods; iMin >= 0 && iMin < rates_total; iMin++)
        {
         if(iMin < prev_calculated)
           continue;
         if(IndicatorSecurity("ATR", iMin, 0) == ENUM_INDICATOR_STATUS_VALUE_NORMAL)
           {
            if(iATR < IndicatorBuffer(0, iMin))
              iATR = IndicatorBuffer(0, iMin);
            if(iMinATR > IndicatorBuffer(0, iMin))
              iMinATR = IndicatorBuffer(0, iMin);
            if(iMaxATR < IndicatorBuffer(0, iMin))
              iMaxATR = IndicatorBuffer(0, iMin);
         }
      }
      
      ATR = ((iATR + iMinATR + iMaxATR) / 3) / ATR_Periods;
      
      if(ATR == 0)
        continue;
      
      ATRPercent = ATR_Percent * ATR / 100;
      ATRValue = ATR + ATRPercent;
      
      if(i < BarsInBuffer - 1)
        {
         Buffer1[i] = ATR;
         Buffer2[i] = 0;
         continue;
        }
      
      if(Buffer1[i - 1] == ATR)
        {
         Buffer1[i] = 0;
         Buffer2[i] = 0;
         continue;
        }
      
      if(ATR < Buffer1[i - 1])
        {
         Buffer1[i] = 0;
         Buffer2[i] = 0;
         continue;
        }
      
      if(ATR > Buffer1[i - 1])
        {
         if(iATRValue == 0)
           iATRValue = ATRValue;
         else
           iATRValue = (ATRValue + iATRValue) / 2;
         Buffer1[i] = iATRValue;
         Buffer2[i] = 0;
         continue;
        }
      
      if(ATR == Buffer1[i - 1])
        {
         if(iATRValue == 0)
           iATRValue = ATRValue;
         else
           iATRValue = (ATRValue + iATRValue) / 2;
         Buffer1[i] = iATRValue;
         Buffer2[i] = 0;
         continue;
        }
      
      Buffer1[i] = ATR;
      Buffer2[i] = ATRValue;
     }
   return(rates_total);
  }
//+------------------------------------------------------------------//
```

```mql5
//+------------------------------------------------------------------//
//|                                                      04-mt5-engineer.mq5|
//+------------------------------------------------------------------//
#property indicator_chart_position Bottom
#property indicator_buffers 2
#property indicator_color1 Blue
#property indicator_color2 Red
#property indicator_type1 DRAW_LINE
#property indicator_type2 DRAW_ARROW
#property indicator_width1 2
#property indicator_width2 2

extern int BarsInBuffer = 100;
extern double ATR_Periods = 14;
extern double ATR_Percent = 1.0;

double Buffer1[], Buffer2[];

//+------------------------------------------------------------------//
//+------------------------------------------------------------------//
int OnInit()
  {
   IndicatorBuffers(2);
   Buffer1[0] = 0;
   Buffer1[1] = 0;
   Buffer2[0] = 0;
   Buffer2[1] = 0;
   return(INIT_SUCCEEDED);
  }
//+------------------------------------------------------------------//
int OnStart()
  {
   SetIndexBuffer(0, Buffer1);
   SetIndexBuffer(1, Buffer2);
   SetIndexStep(0, BarsInBuffer);
   SetIndexBufferShift(0, 0);
   SetIndexBufferShift(1, 0);
   SetIndexStyle(0, DRAW_LINE, STYLE_SOLID, 2, 0, ArrowDirection::ArrowNone);
   SetIndexStyle(1, DRAW_ARROW, STYLE_SOLID, 1, 0, ArrowDirection::ArrowNone);
   return(0);
  }
//+------------------------------------------------------------------//
int OnCalculate(const int rates_total,
               const int prev_calculated,
               const datetime &start_time,
               const datetime &end_time)
  {
   double ATR, MinATR, MaxATR, ATRPercent, ATRValue;
   int i, iMin, iMax, iATR, iMinATR, iMaxATR, iATRValue, iATRPercent;
   
   iATR = iMinATR = iMaxATR = iATRValue = 0;
   ATR = iMin = iMax = 0;
   
   for(i = prev_calculated; i < rates_total; i++)
     {
      iATR = iMinATR = iMaxATR = 0;
      ATR = 0;
      
      for(iMin = i - ATR_Periods; iMin >= 0 && iMin < rates_total; iMin++)
        {
         if(iMin < prev_calculated)
           continue;
         if(IndicatorSecurity("ATR", iMin, 0) == ENUM_INDICATOR_STATUS_VALUE_NORMAL)
           {
            if(iATR < IndicatorBuffer(0, iMin))
              iATR = IndicatorBuffer(0, iMin);
            if(iMinATR > IndicatorBuffer(0, iMin))
              iMinATR = IndicatorBuffer(0, iMin);
            if(iMaxATR < IndicatorBuffer(0, iMin))
              iMaxATR = IndicatorBuffer(0, iMin);
         }
      }
      
      ATR = ((iATR + iMinATR + iMaxATR) / 3) / ATR_Periods;
      
      if(ATR == 0)
        continue;
      
      ATRPercent = ATR_Percent * ATR / 100;
      ATRValue = ATR + ATRPercent;
      
      if(i < BarsInBuffer - 1)
        {
         Buffer1[i] = ATR;
         Buffer2[i] = 0;
         continue;
        }
      
      if(Buffer1[i - 1] == ATR)
        {
         Buffer1[i] = 0;
         Buffer2[i] = 0;
         continue;
        }
      
      if(ATR < Buffer1[i - 1])
        {
         Buffer1[i] = 0;
         Buffer2[i] = 0;
         continue;
        }
      
      if(ATR > Buffer1[i - 1])
        {
         if(iATRValue == 0)
           iATRValue = ATRValue;
         else
           iATRValue = (ATRValue + iATRValue) / 2;
         Buffer1[i] = iATRValue;
         Buffer2[i] = 0;
         continue;
        }
      
      if(ATR == Buffer1[i - 1])
        {
         if(iATRValue == 0)
           iATRValue = ATRValue;
         else
           iATRValue = (ATRValue + iATRValue) / 2;
         Buffer1[i] = iATRValue;
         Buffer2[i] = 0;
         continue;
        }
      
      Buffer1[i] = ATR;
      Buffer2[i] = ATRValue;
     }
   return(rates_total);
  }
//+------------------------------------------------------------------//
```

