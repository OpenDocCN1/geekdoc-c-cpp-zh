by homogeneity, and finally

```
\frac{f(x_k^i) - f(x_k^{i-1})}{t_k} = (w_k - v)_i \partial_i f(x_k^{i-1} + a_k^i t_k(w_k)e_i) + v_i \partial_i f(x_k^{i-1} + a_k^i t_k(w_k)e_i)
\frac{f(x_k^i) - f(x_k^{i-1})}{t_k} - \partial_i f(x) v_i = (w_k - v)_i \partial_i f(x_k^{i-1} + a_k^i t_k(w_k)e_i)
+ v_i \left[ \partial_i f(x_k^{i-1} + a_k^i t_k(w_k)e_i) - \partial_i f(x) \right].
```

But, by construction, for all i,

```
\|x_k^{i-1} + a_k^i t_k(w_k)e_i - x\| = \left\| \sum_{j=1}^{i-1} (x_k^j - x_k^{j-1}) + a_k^i t_k(w_k)e_i \right\|
= \left\| \sum_{j=1}^{i-1} t_k(w_k)_j e_j + a_k^i t_k(w_k)_i e_i \right\| = t_k \left\{ \sum_{j=1}^{i-1} |(w_k)_j|^2 + |a_k^i(w_k)_i|^2 \right\}^{1/2}
\le t_k \left\{ \sum_{j=1}^i |(w_k)_j|^2 \right\}^{1/2} \le t_k \left\{ \sum_{j=1}^n |(w_k)_j|^2 \right\}^{1/2} = t_k \|w_k\|
```

which goes to zero as \(w_k \to v\) and \(t_k \searrow 0\) and since \(\partial_i f(y)\) is continuous at \(x\), \(\partial_i f(x_k^{i-1} + a_k^i t_k(w_k)e_i) \to \partial_i f(x)\), and \(q_k\) goes to zero as \(k\) goes to infinity. We have shown that, for all \(v \in \mathbb{R}^n\), \(df(y; v) = L(x; v)\) that is linear in \(v\) by definition of \(L(x)\). This proves that \(f\) is Fréchet differentiable at \(x\).

(ii) Results for U follow from the results in part (i) at x. It remains to prove the continuity of the maps (3.55). As the expression of the gradient \(\nabla f(y)\) is

```
\(\nabla f(y) = \sum_{i=1}^n df(y; e_i)e_i.\)
```

it is continuous on U as the sum of n functions continuous on U by assumption on the partial derivatives \(\partial_i f(y) = df(y; e_i)\). Since f is Fréchet differentiable on U, for all y in U,

```
\(\forall w \in \mathbb{R}^n, \quad df(y; w) = \nabla f(y) \cdot w = L(y)w.\)
```

Given an arbitrary pair (x, v) in \(U \times \mathbb{R}^n\) and another pair (y, w) in \(U \times \mathbb{R}^n\), estimate the difference

```
df(y; w) - df(x; v) = df(y; w) - df(x; w) + df(x; w) - df(x; v)
\Rightarrow |df(y; w) - df(x; v)| \le \|\nabla f(y) - \nabla f(x)\| \cdot \|w\| + \|\nabla f(x)\| \|w - v\|.
```

Since x is fixed, there exists a constant c > 0 such that \(\|\nabla f(x)\| \le c\) and for all \(\varepsilon > 0\) and all w such that \(\|w - v\| \le \varepsilon/(2c)\), we have

```
\(\|\nabla f(x)\| \|w - v\| \le \varepsilon/2 \text{ and } \|w\| \le \|v\| + \varepsilon/(2c).\)
```