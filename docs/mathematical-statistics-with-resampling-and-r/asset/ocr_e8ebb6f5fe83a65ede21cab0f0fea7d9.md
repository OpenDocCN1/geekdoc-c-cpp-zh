Now, a tedious algebraic calculation involving multiplying out the products in the exponents, collecting like terms, and then completing the square results in the posterior density simplifying to

$p(\mu | x_1, x_2, \dots, x_n) \propto \exp \left[ - \frac{(\mu - \mu_1)^2}{2\sigma_1^2} \right],$ (10.12)

where $\mu_1$ and $\sigma_1^2$ are given in Equations 10.13 and 10.14. Thus, the posterior distribution of $\mu$ is normal, $N(\mu_1, \sigma_1^2)$.

# NORMAL DATA, NORMAL PRIOR

Let $x_1, x_2, \dots, x_n \sim N(\mu, \sigma^2)$, where $\mu$ is unknown, but $\sigma^2$ is known. Let $\bar{x}$ denote the sample mean.

If the prior distribution of $\mu$ is $N(\mu_0, \sigma_0^2)$, then the posterior distribution of $\mu$ is

$\mu | x_1, x_2, \dots, x_n \sim N(\mu_1, \sigma_1^2),$

where

$\mu_1 = \frac{1/\sigma_0^2}{(1/\sigma_0^2 + n/\sigma^2)} \mu_0 + \frac{n/\sigma^2}{(1/\sigma_0^2 + n/\sigma^2)} \bar{x}$ (10.13)

and

$\frac{1}{\sigma_1^2} = \frac{1}{\sigma_0^2} + \frac{n}{\sigma^2}.$ (10.14)

The updated mean $\mu_1$ is a weighted average of the prior mean and the observed data.

Definition 10.1 The reciprocal of the variance, $1/\sigma^2$, is called the *precision* for a normal distribution.

You can think of precision as information. The information of the posterior is the sum of the information provided by the prior and the data. Furthermore, the updated mean $\mu_1$ is a weighted average, with weights proportional to the information provided by the prior and the data.

Example 10.4 A marine biologist is investigating a species of trout in a certain area of California. She assumes that the lengths of these fish are normally distributed with mean $\mu$ (cm) and variance $8^2$. She obtains a random sample of 15 fish and records their lengths, $x_1, x_2, \dots, x_{15} \sim N(\mu, 8^2)$. Based on her knowledge of this species at other locations, she assumes that the prior distribution is $\mu \sim N(50, 6^2)$. Suppose the mean of this random sample is $\bar{x} = 45$.