the posterior distribution is equal to:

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

# 17.6 RESAMPLING

# 17.6.1 Resampling the Efficient Frontier

Michaud [138] [137] proposed a resampling approach to overcome many of the inherent issues in mean-variance optimization, in particular those related to estimation error. The idea is that while mean-variance optimization relies on point estimates for expected returns and covariance terms, they are each estimated with a great deal of error. As we saw, this is particularly problematic for expected return estimates, where our confidence intervals tend to be surprisingly wide. The underlying optimization then uses those point estimates to generate a portfolio that may not be robust to small changes in the inputs. In short, optimization may be too precise a tool for the inputs we are able to provide.
Resampling methods were proposed as a means of overcoming some of these issues. The overarching idea is that the historical data that we observe, which we generally