
whether this is truly a persistent feature of the market, and how one might try to take advantage of it, are subtle questions that are left as exercises for the reader.

## 16.3 VOLATILITY SURFACES IN EQUITY & COMMODITY MARKETS

### 16.3.1 Persistent Characteristics of Equity & Commodity Volatility Surfaces

Throughout this text, a great deal of emphasis has been placed on the properties of the volatility surface. In chapters 8 through 12 we went to great lengths to build models that enable us to fit to the types of volatility surfaces that we observe in real markets. Additionally, we placed a great deal of emphasis on the intuition behind volatility surfaces. In particular, we highlighted how a change in the volatility surface might impact the corresponding risk-neutral distribution. When introducing a set of models meant to explain volatility surface behavior, our goal was to be able to match a wide array of market conditions and types of volatility smiles and smirks.

Ultimately, the actual features of these volatility surfaces are determined by supply and demand dynamics, and investors preferences for payoffs in different states. Investors may rationally prefer payoffs when their other assets, and maybe even their career prospects, are likely to be threatened. As a result, certain patterns do emerge in some volatility surfaces. These more persistent features are noteworthy in that they inform the types of behavior we most need to be able to handle in our stochastic models. From an investment perspective, the persistent nature of these features also gives investors something to try to harvest, or take advantage of deviations from.

In equity markets, the most widely documented feature is so-called put skew. Put skew, or the tendency of low strike options to have higher implied volatilities than higher strike options, is something that we observe consistently across time and across the cross section of equities. A common volatility smile in equities, with respect to strike, for example, might look like:

![](img/4b80eed2aec45e14a32c7bb728dac10f_478_0.png)

This put skew has a very natural risk premium interpretation. One way to think about this is that investors value payoffs in different states of the world differently, and they place the highest value on payoffs in equity drawdowns. Said differently, these options provide a natural hedging value, leading investors to be willing to pay a premium to access their payoff profile. Interestingly, although this put skew is persistent across time, there are certain times when this feature is more or less pronounced. In fact, in times of market stress we observe that the level of implied volatility rises, but the skew flattens.

Another feature in equity volatility surfaces is that the term structure, or slope of the volatility surface as expiry increases, for a given strike, tends to be upward sloping. We saw an example of this earlier in the chapter based on VIX, and the concept behind the slope of a volatility surface is analogous. In particular, during calm, normal periods, we find implied volatilities increase as we increase the option expiry. Conversely, when markets are stressed, this behavior reverses. That is, the level of volatility is quite high, but the expectation is (generally) that this will subside after some period of time, leading to lower implied volatilities at longer expiries. In a normal market environment, the following plot shows how an equity volatility term structure might look:

![](img/4b80eed2aec45e14a32c7bb728dac10f_479_0.png)

In commodity markets, these features are much less uniform than in equity markets. This is because individual commodities have different underlying properties. Some commodities, such as oil, are inherently pro-cyclical with a significant risk-on/risk-off component. These types of commodities tend to have volatility skew that aligns with their expected movement in a broad based risk-off event, mimicking what we see in equity markets. Other commodities, such as corn and wheat, might be viewed as more idiosyncratic, leading to a flatter volatility surfaces or those that are driven by more specific perceived tail risks.

## 16.4 EXOTIC OPTIONS IN EQUITY & COMMODITY MARKETS

### 16.4.1 Lookback Options

Earlier in the text, in chapter 10, we introduced lookback options and provided an illustration of how market skew impacts their pricing. It turns out that lookback options are frequently used in practice, especially in the equity derivatives markets. Lookback options give the buyer the right to choose the optimal exercise point with the benefit of hindsight. That is, the exercise point is chosen at expiry. This means that we get to exercise at the maximum for a lookback call and at the minimum for a lookback put.

There are two types of lookbacks, Fixed Strike and Floating Strike. Fixed Strike lookbacks set the strike at trade initiation and determine the payoff of the option based on the optimal point. Mathematically, the price of a fixed strike lookback can be written as:

```
c_0 = \tilde{\mathbb{E}} \left[ e^{-rT} (M_T - K)^+ \right] \quad (16.3)
p_0 = \tilde{\mathbb{E}} \left[ e^{-rT} (K - N_T)^+ \right] \quad (16.4)
```

