![](bbox=[0.1, 0.1, 0.85, 0.35])

Note that we assume that the indices are computed modulo n, so that if i = n - 1, then for i + 1, we use index 0, and likewise when i = 0, then for i - 1, we use index n - 1. These subdivision rules can easily be visualized as masks, also called stencils. See Figure 17.46. The major use of these is that they communicate almost an entire subdivision scheme using only a simple illustration. Note that the weights sum to one for both masks. This is a characteristic that is true for all subdivision schemes, and the rationale for this is that new points should lie in the neighborhood of the weighted points. In Equation 17.61, the constant $\beta$ is actually a function of n, and is given by

```
\(\beta(n) = \frac{1}{n} \left( \frac{5}{8} - \frac{(3+2\cos(2\pi/n))^2}{64} \right).\) (17.62)
```

Loop's suggestion [1067] for the $\beta$ function gives a surface of $C^2$ continuity at every regular vertex, and $C^1$ elsewhere [1976], that is, at all irregular vertic.es. As the only regular vertices are created during subdivision, the surface is only $C^1$ at the

![](bbox=[0.1, 0.7, 0.9, 0.95])