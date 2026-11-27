

| Long/Short | Units | Instrument |
| --- | --- | --- |
| Long | 1 | Call Option with Strike K |
| Short | -1 | Call Option with Strike K + h |

| Long/Short | Units | Instrument |
| --- | --- | --- |
| Long | 1 | Put Option with Strike K |
| Short | -1 | Put Option with Strike K - h |

![](img/4b80eed2aec45e14a32c7bb728dac10f_322_0.png)

![](img/4b80eed2aec45e14a32c7bb728dac10f_322_1.png)

Put and call spreads will be most attractive when the shape of the volatility smile is structured in such a way that the implied volatility on the sold option is highest and the implied volatility on the bought leg is minimized. This means that in cases where skew is most pronounced on low strike puts, then put spreads will naturally be appealing. Long positions in out-of-the-money Put spreads, like puts will be characterized by negative delta, positive gamma and negative theta. Unlike a put option in isolation, however, a put spread is characterized by a changing gamma profile. When the put spread is out-of-the-money, it is defined by long gamma and negative theta, similar to a put option. As the put spread becomes in-the-money, however, the option become short gamma and accrue positive theta. Analogously, a long position in an out-of-the-money Call spread is defined by positive delta and gamma, and likewise a negative theta, but just as for a put this gamma and theta behavior can flip as the call spread becomes further in-the-money.

## 11.9.4 Straddles & Strangles

Straddles and strangles are commonly traded options structures when a trader is looking to isolate exposure to volatility. As we will see later in the chapter, delta-hedged straddles, or strangles, are an effective means of capturing a persistent premium between implied and realized volatility. Both straddles and strangles combine long positions in both call and put options with the same expiry. As such, they are by definition long volatility structures with large amounts of gamma and large amounts of negative theta. Straddles involve buying a call and put option at the same strike¹. Straddles are most commonly traded at the at-the-money strike, where they are then delta-neutral. Strangles, in contrast, combine out-of-the-money options positions in calls and puts at different strikes. The trade is generally constructed such that the call and put have the same absolute level of delta, leading to a delta-neutral structure at trade initiation.

The following tables, and payoff diagram shows the legs of straddle and strangle trades, as well as their payoff characteristics:

| Long/Short | Units | Instrument |
| --- | --- | --- |
| Long | 1 | Put Option with Strike K |
| Long | 1 | Call Option with Strike K |

| Long/Short | Units | Instrument |
| --- | --- | --- |
| Long | 1 | Put Option with Strike K - h |
| Long | 1 | Call Option with Strike K + h |

![](img/4b80eed2aec45e14a32c7bb728dac10f_323_0.png)

When constructed as described above, the delta-neutral nature of straddles and strangles makes them inherently volatility instruments. Long positions in straddles and strangles are long volatility, and long gamma, instruments, that make significant amounts of profit when a large move in the underlying asset occurs in either direction.

This positive exposure to large moves is clearly a desirable feature. Investors are naturally inclined to structures they are able to hold and wait for the market to move in either direction in order to profit. The cost, or trade-off of these structures then are the significant amounts of theta decay that we must pay to obtain this convexity to large movements in either direction. In fact, this preference for convex, straddle-like asymmetric payoffs is a commonly cited justification for a volatility risk premium. That is, investors do not like taking risks that have asymmetric payoffs not in their favor, and as such require a premium for engaging in such trades.

## 11.9.5 Butterflies

Butterflies are another commonly traded options structure. Unlike straddles and strangles, butterflies are characterized by long and short positions in call or put options. In particular, the following table shows the three legs of a butterfly structure:

| Long/Short | Units | Instrument |
| --- | --- | --- |
| Long | 1 | Call Option with Strike K + h |
| Short | -2 | Call Option with Strike K |
| Long | 1 | Call Option with Strike K - h |

The following payoff diagram shows the payoff profile for this structure:

![](img/4b80eed2aec45e14a32c7bb728dac10f_324_0.png)

Butterflies are characterized by an initial premium outlay and a strictly positive payoff. The structure of their payoff gives them an interesting volatility and gamma profile. When the asset price and the central strike of the butterfly are equal, or close to each other, then the butterfly has a short volatility profile. That is, it is short gamma, or big moves, and collects the theta decay. For a butterfly option whose central strike, K, is significantly far away from the current asset price, this profile changes. In this case the gamma of the option will be positive, as a big move will be required for the option to move toward the payoff zone, and the theta may be significantly negative.

Butterflies, like spreads, are also of direct interest because of their connection to the risk neutral distribution of the underlying asset. In particular, as we explore in chapter 12, a butterfly option with closely spaced strikes approximates the PDF of the risk neutral distribution.

## 11.9.6 Condors

Condor options are conceptually very similar to butterflies except that the two units of short option positions are disentangled and replaced with short positions at two distinct strikes. The following table and payoff diagram show the updated structure:

| Long/Short | Units | Instrument |
| --- | --- | --- |
| Long | 1 | Call Option with Strike \(K_1\) |
| Short | -1 | Call Option with Strike \(K_2\) |
| Short | -1 | Call Option with Strike \(K_3\) |
| Long | 1 | Call Option with Strike \(K_4\) |

![](img/4b80eed2aec45e14a32c7bb728dac10f_325_0.png)

Due to their similar nature, condors have similar properties to butterflies. In particular, depending on where the strikes \(K_2\) and \(K_3\) are relative to the spot asset price, the structure may have positive or negative gamma (and consequently negative or positive theta).

## 11.9.7 Calendar Spreads

Calendar spreads are a fundamental options structure that enables traders to isolate the term structure of volatility. Unlike the previously considered structures, which focused on options trades expiring at the same time, a calendar spread isolates the term structure, or slope of the volatility surface with respect to expiry, by combining a long and short position at different expiries. The following table shows the legs of a calendar spread trade:

| Long/Short | Units | Instrument |
| --- | --- | --- |
| Short | -1 | Call Option with Strike \(K_1\) and Expiry \(\tau_1\) |
| Long | 1 | Call Option with Strike \(K_2\) and Expiry \(\tau_2\) |

where \(\tau_1 < \tau_2\).

The presence of multiple expiries in a calendar spread structure make visualizing the payoffs of a calendar spread more challenging than in the previous examples. However, one can gain intuition on the payoff profile by considering the potential outcomes at the first expiry date, \(\tau_1\), as is shown below:

![](img/4b80eed2aec45e14a32c7bb728dac10f_326_0.png)

To understand this payoff profile, it helps to consider the extremes. In the absence of arbitrage, a calendar spread costs money upfront, because we are buying an option with a longer expiry. Therefore, a payoff of zero is equivalent to a loss on the trade, and this is exactly what happens at either extreme. At one extreme, our sold option expires deep in-the-money, which is bad. Our long option will be deep in-the-money as well, offsetting the loss, but will be worth more than that. Put together, this results in a value for the calendar spread that approaches zero. At the other extreme, our sold option will expire deeply out-of-the-money, which at first glance appears to be a good thing. But, if it is deeply out-of-the-money, then our remaining long option position will likewise be deeply out-of-the-money, making it also worth close to zero despite the remaining time on the option. Conversely, if we consider the case that we are at the strike at the first expiry date, the sold option is worth zero, but our long option still has the most remaining value. As a result, this point defines the peak in the chart above.

Of course, just as with the other structures, we could just as easily reverse the legs of a calendar spread, instead buying the shorter expiry and selling the longer expiry. The desirability of this trade is closely connected to the term structure of the

