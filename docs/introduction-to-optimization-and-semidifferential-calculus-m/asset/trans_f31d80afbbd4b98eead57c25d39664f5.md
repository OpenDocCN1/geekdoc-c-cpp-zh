

非零元素由以下表达式给出：

$$a_{0,0} = \int_{x_0}^{x_1} |\phi_0(x)|^2 dx, \quad a_{0,1} = \int_{x_0}^{x_1} \phi_0(x)\phi_1(x) dx,$$
$$a_{i-1,i} = \int_{x_{i-1}}^{x_i} \phi_{i-1}(x)\phi_i(x) dx$$
$$a_{i,i} = \int_{x_{i-1}}^{x_{i+1}} |\phi_i(x)|^2 dx, \quad 1 < i < n,$$
$$a_{i,i+1} = \int_{x_i}^{x_{i+1}} \phi_{i+1}(x)\phi_i(x) dx$$
$$a_{n,n-1} = \int_{x_{n-1}}^{x_n} \phi_{n-1}(x)\phi_n(x) dx, \quad a_{n,n} = \int_{x_{n-1}}^{x_n} |\phi_n(x)|^2 dx.$$

向量 \(\vec{g}\) 的分量为

$$g_0 = \int_{x_0}^{x_1} g(x)\phi_0(x) dx, \quad g_n = \int_{x_{n-1}}^{x_n} g(x)\phi_n(x) dx,$$
$$g_i = \int_{x_{i-1}}^{x_{i+1}} g(x)\phi_i(x) dx, \quad 0 < i < n.$$

大矩阵 (2.9) 的正定性证明留给读者作为练习（参见练习 9.1）。因此，方程 \(A\vec{p} = \vec{g}\) 有唯一解。\(\square\)

### 示例 2.5（伪逆）

给定一个线性映射 \(A : \mathbb{R}^n \to \mathbb{R}^m\)（或一个 \(m \times n\) 矩阵）和一个点 \(c \in \mathbb{R}^m\)，方程

$$Ax = c \tag{2.10}$$

若且仅当 \(c \in \text{Im } A\) 时，方程有解 \(\hat{x} \in \mathbb{R}^n\)。现在考虑极小化问题

$$\inf_{x \in \mathbb{R}^n} f(x), \quad f(x) \stackrel{\text{def}}{=} \|Ax - c\|_{\mathbb{R}^m}^2. \tag{2.11}$$

它是二次的，并且根据定理 2.2(i)，若且仅当存在解 \(\hat{x}\) 时

$$\nabla f(\hat{x}) = 2A^T(A\hat{x} - c) = 0 \quad \text{and} \quad A^T A \succeq 0. \tag{2.12}$$

第二个条件始终成立，因为

$$\forall v \in \mathbb{R}^n, \quad A^T A v \cdot v = \|Av\|_{\mathbb{R}^m}^2 \geq 0$$

并且第一个条件若且仅当成立

$$\exists \hat{x} \text{ such that } (A^T A)\hat{x} = A^T c.$$

由于 \(\text{Im}(A^T A) = \text{Im} A^T\)，该方程始终有解。一般来说，解 \(\hat{x}\) 不唯一，但 \(A\hat{x}\) 是唯一的。如果 \(A\) 是单射的，则 \(n \times n\) 矩阵 \(A^T A\) 可逆，并且存在唯一解 \(\hat{x} = (A^T A)^{-1} A^T c\)。线性映射 \(A^+ = (A^T A)^{-1} A^T : \mathbb{R}^m \to \mathbb{R}^n\) 被称为 \(A\) 的（Moore-Penrose）伪逆或广义逆，且 \(A^+ A = I\)。但是，一般来说，\(f(x) \neq 0\)，即 \(Ax \neq c\)。

另一种方法，即所谓的 Tikhonov 正则化，是考虑某些 \(\epsilon > 0\) 的以下正则化问题：

\(\inf_{x \in \mathbb{R}^n} f(x) + \epsilon \|x\|_2^2, \quad f(x) \stackrel{\text{def}}{=} \|Ax - c\|_2^2.\) (2.13)

它是二次的，并且根据定理 2.2(ii)，若且仅当矩阵 \(A^T A + \epsilon I\) 正定时，存在唯一解 \(\hat{x}_\epsilon\)。这一点得到验证，因为

\(\forall x, \quad (A^T A + \epsilon I)x \cdot x \ge \epsilon \|x\|_2^2.\) (2.14)

因此，以下方程有唯一解 \(\hat{x}_\epsilon\)：

\(\nabla f(\hat{x}_\epsilon) + 2\epsilon \hat{x}_\epsilon = 2 A^T (A \hat{x}_\epsilon - c) + 2\epsilon \hat{x}_\epsilon = 0 \implies x_\epsilon = [A^T A + \epsilon I]^{-1} A^T c.\)

通过将方程 \((A^T A + \epsilon I) \hat{x}_\epsilon = A^T c\) 与 \(\hat{x}_\epsilon\) 取内积，我们得到以下估计：

