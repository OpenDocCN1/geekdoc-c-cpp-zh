= \sum_{i=1}^n \sum_{j=1}^m E \left[ (X_i - \mu_X)(Y_j - \mu_Y) \right] \\
= \sum_{i=1}^n \sum_{j=1}^m \text{Cov}[X_i, Y_j].

# **Corollary 9.2** If \(X_1, X_2, \dots, X_n\) are random variables, then

\(\text{Var} \left[ \sum_{i=1}^n X_i \right] = \sum_{i=1}^n \sum_{j=1}^n \text{Cov}[X_i, X_j] = \sum_{i=1}^n \text{Var}[X_i] + 2 \sum_{1 \le i < j \le n} \text{Cov}[X_i, X_j].\)

_In particular,_ \(\text{Var}[X + Y] = \text{Var}[X] + \text{Var}[Y] + 2\text{Cov}[X, Y].\)

Thus, from the Corollary 9.1, we have Corollary 9.3.

# **Corollary 9.3** If \(X\) and \(Y\) are independent, then

\(\text{Var}[X + Y] = \text{Var}[X] + \text{Var}[Y].\)

# ## 9.2 CORRELATION

In the Black Spruce Case Study, the biologist made his measurements using centimeters. Now, suppose he decides to convert his measurements to inches. Let \(X, Y\) denote the heights and diameters in centimeters, while \(X', Y'\) denote the measurements in inches. There are 0.3937 in. in the centimeter, so

\(\text{Cov}[X', Y'] = \text{Cov}[0.3937X, 0.3937Y] \\
= E[(0.3937X)(0.3937Y)] - E[0.3937X]E[0.3937Y] \\
= 0.3937^2 \text{Cov}[X, Y].\)

Thus, the covariance decreases by a factor of 0.155.

But changing the measurement units really does not affect how strongly the variables are related. We could even do a scatter plot that would look exactly the same, except for axis labels. We need a measure of the relationship that is unitless.

# **Definition 9.2** The correlation coefficient of random variables \(X\) and \(Y\) is

\(\rho(X, Y) = \frac{\text{Cov}[X, Y]}{\sigma_X \sigma_Y}.\)

Correlation is not affected by adding constants or multiplying by positive constants.