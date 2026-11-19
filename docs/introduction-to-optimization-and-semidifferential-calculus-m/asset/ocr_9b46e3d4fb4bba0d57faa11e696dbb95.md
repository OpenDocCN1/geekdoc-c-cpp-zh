Therefore, $x_0 - z \in S^\perp$. Since $x_0 \in S$ and, by assumption, $z \in (S^\perp)^\perp$, we get

\(\frac{(x_0 - z) \cdot x_0}{\varepsilon_{S^\perp}} = 0 \quad \text{and} \quad \frac{(x_0 - z) \cdot z}{\varepsilon_{S^\perp}} = 0 \implies \|x_0 - z\|^2 = 0.\)

Therefore, $z = x_0 \in S$ and $(S^\perp)^\perp \subset S$. This completes the proof.

(v) follows from parts (iii) and (iv).

Consider the linear map $A : \mathbb{R}^n \rightarrow \mathbb{R}^m$ (that can be represented by an $m \times n$ matrix). Denote by Im $A$ and Ker $A$ the image and the kernel of $A$

\(\text{Im } A \stackrel{\text{def}}{=} \{ y \in \mathbb{R}^m : \exists x \in \mathbb{R}^n \text{ such that } Ax = y \} \subset \mathbb{R}^m \quad (5.2)\)

\(\text{Ker } A \stackrel{\text{def}}{=} \{ x \in \mathbb{R}^n : Ax = 0 \} \subset \mathbb{R}^n. \quad (5.3)\)

The set Ker $A$ is closed by continuity of $A$ and a linear subspace; the set Im $A$ is closed by linearity and the fact that $\mathbb{R}^n$ is finite dimensional.

Define the transposed or adjoint map $A^T : \mathbb{R}^m \rightarrow \mathbb{R}^n$ of $A : \mathbb{R}^n \rightarrow \mathbb{R}^m$ by the following process. For all $y \in \mathbb{R}^m$, the map $x \mapsto y \cdot Ax : \mathbb{R}^n \rightarrow \mathbb{R}$ is linear. Therefore, there exists a unique vector $a(y) \in \mathbb{R}^n$ such that

\(\forall x \in \mathbb{R}^n, \quad a(y) \cdot x = y \cdot Ax\)

and this induces a map

\(y \mapsto A^T y \stackrel{\text{def}}{=} a(y) : \mathbb{R}^m \rightarrow \mathbb{R}^n.\)

that is linear. Indeed, for all $\alpha, \beta$ in $\mathbb{R}$ and $y_1, y_2$ in $\mathbb{R}^m$, we have

\(\begin{aligned} \forall x \in \mathbb{R}^n, \quad a(\alpha y_1 + \beta y_2) \cdot x &= (\alpha y_1 + \beta y_2) \cdot Ax = \alpha y_1 \cdot Ax + \beta y_2 \cdot Ax \ &= a(\alpha y_1) \cdot x + \beta a(y_2) \cdot x \ &= [(\alpha a(y_1) + \beta a(y_2)) \cdot x \ \implies a(\alpha y_1 + \beta y_2) &= \alpha a(y_1) + \beta a(y_2). \end{aligned}\)

By construction, $A^T$ verifies the identity

\(\forall x \in \mathbb{R}^n, y \in \mathbb{R}^m, \quad y \cdot Ax = A^T y \cdot x. \quad (5.4)\)

If $A_{ij} = Ae_i^n \cdot e_j^m$ is the $n \times m$ matrix associated with $A$ for the canonical orthonormal bases $(e_i^n : 1 \le i \le n)$ and $(e_j^m : 1 \le j \le m)$ of $\mathbb{R}^n$ and $\mathbb{R}^m$, then the $m \times n$ matrix associated with $A^T$ is given by $(A^T)_{ij} = A_{ji}$.

# Theorem 5.2. Let $A : \mathbb{R}^n \rightarrow \mathbb{R}^m$ be linear.

+   (i) Then

\((A^T)^T = A \quad (5.5)\)

\([\text{Im } A]^\perp = \text{Ker}(A^T) \quad (5.6)\)

\([\text{Ker } A]^\perp = \text{Im}(A^T). \quad (5.7)\)

+   (ii) The image $AU$ of a (closed) convex set $U$ is (closed) convex; the image $AU$ of a (closed) cone $U$ in $0$ is a (closed) cone in $0$.