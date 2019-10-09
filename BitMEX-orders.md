**Order setup location in the user interface**

![](https://cdn.discordapp.com/attachments/524503549686710282/631451101153198081/Capture12.JPG)

The Trexen download folder comes with the following preset order configurations. These can be customised to personal preference and re-saved with a new name. Each order-sets can be triggered via an alert or manually with one click in the GUI.   

**1. Long Open Order-set Example:**

![](https://media.discordapp.net/attachments/524503549686710282/631439844731518996/Capture13.JPG?width=887&height=676)

In the image above there are 7 orders in the BTC_LONG set:
- Cancel all open orders for that pair
- Market close 100% of any open short positions at the ask price
- Market buy 100% of a maximum of 15% of your wallet (which equals 15% of your overall wallet) at the ask price. Wait for close has been enabled which allows the short to close before the market buy is executed 
- Limit close 25% of of the long position at 1% above the asking price 
- Limit close 25% of of the long position at 2% above the asking price 
- Limit close 25% of of the long position at 3% above the asking price 
- Stop-loss at market price the maximum position held at 3% below the entry price

**2. Long Close Order-set Example:**

![](https://media.discordapp.net/attachments/524503549686710282/631439856484089866/Capture14.JPG?width=885&height=676)

In the image above there are 3 orders in the BTC_LONG_CLOSE set:
- Cancel all open orders for that pair
- Limit close 100% of any open long positions at the ask price, this is set to trail the price to ensure the position is closed
- Stop-loss at market price the maximum position held at 0.1% below the current price, this ensure the position is closed if the price falls

**3. Long Take-profit Order-set Example:**

![](https://media.discordapp.net/attachments/524503549686710282/631439881716891648/Capture16.JPG?width=906&height=676)

In the image above there are 5 orders in the BTC_LONG_TP set:
- Cancel all open orders for that pair 
- Break even stop to close 100% of the position at 0% profit in-case the price retraces
- Limit close 25% of the position at the ask price
- Limit close 25% of the position at 1% above the ask price 
- Limit close 25% of the position at 2% above the ask price 

This order-set is also used as a Payload order on trigger (POT) in the following example.  

**4. Long Open Dollar-Cost Averaging Order-set Example:**

![](https://media.discordapp.net/attachments/524503549686710282/631439868882583572/Capture15.JPG?width=905&height=676)

In the image above there are 7 orders in the BTC_LONG_DCA set:
- Cancel all open orders for that pair
- Market close 100% of any open short positions at the bid price
- Limit buy 33.3% of a maximum of 25% of your wallet (which equals approximate 8.3% of your wallet overall) at the bid price. Wait for close has been enabled which allows any open short to close before the limit buy is executed 
- Limit buy 33.3% of a maximum of 25% of your wallet if the price drops 0.5% from the current price
- Limit buy 33.3% of a maximum of 25% of your wallet if the price drops 1% from the current price
- Stop-loss at market price the maximum position held at 3% below the entry price
- Payload order on trigger (POT) to be executed 1% above the entry price. In this case the full take profit order-set previously created is triggered (BTC_LONG_TP)

**5. Short Open Order-set Example:**

![](https://media.discordapp.net/attachments/524503549686710282/631439894698524682/Capture17.JPG?width=905&height=676)

In the image above there are 7 orders in the BTC_SHORT set:
- Cancel all open orders for that pair
- Market close 100% of any open long positions at the ask price
- Market sell 100% of a maximum of 15% of your wallet (which equals 15% of your overall wallet) at the ask price. Wait for close has been enabled which allows any open long positions to close before the market sell is executed
- Limit close 25% of of the short position at 1% below the asking price 
- Limit close 25% of of the short position at 2% below the asking price 
- Limit close 25% of of the short position at 3% below the asking price 
- Stop-loss at market price the maximum position held at 3% above the entry price

**6. Short Close Order-set Example:**

![](https://media.discordapp.net/attachments/524503549686710282/631439905712504833/Capture18.JPG?width=904&height=676)

In the image above there are 3 orders in the BTC_SHORT_CLOSE set:
- Cancel all open orders for that pair
- Limit close 100% of any open short positions at the bid price, this is set to trail the price to ensure the position is closed
- Stop-loss at market price the maximum position held at 0.1% above the current price, this ensure the position is closed if the price rises

**7. Short Take-profit Order-set Example:**

![](https://media.discordapp.net/attachments/524503549686710282/631439926025519115/Capture20.JPG?width=906&height=676)

In the image above there are 5 orders in the BTC_SHORT_TP set:
- Cancel all open orders for that pair 
- Break even stop to close 100% of the position at 0% profit in-case the price retraces
- Limit close 25% of the position at the bid price
- Limit close 25% of the position at 1% below the ask price 
- Limit close 25% of the position at 2% below the ask price 

This order-set is also used as a Payload order on trigger (POT) in the following example.  

**8. Short Open Dollar-Cost Averaging Order-set Example:**

![](https://media.discordapp.net/attachments/524503549686710282/631439916596985896/Capture19.JPG?width=906&height=676)

In the image above there are 7 orders in the BTC_SHORT_DCA set:
- Cancel all open orders for that pair
- Market close 100% of any open long positions at the ask price
- Limit sell 33.3% of a maximum of 25% of your wallet (which equals approximate 8.3% of your wallet overall) at the bid price. Wait for close has been enabled which allows any open long to close before the limit sell is executed 
- Limit sell 33.3% of a maximum of 25% of your wallet if the price rises 0.5% from the current price
- Limit sell 33.3% of a maximum of 25% of your wallet if the price rises 1% from the current price
- Stop-loss at market price the maximum position held at 3% above the entry price
- Payload order on trigger (POT) to be executed 1% above the entry price. In this case the full take profit order-set previously created is triggered (BTC_SHORT_TP)


**Summary**

The number of combinations of order-sets and POT orders is endless to suit every trading style