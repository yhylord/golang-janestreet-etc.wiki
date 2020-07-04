> Faster than Python and Java (hopefully)

Please add more links to this when you find anything useful! Each link should have an 1-minute summary 

# Blog Posts

> ⁇ represents things I didn't understand

[Caroline Okun (2017 2nd place)](https://medium.com/@caroline.e.okun/a-technical-deep-dive-into-the-jane-street-etc-20a801974378)

* Most comprehensive overview of the competition.
* Programming:
  * Set up Amazon EC2 Ubuntu + Git deployment workflow
  * Rate limit TCP requests, otherwise "broken pipe"
  * Global variables are dangerous!
    * How to share counter safely across functions?
* Finance
  * "Penny-pinching" (scalping): Fair value $1000, bid $999, ask $1001 (see also ouwang's post)
  * Liquidity premium: ⁇ Something to do with illiquid ADR
  * Distinguish between orders and **executed** orders when estimating margins
  * Use liquid ADR's trade price to estimate illiquid ADR
  * Hedging ⁇ "every time we made a [liquid ADR] trade we then converted back to the illiquid ADR"
    * How is this hedging?
  * Beware of the conversion fee! Seems like it's an one-off cost.
    * "Because of the conversion fee, we ... only convert ... when we had either bought or sold 10 units of the liquid ADR"
  * ETF = bonds + 3 kinds of stocks, arbitrage
  * Volatility in ETF price movement requires higher margin