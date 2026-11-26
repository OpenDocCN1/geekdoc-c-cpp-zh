3.9 — Now assume that our objective is to optimize

```
$F^n(x^n, W^{n+1}) = p^n \min(x^n, D^{n+1}) - cx^n.$ (3.16)
```

The only difference between Equations (3.16) and (3.14) is that now we get to see the price $p^n$ before we choose our decision $x^n$. We know this by how the price is indexed.

+   a) For the model in Equation (3.16), give the state variable $S^n$ and the exogenous information variable $W^n$.
+   b) Give the stochastic gradient algorithm for this problem. Unlike the previous problem, this gradient will be a function of $p^n$.

The situation where the gradient depends on the price $p^n$ is a fairly significant complication. What is happening here is that instead of trying to find an optimal solution $x^*$ (or more precisely, $x^{\pi,N}$), we are trying to find a function $x^{\pi,N}(p)$. The trick here is to pick a functional form for $x^{\pi,N}(p)$. We suggest two alternatives:

# Lookup table

Even if $p$ is continuous, we can discretize it into a series of discrete prices $p_1, \dots, p_K$, where we pick the value $p_k$ closest to a price $p^n$. Call this price $p_k^n$. Now think of a stochastic gradient algorithm indexed by whatever $p_k$ is nearest to $p^n$. We then use the stochastic gradient to update $x^n(p_k^n)$ using

```
$x^{n+1}(p_k^n) = x^n(p_k^n) + \alpha_n \nabla_x F^n(x^n, W^{n+1}).$
```

Of course, we do not want to discretize $p$ too finely. If we discretize prices into, say, 100 ranges, then this means we are trying to find 100 order quantities $x^{\pi,N}(p)$, which would be quite difficult.

# Parametric model

Now imagine that we think we can represent the order quantity $x^{\pi,N}(p)$ as a parametric function

```
$x^{\pi,N}(p|\theta) = \theta_0 + \theta_1 p + \theta_2 p^\beta.$ (3.17)
```

When we use a parametric function such as this, we are no longer trying to find the order quantity $x^{\pi,N}$; instead, we are trying to