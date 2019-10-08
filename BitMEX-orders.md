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