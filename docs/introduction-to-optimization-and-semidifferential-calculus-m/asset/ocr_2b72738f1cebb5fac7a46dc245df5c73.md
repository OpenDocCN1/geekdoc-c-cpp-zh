Again, we can always choose $\lambda_0 = 0$ when we have qualification of the constraints (4.14). As in Theorem 3.2, there are sufficient conditions to check that condition.

# Theorem 4.2. Let $m \ge 1, n \ge 1, \text{and } k \ge 1$ be three integers, let

$$ U \stackrel{\text{def}}{=} \left\{ \begin{array}{l} g_i(x) \le 0, 1 \le i \le m \ q_j(x) = 0, 1 \le j \le k \end{array} \right\} $$ (4.26)

be the set of constraints specified by the functions $g_i : \mathbb{R}^n \to \mathbb{R}, 1 \le i \le m, \text{and } g_{m+1} = (q_1, ..., q_k) : \mathbb{R}^n \to \mathbb{R}^k$. Assume that the functions $g_1, ..., g_m$ are Fréchet differentiable at a point $x_0 \in U$ and that the functions $q_1, ..., q_k$ are of class $C^{(1)}$ on a neighborhood of $x_0$.

Condition (4.14) of qualification of the constraints in $x_0$ is verified if any one of the following conditions is verified.

+   (i) The point $x_0$ is a regular point of $g_{m+1}$ and there exists $h^* \in \mathbb{R}^n$ such that $\forall i, 1 \le i \le m, \nabla g_i(x_0) \cdot h^* < 0, \text{and } Dg_{m+1}(x_0)h^* = 0.$ (4.27)

+   (ii) The point $x_0$ is a regular point of $g_{m+1}$, the functions $g_i, i \in I(x_0)$, are convex, and there exists $x^* \in \mathbb{R}^n$ such that $\forall i, 1 \le i \le m, g_i(x^*) < 0, \text{and } Dg_{m+1}(x_0)(x^* - x_0) = 0.$ (4.28)

+   (iii) The point $x_0$ is a regular point of the map $g(x) \stackrel{\text{def}}{=} (g_1(x), ..., g_m(x), q_1(x), ..., q_k(x)) = \sum_{i=1}^m g_i(x)e_i^{m+k} + \sum_{j=1}^k q_j(x)e_{m+j}^{m+k}$ (4.29)

where $\{e_k^{m+k}\}_{k=1}^{m+k}$ is the canonical orthonormal basis of $\mathbb{R}^{m+k}$.

Proof. (i) Since the property is verified for all $i, 1 \le i \le m$, it is verified for all $I(x_0)$. Therefore, by Lemma 4.1(ii), $C^0 \neq \emptyset$.

(ii) For all $i \in I(x_0), g_i(x_0) = 0$. By convexity of $g_i$, $g_i(x^*) \ge g_i(x_0) + \nabla g_i(x_0) \cdot (x^* - x_0)$

and

$\forall i \in I(x_0), \quad 0 > g_i(x^*) \ge \nabla g_i(x_0) \cdot (x^* - x_0).$

Since, by assumption, we also have $Dg_{m+1}(x_0)(x^* - x_0) = 0$, the direction $x^* - x_0$ belongs to $C^0$ and hence $C^0 \neq \emptyset$. By Lemma 4.1(ii), the constraints are qualified.

(iii) Since $x_0$ is a regular point of $g, Dg(x_0) : \mathbb{R}^n \to \mathbb{R}^{m+k}$ is surjective. So there exists $h \in \mathbb{R}^n$ such that

$$ Dg(x_0)h = ((-1, ..., -1, 0, ..., 0)) \Rightarrow \begin{cases} \forall i, 1 \le i \le m, \quad \nabla g_i(x_0) \cdot h = -1 < 0 \ \forall 1 \le j \le k, \quad \nabla q_j(x_0) \cdot h = 0 \end{cases} $$

and hence $C^0 \neq \emptyset$. Again the conclusion follows from part (i).