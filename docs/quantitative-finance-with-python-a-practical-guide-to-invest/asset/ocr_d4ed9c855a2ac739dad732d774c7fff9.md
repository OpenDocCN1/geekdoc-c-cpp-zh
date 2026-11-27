momentum signal. Traditionally, momentum models use the previous return directly in their signal, however, this is a specification of the following model:

$r_T = \beta r_{t,t} + \epsilon_t$ (20.25)

where \(\mathbb{E}[\epsilon_t] = 0\). Of course, when we use the previous return directly, we are simply assuming that \(\beta\) in the above model is equal to one. More generally, an alternate approach would be to use econometric techniques, such as those detailed in chapters 3 and 18, to estimate \(\beta\). This is then a specific application of the single stock autocorrelation strategy framework discovered earlier in the chapter.

+   • Carry: Carry is another standard risk premia that is based on the concept that securities with high levels of carry tend to outperform their lower carry counterparts. In chapter 13 we discussed an interest rate based example of this, and carry is a premia that is powerful in fixed income and derivatives markets. Within the context of options, carry can be loosely thought of as the profit or loss solely due to the passage or time, or theta. Similarly, in fixed income and credit markets securities with the highest income, in the form of a coupon, and rolldown, have the highest carry, and also tend to have the highest subsequent returns. Moskowitz, et al. [161] proposed a methodology for defining carry across asset classes. In equities, the standard measures of carry are based on income in the form of dividend yield.

+   • Value: Another canonical risk premia is the value premium, which states that undervalued and overlooked assets tend to revert to their mean over long time horizons. Many market players attempt to define value in terms of a fundamental valuation. For example, if equities it is natural to view value through the lens of something like P/E or P/B ratio. Alternatively, it has been suggested that value can be stated as a longer term reversal factor, using for example the previous 5-year return. This is the approach employed in [51]. The following highlights a few of the many potential ways to construct a value signal:

+   - Long term Reversal (e.g. 5-year return):
+   - Book to Market
+   - Price to Earnings

As was true in the other risk premia, a value signal can be created by simply using the relevant value metric directly to create a factor portfolio, or econometric techniques to estimate the corresponding value coefficients.

+   • Volatility: Another commonly harvested risk premia is a so-called volatility risk premia. More precisely, volatility is a negative risk premium, leading to a risk premium for the absence, or lack of volatility. This is a premia that exists in the