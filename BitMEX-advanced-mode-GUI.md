**Trexen for Bitmex**

![](https://cdn.discordapp.com/attachments/524503549686710282/631714280844034049/Capture3.jpg)

There are 5 different sections inside of the Trexen advanced mode GUI:

 1. Account Summary

 2. Positions

 3. Balance History

 4. Active Orders/Order history

 5. Order and order set menu

**Ordering through the Trexen advanced mode**

![](https://camo.githubusercontent.com/9ce4dc7ffc15f4aaa76a9f9b57d9f5d73b68c65f/68747470733a2f2f63646e2e646973636f72646170702e636f6d2f6174746163686d656e74732f3532343530333534393638363731303238322f3633303833313934383532343432313132302f43617074757265342e4a5047)

This is where you set up your order-sets which will be executed via the API keys on Bitmex. 
 
**1. Market:**

Chose the Bitmex pair such as XBTUSD or ETHUSD.

**2. Leverage:**

Type the amount to be leveraged by and click set. For Cross leverage set to "0".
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
