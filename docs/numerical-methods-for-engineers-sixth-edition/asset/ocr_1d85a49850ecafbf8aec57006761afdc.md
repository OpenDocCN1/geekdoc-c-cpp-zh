![](bbox=[0.42, 0.06, 0.86, 0.54])

# FIGURE 6.9 Comparison of the true percent relative errors $\epsilon_a$ for the methods to determine the roots of $f(x) = e^{-x} - x$.

where $\delta$ = a small perturbation fraction. This approximation can be substituted into Eq. (6.6) to yield the following iterative equation:

```
$$x_{i+1} = x_i - \frac{\delta x_i f(x_i)}{f(x_i + \delta x_i) - f(x_i)}$$ (6.8)
```

# EXAMPLE 6.8 Modified Secant Method

Problem Statement. Use the modified secant method to estimate the root of $f(x) = e^{-x} - x$. Use a value of 0.01 for $\delta$ and start with $x_0 = 1.0$. Recall that the true root is 0.56714329....