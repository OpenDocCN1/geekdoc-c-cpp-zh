Thus, the ratio of the two likelihoods is

```
T(X) = \frac{\exp (-(1/2) \sum_{i=1}^n (X_i - \mu_0)^2)}{\exp (-(1/2) \sum_{i=1}^n (X_i - \bar{X})^2)}
= \exp \left[ \frac{1}{2} \left( - \sum_{i=1}^n (X_i - \mu_0)^2 + \sum_{i=1}^n (X_i - \bar{X})^2 \right) \right]
= \exp \left[ -n(\bar{X} - \mu_0)^2 / 2 \right] ,
```

where the last equality comes from the calculation

```
\sum_{i=1}^n (X_i - \mu_0)^2 = \sum_{i=1}^n (X_i - \bar{X})^2 + n(\bar{X} - \mu_0)^2 .
```

A likelihood ratio test rejects \(H_0\) when \(T(X)\) is sufficiently small. Thus, we can specify a critical region \(\mathcal{R}\) to be sample means \(\bar{X}\) such that \(\bar{X} < \mu_0\) and

```
T(x) = \exp \left[ - \frac{n}{2} (\bar{X} - \mu_0)^2 \right] \le c ,
```

or \(\bar{X} < \mu_0\) and

```
|\bar{X} - \mu_0| \ge \sqrt{ - \frac{2}{n} \ln(c) } .
```

In other words, the critical region is when

```
\bar{X} < \mu_0 - \sqrt{ - \frac{2}{n} \ln(c) }
```

for some \(0 < c < 1\) or, equivalently, when

```
\bar{X} < \mu_0 - d
```

for some \(d > 0\). In this example, the likelihood ratio test reduces to a one-sided test based on \(\bar{X}\). Since \(\bar{X} \sim N(\mu_0, 1/n)\) when \(H_0\) is true, a suitable critical value for a size \(\alpha\) test would be \(d = z_\alpha / \sqrt{n}\). For this example, we would reject at the 5% level when \(\bar{X} < 8 - 1.644/2 = 7.18\). Since \(\bar{x} = 6.65\), we conclude that the mean \(\mu\) is less than 8.

# 8.5 EXERCISES

For all hypothesis tests, state your answer in the context of the problem (i.e., do not just state "reject null" or "accept null").

+   1. Calcium levels in healthy adults is normally distributed with mean 9.5 mg/dL per deciliter and unknown standard deviation. A physician in a rural community