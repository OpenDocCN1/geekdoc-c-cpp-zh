a higher spread, however, must bear the risk of difficulty unwinding the single-names in certain market conditions. Hedge funds, and other institutions may try to take advantage of this basis by buying protection on the side of the trade with the tighter spread (usually the index) and selling protection on the side of the trade with the wider spread (generally the single-names). This provides investors with theoretically offsetting risks while harvesting the spread differential. This spread differential, however, is generally not appealing in absolute terms. As a result, leverage is applied, introducing the possibility that the investor could be stopped out of their trade at a significant loss by a large margin call.

# 14.7.4 Credit Indices in Practice: Extracting IG & HY Index Hazard Rates

In this section we leverage the CDS bootstrapping coding example in the supplementary repository in order to extract the most recent hazard rates for the current on-the-run High Yield (HY) and Investment Grade (IG) credit indices. In doing this, we first found the following quoted par CDS spreads for the indices respectively:

| Tenor | IG Spread (BPS) | HY Spread (BPS) |
| :--- | :--- | :--- |
| 3y | 31 | 212 |
| 5y | 51 | 293 |
| 7y | 70.5 | 319 |
| 10y | 90 | 366 |

The resulting term structure of these hazard rates, found using our bootstrapping algorithm, for both HY and IG is shown in the chart below:

![](bbox=[0.225, 0.565, 0.775, 0.845])

Here we can see that both hazard rate curves are upward sloping, implying that as time progresses the default intensity is likely to increase. This is a commonly observed phenomenon when spreads are low, as they are currently. This low level of