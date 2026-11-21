

- c. 参见部分 (a) 和 (b) 的答案。

### 4.41
- a. 参见引理 10.5.3 的证明。
- b. 参见定理 10.5.4 的证明。
- c. 令 \( P_d \) 表示给定问题，并注意由于该问题是凸的，KKT 条件是最优性的充分条件。因此，只需给出形式为 \( \hat{d} \) 的问题 \( P_d \) 的 KKT 解即可。为此，考虑问题 \( P_d \) 的 KKT 条件：

\(\nabla F(\bar{x}) + A'_1 v + 2du = 0\) (1)
\( A_1 d = 0 \) (2)
\( \|d\|^2 \le 1, u \ge 0, u(\|d\|^2 - 1) = 0 \).

左乘 (1) 之 \( A_1 \) 并利用 (2)，得

\( A_1 \nabla F(\bar{x}) + A_1 A'_1 v = 0 \).

由于 \( A_1 \) 是满（行）秩的，\( A_1 A'_1 \) 是非奇异的，因此

\( v = -(A_1 A'_1)^{-1} A_1 \nabla F(\bar{x}). \) (3)

于是，(1) 得出

\( 2du = -P\nabla F(\bar{x}) = \bar{d}. \) (4)

因此，若 \( \bar{d} = 0 \)，可取 \( d = \hat{d} = 0 \) 和 \( u = 0 \)，这与 (3) 合并得出 \( \hat{d} = 0 \) 为一个 KKT 点（因此是 \( P_d \) 的一个最优解，例如取 \( \hat{\lambda} \equiv 1 \））。另一方面，若 \( \bar{d} \neq 0 \)，则令 \( \hat{d} = \frac{\bar{d}}{\|\bar{d}\|} \)，\( u = \frac{\|\bar{d}\|}{2} \)，并令 \( v \) 按 (3) 给出。因此，注意到由于 \( A_1 P = 0 \) 有 \( A_1 \hat{d} = 0 \)，可得 \( \hat{d} \) 是一个 KKT 点，因此是 \( P_d \) 的一个最优解（取 \( \hat{\lambda} \equiv \|\bar{d}\| > 0 \））。

- d. 若 \( A = -I_n \)，则 \( A_1 \) 是 \( -I_n \) 的一个 \( m \times n \) 子矩阵，其中 \( m \) 是在当前解 \( \bar{x} \) 中等于零的变量个数。则 \( A_1 A_1^t = I_m \)，且 \( A_1^t A_1 = \begin{bmatrix} I_m & 0 \\ 0 & 0 \end{bmatrix} \)。因此，
\[
P = \begin{bmatrix} 0 & 0 \\ 0 & I_{n-m} \end{bmatrix},
\]
且若 \( \vec{x}_j = 0 \) 则 \( \vec{d}_j = 0 \)，若 \( \vec{x}_j > 0 \) 则 \( \vec{d}_j = -\frac{\partial \tilde{f}(\vec{x})}{\partial x_j} \)。\( \bar{x}_j > 0 \)。因此，\( \vec{d} \) 是 \( -\nabla f(\vec{x}) \) 在活跃（非负性）约束零空间上的投影。

### 4.43
注意 \( C = \{d : Ad = 0\} \) 是 \( A \) 的零空间，且 \( P \) 是投影到 \( A \) 的零空间上的投影矩阵。若 \( d \in C \)，则 \( Pd = d \)，因此 \( d = Pw \)（取 \( w = d \)）。另一方面，若对某些 \( w \in R^n \) 有 \( d = Pw \)，则由于 \( AP = 0 \)，有 \( Ad = APw = 0 \)，故 \( d \in C \)。这表明 \( d \in C \) 当且仅当存在 \( w \in R^n \) 使得 \( Pw = d \)。接下来，我们证明若 \( H \) 是对称矩阵，则对所有 \( d \in C \) 有 \( d^t H d \ge 0 \) 当且仅当 \( P^t H P \) 是半正定的。

( \(\Rightarrow\) ) 假设对所有 \( d \in C \) 有 \( d^t H d \ge 0 \)。考虑任意 \( w \in R^n \) 并令 \( d = Pw \)。由于 \( AP = 0 \)，有 \( Ad = APw = 0 \)，故 \( d \in C \)。因此 \( d^t H d \ge 0 \)，这意味着对任意 \( w \in R^n \) 有 \( w^t P^t H P w \ge 0 \)。故矩阵 \( P^t H P \) 是半正定的。

( \(\Leftarrow\) ) 若对所有 \( w \in R^n \) 有 \( w^t P^t H P w \ge 0 \)，则特别地，对任意 \( d \in C \) 有 \( d^t P^t H P d \ge 0 \)，由于对任意 \( d \in C \) 有 \( Pd = d \)，故得到 \( d^t H d \ge 0 \)。

## 5.1 令 $T$ 表示 $S$ 在 $\overline{x}$ 处的切线锥，如定义 5.1.1 所给。

- a. 令 $W$ 表示本部分练习中定义的方向集。即，$d \in W$ 当且仅当存在一个趋于零的非零序列 $\{\beta_k\}$，以及一个函数 $\alpha: R \to R^n$，当 $\beta \to 0$ 时该函数趋于 $0$，使得对任意 $k$ 都有 $\overline{x} + \beta_k d + \beta_k \alpha(\beta_k) \in S$。我们需要证明 $W = T$。首先，注意 $0 \in W$ 且 $0 \in T$。现在，令 $d$ 为集合 $T$ 中的一个非零向量。则存在一个正序列 $\{\lambda_k\}$ 和 $S$ 中趋于 $\overline{x}$ 的点序列 $\{x_k\}$，使得 $d = \lim_{k \to \infty} \lambda_k (x_k - \overline{x})$。不失一般性，假设 $x_k \neq \overline{x}$ 对所有 $k$ 成立（因为 $d \neq 0$）。因此，对于该序列 $\{x_k\}$，考虑非零序列 $\{\beta_k\}$，使得 $\beta_k d$ 是 $x_k - \overline{x}$ 在向量 $d$ 上的投影。故 $\{\beta_k\} \to 0^+$。进一步，令 $y_k \equiv (x_k - \overline{x}) - \beta_k d$。由于投影运算，有

$$
\|x_k - \overline{x}\|^2 = \beta_k^2 \|d\|^2 + \|y_k\|^2,
$$

即，

$$
\frac{\|y_k\|^2}{\beta_k^2} = \|d\|^2 \left[ \frac{\|x_k - \overline{x}\|^2}{\beta_k^2 \|d\|^2} - 1 \right]. \quad (1)
$$

但有 $\frac{\beta_k \|d\|}{\|x_k - \overline{x}\|} = \cos(\gamma_k)$，其中 $\gamma_k$ 是 $(x_k - \overline{x})$ 与 $d$ 之间的夹角。由于 $d \in T$，有 $\gamma_k \to 0$，故 $\cos(\gamma_k) \to 1$，从而由 (1) 得 $\frac{\|y_k\|}{\beta_k} \to 0$。因此，我们可以定义 $\alpha: R \to R^n$ 使得 $\beta_k \alpha(\beta_k) = y_k$，即 $x_k = \overline{x} + \beta_k d + \beta_k \alpha(\beta_k) \in S$ 对所有 $k$ 成立，且 $\alpha(\beta_k) = y_k / \beta_k \to 0$ 当 $\beta_k \to 0$。故 \(d \in W\)。

接下来，我们证明若 \(d \in W\)，则 \(d \in T\)。为此，注意若 \(d \in W\)，则序列 \(\{x_k\} \subseteq S\)（其中 \(x_k = \bar{x} + \beta_k d + \beta_k \alpha(\beta_k)\)）趋于 \(\bar{x}\)，且序列 \(\left\{ \frac{1}{\beta_k} (x_k - \bar{x}) - d \right\}\) 趋于零向量。这表明存在序列 \(\{\lambda_k\}\)（其中 \(\lambda_k = \frac{1}{\beta_k}\)）和 \(S\) 中趋于 \(\bar{x}\) 的点序列 \(\{x_k\}\)，使得 \(d = \lim_{k \to \infty} \lambda_k (x_k - \bar{x})\)。这意味着 \(d \in T\)，故证毕。

- b. 同样，令 \(W\) 表示本部分练习中定义的方向集。即，\(d \in W\) 当且仅当存在一个非负标量 \(\lambda\) 和 \(S\) 中趋于 \(\bar{x}\) 的点序列 \(\{x_k\}\)（对所有 \(k\) 有 \(x_k \neq \bar{x}\)），使得 \(d = \lim_{k \to \infty} \lambda \frac{x_k - \bar{x}}{\|x_k - \bar{x}\|}\)。同样在此情形下，有 \(0 \in W\) 且 \(0 \in T\)，因此令 \(d\) 为 \(T\) 中的一个非零向量。则存在 \(S\) 中不同于 \(\bar{x}\) 的点序列 \(\{x_k\}\) 和一个正序列 \(\{\lambda_k\}\)，使得 \(x_k \to \bar{x}\)，且 \(d = \lim_{k \to \infty} \lambda_k \left\| x_k - \bar{x} \right\| \frac{x_k - \bar{x}}{\|x_k - \bar{x}\|}\)。在假设 \(d \in T\) 下，序列 \(\left\{ \lambda_k \left\| x_k - \bar{x} \right\| \right\}\) 包含在一个紧集中。因此，它必有收敛子序列。不失一般性，假设序列 \(\left\{ \frac{x_k - \bar{x}}{\|x_k - \bar{x}\|} \right\}\) 本身是收敛的。若如此，则可得出 \(d = \lim_{k \to \infty} \lambda \frac{x_k - \bar{x}}{\|x_k - \bar{x}\|}\)，其中 \(\lambda = \|d\|\)。故 \(d \in W\)。

反之，令 \( d \in W \)，同样 \( d \neq 0 \)。此时只需取 \(\lambda_k = \frac{\lambda}{\|x_k - \overline{x}\|} > 0\) 即可轻易验证 \( d \in T \)。证毕。\(\square\)

### 5.12
- a. 参见定理 10.1.7 的证明。

- b. 由部分 (a)，\(\overline{x}\) 是一个 FI 点。因此，存在标量 \( u_0 \) 和 \( u_i \)（\( i \in I \)），使得

$$
u_0 \nabla f(\overline{x}) + \sum_{i \in I} u_i \nabla g_i(\overline{x}) = 0,
$$
$$
u_0 \ge 0, u_i \ge 0 \text{ 对 } i \in I, (u_0, u_i \text{ 对 } i \in I) \neq 0.
$$

若 \( u_0 = 0 \)，则系统

$$
\sum_{i \in I} u_i \nabla g_i(\overline{x}) = 0,
$$
$$
u_i \ge 0 \text{ 对 } i \in I
$$

有非零解。然后，由 Gordan 定理，不存在向量 \( d \) 使得对所有 \( i \in I \) 都有 \(\nabla g_i(\overline{x})^t d < 0\)。这意味着 \( G_0 = \emptyset \)，故 \( cl(G_0) = \emptyset \)，而 \( G' \neq \emptyset \)（因为 \( 0 \in G' \)）。这与 Cottle 的约束资格条件矛盾。

### 5.13
- a. \(\overline{x} = [1 \ 0]^t, I = \{1, 2\}, \nabla g_1(\overline{x}) = [2 \ 0]^t, \nabla g_2(\overline{x}) = [0 \ -1]^t\)。活跃约束的梯度线性无关；因此，线性无关约束资格条件成立。这意味着 Kuhn-Tucker 的约束资格条件也成立（参见文中图 5.2 及其相关注释）。

- b. 若 \(\overline{x} = [1 \ 0]^t\)，则 KKT 条件给出：

$$
-1 + 2u_1 = 0
$$
$$
-u_2 = 0,
$$

即，\( u_1 = \frac{1}{2} \) 且 \( u_2 = 0 \)。由于拉格朗日乘数非负，可得出 \(\overline{x}\) 是一个 KKT 点。

