**Binance graphical user interface**

![](https://cdn.discordapp.com/attachments/527800527975612416/558263898269024257/unknown.png)

We have 3 different sections inside of the Trexen advanced mode GUI 

1. Balance overview

2. Active/filled orders

3. Order and orderset menu
**Read down below all options**



**Ordering through the trexen advanced mode**
***

![](https://cdn.discordapp.com/attachments/527800527975612416/628685425204264981/unknown.png)

In the picture above you see the trexen advanced mode ordering menu. Trexen binance has 5 different order types: market, limit, stop market and POT (price order triggers)

The first 4 are mostly familiar for everyone, those are the orders which are supported by the binance exchange. WIth trexen you can combine multiple limits with stops etc. to play around with trexen you will notice that setting up a trade or configure your tradingview strategy by multiple orders which can be executed on one buy/sell alert from your tradingview strategy. 

Most of you all know binance reserves your balance if you set a stop and your not allowed to set 2 different orders with the same balance. That's why trexen has POT orders: Price order trigger orders is already saying what is does, it activates any order or full orderset by reaching a price without touching your trading balance. 

You want to trail or want a stop or a limit or market buy hidden from the binance orderbook you can do it all with POT's 

![](https://cdn.discordapp.com/attachments/527800527975612416/628685425204264981/unknown.png)

**Example:**

In the picture above you see a number of orders included 2 POT orders.
1. cancel all open order of that pair
2. limit buy 25% total of 20% of your wallet on the bid price when the order is triggered by alert or executed from gui
3. limit buy 33% total of 20% of your wallet if the price drops 0.5% from the current price
4. limit buy 50% total of 20% of your wallet if the price drops 1% from the current price
5. limit buy 100% total of 20% of your wallet if the price drops 1.5% from the current price
5. POT order: marketsell 100% if it reached 3% below the current price
6. POT order: activate buy_btc_tp if it reached 3% above the current price

The first 4 are simple we just average down maximal 20% of the total wallet with 25% each buy. If you have 1 btc you tell trexen to trade max. 0.2 btc on that trade in each order you tell trexen to devide the 20% in 5% of your total wallet per limit buy in this example it will be 0.05 btc for each time the percentage from current price is reached.

THe last 2 orders are like ghost orders which binance will never see so your balance is never locked down in a pre-setup take profit sell order or a stop loss order. 

The first POT order tells trexen when the price drops 3% below the current price when triggered the orderset or is executed from the gui to marketsell 100% instantly trexen is watching the market and the prices of all the coins and is very accurate when ever the price cross the price/percentage it will instantly execute your order in this case the marketsell

The second POT order tells trexen when the price rise 3% below the current price when triggeren the order or is executed from the gui it will activate the next orderset in this cast BUY_BTC_TP

![](https://cdn.discordapp.com/attachments/527800527975612416/628691386316619816/unknown.png)

Now that the price reached 3% above the current price it executed the next orderset.

1. cancel all open orders 
2. market sell 25% on ask price instantly
3. market sell 33% on 0.5% above the current price
4. market sell 50% on 1% above the current price 
5. market sell 100% on 1.5% above the current price

Now in case of the first orderset where we DCA some order didn't reached and we still have some open buy(DCA) orders it will cancel all those open orders. After it will marketsel(TP)on the ask(to reach this orderset price already moved up 3% from your entry) so you sell 25% with a 3% of profit. After it will sell another 25%(33% from whats left after 1st sell) if the price goes up another 0.5%(total 3.5% from entry) and sell another 25%(50% from whats left after the 2th sell) if the price goes up another 1%. After it will sell another 25%(100% from whats left after the 3th sell) 

Now you executed an full entry and exit strategy within trexen without reserving your balance on your binance account through pot orders. and you take profits between 3% and 4.5% from the first buy out of the first DCA orderset which you can find as example in your own trexen build. 

![](https://cdn.discordapp.com/attachments/527800527975612416/628694250422534213/unknown.png)

Now we changed up the side from above to below the price. When ever your first DCA order set reached 3% above the price it will execute again the BUY_BTC_TP only now we do not take profits on the way up but we trail all TP's all the way up. If you change the side and activate the trail you devided again your balance into 25% each sell but you are now trailing untill the price reached 0.5, 1, 1.5% below the price. 

Now you have seen some examples on POT's and what you can do with them and next to these 2 examples you can also do this with limit's buys/sells with trails on to buy or sell with limits instead of markets buys/sells

Trexen overview:

1. Balances overview you can track your balances through holdings in btc value or percentages 
 - Help enabled: Move over the options to see what they do with some explanation
 - Refresh all data: Refresh your balances and open orders manually
 - Hide zero balances
 - Total in order orders balances
 - Total account vallue

2. Active/filled order and cancel order menu 
 - Selected order: Only the selected order 
 - selected market: All orders for that market
 - Selected asset: Cancel every limit, market, market stop, cancel or POT orders
 - All orders: Cancel every open order 

3. Order and orderset menu
 - Select market: choose coin and base pair
 - Order type: Limit, Market, Stop Market, Cancel, POT(Price Order Trigger): Choose type or order
 - Max position and position size sliders: Choose how much % of your wallet you want to set for your trade
 - Side: Buy/sell Long/Short above/below
 - Absolute price/relative price: Choose the price you want to buy or a percentage above or below the current price when 
   the order gets executed
 - Order on price trigger(payload): Select orderstring or saved orderset for your pot orders which you want to trigger on 
   your choosen absolute or relative price above or below the current price
 - Trail: Check if you want your stop market or POT order to trail above or below the current price
 - Orderstring: This is what the bot will read if you want to use one single order you can copy/paste this in your 
   tradingview alert or create a combination of orderstrings and save it into a orderset
 - Orderset: Here you can see all your orderstrings if you combine them to one orderset
 - Load saved order set: Drop down menu of all your saved ordersets 
 - Liquidate assets: Panic sell all your holdings into BTC, ETH, BNB or USDT
 - Place order(s): - Current order: Only one orderstring
                   - Full orderset: Execute all your orders at once