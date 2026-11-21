# COROLLARY 1.4 (Implicit Function Theorem).

Let \(\Omega\) be an open set of \(\mathbb{R}^P \times \mathbb{R}^Q\). Let \(f : (x, y) \in \Omega \mapsto f(x, y) \in \mathbb{R}^Q\) be a \(C^1\) function. Let \(J(x, y)\) denote the matrix of partial derivatives of \(f\) with respect to the variable \(y \in \mathbb{R}^Q\) evaluated at \((x, y) \in \Omega\) (with components \(\partial_{y_j} f_i(x, y)\), for \(i, j \in \{1, ..., Q\}\)). If \(J(\bar{x}, \bar{y})\) is invertible, then there exists

+   - an open set \(\mathscr{W} \subset \mathbb{R}^P\) containing \(\bar{x}\), an open set \(\mathscr{V} \subset \mathbb{R}^Q\) containing \(f(\bar{x}, \bar{y})\), an open set \(\mathscr{W} \subset \Omega \subset \mathbb{R}^P \times \mathbb{R}^Q\) containing \((\bar{x}, \bar{y})\),

+   - and a mapping \(\varphi : \mathscr{W} \times \mathscr{V} \to \mathbb{R}^Q\) of class \(C^1\),

such that for every \(x \in \mathscr{W}\), \(z \in \mathscr{V}\), \(\varphi(x, z)\) is the only solution \(y\) of the equation \(f(x, y) = z\), with \((x, y) \in \mathscr{W}\). In particular, for all \(x \in \mathscr{W}\), \(z \in \mathscr{V}\), we have \(f(x, \varphi(x, z)) = z\).

# PROOF : We apply the inverse function theorem to the mapping defined by

```
\(\Phi : \mathscr{W} \times \mathscr{V} \longrightarrow \mathbb{R}^P \times \mathbb{R}^Q\)
\((x, y) \longmapsto (x, f(x, y)).\)
```

This mapping is indeed of class \(C^1\) and its derivative, which is a continuous linear mapping of \(\mathbb{R}^P \times \mathbb{R}^Q\) onto itself, is associated with the matrix

```
\(\nabla \Phi(x, y) = \begin{pmatrix} \mathbb{I} & 0 \\ J(\bar{x}, y) & J(x, y) \end{pmatrix}\)
```

where \(\mathbb{I}\) is the identity matrix in \(\mathbb{R}^P\) and \(J(\bar{x}, y)\) designates the matrix of \(f\)'s partial derivatives with respect to the variable \(x \in \mathbb{R}^P\) evaluated at \((x, y) \in \Omega\), which has \(Q\) rows and \(P\) columns. This matrix is invertible in \((\bar{x}, \bar{y})\), and its inverse can be expressed in the following form.

```
\(\binom{h}{k} \longmapsto \binom{h}{J(\bar{x}, \bar{y})^{-1}(h - \bar{J}(\bar{x}, \bar{y})k)}.\)
```

The inverse function theorem guarantees the existence of an open set \(\mathscr{W}\) containing \((\bar{x}, \bar{y})\) as well as an open set \(\mathscr{W}\) containing \((\bar{x}, f(\bar{x}, \bar{y}))\), such that \(\Phi\) is a class \(C^1\) diffeomorphism of \(\mathscr{W}\) on \(\mathscr{W}\). Since the first component of \(\Phi(x, y)\) is simply \(x\), the inverse mapping is of the form \(\Phi^{-1}(x, z) = (x, \varphi(x, z))\).

# COROLLARY 1.5 (Constrained optimization, Lagrange Multipliers).

Let \(\Omega\) be an open set of \(\mathbb{R}^P\). Let \(f\) and \(g_1, ..., g_Q\) be \(C^1\) functions defined on \(\Omega\) with values in \(\mathbb{R}\). We define the set

```
\(\mathscr{C} = \{x \in \Omega, g_1(x) = ... = g_Q(x) = 0\}.\)
```