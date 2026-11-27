
The \(\alpha\) in this regression is also of direct interest to market participants as it computes the ex-post alpha, or excess return not due to the market of the strategy. This alpha is then a better estimate of the portion of the return that was due to skill rather than market exposure.

- Max (peak to trough) Drawdown: Max drawdown measures the maximum loss from the strategy's high watermark (its peak) to the ensuing trough.

\[
\text{MDD} = \min \frac{V_{i,t} - \max_{s \le t} V_{i,t}}{\max_{s \le t} V_{i,t}}
\] (20.8)

where \(\max_{s \le t} V_{i,t}\) is the maximum value of the strategy, or high watermark prior to time \(t\), and \(V_{i,t}\) is the current value of asset or strategy \(i\) at time \(t\).

- VaR/CVaR: VaR and CVaR, as introduced in chapter 17 and 19 are both tail risk measures that help inform our expectations for worst case outcomes for a given strategy. A VaR of 95% for a strategy, for example, tells us the worst case loss with 95% confidence. As such, it is a relevant metric for quant PMs and managers allocated to many strategies, and may even be part of the criteria for determining how much capital is allocated across strategies.

- Book Size/Leverage: For long-short strategies, it is standard to report some characteristics about how much leverage is being taken on over time. It is a common characteristic of many strategies, such as those with higher frequency, that they require the use of leverage in order to achieve attractive levels of absolute return. This leverage can be achieved by borrowing money from another financial institution.

Strategies that require large amounts of leverage may be more vulnerable and more dependent on strong relationships and terms with Prime Brokers. Otherwise, a quant PM may not be able to achieve the desired level of leverage, and the absolute risk/return profile of a strategy may become less compelling. For these strategies, leverage is an additional risk factor that should be monitored.

The leverage and book sizes, respectively, for a portfolio of linear assets can be calculated by summing the absolute value of the weights:

\[
L_t = \sum_i w_{i,t}
\] (20.9)

\[
B_t = \sum_i \text{abs}(w_{i,t})
\] (20.10)

where \(w_{i,t}\) is the weight in asset \(i\) at time \(t\) and the weight in the risk-free rate, or cash is not included in the calculation of leverage, \(L_t\). As we introduce options, especially short options positions, this calculation can be more complex. When the leverage ratio, \(L_t\) exceeds 1, that means we must borrow capital in order to finance our strategy. Conversely, when \(L_t < 1\) then we have excess capital on hand that we can lend while still running our strategy. This leverage ratio is usually tuned such that the strategy is running at a tolerable level of volatility. Relatedly, for long/short strategies, we may want to apply some limits to the total position sizes we are allowed to take, in absolute terms. If our long and short positions offset each other, then theoretically we could place infinite weight in the long and short legs without requiring excess capital. Book size type metrics are used to place a limit on this. In practice, the leverage ratio and book size for a strategy can vary greatly by the type of strategy, and frequency that it rebalances. For long-short strategies operating in the mid to high frequency space, it is not uncommon to see book sizes of around 10-15x the original capital.

- Turnover: Another useful measure of a strategy is how often the underlying securities are traded, or turned over. This is a helpful measure as it can help gauge how realistic a strategy is and how punitive the transactions costs are likely to be. Roughly speaking turnover can be written as the difference in weights period over period. An average of this quantity is then expressed on an annualized basis.

- Downside risk metrics: While Sharpe ratio is the most commonly used summary statistic for a quant portfolio, others have been introduced that focus on downside risk instead of volatility:

Sortino Ratio: Replaces volatility in the standard sharpe ratio calculation with a standard deviation calculated only using downside movements. The justification is that as investors we are not concerned with volatility if it leads to profits, and instead should focus on the standard deviation of losses in our metric, as in the equation below:

\[
SR = \frac{\mathbb{E}[R] - r}{\sigma_{downside}}
\] (20.11)

where \(\sigma_{downside}\) is defined as the standard deviation conditional on the return being negative.

Calmar Ratio: Replaces volatility in the sharpe ratio calculation with the maximum, peak to trough drawdown as explained above.

\[
CR = \frac{\mathbb{E}[R] - r}{MDD}
\] (20.12)

where MDD is the max drawdown in the period as defined in (20.8).

In aggregate, these metrics help compare performance across strategies. It is common practice for a back-testing engine to output a set of statistics, including those detailed above, for each strategy that is run through a back-test. This saves work for the quant PM as they work through their research process and try different iterations of their signals.

Importantly, none of these metrics in isolation is sufficient to determine the validity of a strategy. Quite the contrary, the entire set of metrics provide a different perspective into the risk, return or downside tail characteristics of a model.

## 20.2.6 Back-Tested Sharpe Ratios

Although no metric is a perfect judge of a strategy’s performance, even on a backward looking basis, the gold standard for measuring the success of a quant strategy is its Sharpe ratio². Sharpe ratio is, however, not without flaws. For example, it does not include the higher moments of the return distribution, such as skewness and kurtosis. This may lead to a strategy with a high, seemingly attractive sharpe ratio, but a large amount of negative skewness or kurtosis that make the strategy far less appealing in practice. Of course, in reality we want to know about the entire return distribution for our strategy, meaning any attempt to simplify it to a single number will help with interpretability but will by definition oversimplify the problem. Nonetheless, Sharpe Ratio does provide a consistent way to compare strategies while accounting for differences in volatility and expected returns. Said differently, it helps us compare the risk-adjusted return.

Another potential drawback of a sharpe ratio is that it doesn’t factor in latent risk factors, such as leverage, that may lead to higher than expected vol. and large drawdowns in certain market conditions. Along these lines, an alternative metric, known as calmar ratio, is to use the strategy’s maximum drawdown instead of volatility in the denominator of the calculation. This will help to incorporate the strategy’s tail behavior. While it is attractive to incorporate tail behavior into the ratio, one challenge with Calmar ratios is that drawdown calculations are very sensitive to the period of observation. For example, post financial crisis a strategy may have a misleading low drawdown, which might be substantially different if the crisis is included. At heart this isn’t surprising as estimation of tail behavior, while appealing conceptually, is also inherently noisy.

In practice, for quant strategies, legitimate sharpe ratios above 2 are considered excellent and these types of strategies are highly sought after. Alas, they are also hard to find. In some settings, sharpe ratios of 2 are a required starting point, such as many proprietary trading shops. In other contexts, these types of Sharpe ratios are viewed as impossible, with some larger players skeptical of Sharpe ratios in excess of a half. The truth in reality may depend largely on the size of the institution, frequency of the strategy and market that they are operating in. Ultimately, however, this is up to the reader to discern should they pursue a career in quant trading.

One of the uses of back-tested sharpe ratios is that they provide some anchor for expected future performance. For example, if we assume that the returns of our underlying strategy are known with certainty and normally distributed, then our strategy's Sharpe Ratio has some intuitive rules of thumb. If we have a Sharpe Ratio of X, it will take an X standard deviation move of the strategy to break even. Said differently, if we have a Sharpe Ratio of X, then the probability that the strategy will lose money on a given period is the CDF evaluated at -X. So if our Sharpe Ratio is 1, then it takes at least one standard deviation move of the strategy to lose money. The probability of losing money can then be found by evaluating the CDF of a normal distribution at -1, and is 16%. Clearly, this sounds like an attractive proposition, assuming the size of the wins and losses are comparable.
