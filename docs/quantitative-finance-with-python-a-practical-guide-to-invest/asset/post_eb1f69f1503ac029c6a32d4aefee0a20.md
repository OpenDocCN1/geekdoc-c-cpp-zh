
Conversely, in cases where the volatility surface appears too steep with respect to expiry, for a given strike, the following structure might be employed:

| Long/Short | Description |
|---|---|
| Long | Call (or put) with strike $K$ and expiry $\tau_1$ |
| Short | Call (or put) with strike $K$ and expiry $\tau_2$ |

where again it is assumed $\tau_1 < \tau_2$.

This is a strategy that could be harvested cross-sectionally, where we construct trades in the form of the top table above when the volatility surface is flat or inverted and construct trades in the form of the lower table above when the slope is the steepest. Our metric from this could range from something simple, like the volatility differential between the two expiries, or something more complex that tries to make a proper relative value comparison.

- Dispersion Strategies: The strategies that we have discussed so far have focused on a single volatility surface. However, it is natural to want to broaden this across multiple surfaces, as we did, for example, in pairs trading in the case of models for the underlying asset. It turns out that a particularly interesting implementation of this approach is to buy (or sell) an index option and then sell (or buy) options on the underlying index components. These types of trades are known as dispersion strategies as the lack of correlation, or dispersion in the underlying constituent returns determines the profitability of the strategy. To see this, consider the risk-neutral payoff equation for each leg, namely an index option and an appropriately weighted basket of options on the underlying constituents:

```
$c_{\text{index}} = \mathbb{E} \left[ \left( \sum_i w_i S_i - K \right)^+ \right]$ (20.28)

$c_{\text{basket}} = \sum_i w_i \mathbb{E} \left[ (S_i - K)^+ \right]$ (20.29)
```

If the non-linear max function were not present in the payoff, then we could employ Fubini's theorem to switch the sum and expectation and the pricing equations would be equal. The presence of the non-linear max function, however, makes things more interesting, and makes the difference between these two structures dependent on correlation. Intuitively we can see this by considering the case where at expiry half of the index goes up by 50% and half of the index goes down by 50%, in such a way that the index is unchanged. Because the index is unchanged, the payoff of the index option is zero. The payoff of the basket, however, will not be zero, as half of the constituents increased substantially and will thus be in-the-money. Therefore, we can see that if we sell the index option, and buy the constituents, we are long dispersion, and short correlation.

This means that the following structure can be used to instrument a long dispersion trade:

| Long/Short | Description |
|---|---|
| Long | Basket of Constituent Call (or Put) Options |
| Short | Index Call (or Put) Option |

Conversely, if we want to be short dispersion we would reverse the short and long positions as follows:

| Long/Short | Description |
|---|---|
| Long | Index Call (or Put) Option |
| Short | Basket of Constituent Call (or Put) Options |

Dispersion strategies, like many other systematic options strategies, are generally overlaid with a delta-hedging component. Therefore, a delta-hedging scheme, as well as an options re-balancing strategy must be built into these types of models.

The motivation for this trade, like many others we have discussed, is based on risk premia. It is a common observation that correlations tend to increase toward 1 in times of stress. Market participants have observed that this places a premium in implied correlations relative to their realized counterparts. If true, this could make these type of dispersion strategies in the above table that sell correlation attractive. This argument particularly implies that dispersion trades based on put options are likely to warrant a premia. Another justification for this phenomenon is the liquidity differential between single-name, underlying constituents and indices, or that investors tend to use downside index options rather than single name options to hedge their portfolio.

Clearly, this is the most inherently complex of the trading strategies that we have introduced, and building a systematic approach to leveraging this phenomenon will likely be quite involved. One approach to take would be to leverage the Weighted Monte Carlo techniques discussed in chapter 12 as Marco Avellaneda suggested [126]. This is a convenient framework as it enables us to handle the highly dimensional problem of modeling the entire basket thus providing a potential relative value signal for the index volatility. This type of model would help us to not only build a strategy that harvests a correlation premium in the options market, but also one that does so in a dynamic manner.

## 20.4.3 Options Strategy in Practice: Covered Calls on NASDAQ

In this section we apply the covered calls back-test code in the supplementary coding repository, with all of its simplifying assumptions, to the NASDAQ ETF QQQ from 2010 to 2021. The following chart shows the cumulative profit and loss of this strategy that is long the underlying asset, QQQ, and short an at-the-money call option:

![](img/4b80eed2aec45e14a32c7bb728dac10f_623_0.png)

Here, we can see a clear pattern of gains and a significant upward trend in our profit and loss profile over time, albeit with some notable drawdowns that seem to correspond to periods of market stress. It turns out, this is in fact the case, and this strategy is characterized by a large number of relatively small profits and a small number of disproportionately large losses. In the following chart, we examine the histogram of payoffs to our individual covered call positions:

![](img/4b80eed2aec45e14a32c7bb728dac10f_623_1.png)

Here we can see this same pattern at work. That is, we see a few large losses and a consequently negatively skewed profit and loss distribution, with a large mass of slightly positive outcomes.

Again it should be emphasized that the profit and loss here only considers the at-expiry outcomes. This is an oversimplification, as drawdowns in each monthly period could have significant mark-to-market calls that aren't represented in this chart. Nonetheless, this chart does display the typical characteristics that we observe in a put writing or covered call strategy. Specifically, we observe a strong trending line up, with mostly positive returns, and a few large, asymmetric drawdowns. The process of translating this phenomenon into a tradable strategy is then largely about building a strategy that is robust enough to survive these inevitable drawdowns. That is, however, beyond the scope of the text, and is instead left as an exercise for the reader.

## 20.5 COMBINING QUANT STRATEGIES

Once we have completed the signal generation & strategy design portion of our alpha research, the final step is choosing how to allocate between the one or more strategies that we've created, as well as setting the overall size and leverage characteristics. Of course, this is ultimately a portfolio construction and optimization exercise, and as such, the techniques developed in chapter 17 are of direct relevance, as are the caveats related to estimation error, non-stationarity, etc.

Clearly, the optimal allocation between the strategies will depend on:

- Strategy Expected Returns
- Strategy Volatilities
- Correlation between the strategies

Each of which is estimated in the context of a back-test that is generally based on a relatively short sample period and therefore has potentially substantial estimation error.

Finding the proper allocation of our sub-strategies is a critical part of building a successful portfolio. We could have a set of good signals but if they aren't properly allocated to we may still see large and unnecessary drawdowns driven by a single strategy. That is, just as with the portfolios we built in chapter 17, we need to make sure that our quant strategies benefit from as robust diversification as possible.

To gain some intuition, let's start with the case of two strategies and see how our portfolio varies as we change the sub-strategy weights. In the case of two assets, with returns \(\mu_1\) and \(\mu_2\), volatilities \(\sigma_1\) and \(\sigma_2\) and correlation \(\rho\), the properties of the portfolio become:

```
\(\mu_p = w\mu_1 + (1-w)\mu_2\) (20.30)

\(\sigma_p = \sqrt{w^2\sigma_1^2 + (1-w)^2\sigma_2^2 + 2w(1-w)\sigma_1\sigma_2\rho}\) (20.31)

\(SR_p = \frac{\mu_p}{\sigma_p}\) (20.32)
```

Using these equations, let's first consider two uncorrelated strategies with identical risk and return characteristics:
