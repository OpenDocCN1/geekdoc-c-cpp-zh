hand that we can lend while still running our strategy. This leverage ratio is usually tuned such that the strategy is running at a tolerable level of volatility. Relatedly, for long/short strategies, we may want to apply some limits to the total position sizes we are allowed to take, in absolute terms. If our long and short positions offset each other, then theoretically we could place infinite weight in the long and short legs without requiring excess capital. Book size type metrics are used to place a limit on this. In practice, the leverage ratio and book size for a strategy can vary greatly by the type of strategy, and frequency that it rebalances. For long-short strategies operating in the mid to high frequency space, it is not uncommon to see book sizes of around 10-15x the original capital.

+   Turnover: Another useful measure of a strategy is how often the underlying securities are traded, or turned over. This is a helpful measure as it can help gauge how realistic a strategy is and how punitive the transactions costs are likely to be. Roughly speaking turnover can be written as the difference in weights period over period. An average of this quantity is then expressed on an annualized basis.

+   Downside risk metrics: While Sharpe ratio is the most commonly used summary statistic for a quant portfolio, others have been introduced that focus on downside risk instead of volatility:

Sortino Ratio: Replaces volatility in the standard sharpe ratio calculation with a standard deviation calculated only using downside movements. The justification is that as investors we are not concerned with volatility if it leads to profits, and instead should focus on the standard deviation of losses in our metric, as in the equation below:

$$SR = \frac{\mathbb{E}[R] - r}{\sigma_{downside}}$$ (20.11)

where \(\sigma_{downside}\) is defined as the standard deviation conditional on the return being negative.

Calmar Ratio: Replaces volatility in the sharpe ratio calculation with the maximum, peak to trough drawdown as explained above.

$$CR = \frac{\mathbb{E}[R] - r}{MDD}$$ (20.12)

where MDD is the max drawdown in the period as defined in (20.8).

In aggregate, these metrics help compare performance across strategies. It is common practice for a back-testing engine to output a set of statistics, including those detailed above, for each strategy that is run through a back-test. This saves work for the quant PM as they work through their research process and try different iterations of their signals.

Importantly, none of these metrics in isolation is sufficient to determine the validity of a strategy. Quite the contrary, the entire set of metrics provide a different perspective into the risk, return or downside tail characteristics of a model.