In rates markets, for example, the following complicating factors exist:

+   - We must account for the stochastic nature of rates and the impact that has on the payoffs and discount terms.
+   - We must model an entire yield curve when modeling risk.
+   - Historical data for interest rates is quoted in terms of yields, which we must convert to a change in price of our asset.

Similarly, in credit markets we must contend with the following potential issues:

+   - We must model an entire credit curve, much like the yield curve we must model in rates.
+   - We must account for the possibility of jumps to default.
+   - Historical data for credit is quoted in terms of spreads, which we must then convert to a change in price of our asset.

Additionally, in both cases when working with options we need to handle the normal complexities discussed in the previous section. That is, we must account for volatility surfaces properly when managing option risk.

Even for simple, linear products, risk management is more involved in rates & credit markets because of the presence of an entire yield curve or credit curve, respectively. In practice certain instruments may have very different sensitivity to different parts of the yield curve, meaning that how the shape of the yield curve changes is a pivotal component of risk management. In addition, other factors like the slope of the curve, or the convexity in the curve, may also lead to substantial changes in valuation.

In the remainder of this section, we attempt to address these additional complexities, both in credit and in rates, beginning with the process for working with historical yield data, and converting it to a change in price using the annuity, or risky annuity function⁶.

# 19.5.2 Converting from Change in Yield to Change in Price

The first complication that arises when calculating risk for fixed income instruments is that the relevant time series that we observe tend to be quoted in terms of yields, or credit spreads, instead of price. This means we need another step to value the portfolio in our simulated states.

To see this, consider a bond with a known, quoted yield-to-maturity. In this case, our simulations will evolve this yield, and then the terminal yield of the simulated path would need to be converted to a price shift of the bond. Mathematically, we can express this calculation as:

```
PL = b(ŷ, τ̂, ...) − b(y, τ, ...)      (19.10)
```

⁶Which were introduced in chapters 13 and 14 respectively