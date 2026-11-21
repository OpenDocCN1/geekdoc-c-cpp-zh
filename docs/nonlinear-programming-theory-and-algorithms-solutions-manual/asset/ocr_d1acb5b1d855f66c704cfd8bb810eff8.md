P(Z \ge \frac{p+5-150}{7}) \le 0.01,

where $Z$ is a standard normal random variable. From tables of the standard normal distribution we have $P(Z \ge 2.3267) = 0.01$. Thus, we want $\frac{p-145}{7} \ge 2.3267$, or that the chance constraint is equivalent to $p \ge 161.2869$.

# 1.13 We need to find a positive number $K$ that minimizes the expected total cost.

The expected total cost is $\alpha(1-p)P(\bar{x} \le K | \mu = \mu_2) + \beta p P(\bar{x} > K | \mu = \mu_1)$. Therefore, the mathematical programming problem can be formulated as follows:

Minimize $\alpha(1-p) \int_0^K f(\bar{x} | \mu_2) d\bar{x} + \beta p \int_K^\infty f(\bar{x} | \mu_1) d\bar{x}$
subject to $K \ge 0$.

If the conditional distribution functions $F(\bar{x} | \mu_2)$ and $F(\bar{x} | \mu_1)$ are known, then the objective function is simply $\alpha(1-p)F(K | \mu_2) + \beta p(1 - F(K | \mu_1))$.