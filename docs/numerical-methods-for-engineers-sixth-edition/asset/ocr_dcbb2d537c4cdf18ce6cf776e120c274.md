![](bbox=[0.386, 0.056, 0.806, 0.283])

**FIGURE 26.1** Plot of a stiff solution of a single ODE. Although the solution appears to start at 1, there is actually a fast transient from y = 0 to 1 that occurs in less than 0.005 time unit. This transient is perceptible only when the response is viewed on the finer timescale in the inset.

If y(0) = y0, calculus can be used to determine the solution as

```
y = y_0 e^{-at}
```

Thus, the solution starts at y0 and asymptotically approaches zero.

Euler's method can be used to solve the same problem numerically:

```
y_{i+1} = y_i + \frac{dy_i}{dt}h
```

Substituting Eq. (26.3) gives

```
y_{i+1} = y_i - ay_i h
```

or

```
y_{i+1} = y_i(1 - ah) \quad (26.4)
```

The stability of this formula clearly depends on the step size h. That is, |1 - ah| must be less than 1. Thus, if h > 2/a, |yi| → ∞ as i → ∞.

For the first transient part of Eq. (26.2), this criterion can be used to show that the step size to maintain stability must be < 2/1000 = 0.002. In addition, it should be noted that, whereas this criterion maintains stability (that is, a bounded solution), an even smaller step size would be required to obtain an accurate solution. Thus, although the transient occurs for only a small fraction of the integration interval, it controls the maximum allowable step size.

Superficially, you might suppose that the adaptive step-size routines described at the end of the last chapter might offer a solution for this dilemma. You might think that they would use small steps during the rapid transients and large steps otherwise. However, this is not the case, because the stability requirement will still necessitate using very small steps throughout the entire solution.