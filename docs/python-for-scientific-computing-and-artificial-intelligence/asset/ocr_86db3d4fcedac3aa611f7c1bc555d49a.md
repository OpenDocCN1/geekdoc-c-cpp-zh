where $S_0$ is the value of the call option at time zero, $T$ is time until option expiration and $N(x)$ is the cumulative distribution function for a standard normal distribution.

Associated with the Black-Scholes solutions are the Greeks for European options, which give a measure of the sensitivities of the option prices to some parameters listed above. For an in-depth guide see [12]. They are defined by

```
\(\delta = \frac{\partial V}{\partial S'}, \gamma = \frac{\partial^2 V}{\partial S^2}, \theta = \frac{\partial V}{\partial t}, \nu = \frac{\partial V}{\partial \sigma}.\)
```

For a call option, the delta, $\delta$ is

```
\(\delta_C = N(d_1), \quad 0 \le \delta_C \le 1,\)
```

and the $\delta$ for a put is

```
\(\delta_P = N(d_1) - 1, \quad -1 \le \delta_C \le 0.\)
```

The $\delta$ measures how much an options price will change if the underlying stock changes by one point.

For call and put, we have the gamma, $\gamma$:

```
\(\gamma = \frac{N'(d_1)}{S\sigma\sqrt{T}},\)
```

where $N'(x)$ is the probability distribution function. The $\gamma$ measures how much $S$ will change with a stock move of one point.

For call and put, we have vega, $(\nu)$:

```
\(\nu = 0.01 S N'(d_1) \sqrt{T}.\)
```

The $\nu$ measures how much an options price will change if implied volatility increases by one percent.

For a call option, the theta, $\theta$ is

```
\(\theta_C = \frac{-S N'(d_1) \sigma}{365 \left( 2\sqrt{T} - r K e^{-rT} N(d_2) \right)},\)
```

and the $\theta$ for a put is

```
\(\theta_P = \frac{-S N'(d_1) \sigma}{365 \left( 2\sqrt{T} - r K e^{-rT} N(-d_2) \right)},\)
```

where $\theta$ measures how much an options price will change as one day passes.

# **Example 9.4.1.** Use Program.9d.py to compute the option contracts for call and put, and the Greeks when $r = 0.01, S = 30, K = 40, T = 240/365$ and $\sigma = 0.3$.

**Solution.** Program.9d.py gives the output: