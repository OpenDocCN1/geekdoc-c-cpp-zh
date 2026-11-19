Since $f$ is of class $C^{(2)}$, we get by the same process

$g^{(2)}(t) = d^2f(x + t(y - x); y - x; y - x) = Hf(x + t(y - x))(y - x) \cdot (y - x).$

Therefore, from (2.6) for $t > 0$,

$$ \frac{g(t) - g(0)}{t} = \frac{f(x + t(y - x)) - f(x)}{t} \ge 0 $$

$$ \Rightarrow g'(0) = \lim_{t \searrow 0} \frac{g(t) - g(0)}{t} \ge 0 \Rightarrow df(x; y - x) = \nabla f(x) \cdot (y - x) \ge 0 $$

and hence

\(\forall y \in B_r(x), \quad \nabla f(x) \cdot (y - x) \ge 0.\)

For all \(v \in \mathbb{R}^n, v \neq 0\), and

\(y = x \pm \frac{r}{2} \frac{v}{\|v\|} \in B_r(x) \Rightarrow \pm \frac{r}{2\|v\|} \nabla f(x) \cdot v \ge 0 \Rightarrow \forall v \in \mathbb{R}^n, \nabla f(x) \cdot v = 0\)

and hence \(\nabla f(x) = 0\). By Taylor's theorem (Theorem 2.6), for all \(y \in B_r(x)\), there exists \(\alpha \in ]0, 1[\) such that

\(g(1) = g(0) + g'(0) + \frac{1}{2} g^{(2)}(\alpha).\)

Using the expression

\(g^{(2)}(\alpha) = d^2f(x + \alpha(y - x); y - x; y - x) = Hf(x + \alpha(y - x))(y - x) \cdot (y - x),\)

we get

\(f(y) = f(x) + \nabla f(x) \cdot (y - x) + \frac{1}{2} Hf(x + \alpha(y - x))(y - x) \cdot (y - x).\)

Using the inequality \(f(y) \ge f(x)\) on \(B_r(x)\) and \(\nabla f(x) = 0\), we get

\(\forall y \in B_r(x), \quad Hf(x + \alpha(y - x))(y - x) \cdot (y - x) \ge 0.\)

For all \(v \neq 0\) in \(\mathbb{R}^n\), substitute \(y = x + rv/(2\|v\|)\) in the above inequality to get

$$ \forall 0 \neq v \in \mathbb{R}^n, \quad Hf\left(x + \alpha \frac{r}{2\|v\|} v\right) \frac{v}{\|v\|} \cdot \frac{v}{\|v\|} \ge 0 $$

$$ \Rightarrow \forall v \in \mathbb{R}^n, \quad Hf\left(x + \alpha \frac{r}{2\|v\|} v\right) v \cdot v \ge 0. $$

By continuity of \(Hf\) at \(x\), letting \(r\) go to 0, we get, for all \(v \in \mathbb{R}^n, Hf(x)v \cdot v \ge 0\) and the Hessian matrix \(Hf(x)\) is positive semidefinite.

(ii) It is sufficient to use Taylor's theorem (Theorem 2.6) as in part (i). For all \(y \in V(x)\), there exists \(\alpha \in ]0, 1[\) such that

\(f(y) = f(x) + \nabla f(x) \cdot (y - x) + \frac{1}{2} Hf(x + \alpha(y - x))(y - x) \cdot (y - x).\)