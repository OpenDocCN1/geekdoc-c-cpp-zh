The random variable that is used to assess claims on the variance is chi-squared, X², and it is related to our sample variance random variable, S², by

\(X^2 = \frac{(n-1)S^2}{\sigma^2}\) (8.11)

The ratio of S² to σ² makes sense in a way. If it is greater than one, it suggests that the actual variance may be greater than the standard value, and vice versa. But this is modified by (n - 1) which creates a much larger statistic value. A reason for this is that this variable is modeled with a distribution. The density function for X² is

\(f(x) = \frac{1}{2^{(k/2)}\Gamma(k/2)} x^{(k/2)-1} e^{-x/2} \quad x > 0\) (8.12)

where x: evaluation of X² for specific values of s². Again, Excel provides handy functions for the chi-square distribution. One of these is

```
CHISQ.DIST(x, n-1, cumulative)
```

where x is the value at which Equation 8.11 provides the area under the density function; that is, the probability, from 0 to x. For our sugar packet data,

\(\frac{(n-1)s^2}{\sigma^2} = \frac{(25-1)0.138^2}{0.12^2} \cong 31.7\) (8.13)

and

```
CHISQ.DIST(31.7,25,TRUE) <=> about 86.7%
```

This implies that, if the standard value of 0.12 were true, the probability of a sample of 25 having a value ≥ 0.138 would yield a P-value = 100% – 86.7% = 13.3%. This is the risk we will assume if we choose to make the claim that the packets are of adequate quality. For most situations, this risk is too high. Typically, we are looking for P-values less than 5%, or even less than 1% for greater certainty.9 Therefore, we would fail to reject H0 and not claim H1. There is some question about our application of the chi-square distribution here because it is based on our measurements being representative of a normal distribution. Recalling the skewed nature of Figure 8.17, there could be some reasonable doubt. Without expanding the content here, we will mention that there are statistical tests to support or reject a claim that data come from a normally distributed population. One of the more robust of these is called the Anderson-Darling test. Alternately, we can pursue a non-parametric test, one that doesn't depend on a distribution, to evaluate our claim. An option here is the modified Levene test. Recall, however, that non-parametric tests are not as discriminating as those that