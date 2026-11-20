![](bbox=[0.36, 0.08, 0.63, 0.22])

Figure 1: The inner product of two vectors is the projection of one onto the line spanned by the other.

![](bbox=[0.3, 0.28, 0.7, 0.46])

Figure 2: The probability density function for the standard Gaussian distribution (with mean 0 and variance 1).

# 4.2 Review: Gaussian Distributions

We briefly recall some properties of Gaussian (a.k.a. normal) distributions that are useful for us. Recall the basic shape of the distribution (Figure [2]). The distribution is symmetric around its mean $\mu$. Roughly 68% of its mass is assigned to points that are within one standard deviation $\sigma$ of its mean. Recall that, for any distribution, the square $\sigma^2$ of the standard deviation is the variance. A Gaussian distribution is completely and uniquely defined by the values of its mean $\mu$ and variance $\sigma^2$. The standard Gaussian is the special case where $\mu = 0$ and $\sigma = 1$[3]

We’re designing our own dimensionality reduction subroutine, and can choose the random coefficients $r_i$ however we want. Why use Gaussians? The nice property we’ll exploit here is their closure under addition. Formally, suppose $X_1$ and $X_2$ are independent random variables with normal distributions $N(\mu_1, \sigma_1^2)$ and $N(\mu_2, \sigma_2^2)$, respectively. Then, the random variable $X_1 + X_2$ has the normal distribution $N(\mu_1 + \mu_2, \sigma_1^2 + \sigma_2^2)$[3]

Note that you shouldn’t be impressed that the mean of $X_1 + X_2$ equals the sum of the means of $X_1$ and $X_2$ — by linearity of expectation, this is true for *any* pair of random

2Perhaps you’ve previously been tortured by the density function $\frac{1}{\sqrt{2\pi}}e^{-x^2/2}$; we won’t need this here.

3The proof is a few lines of crunching integrals, and can be found in any decent statistics textbook.