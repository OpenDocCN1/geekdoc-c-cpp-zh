
| Ticker | Description |
| :--- | :--- |
| VXX | VIX Short Term Futures ETF |
| UVXY | Ultra VIX Short Term Futures ETF |
| XIV* | Inverse VIX Short Term Futures ETF |
| SVXY | Short VIX Short-Term Futures ETF |

7 Which no longer exists

Two of these products, VXX and UVXY, provide long exposure to volatility, via VIX futures, and as such are potential tail hedge instruments. Inverse products, conversely, are short increases in volatility but have significantly positive carry, making them attractive to investors looking to harvest a volatility risk premium. This leads to a strong two-way market in these VIX products, with the natural hedging demand driving demand for the long volatility products and the desire to generate income and take advantage of the carry properties driving positions in the inverse. Another important caveat is that three of these products, UVXY, SVXY and XIV* are leveraged ETFs and susceptible to the properties discussed in 16.5.6.

As we show in the following time series charts, performance in the long volatility products historically has been particularly onerous, whereas the inverse products tend to exhibit a sharp upward trend with drawdowns associated with volatility spikes:

![](img/4b80eed2aec45e14a32c7bb728dac10f_493_0.png)

This type of return behavior led many investors to pile into inverse ETPs. Investors in these inverse ETPs enjoyed spectacular returns and many questioned whether buy and hold strategies in these ETPs were guaranteed to make money over sufficiently long periods. This was potentially compounded by the lack of volatility in markets in 2017, lulling investors into a false sense of security. In early 2018, however, as the short side of the trade got more crowded, it also got more fragile. Further, because volatility started at a low level, the potential for a large percentage changes increased. This meant a larger chance of excessive losses in inverse products, who by mandate were required to deliver -1 times the return of the underlying index. This means that when the underlying index returns more than 100%, the NAV of the ETP becomes negative and will naturally liquidate. This is exactly what happened on February 5, 2018, when a one-day volatility spike wiped out one of the inverse products, XIV and nearly wiped out the other inverse product, SVXY. This striking performance of the ETFs during this period is shown in the following time series charts of the index as well as the inverse ETP SVXY:

![](img/4b80eed2aec45e14a32c7bb728dac10f_494_0.png)

In these charts, we can see that the downward move in SVXY on this day was significantly larger than the corresponding movement in the underlying index or futures. Further, in subsequent days we saw the index equilibrate somewhat, but we don't see the same phenomenon in SVXY, which lost 80% of its value and was unable to recover. Some have speculated that market manipulation was a factor in the magnitude of this peculiar move. More generally, it brought to the forefront some potential pitfalls of investing in inverse or leveraged ETP products. In particular, it highlighted that the product will close should its NAV turn negative, meaning these inverse products have an embedded knock-out feature. Even if the move had normalized more quickly, the fact that the NAV turned negative led the ETP to become insolvent and not be able to benefit from the recovery. Additionally, this case study serves as another reminder of the perils of trying to harvest these types of premia and show the importance of managing tail risks. Collectively, this case study, as well as the previous one, show how dangerous, and hard it can be to make money being short volatility. This creates a conundrum as it is equally if not more challenging to profit when we are long volatility, given, among other things the persistent implied vol. premium.

## IV
## Portfolio Construction & Risk Management

![](img/4b80eed2aec45e14a32c7bb728dac10f_496_0.png)

## Taylor & Francis
Taylor & Francis Group
http://taylorandfrancis.com

## Portfolio Construction & Optimization Techniques
### 17.1 THEORETICAL BACKGROUND
#### 17.1.1 Physical vs. Risk-Neutral Measure

At this point in the text, the majority of the focus has been on things like derivatives modeling. Said differently, we have spent the majority of the text focusing on the risk-neutral measure. When operating in the risk-neutral measure, a certain set of tools are required. In particular, there is an emphasis on hedging and replication arguments and using those arguments to construct market implied distributions under the assumption of risk-neutrality. In practice, while we know that the assumption of risk-neutrality is unrealistic, the presence of these underlying hedging & replication arguments makes this assumption both reasonable and convenient.

This is in sharp contrast to modeling of the physical measure, which will be the primary focus for the remainder of the book. When working with portfolio optimization, risk management and quantitative trading strategies, we are no longer interested in risk-neutral modeling techniques but instead will want to rely on forecasts of the actual distribution (that is, the physical distribution). When doing this, replication arguments no longer exist and instead we need to rely on a different part of our quantitative skillset. In the remainder of the text, we build off of this skillset, which was introduced in chapter 3, and discuss some of the main topics of relevance related to the physical measure.

In the physical measure, we know that investors are not risk neutral but are, in fact, risk averse, and need to account for these investor risk preferences in our models. In the next section, we describe an example of this that relies on an investor utility function to construct an optimal portfolio. Additionally, unlike in the risk neutral measure, when we work with the physical measure, we need to estimate expected returns. This creates a significant challenge as forecasting expected returns is unsurprisingly a non-trivial venture, especially in the presence of limited data. When working in the physical measure we need to remember the overarching modeling principles highlighted in chapter 1. In particular, we need to remember that finance is not a hard science and that as quants we are deprived from repeatable experiments.

This creates a great deal of uncertainty in our estimates, and as a result we will need to ensure that our solutions aren't highly sensitive to changes in the inputs. Unfortunately, it turns out that if we are not careful, the opposite is likely to be the case and that our optimal portfolios can vary greatly under small shifts to expected return estimates. This phenomenon and suggestions for mitigating it are explored later in the chapter.

The techniques discussed in this section are central to the skillset for buy-side quants, asset allocators and quantitative portfolio managers. It is often said that there are two types of quants: P measure quants, who inhabit the buy-side and focus on economics, portfolio optimization and machine learning, and Q measure quants who inhabit sell-side institutions and focus on exotic options, derivatives modeling and structuring. While this is clearly an oversimplification, it highlights an important difference in how each type of problem is approached.

#### 17.1.2 First- & Second-Order Conditions, Lagrange Multipliers

In chapter 9 we introduced optimization techniques and showed how optimization problems could help us solve model calibration problems of volatility surfaces. In the chapter, we mentioned that there are many other applications of optimization techniques. In fact, they are truly ubiquitous and permeate both physical and risk-neutral modeling. In this chapter we explore optimization techniques in a different context, where we are trying to determine the optimal portfolio given a set of expected returns and a covariance matrix.

To do this, we will again need to leverage the same underlying optimization theory. In particular, we found that optimization problems can be solved by finding the relevant first-order and second-order conditions. Assuming an optimization problem where we are looking to maximize the value of a function as shown below:

\(\hat{x} = \max_x \{ f(x) | g(x) \le c \}\) (17.1)

where \(f(x)\) is referred to as the objective function and \(g(x) \le c\) are the constraints. Recall that we defined a first-order condition, which is a necessary but not sufficient condition for a maximum or minimum point, as:

\(\frac{\partial f(x^*)}{\partial x^*} = 0\) (17.2)

That is, at maximum or minimum points, the derivative of the function is equal to zero. This is intuitive because if the function were still increasing or decreasing then we know we could obtain a higher (or lower) point by taking a small step in the proper direction. Points that met the criteria in (17.2) are referred to as stationary or critical points. In order to determine whether a stationary point is a minimum, maximum or saddle point, we then need to check the second-order conditions. For a maximum, the second-order conditions can be written as:

1 Recall that we can equivalently write our optimization as a minimization or maximization problem by toggling the sign in the objective function
