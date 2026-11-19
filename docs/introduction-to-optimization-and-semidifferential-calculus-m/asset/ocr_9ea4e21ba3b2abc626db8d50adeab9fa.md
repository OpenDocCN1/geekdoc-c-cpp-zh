lsc functions, it is advantageous to extend the notion of convexity to functions with values in \(\mathbb{R} \cup \{+\infty\}\).

# **Definition 7.1.**

+   (i) A subset \(U\) of \(\mathbb{R}^n\) is said to be *convex* if
+   \(\forall \lambda \in [0, 1], \forall x, y \in U, \lambda x + (1 - \lambda)y \in U\).

By convention, \(\varnothing\) is convex.

+   (ii) Let \(U, \varnothing \neq U \subset \mathbb{R}^n\), be convex. The function \(f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}\) is said to be *convex on* \(U\) if
+   \(\forall \lambda \in [0, 1], \forall x, y \in U, f(\lambda x + (1 - \lambda)y) \leq \lambda f(x) + (1 - \lambda)f(y)\),

with the convention \((+\infty) + (+\infty) = +\infty\), \((+\infty) + a = +\infty\) for all \(a \in \mathbb{R}\), and \((+\infty)a = (a/\|a\|)\infty\) for all \(a \in \mathbb{R}\) not equal to 0.

+   (iii) Let \(U, \varnothing \neq U \subset \mathbb{R}^n\), be convex. The function \(f : \mathbb{R}^n \to \mathbb{R} \cup \{-\infty\}\) is said to be *concave on* \(U\) if \(-f\) is convex on \(U\) (see Figure 2.4).

+   (iv) By convention, the function identically equal to \(-\infty\) or \(+\infty\) is both convex and concave.

![](bbox=[0.14, 0.48, 0.85, 0.62])

**Figure 2.4.** *Convex function and concave function.*

The indicator function \(I_U\) and the distance function \(d_U\) for which \((d_U)_U = I_U\) are, respectively, related to the convexity of \(U\) and its closure.

# **Theorem 7.1.** Let \(U \subset \mathbb{R}^n\).

+   (i) *The interior, int U, and the closure, \(\overline{U}\), of a convex set U are convex.*

+   (ii) *The set U is convex if and only if \(I_U\) is convex.*

+   (iii) *The set \(\overline{U}\) is convex if and only if \(d_U\) is convex.*

+   (iv) *Let \(\{U_\alpha\}_{\alpha \in A}\) be a family of convex subsets of \(\mathbb{R}^n\), where the set \(A\) of indices is arbitrary and not necessarily finite. Then \(U = \cap_{\alpha \in A} U_\alpha\) is convex.*

+   (v) *Let U be convex such that int* \(U \neq \varnothing\)*. Then int* \(\overline{U} = \overline{U}\)*.*