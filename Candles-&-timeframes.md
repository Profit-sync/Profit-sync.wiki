**The Altcoin Trading Services Script Library** supports all type of candles (Traditional, Heikhin Ashi, Renko) and timeframes.  On each script, there are a few things you need to know before you get started on using one of these candle preferences.

**Candles:**

*  **Traditional candles:** Traditional candles are far and away the best and most accurate you can use with these scripts.  With our instant ATSbot, you have the ability to buy right on the buy sell signal on your chart.  The back-tester will give less accurate results.  You can read more about [backtesting](https://github.com/Altcointradingservices/Script-library/wiki/Backtesting-vs-realtime-testing), because back-testing can give you incomplete information compared to real-time testing.

*  **Heikhin Ashi candles:** Heikhin Ashi candles will always looks nice on the chart, and however this can trigger incorrect results from the back-tester.  These candles are based on formulas calculated on traditional candles (read below).  Because of this, the price can have a difference of between .1% and 3% (in rare cases, even more).  When you see this sort of discrepancy, it is usually accompanied by a "pump" or a "dump" candle.  The alert will go off, but the real-time price is already in the high or the low of the candle.  Heikhin ashi is a great way to spot trends, and back-test can sometimes give you amazing results, but it's not always that accurate as traditional candles.

**Normal candlestick charts are composed of a series of open-high-low-close (OHLC) candles, set apart by a time series.  The Heikin-Ashi technique uses a modified formula:**


* Close = (Open + High + Low + Close) / 4 o This is the average price of the current bar.
* Open = (Open of Previous Bar + Close of Previous Bar) / 2 o This is the midpoint of the previous bar.
* High = Max of (High, Open, Close) o Highest value of the three.
* Low = Min of (Low, Open, Close) o Lowest value of the three.

**Renko candles:** Are based on just price movement and not like traditional and Heikhin Ashi (based on price movement and timeframe).  If a coin stays around the same price for a day you will not see any movement on your chart.  If you like to use Renko candles, there are some extra steps in creating [settings](https://github.com/Altcointradingservices/Script-library/wiki/Renko-settings-and-alerts) before you can use one of our scripts.


**Timeframes:** 

With the ATS Script Library, in combination with the ATS Trexen, you are able to use the scripts on each timeframe - even the 1 min chart for small scalps.  It is advisable to look for the bigger scalps(30-60 min+) and follow larger trends, to avoid too many small trades.  Some traders like to just scalp .5-3% on 30-50 pairs 24/7.  It depends on the strategy you prefer.  If you use trailing, you will be able to catch those good up-trends and pumps.

![](https://cdn.discordapp.com/attachments/524503549686710282/525633071765127178/unknown.png)