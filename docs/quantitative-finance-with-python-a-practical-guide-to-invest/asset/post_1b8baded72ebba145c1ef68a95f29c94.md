
To see this, in the following equation we write the expression for the value of a leveraged ETF at time \( t \), as a function of the returns of the index, and its leverage ratio, \( \beta \):

\( L_t = L_0 \prod (1 + \beta r_i) \) (16.15)

\( \log \left( \frac{L_t}{L_0} \right) \approx \sum \left( \beta r_i - \frac{\beta^2}{2} r_i^2 \right) \) (16.16)

Note that in the second equation, we have taken the log of both sides, which enables us to turn the product into a sum, and leveraged the Taylor series approximation \( \log(1+x) \approx x + \frac{1}{2}x^2 \). If we were to do the analogous decomposition of the underlying asset at time \( t \), \( S_t \), we would have:

\( S_t = S_0 \prod (1 + r_i) \) (16.17)

\( \log \left( \frac{S_t}{S_0} \right) \approx \sum \left( r_i - \frac{1}{2} r_i^2 \right) \) (16.18)

\( \beta \log \left( \frac{S_t}{S_0} \right) \approx \beta \sum \left( r_i - \frac{1}{2} r_i^2 \right) \) (16.19)

Where in the last line we have multiplied by the leverage ratio, \( \beta \). If we then subtract (16.19) from (16.16), we can isolate the differences in properties of the leveraged ETF vs. the underlying asset. Doing this yields:

\( \log \left( \frac{L_t}{L_0} \right) - \beta \log \left( \frac{S_t}{S_0} \right) \approx -\frac{\beta^2 - \beta}{2} \sum (r_i^2) \) (16.20)

Finally, solving for \( L_t \), the value of the leveraged ETF at time \( t \), we get:

\( L_t \approx L_0 \left( \frac{S_t}{S_0} \right)^\beta \exp \left( - \frac{\beta^2 - \beta}{2} V_t \right) \) (16.21)

where \( V_t = \sum (r_i^2) \) is the realized variance of the underlying asset \( S \) from time 0 to time \( t \). In this derivation we neglected terms such as the cost of borrow of the underlying asset, \( S \) and the funds expense ratio. These terms can be added easily within the same framework, however, and interested readers should consult [16] for more details.

Importantly, we can see that the leveraged ETF has a dependence on volatility. Further, the negative sign tells us that the higher the volatility, the lower the future price of the leveraged ETF, hence the term volatility decay. This is quite the unintended side effect of holding leveraged ETFs. Over long periods, as volatility accumulates, we should anticipate our positions in leveraged ETFs to lose money. We can also see from the equation that inverse ETFs suffer the most decay. For example, because of the structure of the \( \frac{\beta^2 - \beta}{2} \) term an ETF with \( \beta = -3 \) will decay more than a comparable ETF with \( \beta = 3 \). At first glance this decay is striking, and means that it is possible for both the long and inverse leveraged ETFs to lose money over the same period. And in fact, historically, this has been the case for many such pairs of leveraged ETFs. This has led many investors to develop strategies that short these leveraged ETFs, both on the long and short side. This is a trade that initially has no market exposure, but over time may accumulate exposure while also collecting the volatility decay. The profitability of such strategies is also highly dependent on an ability to borrow the leveraged ETFs cheaply to maintain short positions. Additionally, this trade is by no means an arbitrage, as leveraged ETFs do outperform in a prolonged trend. This is evidenced by the \( (S_t/S_0)^2 \) term. Put together, however, these features mean that leveraged ETFs provide quants a fertile place to explore.

## 16.6 CASE STUDY: NAT. GAS SHORT SQUEEZE

In this chapter, as well as throughout the remainder of the text, we postulate that implied volatility exceeds realized volatility over long stretches, an indication of a premium for investors who are willing to sell options. In this case study, we provide a cautionary tale based on real market events in natural gas for those who are looking to harvest this premium.

Natural Gas is a particularly interesting commodity because it has interesting dynamics in its futures curve, as well as its volatility curve. With respect to its futures curve, we saw in 16.2.4 that Nat. Gas curves tend to be upward sloping, and more poignantly that these forwards in general are not realized. This is an indication of a potential risk premium in the futures curve, made possible by the difficulty of storing Nat. Gas. Similarly, like the volatility surface for other asset classes, historical realized volatility has been lower than the implied volatilities traded in the market. This has led many market participants to focus on harvesting both the futures roll yield, and the volatility carry in Nat. Gas markets. The following time series chart of a rolling position in a Nat. Gas future^6 shows us why investors may find this appealing:

![](img/4b80eed2aec45e14a32c7bb728dac10f_489_0.png)

