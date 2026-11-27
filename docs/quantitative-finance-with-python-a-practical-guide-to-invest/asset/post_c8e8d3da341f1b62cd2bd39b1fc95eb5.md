
- Ω: A diagonal covariance matrix of the views with the diagonal elements representing the variance of each view.

In the Black-Litterman model, we create a posterior distribution that relies on a matrix, P of view portfolios, a vector, Q of view expected returns, and a matrix Ω that incorporates uncertainty of each view. It also relies on the equilibrium expected returns, $R_{implied}$ derived earlier from a set of market cap weights, and uncertainty in these equilibrium returns.

## 17.5.4 The Black-Litterman Model

In Black-Litterman model [29] [195], we combine the view structure discussed in 17.5.3 with a prior distribution defined by the market implied returns discussed in 17.5.1. In this approach, we assume that both the views and prior distribution are normally distributed, and we use Bayes' rule to blend these two distributions together into a single, posterior distribution. It should be emphasized that the prior and view in this context are distributions rather than point estimates. This means that, for example, the market cap weighted implied returns will be the mean of the prior distribution, however, there will be uncertainty around that as well. This is true for the subjective views as well, as we saw from the presence of a covariance matrix in their formulation.

Returning to Bayes' rule in (17.72), our prior distribution, which is defined by the implied returns, will be denoted P(A), and our observations, or views given this prior will be P(B|A). P(B) is a normalizing constant. Importantly, it is not a function of our model parameters and therefore has no impact on our solution and can be ignored. Lastly, P(A|B) is the posterior distribution that we are seeking.

The first component, the prior distribution, P(A), can be expressed as:

```
$P(A) \sim N(R_{implied}, \tau\Sigma)$ (17.74)
```

where $\tau$ is a scaling constant of the covariance matrix $\Sigma$ which is the empirical covariance matrix. $R_{implied}$ are the implied returns extracted in 17.5.1. Said differently, we assume that our prior is normally distributed and has means matching the implied returns. We further assume that its covariance is proportional to the historical covariance matrix, and define the exogenous constant $\tau$ to scale up or down this matrix.

The second component, the view distribution of the underlying assets, P(B|A), can be expressed as:

```
$P(B|A) \sim N(P^T Q, P^T \Omega P)$ (17.75)
```

where P, Q and $\Omega$ are all as defined in 17.5.3.

The posterior distribution, P(A|B) is then the product of P(A) and P(B|A). Under the assumption that each distribution is normal, it can then be shown that the posterior distribution is equal to:

```
P(A|B) ~ N(E[R], var(R)) (17.76)
E[R] = [(τΣ)^-1 + (P^T Ω^-1 P)]^-1 [(τΣ)^-1 R_implied + P^T Ω^-1 Q]
var(R) = [(τΣ)^-1 + (P^T Ω^-1 P)]^-1
```

where P(A|B) defines the posterior distribution. It should be emphasized that this posterior distribution is the distribution of returns that incorporates both the equilibrium implied returns and the investor views. The updated set of expected returns, E[R] can then be leveraged in a mean-variance optimization, in conjunction with an updated covariance matrix that reflects the uncertainty in the distribution of returns. These quantities, and more generally the posterior distribution can then be used to solve the relevant mean-variance optimization problem of our choice. For example, the unconstrained mean-variance problem could be written as:

```
w = 1/λ Σ̂^-1 E[R] (17.77)
Σ̂ = Σ + var(R) (17.78)
```

where w is the set of optimal weights in a Black-Litterman framework, λ as always is a risk-aversion parameter and E[R] and Σ̂ are the updated expected return and covariance matrices, respectively.

The appeal of Black-Litterman is two-fold. First, it bridges the gap between subjective views and a quantitative mean-variance framework. Secondly, the inclusion of implied returns as a prior has a stabilizing effect on the numerical solution to the problem, leading to results that are more stable over time. The Black-Litterman model is only one example of applying Bayesian methods in the context of portfolio optimization and more generally, portfolio management. Readers interested in more detailed treatment of these additional methods should see [112].

## 17.6 RESAMPLING

