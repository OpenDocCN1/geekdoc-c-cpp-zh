

- c. 参见第(a)部分和第(b)部分的答案。

- 4.41 a. 参见引理10.5.3的证明。

- b. 参见定理10.5.4的证明。

- c. 令 $P_d$ 表示给定问题，并注意由于该问题是凸的，KKT条件是最优性的充分条件。因此，只需给出形式为 $\hat{d}$ 的问题 $P_d$ 的KKT解即可。为此，考虑问题 $P_d$ 的KKT条件：

\(\nabla F(\bar{x}) + A'_1 v + 2du = 0 \quad (1)\)
\(A_1 d = 0 \quad (2)\)
\(\|d\|^2 \le 1, u \ge 0, u(\|d\|^2 - 1) = 0.\)

左乘(1)式之 $A_1$ 并利用(2)，得

$A_1 \nabla F(\bar{x}) + A_1 A'_1 v = 0.$

由于 $A_1$ 是满（行）秩，$A_1 A'_1$ 是非奇异的，因此得

$v = -(A_1 A'_1)^{-1} A_1 \nabla F(\bar{x}). \quad (3)$

因此，(1)式给出

$2du = -P \nabla F(\bar{x}) = \overline{d}. \quad (4)$

因此，若 $\overline{d} = 0$，则可取 $d = \hat{d} = 0$ 和 $u = 0$，这与(3)一起给出 $\hat{d} = 0$ 作为一个KKT点（因此是 $P_d$ 的一个最优解，例如，$\hat{\lambda} \equiv 1$）。另一方面，若 $\overline{d} \neq 0$，则令 $\hat{d} = \frac{\overline{d}}{\|\overline{d}\|}$，$u = \frac{\|\overline{d}\|}{2}$，并令 $v$ 由(3)给出。因此，注意到由于 $A_1 P = 0$ 而有 $A_1 \hat{d} = 0$，我们得到 $\hat{d}$ 是一个KKT点，因此是 $P_d$ 的一个最优解（其中 $\hat{\lambda} \equiv \|\overline{d}\| > 0$）。

- d. 若 \( A = -I_n \)，则 \( A_1 \) 是 \( -I_n \) 的一个 \( m \times n \) 子矩阵，其中 \( m \) 是在当前解 \( \bar{x} \) 处等于零的变量个数。则 \( A_1 A_1^T = I_m \)，且 \( A_1^T A_1 = \begin{bmatrix} I_m & 0 \\ 0 & 0 \end{bmatrix} \)。因此，
\( P = \begin{bmatrix} 0 & 0 \\ 0 & I_{n-m} \end{bmatrix} \)，若 \( \bar{x}_j = 0 \) 则 \( \bar{d}_j = 0 \)，若 \( \bar{x}_j > 0 \) 则 \( \bar{d}_j = -\frac{\partial \tilde{f}(\bar{x})}{\partial x_j} \)。因此，\( \bar{d} \) 是 \( -\nabla f(\bar{x}) \) 在活跃（非负性）约束零空间上的投影。

## 4.4.3

注意 \( C = \{d : Ad = 0\} \) 是 \( A \) 的零空间，且 \( P \) 是投影到 \( A \) 的零空间上的投影矩阵。若 \( d \in C \)，则 \( Pd = d \)，故 \( d = Pw \) 且 \( w = d \)。另一方面，若对某些 \( w \in R^n \) 有 \( d = Pw \)，则由于 \( AP = 0 \)，有 \( Ad = APw = 0 \)，故 \( d \in C \)。这表明 \( d \in C \) 当且仅当存在 \( w \in R^n \) 使得 \( Pw = d \)。接下来，我们表明若 \( H \) 是对称矩阵，则对所有 \( d \in C \) 有 \( d^T H d \ge 0 \) 当且仅当 \( P^T H P \) 是半正定的。

(\(\Rightarrow\)) 假设对所有 \( d \in C \) 有 \( d^T H d \ge 0 \)。考虑任意 \( w \in R^n \) 并令 \( d = Pw \)。由于 \( AP = 0 \)，则 \( Ad = APw = 0 \)，故 \( d \in C \)。因此 \( d^T H d \ge 0 \)，这给出对任何 \( w \in R^n \) 有 \( w^T P^T H P w \ge 0 \)。故矩阵 \( P^T H P \) 是半正定的。

(\(\Leftarrow\)) 若对所有 \( w \in R^n \) 有 \( w^T P^T H P w \ge 0 \)，则特别地，对任何 \( d \in C \) 有 \( d^T P^T H P d \ge 0 \)，由于对任何 \( d \in C \) 有 \( Pd = d \)，这给出 \( d^T H d \ge 0 \)。

## 5.1 令 $T$ 表示 $S$ 在 $\bar{x}$ 处的切线锥，如定义5.1.1所给。

- a. 令 $W$ 表示本部分练习中定义的方向集。即，$d \in W$ 当且仅当存在一个收敛于零的非零序列 $\{\beta_k\}$，以及一个函数 $\alpha: R \to R^n$，当 $\beta \to 0$ 时该函数收敛于0，使得对任意 $k$ 都有 $\bar{x} + \beta_k d + \beta_k \alpha(\beta_k) \in S$。我们需要证明 $W = T$。首先，注意 $0 \in W$ 且 $0 \in T$。现在，令 $d$ 为集合 $T$ 中的一个非零向量。则存在一个正序列 $\{\lambda_k\}$ 和一个来自 $S$ 且收敛于 $\bar{x}$ 的点序列 $\{x_k\}$，使得 $d = \lim_{k \to \infty} \lambda_k (x_k - \bar{x})$。不失一般性，假设 $x_k \neq \bar{x}, \forall k$（因为 $d \neq 0$）。因此，对于该序列 $\{x_k\}$，考虑非零序列 $\{\beta_k\}$，使得 $\beta_k d$ 是 $x_k - \bar{x}$ 在向量 $d$ 上的投影。故 $\{\beta_k\} \to 0^+$。此外，令 $y_k \equiv (x_k - \bar{x}) - \beta_k d$。由于投影运算，我们有

$$\|x_k - \bar{x}\|^2 = \beta_k^2 \|d\|^2 + \|y_k\|^2$$

即，$$\frac{\|y_k\|^2}{\beta_k^2} = \|d\|^2 \left[ \frac{\|x_k - \bar{x}\|^2}{\beta_k^2 \|d\|^2} - 1 \right]$$ (1)

但我们有 $\frac{\beta_k \|d\|}{\|x_k - \bar{x}\|} = \cos(\gamma_k)$，其中 $\gamma_k$ 是 $(x_k - \bar{x})$ 与 $d$ 之间的夹角。由于 $d \in T$，我们有 $\gamma_k \to 0$，故 $\cos(\gamma_k) \to 1$，因此由(1)得 $\frac{\|y_k\|}{\beta_k} \to 0$。因此，我们可以定义 $\alpha: R \to R^n$ 使得 $\beta_k \alpha(\beta_k) = y_k$，从而 $x_k = \bar{x} + \beta_k d + \beta_k \alpha(\beta_k) \in S, \forall k$，且 $\alpha(\beta_k) = y_k / \beta_k \to 0$ 当 $\beta_k \to 0$。故 $d \in W$。

接下来，我们证明若 $d \in W$，则 $d \in T$。为此，注意若 $d \in W$，则序列 $\{x_k\} \subseteq S$，其中 $x_k = \bar{x} + \beta_k d + \beta_k \alpha(\beta_k)$，收敛于 $\bar{x}$，而且序列 $\left\{ \frac{1}{\beta_k} (x_k - \bar{x}) - d \right\}$ 收敛于零向量。这表明存在序列 $\{\lambda_k\}$，其中 $\lambda_k = \frac{1}{\beta_k}$，以及来自 $S$ 且收敛于 $\bar{x}$ 的点序列 $\{x_k\}$，使得 $d = \lim_{k \to \infty} \lambda_k (x_k - \bar{x})$。这意味着 $d \in T$，故证明完成。

- b. 同样，令 $W$ 表示本部分练习中定义的方向集。即，$d \in W$ 当且仅当存在一个非负标量 $\lambda$ 和一个来自 $S$ 且收敛于 $\bar{x}$ 的点序列 $\{x_k\}$，对所有 $k$ 都有 $x_k \neq \bar{x}$，使得 $d = \lim_{k \to \infty} \lambda \frac{x_k - \bar{x}}{\|x_k - \bar{x}\|}$。同样在这种情况下，我们有 $0 \in W$ 且 $0 \in T$，因此令 $d$ 为 $T$ 中的一个非零向量。则存在一个来自 $S$ 且不同于 $\bar{x}$ 的点序列 $\{x_k\}$ 和一个正序列 $\{\lambda_k\}$，使得 $x_k \to \bar{x}$，且 $d = \lim_{k \to \infty} \lambda_k \left\| x_k - \bar{x} \right\| \frac{x_k - \bar{x}}{\|x_k - \bar{x}\|}$。在假设 $d \in T$ 下，序列 $\left\{ \lambda_k \| x_k - \bar{x} \| \right\}$ 包含在一个紧集中。因此，它必有一个收敛子序列。不失一般性，假设序列 $\left\{ \frac{x_k - \bar{x}}{\|x_k - \bar{x}\|} \right\}$ 本身是收敛的。若如此，则我们得出 $d = \lim_{k \to \infty} \lambda \frac{x_k - \bar{x}}{\|x_k - \bar{x}\|}$，其中 $\lambda = \|d\|$。故 $d \in W$。

反之，令 $d \in W$，同样 $d \neq 0$。则我们可以简单地取 $\lambda_k = \frac{\lambda}{\|x_k - \bar{x}\|} > 0$ 以轻易验证 $d \in T$。这完成了证明。\(\square\)

### 5.12

- a. 参见定理10.1.7的证明。

- b. 由第(a)部分，\(\bar{x}\) 是一个FJ点。因此，存在标量 \(u_0\) 和 \(i \in I\) 的 \(u_i\)，使得

\( u_0 \nabla f(\bar{x}) + \sum_{i \in I} u_i \nabla g_i(\bar{x}) = 0, \quad u_0 \ge 0, u_i \ge 0 \text{ for } i \in I, (u_0, u_i \text{ for } i \in I) \neq 0. \)

若 \(u_0 = 0\)，则系统

\( \sum_{i \in I} u_i \nabla g_i(\bar{x}) = 0, \quad u_i \ge 0 \text{ for } i \in I \)

有一个非零解。然后，由Gordan定理，不存在向量 $d$ 使得对所有 $i \in I$ 都有 $\nabla g_i(\bar{x})'d < 0$。这意味着 $G_0 = \emptyset$，故 $cl(G_0) = \emptyset$，而 $G' \neq \emptyset$（因为 $0 \in G'$）。这与Cottle约束资格相矛盾。

### 5.13

- a. \(\bar{x} = [1 \ 0]', I = \{1, 2\}, \nabla g_1(\bar{x}) = [2 \ 0]', \nabla g_2(\bar{x}) = [0 \ -1]\). 活跃约束的梯度线性无关；因此，线性无关约束资格成立。这意味着Kuhn-Tucker约束资格也成立（参见文中图5.2及其相关评论）。

- b. 若 \(\bar{x} = [1 \ 0]'\)，则KKT条件给出：

\[
-1 + 2u_1 = 0
\]
\[
-u_2 = 0,
\]

即，\( u_1 = \frac{1}{2} \) 和 \( u_2 = 0 \)。由于拉格朗日乘数非负，我们得出 \(\bar{x}\) 是一个KKT点。