Where M_T is the maximum attained over the period and N_T is the minimum value over the period, and c_0 and p_0 are lookback call and put options, respectively. The presence of the maximum and minimum values in (16.3) is a reflection of the fact that the holder of the option will choose to exercise at the point that is most advantageous to them, which is the point at which the asset, and subsequently the option payoff are the highest.

Floating Strike lookbacks, on the other hand, set the strike based on a percentage of the optimal point in the asset and calculate the payoff from the terminal asset value. Mathematically, the price of a floating strike lookback option can be written as:

```
c_0 = \tilde{\mathbb{E}} \left[ e^{-rT} (S_T - K M_T)^+ \right] \quad (16.5)
p_0 = \tilde{\mathbb{E}} \left[ e^{-rT} (K N_T - S_T)^+ \right] \quad (16.6)
```

Where M_T and N_T are again the maximum and minimum attained over the period, respectively, and K is a contractually specified percent of the strike that you observe. Lookbacks also define how frequently the price is sampled (daily, weekly) in the calculation of the minimum or maximum value.

As we can see from their payoff structure, Lookback options are path-dependent and depend on the distribution of the maximum or minimum of the asset. This makes them exotic, and increases the computational effort required to model them. In particular, generally speaking we will need to rely on the techniques presented in chapter 10 to value them. This means leveraging either a PDE approach, or a simulation algorithm. Alternatively, depending on the underlying model that we choose, the distribution of the maximum and minimum values of the asset may or may not be known. If it is known, then this simplifies the problem significantly. That is, the problem then reduces to a one-dimensional integral over that distribution, which we may be able to compute analytically or alternatively could estimate via quadrature techniques, instead of requiring the entire path. Of course, with realistic models, it is far more common and should be expected that this distribution of the maximum / minimum is unavailable, leaving simulation and PDEs as the primary tools for solving these types of pricing problems.

In practice, lookback options have some nuanced properties, especially compared to their vanilla, European counterparts. As we explore later in the chapter, lookback options, when combined with Europeans, are an effective way to isolate mean-reversion and skew in the volatility surface. Because of this, lookbacks are often traded against European options, a structure we explore in 16.5.4.

### 16.4.2 Basket Options

Basket options are other commonly traded exotic options within the equity derivative markets. Due to their exotic nature, baskets are almost exclusively traded OTC, allowing for significant customization of terms, including the desired items in the basket. Basket options are multi-asset options, making them quantitatively interesting and challenging. As we will see, they are also inherently correlated, or dispersion based instruments. This means that they are a good way for an investor to place a view on forward looking correlations, or to harvest an embedded correlation risk premia in the market.

Basket options have their payoff based on a linear combination of assets. Mathematically, the price of a basket call option can be written as:

```
c_0 = \tilde{\mathbb{E}} \left[ e^{-r\tau} \left( \sum_{i=1}^N w_i \frac{S_{T,i}}{S_{0,i}} - K \right)^+ \right] \tag{16.7}
```

Where the $w_i$'s represent the weights of each underlying asset, the $S_{T,i}$'s represent the terminal asset prices. Similarly, best-of and worst-of option are defined on the max or min payoff of a set of underlyings:

```
b_0 = \tilde{\mathbb{E}} \left[ e^{-r\tau} \left( \max_i \frac{S_{T,i}}{S_{0,i}} - K \right)^+ \right] \tag{16.8}
```

```
w_0 = \tilde{\mathbb{E}} \left[ e^{-r\tau} \left( \min_i \frac{S_{T,i}}{S_{0,i}} - K \right)^+ \right] \tag{16.9}
```

where $b_0$ is the price of a best-of call and $w_0$ is the price of a worst of call. As we can see from the formulas, these options are usually normalized by their initial asset values, $S_{0,i}$, to account for potentially different levels in the underlying.

Because of their non-linearity in the payoff function, each of these products depend on the correlation between the assets in the basket. If the payoff of the basket was linear, then we could employ Fubini to switch sum and expectation in (16.7) and we would see that the payoff would be equivalent to positions in the underlying assets themselves.
