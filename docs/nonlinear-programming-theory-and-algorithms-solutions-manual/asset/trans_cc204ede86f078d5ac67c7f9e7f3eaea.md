

## 2.50

考虑下面的一对原始和对偶线性规划，其中 $e$ 是 $\mathbb{R}^P$ 中的全一向量：

P: Max $e^T u$
subject to $A^T u + B^T v = 0$
$u \ge 0, v$ 无约束。

D: Min $0^T x$
subject to $Ax \ge e$
$Bx = 0$
$x$ 无约束。

因此，系统 2 有解 $\Leftrightarrow \mathcal{P}$ 无界（取系统 2 的任意解并将其与标量 $\lambda$ 相乘，然后取 $\lambda \rightarrow \infty$）$\Leftrightarrow \mathcal{D}$ 无可行解（因为 $\mathcal{P}$ 是齐次的）$\Leftrightarrow$ 不存在 $Ax > 0, Bx = 0$ 的解 $\Leftrightarrow$ 系统 1 无解。

## 2.51

对每个 $i \in \{1, ..., m\}$，考虑以下两个系统：

**系统 I：** $Ax \ge 0$ 且 $A_i x > 0$

**系统 II：** $A^T y = 0, y \ge 0$，且 $y_i > 0$，

其中 $A_i$ 是 $A$ 的第 $i$ 行。相应地，考虑以下一对原始和对偶线性规划：

P: Max $e_i^T y$
subject to $A^T y = 0$
$y \ge 0$

D: Min $0^T x$
subject to $Ax \ge e_i$
$x$ 无约束。

其中 $e_i$ 是第 $i$ 个单位向量。那么，我们有系统 II 有解 $\Leftrightarrow P$ 无界 $\Leftrightarrow D$ 无可行解 $\Leftrightarrow$ 系统 I 无解。因此，对于每个 $i \in \{1, ..., m\}$，两个系统中恰好一个有解。令 $I_1 = \{i \in \{1, ..., m\} : \text{系统 I 有解；记为 } x^i\}$，并令 $I_2 = \{i \in \{1, ..., m\} : \text{系统 II 有解；记为 } y^i\}$。注意 $I_1 \cup I_2 = \{1, ..., m\}$ 且 $I_1 \cap I_2 = \varnothing$。相应地，令 $\overline{x} = \sum_{i \in I_1} x^i$ 和 $\overline{y} = \sum_{i \in I_2} y^i$，其中若 $I_1 = \varnothing$ 则 $\overline{x} = 0$，若 $I_2 = \varnothing$ 则 $\overline{y} = 0$。则容易验证 $\overline{x}$ 和 $\overline{y}$ 分别满足系统 1 和系统 2，且 $A\overline{x} + \overline{y} = \sum_{i \in I_1} Ax^i + \sum_{i \in I_2} y^i > 0$，因为对所有 $i \in I_1$ 有 $Ax^i \ge 0$，且对所有 $i \in I_2$ 有 $y^i > 0$，而且，对于该系统的每一行 $i$，若 $i \in I_1$ 则有 $A_i x^i > 0$，若 $i \in I_2$ 则有 $y^i > 0$。

## 2.52

令 $f(x) = e^{-\bar{x}_1} - \bar{x}_2$。则 $S_1 = \{x : f(x) \le 0\}$。此外，$f$ 的黑森矩阵由 $\begin{bmatrix} e^{-\bar{x}_1} & 0 \\ 0 & 0 \end{bmatrix}$ 给出，它是半正定的，因此 $f$ 是凸函数。因此，$S$ 是凸集，因为它是凸函数的下水平集。同样，容易验证 $S_2$ 是凸集。

此外，若 $\bar{x} \in S_1 \cap S_2$，则有 $-e^{-\bar{x}_1} \ge \bar{x}_2 \ge e^{-\bar{x}_1}$ 或 $2e^{-\bar{x}_1} \le 0$，这仅在 $\bar{x} \to \infty$ 的极限下成立。因此，$S_1 \cap S_2 = \emptyset$。一个分离超平面由 $x_2 = 0$ 给出，其中 $S_1 \subseteq \{x : x_2 \ge 0\}$ 和 $S_2 \subseteq \{x : x_2 \le 0\}$，但不存在强分离超平面（因为从上面可知，$S_1$ 和 $S_2$ 都包含 $x_2 \to 0$ 的点）。