### 17.6.1 Resampling the Efficient Frontier

Michaud [138] [137] proposed a resampling approach to overcome many of the inherent issues in mean-variance optimization, in particular those related to estimation error. The idea is that while mean-variance optimization relies on point estimates for expected returns and covariance terms, they are each estimated with a great deal of error. As we saw, this is particularly problematic for expected return estimates, where our confidence intervals tend to be surprisingly wide. The underlying optimization then uses those point estimates to generate a portfolio that may not be robust to small changes in the inputs. In short, optimization may be too precise a tool for the inputs we are able to provide.

Resampling methods were proposed as a means of overcoming some of these issues. The overarching idea is that the historical data that we observe, which we generally use to create our return and covariance estimates, is simply a single realization from a broader, unobserved distribution. If we treat it as such, then we can try to repeatedly sample from this broader distribution to get a new efficient frontier. In other words, we resample from this distribution, and obtain an efficient frontier along each sample. We then average the weights across the sampled frontiers to obtain a new, resampled efficient frontier.

In the following list, we detail the steps that would need to be included in a resampling algorithm:

- Generate a resampled path that is defined by expected returns \(\hat{\mu}_i\) and a covariance matrix \(\hat{\Sigma}_i\) for the underlying assets. These resampled paths can be generated using bootstrapping\(^{10}\) or by making assumptions about the joint distribution of the returns of the assets. For example we could assume that the returns are jointly normal, with means and covariances equal to what we observe historically. In this case, each resampled path would require a simulation from a multi-variate normal distribution\(^{11}\).

- Generate an efficient frontier for each resampled path i using \(\hat{\mu}_i\) and \(\hat{\Sigma}_i\). In this step standard mean-variance techniques are used to generate the efficient frontier. For example, we might use (17.22) or (17.33).

- Calculate the final, resampled efficient frontier as the average of the weights of the efficient frontiers along each resampled path.

There is some evidence that using a resampled efficient frontier leads to a more robust solution that is less sensitive to the input data and has more stable weights over time. This, coupled with its conceptual simplicity, make resampling an attractive algorithm to leverage in practice. In the next section, we detail how the code for a resampling algorithm would work, and then proceed to show how it works in practice.

### 17.6.2 Resampling in Practice: Comparison to a Mean-Variance Efficient Frontier

In this section we leverage the resampling coding example in the supplementary repository to generate a resampled efficient frontier for sector ETF portfolios and compare this to the standard efficient frontier as defined in 17.2.5, which is displayed in the following chart:

![](img/4b80eed2aec45e14a32c7bb728dac10f_528_0.png)

It should be noted that to perform this analysis we began by computing the efficient frontier in the standard manner. We then calculated a corresponding resampled efficient frontier, and then calculated the mean and volatility of the resampled efficient frontier using the actual historical data that we observed. As a result, we observe that the resampled efficient frontier is inside the original efficient frontier, but that it is quite close. One way to think about this is that the original efficient frontier, if properly constructed, defines the best possible portfolios for the historical dataset. As the resampled efficient frontier deviates from these best possible portfolios, it will be inside the original efficient frontier by construction. However, the fact that it is able to stay close to the original efficient frontier is encouraging. It means that, when using the resampling approach we are able to get a portfolio that is only marginally worse should the historical data repeat, however, is more robust to different potential futures outcomes as it was stressed under a set of simulated paths. This makes resampling a more robust approach in practice as a means of incorporating potential estimation error.

## 17.7 DOWNSIDE RISK BASED OPTIMIZATION

Mean-variance techniques are still the most commonly applied portfolio construction algorithms, and arise naturally under certain sets of assumptions. For example, when the underlying distribution of returns is assumed to be Gaussian, then only the first two moments will be relevant as the normal distribution is described entirely by its mean and variance. In spite of this, recently research has been dedicated to extending these techniques to incorporate higher moments of the distribution [39]. There are many approaches to incorporating higher moments of returns distribution, most notably skewness and kurtosis, into our utility and optimization framework. In this section we discuss two such approaches, which are based on the popular risk measures value at risk and conditional value at risk. In reality, we are
