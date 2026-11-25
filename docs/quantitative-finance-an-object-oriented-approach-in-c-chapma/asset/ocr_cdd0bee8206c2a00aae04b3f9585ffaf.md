where \(X(t)\) is the current asset value, \(B(T,t)\) is the value at time \(t\) of a zero coupon bond maturing in \(T\), and \(\sigma\) is the standard deviation of \(\ln X(T)\).

Setting \(\sigma = \sqrt{\text{Var}[\ln X(T)]}\), one then obtains\(^8\)

# **Proposition 6.3.** Under Assumption 6.1, the price of a call option at time \(t\) on the asset \(X(T)\) with expiry \(T\) is given by

```
\(\begin{aligned} C &= B(T,t) \int_{-\infty}^{\infty} [e^{\sigma x + \mu} - K]^+ f(x) \, dx \\ &= X(t)N(d^*) - B(T,t)KN(d^* - \sigma) \\ &+ X(t) \left( \sum_{j=0}^{\infty} c_j \sigma^j \right)^{-1} \phi(d^*) \sum_{j=2}^{\infty} \sum_{i=1}^{j-1} c_i \sigma^i H_{j-1-i}(-d^* + \sigma) \end{aligned}\)
```

with

```
\(d^* = \frac{\mu - \ln K + \sigma^2}{\sigma}\)
```

Given Proposition 6.3, one can use a set of market option prices for different strikes at a fixed maturity to calibrate the risk-neutral distribution of the underlying asset price. When calculating option prices using (6.10), the infinite sum is truncated after a finite number of terms. It is well known that in this case, due to the polynomial terms in the Gram/Charlier Series A expansion, conditions need to be imposed on the expansion coefficients \(c_j\) in (6.6) in order to ensure that \(f(x)\) represents a valid probability density with \(f(x) \ge 0 \forall x\).\(^9\) For truncation after the fourth moment, the case most commonly considered in the literature, Jondeau and Rockinger (2001) characterise the set of permissible values of \(c_3\) and \(c_4\). On the basis of their result, one can constrain the optimisation in the calibration (typically involving the minimisation of some sort of squared distance between market and model prices) to always yield a valid density. Unfortunately, it is not clear how one can extend their approach in a practicable manner to truncated Gram/Charlier expansions involving moments of higher order. However, common well-known unconstrained non-linear optimisation algorithms can be adapted to ensure that the calibrated expansion coefficients in fact yield a valid probability density. Here, we proceed to do so by confining Brent’s line search within Powell’s algorithm to a convex set of permissible coefficients in a truncated Gram/Charlier expansion.

It always holds that \(c_0 = 1\), and we standardise \(f(x)\) to zero expectation and