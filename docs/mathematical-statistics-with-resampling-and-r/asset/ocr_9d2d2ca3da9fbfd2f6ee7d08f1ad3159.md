Remark Indeed “thinking backward” yields a very general way to create confidence intervals, to invert a significance test—to let the confidence interval include all values of \(\theta\) for which a two-sided significance test would not reject the null hypothesis for that \(\theta\). ||

# 7.3 ONE-SIDED CONFIDENCE INTERVALS

We have been discussing confidence intervals of the form \((L, U)\) that gives both lower bound and upper bounds for the parameter \(\theta\) being estimated. In practice, we are often interested in only an upper bound \(U\) or only a lower bound \(L\). For example, engineers at an automobile company might want a lower bound on the lifetime of a muffler, or financial analysts may want an upper bound on the proportion of mortgages in a portfolio that will default.

Thus, for if all \(\theta\) we have \(P(L \le \theta) = 1 - \alpha\), then \(L\) is a \((1 - \alpha) \times 100\%\) lower confidence bound for \(\theta\) and \([L, \infty)\) is a \((1 - \alpha) \times 100\%\) one-sided confidence interval for \(\theta\). Similarly, if \(P(\theta \le U) = 1 - \alpha\), then \(U\) is a one-sided \((1 - \alpha) \times 100\%\) upper confidence bound for \(\theta\). For instance, let \(X_1, X_2, ..., X_n\) be a random sample from a normal distribution with unknown \(\mu\) and let \(\sigma\) denote the \((1 - \alpha)\) quantile of the \(t\) distribution with \(n - 1\) degrees of freedom. Then

```
1 - \alpha = P \left( \frac{\bar{X} - \mu}{S/\sqrt{n}} < q \right) = P \left( \bar{X} - q \cdot \frac{S}{\sqrt{n}} < \mu \right),
```

so a one-sided \((1 - \alpha) \times 100\%\) confidence interval for \(\mu\) is \([\bar{X} - q \cdot \frac{S}{\sqrt{n}}, \infty)\). A similar argument can be used to find the lower confidence interval for \(\mu\). In summary,

# ONE-SIDED CONFIDENCE INTERVAL FOR THE MEAN

If \(X_1, X_2, ..., X_n\) are a random sample from a normal distribution with unknown mean \(\mu\), and \(q\) is the \((1 - \alpha)\) quantile of the \(t\) distribution with \(n - 1\) degrees of freedom, then a \((1 - \alpha) \times 100\%\) lower confidence bound is

```
\bar{X} - q \frac{S}{\sqrt{n}} \le \mu.
```

with corresponding upper confidence interval

```
\left[ \bar{X} - q \frac{S}{\sqrt{n}}, \infty \right).
```

and a \((1 - \alpha) \times 100\%\) upper confidence bound is

```
\mu \le \bar{X} + q \frac{S}{\sqrt{n}}.
```

with corresponding lower confidence interval

```
\left( -\infty, \bar{X} + q \frac{S}{\sqrt{n}} \right].
```