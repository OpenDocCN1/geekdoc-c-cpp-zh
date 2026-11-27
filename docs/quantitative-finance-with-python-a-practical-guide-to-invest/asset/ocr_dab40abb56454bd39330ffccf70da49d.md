```
A = E + L
```

where A is the value of the firm's assets, E is the value of the firm's equity and L is the value of the firm's liability.

Merton assumed that a firm should default if the value of its equity ever goes below zero. This makes the equity at time T equal to a call option on the firm's assets. If the liabilities, or debt ever exceed the firm's assets, then the firm should default according to Merton. This call option can be written as:

```
E_T = (A_T - L_T)^+
```

If we assume that the liabilities, L_T are fixed, we can then model the firm's assets as a stochastic process in order to better understand the behavior of the firm's equity. For example, if we assume that the asset's follow a log-normal distribution, as Merton did, we are left with a familiar variant of the Black-Scholes pricing formula:

```
E_T = A_T N(d_1) - L_T e^{-rT} N(d_2)
d_1 = \frac{1}{\sigma_A \sqrt{T}} \left( \ln \frac{A_T}{L_T} + \left( r + \frac{\sigma_A^2}{2} \right) T \right),
d_2 = d_1 - \sigma_A \sqrt{T}
```

To solve this, we need to extract the value of \(\sigma_A\), which is unobserved. However, we do observe \(\sigma_E\). It can be shown that under some assumptions the volatility of the assets and the volatility of the equity can be expressed via the following condition:

```
\sigma_A = \sigma_E N(d_1) \frac{E}{A}
```

In this context, we are working with a known default barrier, as the volatility of the assets and equity are now known, and the debt is assumed to be constant. We can also compute the firm's distance to default and probability of default:

```
DD = \frac{\log \left( \frac{A_T}{L_T} \right) + (\mu_A - \frac{1}{2} \sigma^2 T)}{\sigma_A \sqrt{T}}
Q_t(0, T) = N(DD)
```

where DD is the distance to default and \(\mu_A\) is the drift of the firm's assets. This formula follows from the log-normal nature of the asset's stochastic process. The default probability up until time T, \(1 - Q_t(0, T)\), can then be juxtaposed with the observed market probabilities in corporate bonds or CDS creating a relative value signal.