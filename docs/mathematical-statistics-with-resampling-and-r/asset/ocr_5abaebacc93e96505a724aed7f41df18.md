![](bbox=[0.14, 0.09, 0.86, 0.54])

FIGURE 7.9 Weights of boy and girl babies born in Texas in 2004.

Then

$$ T = \frac{(\bar{X} - \bar{Y}) - (\mu_1 - \mu_2)}{S_p \sqrt{1/n_1 + 1/n_2}} $$ (7.13)

has a Student's \( t \) distribution with \( (n_1 + n_2 - 2) \) degrees of freedom.

This leads to the following \( (1 - \alpha) \times 100\% \) pooled variance two-sample \( t \) interval for \( \mu_1 - \mu_2 \):

$$ \left( \bar{X} - \bar{Y} - q \cdot S_p \sqrt{\frac{1}{n_1} + \frac{1}{n_2}}, \bar{X} - \bar{Y} + q \cdot S_p \sqrt{\frac{1}{n_1} + \frac{1}{n_2}} \right), $$ (7.14)

where \( q \) is the \( (1 - \alpha/2) \) quantile of the \( t \) distribution with \( (n_1 + n_2 - 2) \) degrees of freedom.

In general, we advise against using this confidence interval, especially if the two sample sizes are unequal. Pooling the variances usually provides only a small gain when the variances are the same, but can be badly off when the variances are