are strongly encouraged to think through these decisions when completing the end of chapter exercises, and also when applying these techniques in their careers.

# 10.2.16 Simulation in Practice: Impact of Skew on Lookback Options Values in the Heston Model

In this section we leverage the function provided in the supplementary coding repository to calculate the payoff for fixed strike lookback options. We then examine the impact of volatility skew on the prices of these lookback options. In order to do this, we assume a Heston model and vary the ρ parameter to modify the slope of the volatility skew. We then examine the price of lookback options, which give the holder the right to choose their optimal exercise decision at expiry, and are therefore a function of the maximum or minimum of the asset price rather than the price at expiry. In the following plots, we show how the price of both lookback calls and puts at different strikes vary as the skew changes:

![](bbox=[0.2, 0.38, 0.8, 0.63])

An interesting feature of this chart is that the price of lookback calls options increase with, ρ, or as skew increases toward the call side. Conversely, for puts, we find the opposite. That is, the price decreases as we increase ρ. Therefore, we could conclude that lookbacks are sensitive to the slope of the volatility smile with lookback calls wanting implied volatilities to be highest on higher strike options and lookback puts wanting the reverse. Intuitively, this makes sense as this increase in skew increases the distributional mass in the left or right tail of the distribution, leading to larger payoffs for the lookback.

To isolate this relationship between lookbacks and skew even further, we can compare not just the absolute level of a lookback price, but instead look at its premium to a European option with the same characteristics13. This is done in the following plot by plotting the ratio of a lookback option price to the analogous European option:

13 Such as strike and expiry