## 2.53

令 $f(x) = x_1^2 + x_2^2 - 4$。令 $X = \{\bar{x} : \bar{x}_1^2 + \bar{x}_2^2 = 4\}$。那么，对于任何 $\bar{x} \in X$，$f(x)$ 的一阶近似由以下给出：

$f_{FO}(x) = f(\bar{x}) + (x - \bar{x})^T \nabla f(\bar{x}) = (x - \bar{x})^T \begin{bmatrix} 2\bar{x}_1 \\ 2\bar{x}_2 \end{bmatrix} = (2\bar{x}_1)x_1 + (2\bar{x}_2)x_2 - 8$。

因此，$S$ 由无限个半空间的交集描述，如下：

$(2\bar{x}_1)x_1 + (2\bar{x}_2)x_2 \le 8, \forall \bar{x} \in X$，

这表示用 $S$ 在所有边界点处的一阶近似来替代定义 $S$ 的约束。

## 2.57

关于存在性和唯一性的证明，见例如 Gilbert Strang 所著的 *线性代数及其应用*（Harcourt Brace Jovanovich, Inc., 1988）。

若 $L = \{(x_1, x_2, x_3) : 2x_1 + x_2 - x_3 = 0\}$，则 $L$ 是 $A = [2 \ 1 \ -1]$ 的零空间，其正交补由 $\lambda \begin{bmatrix} 2 \\ 1 \\ -1 \end{bmatrix}$ 给出，其中 $\lambda \in \mathbb{R}$ 任意。因此，$\mathbf{x}_1$ 和 $\mathbf{x}_2$ 分别是 $\mathbf{x}$ 在 $L$ 和 $L^\perp$ 上的正交投影。若 $\mathbf{x} = (1 \ 2 \ 3)$，则 $\begin{bmatrix} 1 \\ 2 \\ 3 \end{bmatrix} = \mathbf{x}_1 + \mathbf{x}_2$，其中 $\mathbf{x}_2 = \lambda \begin{bmatrix} 2 \\ 1 \\ -1 \end{bmatrix}$。

因此，$\begin{bmatrix} 1 & 2 & 3 \end{bmatrix} \begin{bmatrix} 2 \\ 1 \\ -1 \end{bmatrix} = \lambda \begin{bmatrix} 2 & 1 & -1 \end{bmatrix} \begin{bmatrix} 2 \\ 1 \\ -1 \end{bmatrix} \Rightarrow \lambda = \frac{1}{6}$。故 $\mathbf{x}_1 = \frac{1}{6}(4 \ 11 \ 19)$ 且 $\mathbf{x}_2 = \frac{1}{6}(2 \ 1 \ -1)$。

- 3.1
  - a. [ -4 -4; -4 0 ] 是不定的。因此，f(x) 既不是凸的也不是凹的。
  - b. H(x) = e^{-(x_1 + 3x_2)} [ x_1 - 2, 3(x_1 - 1); 3(x_1 - 1), 9x_1 ]。矩阵 H(x) 的定性取决于 x_1。因此，f(x) 既不是凸的也不是凹的（在 R^2 上）。
  - c. H = [ -2 4; -4 -6 ] 是不定的，因为行列式为负。因此，f(x) 既不是凸的也不是凹的。
  - d. H = [ 4 2 -5; 2 2 0; -5 0 4 ] 是不定的。因此，f(x) 既不是凸的也不是凹的。
  - e. H = [ -4 8 3; 8 -6 4; 3 4 -4 ] 是不定的。因此，f(x) 既不是凸的也不是凹的。

## 3.2

$f^*(x) = abx^b - e^2 - ax^b [abx^b - (b - 1)]$。因此，若 $b = 1$，则 $f$ 在 $\{x : x > 0\}$ 上是凸的。若 $b > 1$，则当 $abx^b \ge (b - 1)$ 时 $f$ 是凸的，即 $x \ge [(b - 1) / ab]^{(1/b)}$。

## 3.3