\(\|A \hat{x}_\epsilon\|^2 + \epsilon \|\hat{x}_\epsilon\|^2 = c \cdot A \hat{x}_\epsilon \le \|c\| \|A \hat{x}_\epsilon\| \implies \|A \hat{x}_\epsilon\| \le \|c\| \text{ and } \epsilon \|\hat{x}_\epsilon\|^2 \le \|c\|^2.\)

因此，存在一个序列 \(\epsilon_n \searrow 0\) 和一个点 \(y \in \mathbb{R}^n\)，使得当 \(n \to \infty\) 时 \(A x_{\epsilon_n} \to A y\) 且 \(\epsilon_n \hat{x}_{\epsilon_n} \to 0\)。回到 \(\hat{x}_{\epsilon_n}\) 的方程，

\(0 = (A^T A + \epsilon_n I) \hat{x}_{\epsilon_n} - A^T c \to A^T A y - A^T c\)

并且 \(y\) 确实是初始极小化问题的解，因为

\(\forall z \in \mathbb{R}^n, \quad \|A \hat{x}_{\epsilon_n} - c\|^2 \le \|A \hat{x}_{\epsilon_n} - c\|^2 + \epsilon_n \|\hat{x}_{\epsilon_n}\|^2 \le \|A z - c\|^2 + \epsilon_n \|z\|^2 \implies \forall z \in \mathbb{R}^n, \quad \|A y - c\|^2 \le \|A z - c\|^2.\)

如果 \([A^T A]^{-1}\) 存在，则当 \(\epsilon\) 趋于零时，\([A^T A + \epsilon I]^{-1} A^T \to A^+\)。

### 2.2 对称矩阵的最小和最大特征值

设 \(A\) 为一个对称的 \(n \times n\) 矩阵。它的特征值是满足 \(\det[A - \lambda I] = 0\) 的实数 \(\lambda\)。用 \(\sigma(A)\) 表示 \(A\) 的特征值集合。等价地，

\(\lambda \in \sigma(A) \iff \exists x_\lambda \neq 0 \text{ such that } [A - \lambda I] x_\lambda = 0.\) (2.15)

非零解 \(x_\lambda\) 被称为一个 *特征向量*。对应于 \(\lambda \in \sigma(A)\) 的 *特征空间* 定义为

\(E(\lambda) \stackrel{\text{def}}{=} \{x \in \mathbb{R}^n : [A - \lambda I] x = 0\}.\) (2.16)

它是 \(\mathbb{R}^n\) 的一个线性子空间，包含所有特征向量加上 0。

定义函数

$$x \mapsto f(x) \stackrel{\text{def}}{=} \frac{Ax \cdot x}{\|x\|^2} : \mathbb{R}^n \setminus \{0\} \to \mathbb{R}$$ (2.17)

也称为 *Rayleigh 商*。$^3$ 这个函数是 $C^\infty(\mathbb{R}^n \setminus \{0\})$ 的，并且在任何点 $x \neq 0$ 处，

$$\begin{aligned} \frac{1}{2} df(x; v) &= \frac{Ax \cdot v \|x\|^2 - x \cdot v Ax \cdot x}{\|x\|^4} \\ &= \frac{1}{\|x\|} \left( A \left[ \frac{x}{\|x\|} \cdot v - \frac{x}{\|x\|} \cdot v A \frac{x}{\|x\|} \cdot \frac{x}{\|x\|} \right] \right) \\ &= \frac{1}{\|x\|} \left( [A - f(x)I] \frac{x}{\|x\|} \right) \cdot v \end{aligned}$$

$$\exists x \neq 0 \text{ such that } \nabla f(x) = 0 \iff \exists x \neq 0 \text{ such that } [A - f(x)I]x = 0.$$

因此，对于任何非零的 \(x_* \in E(\lambda)\)，有 \(f(x_*) = \lambda\) 且 \(\nabla f(x_*) = 0\)。反之，如果存在 \(x \neq 0\) 使得 \(\nabla f(x) = 0\)，则 \(f(x)\) 是 \(A\) 的一个特征值。

考虑问题

$$\inf_{0 \neq x \in \mathbb{R}^n} f(x) \text{ and } \sup_{0 \neq x \in \mathbb{R}^n} f(x).$$ (2.18)

注意

$$\forall x \neq 0, f(x) = A \frac{x}{\|x\|} \cdot \frac{x}{\|x\|} = f\left( \frac{x}{\|x\|} \right).$$

因此，

$$\inf_{0 \neq x \in \mathbb{R}^n} f(x) = \inf_{x \in S} Ax \cdot x \text{ and } \sup_{0 \neq x \in \mathbb{R}^n} f(x) = \sup_{x \in S} Ax \cdot x,$$

其中 \(S = \{x \in \mathbb{R}^n : \|x\| = 1\}\) 是 \(\mathbb{R}^n\) 中的紧致单位球面。根据魏尔斯特拉斯定理，存在 \(x_* \in \mathbb{R}^n\) 使得 \(\|x_*\| = 1\) 且

