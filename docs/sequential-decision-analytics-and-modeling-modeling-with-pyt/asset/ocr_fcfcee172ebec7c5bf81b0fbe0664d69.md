# ## 9.2.3 Exogenous information

Following the lead of the first energy model, we are going to represent exogenous information in the form of changes. We again let \(\hat{f}^X\) be a vector of forecasts for each information process \(X\) (such as load, temperature, wind, market prices and grid prices), where \(f^X_{tt}\) is the actual value at time \(t\). Let

```
\hat{f}^X_{t+1, t'} = \text{the change in the forecast for time } t' \text{ between } t \text{ and } t+1,\\ = f^X_{t+1, t'} - f^X_{t, t'}, t' = t, t+1, \dots, t+H.
```

The exogenous changes \(\hat{f}^{X, t'}_{t+1, t'}\) are correlated across the time periods \(t'\). If this were not the case, then the forecasts when plotted over the horizon \(t' = t, \dots, t+H\) would no longer exhibit the smoothness that we see in the wind forecasts in Figure 9.2. We return to the issue of modeling the uncertainty in forecasts in Section 9.3 on uncertainty modeling.

# ## 9.2.4 Transition function

The evolution of the resource state variable is given by

```
R_{t+1} = R_t + \eta(x^{wr}_t + x^{gr}_t - x^{rg}_t - x^{t}_t). \quad (9.8)
```

Each of the variables \(L_t, \tau_t, w_t, p^{load}_t\), and \(c^{grid}_t\) evolve using the forecasts. For example, we would write the evolution of the load \(L_t\) using

```
L_{t+1} = f^{L, t+1}_{t+1} + \epsilon^{L}_{t+1}, \quad (9.9)
```

where \(\epsilon^{L}_{t+1} \sim N(0, \sigma^2_L)\) where \(\sigma^2_L\) is the variance of the error. We could create similar equations for \(\tau_t, w_t, p^{load}\), and \(c^{grid}\).

We write the evolution of the forecasts using

```
f^{X, t'}_{t+1} = f^{X, t'}_t + \hat{f}^{X, t'}_{t+1}, X \in \mathcal{X}, t' = t+1, \dots, t+1+H. \quad (9.10)
```

for \(X = L, \tau, w, p^{load}\) and \(c^{grid}\). Equation (9.10) is known in the literature as the “martingale” model of forecast evolution.” The term “martingale” refers to our assumption that \(f^X_{tt}\) is an unbiased estimate