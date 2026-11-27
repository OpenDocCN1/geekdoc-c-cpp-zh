\|\bar{x}\| \le \xi^T \bar{x}. Therefore, in either case, if \xi is a subgradient at \bar{x}, then it must satisfy the equation.

```
\xi^T \bar{x} = \|\bar{x}\|. (3)
```

Finally, if x = \bar{x}, then Equation (1) results in \|\xi\| - \|\bar{x}\| \ge \xi^T \xi - \xi^T \bar{x}. However, by (2), we have \xi^T \bar{x} = \|\bar{x}\|. Therefore, \|\xi\| (1 - \|\xi\|) \ge 0. This yields

```
1 - \|\xi\| \ge 0 (4)
```

Combining (2) - (4), we conclude that if \xi is a subgradient of f(x) = \|x\| at \bar{x} \neq 0, then \xi^T \bar{x} = \|\bar{x}\| and \|\xi\| = 1.

(\Leftarrow) Consider a vector \bar{\xi} \in R^n such that \|\bar{\xi}\| = 1 and \bar{\xi}^T \bar{x} = \|\bar{x}\|, where \bar{x} \neq 0. Then for any x, we have f(x) - f(\bar{x}) - \bar{\xi}^T (x - \bar{x}) = \|x\| - \|\bar{x}\| - \bar{\xi}^T (x - \bar{x}) = \|x\| - \bar{\xi}^T x \ge \|x\| (1 - \|\bar{\xi}\|) = 0, where we have used the Schwarz inequality (\bar{\xi}^T x \le \|\bar{\xi}\| \|x\|) to derive the last inequality. Thus \bar{\xi} is a subgradient of f(x) = \|x\| at \bar{x} \neq 0. This completes the proof. \square

In order to derive the gradient of f(x) at \bar{x} \neq 0, notice that \|\xi\| = 1 and \xi^T \bar{x} = \|\bar{x}\| if and only if \xi = \frac{1}{\|\bar{x}\|} \bar{x}. Thus \nabla f(\bar{x}) = \frac{1}{\|\bar{x}\|} \bar{x}.

# 3.27 Since f_1 and f_2 are convex and differentiable, we have

```
f_1(x) \ge f_1(\bar{x}) + (x - \bar{x})^T \nabla f_1(\bar{x}), \forall x.
f_2(x) \ge f_2(\bar{x}) + (x - \bar{x})^T \nabla f_2(\bar{x}), \forall x.
```

Hence, f(x) = max{f_1(x), f_2(x)} and f(\bar{x}) = f_1(\bar{x}) = f_2(\bar{x}) give

```
f(x) \ge f(\bar{x}) + (x - \bar{x})^T \nabla f_1(\bar{x}), \forall x (1)
f(x) \ge f(\bar{x}) + (x - \bar{x})^T \nabla f_2(\bar{x}), \forall x. (2)
```

Multiplying (1) and (2) by \lambda and (1 - \lambda), respectively, where 0 \le \lambda \le 1, yields upon summing: