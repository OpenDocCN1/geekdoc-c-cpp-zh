equivalent to assuming that default occurs half-way though each period. In practice, this approximation is quite reasonable as \(\lambda\) is extracted from market data at specified, traded points, and in between is generally assumed to be constant in between them. This is not the only way to approximate the integral, of course, however, its simplicity has led it to become the market standard approach.

# 14.3.2 Bonds in Practice: Comparison of Risky & Risk-Free Bond Duration

In this section we leverage the risk-free and risky-bond pricing functions in the corresponding coding repository in order to compare the duration of an otherwise equivalent risk-free and risky bond. That is, we compare the duration of two bonds with similar characteristics, such as their coupon and maturity, with the only difference being that one includes default risk. As before, we then compare this across a set of bond maturities, which is shown in the following chart:

![](bbox=[0.225, 0.345, 0.775, 0.625])

As we can see, the duration of a risky bond is lower than its riskless equivalent. This means that these bonds will have lower amounts of interest rate sensitivity, especially at longer maturity. This is fairly intuitive as, for these bonds, default risk will now be the primary risk factor. That is, when we buy a defaultable bond we are buying a bond with less interest rate sensitivity, at the expense of the risk of default.

# 14.4 CREDIT DEFAULT SWAPS

# 14.4.1 Overview

Credit default swaps are one of the most commonly traded instruments within credit markets. A credit default swap is analogous to buying life insurance on a corporation or government. That is, in a CDS, a periodic fixed coupon payment is exchanged for a payment conditional on default of the underlying issuer. As previously mentioned, there is a precise definition of what exactly constitutes a default, which may impact the CDS's valuation. Like an interest rate swap, a CDS consists of two legs: