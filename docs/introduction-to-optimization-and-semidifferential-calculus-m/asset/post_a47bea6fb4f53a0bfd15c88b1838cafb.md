
### (iv) By introducing the Lagrangian

$$
L(x, \lambda, \mu) \stackrel{\text{def}}{=} \lambda_0 f(x) + \sum_{i=1}^m \lambda_i g_i(x) + \sum_{j=1}^k \mu_j q_j(x), \quad (4.22)
$$

there exist \(\lambda_0 \in \mathbb{R}, (\lambda_1, \dots, \lambda_m) \in \mathbb{R}^m, \text{ and } (\mu_1, \dots, \mu_k) \in \mathbb{R}^k\), not all zero, such that

$$
\begin{cases} \lambda_0 \ge 0, \\ \lambda_j \ge 0, \frac{\partial L}{\partial \lambda_j}(x_0, \lambda, \mu) \le 0, \lambda_j \frac{\partial L}{\partial \lambda_j}(x_0, \lambda, \mu) = 0, \quad 1 \le j \le m, \end{cases} \quad (4.23)
$$

$$
\frac{\partial L}{\partial \mu_j}(x_0, \lambda, \mu) = 0, \quad 1 \le j \le k, \quad \frac{\partial L}{\partial x_i}(x_0, \lambda, \mu) = 0, \quad 1 \le i \le n. \quad (4.24)
$$

Proof. (i) As \(x_0 \in U\) is a local minimizer of \(f\) with respect to \(U\),
\(\nabla f(x_0) \in T_U(x_0)^*.\)

Since we have qualification of the constraints at \(x_0\),

$$
T_U(x_0) = \left\{ h \in \mathbb{R}^n : \begin{array}{l} \nabla g_i(x_0) \cdot h = 0, \quad i \in I(x_0) \\ \text{and } \nabla q_j(x_0) \cdot h = 0, \quad 1 \le j \le k \end{array} \right\}.
$$

By Theorem 7.3 of Chapter 4, the dual of \(T_U(x_0)\) is given by

$$
T_U(x_0)^* = \left\{ \sum_{i \in I(x_0)} -\lambda_i \nabla g_i(x_0) + \sum_{j=1}^k -\mu_j \nabla q_j(x_0) : \begin{array}{l} \forall \lambda_i \ge 0, 1 \le i \le m \\ \forall \mu_j \in \mathbb{R}, 1 \le j \le k \end{array} \right\}.
$$

So, there exist \(\{\lambda_i\}_{i \in I(x_0)}, \lambda_i \ge 0\), and \((\mu_1, \dots, \mu_k) \in \mathbb{R}^k\) such that

$$
\nabla f(x_0) + \sum_{i \in I(x_0)} \lambda_i \nabla g_i(x_0) + \sum_{j=1}^k \mu_j \nabla q_j(x_0) = 0.
$$

Since \(g_i(x_0) = 0\) for all \(i \in I(x_0)\), we have \(\lambda_i g_i(x_0) = 0\). For \(i \notin I(x_0)\), choose \(\lambda_i = 0\). Thence, properties (4.16) and (4.17).

(ii) When we do not have qualification of the constraints, then by Lemma 4.1(ii), \(C_0 = \emptyset\) and \(I(x_0) \neq \emptyset\) or the point \(x_0\) is not a regular point of \(g_{m+1}\) and by Lemma 4.1(iii), there exist \(\{\lambda_i\}_{i \in I(x_0)}, \lambda_i \ge 0\), and \((\mu_1, \dots, \mu_k) \in \mathbb{R}^k\), not all zero, such that

$$
\sum_{i \in I(x_0)} \lambda_i \nabla g_i(x_0) + \sum_{j=1}^k \mu_j \nabla q_j(x_0) = 0. \quad (4.25)
$$

Since \(g_j(x_0) = 0\) for all \(j \in I(x_0)\), we have \(\lambda_j g_j(x_0) = 0\). For \(j \notin I(x_0)\), choose \(\lambda_j = 0\). Thence, properties (4.18) and (4.19).

(iii) If we have qualification of the constraints, we know from part (i) that we can choose \(\lambda_0 = 1\). If we do not have qualification of the constraints, we use part (ii) with \(\lambda_0 = 0\), but, in that case, we know that there exists at least one \(\lambda_i, 1 \le i \le m\), or a \(\mu_j, 1 \le j \le k\), that is non zero. This completes the argument.

(iv) This is a straightforward rewriting of part (ii).

Again, we can always choose $\lambda_0 = 0$ when we have qualification of the constraints (4.14). As in Theorem 3.2, there are sufficient conditions to check that condition.

### Theorem 4.2. Let $m \ge 1, n \ge 1, \text{and } k \ge 1$ be three integers, let

