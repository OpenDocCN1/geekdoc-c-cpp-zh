
| Equation | (8.82) | | (8.83) | | (8.84) | |
|---|---|---|---|---|---|---|---|
| # of assets N = | 2 | | 3 | | 4 | |
| Payoff dimension n = | 2 | | 3 | | 4 | |
| # of observation times M = | 1 | | 1 | | 1 | |
| Exercise dimension m = | 1 | | 1 | | 1 | |
| Asset index mapping i(i) = | (2 4) | | (1 4 5) | | (1 2 4 5) | |
| Time index mapping k(k) = | 1 | | 1 | | 1 | |
| | V(1) | V(2) | V(1) | V(2) | V(1) | V(2) |
| Payoff powers \alpha | (1 1) | (0 0) | (1 1 - 1) | (0 0 0) | (1 1 1 0) | (1 0 1 - 1) |
| Sign matrix S | 1 | 1 | 1 | 1 | 1 | 1 |
| Indicator powers A | (1 1) | (1 1) | (1 1 - 1) | (1 1 - 1) | (0 1 0 1) | (0 1 0 1) |
| Thresholds a | D_{X_s}(T_1, T)K | D_{X_s}(T_1, T_1)K | K | K | D_{X_s}(T_1, T)K | D_{X_s}(T_1, T_1)K |
| Price | (V(1) - D_{X_s}(T_1, T)K V(2)) / D_{X_s}(T_1, T) | | V(1) - K V(2) | | (V(1) - D_{X_s}(T_1, T)K V(2)) / D_{X_s}(T_1, T) |

Table 8.1 M-Binary inputs to calculate the prices for the specifications (8.82) to (8.84).

| Equation | (8.85) | | (8.86) | | (8.87) | | (8.88) | |
|---|---|---|---|---|---|---|---|---|---|
| # of assets N = | 1 | | 4 | | 2 | | 2 | |
| Payoff dimension n = | 1 | | 4 | | 2 | | 2 | |
| # of observation times M = | 1 | | 1 | | 1 | | 1 | |
| Exercise dimension m = | 1 | | 1 | | 1 | | 1 | |
| Asset index mapping T(i) = | 6 | | (1 4 5 7) | | (3 5) | | (8 9) | |
| Time index mapping K(k) = | 1 | | 1 | | 1 | | 1 | |
| | V^(1) | V^(2) | V^(1) | V^(2) | V^(1) | V^(2) | V^(1) | V^(2) |
| Payoff powers \alpha | 1 | 0 | (1 1 - 1 1) | (1 1 - 1 0) | (1 1) | (0 0) | (1 - 1) | (1 0) |
| Sign matrix S | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| Indicator powers A | 1 | 1 | (0 0 0 1) | (0 0 0 1) | (1 1) | (1 1) | (0 - 1) | (0 - 1) |
| Thresholds a | K | K | K | K | D_{X_i}(T_i, T) K | D_{X_i}(T_i, T) K | (1 + \delta) K | (1 + \delta) K |
| Price | V^(1) - K V^(2) | | V^(1) - \bar{K} V^(2) | | \frac{X_0(V^{(1)} - D_{X_i}(T_i, T) K V^{(2)})}{D_{X_i}(T_i, T)} | | X_0(V^{(1)} - (1 + \delta) K V^{(2)}) |

Table 8.2 M-Binary inputs to calculate the prices for the specifications (8.85) to (8.88).

variables (e.g. bonds, interest rates, exchange rates, equity prices) can be calculated explicitly. However, the distribution of the continuously compounded savings account (which serves as the numeraire of what is commonly taken to be the risk-neutral measure under which the simulation is conducted) is not Markovian in the state variables. Therefore, the simulation is instead conducted under the *discrete rolling spot measure*, the numeraire for which consists of a strategy of rolling over an investment into a zero coupon bond maturing at the next date in the simulation time line.$^{13}$ In this case, the use of explicit solutions eliminates all discretisation bias, i.e. the distribution of rates for a time, say, 10 years from now, is correct whether we have a single 10 year time step in the simulation, or 1000 time steps of 0.01 years each. Note that as the time step length goes to zero, the discrete rolling spot measure approaches the continuous rolling spot measure.

