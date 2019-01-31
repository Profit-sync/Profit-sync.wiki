There are multiple ways to create orderstrings: combined orderstrings in one saved orderset/shortcut per tradingview alert or just one market/limit buy per saved orderset. The ATS Trexen Bot is a very smart bot that can handle multiple orders on one tradingview alert in this section you can read how to create a multiple and single orderset.

**Please read this section it's very important to prevent losses**

![](https://cdn.discordapp.com/attachments/527800527975612416/534341676173492235/unknown.png)

Create a single order:

1. Choose market to select your ticker(pair) 
   Choose type to select your ordertype (market/limit/stop-market/cancel)

2. If you choose for a `limit buy/sell` order or `stop-limit` market order you enter the % below or above the current 
   price.
   Example: You like to create your `stop-loss` or `limit buy/sell` order 5% below current price enter 5% there.

3. Max. position % of balance: This is the max % you allow the bot to trade with
   Example: You have 1 btc and you only want to trade .1 btc of your balance with the bot set this to 10%

   Position order size % of the max position: This is the % of your selected max. position % of balance you trade with per 
   trade/pair.
   Example: You have set your max posistion of balance to 10% that is .1 btc. You like to trade 0.002 so you set this to 
   5% and your bot will trade 0.002 per trade please note that if your balance grow it will be more.

4. You created a single orderstring copy and past this into your tradingview alert or you save it as an orderset/shortcut
   example: BUY_BTCUSDT 

5. The ATS Trexen bot has the feature to create multiple ordersets. Now you can do a market and limit buy/sell combined 
   and place your market-stop right after you bought.
 
![](https://cdn.discordapp.com/attachments/527800527975612416/534342729627336716/unknown.png)

   After you created your first orderstring press `add new order` Now you see your order string in the orderset menu 
   rename the orderset and press `save`
  

**Example of a multiple BUY ordersting with a multiple orderset**

![](https://cdn.discordapp.com/attachments/527800527975612416/534345259073798167/unknown.png)

* Order 1: `Market buy` with 1% of your balance

* Order 2: `Limit buy` with 1% of your balance below 1% of the current price

* order 3: `Limit buy` with 1% of your balance below 2.5 % of the current price

* Order 4: `Limit buy` with 1% of your balance below 3.5% of the current price

* Order 5: `Stop-loss` order with 100 % of your balance below 7% of the current price/alert

Save it under your orderset/shortcut and copy and paste that orderset/shortcut into you tradingview alert when your alert triggers it will execute all these orders.

Example: When your tradingview buy alert/shortcut is triggered it will market buy 1% of your balance and it will create 3 limit buys some will get filled and some will not it will create a stop loss 7% of all your filled orders below the price when the alert get triggered. 

**Important** Please note that you always choose 100% for your sell or stop-market to prevent holding a bag you didn't want. 

**Example of a multiple SELL ordersting with a multiple orderset**

![](https://cdn.discordapp.com/attachments/527800527975612416/534346479368929311/unknown.png)

* Order 1: Cancel your previous `stop-loss` and not filled limit orders

* Order 2: `Market sell` with 34% of your balance 

* Order 3: `limit sell` with 33% of your balance 1% above the current price
 
* Order 4: `limit sell` with 33% of your balance 2% above the current price

* Order 5: `stop-loss` sell with 100% of your balance 2.5 below the current price/alert if your limit order didn't fill

Save it under a multiple orderset and copy and paste that orderset into you tradingview alert when your alert triggers it will execute all these order at once.

**Example:** When your tradingview sell alert trigger it will cancel your `stop loss` and unfilled `limit buy` orders
it will instantly market sell 34% of your position and it will place 2 limit sells 1% and 2% above the current price if it doesn't get filled and the price drops 2.5 procent from current price at your tradingview alert triggered it will `stop-loss` sell in profit.

**Binance trailing stops:**

![](https://cdn.discordapp.com/attachments/527800527975612416/540669148284321792/unknown.png)

If you create your ordersets for binance this option is a must to add to your trading strategy. If you create a limit/market buy please a trailing stop behind it. It will cancel your stop loss and place it higher as the coin moves up you can set the % 1-3% is the best to do. 

**Example:** You have bought your coin at 100 satoshi and it moves up to 110 that is a 10% gain if you have set your trailing stops to 1 % it would cancel and place your new stops every 1 satoshi

![](https://cdn.discordapp.com/attachments/527800527975612416/540671927724015627/unknown.png)

We do advise if you trade on Binance with tradingview scripts/alerts to use just a simple market `buy/sell`  but with the combined ordersets you can create really nice strategies and you have many more options than just `market buy/sell` or `limit buy/sell` If you are not sure about your setting simple add a stop-loss or trailing stop-loss to your created order set to prevent losses. Never forget if you do this to always cancel your orders in your orderset before you execute a market/limit sell.

For bitmex we advice to create a save way to trade with stops, take profits and not to use market to often they cost a lot of fee. Lmit's would be the best to use with leverage trading and it's the cheapest way to save on fees.

**You can always test your orders by creating a limit buy/sell or stop-market buy/sell below or above the price from your GUI.**


For questions and support please join our [discord](https://discord.gg/MTtymTN) server or our [telegram](https://t.me/ATSbotscriptsupport) support group

