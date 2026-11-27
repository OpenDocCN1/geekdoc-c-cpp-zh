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

The motivation for this trade, like many others we have discussed, in based on risk premia. It is a common observation that correlations tend to increase toward 1 in times of stress. Market participants have observed that this places a premium in implied correlations relative to their realized counterparts. If true, this could make these type of dispersion strategies in the above table that sell correlation attractive. This argument particularly implies that dispersion trades based on put options are likely to warrant a premia. Another justification for this phenomenon is the liquidity differential between single-name, underlying constituents and indices, or that investors tend to use downside index options rather than single name options to hedge their portfolio.

Clearly, this is the most inherently complex of the trading strategies that we have introduced, and building a systematic approach to leveraging this phenomenon will likely we quite involved. One approach to take would be to leverage the Weighted Monte Carlo techniques discussed in chapter 12 as Marco Avellaneda suggested [126]. This is a convenient framework as it enables us to handle the highly dimensional problem of modeling the entire basket thus providing a potential relative value signal for the index volatility. This type of model would help us to not only build a strategy that harvests a correlation premium in the options market, but also one that does so in a dynamic manner.

# 20.4.3 Options Strategy in Practice: Covered Calls on NASDAQ

In this section we apply the covered calls back-test code in the supplementary coding repository, with all of its simplifying assumptions, to the NASDAQ ETF QQQ from 2010 to 2021. The following chart shows the cumulative profit and loss of this strategy that is long the underlying asset, QQQ, and short an at-the-money call option: