readers should consult [144] for a more rigorous treatment. The following equations, however, outline the change of measure required to change from the standard risk-neutral measure to a measure defined by the risky annuity of the underlying credit:

```
V_{pay}(0) = Z(0,t)\mathbb{E}^Q[1_{\{\tau>t\}}(S(t_E) - K)^+ \times \text{RiskyAnnuity}(t,t,T)]
= \text{RiskyAnnuity}(0,t,T)\mathbb{E}^Q\left[\frac{Z(0,t)\text{RiskyAnnuity}(t,t,T)}{Z(t,T)\text{RiskyAnnuity}(0,t,T)}1_{\{\tau>t\}} \times (S(t) - K)^+\right]
= \text{RiskyAnnuity}(0,t,T)\mathbb{E}^{\mathbb{P}^*}[(S(t) - K)^+]
```

where RiskyAnnuity(0, t, T) is the value of an annuity subject to default from the option expiry, t to maturity of the CDS, T, viewed as of time 0. Further, the discount factor and risky annuity terms are assumed to be subsumed by the change of measure, or Radon-Nikodym derivative, \frac{d\mathbb{P}}{d\mathbb{Q}}. Importantly, this information is available today once we have bootstrapped the underlying CDS curve. Further, the quantity inside the expectation now has only one stochastic variable that we need to model, S(t). This means that, just as with interest rate swaptions, we can price CDS swaptions as martingales in their natural measure, which is defined by risky annuity. As a result, we can then proceed as we have in other options pricing formulas. That is, we can specify a stochastic model that we believe governs S(t). For example, we could suppose that S(t) follow a log-normal distribution and use the Black-Scholes model. This would lead to the following closed-form solution for swaption prices:

```
V_{pay} = \text{RiskyAnnuity}(0,t,T)(S(t)\Phi(d_1) - K\Phi(d_2))
V_{rec} = \text{RiskyAnnuity}(0,t,T)(K\Phi(-d_2) - S(t)\Phi(-d_1))
d_1 = \frac{\log(S(t)/K) + \frac{1}{2}\sigma^2 t}{\sigma\sqrt{t}}
d_2 = \frac{\log(S(t)/K) - \frac{1}{2}\sigma^2 t}{\sigma\sqrt{t}}
```

# 14.9.2 Options on Indices

Options also trade on CDX indices as well as single-name CDS. In fact, index options are far more liquid that their single-name counterparts and are commonly used as vehicles for hedging credit. This is largely due to their broad underlying credit exposure and also the attractive properties of options as hedging instruments. Pricing an index option is conceptually similar to pricing an option on a single-name CDS, however a few additional complications emerge:

+   - In practice all traded index options are structured as non-knockout options.
+   - This is further complicated by the fact that the front-end protection we saw previously is no longer a binary outcome in the case of an index. That is, a portion of the index may default.