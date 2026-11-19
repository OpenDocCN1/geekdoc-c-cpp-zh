The assumption (3.12) of qualification of the constraints allows the choice \(\lambda_0 = 1\) as coefficient of \(\nabla f(x_0)\) and thus reduces the search of multipliers. However, failure of the qualification of the constraints does not prevent choosing \(\lambda_0 = 1\) as illustrated in the next example.

# Example 3.2.

Consider the objective function

```
\(f(x_1, x_2) \stackrel{\text{def}}{=} (x_1 - 1)^2 + x_2^2\)
```

and the set \(U\) specified by the three constraint functions of Example 3.1:

```
\(g_1(x) = -x_1, g_2(x) = -x_2, g_3(x) = -(x_1)^3 + x_2\)
```

```
\(U = \{(x_1, x_2) : g_1(x) \le 0, g_2(x) \le 0, g_3(x) \le 0\}.\)
```

We have seen that there is no qualification of the constraints at \((1, 0) \in U\) since

```
\(T_U(1, 0) = \{(h_1, 0) : \forall h_1 \ge 0\}\)
```

```
\(\left\{ h \in \mathbb{R}^2 : \nabla g_2(1, 0) \cdot h \le 0 \text{ and } \nabla g_3(1, 0) \cdot h \le 0 \right\} = \{(h_1, 0) : \forall h_1 \in \mathbb{R}\}.\)
```

By choosing \(\lambda_1 = 0, \lambda_2 = 1, \text{and } \lambda_3 = 1\), it is easy to check that

```
\(\lambda_1 \nabla g_1(1, 0) + \lambda_2 \nabla g_2(1, 0) + \lambda_3 \nabla g_3(1, 0) = 0 \begin{bmatrix} -1 \\ 0 \end{bmatrix} + 1 \begin{bmatrix} 0 \\ -1 \end{bmatrix} + 1 \begin{bmatrix} 0 \\ 1 \end{bmatrix} = 0.\)
```

However,

```
\(\nabla f(x_1, x_2) = 2(x_1 - 1, x_2) \Rightarrow \nabla f(1, 0) = (0, 0)\)
```

and we can choose \(\lambda_0 = 1\) that yields

```
\(\nabla f(1, 0) + \lambda_1 \nabla g_1(1, 0) + \lambda_2 \nabla g_2(1, 0) + \lambda_3 \nabla g_3(1, 0) = 0.\)
```

Since the qualification of the constraints (3.12) allows the choice of \(\lambda_0 = 1\), it is interesting to look for simple sufficient conditions to get it. The next theorem gives three such conditions. The first one is nothing but \(C \neq \emptyset\) and the other two imply \(C \neq \emptyset\).

# Theorem 3.2.

Given functions \(g_j : \mathbb{R}^n \to \mathbb{R}, 1 \le j \le m\), let \(U\) be defined by (3.1). Assume that the functions \(g_j\) are Fréchet differentiable at a point \(x_0 \in U\). Then, condition \(C \neq \emptyset\) of Lemma 3.1 and condition (3.12) of qualification of the constraints are verified if any one of the following conditions is verified.

+   (i) There exists \(h^* \in \mathbb{R}^n\) such that \(\forall j, 1 \le j \le m, \nabla g_j(x_0) \cdot h^* < 0\). (3.25)

+   (ii) (Slater's condition) The functions \(g_j, 1 \le j \le m\), are convex and \(\exists x^* \in \mathbb{R}^n \text{ such that } \forall j, 1 \le j \le m, g_j(x^*) < 0\). (3.26)

+   (iii) The point \(x_0\) is a regular point of \(g = (g_1, \dots, g_m)\).