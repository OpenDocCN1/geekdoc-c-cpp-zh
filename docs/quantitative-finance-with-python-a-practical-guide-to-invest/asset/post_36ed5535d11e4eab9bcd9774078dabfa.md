
volatility surface. In cases where the volatility surface is inverted, selling the shorter expiry is likely to seem most attractive, as we are selling the most expensive option. Conversely, a steeply upward sloping volatility surface may suggest we should sell the longer expiry, higher volatility option and buy the shorter expiry, lower volatility option. An example of a calendar spread is discussed in the context of credit markets in chapter 14.

## 11.9.8 Risk Reversals

Risk reversals are a commonly traded structure in the options market that help traders isolate skew. This is done by buying (or selling) an out-of-the-money call option and selling (or buying) an out-of-the-money put option. The strikes of the call and put are generally chosen such that their absolute levels of delta are equal. Risk Reversals are often then overlaid with a delta-hedging component in order to make them delta-neutral at trade initiation. This helps isolate the skew component, as, in the absence of this hedge, they can have significant amounts of delta that can dominate the option’s profile. This delta-hedge may subsequently need to be re-balanced over time, as positive or negative delta accumulates. Additionally, as we are long one option and short another option, this structure is also characterized by being roughly vega-neutral. This makes the remaining exposure to the volatility differential between calls and puts, or skew.

The following table, and ensuing chart, show the legs of a risk reversal and its payoff profile:

| Long/Short | Units | Instrument |
|---|---|---|
| Short | -1 | Put Option with Strike $K_1$ |
| Long | 1 | Call Option with Strike $K_2$ |

where $K_1 < K_2$ and both are often chosen such that the magnitude of the delta of the put at $K_1$ and the call at $K_2$ are equal.

![](img/4b80eed2aec45e14a32c7bb728dac10f_328_0.png)

It should be noted here that in the payoff profile we neglect to include a delta-hedge, and, from the profile, can see the significant delta embedded in the trade if it is left unhedged.

Risk reversals can be structured so that we benefit from skew flattening, or steepening. Said differently, we may use this structure in equity markets where we feel put skew is too extreme. In that case, we would like to sell the overpriced put option and buy the underpriced call option. In other cases, we may want to do the reverse.

## 11.9.9 1x2s

Another commonly traded options structure is a so-called one by two, where we buy one unit of a put (or call) option and then sell two units at a corresponding lower (or higher) strike, with all other characteristics such as expiry remaining the same. The reader might notice that this structure is familiar and it is in fact a close variant of the Put & Call Spread, as well as Butterfly structures introduced earlier in the section. A 1x2 involving puts, for example, consists of the following legs:

| Long/Short | Units | Instrument |
| :--- | :--- | :--- |
| Long | 1 | Put Option with Strike K |
| Short | -2 | Put Option with Strike K - h |

We can see that this structure is a put spread with an additional sold put at the lower strike, K - h. Relative to a butterfly, it is a butterfly without the long position in the lowest strike option. Said differently, a 1x2 can be thought of as a butterfly plus an additional short option at the lowest strike. Similarly, the legs of 1x2 involving calls are:

| Long/Short | Units | Instrument |
| :--- | :--- | :--- |
| Long | 1 | Call Option with Strike K |
| Short | -2 | Call Option with Strike K + h |

Therefore we can see the same relationships relative to call spreads and butterflies emerge. This leads to 1x2s having a shorter volatility profile relative to the previously discussed structures, however, this volatility profile is dynamic. As with a butterfly, if we are sufficiently far from our payoff region, then we may have a long volatility profile as we need the asset to move in order to receive a payout. If we are near this second strike, however, then we will observe a sharp short volatility profile. In the following chart, we display the payoff diagram of 1x2s constructed using both call and puts:

![](img/4b80eed2aec45e14a32c7bb728dac10f_329_0.png)

We can also see in this payoff diagram that the delta of a 1x2 will also be dynamic. In some cases, we will want the value of the underlying asset to increase. In others, we will want it to decrease, depending on where the asset is relative to our strikes. One way to setup a one by two is to choose the most out-of-the-money strike such that the trade requires zero upfront premium. In this case, the trade becomes conditional on the asset being above (or, for a call 1x2 below) the first strike, K. We will then profit if this is the case provided the move has not been too large, in which case we will experience losses. Another way to view this structure is that we are short a tail event but are long the part of the distribution closer to the mean. Therefore, we are short kurtosis but might benefit from some local convexity. We could, of course, invert this structure, that is, sell a one-by-two, in which case we would have a structure that is long the tail, but short convexity locally.

## 11.10 VOLATILITY AS AN ASSET CLASS

Recently, many market participants have suggested that volatility should be treated as its own asset class with its own properties and risk/reward profile. The use of volatility instruments, such as vanilla and exotic options, provides investors with the ability to implement views on a particular part of a distribution far more precisely, as we explore in chapter 12. It also allows us to benefit from the unique, non-linear behavior of option structures. Perhaps just as importantly, it has been argued the use of options opens up additional return sources and risk premia [91]. The canonical example of this is a so-called volatility premium, where investors take advantage of a persistent premium between implied and realized volatility [103]. This is a phenomenon we explore in more detail in the next section. This however, should not be regarded as the only potential premia in the options space. Instead, as we have an entire volatility surface to mine for premia related to the term structure of volatility, or skew, for example.

In order to understand how this potential asset class works, we need to first understand how to value the underlying instruments, starting with simple vanillas and including the most common multi-asset derivatives. Further, we need to understand how these products will react to different market moves. The behavior of derivatives is non-linear with respect to its underlying parameters, and we need to understand this non-linearity well in order to model, trade or risk manage these products. The foundation for this process was detailed in chapters 9 and 10. Later in the book⁶ we connect these fundamental concepts to an investment and trading perspective. At the crux of this venture is understanding the difference between the risk-neutral world, defined by market implied prices, and the physical distribution, of what is likely to actually happen. Differences between these two worlds are influenced by the presence of risk premia in various states, and truly understanding this relationship can be a key component to successful trading options.

⁶ For example in chapters 12 and 20

As the importance of volatility trading and risk management grows, so too does the need for quants with a deep understanding of these markets. This makes volatility markets a fertile place for quants to explore, given the significant features in volatility skews, volatility term structures and the cheapness or richness in the level of volatility.

## 11.11 RISK PREMIA IN THE OPTIONS MARKET: IMPLIED VS. REALIZED VOLATILITY

### 11.11.1 Delta-Hedged Straddles

Consider a portfolio that is long one unit of a call and one unit of a put with the same strike. As we saw earlier in the chapter, this is known as a **straddle**. If it is struck at-the-money, then this portfolio will have no exposure to the underlying asset initially, that is it will be delta-neutral. This is because the delta of the call and put at the at-the-money strike are equal in absolute terms, and the call delta is positive while the put delta is negative. Thus, they offset when the trade is put on. It should be emphasized that this condition of delta-neutrality for a straddle is not true generally, but is instead only true for the at-the-money strike. For another strike, one option will be in-the-money whereas the other will be out-of-the-money, and their deltas will clearly diverge. Because of this feature, at-the-money straddles are of most interest to practitioners trading options, as it doesn't require an additional delta-hedge when the trade is put on.

Although this trade construction is delta-neutral, it will still have other Greeks, most notably **gamma**, **theta** and **vega**. Straddles in particular are characterized by large positive amounts of gamma and vega, at the expense of being short theta. This means that a long straddle position will gain a significant profit when the asset
