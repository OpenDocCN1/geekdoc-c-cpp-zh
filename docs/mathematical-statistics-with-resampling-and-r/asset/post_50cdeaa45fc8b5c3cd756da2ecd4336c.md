
from this distribution and \(x_1, x_2, ..., x_n\) are the actual observed values. Then, the likelihood function of \(\theta\) is

```
\( L(\theta | x_1, x_2, ..., x_n) = P(X_1 = x_1, X_2 = x_2, ..., X_n = x_n) \\
= P(X_1 = x_1)P(X_2 = x_2) \cdots P(X_n = x_n) \\
= f(x_1; \theta)f(x_2; \theta) \cdots f(x_n; \theta) \\
= \prod_{i=1}^n f(x_i; \theta). \)
```

The likelihood function is a function of \(\theta\) and is sometimes written as \(L(\theta) = L(\theta | x_1, x_2, ..., x_n)\).

A maximum likelihood estimate is a value \(\hat{\theta}\) such that \(L(\hat{\theta}) \ge L(\theta)\) for all \(\theta\).

## LIKELIHOOD FUNCTION, MAXIMUM LIKELIHOOD ESTIMATE

The likelihood function \(L(\theta) = L(\theta | x_1, x_2, ..., x_n)\) gives the likelihood of \(\theta\), given the data. A maximum likelihood estimate \(\hat{\theta}_{MLE}\) is a value of \(\theta\) that maximizes the likelihood.

One point we wish to clarify is that even though we have \(L(\theta | x_1, x_2, ..., x_n)\) equal to an expression involving \(f(x_i; \theta)\), the two functions are thought of differently. When we consider the density \(f(x; \theta)\), we consider \(x\) to be variable and \(\theta\) to be fixed; whereas when we consider the likelihood \(L(\theta | x_1, x_2, ..., x_n)\), we consider \(\theta\) to be variable and the \(x_i\)’s to be fixed.

### Proposition 6.1

Let \(X_1, X_2, ..., X_n\) denote \(n\) independent Bernoulli random variables, Bern(\(p\)), \(0 < p < 1\). Let \(X = \sum_{i=1}^n X_i\), the number of 1’s. The maximum likelihood estimator of \(p\) is \(\hat{p} = X/n\).

Proof Assume \(x_i = 1\), with probability \(p\), \(i = 1, 2, ..., n\), and let \(x = \sum_{i=1}^n x_i\).

```
\( L(p) = P(X_1 = x_1, X_2 = x_2, ..., X_n = x_n) \\
= \prod_{i=1}^n P(X_i = x_i) \\
= \prod_{x_i=1} p \prod_{x_i=0} (1-p) \\
= p^{\sum_{i=1}^n x_i} (1-p)^{n - \sum_{i=1}^n x_i} \\
= p^x (1-p)^{n-x}. \)
```

