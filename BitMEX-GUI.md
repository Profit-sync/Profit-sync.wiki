**Trexen for Bitmex graphical user interface**

![](https://cdn.discordapp.com/attachments/524503549686710282/630800787295174676/Capture3.JPG)

There are 5 different sections inside of the Trexen advanced mode GUI:

 1. Account Summary

 2. Positions

 3. Balance History

 4. Active Orders/Order history

 5. Order and order set menu

**Ordering through the Trexen advanced mode**

![](https://cdn.discordapp.com/attachments/524503549686710282/630831948524421120/Capture4.JPG)

This is where you set up your order-sets which will be executed via the API keys on Bitmex. 
 
**1. Market:**

Chose the Bitmex pair such as XBTUSD or ETHUSD.

**2. Leverage:**

Chose the amount to be leveraged by and click set. For Cross leverage set to "0".
This does not need to be done every time you create an order string. 

**3. Order types:**

![](https://cdn.discordapp.com/attachments/524503549686710282/630811188300873728/Capture5.JPG)

Trexen running with Bitmex has various order types: 

 * **Market:** Open a position at current market price with higher fees 
 * **Limit:** Open a position at desired price with lower fees, but may not fill at that price (Addition of Trail is recommended)  
 * **Stop Market:** Set a stop-loss to close a position quickly at market price with higher fees 
 * **BE Stop:** Break-even stop will close the position at the same price as entry, an off-set is recommended
 * **Limit Close:** Close position at a desired price with lower fees, but may not fill at that price (Addition of Trail is recommended)  
 * **Market Close:** Close position quickly at market price with higher fees 
 * **Cancel all orders:** Cancel all pending orders, ideal before executing a new order-set
 * **POT:** Price order triggers execute a full order specified in the "Order on price trigger (Payload)" set once a certain price has been reached

Some of these order types are unique to Trexen.

**4. Side:**

Click long or short depending on which side you would like the order string to be.  

**5. Max Position:**

This is a slider for the maximum position you want to use as a percentage of the wallet balance, so setting to 25% means Trexen could use up to 25% of the entire balance.

**6. Position Size:**

Position Size is the percent of the maximum position you would like to trade, so setting to 33.3% means Trexen will use 33.3% of the 25% max position. This approximately be 8.33% of the entire wallet balance per trade. 

**7. Absolute Price and Relative Price:**

**Absolute Price** can be used when you would like the trade to execute at a specific price. For this you can also use Simple mode as there are more features there.
 
**Relative Price** is generally what is used to create the order strings, setting to "0" means executing Limit orders at the Bid price. 

Ticking **Average Entry** will mean the relative price percentage will be off-set from the average entry price rather than the last entry price. This is useful if you enter multiple trades and would like to close at a certain percent above the average entry price. 

**Trail** can be applied to Stop, Limit, Limit Close, and POT order. When enabled on a Limit orders, Trexen will automatically amend the price of the Limit order every 3 seconds, if necessary.

**Wait For Close** can be used for orders if you would like the current position to be closed first before new open orders are executed. 

**Order on Price Trigger (Payload)** is where you input the title of the saved order-set you have already created to be executed when using the POT order type. This will execute the whole order-set when the price reaches the desired price such as 1% above the entry price. 

**8. Load Saved Order Set:**

Once you have set up 1 to 7 items; click "Add New Order". Continue to add new orders to the set and use the buttons to update the order-set, removed orders and move them up or down. 

After you are happy with the set of orders click save including a clear title which will be the input used in Tradingview. 

You can also use this interface to place the current order or execute a full order set.  

**Order-set Example:**

![](https://cdn.discordapp.com/attachments/524503549686710282/631123347043778574/Capture9.JPG)

In the image above there are 7 orders in the order-set which could be triggered via an alert or manually with one click on the GUI:
- Cancel all open orders for that pair
- Limit close 100% of any open short positions at the bit price, this is set to trail the price to ensure the position is closed
- Limit buy 33.3% of a maximum of 25% of your wallet (which equals approximate 8.3% of your wallet overall) at the bid price. Wait for close has been enabled which allows the short to close before the limit buy is executed 
- Limit buy 33.3% of a maximum of 25% of your wallet if the price drops 0.5% from the current price
- Limit buy 33.3% of a maximum of 25% of your wallet if the price drops 1% from the current price
- Stop-loss at market price the maximum position held at 3% below the entry price
- Payload order on trigger (POT) to be executed 1% above the entry price. In this case the full take profit order-set previously created is triggered (BTC_LONG_TP)

**Example of Payload order on trigger (POT)**

![](https://cdn.discordapp.com/attachments/524503549686710282/631133015074013188/Capture10.JPG)

Once 1% above the entry price has been reached the above order-set is executed:
- Cancel all open orders for that pair 
- Break even stop to close 100% of the position at 0% profit in-case the price retraces
- Limit close 25% of the position at the ask price
- Limit close 25% of the position at 1% above the ask price 
- Limit close 25% of the position at 2% above the ask price 

The number of combinations of order-sets and POT orders is endless to suit every trading style