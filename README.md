# First Finance Win: Graham Value Screener

**Problem:** Which S&P 500 stocks pass Benjamin Graham's "defensive investor" rules (from *The Intelligent Investor*) today?

**What we did**
1. Pulled fundamentals for all 503 S&P 500 stocks with `yfinance`.
2. Removed 24 companies with negative or missing earnings, leaving 479.
3. Calculated each stock's Graham Number and margin of safety.
4. Applied Graham's filters, first strict, then loosened:
   - P/E < 15
   - Debt/Equity < 0.5
   - Current ratio > 1.5
   - ROE > 15%
   - Earnings growth > 0
   - Price below the Graham Number
5. Checked the top results by hand.

**What we got**
- **Strict rules:** only 2 stocks pass, First Solar (FSLR) and The Hartford (HIG).
- **Loosened rules:** 18 stocks pass, heavily weighted toward financials and energy.
- **The top pick was a trap.** EchoStar (ECHO) looked 52% undervalued, but its recent profits came from one-off gains after years of losses.
- **Lesson:** a screen is a starting point for research, not a buy list.

![Screen](screen.png)

*Data from Yahoo Finance, pulled [date]. Built with Python, pandas, yfinance, matplotlib.*
