For most bootstrap applications, we never bother to define or write down \(\hat{F}\) and \(\hat{f}\)—instead we just need to know how to draw samples, which we do by sampling from the original observations, with equal probabilities \(1/n\) for each.

In some cases we need the mean and variance of \(\hat{F}\). For comparison, the mean for \(F\) is

\(E_F[X] = \mu_F = \int_{-\infty}^{\infty} x f(x) dx\)

or

\(E_F[X] = \mu_F = \sum_x x f(x).\)

depending whether the population is continuous or discrete, where the subscript \(F\) indicates expected value based on \(F\). Since \(\hat{F}\) is discrete, we calculate the expected value using summation,

\(E_{\hat{F}}[X] = \mu_{\hat{F}}\)
\(= \sum_x x \hat{f}(x)\)
\(= \sum_{i=1}^n x_i(1/n) = \bar{x}.\)

Similarly, the population variance under \(\hat{F}\) is

\(Var_{\hat{F}}[X] = \sigma_{\hat{F}}^2\)
\(= E_{\hat{F}}[(X - \mu_{\hat{F}})^2]\)
\(= \sum_{i=1}^n (x_i - \bar{x})^2(1/n).\)

This is like the sample variance \(s^2\) (Equation 2.2), but with a denominator of \(n\) instead of \(n - 1\).

# 5.2.2 How Useful Is the Bootstrap Distribution?

A fundamental question is how well the bootstrap distribution approximates the sampling distribution. We discuss this question in greater detail in Section 5.8, but note a few key points here.

First, the statistics that we bootstrap are generally *estimators*, statistics that estimate a parameter. For example, \(\bar{X}\) is an estimator for \(\mu\), whereas a chi-squared test statistic (Equation 3.3) is not an estimator.