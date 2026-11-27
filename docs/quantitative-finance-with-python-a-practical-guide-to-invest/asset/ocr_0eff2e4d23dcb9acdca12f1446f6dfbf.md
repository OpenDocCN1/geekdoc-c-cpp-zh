Theoretically, this could lead to a volatility smile instead of a skew as a means for incorporating these more idiosyncratic potential risk-off valuation events.

Certain currencies, such as JPY and CHF consistently appreciate relative to most currencies in the presence of broader market stress. This increases the volatility of options on these currency pairs linked to JPY and CHF appreciation. As we explore in the next section, this manifests itself through a volatility skew that is akin to equities. On the other side of the spectrum, emerging market currencies tend to be the hardest hit in periods of stress. This leads to volatility smiles with higher implied volatilities on states of EM currency depreciation relative to G10 currencies. In the next section we explore the dynamics of volatility smiles in different currency pairs, and highlight the differences across the cross section.

# 15.3.2 FX Volatility Surfaces in Practice: Comparison across Currency Pairs

In this section, we highlight the heterogeneity of FX volatility smiles and skews by plotting the three-month implied volatility for a cross-section of currency pairs:

![](bbox=[0.255, 0.412, 0.725, 0.642])

In this visualization we can see a great deal of variation in the level of volatility, and the slope of the volatility skew. Additionally, in some cases we see a smile or smirk emerge with heightened volatilities at both extremes.

# 15.4 EXOTIC OPTIONS IN FOREIGN EXCHANGE MARKETS

# 15.4.1 Digital Options

The simplest so-called exotic option that trades in FX markets is a digital, or binary option. As their name implies, these options have a payoff or $1 if a condition is met and 0 otherwise. Digital options are by definition European, meaning that they are not path dependent but instead are only concerned with the value of the asset, in this case an exchange rate, at the option's expiry. These types of options have