**Trexen for Bitmex graphical user interface**

![](https://cdn.discordapp.com/attachments/524503549686710282/630800787295174676/Capture3.JPG)

There are 5 different sections inside of the Trexen advanced mode GUI:

 1. Account Summary

 2. Positions

 3. Balance History

 4. Active Orders/Order history

 5. Order and order set menu

**Ordering through the Trexen advanced mode**

![](https://cdn.discordapp.com/attachments/524503549686710282/630805338131529767/Capture4.JPG)

This is where you set up your order-sets.  

**Order types**

![](https://cdn.discordapp.com/attachments/524503549686710282/630811188300873728/Capture5.JPG)

Trexen running with Bitmex has 5 different order types: 

 * **Market:** Open a position at current market price with higher fees 
 * **Limit:** Open a position at desired price with lower fees, but may not fill at that price (Addition of Trail is recommended)  
 * **Stop Market:** Set a stop-loss to close a position quickly at market price with higher fees 
 * **BE Stop:** Break-even stop will close the position at the same price as entry, an off-set is recommended
 * **Limit Close:** Close position at a desired price with lower fees, but may not fill at that price (Addition of Trail is recommended)  
 * **Market Close:** Close position quickly at market price with higher fees 
 * **Cancel all orders:** Cancel all pending orders, ideal before executing a new order-set
 * **POT:** Price order triggers execute a full order specified in the "Order on price trigger (Payload)" set once a certain price has been reached

Some of these order types are unique to Trexen, as well as **Trail**, this can be applied to Stop, Limit, Limit Close, and POT order. When enabled on a Limit orders, Trexen will automatically amend the price of the Limit order every 3 seconds, if necessary.



![](https://cdn.discordapp.com/attachments/524503549686710282/630805338131529767/Capture4.JPG)


