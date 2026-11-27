

| Strategy | E[R] | \(\sigma_R\) |
| :--- | :--- | :--- |
| A | 10% | 15% |
| B | 10% | 15% |

The following chart shows the sharpe ratio of a portfolio with weight \(w\) in strategy A and \(1 - w\) in strategy B:

![](img/4b80eed2aec45e14a32c7bb728dac10f_625_0.png)

Importantly, we can see that our overall sharpe increases significantly if we combine strategies A and B, and that the optimal point is \(w = 50\%\). Next, if we now assume that strategy B has a lower sharpe ratio, but the strategies remain uncorrelated, that is:

| Strategy | E[R] | \(\sigma_R\) |
| :--- | :--- | :--- |
| A | 10% | 15% |
| B | 7.5% | 15% |

We can see from the following plot that the optimal weights in strategies A and B shift toward strategy A, unsurprisingly. However, we can see that we are still able to improve the portfolio sharpe ratio by combining A and B rather than investing solely in A. That is, investing in strategy B improves our sharpe ratio even though its sharpe is lower, simply because of its uncorrelated nature.

![](img/4b80eed2aec45e14a32c7bb728dac10f_626_0.png)

Clearly, this profile will adjust as we change the properties of the strategies. Of critical importance is their correlation. When they are uncorrelated, then we find a substantive diversification benefit from combining them. Unsurprisingly, when the two strategies are perfectly correlated, then this diversification benefit disappears completely. For example, consider again the following two strategies with the same risk and return profile, but now perfect correlation:

| Strategy | E[R] | \(\sigma_R\) |
| :--- | :--- | :--- |
| A | 10% | 15% |
| B | 10% | 15% |

Now we can see that the sharpe ratio is the same regardless of how much we invest in A and B and that there is no benefit to combining the two:

![](img/4b80eed2aec45e14a32c7bb728dac10f_626_1.png)

Here we can see that there is no diversification benefit when the strategies are perfectly correlated. This is not true, however, when the two strategies are highly positively correlated, but not perfectly correlated, as shown in the following chart:

![](img/4b80eed2aec45e14a32c7bb728dac10f_627_0.png)

We can see that there is some marginal improvement to the sharpe ratio, but it is not as much as in the case of uncorrelated assets. Finally, if the two strategies are negatively correlated, then we get the maximal benefit from diversification:

![](img/4b80eed2aec45e14a32c7bb728dac10f_627_1.png)

The previous examples illustrate one of the most powerful and important concepts in quantitative investing and portfolio management. In particular, as we know from mean-variance analysis and CAPM, diversification enables us to eliminate idiosyncratic risk without sacrificing expected return. We see this phenomenon play out here. That is, we can improve our portfolio sharpe ratio by adding a strategy that is not perfectly correlated with our existing strategy. It has been said that diversification is the only free lunch in finance, and this concept is illustrated in this example.

Further notice that the benefit of adding a strategy is highest when the new strategy is negatively correlated. This makes finding strategies that are negatively correlated incredibly valuable, and implicitly lowers the required bar in terms of raw performance for the strategy. We might find a strategy has little to no expected return, but whose diversification properties are so appealing that it is still quite worthwhile to allocate to. We would not invest in this strategy in isolation, but in conjunction with our other building blocks it becomes quite appealing.

In practice this principle of diversification is critical and is a key tool for building a successful portfolio. In many cases, we can develop an attractive portfolio by building a set of uncorrelated sub-strategies with relatively low individual sharpe ratios. If enough uncorrelated building blocks can be created, which in and of itself may be a challenge, then the portfolio itself may have a compelling sharpe.

In my experience, this approach is more realistic and more effective than trying to build a single source of return that in isolation is overwhelmingly attractive. This means that, rather than focus on perfecting a strategy which will likely result in overfitting, we may be better served using a simplified version and trying to find more complementary strategies that improve their attractiveness in aggregate. To see this, consider the case of adding N uncorrelated strategies with the same risk and return characteristics. The following chart shows how the sharpe ratio of this portfolio improves as we add assets:

![](img/4b80eed2aec45e14a32c7bb728dac10f_628_0.png)

Of course, finding 10 uncorrelated sources of return that are attractive is no small task. But the key point is that diversification can help improve outcomes in the context of quant strategy design. The proverbial whole can exceed the sum of the parts.

In the case of quant models with many sub-strategies, we might consider the following different types of strategy weightings:

- Equally Weighted
- Mean Variance Optimal Portfolio Weights
- Inverse Volatility Weighted
- Risk Parity Weights

Unless we choose equally weighted, allocating between them becomes a non-trivial exercise in portfolio optimization. If we do choose equal weights, then we are not taking advantage of the correlation structure of the sub-strategies. We are also implicitly weighting the higher volatility strategies the most. If we use an inverse vol weighting, then we are incorporating volatility information but still neglecting correlation information as well as information about a strategy’s expected returns. Risk parity improves on this by integrating correlation information, but still ignores expected returns.

This may be a feature and not a bug, however, as remember that there is a great deal of uncertainty in the expected returns that we compute. Two strategies with back-tested returns of 10 and 20 percent respectively in reality may have very similar true expected returns. Because of this, a natural prior is that the underlying strategies all have similar sharpe ratios. We might deviate from this in cases where the theoretical and empirical evidence is overwhelming, however, an equal sharpe ratio assumption serves as a reasonable baseline. Further, it is highly recommended that some sort of regularization process be applied to the return and volatility estimates, shrinking them toward an equal sharpe ratio assumption. This can be accomplished using the regularization techniques discussed in chapter 18.

## 20.6 PRINCIPLES OF DISCRETIONARY VS. SYSTEMATIC INVESTING

In this chapter we have provided a high level summary of many systematic approaches to trading and investing. Of course, in the market many participants choose to structure their investment process in a purely quantitative manner. Others, however, prefer to use a discretionary approach¹, for example based on their macroeconomic views. In between, so-called quantamental strategies choose to operate somewhere in the middle with certain discretionary inputs and certain quantitative aspects.

In addition to highlighting some of the approaches to systematic or quantitative investing, we also attempted to emphasize a few philosophical concepts that belie these types of strategies. For example, we saw that, roughly speaking, quantitative techniques try to skew the odds slightly in their favor and then leverage the central limit theorem increase the power of the investment strategy over time. These strategies will then specialize at finding patterns that are present in the data, and then trying to repeatedly isolate those patterns with attractive conditional returns. In the case of the risk premia strategies detailed in this chapter, these patterns that we find in the data may be augmented by an economic or theoretical argument for why the pattern should emerge. Perhaps we are being compensated for taking on a

1. Which still may be informed by quantitative tools

