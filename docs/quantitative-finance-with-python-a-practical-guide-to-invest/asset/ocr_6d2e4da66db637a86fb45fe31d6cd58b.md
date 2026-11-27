```
f(S_t) = \log(S_t) \qquad (2.56)
\frac{\partial f}{\partial t} = 0 \qquad (2.57)
\frac{\partial f}{\partial S_t} = \frac{1}{S_t} \qquad (2.58)
\frac{\partial^2 f}{\partial S_t^2} = -\frac{1}{S_t^2} \qquad (2.59)
```

We can then apply these partial derivatives into Ito's formula for \(S_t\), which is:

```
df = \frac{\partial f}{\partial t} dt + \frac{\partial f}{\partial S_t} dS_t + \frac{1}{2} \frac{\partial^2 f}{\partial S_t^2} dS_t^2 \qquad (2.60)
```

It should be emphasized that the \(dS_t^2\) term now contains components that are \(\mathcal{O}(dt^2)\), \(\mathcal{O}(dt dW_t)\) and \(\mathcal{O}(dW_t^2)\). The first two types of terms can be ignored as they are negligible, however, due to the quadratic variation of Brownian Motion that we saw earlier, the \(dW_t^2\) term is of \(\mathcal{O}(dt)\) and cannot be ignored. This means, if we plug in the appropriate partial derivatives and omit only terms smaller than \(\mathcal{O}(dt)\) we are left with:

```
df = \frac{1}{S_t} (r S_t dt + \sigma S_t dW_t) - \frac{1}{2} \frac{1}{S_t^2} (r S_t dt + \sigma S_t dW_t)^2 \qquad (2.61)
df = r dt + \sigma dW_t - \frac{1}{2} \sigma^2 dt \qquad (2.62)
```

As we did before, we can now use the above expression in order to find the distribution of \(S_t\). Importantly, the \(dW_t\) term above can now be integrated as it is simply a Brownian Motion, or Wiener process, \(W_t\). Following the same logic as before, we then have:

```
f_t - f_0 = rt + \sigma W_t - \frac{1}{2} \sigma^2 t \qquad (2.63)
\log(S_t) - \log(S_0) = rt + \sigma W_t - \frac{1}{2} \sigma^2 t \qquad (2.64)
S_t = S_0 \exp \left( rt + \sigma W_t - \frac{1}{2} \sigma^2 t \right) \qquad (2.65)
```

Therefore, we have been able to express the distribution of \(S_t\) in terms of a single Brownian Motion, whose distribution is known to be normal, and a deterministic drift term. This representation in (2.65) is the closed-form solution for the asset price under the Black-Scholes model. From (2.65) and (2.64) we can see that the distribution of the log of the asset price, \(\log(S_t)\) is normally distributed. Hence, \(S_t\) is log-normally distributed.