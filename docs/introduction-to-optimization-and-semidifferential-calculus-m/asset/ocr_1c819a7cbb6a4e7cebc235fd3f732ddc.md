It is of class \(C^{(2)}\) on \(\mathbb{R}^2\) since it is polynomial. It also has a bounded lower section.

To see this consider the lower section

```
\(F_1 \stackrel{\text{def}}{=} \{(x_1, x_2) \in \mathbb{R}^2 : 100(x_2 - x_1^2)^2 + (1 - x_1)^2 \le 1\}.\)
```

\(F_1 \neq \varnothing\) since \((0, 0) \in F_1\) and for any \((x_1, x_2) \in F_1\),

```
\(|1 - x_1| \le 1 \text{ and } 10|x_2 - x_1^2| \le 1 \Rightarrow |x_1| \le 2 \text{ and } 10|x_2| \le 41.\)
```

By Theorem 5.3(i) of Chapter 2, there are global minimizers on \(\mathbb{R}^2\). To find them, compute \(\nabla f(x)\) and \(Hf(x)\):

```
\(\nabla f(x) = \begin{bmatrix} 200(x_2 - x_1^2)(-2x_1) - 2(1 - x_1) \\ 200(x_2 - x_1^2) \end{bmatrix}\)
```

```
\(Hf(x) = \begin{bmatrix} -400x_2 + 1200x_1^2 + 2 & -400x_1 \\ -400x_1 & 200 \end{bmatrix}.\)
```

The zeros of the gradient are solution of the system

```
\(200(x_2 - x_1^2)(-2x_1) - 2(1 - x_1) = 0\)
```

```
\(200(x_2 - x_1^2) = 0.\)
```

From the second identity \(x_2 = x_1^2\) and from the first one (by using \(x_2 = x_1^2\)), \(x_1 = 1\) and we get only the point \((x_1, x_2) = (1, 1)\). Compute \(Hf\) on \((1, 1)\).

```
\(Hf(1, 1) = \begin{bmatrix} 802 & -400 \\ -400 & 200 \end{bmatrix}.\)
```

and check the positive definiteness of \(Hf(1, 1)\). Indeed

```
\(Hf(1, 1)v \cdot v = 802v_1^2 - 800v_1v_2 + 200v_2^2 = 200 \left[ v_2^2 - 4v_1v_2 + \frac{802}{200}v_1^2 \right]\)
\(= 200[(v_2 - 2v_1)^2 - 4v_1^2 + 4.01v_1^2] = 200[(v_2 - 2v_1)^2 + 0.01v_1^2] \ge 0.\)
```

Therefore, \(Hf(1, 1) \succeq 0\). To show that \(Hf(1, 1) \succ 0\), it remains to show that

```
\(Hf(1, 1)v \cdot v = 0 \Rightarrow v = 0.\)
```

Here, \(Hf(1, 1)v \cdot v = 0\) implies

```
\((v_2 - 2v_1)^2 = 0 \text{ and } v_1^2 = 0 \Rightarrow v_1 = 0 \text{ and } v_2 = 2v_1 \Rightarrow v = 0.\)
```

Finally, \(Hf(1, 1) \succ 0\) and \((1, 1)\) is the unique local minimizer of \(f\). Since we have already established the existence of global minimizers of \(f\) and that the point \((1, 1)\) is the unique point satisfying the conditions \(\nabla f(1, 1) = 0\) and \(Hf(1, 1) \succeq 0\), it is the unique global minimizer of \(f\) on \(\mathbb{R}^2\).