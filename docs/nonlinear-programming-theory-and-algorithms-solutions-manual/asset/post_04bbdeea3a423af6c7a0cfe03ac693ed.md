
When \( f \) is strictly convex, we can simply replace the weak inequalities above with strict inequalities to conclude that \( f(x + \lambda d) \) is strictly increasing over the interval \( (0, \delta) \).

### 3.51
(\(\Rightarrow\)) If the vector \( d \) is a descent direction of \( f \) at \( \bar{x} \), then \( f(\bar{x} + \lambda d) - f(\bar{x}) < 0 \) for all \( \lambda \in (0, \delta) \). Moreover, since \( f \) is a convex and differentiable function, we have that \( f(\bar{x} + \lambda d) - f(\bar{x}) \ge \lambda \nabla f(\bar{x})'d \). Therefore, \( \nabla f(\bar{x})'d < 0 \).

(\(\Leftarrow\)) See the proof of Theorem 4.1.2. \(\square\)

**Note:** If the function \( f(x) \) is not convex, then it is not true that \( \nabla f(\bar{x})'d < 0 \) whenever \( d \) is a descent direction of \( f(x) \) at \( \bar{x} \). For example, if \( f(x) = x^3 \), then \( d = -1 \) is a descent direction of \( f \) at \( \bar{x} = 0 \), but \( f'(\bar{x})d = 0 \).

### 3.54
(\(\Rightarrow\)) If \( \bar{x} \) is an optimal solution, then we must have \( f'(\bar{x}; d) \ge 0, \forall d \in D \), since \( f'(\bar{x}; d) < 0 \) for any \( d \in D \) implies the existence of improving feasible solutions by Exercise 3.5.1.

(\(\Leftarrow\)) Suppose \( f'(\bar{x}; d) \ge 0, \forall d \in D \), but on the contrary, \( \bar{x} \) is not an optimal solution, i.e., there exists \( \hat{x} \in S \) with \( f(\hat{x}) < f(\bar{x}) \). Consider \( d = (\hat{x} - \bar{x}) \). Then \( d \in D \) since \( S \) is convex. Moreover, \( f(\bar{x} + \lambda d) = f(\lambda \hat{x} + (1 - \lambda)\bar{x}) \le \lambda f(\hat{x}) + (1 - \lambda)f(\bar{x}) < f(\bar{x}), \forall 0 < \lambda \le 1 \). Thus \( d \) is a feasible, descent direction, and so \( f'(\bar{x}; d) < 0 \) by Exercise 3.51, a contradiction.

Theorem 3.4.3 similarly deals with nondifferentiable convex functions.

