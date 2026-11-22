where \(\lambda_i^*\) is the optimal flow allocation to class \(i\) when only class \(i\) receives positive flow. Thus we see that all flow allocations along the line, \(\lambda_1 + \lambda_2 = \lambda\), when \(\lambda\) satisfies (4.76), are dominated by both the optimal single-class allocations. We shall use this result below.

**Remark 2** Of course, our example is special in that the class utility functions, \(U_i(\lambda_i)\), are linear. As we observed before, if the \(U_i(\lambda_i)\) are "sufficiently strictly concave," this may override the nonconvexity of the waiting costs and render an interior point optimal. But even then one must be wary of multiple solutions to the first-order conditions, some of which will be stationary points or local maxima of the objective function. We give several examples with nonlinear utility functions in Section 4.6 below.

A question remains: what is the significance of an interior-point solution to the first-order conditions, if one exists? Since the functions involved are all differentiable, we know that the first-order conditions are *necessary* for an interior point to be socially optimal. But the non-concavity of the objective function implies that they may not be sufficient.

For our example, it turns out that, not only are the first-order conditions not sufficient, but also an interior-point solution to these conditions always has a net utility that is no greater than that of *each* of the optimal single-class allocations, \((\lambda_1^*, 0)\) and \((0, \lambda_2^*)\). To see this, write the first-order necessary conditions for an interior-point to be optimal:

```
\frac{\partial}{\partial \lambda_1} \mathcal{U}(\lambda_1, \lambda_2) = r_1 - G_1(\lambda_1 + \lambda_2) - [\lambda_1 G'_1(\lambda_1 + \lambda_2) + \lambda_2 G'_2(\lambda_1 + \lambda_2)]
= 0 ;
\frac{\partial}{\partial \lambda_2} \mathcal{U}(\lambda_1, \lambda_2) = r_2 - G_2(\lambda_1 + \lambda_2) - [\lambda_1 G'_1(\lambda_1 + \lambda_2) + \lambda_2 G'_2(\lambda_1 + \lambda_2)]
= 0 .
```

Let \((\tilde{\lambda}_1, \tilde{\lambda}_2)\) be a solution to these conditions and suppose \(\tilde{\lambda}_1 > 0\), \(\tilde{\lambda}_2 > 0\), and \(\tilde{\lambda}_1 + \tilde{\lambda}_2 < 1\). It follows that

```
r_1 - G_1(\tilde{\lambda}_1 + \tilde{\lambda}_2) = r_2 - G_2(\tilde{\lambda}_1 + \tilde{\lambda}_2) ,
```

so that an interior solution to the first-order conditions must lie on the line \(\tilde{\lambda}_1 + \tilde{\lambda}_2 = \tilde{\lambda}\), where \(\tilde{\lambda}\) satisfies the equation

```
r_1 - G_1(\tilde{\lambda}) = r_2 - G_2(\tilde{\lambda}) .
```

That is, an interior solution to the first-order conditions must lie on the line defined by (4.76) with \(\lambda = \tilde{\lambda}\). Thus (cf. the discussion above)

```
\mathcal{U}(\tilde{\lambda}_1, \tilde{\lambda}_2) \le \mathcal{U}(\lambda_1^*, 0) ,
\mathcal{U}(\tilde{\lambda}_1, \tilde{\lambda}_2) \le \mathcal{U}(0, \lambda_2^*) .
```

That is, any interior solution to the first-order conditions is dominated by *both* the optimal single-class allocations. In other words, the system achieves