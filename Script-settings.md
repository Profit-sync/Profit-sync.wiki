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

When you start tweaking the best advice we can give, is to go true them one by one some will change the entry's/exit's some not. You can change some with 0.0000001+ and some can only changed with higher values 1+. Tweak them bit by bit untill you found a good profitability in the back tester but always read the [backtesting section](https://github.com/Altcointradingservices/Script-library/wiki/Backtesting-vs-realtime-testing) before you stick on backtest results! Personally it's better to look to the entry's and exits and test it in real-time.

**Strategy Settings (Basic):**

![](https://cdn.discordapp.com/attachments/524503549686710282/526035807077662745/unknown.png)

In the first section (show/hide indicator settings) You can tell the script what you would like to see on your chart.  If you only want to work with `trailing`, you can turn off the `stop-loss` and `take-profit` triggers.

In the 'step settings' section, you can play with the values of the step length, discplacement, MA source, etc.  All of these settings will influence where the buy and sell signals will take place on your chart.  The source can be used on all sources.  Of course, you get better results with some than the others.  You can play with all the settings.  **Only turn on your chart with your bot when you are satisfied with the results!**  If you have found  your settings to be suitable, you can go on to the next steps of creating your settings.

![](https://cdn.discordapp.com/attachments/524503549686710282/526036255025397782/unknown.png)

In the second section, you set your [3-step take profit and stop-loss](https://github.com/Altcointradingservices/Script-library/wiki/3-step-Take-Profit-and-Stop-Loss) or/and your [trailing system ](https://github.com/Altcointradingservices/Script-library/wiki/Trailing-stoploss)for explanation and settings please click on those sections


**For backtesting you need to configure the next steps in your chart.**

![](https://cdn.discordapp.com/attachments/524503549686710282/525996054903259136/unknown.png)

1. Go to `properties`.

2. Set the `ordersize` to 100 `% of equilty`

3. Set the `commission` to 0.075% if you use BNB for other exchanges you use 0.1%

You can change all colors of the `aggressive buy/sell` `trailing start/end` `bar close buy/sell` `buy/sell entry`
Sometimes you can't see the aggressive buy/sell immediately please change them to the different colors.

![](https://cdn.discordapp.com/attachments/524503549686710282/526037511223377931/unknown.png)

If you only use `aggressive buy/sell` with `trailing start/end` or 3-step `take-profit` and `stop-loss` untick/disable the `barclose buy/sell`

For support or help with setting up the scripts please join our [discord](https://discord.gg/pyQZ8WZ)