$$
U \stackrel{\text{def}}{=} \left\{ \begin{array}{l} g_i(x) \le 0, 1 \le i \le m \\ q_j(x) = 0, 1 \le j \le k \end{array} \right\} \quad (4.26)
$$

be the set of constraints specified by the functions $g_i : \mathbb{R}^n \to \mathbb{R}, 1 \le i \le m, \text{and } g_{m+1} = (q_1, ..., q_k) : \mathbb{R}^n \to \mathbb{R}^k$. Assume that the functions $g_1, ..., g_m$ are Fréchet differentiable at a point $x_0 \in U$ and that the functions $q_1, ..., q_k$ are of class $C^{(1)}$ on a neighborhood of $x_0$.

Condition (4.14) of qualification of the constraints in $x_0$ is verified if any one of the following conditions is verified.

- (i) The point $x_0$ is a regular point of $g_{m+1}$ and there exists $h^* \in \mathbb{R}^n$ such that $\forall i, 1 \le i \le m, \nabla g_i(x_0) \cdot h^* < 0, \text{and } Dg_{m+1}(x_0)h^* = 0.$ (4.27)

- (ii) The point $x_0$ is a regular point of $g_{m+1}$, the functions $g_i, i \in I(x_0)$, are convex, and there exists $x^* \in \mathbb{R}^n$ such that $\forall i, 1 \le i \le m, g_i(x^*) < 0, \text{and } Dg_{m+1}(x_0)(x^* - x_0) = 0.$ (4.28)

- (iii) The point $x_0$ is a regular point of the map $g(x) \stackrel{\text{def}}{=} (g_1(x), ..., g_m(x), q_1(x), ..., q_k(x)) = \sum_{i=1}^m g_i(x)e_i^{m+k} + \sum_{j=1}^k q_j(x)e_{m+j}^{m+k}$ (4.29)

where $\{e_k^{m+k}\}_{k=1}^{m+k}$ is the canonical orthonormal basis of $\mathbb{R}^{m+k}$.

Proof. (i) Since the property is verified for all $i, 1 \le i \le m$, it is verified for all $I(x_0)$. Therefore, by Lemma 4.1(ii), $C^0 \neq \emptyset$.

(ii) For all $i \in I(x_0), g_i(x_0) = 0$. By convexity of $g_i$, $g_i(x^*) \ge g_i(x_0) + \nabla g_i(x_0) \cdot (x^* - x_0)$

and

$\forall i \in I(x_0), \quad 0 > g_i(x^*) \ge \nabla g_i(x_0) \cdot (x^* - x_0).$

Since, by assumption, we also have $Dg_{m+1}(x_0)(x^* - x_0) = 0$, the direction $x^* - x_0$ belongs to $C^0$ and hence $C^0 \neq \emptyset$. By Lemma 4.1(ii), the constraints are qualified.

(iii) Since $x_0$ is a regular point of $g, Dg(x_0) : \mathbb{R}^n \to \mathbb{R}^{m+k}$ is surjective. So there exists $h \in \mathbb{R}^n$ such that

$$
Dg(x_0)h = ((-1, ..., -1, 0, ..., 0)) \Rightarrow \begin{cases} \forall i, 1 \le i \le m, \quad \nabla g_i(x_0) \cdot h = -1 < 0 \\ \forall 1 \le j \le k, \quad \nabla q_j(x_0) \cdot h = 0 \end{cases}
$$

and hence $C^0 \neq \emptyset$. Again the conclusion follows from part (i).

### Example 4.1.

Find the minimum of

$$
f(x_1, x_2, x_3) \stackrel{\text{def}}{=} x_1^2 + 2x_2^2 + 4x_3^2
$$

with respect to

$$
U \stackrel{\text{def}}{=} \left\{ (x_1, x_2, x_3) : \begin{array}{l} x_i \ge 0, \ 1 \le i \le 3 \\ x_1 + x_2 + x_3 = 1 \end{array} \right\}.
$$

There exists a minimizer since \(f\) is continuous and \(U\) is compact, \(0 \le x_i \le 1, 1 \le i \le 3\). Introduce the constraint functions

$$
g_i(x) = -x_i, \quad 1 \le i \le 3
$$

$$
g_4(x) = x_1 + x_2 + x_3 - 1.
$$

All functions \(f, g_1, \dots, g_4\) are \(C^{(1)}\) in \(\mathbb{R}^3\) and the points of \(U_4\) are regular points of \(g_4\) since

$$
\nabla g_4(x) = (1, 1, 1) \neq (0, 0, 0)
$$

and \(h \mapsto \nabla g_4(x) \cdot h\) is surjective for all \(x \in \mathbb{R}^3\). On the other hand, it is easy to check that the set