## 8.6.1 Simulation of interest rate dynamics in a single currency

Denote by $t_i, 0 \le i \le M$, the points along the time line for which we want to simulate the interest rate dynamics. The simulation proceeds as follows: For each time step,

- 1. Generate the state variable increments under the discrete rolling spot measure.
- 2. Propagate the state variables.
- 3. Propagate the numeraire process.

### Step 1: State variable increments

By definition of the discrete rolling spot measure, the conditional distribution of $z_j(t_{i+1})$ given $z_j(t_i)$ under this measure corresponds to the conditional distribution under the time $t_{i+1}$ forward measure. From (8.50), the state variable increments

```
$\Delta z_j(t_i) = z_j(t_{i+1}) - z_j(t_i)$ (8.103)
```

have the distribution

```
$\Delta z_j(t_i) \overset{P_{t_{i+1}}}{\sim} \mathcal{N} \left( \int_{t_i}^{t_{i+1}} \frac{\nu_j^2(u)}{a_j} e^{a_j u} du, \int_{t_i}^{t_{i+1}} \nu_j^2(u) e^{2a_j u} du \right)$ (8.104)
```

i.e. we can simulate the $\Delta z_j(t_i)$ as independent, normally distributed random variables with mean and variance as given in (8.104).

13 By adding a further state variable, the continuously compounded savings account could also be simulated explicitly. However, this increases the computational overhead for no practical gain.

### Step 2: Propagate the state variables

Given \(\Delta z_j(t_i)\) and \(z_j(t_i)\), we can calculate \(z_j(t_{i+1})\) using (8.103).

### Step 3: Propagate the numeraire process

The value at time \(t_i\) of the discrete rollover account is given by

```
\(A(t_i) = \prod_{k=1}^i B(t_{k-1}, t_k)^{-1}\) (8.105)
```

Thus, to propagate the numeraire process from time \(t_i\) to \(t_{i+1}\), we have

```
\(A(t_{i+1}) = \frac{A(t_i)}{B(t_i, t_{i+1})} = \frac{A(t_i)}{\mathcal{A}(t_i, t_{i+1})} e^{\mathcal{B}(t_i, t_{i+1}) \cdot x(t_i)}\) (8.106)
```

with the deterministic functions \(\mathcal{A}\) and \(\mathcal{B}\) given by (8.24) and (8.25). Note that \(\mathcal{B}(t_i, t_{i+1}) z(t_i)\) is to be interpreted as the sum product between two vectors.

## 8.6.2 Joint simulation in several currencies

In a joint simulation in several currencies, all dynamics must be simulated under one chosen probability measure. We choose this measure to be the domestic discrete rolling spot measure. Thus, in general, we need the dynamics of the foreign state variables \(\bar{z}_j(t)\) under domestic forward measures. Analogously to the domestic case, we have

```
\(d\bar{z}_j(t) = \bar{\nu}_j(t) e^{\bar{\alpha}_j t} dW_\mathbb{P}^{(j)}(t)\) (8.107)
```

Applying (8.62) and (8.63), this becomes

```
\(\begin{aligned} d\bar{z}_j(t) &= \bar{\nu}_j(t) e^{\bar{\alpha}_j t} dW_\mathbb{P}^{(j)}(t) - \bar{\nu}_j(t) e^{\bar{\alpha}_j t} \sigma_X^{(j)}(t) dt \\ &= \bar{\nu}_j(t) e^{\bar{\alpha}_j t} dW_\mathbb{T}^{(j)}(t) + \frac{\bar{\nu}_j(t) u_j}{a_j} e^{\bar{\alpha}_j t} \left( e^{-a_j(T_i - t)} - 1 \right) dt - \bar{\nu}_j(t) e^{\bar{\alpha}_j t} \sigma_X^{(j)}(t) dt \end{aligned}\) (8.108)
```

so for the foreign state variable increments we have the distribution

```
\(\Delta \bar{z}_j(t_i) \stackrel{\mathbf{P}_{t_{i+1}}}{\sim} \mathcal{N} \left( \int_{t_i}^{t_{i+1}} \bar{\nu}_j(u) e^{\bar{\alpha}_j u} \left( \frac{\nu_j(u)}{a_j} \left( e^{-a_j(t_{i+1}-u)} - 1 \right) - \sigma_X^{(j)}(u) \right) du, \int_{t_i}^{t_{i+1}} \bar{\nu}_j^2(u) e^{2\bar{\alpha}_j u} du \right)\) (8.109)
```

