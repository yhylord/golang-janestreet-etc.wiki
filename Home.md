> Faster than Python and Java (hopefully)

Please add more links to this when you find anything useful! Each link should have an 1-minute summary.

# Topics to 🍐

- TCP
  - Side note: How does read string actually work?
  - Find JSON client/server
- Concurrency in Go
  - Can we parallelize calculations?
- Stream and visualize order book data
  - Visualize bid/ask spread
  - Auto adjust margin threshold?

# Blog Posts

> ❓ represents things I didn't understand

[Caroline Okun (2017 2nd place)](https://medium.com/@caroline.e.okun/a-technical-deep-dive-into-the-jane-street-etc-20a801974378)

* Most comprehensive overview of the competition.
* Programming
  * Set up Amazon EC2 Ubuntu
  * Git deployment workflow: Set up aliases for productivity!!
  * TCP can break easily
    1. Don't place orders every time after reading market, or "broken pipe"
    2. Rate limit requests to ~10ms, or "connection refused by peer"
  * Rate limit TCP requests, otherwise "broken pipe"
  * Global variables are dangerous!
    * How to share counter safely across functions?
* Finance
  * "Penny-pinching" (scalping): Fair value $1000, bid $999, ask $1001 (see also ouwang's post)
  * Liquidity premium:❓Something to do with illiquid ADR
  * Distinguish between orders and **executed** orders when estimating margins
  * Use liquid ADR's trade price to estimate illiquid ADR
  * Hedging❓"every time we made a [liquid ADR] trade we then converted back to the illiquid ADR"
    * How is this hedging?
  * Beware of the conversion fee! Seems like it's an one-off cost.
    * "Because of the conversion fee, we ... only convert ... when we had either bought or sold 10 units of the liquid ADR"
  * ETF = bonds + 3 kinds of stocks, arbitrage when ETF much +/- underlying securities
  * Volatility in ETF price movement requires higher margin

[Charlie You (2017 3rd/15th place)](https://charlieyou.me/js-etc-2017/)

* Competition structure
  * Two parts: 9h first round, 1h second round with point reset
  * (In 2017) 7 kinds of securities
    * 4 stocks with random and unknown fair values
    * 1 bond with known fair value
    * 1 ADR of a stock
    * 1 ETF
* Programming
  * **Allow parallel development**: Structured codebase to allow independent development and testing of strategies
    * `strategies/` along with `main.py`
  * **Git deployment**: push + pull was bad, nobody used Git later
    * *This contradicts with Okun's experience*
    * Perhaps shouldn't have Git on server, just overwrite
  * Name folders distinctly if everyone works under a different folder
* You's strategies
  * Stock and ADR pair trading: ❌ Not much profit
  * Mean reversion: ❌ price was stochastic and unpredictable with mean reversion
  * Fair value prediction:❓Used Exponential Moving Average to predict stock price, "finicky"
  * Attribute advantage to **early foot in the market** and randomness
* **The #1 team's strategies**: 100,000+ pts when #2 was 30,000
  * Stock and ADR pair trading: Weight liquid price higher, better results
  * 💹 **ETF arbitrage**: 5:1 hedged, adjusted frequency by varying margin
  * C++ >>>>>>>>> Python or Java
    * xSpeed is everything in high-frequency trading.
  * Limit # of active orders to 2. Kill orders based on outdated info.
  * Keep track of portfolio that leads to❓"optimizations based on the holding limits"

[Ou Wang (2017 6th)](http://ouwang.me/2018/11/26/A-Review-Jane-Street-Electronic-Trading-Challenge/)

* Competition structure
  * For the 1st hour, money is worth more points than later.
  * Double-bonus for money for another 2h in "late afternoon."
  * *Implies that total amount of money is not that important in other hours*
* Programming
  * Plain text / JSON TCP port
  * Make sure it is easy to switch code between competition and test environments