
因此

\[
\forall x \in \mathbb{R}^n, \quad L(x, \hat{\lambda}, \hat{\mu}) = L(\hat{x}, \hat{\lambda}, \hat{\mu}) + \frac{1}{2} \underbrace{Q(x - \hat{x}) \cdot (x - \hat{x})}_{\ge 0} \ge L(\hat{x}, \hat{\lambda}, \hat{\mu})
\]
\[
\forall (\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k, \quad L(\hat{x}, \lambda, \mu) = L(\hat{x}, \hat{\lambda}, \hat{\mu}) + \underbrace{(A\hat{x} - \alpha) \cdot \lambda}_{\le 0} + \underbrace{\dots}_{\ge 0} \le L(\hat{x}, \hat{\lambda}, \hat{\mu})
\]
\[
\Rightarrow \forall (x, \lambda, \mu) \in \mathbb{R}^n \times \mathbb{R}_+^m \times \mathbb{R}^k, \quad L(\hat{x}, \lambda, \mu) \le L(\hat{x}, \hat{\lambda}, \hat{\mu}) \le L(x, \hat{\lambda}, \hat{\mu})
\]

和 \((\hat{x}, \hat{\lambda}, \hat{\mu})\) 是 \(L\) 的鞍点。反之，如果 \(U \neq \emptyset\) 且 \((\hat{x}, \hat{\lambda}, \hat{\mu})\) 是 \(L\) 的鞍点，鞍点方程得出 \(\hat{x} \in U\) 且

\[
f(\hat{x}) = L(\hat{x}, \hat{\lambda}, \hat{\mu}) = \inf_{x \in \mathbb{R}^n} \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu) = \inf_{x \in U} f(x).
\]

(iii) 一般来说，对于 \(x \in \mathbb{R}^n\),

\[
\sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu) = \begin{cases} f(x), & \text{如果 } x \in U \\ +\infty, & \text{如果 } x \notin U \end{cases}
\]
\[
\Rightarrow \inf_{x \in \mathbb{R}^n} \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu) = \inf_{x \in U} f(x)
\]

当 \(U \neq \emptyset\) 时为有限，当 \(U = \emptyset\) 时为 \(+\infty\)。

如果 \(U \neq \emptyset\)，则对于所有 \((\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k\),

\[
\inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) \le \inf_{x \in U} L(x, \lambda, \mu) \le \inf_{x \in U} \sup_{x' \in U} L(x', \lambda, \mu) = \inf_{x \in U} f(x) < +\infty
\]
\[
\Rightarrow \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) \le \inf_{x \in \mathbb{R}^n} \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu) < +\infty. \quad (7.103)
\]

考虑原点处的闭凸锥：\(C \stackrel{\text{定义}}{=} A^T \mathbb{R}_+^m + B^T \mathbb{R}^k + Q \mathbb{R}^n\)。如果 \(-q \notin C\)，则存在 \((\hat{\lambda}, \hat{\mu}, \hat{x}) \in \mathbb{R}_+^m \times \mathbb{R}^k \times \mathbb{R}^n\)，它是 \(\|q + A^T \hat{\lambda} + B^T \hat{\mu} + Q \hat{x}\|^2\) 相对于 \((\lambda, \mu, x) \in \mathbb{R}_+^m \times \mathbb{R}^k \times \mathbb{R}^n\) 的一个最小化器。从推论 1(iii) 到定理 3.2

\[
\forall (\lambda, \mu, x) \in \mathbb{R}_+^m \times \mathbb{R}^k \times \mathbb{R}^n, \quad (q + A^T \hat{\lambda} + B^T \hat{\mu} + Q \hat{x}) \cdot (A^T \lambda + B^T \mu + Q x) \ge 0
\]
\[
(q + A^T \hat{\lambda} + B^T \hat{\mu} + Q \hat{x}) \cdot (A^T \hat{\lambda} + B^T \hat{\mu} + Q \hat{x}) = 0 \quad (7.104)
\]

\[
\Rightarrow \begin{cases} B [q + A^T \hat{\lambda} + B^T \hat{\mu} + Q \hat{x}] = 0, \\ Q [q + A^T \hat{\lambda} + B^T \hat{\mu} + Q \hat{x}] = 0, \\ \text{且 } A [q + A^T \hat{\lambda} + B^T \hat{\mu} + Q \hat{x}] \in \mathbb{R}_+^m \end{cases} \quad (7.105)
\]

\[
\Rightarrow \forall n \in \mathbb{N}, \quad z_n \stackrel{\text{定义}}{=} n(q + A^T \bar{\lambda} + B^T \bar{\mu} + Q \bar{x}) \in \mathbb{R}_+^n \cap \text{核 } B \cap \text{核 } Q.
\]

由于 \(U \neq \emptyset\)，任选 \(\bar{x} \in U\) 并考虑点 \(x_n = \bar{x} - z_n\)。则

