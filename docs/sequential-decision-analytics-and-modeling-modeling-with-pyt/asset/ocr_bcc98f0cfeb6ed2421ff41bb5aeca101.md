# Problem solving questions

**2.5 —** Using the prices in Table 2.2, use the policy that you will sell when the price falls below $44.00. Compute the objective function \(\bar{F}(o^n)\) for \(n = 1, \dots, 10\). Compute the average selling price and its variance.

**2.6 —** The questions below walk you through the steps of modeling the selling of an asset (say, a single share of a stock).

+   **a)** Assume that you are simulating your prices using data from a mathematical model given by

```
\(p_{t+1} = \eta_0 p_t + \eta_1 p_{t-1} + \varepsilon_{t+1}, \quad (2.25)\)
```

where \(\varepsilon \sim N(0, \delta^2)\).

We do not know the value of \(\eta = (\eta_0, \eta_1)\), but our belief about the true value of \(\eta\) is that it is multivariate normal, with \(\eta \sim MVN(\bar{\eta}, \Sigma)\) where

```
\(\bar{\eta}_t = \begin{bmatrix} .7 \\ .3 \end{bmatrix}.\)
```

Assume that the covariance matrix \(\Sigma_t\) is given by

```
\(\Sigma_t = \begin{bmatrix} (.2)^2 & (.05)^2 \\ (.05)^2 & (.1)^2 \end{bmatrix}.\)
```

where \(\Sigma_{ij} = Cov(\eta_i, \eta_j)\) for \(i, j \in (0, 1)\). Assume that at time \(t\), \(p_t = 20, p_{t-1} = 24\) and we observe \(p_{t+1} = 18.2\).

Using the equations in Section 2.6.2, what is the updated estimates of \(\bar{\eta}_{t+1}\) and \(\Sigma_{t+1}\)? Give the updating equation and compute \(\bar{\eta}_{t+1}\) and \(\Sigma_{t+1}\) numerically.

+   **b)** What is the state variable for this problem? Give the list of variables. Note that you may have to add variables as you progress through the exercise (you do not have all the information at this point). Make sure you include all information you need to update \(\bar{\eta}_{t+1}\) from \(\bar{\eta}_t\). How many dimensions does your state variable have (this is the same as asking how many variables are in \(S_t\)).