$f(x) = 10 - 3(x_2 - x_1^2)^2$，其黑森矩阵为 $H(x) = 6 \begin{bmatrix} -6x_1^2 + 2x_2 & 2x_1 \\ 2x_1 & -1 \end{bmatrix}$。因此，$f$ 处处不是凸的，且要使 $f$ 凹，需要 $-6x_1^2 + 2x_2 \le 0$ 和 $6x_1^2 - 2x_2 - 4x_1^2 \ge 0$，即 $3x_1^2 \ge x_2$ 和 $x_1^2 \ge x_2$，也就是 $x_1^2 \ge x_2$。因此，若 $S = \{(x_1, x_2) : -1 \le x_1 \le 1, -1 \le x_2 \le 1\}$，则 $f(x)$ 在 $S$ 上既不是凸的也不是凹的。

若 $S$ 是凸集且 $S \subseteq \{(x_1, x_2) : x_1^2 \ge x_2\}$，则对所有 $x \in S$，$H(x)$ 是负半定的。因此，$f(x)$ 在 $S$ 上是凹的。

## 3.4

$f(x) = x^2(x^2 - 1)$，$f'(x) = 4x^3 - 2x$，且当 $x^2 \ge 1/6$ 时 $f''(x) = 12x^2 - 2 \ge 0$。因此，$f$ 在 $S_1 = \{x : x \ge 1/\sqrt{6}\}$ 和 $S_2 = \{x : x \le -1/\sqrt{6}\}$ 上是凸的。此外，由于当 $x > 1/\sqrt{6}$ 或 $x < -1/\sqrt{6}$ 时 $f''(x) > 0$，因此 $f$ 对所有 $x \in S_1$ 以及所有 $x \in S_2$ 都严格位于切平面之上，故 $f$ 在 $S_1$ 和 $S_2$ 上是严格凸的。对于 $x$ 的所有其余值，$f(x)$ 是严格凹的。

## 3.9

考虑任意 $x_1, x_2 \in R^n$，并对任意 $0 \le \lambda \le 1$ 令 $x_\lambda = \lambda x_1 + (1-\lambda)x_2$。则
$f(x_\lambda) = \max \{f_r(x_\lambda), ..., f_k(x_\lambda)\} = f_r(x_\lambda)$ 对某个 $r \in \{1, ..., k\}$ 成立，因此由 $f_r$ 的凸性可得 $f(x_\lambda) \le \lambda f_r(x_1) + (1-\lambda) f_r(x_2)$，即 $f(x_\lambda) \le \lambda f(x_1) + (1-\lambda)f(x_2)$，因为 $f(x_1) \ge f_r(x_1)$ 且 $f(x_2) \ge f_r(x_2)$。因此 $f$ 是凸的。

若 $f_1, ..., f_k$ 是凹函数，则 $-f_1, ..., -f_k$ 是凸函数 $\Rightarrow \max\{-f_1(x), ..., -f_k(x)\}$ 是凸的，即 $-\min\{f_1(x), ..., f_k(x)\}$ 是凸的，也就是 $f(x) \equiv \min\{f_1(x), ..., f_k(x)\}$ 是凹的。

## 3.10

令 $x_1, x_2 \in R^n$，$\lambda \in [0, 1]$，并令 $x_\lambda = \lambda x_1 + (1-\lambda)x_2$。要建立 $f()$ 的凸性，需要证明 $f(x_\lambda) \le \lambda f(x_1) + (1-\lambda)f(x_2)$。
注意，
$f(x_\lambda) = g[h(x_\lambda)] \le g[\lambda h(x_1) + (1-\lambda)h(x_2)]$
$\le \lambda g[h(x_1)] + (1-\lambda)g[h(x_2)]$
$= \lambda f(x_1) + (1-\lambda)f(x_2)$。
在此推导中，第一个不等式源于 $h$ 是凸的且 $g$ 是非递减的，第二个不等式源于 $g$ 的凸性。证明完成。

## 3.11

令 $x_1, x_2 \in S$，$\lambda \in [0, 1]$，并令 $x_\lambda = \lambda x_1 + (1-\lambda)x_2$。要建立 $f$ 在 $S$ 上的凸性，需要证明 $f(x_\lambda) - \lambda f(x_1) - (1-\lambda)f(x_2) \le 0$。为记号方便，令

