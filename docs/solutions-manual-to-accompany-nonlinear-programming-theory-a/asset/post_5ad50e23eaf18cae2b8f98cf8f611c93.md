
$D(x) = g(x_1)g(x_2) - \lambda g(x_1)g(x_2) - (1-\lambda)g(x_2)g(x_2)$. Under the assumption that $g(x) > 0$ for all $x \in S$, our task reduces to demonstrating that $D(x) \le 0$ for any $x_1, x_2 \in S$, and any $\lambda \in [0, 1]$. By the concavity of $g(x)$ we have
$$D(x) \le g(x_1)[g(x_2) - \lambda[g(x_1) + (1-\lambda)g(x_2)]g(x_2) - (1-\lambda)[g(x_1) + (1-\lambda)g(x_2)]g(x_1).$$

After a rearrangement of terms on the right-hand side of this inequality we obtain
$$D(x) \le -\lambda(1-\lambda)[g(x_1)^2 + g(x_2)^2] + 2\lambda(1-\lambda)g(x_1)g(x_2)$$
$$= -\lambda(1-\lambda)[g(x_1)^2 + g(x_2)^2] + 2\lambda(1-\lambda)g(x_1)g(x_2)$$
$$= -\lambda(1-\lambda)[g(x_1)^2 + g(x_2)^2 - 2g(x_1)g(x_2)]$$
$$= -\lambda(1-\lambda)[g(x_1) - g(x_2)]^2.$$ Therefore, $D(x) \le 0$ for any $x_1, x_2 \in S$, and any $\lambda \in [0, 1]$, and thus $f(x)$ is a convex function.

Symmetrically, if $g$ is convex, $S = \{x : g(x) < 0\}$, then from above, $\frac{1}{-g}$ is convex over $S$, and so $f(x) = 1/g(x)$ is concave over $S$. $\square$

### 3.16 Let $x_1, x_2$ be any two vectors in $R^n$, and let $\lambda \in [0, 1]$. Then, by the definition of $h(\cdot)$, we obtain $h(\lambda x_1 + (1-\lambda)x_2) = \lambda(Ax_1 + b) + (1-\lambda)(Ax_2 + b) = \lambda h(x_1) + (1-\lambda)h(x_2)$. Therefore,
$$f(\lambda x_1 + (1-\lambda)x_2) = g[h(\lambda x_1 + (1-\lambda)x_2)] = g[\lambda h(x_1) + (1-\lambda)h(x_2)] \le \lambda g[h(x_1)] + (1-\lambda)g[h(x_2)] = \lambda f(x_1) + (1-\lambda)f(x_2),$$ where the above inequality follows from the convexity of $g$. Hence, $f(x)$ is convex. $\square$

By multivariate calculus, we obtain $\nabla f(x) = A^T \nabla g[h(x)]$, and $H_f(x) = A^T H_g[h(x)]A$.

### 3.18 Assume that $f(x)$ is convex. Consider any $x, y \in R^n$, and let $\lambda \in (0, 1)$. Then
$$f(x+y) = f\left[\lambda\left(\frac{x}{\lambda}\right) + (1-\lambda)\left(\frac{y}{1-\lambda}\right)\right] \le \lambda f\left(\frac{x}{\lambda}\right) + (1-\lambda)f\left(\frac{y}{1-\lambda}\right)$$
= f(x) + f(y),
and so f is subadditive.

Conversely, let f be a subadditive gauge function. Let x, y \in R^n and \lambda \in [0, 1]. Then f(\lambda x + (1 - \lambda)y) \le f(\lambda x) + f((1 - \lambda)y) = \lambda f(x) + (1 - \lambda)f(y),
and so f is convex.

### 3.21 See the answer to Exercise 6.4.

### 3.22

- a. See the answer to Exercise 6.4.
- b. If y_1 \le y_2, then \{x : g(x) \le y_1, x \in S\} \subseteq \{x : g(x) \le y_2, x \in S\},
  and so \phi(y_1) \ge \phi(y_2).

### 3.26 First assume that \overline{x} = 0. Note that then f(\overline{x}) = 0 and \xi^t \overline{x} = 0 for any vector \xi' in R^n.

(\Rightarrow) If \xi is a subgradient of f(x) = \|x\| at x = 0, then by definition we have \|x\| \ge \xi^t x for all x \in R^n. Thus in particular for x = \xi, we obtain \|\xi\| \ge \|\xi\|^2, which yields \|\xi\| \le 1.

(\Leftarrow) Suppose that \|\xi\| \le 1. By the Schwarz inequality, we then obtain \xi^t x \le \|\xi\| \|x\| \le \|x\|, and so \xi is a subgradient of f(x) = \|x\| at x = 0. This completes the proof for the case when \overline{x} = 0. Now, consider \overline{x} \neq 0.

(\Rightarrow) Suppose that \xi is a subgradient of f(x) = \|x\| at \overline{x}. Then by definition, we have

\|x\| - \|\overline{x}\| \ge \xi^t (x - \overline{x}) \text{ for all } x \in R^n. \quad (1)

In particular, the above inequality holds for x = \lambda \overline{x}, where \lambda > 0, and for x = \xi. If x = 0, then \xi^t \overline{x} \ge \|\overline{x}\|. Furthermore, by employing the Schwarz inequality we obtain

\|\overline{x}\| \le \xi^t \overline{x} \le \|\xi\| \|\overline{x}\|. \quad (2)

If x = \lambda \overline{x}, \lambda > 0, then \|x\| = \lambda \|\overline{x}\|, and Equation (1) yields (\lambda - 1)\|\overline{x}\| \ge (\lambda - 1)\xi^t \overline{x}. If \lambda > 1, then \|\overline{x}\| \ge \xi^t \overline{x}, and if \lambda < 1, then \|\bar{x}\| \le \xi^T \bar{x}. Therefore, in either case, if \xi is a subgradient at \bar{x}, then it must satisfy the equation.

\xi^T \bar{x} = \|\bar{x}\|. (3)

Finally, if x = \xi, then Equation (1) results in \|\xi\| - \|\bar{x}\| \ge \xi^T \xi - \xi^T \bar{x}. However, by (2), we have \xi^T \bar{x} = \|\bar{x}\|. Therefore, \|\xi\| (1 - \|\xi\|) \ge 0. This yields

1 - \|\xi\| \ge 0 (4)

Combining (2) - (4), we conclude that if \xi is a subgradient of f(x) = \|x\| at \bar{x} \neq 0, then \xi^T \bar{x} = \|\bar{x}\| and \|\xi\| = 1.

(\Leftarrow) Consider a vector \bar{\xi} \in R^n such that \|\bar{\xi}\| = 1 and \bar{\xi}^T \bar{x} = \|\bar{x}\|, where \bar{x} \neq 0. Then for any x, we have f(x) - f(\bar{x}) - \bar{\xi}^T (x - \bar{x}) = \|x\| - \|\bar{x}\| - \bar{\xi}^T (x - \bar{x}) = \|x\| - \bar{\xi}^T x \ge \|x\| (1 - \|\bar{\xi}\|) = 0, where we have used the Schwarz inequality (\bar{\xi}^T x \le \|\bar{\xi}\| \|x\|) to derive the last inequality. Thus \bar{\xi} is a subgradient of f(x) = \|x\| at \bar{x} \neq 0. This completes the proof. \square

In order to derive the gradient of f(x) at \bar{x} \neq 0, notice that \|\xi\| = 1 and \xi^T \bar{x} = \|\bar{x}\| if and only if \xi = \frac{1}{\|\bar{x}\|} \bar{x}. Thus \nabla f(\bar{x}) = \frac{1}{\|\bar{x}\|} \bar{x}.

### 3.27 Since f_1 and f_2 are convex and differentiable, we have

f_1(x) \ge f_1(\bar{x}) + (x - \bar{x})^T \nabla f_1(\bar{x}), \forall x.
f_2(x) \ge f_2(\bar{x}) + (x - \bar{x})^T \nabla f_2(\bar{x}), \forall x.

Hence, f(x) = max{f_1(x), f_2(x)} and f(\bar{x}) = f_1(\bar{x}) = f_2(\bar{x}) give

f(x) \ge f(\bar{x}) + (x - \bar{x})^T \nabla f_1(\bar{x}), \forall x (1)
f(x) \ge f(\bar{x}) + (x - \bar{x})^T \nabla f_2(\bar{x}), \forall x. (2)

Multiplying (1) and (2) by \lambda and (1 - \lambda), respectively, where 0 \le \lambda \le 1, yields upon summing:

$f(x) \ge f(\overline{x}) + (x - \overline{x})'[\lambda \nabla f_1(\overline{x}) + (1 - \lambda) \nabla f_2(\overline{x})], \forall x,$
\(\Rightarrow \xi = \lambda \nabla f_1(\overline{x}) + (1 - \lambda) \nabla f_2(\overline{x}), 0 \le \lambda \le 1, \text{is a subgradient of } f \text{ at } \overline{x}.\)

( \(\Rightarrow\) ) Let \(\xi\) be a subgradient of \(f\) at \(\overline{x}\). Then, we have,

\(f(x) \ge f(\overline{x}) + (x - \overline{x})' \xi, \forall x. \quad (3)\)

But \(f(x) = \max\{f_1(x), f_2(x)\} =\)
\(\max\{f_1(\overline{x}) + (x - \overline{x})'\nabla f_1(\overline{x}) + \|x - \overline{x}\| o_1(x \to \overline{x}),\)
\(f_2(\overline{x}) + (x - \overline{x})'\nabla f_2(\overline{x}) + \|x - \overline{x}\| o_2(x \to \overline{x})\}, \quad (4)\)

where \(o_1(x \to \overline{x})\) and \(o_2(x \to \overline{x})\) are functions that approach zero as \(x \to \overline{x}\). Since \(f_1(\overline{x}) = f_2(\overline{x}) = f(\overline{x})\), putting (3) and (4) together yields

\(\max\{(x - \overline{x})'[\nabla f_1(\overline{x}) - \xi] + \|x - \overline{x}\| o_1(x \to \overline{x}),\)
\((x - \overline{x})'[\nabla f_2(\overline{x}) - \xi] + \|x - \overline{x}\| o_2(x \to \overline{x})\} \ge 0, \forall x. \quad (5)\)

Now, on the contrary, suppose that \(\xi \notin conv\{\nabla f_1(\overline{x}), \nabla f_2(\overline{x})\}\). Then, there exists a strictly separating hyperplane \(\alpha x = \beta\) such that \(\|\alpha\| = 1\) and \(\alpha' \xi > \beta\) and \(\{\alpha' \nabla f_1(\overline{x}) < \beta, \alpha' \nabla f_2(\overline{x}) < \beta\}\), i.e.,

\(\alpha'[\xi - \nabla f_1(\overline{x})] > 0 \text{ and } \alpha'[\xi - \nabla f_2(\overline{x})] > 0. \quad (6)\)

Letting \((x - \overline{x}) = \varepsilon \alpha\) in (5), with \(\varepsilon \to 0^+\), we get upon dividing with \(\varepsilon > 0\):

\(\max\{\alpha'[\nabla f_1(\overline{x}) - \xi] + o_1(\varepsilon \to 0),\)
\(\alpha'[\nabla f_2(\overline{x}) - \xi] + o_2(\varepsilon \to 0)\} \ge 0, \forall \varepsilon > 0. \quad (7)\)

But the first terms in both maxands in (7) are negative by (6), while the second terms \(\to 0\). Hence we get a contradiction. Thus \(\xi \in conv\{\nabla f_1(\overline{x}), \nabla f_2(\overline{x})\}\), i.e., it is of the given form.
