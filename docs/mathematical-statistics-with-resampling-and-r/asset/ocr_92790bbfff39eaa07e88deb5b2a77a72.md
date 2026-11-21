The likelihood of \(\mu\) is (see Equation 6.5)

```
L(\mu) = \frac{1}{(\sqrt{2\pi})^n} e^{-(1/2) \sum_{i=1}^n (X_i - \mu)^2} .
```

In particular, suppose we have \(X_1 = 7, X_2 = 7, X_3 = 6.6, \text{ and } X_4 = 6\). Under the null hypothesis, the likelihood is

```
L(\mu = 8) = \frac{1}{(\sqrt{2\pi})^4} e^{-(1/2)((7-8)^2+(7-8)^2+(6.6-8)^2+(6-8)^2)} \\
= 0.000473 .
```

In this case the null hypothesis is simple, so we do not need to maximize across a set of possible \(\theta\) values.

The maximum likelihood estimate of \(\mu\) is the sample mean, \(\hat{\mu} = \bar{X} = 6.65\) (see Exercise 5), so the likelihood is

```
L(\hat{\mu}) = \frac{1}{(\sqrt{2\pi})^4} e^{-(1/2)((7-6.65)^2+(7-6.65)^2+(6.6-6.65)^2+(6-6.65)^2)} \\
= 0.181 .
```

The likelihood ratio test statistic is \(T = 0.00473/0.181 = 0.259\). In rough terms, this means that the null hypothesis is only one-fourth as consistent with the data as is the alternative hypothesis. But is that beyond normal chance variation—enough to reject the null hypothesis? We need to know more about the distribution of the test statistic when the null hypothesis is true. To do this, we will do more general calculations and avoid plugging in our specific numbers too early. The hypotheses may be written as

```
H_0: \mu = \mu_0 \text{ versus } H_A: \mu < \mu_0 .
```

There is a simple null hypothesis, so the numerator of the test statistic is

```
L(\mu = \mu_0) = \frac{1}{(\sqrt{2\pi})^n} e^{-(1/2) \sum (X_i - \mu_0)^2} .
```

For the denominator, we assume that \(\bar{X} < \mu_0\) in the following calculations; otherwise \(T = 1\) and we would just accept \(H_0\). The likelihood evaluated at the maximum likelihood estimate of \(\hat{\mu} = \bar{X}\) is

```
L(\hat{\mu} = \bar{X}) = \frac{1}{(\sqrt{2\pi})^n} e^{-(1/2) \sum (X_i - \bar{X})^2} .
```