Solving \(L'(p) = 0\) for \(p\) yields \(\hat{p} = x/n\) as a critical value of \(L\). A check of the graph of \(L(p)\) or the first derivative test confirms that \(\hat{p}\) is the value that maximizes \(L(p)\). Thus, \(\hat{p} = X/n\) is the maximum likelihood estimator of \(p\).

### Remark

We use the term estimator for a function of random variables (see Definition 5.1), but we call the result for a set of observations, X1 = x1, X2 = x2,..., Xn = xn, an estimate. An estimator like X̃ is a rule that can be applied to new random data; an estimate like x̃ is a specific value for a given set of data.

In many cases, the likelihood function is difficult to differentiate, so we employ logarithmic differentiation to find the maximum. Note that since the logarithm is an increasing function, if \(\hat{\theta}\) is a maximum of \(\ln(L(\theta))\), then \(\hat{\theta}\) will be a maximum of \(L(\theta)\).

### Example 6.1

Suppose x1 = 3, x2 = 4, x3 = 3, x4 = 7 come from a Poisson distribution with \(\lambda\) unknown. The probability mass function is \(f(x; \lambda) = \lambda^x e^{-\lambda} / x!\), x = 0, 1, 2, ..., so the likelihood function is

```
L(\lambda) = f(x_1; \lambda)f(x_2; \lambda)f(x_3; \lambda)f(x_4; \lambda)
= \frac{\lambda^3 e^{-\lambda} \lambda^4 e^{-\lambda} \lambda^3 e^{-\lambda} \lambda^7 e^{-\lambda}}{3! 4! 3! 7!}
= \frac{\lambda^{17} e^{-4\lambda}}{3! 4! 3! 7!}
```

Take the logarithm of each side, then differentiate with respect to \(\lambda\):

```
\ln(L(\lambda)) = 17 \ln(\lambda) - 4\lambda - \ln(3! 4! 3! 7!)
\frac{L'(\lambda)}{L(\lambda)} = 17 \frac{1}{\lambda} - 4.
```

Setting \(L'(\lambda) = 0\), we find the maximum of \(L(\lambda)\) occurs at \(\hat{\lambda} = 17/4\), the average of the four observed values. The first derivative test confirms that this is a global maximum.

More generally,

### Proposition 6.2

Let x1, x2, ..., xn be a random sample from a Poisson distribution with unknown parameter \(\lambda\). Then the maximum likelihood estimate of \(\lambda\) is \(\hat{\lambda} = \bar{x}\), the sample mean.

Proof Exercise.

### Remark

Referring to the Philadelphia Phillies home runs example in Section 3.8, we let xi denote the number of home runs hit in game number i, i = 1, 2, ..., 162, and assume these values come from a Poisson distribution with \(\lambda\) unknown. We noted earlier that \(\sum_{i=1}^{162} x_i = 224\), so \(\hat{\lambda} = \bar{x} = 224/162 = 1.3827\). Thus, we model the number of home runs per game with \(P(X = x) = 1.383^x e^{-1.383} / x!\), x = 0, 1, 2, ....

## 6.1.2 Maximum Likelihood for Continuous Distributions

Now consider the case of data \(X_1 = x_1, X_2 = x_2, \dots, X_n = x_n\) from a continuous distribution. If we were to mimic the discrete case, we would compute \(P(X_1 = x_1) P(X_2 = x_2) \cdots P(X_n = x_n)\). But \(P(X = a) = 0\) for continuous random variables!

Let \(f(x)\) denote the pdf of the continuous random variable \(X\) and recall the interpretation of the integral as area under the graph of \(y = f(x)\). Then, for small \(h > 0\),

\(P(a - h < X < a + h) = \int_{a-h}^{a+h} f(x) dx \approx 2h f(a).\)

Thus, \(P(a - h < X < a + h)\) is approximately proportional to \(f(a)\) (Figure 6.2).

### Definition 6.2

Let \(f(x; \theta)\) denote the pdf of a continuous random variable with associated parameter \(\theta\). Suppose \(X_1, X_2, \dots, X_n\) are a random sample from this distribution and \(X_1 = x_1, X_2 = x_2, \dots, X_n = x_n\) are actual observed values. Then, the *likelihood function* of \(\theta\) is

\(L(\theta \mid x_1, x_2, \dots, x_n) = f(x_1; \theta) f(x_2; \theta) \cdots f(x_n; \theta).\) (6.1)

A maximum likelihood estimate is a statistic \(\hat{\theta}\) that maximizes \(L\): \(L(\hat{\theta}) \ge L(\theta)\) for all \(\theta\).

### Example 6.2

Let \(X_1 = x_1, X_2 = x_2, X_3 = x_3, X_4 = x_4\) be independent and drawn from the exponential distribution with pdf \(f(x; \lambda) = \lambda e^{-\lambda x}, x \ge 0\). Find a maximum likelihood estimate for \(\lambda\).

![](img/8b39554766b5ae2263c68dd2c62fa4d6_154_0.png)

FIGURE 6.2 Estimate of area under \(y = f(x)\) by rectangle.

### Solution

\( L(\lambda \mid x_1, x_2, x_3, x_4) = f(x_1; \lambda) f(x_2; \lambda) f(x_3; \lambda) f(x_4; \lambda) \\
= \lambda e^{-\lambda x_1} \lambda e^{-\lambda x_2} \lambda e^{-\lambda x_3} \lambda e^{-\lambda x_4} \\
= \lambda^4 e^{-\lambda(x_1+x_2+x_3+x_4)}. \)

Thus, differentiating \( L(\lambda) \) with respect to \( \lambda \), we have

\( L'(\lambda) = 4\lambda^3 e^{-\lambda \sum_{i=1}^4 x_i} + \lambda^4 e^{-\lambda \sum_{i=1}^4 x_i} \left( - \sum_{i=1}^4 x_i \right) \\
= e^{-\lambda \sum_{i=1}^4 x_i} \lambda^3 \left( 4 - \lambda \sum_{i=1}^4 x_i \right). \)

Setting \( L'(\lambda) = 0 \) and solving for \( \lambda \) yields \( \hat{\lambda} = 1/((1/4) \sum_{i=1}^4 x_i) \), the sample mean. We can also find the estimate by taking the log of the likelihood before differentiating.

### Example 6.3

Let \( X_1, X_2, \dots, X_n \) denote a random sample from a distribution with pdf \( f(x; \theta) = \theta x^{\theta-1} \) for \( 0 < x < 1 \), where \( \theta > 0 \). Find the MLE of \( \theta \).

### Solution

\( L(\theta) = f(X_1; \theta) f(X_2; \theta) \cdots f(X_n; \theta) \\
= \prod_{i=1}^n \theta X_i^{\theta-1} \\
= \theta^n \prod_{i=1}^n X_i^{\theta-1}. \)

Take the log of both sides and then differentiate with respect to \( \theta \):

\( \ln(L(\theta)) = n \ln(\theta) + (\theta - 1) \sum_{i=1}^n \ln(X_i) \)
\( \frac{L'(\theta)}{L(\theta)} = \frac{n}{\theta} + \sum_{i=1}^n \ln(X_i). \)

Setting \( L'(\theta) = 0 \) and solving for \( \theta \) yields the estimator \( \hat{\theta} = -n / (\sum_{i=1}^n \ln(X_i)) \). Thus, for example, if \( X_1 = 0.35, X_2 = 0.28, X_3 = 0.41 \), then the maximum likelihood estimate of \( \theta \) is \( \hat{\theta} = -3 / (\ln(0.35) + \ln(0.28) + \ln(0.41)) = 0.9333 \).

### Example 6.4

Let \( X_1, X_2, \dots, X_n \overset{\text{i.i.d.}}{\sim} \text{Unif}[0, \beta] \) with pdf \( f(x; \beta) = 1/\beta \), where \( 0 \le x \le \beta \). Find the MLE of \( \beta \).
