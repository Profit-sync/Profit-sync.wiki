**You will always start your script with default settings. When you took a look into al sections you are ready to tweak your script into your profitable setting for you bot or manual trades. You can use some guidelines of ours but we don't advice to use it identical to our settings. There are more profitable ways than our settings.**

If you are new to script and bot trading, we recommend that you start with the scripts that are fairly easy to setup.  They are solid, but simple.  This is the best way to start learning, and begin your mastery of the ATS Script Library.

* ATS Botx
* ATS Dchannel 
* ATS Median
* ATS Rango 
* ATS Step
* ATS Trendbot 1 & 2

For customers that have experience using TradingView/scripts can start off with the more advanced scripts.  We won't say that they're fundamentally superior to the basics.  However, there are more options to tinker with and customize. 

* ATS Bandbot
* ATS Levels
* ATS Magbot
* ATS Margin
* ATS Ranger
* ATS Predictor

The hybrid scripts are a different story, and we do not recommend these for beginners.  They are the most advanced, and work very differently than the basic and advanced scripts.

* ATS Pheonix
* ATS MA-Swing
* ATS GOD-RSI
* ATS ZEN-RSI

The manual scripts that are special designer for only **manual traders** which can't be used for bots so please don't try this it will cause you losses!

* ATS Support & Resistance
* ATS Auto Trendline
* ATS Candles 

When you start tweaking the best advice we can give, is to go true them one by one some will change the entry's/exit's some not. You can change some with 0.0000001+ and some can only changed with higher values 1+. Tweak them bit by bit untill you found a good profitability in the back tester please read down below some more about backtesting vs real- time testing before you stick on backtest results! Personally it's better to look to the entry's and exits and test it in real-time.

**Strategy Settings (Basic):**

![](https://cdn.discordapp.com/attachments/524503549686710282/526035807077662745/unknown.png)

In the first section (show/hide indicator settings) You can tell the script what you would like to see on your chart.  If you only want to work with `trailing`, you can turn off the `stop-loss` and `take-profit` triggers.

In the 'step settings' section, you can play with the values of the step length, discplacement, MA source, etc.  All of these settings will influence where the buy and sell signals will take place on your chart.  The source can be used on all sources.  Of course, you get better results with some than the others.  You can play with all the settings.  **Only turn on your chart with your bot when you are satisfied with the results!**  If you have found  your settings to be suitable, you can go on to the next steps of creating your settings.

![](https://cdn.discordapp.com/attachments/524503549686710282/543204376995430411/unknown.png)

In the second section, you set your `stop-loss` and `take-profit` percentages% and source default is good for these strategy you are free to play around with it to see if you can gain some more with your own created strategy

In the last section create your settings for your `short/long trailing stop` you can trail untill your sell signal or trail beyond that. If you want to catch the higher highs set the `trailing source` to high. start your trigger a percentage after the buy with once per bar close (confirmed buy) and set your max drawdown from the higher higher usually we advice to not set it to low if you do that please use also once per bar close to avoid that your coin is sold to early one little wick down the trailing line with once per bar in your alerts can cause a trigger on your alert


**For backtesting you need to configure the next steps in your chart.**

![](https://cdn.discordapp.com/attachments/524503549686710282/525996054903259136/unknown.png)

1. Go to `properties`.

2. Set the `ordersize` to 100 `% of equilty`

3. Set the `commission` to 0.075% if you use BNB for other exchanges you use 0.1%

You can change all colors of the `aggressive buy/sell` `trailing start/stop` `combi short/long` `buy/sell entry`
Sometimes you can't see the aggressive buy/sell immediately please change them to the different colors.

![](https://cdn.discordapp.com/attachments/524503549686710282/526037511223377931/unknown.png)

For support or help with setting up your scripts please join our support chat in [discord](https://discord.gg/pyQZ8WZ)


It is very important to know the difference between back-testing and real-time testing.  The results are very different, and even with a low back-testing profitability, you can still generate healthy profits. 

In all our scripts, you can choose to buy and sell on the `aggressive buy/sell` in combination with ATS Trexen on once per bar with the right settings or you choose for once per bar close in your alerts to avoid this. Once per bar will give you much better entry's and exits, and these options will always implement instants buys and sells.  When the buy/sell candle goes up and down many times, it can cause multiple buys and sells if you use a different bot than the ATS Trexen.  These are not repaints, and it's perfectly normal.  When you use this strategy for your entries and exits, you have to keep this in mind.  It will not happen on each trade, but it will happen, and we always recommend that you use a timeframe of at least 30 minutes for `aggressive buy/sell` for instant entry's and exits on once per bar on your alerts 

**Choose your trading style buy/sell combo long/short, buylong only, sellshort only, long trailing stop, short trailing stop** 

![](https://cdn.discordapp.com/attachments/524503549686710282/543202730139713546/unknown.png)

*  If you use our scripts for buylongs, and you want to calculate the `take-profit` and `stop-loss` on your long, choose 'long only'

*  If you use our scripts for sellshorts, and you want to calculate the `take-profit` and `stop-loss` in reverse on your short, choose 'short only'

*  If you choose combo long/short it will not calculate the `take-profit` and `stop-loss`, and you will not see them on the charts but it will calculate both short and long.

* If you're using trailing scripts, and you want the back-tester to calculate the trailing stops only, choose 'trailing 
  stop short or long or combo'.  You can also calculate the `take-profit` and `stop-loss` in this strategy, but it is not advised to use `take- profit` with trailing at once.  You can use the 3 step `stop-loss` to dollar-cost-average down your entry price. This is a good strategy for buying in, and then selling using `trailing stop short/long`.

![](https://media.discordapp.net/attachments/524154001562796033/524160114198839298/unknown.png)

**It is very important to read this section**


**Back-testing VS real-time testing:**

* Back-testing is a great option to see if your strategy and settings are profitable, but there are some loops. Back-testing doesn't always provide you with the most accurate information. 

* The back-tester always calculates from the `barclose buy` to the `barclose sell`, and if you choose long or short, it will also calculate the `take-profit` and `stop-loss`.  So when you use `aggressive buy/sell` `buy/sell entry`, the back-tester will not calculate it and the real time results are typically higher(0.5-4+%).Advised to only use aggressive once per bar with good settings on the ATS Trexen 

* The best way to test `aggressive buy/sell` and `entry buy/sell` is to walk through the chart.  You can always see if the trades are in profit, even with a 30-50% back-testing success rate, your strategy can be a big winner in real time testing!  Sometimes the buys and sells have a difference of 0.5-4+% per buy and sell.  That is a huge difference  and this makes your 30 - 50% profitability a profitable strategy.


**Backtesting vs real-time testing**

This is a good example of using `aggressive buy/sell` with your alert to once per bar.  The back-tester will show you a trade of loss of -1.38% calculated on the `barclose buy/sell`.

Real-time testing gave you profits.  Bought at 1395 sat, sold at 1572 sat, with the `trailing end` sell.  And if you used `aggressive sell`, you sold at 1518 sat.

That is a profit of 12.61% or 8.81%(respectively)! 

This is why back-testing is not always reliable.

For backtesting you need to configure the next steps in your chart.

![](https://cdn.discordapp.com/attachments/524503549686710282/525996054903259136/unknown.png)

1. Go to `properties`.

2. Set the `ordersize` to 100 `% of equilty`

3. Set the `commission` to 0.075% if you use BNB for other exchanges you use 0.1%
