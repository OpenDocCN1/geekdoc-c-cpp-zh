# ONE SAMPLE MEANS T TEST

Let $X_1, X_2, \dots, X_n$ be a random sample from a normal distribution with unknown $\mu$ and $\sigma$. Let $\bar{X}$ and $S$ denote the sample mean and the standard deviation. To test $H_0: \mu = \mu_0$ versus $H_a: \mu \neq \mu_0$, we form the $t$ test statistic $T = \frac{\bar{X} - \mu_0}{S/\sqrt{n}}$. Under the null hypothesis, $T$ has a $t$ distribution with $(n-1)$ degrees of freedom. The $P$-value is the probability that chance alone would produce a test statistic as extreme as or more extreme than the observed value $t = (\bar{x} - \mu_0)/(s/\sqrt{n})$, if the null hypothesis is true.

**Example 8.2** The coffee vending machine at work dispenses 7 ounces of coffee in paper cups. The staff suspects that the machine is under-filling the cups. From a sample of $n = 15$ cups, they compute a mean of 6.6 ounces and a standard deviation of 0.8 ounces. Does this evidence support their suspicions? Assume that the coffee amounts dispensed by the machine are normally distributed.

*Solution* Let $\mu$ denote the true amount of coffee dispensed by the machine. We test $H_0: \mu = 7$ versus $H_a: \mu < 7$. We assume the null hypothesis is true, so the amount of coffee dispensed follows a normal distribution with mean 7 and an unknown standard deviation. The test statistic is $t = (6.6 - 7.0)/(0.8/\sqrt{15}) = -1.9365$. We compare this to a $t$ distribution with 14 degrees of freedom and find a $P$ value of $P(t \le -1.9365) = 0.0366$. Thus, we conclude that the vending machine is under-filling the cups.

We consider another one-population setting, where the parameter of interest is now a proportion rather than a mean.

**Example 8.3** About 13% of the population is left-handed. A biologist suspects that the scientific community is not like the general population in terms of handedness. He queries 200 scientists and finds that 36, or 18%, are left-handed. Does this evidence support the biologist's theory?

*Solution* Let $p$ denote the true proportion of left-handed scientists. Then $H_0: p = 0.13$ versus $H_a: p \neq 0.13$.

To calculate the $P$-value, we assume the null hypothesis is true. Then $X$, the number of left-handed scientists, is a binomial random variable, $X \sim \text{Binom}(200, 0.13)$. How unusual is it to get 36 or more left-handers in a sample of size 200? The one-sided $P$-value is