6 Depicted in this chart as UNG, an ETF that mimics a position in this rolling futures strategy

These strategies, however, are, of course, susceptible to sudden spikes in the price of Nat. Gas. Because Nat. Gas is primarily used in the winter as a source of heat, and in the summer as a source of cooling, these spikes are inherently dependent on the weather. This means that, a particularly cold winter, can lead to a supply shortage causing a large spike in prices. This in turn leads to losses for investors harvesting the carry strategies mentioned above, which might in turn lead to investors being stopped out, which then in turn could lead to further price increases.

One such episode took place in November of 2018 when a spike in the Nat. Gas markets notoriously led to severe losses by many fund managers, even forcing some to liquidate. In the following chart we show the price of the first Natural Gas future during the first two weeks of November when this played out:

![](img/4b80eed2aec45e14a32c7bb728dac10f_490_0.png)

As we can see, there was a significant price appreciation in natural gas over this period. One fund in particular, which unfortunately gained attention because of a YouTube video posted by a co-founder of the firm, experienced losses that were larger than their assets under management and were forced to both close and also ask their investors for additional capital to cover their losses. The co-founder had also written a book related to selling options [53] where he described how they approached harvesting the spread between implied and realized volatility. Along those lines, the fund was engaging in short volatility strategies, and in particular, were selling straddle or strangle like structures. Recall from the payoff diagram below that a short position in a strangle is characterized by small gains when the asset's price movements are small and large losses when they exceed a threshold. That is, the payoffs are asymmetrically against the investor, as we see in the chart:

![](img/4b80eed2aec45e14a32c7bb728dac10f_491_0.png)

Because of this, as the price of Nat. Gas rose, the fund experienced increasing, asymmetric losses. Another key point here is that, prior to expiry, the profile of the value of the structure can look quite different from this payoff profile, and immense losses can occur well before we reach the traded strikes in our strangle. This is because, as the asset moves in either direction, the distribution of outcomes at expiry changes significantly. This means that, as we get closer to the traded strike in either direction, significantly more mass is placed in the distribution where losses occur, and far less is placed in places where we make money. Greeks, in particular gamma, provide another lens for viewing this same phenomenon. Because we are short gamma, we know that we are short large movements in either direction, and that is exactly what we saw in the market. To see this in practice, the following chart shows how the valuation profile for a short strangle position is different at expiry vs. half-way through the trade:

![](img/4b80eed2aec45e14a32c7bb728dac10f_491_1.png)

The problem with this type of approach, of course, is that the losses that you may experience are undefined. We make money most of the time when employing these strategies, but when losses occur they are extreme and have the potential to accumulate quickly. This episode highlights the dangers of trying to sell volatility and underscores a critical point with respect to risk management of these strategies. These strategies must be constructed with survival in these types of episodes at the front of our minds. Had the fund managers sold put and call spreads, for example, instead of strangles, then their maximum loss would have been defined, and they would have been better able to withstand these price movements. While this period in time contained seemingly idiosyncratic movements, this is a broader lesson to be learned for investors, quants and traders. When harvesting a seemingly attractive risk premia with negative skewness, we need to ensure that we can survive the inevitable drawdowns by managing our tail losses.

## 16.7 CASE STUDY: VOLATILITY ETP APOCALYPSE OF 2018

Another anomalous market event that occurred in 2018 that is worth exploring was the implication of the inverse volatility exchange traded products in February 2018. Earlier in the chapter, we argued that VIX futures tend to have significant levels of risk premium in them, and that, the contango that we observe in the markets is not accompanied by an ensuing move in the VIX index. Like the last case study, this period of market activity serves as a warning to investors and highlights the subtle difficulties in harvesting even the most documented, widely agreed upon risk premia.

In the years leading up to 2018, trading VIX related products had increased significantly in popularity. As we saw earlier in the chapter, investing directly in the VIX index is not possible, however exposure to VIX can be accessed through positions in futures and options. Additionally, several exchange traded products exist⁶ that provided another mechanism for investors, especially retail investors, to participate in the VIX market. A caveat of all of these products, however, is that they do not provide direct exposure to movements in the underlying VIX index. VIX futures, for example, give us the ability to access the spot VIX index only a certain future date. Their valuation on other dates will include many other factors, such as the dynamics of the futures curve. This means that, among other things, just because we observe VIX being anomalously low, does not mean we can take advantage of it. Instead, if the futures are significantly higher than the spot, then we would be buying our exposure to volatility at a higher price than the spot VIX index, significantly altering our payoff profile. Exchange traded products, which hold a rolling basket of futures, are then one step further removed. In the following table, we provide a snapshot of the ETF products offered that are linked to VIX:
