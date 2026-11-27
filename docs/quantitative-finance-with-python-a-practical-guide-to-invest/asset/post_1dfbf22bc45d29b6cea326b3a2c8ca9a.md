
into a portfolio would be to create an expected return model using multiple underlying input signals, and use these overall expected returns in one of the methodologies above to generate a single portfolio.

For example, if we consider a set of raw signals \((s^1_t, s^2_t, s^3_t)\) then we can formulate expected returns of every asset as a function of the signals using an equation of the following form:

```
r_{i,t+1} = \alpha + \beta_1 s^1_{i,t} + \beta_2 s^2_{i,t} + \beta_3 s^3_{i,t} \quad (20.26)
```

In the previous iterations, we have attempted to build separate portfolios for \(s^1\), \(s^2\) and \(s^3\) and then use some sort of portfolio optimization technique to aggregate each signal portfolio. Here, in contrast, we build a portfolio by first generating an aggregate expected return, \(r_{i,t+1}\) for each asset \(i\) and then generate a portfolio using these aggregate expected returns. Using this type of integrated approach gives us more control over the signal weights, defined here by the \(\beta\)’s, and enables them to be dynamic.

## 20.4 SYSTEMATIC OPTIONS BASED STRATEGIES

### 20.4.1 Back-Testing Strategies Using Options

Back-testing options strategies requires an additional level of complexity because we need additional info to value an option. In the case of a stock model, we simply need to monitor the evolution of that stock’s price. However, as we have seen, valuation of an option requires additional information. Notably, if we use the Black-Scholes model, it requires an implied volatility. Even more challenging, this implied volatility is likely to vary as the option’s expiry and strike move. In practice, this means that in addition to asset prices, we need to incorporate changes to forward/future curves and volatility surfaces. This means that in an options back-test we need to embed a model for the volatility surface within it, and we need to do so carefully without introducing arbitrage. This can be done using either of the methods described below:

- **Interpolation of Implied Volatility:** Rather than modeling the volatility surface we may choose to simply perform some sort of interpolation between the liquidly traded option strikes and expiries. This must be done carefully, however, to avoid introducing arbitrage, as was discussed in chapter 12. For example, we might have options data quoted at a set of delta points, and may use these to create an interpolated vol for our desired traded strike.

- **Calibration of Stochastic Model:** Another option would be to leverage the calibration techniques that we learned in chapter 9 to fit a model to the volatility surface given the options data provided. We could choose to use a stochastic volatility model, a jump process, or a local volatility model. This approach has the added benefit that it will not permit arbitrage, as the underlying models are arbitrage free. However, these models are likely not to fit the entire surface perfectly leading to error even at the quoted points.

Options also have fixed expiries so monitoring them historically is more challenging because there is no single ticker with a time series for the entire historical period. This means that in our back-tests we will need a roll strategy for our options. Perhaps we will choose to hold them until expiry. More realistically, we may choose to roll them into new options as they approach expiry or become sufficiently in or out-of-the-money. This creates another set of rules that we need to include in our back-testing algorithm.

It is important to remember that we are trying to simulate the behavior of engaging in this strategy historically, so we need to simulate buying the option at the price that it would have traded at and selling the option at the price that it would have traded at the time of the sale. We should not, then, lock today's option pricing, or volatility and forward curve and only simulate changes to the asset price. While this may be useful analysis, it is not a back-test. Instead we need historical data on the slope of the future curve and the entire volatility surface. This makes volatility strategy back-tests less precise because there is less certainty about the true market implied volatility that we would be able to trade at. This is further compounded by the larger bid-offer spreads on options relative to stocks, ETFs and liquid futures. That said, this lack of precision can easily be incorporated by increasing the embedded transactions cost assumptions.

### 20.4.2 Common Options Trading Strategies

In this section we detail simplified versions of some of the most commonly implemented systematic options strategies. Our goal in this section is simply to introduce the concepts behind these strategies and provide some intuition on how they work. There are many subtleties of these systematic options strategies that are omitted in this text, however, we provide the basic framework and leave it to the reader to suit their interests and applications [141].

- **Put Writing Strategies:** A simple systematic options risk premia strategy is to sell put options on the basis that they are likely overpriced due to their value as a hedging instrument. This is especially common in markets like equities, where puts define a clear insurance against a risk-off event. In some cases, a put writing strategy may literally consist of a sold put option that is re-balanced periodically. The payoff of each sold put option in this strategy will be as follows:

![](img/4b80eed2aec45e14a32c7bb728dac10f_616_0.png)

Clearly, we can see from the payoff diagram that the payoffs are asymmetrically against us. This is by design and part of what we are receiving a premium for. This premium is then heightened by the fact that payoffs in states where put options pay off tend to be valued more than payoffs in other states. To take the equity example, investors universally value payoffs in scenarios characterized by large equity selloffs, because these periods are likely to be correlated with potential losses in most investment losses, and potential job losses for investors. A re-balancing scheme might be needed after the passage of time, as options approach expiry, or may be triggered based on a move based threshold.

A sequence of put options, usually with a consistent delta or moneyness define a put-writing strategy. For example, a simplified put-writing strategy might be to sell at-the-money, or 25 delta one-month S&P put options every day and hold them to expiry. Alternatively, we may choose to sell a single at-the-money put option and choose to re-balance only when we approach expiry, or if the underlying has moved by a given threshold.

Put-writing strategies are an effective way to harvest a volatility premium present in the markets and to harvest overpriced tail hedges. As such, it is a simple yet fairly attractive strategy. However, one feature that is particularly unappealing about these strategies is that the downside is undefined in some cases and in all cases is disproportionately large. To combat this, an astute reader might suggest using put spreads10 instead of outright put options in this strategy, and in practice this is sometimes a nice alternative. In the following table and chart, we show the updated payoff diagram as well as the legs of a spread based put-writing strategy:

| Long/Short | Description |
| :--- | :--- |
| Short | Put at Strike $K$ |
| Long | Put at Strike $K - h$ |

![](img/4b80eed2aec45e14a32c7bb728dac10f_617_0.png)

One challenge of this updated implementation is that in markets characterized by high levels of volatility skew, the put that we are buying tends to be very expensive, potentially taking away much or all of the available premia.

- **Short Volatility Strategies:** Another common options risk premia strategy is to systematically sell straddles or strangles and overlay a delta-hedging component. The motivation behind these systematic strategies is similar to that of the put-writing strategy. That is, we are trying to harvest an underlying volatility risk premia. Volatility, or optionality tends to be overpriced as investors prefer convex to concave payoffs, therefore if we provide this convexity, or gamma, to the market an investor should receive a premium for it. The following payoff diagram shows the payoff for each leg of this strategy, which we can see is again asymmetrically against the investor in a short vol strategy:

![](img/4b80eed2aec45e14a32c7bb728dac10f_617_1.png)
