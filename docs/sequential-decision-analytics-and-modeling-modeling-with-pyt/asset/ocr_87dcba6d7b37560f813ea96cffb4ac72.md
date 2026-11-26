![](bbox=[0.23, 0.12, 0.77, 0.35])

Figure 3.2: Plot of \(F(x^n, W^{n+1})\) for different stepsize rules, illustrating different rates of convergence.

We then set a stepsize for the \(i^{th}\) dimension using

```
\(\alpha_{ni} = \frac{\theta}{(G_{ni}^n)^2 + \epsilon}, \quad (3.10)\)
```

where \(\theta\) is a tunable parameter (comparable to \(\theta^{step}\) in our harmonic stepsize formula) and \(\epsilon\) is a small number (e.g. \(10^{-8}\) to avoid the possibility of dividing by zero).

Figure 3.2 illustrates different rates of convergence for different stepsize rules, showing \(F(x^n, W^{n+1})\) as a function of the number of iterations. If we were optimizing the final reward in (3.8), we could just pick the line that is highest, which depends on the budget \(N\). If we are optimizing the cumulative reward in Equation (3.5), then we have to focus on the area under the curve, which favors rapid initial convergence.

# 3.5 Extensions

+   1) Imagine that we do not know \(\mu\), but let's assume that \(\mu\) can take on one of the values \((\mu_1, \mu_2, \dots, \mu_K)\). Let \(H^n\) be the history of observations up through the \(n^{th}\) experiment, and let \(H^0\) be the