\[
a_i \cdot (\bar{x} - z_n) \le \alpha_i, \quad b_j \cdot (\bar{x} - z_n) = \beta_j, \quad \text{且 } Qx_n = Q\bar{x} \Rightarrow \forall n, \quad x_n \in U.
\]

利用恒等式 (7.104)，我们得到一个序列 \(\{x_n\} \subset U\)，使得

\[
\begin{aligned}
f(x_n) - f(\tilde{x}) &= (Q\tilde{x} + q) \cdot (x_n - \tilde{x}) + \frac{1}{2} Q(x_n - \tilde{x}) \cdot (x_n - \tilde{x}) \\
&= -n(Q\tilde{x} + q) \cdot (q + A^T \tilde{\lambda} + B^T \tilde{\mu} + Q\tilde{x}) \\
&+ n^2 \frac{1}{2} Q(q + A^T \tilde{\lambda} + B^T \tilde{\mu} + Q\tilde{x}) \cdot (q + A^T \tilde{\lambda} + B^T \tilde{\mu} + Q\tilde{x}) \\
&= -n q \cdot (q + A^T \tilde{\lambda} + B^T \tilde{\mu} + Q\tilde{x}) + n \tilde{x} \cdot \underbrace{Q(q + A^T \tilde{\lambda} + B^T \tilde{\mu} + Q\tilde{x})}_{=0} \\
&= -n \| q + A^T \tilde{\lambda} + B^T \tilde{\mu} + Q\tilde{x} \|^2 \\
&+ n \underbrace{(A^T \tilde{\lambda} + B^T \tilde{\mu} + Q\tilde{x}) \cdot (q + A^T \tilde{\lambda} + B^T \tilde{\mu} + Q\tilde{x})}_{=0}.
\end{aligned}
\]

由于 \(-q \notin C\)，\(q + A^T \tilde{\lambda} + B^T \tilde{\mu} + Q \tilde{x} \neq 0\) 且
\[
f(x_n) = f(\tilde{x}) = -n \| q + A^T \tilde{\lambda} + B^T \tilde{\mu} + Q \tilde{x} \|^2 \to -\infty
\]

当 \(n\) 趋于无穷大时。因此，\(q \notin C\) 意味着
\[
\sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) = \inf_{x \in \mathbb{R}^n} \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu) = \inf_{x \in U} f(x) = -\infty;
\]

每个成员都等于 \(-\infty\)。

如果 \(-q \notin C\)，考虑函数 \(x \mapsto L(x, \lambda, \mu) = f(x) + (Ax - \alpha) \cdot \lambda + (Bx - \beta) \cdot \mu\)。由于 \(L\) 关于 \(x\) 是二次的，且其关于 \(x\) 的黑森矩阵为 \(Q \succeq 0\)，根据定理 2.2(i)，存在 \(x_{min} \in \mathbb{R}^n\) 的最小化器当且仅当 \(L\) 关于 \(x\) 的梯度为零，即 \(q + Qx_{min} + A^T \lambda + B^T \mu = 0\)。根据假设，存在 \((\tilde{\lambda}, \tilde{\mu}, \tilde{x}) \in \mathbb{R}_+^m \times \mathbb{R}^k \times \mathbb{R}^n\) 使得 \(-q = Q \tilde{x} + A^T \tilde{\lambda} + B^T \tilde{\mu}\) 且

\[
-\infty < -\frac{1}{2} Q \tilde{x} \cdot \tilde{x} - \tilde{\alpha} \cdot \tilde{\mu} = \beta = \inf_{x \in \mathbb{R}^n} L(x, \tilde{\lambda}, \tilde{\mu}) = \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu).
\]

对于 \((\tilde{\lambda}, \tilde{\mu})\)，最小化器 \(\tilde{x}\) 至核 \(Q\) 的一个元素是唯一的。确实，\(Q \tilde{x}_1 + A^T \tilde{\lambda} + B^T \tilde{\mu} = -q = Q \tilde{x}_2 + A^T \tilde{\lambda} + B^T \tilde{\mu}\) 意味着 \(\tilde{x}_2 - \tilde{x}_1 \in \text{核 } Q\)，并且，由于 \(Q\) 的对称性，\(Q \tilde{x}_2 \cdot \tilde{x}_2 = Q \tilde{x}_1 \cdot \tilde{x}_1 = Q \tilde{x}_1 \cdot \tilde{x}_1\)。对于那些不存在 \(x \in \mathbb{R}^n\) 使得 \(A^T \lambda + B^T \mu + Qx = -q\) 的 \((\lambda, \mu)\)，
\[
-\infty = \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu).
\]

因此，我们得到
\[
\begin{aligned}
-\infty &< \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) = \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) \le \inf f(x) < +\infty \\
&\Rightarrow Q \tilde{x} + A^T \lambda + B^T \mu = -q \\
&\Rightarrow -\infty < \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) = \inf_{x \in \mathbb{R}^n} \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu) < +\infty.
\end{aligned}
\]

根据定理 7.10，由于 \( U \neq \emptyset\) 且 \(\inf f(U) > -\infty\)，存在 \(U\) 中的一个最小化器 \(\hat{x}\)，并且，根据部分 (ii)，存在一个鞍点。在两种情况下，都获得了强对偶性。

