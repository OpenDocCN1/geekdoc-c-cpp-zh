constant depends on the fact that C is of non-empty interior via the radius r). Equipped with this characterization of C, we set

```
\(\Phi : x \longmapsto \frac{j(x)}{|x|} x \quad \text{if } x \neq 0, \text{ and } 0 \text{ if not},\)
\(\Psi : y \longmapsto \frac{j(y)}{|y|} y \quad \text{if } y \neq 0, \text{ and } 0 \text{ if not},\)
```

(We have seen that the fact that C is bounded implies that j(y) > 0 for y != 0). We easily verify that Psi Phi(x) = x and Phi Psi(y) = y. Furthermore, |Phi(x)| = j(x) thus Phi maps C in the ball B(0, 1) of R^N while j(Psi(y)) = |y| means that Psi maps B(0, 1) in C. Finally, we have, for non-null x, x',

```
\(|\Phi(x) - \Phi(x')| = \left| \frac{j(x)}{|x|} (x - x') + x' \left( \frac{j(x)}{|x|} - \frac{j(x')}{|x'|} \right) \right|\)
\(\le \frac{j(x)}{|x|} |x - x'| + |j(x) - j(x')| + \frac{|x'| j(x)}{|x| |x'|} |x'| - |x||\)
\(\le \frac{1}{r} |x - x'| + \frac{1}{r} |x - x'| + |x - x'|\)
```

and for x' = 0, |\Phi(x) - \Phi(0)| = j(x) \le \frac{1}{r} |x|. This proves that \Phi is continuous. A similar argument allows us to establish the continuity of \Psi. We have thus indeed constructed a homeomorphism of C in the ball B(0, 1) of R^N, in the case where C != empty set.

We finally imagine the situation where \hat{C} = \emptyset. In this case, we cannot find N linearly independent vectors in C, otherwise C would contain the simplex produced by the null vector and these N vectors^2, a set which is itself of non-empty interior in R^N. Furthermore, C is not reduced to the point {0}, so we can find a set made up of 1 \le M < N non-null, linearly independent vectors of C. The convex set C thus contains the simplex produced by 0 and these M vectors. This set is a convex set of non-empty interior in R^M. We thus return to the previous reasoning in this lower dimension.

2 If we write these N vectors as e_1, ..., e_N and the null vector as e_0, the simplex in question is the set of points x = \sum_{j=0}^N \lambda_j e_j, with 0 \le \lambda_j \le 1, \sum_{j=0}^N \lambda_j = 1.