$$\lambda_* \stackrel{\text{def}}{=} \inf_{x \in S} Ax \cdot x = Ax_* \cdot x_* = \frac{Ax_* \cdot x_*}{\|x_*\|^2} = \inf_{0 \neq x \in \mathbb{R}^n} \frac{Ax \cdot x}{\|x\|^2}$$ (2.19)

并且存在 \(x^* \in \mathbb{R}^n\) 使得 \(\|x^*\| = 1\) 且

$$\lambda^* \stackrel{\text{def}}{=} \sup_{x \in S} Ax \cdot x = Ax^* \cdot x^* = \frac{Ax^* \cdot x^*}{\|x^*\|^2} = \sup_{0 \neq x \in \mathbb{R}^n} \frac{Ax \cdot x}{\|x\|^2}.$$ (2.20)

解集为

$$E_* \stackrel{\text{def}}{=} \{y \in \mathbb{R}^n \setminus \{0\} : f(y) = \inf_{0 \neq x \in \mathbb{R}^n} f(x)\}$$ (2.21)

$$E^* \stackrel{\text{def}}{=} \{y \in \mathbb{R}^n \setminus \{0\} : f(y) = \sup_{0 \neq x \in \mathbb{R}^n} f(x)\}.$$ (2.22)

由于函数 \( f \) 在开集 \( \mathbb{R}^n \setminus \{0\} \) 上是 \( C^{(2)} \) 类，定理 2.1(i) 的条件 (2.3) 给出了 \( f \) 的极小化点和极大化点的以下刻画：

\(\forall x \in E_*, \quad \nabla f(x) = 0 \quad \text{and} \quad Hf(x) \ge 0 \quad \Rightarrow \quad E(\lambda_*) = E_* \cup \{0\}.\)
\(\forall x \in E^*, \quad \nabla f(x) = 0 \quad \text{and} \quad Hf(x) \le 0 \quad \Rightarrow \quad E(\lambda^*) = E^* \cup \{0\}.\)

因此，对于任何特征值 \(\lambda \in \sigma(A)\)，都有 \(\lambda_* \le \lambda \le \lambda^*\)。这引发了一个有趣的问题。由于 \(\nabla f(x_\lambda) = 0\)，当 \(\lambda_* < \lambda < \lambda^*\) 时，\(x_\lambda\) 是 \(f\) 的局部最小值还是局部最大值？为了检验这一点，我们计算黑森矩阵：

\(\frac{1}{2} \frac{d^2}{dt^2} f(x; v; w) = \frac{1}{\|x\|^8} \left\{ \|x\|^4 \left[ Av \cdot v \|x\|^2 + Ax \cdot v 2x \cdot w - w \cdot v Ax \cdot x - x \cdot v 2Ax \cdot w \right] \right.\)
\(\left. - 2 \|x\|^2 x \cdot w \left[ Ax \cdot v \|x\|^2 - x \cdot v Ax \cdot x \right] \right\}.\)

对于 \( w=v \) 以及满足 \(\nabla f(x) = 0\) 的 \( x \)，有 \( Ax = f(x)x\) 且

\(\frac{1}{2} \frac{d^2}{dt^2} f(x; v; v) = \frac{1}{\|x\|^6} \{ \|x\|^2 [ Av \cdot v \|x\|^2 - v \cdot v Ax \cdot x ] - 2x \cdot v \left[ Ax \cdot v \|x\|^2 - x \cdot v Ax \cdot x \right] \}\)
\(= \frac{1}{\|x\|^2} \{ Av \cdot v - f(x) \|v\|^2 \}^2\)
\(\Rightarrow \frac{\|x\|^2}{2} Hf(x)v \cdot v = Av \cdot v - (f(x)) \|v\|^2\)
\(\Rightarrow \forall v \neq 0, \quad \frac{\|x\|^2}{2} Hf(x)v \cdot v = Av \cdot v - f(x)\|v\|^2.\)

特别是，对于我们的 \(\lambda_*\)，\(\lambda_* < \lambda < \lambda^*\)，以及满足 \(\nabla f(x_\lambda) = 0\) 的 \(x_\lambda \neq 0\)，我们得到

\(\text{with } v = x_*, \quad \frac{\|x_\lambda\|^2}{2} Hf(x_\lambda) x_* \cdot x_* = (f(x_*) - f(x_\lambda)) \|x_*\|^2 < 0 \quad (2.23)\)
\(\text{with } v = x^*, \quad \frac{\|x_\lambda\|^2}{2} Hf(x_\lambda) x^* \cdot x^* = (f(x^*) - f(x_\lambda)) \|x^*\|^2 > 0 \quad (2.24)\)

并且 \(x_\lambda\) 既不是 \(f\) 的局部最小值也不是局部最大值。

### 2.3 最小特征值的 Hadamard 半微分

在本节中，我们应用第 3 章第 5 节的结果来计算对称矩阵最小特征值相对于一组参数的 Hadamard 半微分（另见第 3 章第 5 节的注释 5.2）。

