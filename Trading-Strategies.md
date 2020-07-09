See “Groups" and "Previous Years' Projects" on https://web.stanford.edu/class/msande448/ for more papers.

* Look for market making, microstructure/order book-related things, and arbitrage
* Anomalies Strategy
  * ❓implementation of factors
* But honestly, the paper below is by far the most useful.

[Survey of HFT Strategies (Stanford Algo Trading Class Paper)](http://stanford.edu/class/msande448/2016/final/group5.pdf)

* ML&DS can actually help us in this!
* 5 strategies, the relevant ones are:
  * Order book pressure
    * signaling mechanism
    * execution based on signals
  * Intelligent market making
    * intense risk adversity 
    * Implementation
* Other strategies look less promising since our market has no history and is consisted mostly of bots
* Order book pressure
  * If bid volume > ask volume, price up, vice versa
  * ML worse than 简单粗暴公式
    $I_t = \frac{Q_B - Q_A}{Q_B + Q_A}$
  * Need to decide \# of snapshots (fixed to 3 in paper), vary $t$, also set different weights as bids and asks diverge from market price
* Intelligent market making

# Other notes

[High-Frequency Trading Terminology](https://www.investopedia.com/articles/active-trading/042414/youd-better-know-your-highfrequency-trading-terminology.asp)

- Co-Location
  - Locating computers owned by HFT firms and proprietary traders in the same premises where an exchange’s computer servers are housed. 
  - Result: faster excess to the stock prices
- Flash Trading
  - flash info about orders from market participants for a few fractions of a second
  - (faster excess as well)
- Latency
  - lower latency = faster speed
- Liquidity Rebates
  - refund received from buying limit orders
- Limit orders
  - Orders guarantee that are filled at or better than a specific price level
  - **Not** gauaranteed that they **will** be filled
  - downside: might miss opportunities in fast moving market conditions
  - upside: can be used in conjunction with stop orders to prevent large downside losses

* "Pinging", or putting orders in the bid-ask spread just to cancel them, are used to assess the "dark poportunitiesol" of orders IRL.
  * Dark pool probably doesn't exist in ETC.

