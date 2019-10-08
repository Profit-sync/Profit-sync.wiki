**Binance graphical user interface**

![](https://cdn.discordapp.com/attachments/527800527975612416/558263898269024257/unknown.png)

We have 3 different sections inside of the Trexen advanced mode GUI 

1. Balance overview

2. Active/filled orders

3. Order and order set menu



**Ordering through the Trexen advanced mode**
***

![](https://cdn.discordapp.com/attachments/527800527975612416/628685425204264981/unknown.png)

Trexen running with Binance has 5 different order types: market, limit, stop market and POT (price order triggers)

The first 4 are mostly familiar to everyone, those are the orders which are supported by the Binance exchange. 

Most of you all know Binance reserves your balance if you set a stop and you're not allowed to set 2 different orders with the same balance. They have recently introduced One Cancels Other (OCO) orders that allow one limit, one-stop, and one TP order, but that still does not allow flexibility to set up multiple TP targets. 

That's where Trexen's Price Order Trigger (POT) orders come in: it activates any order or full order set when reaching a price, without reserving your trading balance. 

![](https://cdn.discordapp.com/attachments/527800527975612416/628685425204264981/unknown.png)

**Example:**

In the picture above you see several orders included 2 POT orders. When the order set is triggered by an alert or executed manually from gui,

1. cancel all open orders of that pair
2. limit buy 25% of a maximum of 20% of your wallet (which equals 5% of your wallet overall) on the bid price 
3. limit buy 33% of a maximum  of 20% of your wallet if the price drops 0.5% from the current price
4. limit buy 50% of 20% of your wallet if the price drops 1% from the current price
5. limit buy 100% of 20% of your wallet if the price drops 1.5% from the current price
5. POT order: market sell 100% if it reached 3% below the current price
6. POT order: activate buy_btc_tp if it reached 3% above the current price

The first 4 are simple we just average down our buys using a maximum of 20% of the total wallet, using 25% of that 20% on each buy. 

If you have 1 btc Trexen will trade a max. 0.2 btc, 0.05 btc for each limit buy.

The last 2 orders are like ghost orders which will not show up on Binance, but Trexen must be running for these POT orders to work.

The first POT order tells Trexen when the price drops 3% below the current price, the order set is executed to market sell 100% instantly

The second POT order tells Trexen when the price rises 3% above the current price, it will execute the saved order set "BUY_BTC_TP"

![](https://cdn.discordapp.com/attachments/527800527975612416/628691386316619816/unknown.png)

Now that the price reached 3% above the current price it executed the next order set.

1. cancel all open orders 
2. market sell 25% on ask price instantly
3. market sell 33% on 0.5% above the current price
4. market sell 50% on 1% above the current price 
5. market sell 100% on 1.5% above the current price

Now in case of the first orders where we DCA some orders didn't reach and we still have some open buy(DCA) orders it will cancel all those open orders. After it will market sell(TP)on the ask(to reach this order set price already moved up 3% from your entry) so you sell 25% with a 3% of profits. After it will sell another 25%(33% from what's left after 1st sell) if the price goes up another 0.5%(total 3.5% from entry) and sell another 25%(50% from what's left after the 2nd sell) if the price goes up another 1%. After it will sell another 25%(100% from what's left after the 3rd sell) 

Now you executed a full entry and exit strategy within Trexen without reserving your balance on your Binance account through pot orders. and you take profits between 3% and 4.5% from the first buy out of the first DCA order set which you can find an example in your Trexen build. 

![](https://cdn.discordapp.com/attachments/527800527975612416/628694250422534213/unknown.png)

Now we changed the side from above to below the price. Whenever your first DCA order set reached 3% above the price it will execute again the BUY_BTC_TP only now we do not take profits on the way up but we trail all TP's all the way up. If you change the side and activate the trail you divided again your balance into 25% each sell but you are now trailing until the price reached 0.5, 1, 1.5% below the price. 

Now you have seen some examples on POT's and what you can do with them and next to these 2 examples you can also do this with limit's buys/sells with trails on to buy or sell with limits instead of markets buys/sells

**Trexen overview:**

**1. Balances overview you can track your balances through holdings in btc value or percentages **

 - Help enabled: Move over the options to see what they do with some explanation
 - Refresh all data: Refresh your balances and open orders manually
 - Hide zero balances
 - Total in order orders balances
 - Total account value

**2. Active/filled order and cancel order menu **

 - Selected order: Only the selected order 
 - selected market: All orders for that market
 - Selected asset: Cancel every limit, market, market stop, cancel or POT orders
 - All orders: Cancel every open order 

**3. Order and order-set menu**

 - Select market: choose coin and base pair
 - Order type: Limit, Market, Stop Market, Cancel, POT(Price Order Trigger): Choose type or order
 - Max position and position size sliders: Choose how much % of your wallet you want to set for your trade
 - Side: Buy/sell Long/Short above/below
 - Absolute price/relative price: Choose the price you want to buy or a percentage above or below the current price when 
   the order gets executed
 - Order on price trigger(payload): Select order-string or saved order-set for your pot orders which you want to trigger on your chosen absolute or relative price above or below the current price
 - Trail: Check if you want your stop market or POT order to trail above or below the current price
 - Order-string: This is what the bot will read if you want to use one single order you can copy/paste this in your 
   Tradingview alert or create a combination of order-strings and save it into a order-set
 - Order-set: Here you can see all your order-strings if you combine them to one order-set
 - Load saved order set: Drop down menu of all your saved order-sets 
 - Liquidate assets: Panic sell all your holdings into BTC, ETH, BNB or USDT
 - Place order(s): - Current order: Only one order-string
                   - Full order-set: Execute all your orders at once