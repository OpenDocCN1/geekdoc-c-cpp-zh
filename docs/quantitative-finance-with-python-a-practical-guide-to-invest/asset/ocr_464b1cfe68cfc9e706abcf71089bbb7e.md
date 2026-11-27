# 14.13.3 CDS Bond Basis

Earlier in the chapter, we discussed how a basis emerges between bonds and the equivalent CDS due to differences in liquidity and funding of the instruments. A natural interpretation is that this basis is a risk premia that hedge funds, and other entities may want to harvest. They may also want to express some view on the relative value of the basis. That is, they want to model when the basis is extreme, and enter into positions conditional on this relative value judgment.

At heart, this trade is attractive because bonds and CDS have offsetting risks, most notably default and interest rate risks. Consequently, as their spreads diverge, it is natural for investors to want to pair these against each other taking a short protection position in the asset with the higher spread and a long protection position in the asset with the lower spread, thus collecting the spread differential.

The following table shows an example trade that might be entered when the basis is positive, that is when the spread on bonds exceeds that of CDS:

| Position Type | Instrument |
|---|---|
| Long | Corporate Bond |
| Long Protection | Matching CDS |

The natural follow up question is what units of the bond and CDS we should be long and short, respectively. It turns out in practice this is not a trivial question, and many of the challenges faced here mimic the challenges introduced in the section on hedging credit risk.

In particular, if we are short protection on one unit of the bond, we can be long protection in $\delta$ units of the CDS. One approach to choosing $\delta$ would be to set it such that we had equal notional in the bond and the CDS, that is, $\delta = 1$. This would hedge us in the case of a jump to default, making it an attractive starting point. However, we wouldn't necessarily be hedged in the event that interest rate or credit spread curves move. That is, we would have neutralized our jump to default risk but our DV01, or credit spread 01 risk may be significant.

As a result, an alternative would be to choose $\delta$ such that our DV01 risk is neutralized. This would mean that as the credit spread curve moved we would theoretically not experience P&L shocks. We could then even continually re-balance this $\delta$ such that we maintained this DV01 neutral property. A side effect of this approach however, is that, depending on the hedge ratio required to make the trade DV01 neutral, we might now have a significant amount of jump-to-default risk.

# 14.13.4 Trading Credit Index Calendar Spreads

The presence of swaptions on individual CDS and credit indices means that popular options strategies to harvest a potential volatility premium are also accessible in credit markets. This creates a vast array of potential opportunities as their is theoretically an entire volatility surface to analyze and parse for relative value. Additionally, the techniques for doing so in credit markets will be similar to the techniques for doing