However, since the same \(j\)-th component of the driving Brownian motion determines the evolution of \(\Delta \bar{z}_j(t_i)\) and \(\Delta z_j(t_i)\), these two random variables are correlated. To determine the correlation coefficient, note first that

\(\text{Var}[\Delta z_j(t_i) + \Delta \bar{z}_j(t_i)] = \text{Var}[\Delta z_j(t_i)] + \text{Var}[\Delta \bar{z}_j(t_i)] + 2\text{Corr}[\Delta z_j(t_i), \Delta \bar{z}_j(t_i)] \sqrt{\text{Var}[\Delta z_j(t_i)]\text{Var}[\Delta \bar{z}_j(t_i)]}\) (8.110)

By Itô's Lemma and the properties of stochastic integrals, it further holds that

\(\text{Var}[\Delta z_j(t_i) + \Delta \bar{z}_j(t_i)] = \int_{t_i}^{t_{i+1}} (\nu_j(u)e^{\alpha \cdot u} + \bar{\nu}_j(u)e^{\bar{\alpha} \cdot u})^2 du\) (8.111)

allowing us to solve (8.110) for \(\text{Corr}[\Delta z_j(t_i), \Delta \bar{z}_j(t_i)]\).

The terminal forward exchange rate \(X(t)\bar{B}(t, \overline{T})/B(t, \overline{T})\) is a martingale under the terminal forward measure, i.e.

\(\frac{X(t)\bar{B}(t, \overline{T})}{B(t, \overline{T})} = \frac{X(0)\bar{B}(0, \overline{T})}{B(0, \overline{T})} \exp \left\{ \int_0^t (\sigma_X(u) + \bar{\sigma}_B(u, \overline{T}) - \sigma_B(u, \overline{T})) dW_{\mathbf{T}}(u) - \frac{1}{2} \int_0^t (\sigma_X(u) + \bar{\sigma}_B(u, \overline{T}) - \sigma_B(u, \overline{T}))^2 du \right\}\) (8.112)

Define the state variable \(x\) for the terminal forward exchange rate as

\(x(t) := \int_0^t (\sigma_X(u) + \bar{\sigma}_B(u, \overline{T}) - \sigma_B(u, \overline{T})) dW_{\mathbf{T}}(u) - \frac{1}{2} \int_0^t (\sigma_X(u) + \bar{\sigma}_B(u, \overline{T}) - \sigma_B(u, \overline{T}))^2 du\) (8.113)

Then the state variable increment from time \(t_i\) to time \(t_{i+1}\) is

\(\Delta x(t_i) = \int_{t_i}^{t_{i+1}} (\sigma_X(u) + \bar{\sigma}_B(u, \overline{T}) - \sigma_B(u, \overline{T})) dW_{\mathbf{T}}(u) - \frac{1}{2} \int_{t_i}^{t_{i+1}} (\sigma_X(u) + \bar{\sigma}_B(u, \overline{T}) - \sigma_B(u, \overline{T}))^2 du\) (8.114)

These increments are normally distributed with variance

\(\int_{t_i}^{t_{i+1}} (\sigma_X(u) + \bar{\sigma}_B(u, \overline{T}) - \sigma_B(u, \overline{T}))^2 du\) (8.115)

The expectation of \(\Delta x(t_i)\) under \(\mathbf{P}_{t_{i+1}}\) (i.e., the discrete rolling spot measure under which the Monte Carlo simulation is being conducted) is given by

\(\int_{t_i}^{t_{i+1}} (\sigma_X(u) + \bar{\sigma}_B(u, \overline{T}) - \sigma_B(u, \overline{T})) (\sigma_B(u, T_{i+1}) - \sigma_B(u, \overline{T})) du - \frac{1}{2} \int_{t_i}^{t_{i+1}} (\sigma_X(u) + \bar{\sigma}_B(u, \overline{T}) - \sigma_B(u, \overline{T}))^2 du\) (8.116)
