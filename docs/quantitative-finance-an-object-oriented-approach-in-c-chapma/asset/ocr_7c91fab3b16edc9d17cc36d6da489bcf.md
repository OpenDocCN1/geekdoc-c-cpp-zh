+   • the present value of the underlying asset $S$ times the risk neutral probability (using $S$ as the numeraire) that the option will be exercised and

+   • the present value of the strike price times the risk neutral probability (using the riskless asset as the numeraire) that the option will be exercised.

**Remark 3.11** For a fixed time horizon $T$, Cox, Ross and Rubinstein (1979) set the period length $\Delta t = T/n$ and

```
$$u = e^{\sigma\sqrt{\Delta t}} \qquad d = e^{-\sigma\sqrt{\Delta t}} \qquad R = e^{r\Delta t} \tag{3.13}$$
```

where $\sigma$ is the per annum volatility of the underlying asset and $r$ is the continuously compounded interest rate. If $S_0$ is the initial stock price, the stock price at time $T$ is given by

```
$$u^i d^{n-i} S_0 = \exp\{\ln S_0 + i \ln u + (n-i) \ln d\} \tag{3.14}$$
```

where $i$ is the (random) number of “up” moves in the binomial model. We have

```
$$i \ln u + (n-i) \ln d = 2i\sigma\sqrt{\Delta t} - n\sigma\sqrt{\Delta t} \tag{3.15}$$
```

and, using the properties of the binomial distribution,

```
$$E[2i\sigma\sqrt{\Delta t} - n\sigma\sqrt{\Delta t}] = 2\sigma\sqrt{T}\sqrt{np} - \sigma\sqrt{T}\sqrt{n} \tag{3.16}$$
```

```
$$\text{Var}[2i\sigma\sqrt{\Delta t}] = 4\sigma^2 T p(1-p) \tag{3.17}$$
```

By the Central Limit Theorem, as $n$ tends to infinity, the distribution of $2i\sigma\sqrt{\Delta t}$ will approach a normal distribution with matching mean and variance, i.e.

```
$$\lim_{n \to \infty} E[2\sigma\sqrt{\Delta t}i - n\sigma\sqrt{\Delta t}]$$ $$= \lim_{n \to \infty} \sigma\sqrt{T}\sqrt{n} \frac{2(e^{\frac{\sigma}{\sqrt{n}}\sqrt{T}} - e^{-\sigma\frac{\sqrt{T}}{\sqrt{n}}}) - e^{\sigma\frac{\sqrt{T}}{\sqrt{n}}} + e^{-\sigma\frac{\sqrt{T}}{\sqrt{n}}}}{e^{\frac{\sigma}{\sqrt{n}}\sqrt{T}} - e^{-\sigma\frac{\sqrt{T}}{\sqrt{n}}}}$$ $$= \lim_{\Delta t \to 0} \sigma T \frac{2e^{r\Delta t} - e^{\sigma\sqrt{\Delta t}} - e^{-\sigma\sqrt{\Delta t}}}{\sqrt{\Delta t}(e^{\sigma\sqrt{\Delta t}} - e^{-\sigma\sqrt{\Delta t}})} \tag{3.18}$$
```

5 See e.g. Kendall and Stuart (1969).