最后我们考虑 \( U = \emptyset\) 的情况，此时 \(\inf_{x \in U} f(x) = +\infty\)。如果 \(-q \notin C\)，那么，对于所有 \((x, \lambda, \mu) \in \mathbb{R}^n \times \mathbb{R}_+^m \times \mathbb{R}^k\)，\(\nabla_x L(x, \lambda, \mu) = q + Qx + A^\top \lambda + B^\top \mu \neq 0\) 并且，根据定理 3.3，

\[
\forall(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k, \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) = -\infty \Rightarrow \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) = -\infty.
\]

如果 \(-q \in C\)，则存在 \((\hat{x}, \hat{\lambda}, \hat{\mu}) \in \mathbb{R}^n \times \mathbb{R}_+^m \times \mathbb{R}^k\) 使得 \(\nabla_x L(\hat{x}, \hat{\lambda}, \hat{\mu}) = q + Q\hat{x} + A^\top \hat{\lambda} + B^\top \hat{\mu} = 0\) 且 \(H_L(\hat{x}, \hat{\lambda}, \hat{\mu}) = Q \succeq 0\)（因为 \(L\) 关于 \(x\) 是二次的）。根据定理 3.3，\(\hat{x} \in \mathbb{R}^n\) 是 \(L(x, \hat{\lambda}, \hat{\mu})\) 的一个最小化器，且

\[
-\infty < L(\hat{x}, \hat{\lambda}, \hat{\mu}) = \inf_{x \in \mathbb{R}^n} L(x, \hat{\lambda}, \hat{\mu}) = -\alpha \cdot \hat{\lambda} - \beta \cdot \hat{\mu} - \frac{1}{2} Q\hat{x} \cdot \hat{x},
\]

（如前所述，\(\hat{x}\) 至核 \(Q\) 的一个元素是唯一的。）由于 \(L\) 是二次的，其泰勒展开式给出

\[
\begin{aligned}
L(x, \lambda, \mu) &= L(\hat{x}, \hat{\lambda}, \hat{\mu}) + \underbrace{(Q\hat{x} + q + A^\top \hat{\lambda} + B^\top \hat{\mu}) \cdot (x - \hat{x})}_{=0} \\
&\quad + (A\hat{x} - \alpha) \cdot (\lambda - \hat{\lambda}) + (B\hat{x} - \beta) \cdot (\mu - \hat{\mu}) + \underbrace{\frac{1}{2} Q(x - \hat{x}) \cdot (x - \hat{x})}_{\succeq 0} \\
&\ge L(\hat{x}, \hat{\lambda}, \hat{\mu}) + (A\hat{x} - \alpha) \cdot (\lambda - \hat{\lambda}) + (B\hat{x} - \beta) \cdot (\mu - \hat{\mu}) \\
\Rightarrow \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) &\ge L(\hat{x}, \hat{\lambda}, \hat{\mu}) + (A\hat{x} - \alpha) \cdot (\lambda - \hat{\lambda}) + (B\hat{x} - \beta) \cdot (\mu - \hat{\mu}).
\end{aligned}
\]

由于 \(U = \emptyset\)，要么存在某个 \(j\) 使得 \(b_j \cdot \hat{x} - \hat{\beta}_j \neq 0\)，要么存在某个 \(i\) 使得 \(a_i \cdot \hat{x} - \hat{\alpha}_i > 0\)。在第一种情况下，选择以下序列：对于 \(n \ge 1\)

\[
\lambda_i^n = 0, \quad 1 \le i \le m, \quad \mu_j^n = \hat{\mu}_j + n(b_j \cdot \hat{x} - \hat{\beta}_j) \quad \text{且} \quad \mu_{j'}^n = 0, \quad j' \neq j
\]

\[
\Rightarrow \inf_{x \in \mathbb{R}^n} L(x, \lambda^n, \mu^n) \ge L(\hat{x}, \hat{\lambda}, \hat{\mu}) + n(b_j \cdot \hat{x} - \hat{\beta}_j)^2 \to +\infty.
\]

在第二种情况下，选择以下序列：对于 \(n \ge 1\)

\[
\mu_j^n = 0, \quad 1 \le j \le k, \quad \lambda_i^n = \hat{\lambda}_i + n(a_i \cdot \hat{x} - \hat{\alpha}_i) \quad \text{且} \quad \lambda_{i'}^n = 0, \quad i' \neq i
\]

\[
\Rightarrow \inf_{x \in \mathbb{R}^n} L(x, \lambda^n, \mu^n) \ge L(\hat{x}, \hat{\lambda}, \hat{\mu}) + n(a_i \cdot \hat{x} - \hat{\alpha}_i)^2 \to +\infty.
\]

因此，

\[
+\infty = \lim_{n \to +\infty} \inf_{x \in \mathbb{R}^n} L(x, \lambda^n, \mu^n) \le \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu).
\]
