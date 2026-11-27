
- c. See answers to Parts (a) and (b).

- 4.41 a. See the proof of Lemma 10.5.3.

- b. See the proof of Theorem 10.5.4.

- c. Let $P_d$ denote the given problem and note that since this problem is convex, the KKT conditions are sufficient for optimality. Hence, it is sufficient to produce a KKT solution to Problem $P_d$ of the given form $\hat{d}$. Toward this end, consider the KKT conditions for Problem $P_d$:

\(\nabla F(\bar{x}) + A'_1 v + 2du = 0 \quad (1)\)
\(A_1 d = 0 \quad (2)\)
\(\|d\|^2 \le 1, u \ge 0, u(\|d\|^2 - 1) = 0.\)

Premultiplying (1) by $A_1$ and using (2), we get

$A_1 \nabla F(\bar{x}) + A_1 A'_1 v = 0.$

Since $A_1$ is of full (row) rank, $A_1 A'_1$ is nonsingular, and so we get

$v = -(A_1 A'_1)^{-1} A_1 \nabla F(\bar{x}). \quad (3)$

Thus, (1) yields

$2du = -P \nabla F(\bar{x}) = \overline{d}. \quad (4)$

Hence, if $\overline{d} = 0$, we can take $d = \hat{d} = 0$ and $u = 0$, which together with (3) yields $\hat{d} = 0$ as a KKT point (hence, an optimum to $P_d$, with say, $\hat{\lambda} \equiv 1$). On the other hand, if $\overline{d} \neq 0$, then let $\hat{d} = \frac{\overline{d}}{\|\overline{d}\|}$, $u = \frac{\|\overline{d}\|}{2}$, and let $v$ be given by (3). Thus, noting that $A_1 \hat{d} = 0$ since $A_1 P = 0$, we get that $\hat{d}$ is a KKT point and hence an optimum to $P_d$ (with $\hat{\lambda} \equiv \|\overline{d}\| > 0$).

- d. If \( A = -I_n \), then \( A_1 \) is an \( m \times n \) submatrix of \( -I_n \), where \( m \) is the number of variables that are equal to zero at the current solution \( \bar{x} \). Then \( A_1 A_1^T = I_m \), and \( A_1^T A_1 = \begin{bmatrix} I_m & 0 \\ 0 & 0 \end{bmatrix} \). Therefore,
\( P = \begin{bmatrix} 0 & 0 \\ 0 & I_{n-m} \end{bmatrix} \), and \( \bar{d}_j = 0 \) if \( \bar{x}_j = 0 \), and \( \bar{d}_j = -\frac{\partial \tilde{f}(\bar{x})}{\partial x_j} \) if \( \bar{x}_j > 0 \). Hence, \( \bar{d} \) is the projection of \( -\nabla f(\bar{x}) \) onto the nullspace of the active (nonnegativity) constraints.

## 4.4.3

Note that \( C = \{d : Ad = 0\} \) is the nullspace of \( A \), and \( P \) is the projection matrix onto the nullspace of \( A \). If \( d \in C \), then \( Pd = d \), and so, \( d = Pw \) with \( w = d \). On the other hand, if \( d = Pw \) for some \( w \in R^n \), we have that \( Ad = APw = 0 \) since \( AP = 0 \). Hence, \( d \in C \). This shows that \( d \in C \) if and only if there exists a \( w \in R^n \) such that \( Pw = d \). Next, we show that if \( H \) is a symmetric matrix, then \( d^T H d \ge 0 \) for all \( d \in C \) if and only if \( P^T H P \) is positive semidefinite.

(\(\Rightarrow\)) Suppose that \( d^T H d \ge 0 \) for all \( d \in C \). Consider any \( w \in R^n \) and let \( d = Pw \). Then \( Ad = APw = 0 \) since \( AP = 0 \), and so \( d \in C \). Thus \( d^T H d \ge 0 \), which yields \( w^T P^T H P w \ge 0 \) for any \( w \in R^n \). Hence, the matrix \( P^T H P \) is positive semidefinite.

(\(\Leftarrow\)) If \( w^T P^T H P w \ge 0 \) for all \( w \in R^n \), then in particular for any \( d \in C \), we have \( d^T P^T H P d \ge 0 \), which gives \( d^T H d \ge 0 \) since for any \( d \in C \) we have \( Pd = d \).

## 5.1 Let $T$ denote the cone of tangents of $S$ at $\bar{x}$ as given in Definition 5.1.1.

- a. Let $W$ denote the set of directions defined in this part of the exercise. That is, $d \in W$ if there exists a nonzero sequence $\{\beta_k\}$ convergent to zero, and a function $\alpha: R \to R^n$ that converges to 0 as $\beta \to 0$, such that $\bar{x} + \beta_k d + \beta_k \alpha(\beta_k) \in S$ for any $k$. We need to show that $W = T$. First, note that $0 \in W$ and $0 \in T$. Now, let $d$ be a nonzero vector from the set $T$. Then there exist a positive sequence $\{\lambda_k\}$ and a sequence $\{x_k\}$ of points from $S$ convergent to $\bar{x}$ such that $d = \lim_{k \to \infty} \lambda_k (x_k - \bar{x})$. Without loss of generality, assume that $x_k \neq \bar{x}, \forall k$ (since $d \neq 0$). Therefore, for this sequence $\{x_k\}$, consider the nonzero sequence $\{\beta_k\}$ such that $\beta_k d$ is the projection of $x_k - \bar{x}$ onto the vector $d$. Hence, $\{\beta_k\} \to 0^+$. Furthermore, let $y_k \equiv (x_k - \bar{x}) - \beta_k d$. Because of the projection operation, we have that

$$\|x_k - \bar{x}\|^2 = \beta_k^2 \|d\|^2 + \|y_k\|^2$$

i.e., $$\frac{\|y_k\|^2}{\beta_k^2} = \|d\|^2 \left[ \frac{\|x_k - \bar{x}\|^2}{\beta_k^2 \|d\|^2} - 1 \right]$$ (1)

But we have that $\frac{\beta_k \|d\|}{\|x_k - \bar{x}\|} = \cos(\gamma_k)$, where $\gamma_k$ is the angle between $(x_k - \bar{x})$ and $d$. Since $d \in T$, we have that $\gamma_k \to 0$ and so $\cos(\gamma_k) \to 1$ and thus $\frac{\|y_k\|}{\beta_k} \to 0$ from (1). Consequently, we can define $\alpha: R \to R^n$ such that $\beta_k \alpha(\beta_k) = y_k$ so that $x_k = \bar{x} + \beta_k d + \beta_k \alpha(\beta_k) \in S, \forall k, \text{ with } \alpha(\beta_k) = y_k / \beta_k \to 0 \text{ as } \beta_k \to 0. \text{ Hence, } d \in W.$

Next, we show that if \(d \in W\), then \(d \in T\). For this purpose, let us note that if \(d \in W\), then the sequence \(\{x_k\} \subseteq S\), where \(x_k = \bar{x} + \beta_k d + \beta_k \alpha(\beta_k)\), converges to \(\bar{x}\), and moreover, the sequence \(\left\{ \frac{1}{\beta_k} (x_k - \bar{x}) - d \right\}\) converges to the zero vector. This shows that there exists a sequence \(\{\lambda_k\}\), where \(\lambda_k = \frac{1}{\beta_k}\), and a sequence \(\{x_k\}\) of points from \(S\) convergent to \(\bar{x}\) such that \(d = \lim_{k \to \infty} \lambda_k (x_k - \bar{x})\). This means that \(d \in T\), and so the proof is complete.

- b. Again, let \(W\) denote the set of directions defined in this part of the exercise. That is, \(d \in W\) if there exists a nonnegative scalar \(\lambda\) and a sequence \(\{x_k\}\) of points from \(S\) convergent to \(\bar{x}\), \(x_k \neq \bar{x}\) for all \(k\) such that \(d = \lim_{k \to \infty} \lambda \frac{x_k - \bar{x}}{\|x_k - \bar{x}\|}\). Again in this case, we have \(0 \in W\) and \(0 \in T\), and so let \(d\) be a nonzero vector in \(T\). Then there exists a sequence \(\{x_k\}\) of points from \(S\) different from \(\bar{x}\) and a positive sequence \(\{\lambda_k\}\) such that \(x_k \to \bar{x}\), and \(d = \lim_{k \to \infty} \lambda_k \left\| x_k - \bar{x} \right\| \frac{x_k - \bar{x}}{\|x_k - \bar{x}\|}\). Under the assumption that \(d \in T\), the sequence \(\left\{ \lambda_k \| x_k - \bar{x} \| \right\}\) is contained in a compact set. Therefore, it must have a convergent subsequence. Without loss of generality, assume that the sequence \(\left\{ \frac{x_k - \bar{x}}{\|x_k - \bar{x}\|} \right\}\) itself is convergent. If so, then we conclude that \(d = \lim_{k \to \infty} \lambda \frac{x_k - \bar{x}}{\|x_k - \bar{x}\|}\), where \(\lambda = \|d\|\). Hence, \(d \in W\).

Conversely, let \( d \in W \), where again, \( d \neq 0 \). Then we can simply take \(\lambda_k = \frac{\lambda}{\|x_k - \bar{x}\|} > 0\) to readily verify that \( d \in T \). This completes the proof. \(\square\)

### 5.12

- a. See the proof of Theorem 10.1.7.

- b. By Part (a), \(\bar{x}\) is a FJ point. Therefore, there exist scalars \( u_0 \) and \( u_i \) for \( i \in I \), such that

\( u_0 \nabla f(\bar{x}) + \sum_{i \in I} u_i \nabla g_i(\bar{x}) = 0, \quad u_0 \ge 0, u_i \ge 0 \text{ for } i \in I, (u_0, u_i \text{ for } i \in I) \neq 0. \)

If \( u_0 = 0 \), then the system

\( \sum_{i \in I} u_i \nabla g_i(\bar{x}) = 0, \quad u_i \ge 0 \text{ for } i \in I \)

has a nonzero solution. Then, by Gordan's Theorem, no vector \( d \) exists such that \( \nabla g_i(\bar{x})'d < 0 \) for all \( i \in I \). This means that \( G_0 = \emptyset \), and so \( cl(G_0) = \emptyset \), whereas \( G' \neq \emptyset \) (since \( 0 \in G' \)). This contradicts Cottle's constraint qualification.

### 5.13

- a. \(\bar{x} = [1 \ 0]', I = \{1, 2\}, \nabla g_1(\bar{x}) = [2 \ 0]', \nabla g_2(\bar{x}) = [0 \ -1]\). The gradients of the binding constraints are linearly independent; hence, the linear independence constraint qualification holds. This implies that Kuhn-Tucker's constraint qualification also holds (see Figure 5.2 in the text and its associated comments).

- b. If \(\bar{x} = [1 \ 0]',\) then the KKT conditions yields:

\[
-1 + 2u_1 = 0
\]
\[
-u_2 = 0,
\]

i.e., \( u_1 = \frac{1}{2} \) and \( u_2 = 0 \). Since the Lagrange multipliers are nonnegative, we conclude that \(\bar{x}\) is a KKT point.
