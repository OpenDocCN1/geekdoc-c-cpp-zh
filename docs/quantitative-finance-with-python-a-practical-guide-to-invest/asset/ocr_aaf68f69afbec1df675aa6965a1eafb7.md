our optimization we might get substantially different results. Against this backdrop, calibration becomes a hybrid of art and science and quants solving these problems need to know how to formulate the problem as robustly as possible, and be aware of potential challenges.

# ## 9.6.1 Optimization Formulation

Generally speaking, the optimization problem that we formulate will be to minimize the distance between market and model data. A natural way to do this would be to minimize the squared distance between market and model data:

```
$$\bar{p}_{min} = \text{argmin}_{\bar{p}} \left\{ \sum_{\tau, K} \omega_{\tau, K} (\hat{c}(\tau, K, \bar{p}) - c_{\tau, K})^2 \right\}$$ (9.99)
```

where $\bar{p}$ is the set of parameters that correspond to the chosen SDE, $\omega_{\tau, K}$ is the weight we place on each calibration instrument and $c_{\tau, K}$ and $\hat{c}(\tau, K, \bar{p})$ are the market and model prices of each calibration instrument, respectively. For example, in the case of Heston, $\bar{p} = [\kappa, \theta, \rho, \psi, \sigma_0]$ as we saw in chapter 8.

The optimization techniques that we learned in the last section provide us with the tools for solving these types of calibration problems. However, we know from theory that to solve this type of problem we would look for a solution that matches the first and second-order conditions, and would ideally like the objective function to be formulated as a convex function. It should be emphasized, however, that the model prices, $\hat{c}(\tau, K, \bar{p})$ are complex functions of the underlying model parameters. In the case of the Heston model, $\hat{c}(\tau, K, \bar{p})$ will involve a fast Fourier transform and many calls to the complicated characteristic function defined in chapter 8. As a result, solving this problem analytically will be impossible and we will instead have to rely on iterative techniques using pre-built optimization packages. Python has multiple such packages, including scipy and cvxpy.

Depending on the calibration problem we are solving, we may choose to place equal weight in each of the underlying instruments. In other cases, we may choose to place additional weight on options that are closer to the at-the-money strike. Or maybe we are very concerned about calibrating the tail behavior and actually want to place more weight on out-of-the-money options. In other cases, we may choose to determine the weight based on our confidence in the underlying quote, for example by examining the bid-offer spread or weighting the options by their trading volume. In the formulation above we can accomplish this by modifying $\omega_{\tau, K}$.

In many cases we may also choose to place zero weight in options that are in-the-money, as they tend to trade like the underlying and have less information on the volatility surface, and also place zero weight on instruments with one-sided quotes$^{16}$.