# Implied volatility and volatility smiles

Recall the Black and Scholes (1973) formula for a European call option in its simplest form,

```
C(t) = X(t)N(h_1) - Ke^{-r(T-t)}N(h_2) \qquad (6.1)
h_{1,2} = \frac{\ln \frac{X(t)}{K} - r(T-t) \pm \frac{1}{2}\sigma_X^2(T-t)}{\sigma_X\sqrt{T-t}}
```

on a non-dividend-paying asset $X(t)$ with constant (scalar) volatility $\sigma_X$, strike $K$, time to maturity $T-t$ and constant continuously compounded risk-free interest rate $r$. $K$ and $T-t$ are specified in the option contract, and $X(t)$ and $r$ can be assumed to be observable in the market. Only the volatility $\sigma_X$ is not directly observable. In the absence of any other market information, a simple approach would be to estimate it as the annualised standard deviation of past logarithmic returns of the underlying asset. However, if options on $X$ are liquidly traded, the option price $C(t)$ can be observed in the market, allowing us to invert the formula (6.1) to determine the *implied volatility* $\sigma_X$. Due to the highly non-linear way in which $\sigma_X$ enters (6.1), this cannot be done analytically, but because (6.1) is monotonic in $\sigma_X$, solving for $\sigma_X$ is a well-behaved fixed point problem with a unique solution (for any arbitrage-free option price $C(t)$). Thus it can be calculated using the `RootSearch` class template, as implemented in the member function `impliedVolatility()` of `BlackScholesAsset` (Listing 6.1), which is more general than (6.1) in that it allows for a term structure of interest rates and a term structure of dividend yields.

Using model parameters implied by liquid prices of derivative financial instruments is commonly called *model calibration*, as opposed to statistical *model estimation* based on past time series of underlying asset prices. When it comes to using a model to price other, less liquid derivatives relative to the market, the former is typically preferred. Firstly, this is because it ensures (within the assumptions of the model) that the pricing is arbitrage-free. Secondly, to the extent that liquid prices reflect an aggregation of the views of the market par-

1 As long as interest rates are deterministic, they need not be constant — $r$ can be interpreted as an “average” interest rate in the sense of the continuously compounded yield of a zero coupon bond maturing at time $T$. Even stochastic interest rates can be accommodated to a certain extent, see Chapter 8. Of course in practice there is some ambiguity as to which interest rate should be used for discounting option payoffs, but that discussion is beyond the present scope
2 For Black/Scholes option pricing in this case, see Chapter 4.