If \( S = R^n \), then \( \bar{x} \) is optimal \(\Leftrightarrow \nabla f(\bar{x})'d \ge 0, \forall d \in R^n \Leftrightarrow \nabla f(\bar{x}) = 0 \) (else, pick \( d = -\nabla f(\bar{x}) \) to get a contradiction).

### 3.56
Let \( x_1, x_2 \in R^n \). Without loss of generality assume that \( h(x_1) \ge h(x_2) \). Since the function \( g \) is nondecreasing, the foregoing assumption implies that \( g[h(x_1)] \ge g[h(x_2)] \), or equivalently, that \( f(x_1) \ge f(x_2) \). By the quasiconvexity of \( h \), we have \( h(\alpha x_1 + (1 - \alpha)x_2) \le h(x_1) \) for any \( \alpha \in [0, 1] \). Since the function \( g \) is nondecreasing, we therefore have, \( f(\alpha x_1 + (1 - \alpha)x_2) = g[h(\alpha x_1 + (1 - \alpha)x_2)] \le g[h(x_1)] = f(x_1) \). This shows that \( f(x) \) is quasiconvex. \(\square\)

### 3.61
Let \( \alpha \) be an arbitrary real number, and let \( S = \{x : f(x) \le \alpha\} \). Furthermore, let \( x_1 \) and \( x_2 \) be any two elements of \( S \). By Theorem 3.5.2, we need to show that \( S \) is a convex set, that is, \( f(\lambda x_1 + (1 - \lambda)x_2) \le \alpha \) for any \( \lambda \in [0, 1] \). By the definition of \( f(x) \), we have

\( f(\lambda x_1 + (1 - \lambda)x_2) = \frac{g(\lambda x_1 + (1 - \lambda)x_2)}{h(\lambda x_1 + (1 - \lambda)x_2)} \le \frac{\lambda g(x_1) + (1 - \lambda)g(x_2)}{\lambda h(x_1) + (1 - \lambda)h(x_2)}, \quad (1) \)

where the inequality follows from the assumed properties of the functions \( g \) and \( h \). Furthermore, since \( f(x_1) \le \alpha \) and \( f(x_2) \le \alpha \), we obtain

\( \lambda g(x_1) \le \lambda \alpha h(x_1) \text{ and } (1 - \lambda)g(x_2) \le (1 - \lambda)\alpha h(x_2). \)

By adding these two inequalities, we obtain \( \lambda g(x_1) + (1 - \lambda)g(x_2) \le \alpha[\lambda h(x_1) + (1 - \lambda)h(x_2)] \). Since \( h \) is assumed to be a positive-valued function, the last inequality yields

\( \frac{\lambda g(x_1) + (1 - \lambda)g(x_2)}{\lambda h(x_1) + (1 - \lambda)h(x_2)} \le \alpha, \)

or by (1), \( f(\lambda x_1 + (1 - \lambda)x_2) \le \alpha \). Thus, \( S \) is a convex set, and therefore, \( f(x) \) is a quasiconvex function. \(\square\)

**Alternative proof:** For any \( \alpha \in R \), let \( S_\alpha = \{x \in S : g(x)/h(x) \le \alpha\} \). We need to show that \( S_\alpha \) is a convex set. If \( \alpha < 0 \), then \( S_\alpha = \emptyset \) since \( g(x) \ge 0 \) and \( h(x) \ge 0, \forall x \in S \), and so \( S_\alpha \) is convex. If \( \alpha \ge 0 \), then \( S_\alpha = \{x \in S : g(x) - \alpha h(x) \le 0\} \) is convex since \( g(x) - \alpha h(x) \) is a convex function, and \( S_\alpha \) is a lower level set of this function. \(\square\)

### 3.62
We need to prove that if \( g(x) \) is a convex nonpositive-valued function on \( S \) and \( h(x) \) is a convex and positive-valued function on \( S \), then \( f(x) = g(x)/h(x) \) is a quasiconvex function on \( S \). For this purpose we show that for any \( x_1, x_2 \in S \), if \( f(x_1) \ge f(x_2) \), then \( f(x_\lambda) \le f(x_1) \), where \( x_\lambda = \lambda x_1 + (1 - \lambda)x_2 \), and \( \lambda \in [0, 1] \). Note that by the definition of \( f \) and the assumption that \( h(x) > 0 \) for all \( x \in S \), it suffices to show that \( g(x_2)h(x_1) - g(x_1)h(x_2) \le 0 \). Towards this end, observe that

\( g(x_2)h(x_1) \le [\lambda g(x_1) + (1-\lambda)g(x_2)]h(x_1) \) since \( g(x) \) is convex and \( h(x) > 0 \) on \( S \);
\( g(x_1)h(x_2) \ge g(x_1)[\lambda h(x_1) + (1-\lambda)h(x_2)] \) since \( h(x) \) is convex and \( g(x) \le 0 \) on \( S \);
\( g(x_2)h(x_1) - g(x_1)h(x_2) \le 0 \), since \( f(x_1) \ge f(x_2) \) and \( h(x) > 0 \) on \( S \).

From the foregoing inequalities we obtain

\( g(x_2)h(x_1) - g(x_1)h(x_2) \)
\(\le [\lambda g(x_1) + (1-\lambda)g(x_2)]h(x_1) - g(x_1)[\lambda h(x_1) + (1-\lambda)h(x_2)]\)
\(= (1-\lambda)[g(x_2)h(x_1) - g(x_1)h(x_2)] \le 0,\)

which implies that \( f(x_\lambda) = \max\{f(x_1), f(x_2)\} = f(x_1) \). \(\square\)

**Note:** See also the alternative proof technique for Exercise 3.61 for a similar simpler proof of this result.

### 3.63
By assumption, \( h(x) \neq 0 \), and so the function \( f(x) \) can be rewritten as \( f(x) = g(x)/p(x) \), where \( p(x) = 1/h(x) \). Furthermore, since \( h(x) \) is a concave and positive-valued function, we conclude that \( p(x) \) is convex and positive-valued on \( S \) (see Exercise 3.11). Therefore, the result given in Exercise 3.62 applies. This completes the proof. \(\square\)

### 3.64
Let us show that if \( g(x) \) and \( h(x) \) are differentiable, then the function defined in Exercise 3.61 is pseudoconvex. (The cases of Exercises 3.62 and 3.63 are similar.) To prove this, we show that for any \( x_1, x_2 \in S \), if \( \nabla f(x_1)^t(x_2 - x_1) \ge 0 \), then \( f(x_2) \ge f(x_1) \). From the assumption that \( h(x) > 0 \), it follows that \( \nabla f(x_1)^t(x_2 - x_1) \ge 0 \) if and only if \( [h(x_1)\nabla g(x_1) - g(x_1)\nabla h(x_1)]^t(x_2 - x_1) \ge 0 \). Furthermore, note that \( \nabla g(x_1)^t(x_2 - x_1) \le g(x_2) - g(x_1) \), since \( g(x) \) is a convex and differentiable function on \( S \), and \( \nabla h(x_1)^t(x_2 - x_1) \ge h(x_2) - h(x_1) \), since \( h(x) \) is a concave and differentiable function on \( S \). By multiplying the latter inequality by \( -g(x_1) \le 0 \), and the former one by \( h(x_1) > 0 \), and adding the resulting inequalities, we obtain (after rearrangement of terms):

\( [h(x_1)\nabla g(x_1) - g(x_1)\nabla h(x_1)]^t(x_2 - x_1) \le h(x_1)[g(x_2) - g(x_1)]h(x_2). \)

The left-hand side expression is nonnegative by our assumption, and therefore, \( h(x_1)g(x_2) - g(x_1)h(x_2) \ge 0 \), which implies that \( f(x_2) \ge f(x_1) \). This completes the proof. \(\square\)

### 3.65
For notational convenience let \( g(x) = c_1'x + \alpha_1 \), and let \( h(x) = c_2'x + \alpha_2 \).

In order to prove pseudoconvexity of \( f(x) = \frac{g(x)}{h(x)} \) on the set \( S = \{x : h(x) > 0\} \) we need to show that for any \( x_1, x_2 \in S \), if \( \nabla f(x_1)'(x_2 - x_1) \ge 0 \), then \( f(x_2) \ge f(x_1) \).

Assume that \( \nabla f(x_1)'(x_2 - x_1) \ge 0 \) for some \( x_1, x_2 \in S \). By the definition of \( f \), we have \( \nabla f(x) = \frac{1}{[h(x)]^2}[h(x)c_1 - g(x)c_2] \). Therefore, our assumption yields \( [h(x_1)c_1 - g(x_1)c_2]'(x_2 - x_1) \ge 0 \). Furthermore, by adding \( \alpha_1 h(x_1) + \alpha_2 g(x_1) \) we obtain \( g(x_1)h(x_1) - h(x_1)g(x_1) \ge 0 \). Finally, by dividing this inequality by \( h(x_1)h(x_2) (> 0) \), we obtain \( f(x_2) \ge f(x_1) \), which completes the proof of pseudoconvexity of \( f(x) \). The pseudoconvexity of \( f(x) \) on \( S \) can be shown in a similar way. Thus, \( f \) is pseudolinear. \(\square\)
