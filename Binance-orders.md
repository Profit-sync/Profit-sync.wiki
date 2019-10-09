**Order setup location in the user interface**

![](https://cdn.discordapp.com/attachments/524503549686710282/631493354059989012/Capture26.jpg)

The Trexen download folder comes with the following preset order configurations. These can be customised to personal preference and re-saved with a new name. Each order-sets can be triggered via an alert or manually with one click in the GUI.

**1. Buy Order-set Example:**

![](https://media.discordapp.net/attachments/524503549686710282/631486038715531264/Capture22.JPG)

In the image above there are 6 orders in the BUY_BNB set:
- Cancel all open orders for that pair
- Market buy 11% of a maximum of 15% of your wallet at the ask price(which equals 1.65% of your overall wallet) 
- Limit buy 22% of a maximum of 15% of your wallet at 1% above the asking price (which equals 3.3% of your overall wallet)
- Limit buy 66% of a maximum of 15% of your wallet at 1% above the asking price (which equals 9.9% of your overall wallet)
- Stop-loss at market price 100% of of the position at 5% below the asking price 
- Payload order on trigger (POT) to be executed 3% above the entry price. In this case the sell order set is triggered (SELL_BNB)

**2. Sell Order-set Example:**

![](https://media.discordapp.net/attachments/524503549686710282/631486055417118731/Capture24.JPG)

In the image above there are 4 orders in the SELL_BNB set:
- Cancel all open orders for that pair
- Market sell 50% of any open long positions at the ask price
- Stop-loss at market price 50% of the position held at 3% below the current price, trail is enabled so this will rise with the price 
- Stop-loss at market price 50% of the position held at 6% below the current price, trail is enabled so this will rise with the price 

**3. Buy Order-set Example 2:**

![](https://media.discordapp.net/attachments/524503549686710282/631486043652096011/Capture23.JPG)

In the image above there are 6 orders in the BUY_BNB_2 set:
- Cancel all open orders for that pair
- Market buy 11% of a maximum of 15% of your wallet at the ask price(which equals 1.65% of your overall wallet) 
- Payload order on trigger (POT) to be executed 1% below the entry price. In this case........
- Payload order on trigger (POT) to be executed 3% below the entry price. In this case........ 
- Payload order on trigger (POT) to be executed 5% below the entry price. In this case........ 
- Payload order on trigger (POT) to be executed 3% above the entry price. In this case the full SELL_BNB_2 is triggered


**4. Sell Order-set Example:**

![](https://media.discordapp.net/attachments/524503549686710282/631486064871342080/Capture25.JPG)

In the image above there are 4 orders in the SELL_BNB set:
- Cancel all open orders for that pair
- Market sell 50% of any open long positions at the ask price
- Payload order on trigger (POT) to be executed 3% below the entry price. In this case........ 
- Payload order on trigger (POT) to be executed 6% below the entry price. In this case........ 







**Further Binance order-set advanced information:** 

_(Please replace image if this is important, the below needs to be updated for clarity)_

In the image above you see several orders included 2 POT orders. When the order set is triggered by an alert or executed manually from GUI,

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