$$
\{ h \in \mathbb{R}^3 : \nabla g_i(x) \cdot h < 0, \ i = 1, 2, 3, \text{ and } \nabla g_4(x) \cdot h = 0 \}
$$

is empty for all \(x \in \mathbb{R}^3\) since

$$
\nabla g_i(x) \cdot h = -h_i, \quad 1 \le i \le 3, \quad \text{and} \quad \nabla g_4(x) \cdot h = h_1 + h_2 + h_3
$$

would imply

$$
h_i > 0, \ i = 1, 2, 3, \quad \text{and} \quad h_1 + h_2 + h_3 = 0
$$

that is impossible. So, condition (ii) of Theorem 4.2 does not apply. In addition, there are no regular points in dimension 3 for a vector function with 4 components and only 3 variables. Condition (i) of Theorem 4.2 does not apply either.

So, we have no a priori information on \(\lambda_0\). By Theorem 4.1(iii),

$$
\exists (\lambda_0, \lambda_1, \lambda_2, \lambda_3, \lambda_4) \neq (0, 0, 0, 0, 0)
$$

such that \(\lambda_0 \ge 0, \lambda_i \ge 0, i = 1, 2, 3, \lambda_4 \in \mathbb{R}\),

$$
\lambda_i x_i = 0 \quad \text{and} \quad x_j \ge 0, \quad 1 \le i \le 3 \tag{4.30}
$$

$$
x_1 + x_2 + x_3 = 1 \tag{4.31}
$$

$$
\lambda_0 \nabla f(x) + \sum_{i=1}^4 \lambda_i \nabla g_i(x) = 0.
$$

The last equation reduces to

$$
\lambda_0(2x_1, 4x_2, 8x_3) - (\lambda_1, \lambda_2, \lambda_3) + \lambda_4(1, 1, 1) = 0. \tag{4.32}
$$

If \(\lambda_0 = 0\), then from (4.32),

$$
\lambda_1 = \lambda_2 = \lambda_3 = \lambda_4
$$

and from (4.30),

$$
0 = \sum_{i=1}^3 \lambda_i x_i = \lambda_4(x_1 + x_2 + x_3) = \lambda_4 \Rightarrow \lambda_4 = 0.
$$

So all the multipliers are zero, which contradicts the conclusion of the theorem. So, we can choose $\lambda_0 = 1$. Inner product equation (4.32) and $x = (x_1, x_2, x_3)$

$$
2x_1^2 + 4x_2^2 + 8x_3^2 - \lambda_1 x_1 - \lambda_2 x_2 - \lambda_3 x_3 + \lambda_4(x_1 + x_2 + x_3) = 0.
$$

But, from (4.30) and (4.31),

$$
2(x_1^2 + 2x_2^2 + 4x_3^2) + \lambda_4 = 0.
$$

We draw two conclusions:

$$
f(x_1, x_2, x_3) = x_1^2 + 2x_2^2 + 4x_3^2 = -\lambda_4 / 2,
$$

and since

$$
x_1 + x_2 + x_3 = 1, \quad x_1^2 + 2x_2^2 + 4x_3^2 > 0 \implies \lambda_4 < 0.
$$

Now, from (4.32), if $x_i = 0$ for some $i$, then $\lambda_i = \lambda_4 < 0$; this contradicts the conclusion of the theorem that says that $\lambda_i \ge 0$. So

$$
\forall i = 1, 2, 3, \quad x_i > 0 \text{ and } \lambda_i = 0 \text{ (from (4.30))}.
$$

Therefore, from (4.32),

$$
x_1 = -\lambda_4 / 2, \quad x_2 = -\lambda_4 / 4, \quad x_3 = -\lambda_4 / 8.
$$

Finally, from (4.31),

$$
1 = x_1 + x_2 + x_3 = -\frac{\lambda_4}{8}[4 + 2 + 1] = -\frac{7}{8}\lambda_4 \Rightarrow \lambda_4 = -\frac{8}{7}
$$

and

$$
x_1 = \frac{4}{7}, \quad x_2 = \frac{2}{7}, \quad x_3 = \frac{1}{7}, \quad -\frac{\lambda_4}{2} = \frac{4}{7};
$$

So, the minimum of the function $f$ with respect to $U$ is $4/7$ and the minimizer is $x = (4/7, 2/7, 1/7)$.

Since the constraint functions are linear or affine and the objective function is quadratic and strictly convex, the necessary condition with $\lambda_0 = 1$ is also sufficient by Theorem 4.12(ii) of Chapter 4.

### Example 4.2.

To show that $n \ge 1$,

$$
\left( \prod_{i=1}^n x_i \right)^{1/n} \le \frac{1}{n} \sum_{i=1}^n x_i, \quad \forall x_i \ge 0, \quad i = 1, \dots, n. \quad (4.33)
$$
