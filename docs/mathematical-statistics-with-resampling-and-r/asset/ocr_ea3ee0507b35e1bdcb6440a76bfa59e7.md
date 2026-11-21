being tested. If the current posterior distribution for each \(\theta_j\) (for arm \(j\)) has a beta distribution with parameters \((\alpha_j + x_j, \beta_j + n_j - x_j)\) and the results from different arms are independent, then a simple simulation using values randomly generated from the posterior distributions can estimate that probability.

For another example, suppose a content publisher (a web site owner) is testing six versions of her home page (arms), and the numbers of impressions (visitors) on each arm and corresponding successes (e.g., purchases or donations) to date are the following:

| n | 1874 | 1867 | 1871 | 1868 | 1875 | 1875 |
|---|---|---|---|---|---|---|
| X | 52 | 41 | 55 | 49 | 39 | 39 |

(This is artificial data, motivated by GWO.) To estimate the probability that each arm is best, using prior consisting of independent noninformative beta priors, we use the following code:

```
R Note:
n <- c(1874, 1867, 1871, 1868, 1875, 1875)
X <- c(52, 41, 55, 49, 39, 39)
alpha <- - X # vector of posterior parameters
beta <- - n - X # vector of posterior parameters
N <- 10^5
theta <- matrix(0, nrow = N, ncol = 6)
theta <- - in 1:6
{
theta[, j] <- rbeta(N, alpha[j], beta[j])
}
probBest <- numeric(6) # vector for results
best <- apply(theta, 1, max) # maximum of each row
for (j in 1:6)
{
probBest[j] <- mean(theta[, j] == best)
}
The vector probBest contains the probabilities of each of the six arms being best.
> probBest
[1] 0.29254 0.02027 0.49754 0.17027 0.00975 0.00963
These commands reproduce Figure 10.8.
plot(theta[1:10^4, 1], theta[1:10^4, 3], pch = ".*")
abline(0, 1)
text(.037, .042, substitute(theta[3] > theta[1]))
text(.042, .037, substitute(theta[3] > theta[1]))
```