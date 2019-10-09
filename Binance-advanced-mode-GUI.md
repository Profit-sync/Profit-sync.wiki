**Binance graphical user interface**

![](https://cdn.discordapp.com/attachments/527800527975612416/558263898269024257/unknown.png)

We have 3 different sections inside of the Trexen advanced mode GUI:

1. Balance overview

2. Active/filled orders

3. Order and order set menu



**Ordering through the Trexen advanced mode**
***

![](https://cdn.discordapp.com/attachments/527800527975612416/628685425204264981/unknown.png)

This is where you set up your order-sets which will be executed via the API keys on Binance.

**1. Market:**

Chose the Binance pair such as BTCUSDT or ETHUSDT.

**2. Order types:**

Trexen running with Binance has 5 different order types: 

**- Market:** Open a position at current market price with higher fees 

**- Limit:** Open a position at desired price with lower fees, but may not fill at that price (Addition of Trail is recommended)

**- Stop Market:** Set a stop-loss to close a position quickly at market price with higher fees

**- Cancel all orders:** Cancel all pending orders, ideal before executing a new order-set

**- POT:** Price order triggers execute a full order specified in the "Order on price trigger (Payload)" set once a certain price has been reached

The first 4 are mostly familiar to everyone, those are the orders which are supported by the Binance exchange. 

Binance reserves your balance if you set a stop and you're not allowed to set 2 different orders with the same balance. They have recently introduced One Cancels Other (OCO) orders that allow one limit, one-stop, and one TP order, but that still does not allow flexibility to set up multiple TP targets. 

That's where Trexen's Price Order Trigger (POT) orders come in: it activates any order or full order set when reaching a price, without reserving your trading balance.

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