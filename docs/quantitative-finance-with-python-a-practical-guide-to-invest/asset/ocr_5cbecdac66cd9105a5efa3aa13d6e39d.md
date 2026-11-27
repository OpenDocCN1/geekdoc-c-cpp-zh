with higher implied volatilities. This is one defining characteristic of this type of skew. Also notice that the mean of the distribution is unchanged as this is set by an arbitrage argument in the forward and is thus independent on the volatility surface. Because of this constraint on the mean, the additional distributional mass on the left tail must be offset elsewhere in the distribution, and in fact we do see that phenomenon. In particular, we see less probability mass below, but closer to the mean.

Finally, we look at a volatility smile, which is defined by higher implied volatilities on both high and low strike options, and lower implied volatilities closer to at-the-money. The following chart compares the density of a flat volatility surface to that of a volatility surface defined by a smile:

![](bbox=[0.296, 0.305, 0.703, 0.532])

Here we can see that the smile shape of the implied volatilities lead to fatter tails on both sides of the distribution. As we saw last time, this extra mass in the tails is somewhat offset by lower mass closer to the mean of the distribution.

# ## 12.7 RISK PREMIA IN THE OPTIONS MARKET: COMPARISON OF RISK NEUTRAL VS. PHYSICAL MEASURES

Up until this point, we have discussed many applications for density extraction techniques from pricing options with arbitrary payoff structures to providing a deeper understanding of the underlying asset’s distribution. However, portfolio managers and buy-side institutions will be looking for more. In particular, they will want tools that will help them perform relative value analysis of different parts of the distribution.

As an example, earlier we saw that for equity indices risk neutral distributions tend to have fat left tails. This observation alone, albeit informative, does not lend itself naturally to an investment strategy. To create an investment strategy based on our observation we would need to know if that fat tail in the distribution is warranted or not. Conversely, if we were to say that risk neutral distributions had fatter left