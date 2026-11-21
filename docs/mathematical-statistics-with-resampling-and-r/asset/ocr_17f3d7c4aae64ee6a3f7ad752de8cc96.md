We have \( n = 15, \sigma^2 = 8^2, \mu_0 = 50, \sigma_0^2 = 6^2 \), and \( \mu \) is unknown. Thus,

\(\mu_1 = \frac{1/36}{1/36 + 15/64}(50) + \frac{15/64}{1/36 + 15/64}(45) \quad (45)\)
\(= 0.106(50) + 0.894(45)\)
\(= 45.53.\)

\(\frac{1}{\sigma_1^2} = \frac{1}{36} + \frac{15}{64}\)
\(= 0.2622,\)

which results in a variance of \(\sigma_1^2 = 3.8146 = 1.953^2\). Her updated belief about \(\mu\) is \(\mu | x_1, x_2, \dots, x_{15} \sim N(45.53, 1.953^2)\). In this example, the observed mean receives more weight in determining \(\mu_1\). The prior and posterior are shown in Figure 10.7. A 95% credible interval for \(\mu\) can be obtained by finding the 0.025 and 0.975 quantiles of \(N(45.53, 1.953^2)\): the probability that the true \(\mu\) lies in the interval (41.70, 49.36) is 0.95. \(\square\)

# Remark

+   • The noninformative prior for the normal distribution is \(\pi(\theta) = 1\) for all \(\theta\) (an improper prior).

+   • The case of normal distributions with unknown \(\sigma^2\) is more complicated; the conjugate family has inverse gamma distributions for \(\sigma^2\) (i.e., where the precision \(1/\sigma^2\) has a gamma distribution). This is beyond the scope of this book; we

![](bbox=[0.3, 0.6, 0.7, 0.85])

**FIGURE 10.7** Prior \(N(50, 6^2)\) and posterior \(N(45.53, 1.953^2)\) distributions of \(\mu\). The observed mean \(\bar{x} = 45\) has more weight in determining the mean of the posterior distribution than does the prior mean.