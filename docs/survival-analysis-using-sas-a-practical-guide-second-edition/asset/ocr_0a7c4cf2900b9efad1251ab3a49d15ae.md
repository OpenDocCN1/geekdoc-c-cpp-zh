It is this cancellation of the $\lambda$s that makes it possible to estimate the $\beta$ coefficients without having to specify the baseline hazard function. Of course, the $\lambda$s also cancel for all the other terms in the partial likelihood.

Earlier I remarked that the partial likelihood depends only on the order of the event times, not on their exact values. You can easily see this by considering each of the $L_i$ terms. Although the first death occurred in month 5, $L_1$ would be exactly the same if it had occurred at any time from 0 up to (but not including) 8, the month of the second event. Similarly, $L_2$ would have been the same if the second death had occurred any time greater than 5 and less than 10 (the month of the third death).

A general expression for the partial likelihood for data with time-invariant covariates from a proportional hazards model is

```
PL = \prod_{j=1}^n \left( \frac{e^{\mathbf{x}_j \boldsymbol{\beta}}}{\sum_{j=1}^n Y_{ij} e^{\mathbf{x}_j \boldsymbol{\beta}}} \right)^{\delta_i}
```

where $Y_{ij} = 1$ if $t_j \ge t_i$ and $Y_{ij} = 0$ if $t_j < t_i$. (The Ys are just a convenient mechanism for excluding from the denominator those individuals who have already experienced the event and are, thus, not part of the risk set.) Although this expression has the product taken over all individuals rather than over all events (as in equation [5.4]), the terms corresponding to censored observations are effectively excluded because $\delta_i = 0$ for those cases. This expression is not valid for tied event times, but it does allow for ties between one event time and one or more censoring times.

Once the partial likelihood is constructed, you can maximize it with respect to $\beta$ just like an ordinary likelihood function. As usual, it's convenient to maximize the logarithm of the likelihood, which is

```
\log PL = \sum_{i=1}^n \delta_i \left[ \mathbf{x}_i \boldsymbol{\beta} - \log \sum_{j=1}^n Y_{ij} e^{\mathbf{x}_j \boldsymbol{\beta}} \right]
```

Most partial likelihood programs use some version of the Newton-Raphson algorithm to maximize this function with respect to $\beta$. For details, see Chapter 4 (in the Maximum Likelihood Estimation: Mathematics section).

# **Mathematics section.**

As with PROC LIFEREG, there will occasionally be times when the Newton-Raphson algorithm does not converge. A message in the OUTPUT window will say WARNING: The information matrix is not positive definite and thus the convergence is questionable. Unfortunately, PROC PHREG's convergence criterion sometimes makes it look as though the algorithm has converged when, in fact, true convergence is not possible. This problem typically arises when one of the