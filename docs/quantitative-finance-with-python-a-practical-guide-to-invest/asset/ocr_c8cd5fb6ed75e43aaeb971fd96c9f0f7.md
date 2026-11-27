# ## 13.2.4 Daycount Conventions

A subtle but important consideration for pricing both zero-coupon and coupon paying bonds, as well as other interest rate based securities, is that of daycount conventions. Daycount conventions are used to help measure differences between dates/times. We will find that these times, or differences in between two times show up repeatedly in our modeling efforts. For example, to value the cashflow today of a payment that is received in three-months, we need to calculate the appropriate time of that three-month interval. This may sound fairly unambiguous, but there are a set of conventions used in different markets and it is important to use the right one. The most commonly used daycount conventions are: [133]

+   * Actual/Actual: Number of actual days in period divided by number of actual days in year.⁴
+   * Actual/360: Number of actual days in period divided by 360.
+   * Actual/365: Number of actual days in period divided by 365.
+   * 30/360: Number of days in period based on every month having 30 days divided by 360.
+   * 30/365: Number of days in period based on every month having 30 days divided by 365.

Daycount conventions are ubiquitous not just in interest rate markets but in any derivative valuation exercise but are of particular interest when modeling securities that are defined by a stream of cashflows. We will find that in some cases, such as swaps, different legs of a trade have different defined daycounts. As a result, understanding of the seemingly esoteric differences between them is pivotal in rates modeling.

# ## 13.2.5 Yield to Maturity

In practice we are not given information on the discount process r(s) in the above bond pricing equations, directly. Instead we observe a set of bond prices and need to extract information about relevant discount rates.

A natural first assumption would then be to assume a constant discount rate, y, for all cashflows for a given bond. This is a commonly employed method and is known as a yield-to-maturity (YTM) approach. Employing this technique on a zero-coupon bond yields the following pricing formula:

```
Z(0, T) = \exp(-yT) \qquad (13.3)

y = \frac{-\log(Z(0, T))}{T} \qquad (13.4)
```