Solution. From formula (6.37)

$$(q_1, q_2) = \int_{-1}^{1} (\sin \pi x)(\sin 2\pi x) \, dx$$

This integral is easily evaluated using the identity

$$\sin A \sin B = \frac{\cos(A - B) - \cos(A + B)}{2}$$

We get

$$\left( \frac{-\sin 3\pi x}{6\pi} + \frac{\sin \pi x}{2\pi} \right) \Bigg|_{-1}^{1} = 0$$

In $\mathbb{R}^n$, two vectors whose dot products are zero are called orthogonal. We use the same terminology for functions: two functions $f$ and $g$ are orthogonal if $(f, g) = 0$. Thus, according to Example 1, the functions $q_1$ and $q_2$ are orthogonal. In fact, it is not hard to prove the following proposition, where the $q_n$ are defined in formula (6.35).

**Proposition 6.1** _The functions $q_n(x) = \sin n\pi x$ form an orthogonal set of elements of $\mathcal{F}((-1, 1])$—that is, $(q_i, q_j) = 0$ for all $i \neq j$. Furthermore, $(q_n, q_n) = 1$ for all $n$._

The scalar product in formula (6.37) has properties very similar to those of the dot product. (See Theorem 6.2 on page 311.) Specifically, it is easily seen that the following is true:

**Theorem 6.12** (Scalar Product Theorem). _Let f, g, and h be functions in $\mathcal{F}((-1, 1])$. Let c be a scalar. Then:_

+   (a) $(f, g) = (g, f)$ (commutative law)
+   (b) $(f + g, h) = (f, h) + (g, h)$ (additive law)
+   (c) $(cf, g) = c(f, g) = (f, cg)$ (scalar law)
+   (d) $(f, f) > 0$ for $f \neq 0$

Now, let us recall that our goal is to find constants $c_i$ such that the function $f_o$ of formula (6.36) approximates $f$ as closely as possible. As we have seen, if $f$ and $q_i$ were vectors, the answer would be found by letting $f_o$ be the projection of $f$ onto the subspace of $\mathbb{R}^n$ spanned by the $q_i$. The $q_i$ of course, are not vectors in $\mathbb{R}^n$. What if we were to ignore this fact and use Theorem 6.7 on page 321, replacing dot products with scalar products? This seems, in a way, reasonable in that the $q_i$ do form an orthogonal set of functions. What do we find.

$$f_o = \frac{(f, q_1)}{(q_1, q_1)}q_1 + \frac{(f, q_2)}{(q_2, q_2)}q_2 + \frac{(f, q_3)}{(q_3, q_3)}q_3 + \frac{(f, q_4)}{(q_4, q_4)}q_4$$