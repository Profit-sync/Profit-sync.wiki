**Binance graphical user interface**

![](https://cdn.discordapp.com/attachments/524503549686710282/631486021535793163/Capture21.JPG)

There are 3 different sections inside of the Trexen advanced mode GUI:

1. Balance overview

2. Active/filled orders

3. Order and order set menu

**Trexen overview:**

**1. Balances overview you can track your balances through holdings in btc value or percentages**

 - Help enabled: Move over the options to see what they do with some explanation
 - Refresh all data: Refresh your balances and open orders manually
 - Hide zero balances
 - Total in order orders balances
 - Total account value

**2. Active/filled order and cancel order menu**

 - Selected order: Only the selected order 
 - selected market: All orders for that market
 - Selected asset: Cancel every limit, market, market stop, cancel or POT orders
 - All orders: Cancel every open order 

**Ordering through the Trexen advanced mode**
***

![](https://cdn.discordapp.com/attachments/524503549686710282/631486027789238303/Capture21.5.jpg)

This is where you set up your order-sets which will be executed via the API keys on Binance.

**1. Market:**

Chose the Binance pair such as BTCUSDT or ETHUSDT.

**2. Order types:**

Trexen running with Binance has 5 different order types: 

-**Market:** Open a position at current market price with higher fees 

-**Limit:** Open a position at desired price with lower fees, but may not fill at that price (Addition of Trail is recommended)

-**Stop Market:** Set a stop-loss to close a position quickly at market price with higher fees

-**Cancel all orders:** Cancel all pending orders, ideal before executing a new order-set

-**POT:** Price order triggers execute a full order specified in the "Order on price trigger (Payload)" set once a certain price has been reached

(The first 4 are mostly familiar to everyone, those are the orders which are supported by the Binance exchange.) 

Binance reserves your balance if you set a stop and you're not allowed to set two different orders with the same balance. They have recently introduced One Cancels Other (OCO) orders that allow one limit, one-stop, and one TP order, but that still does not allow flexibility to set up multiple TP targets. 

That's where Trexen's Price Order Trigger (POT) orders come in: it activates any order or full order set when reaching a price, without reserving your trading balance.

**3. Side:** 

Buy/sell Long/Short above/below

**4. Max Position:**

This is a slider for the maximum position you want to use as a percentage of the wallet balance, so setting to 25% means Trexen could use up to 25% of the entire balance.

**5. Position Size:**

Position Size is the percent of the maximum position you would like to trade, so setting to 33.3% means Trexen will use 33.3% of the 25% max position. This approximately be 8.33% of the entire wallet balance per trade.


**6. Absolute price/relative price:**

**Absolute Price** can be used when you would like the trade to execute at a specific price. For this you can also use Simple mode as there are more features there.

**Relative Price** is generally what is used to create the order strings, setting to "0" means executing Limit orders at the Bid price.

**Trail** can be applied to Stop, Limit, Limit Close, and POT order. When enabled on a Limit orders, Trexen will automatically amend the price of the Limit order every 3 seconds, if necessary.

**Order on Price Trigger (Payload)** is where you input the title of the saved order-set you have already created to be executed when using the POT order type. This will execute the whole order-set when the price reaches the desired price such as 1% above the entry price.

**Order-string** is what the bot will read if you want to use one single order you can copy/paste this in your Tradingview alert or create a combination of order-strings and save it into a order-set

**7. Load saved order set:** Drop down menu of all your saved order-sets 
**8. Liquidate assets:** Panic sell all your holdings into BTC, ETH, BNB or USDT

**Place order(s):** - Current order: Only one order-string
                    - Full order-set: Execute all your orders at once

