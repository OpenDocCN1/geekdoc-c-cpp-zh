**Example 5.28** Let's redo Example 5.27 using this alternative algorithm for computing proj_U v where v = x^2, U = {a + bx : a, b \in \mathbb{R}} and the inner product is defined by (p|q) = \int_0^1 p(x)q(x) dx. Since U = span(1, x), we seek an a + bx \in U such that

```
$(a + bx|1) = (x^2|1) \quad \text{and} \quad (a + bx|x) = (x^2|x).$
```

```
$\Leftrightarrow \int_0^1 a + bx \, dx = \int_0^1 x^2 \, dx \quad \text{and} \quad \int_0^1 ax + bx^2 \, dx = \int_0^1 x^3 \, dx.$
```

```
$\Leftrightarrow a + \frac{1}{2}b = \frac{1}{3} \quad \text{and} \quad \frac{1}{2}a + \frac{1}{3}b = \frac{1}{4}.$
```

Solving this system yields $a = \frac{1}{6}$ and $b = 1$ and so $\text{proj}_U v = \frac{1}{6} + x$.

With the definition of proj_U v we can acquire some intuition as to why the Gram-Schmidt process produces an orthogonal basis. As in Theorem 5.1, let v_1, ..., v_n be any basis for a Euclidean space V and w_1, ..., w_n be the orthogonal basis produced by the Gram-Schmidt process. Set U_k = span(w_1, ..., w_k) for k = 1, ..., n. Then w_1 = v_1, w_2 = v_2 - proj_{U_1} v_2 and in general

```
$w_{k+1} = v_{k+1} - \text{proj}_{U_k} v_{k+1} \quad \text{for } k = 1, \dots, n-1.$
```

![](bbox=[0.15, 0.5, 0.85, 0.82])

Figure 5.5 The Gram-Schmidt Process.

At each step of the process, we add a new vector w_{k+1} which is orthogonal to all the previous w_1, ..., w_k (see Figure 5.5).