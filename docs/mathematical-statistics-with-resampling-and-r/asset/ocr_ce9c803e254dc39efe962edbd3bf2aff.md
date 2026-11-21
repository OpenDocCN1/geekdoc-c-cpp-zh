impossible for the probability $\theta$ to be 0.45 or any other value between 0.4 and 0.5, for example. That is just wrong.

To avoid this, we need to use a continuous prior distribution. Instead of writing $P(\theta)$, we will write $\pi(\theta)$, where $\pi$ is some density (or an improper prior), and write $p(\theta \mid X)$ for the posterior density.

For the data, we will work with the binomial model $X \sim \text{Binom}(n, \theta)$, so the likelihood is

P(X = x \mid \theta) = \binom{n}{x} \theta^x (1-\theta)^{n-x} \propto \theta^x (1-\theta)^{n-x}.

Then the density for the posterior distribution is

p(\theta \mid X = x) \propto \pi(\theta) \times \theta^x(1-\theta)^{n-x}. (10.6)

To get rid of the $\propto$ and have an exact formula, we need to divide by the integral of the product of the prior and likelihood

p(\theta \mid X = x) = \frac{\pi(\theta) \times \theta^x(1-\theta)^{n-x}}{\int_0^1 \pi(\theta) \times \theta^x(1-\theta)^{n-x} \, d\theta}.

a continuous analog of Equation 10.5. Depending on what we choose for $\pi(\theta)$, this integral can get nasty. However, it is relatively simple if $\pi(\theta) \propto \theta^c(1-\theta)^d$ for some constants $c$ and $d$. In this case, we can combine terms to obtain $p(\theta \mid x) \propto \theta^{x+c}(1-\theta)^{n-x+d}$. There is one family of distributions with that form, the beta distributions (see Section B.12). Some examples of the densities corresponding to different values of the parameters are shown in Figure 10.3. This is a flexible family of distributions, able to accommodate not only expected values—the prior $\text{E}[\theta]$ estimates of your overall chance of winning—but also levels of uncertainty.

![](bbox=[0.25, 0.64, 0.75, 0.86])

FIGURE 10.3 Beta($\alpha, \beta$) with different $\alpha$'s and $\beta$'s.