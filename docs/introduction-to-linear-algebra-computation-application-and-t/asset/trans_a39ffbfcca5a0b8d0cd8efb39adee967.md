

### 定义 5.11
如果 $U$ 是内积空间 $V$ 的子空间，则 $U$ 的消元子 $U^\perp$ 称为 $U$ 在 $V$ 中的**正交补**。

需要指出，Lemma 5.4.i 和 v 得出 $U \cap U^\perp = \{0\}$ 这一事实。下一个结果是基本的（参见第 3.2 节末尾的 $U \oplus U^\perp$）。

### 定理 5.7
如果 $U$ 是内积空间 $V$ 的子空间且 $\dim(U) < \infty$，则 $V = U \oplus U^\perp$。

### 证明 5.12
我们将证明对于任意 $v \in V$，存在 $u \in U$ 和 $u' \in U^\perp$ 使得 $v = u + u'$。该表示的唯一性源于 $U \cap U^\perp = \{ 0 \}$ 这一事实（参见 Lemma 3.2）。

我们将按如下方式显式构造适当的 $u \in U$：通过 Gram-Schmidt 过程，我们首先得到 $U$ 的一组标准正交基 $u_1, ..., u_k$。现在令

$$u = (v|u_1)u_1 + \cdots + (v|u_k)u_k \quad \text{且} \quad u' = v - u$$

显然 $v = u + u'$ 且 $u \in U$，因此我们只需证明 $u' \in U^\perp$。取任意 $w \in U$，我们证明 $(u'|w) = 0$。首先写出 $w = a_1u_1 + \cdots + a_ku_k$，其中 $a_1, ..., a_k \in \mathbb{R}$。首先注意到

$$(v|w) = (v|a_1u_1 + \cdots + a_ku_k) = a_1(v|u_1) + \cdots + a_k(v|u_k).$$

其次，

$$(u|w) = ((v|u_1)u_1 + \cdots + (v|u_k)u_k \mid a_1u_1 + \cdots + a_ku_k)$$

$$= a_1(v|u_1) + \cdots + a_k(v|u_k), \text{ 由 Lemma 5.3}$$

因此，$(v|w) = (u|w)$，所以 $(u'|w) = (v - u|w) = (v|w) - (u|w) = 0$。

这是该定理的直接推论。

### 推论 5.2
如果 $U$ 是欧氏空间 $V$ 的子空间，则

- i. $\dim V = \dim U + \dim U^\perp$.
- ii. $U^{\perp \perp} = U$.

### 证明 5.13
部分 i 直接由 Lemma 3.5 得出。对于部分 ii，注意由于 $U^{\perp \perp}$ 是 $V$ 的子空间，我们可以使用部分 i 得出 $\dim V = \dim U^{\perp \perp} + \dim U^{\perp \perp \perp}$。联立得 $\dim U + \dim U^\perp = \dim U^{\perp \perp} + \dim U^{\perp \perp \perp}$，从而 $\dim U = \dim U^{\perp \perp}$。现在，由 Lemma 5.4.ii，$U$ 是 $U^{\perp \perp}$ 的子空间，因此 $U = U^{\perp \perp}$。

### 定义 5.12
设 $U$ 是内积空间 $V$ 的子空间，$\dim(U) < \infty$，且 $u_1, \dots, u_k$ 是 $U$ 的一组标准正交基。在定理 5.7 的证明中，对于任意 $v \in V$，我们构造了一个满足 $v - u \in U^\perp$ 的 $u \in U$，即，
$$u = (v|u_1)u_1 + \cdots + (v|u_k)u_k.$$

我们将称这个 $u$ 为 $v$ 在 $U$ 上的**正交投影**，并用 $\text{proj}_U v$ 表示。

在探讨一些示例之前，有几点观察有必要说明，我们将其收录在以下命题中：

### 命题 5.1
设 $V$ 是欧氏空间，$v \in V$。

- 1. $\text{proj}_U v$ 的定义是唯一的，不依赖于我们选择的标准正交基。
- 2. $v - \text{proj}_U v \in U^\perp$.
- 3. 如果 $w \in V$ 且 $U = \text{span}(w)$，则 $\text{proj}_U w = \text{proj}_U v$。

### 证明 5.14
第一项源于我们有唯一表示 $V = U \oplus U^\perp$ 这一事实。第二项和第三项留作练习。

### 示例 5.26
像往常一样，我们将从一个更直观的示例开始来计算 $\text{proj}_U v$。取 $V = \mathbb{R}^3$ 并使用标准点积，令 $U$ 等于 $xy$-平面。$U$ 的一组标准正交基为 $\mathbf{i}, \mathbf{j}$。设 $v = [1, 2, 3]$，我们将计算 $\text{proj}_U v$。根据定义，$\text{proj}_U v = (v \cdot \mathbf{i})\mathbf{i} + (v \cdot \mathbf{j})\mathbf{j} = 1\mathbf{i} + 2\mathbf{j} = [1, 2, 0]$。

这在直观几何上是合理的，因为 $xy$-平面上离 $[1, 2, 3]$ 最近的点确实是 $[1, 2, 0]$。

因此，$v - \text{proj}_U v = 3\mathbf{k}$ 且是垂直于 $xy$-平面 $U$ 的向量（如命题 5.1 所预期）（参见图 5.4）。

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_321_0.png)

### 图 5.4
向量 $v$ 在 $U$ 上的投影。

### 示例 5.27
这里是一个不太直观的示例。取 \( V = P_2 \)，内积如第 5.1 节所定义，即 \( \langle p|q \rangle = \int_0^1 p(x)q(x) \text{ dx} \)。设 \( v = x^2 \) 且

\( U = \{ a + bx : a, b \in \mathbb{R} \} \)。

注意，$U$ 的一组基为 $1$ 和 $x$。同样，我们将计算 $\text{proj}_U v$。这次我们首先需要得到 $U$ 的一组正交基。使用 Gram-Schmidt 过程，我们将得到一组正交基：设 $w_1 = 1$ 且

\( w_2 = x - \frac{(x|1)}{(1|1)}(1) = x - \frac{\int_0^1 x \text{ dx}}{\int_0^1 \text{ dx}} = -\frac{1}{2} + x \)。

然后我们将正交向量归一化，得到 $U$ 的一组标准正交基。

\( u_1 = \frac{w_1}{|w_1|} = \frac{1}{\sqrt{\int_0^1 \text{ dx}}} = 1 \)。

\( u_2 = \frac{w_2}{|w_2|} = \frac{-(1/2) + x}{\sqrt{\int_0^1 (-1/2 + x)^2 \text{ dx}}} = -\sqrt{3} + 2\sqrt{3}x \)。

然后，使用用正交基表示的 $\text{proj}_U v$ 公式，我们有 $\text{proj}_U v$ 等于

\( (v|u_1)u_1 + (v|u_2)u_2 = (x^2|1)(1) + (x^2|-\sqrt{3} + 2\sqrt{3}x)(-\sqrt{3} + 2\sqrt{3}x) = \left( \int_0^1 x^2 \text{ dx} \right) + \left( \int_0^1 -\sqrt{3}x^2 + 2\sqrt{3}x^3 \text{ dx} \right) (-\sqrt{3} + 2\sqrt{3}x) = -\frac{1}{6} + x \)。

命题 5.1.2 为我们提供了一种计算向量 $v$ 在子空间 $U$ 上的正交投影的替代方法。设 $U = \text{span}(v_1, v_2, ..., v_k)$ 是内积空间 $V$ 的一个子空间。由于 $v - \text{proj}_U v \in U^\perp$，这意味着 $v - \text{proj}_U v \perp v_i$ 对 $i = 1, 2, ..., k$ 成立，或者等价地，$(v - \text{proj}_U v|v_i) = 0$ 对 $i = 1, 2, ..., k$ 成立。改写后，我们有 $(\text{proj}_U v|v_i) = (v|v_i)$ 对 $i = 1, 2, ..., k$ 成立。由于 $\text{proj}_U v \in U$，我们可以写出 $\text{proj}_U v = a_1 v_1 + a_2 v_2 + \cdots + a_k v_k$，其中 $a_1, a_2, ..., a_k \in \mathbb{R}$ 为某些标量。因此，

\( (a_1 v_1 + a_2 v_2 + \cdots + a_k v_k|v_i) = (v|v_i) \text{ 对 } i = 1, 2, ..., k. \)

同样，我们需要求解关于未知数 $a_1, a_2, ..., a_k$ 的以下 $k \times k$ 线性方程组：

\( a_1(v_1|v_i) + a_2(v_2|v_i) + \cdots + a_k(v_k|v_i) = (v|v_i) \text{ 对 } i = 1, 2, ..., k. \)

因此，我们提出了一种计算 $\text{proj}_U v$ 的替代算法，它归约为求解线性系统，而不必使用 Gram-Schmidt 过程来为子空间 $U$ 找到一组标准正交基。

### 示例 5.28
让我们使用这种替代算法重新做示例 5.27，用于计算 proj_U v，其中 v = x^2，U = {a + bx : a, b \in \mathbb{R}}，内积由 (p|q) = \int_0^1 p(x)q(x) dx 定义。由于 U = span(1, x)，我们寻求一个 a + bx \in U 使得

$$(a + bx|1) = (x^2|1) \quad \text{且} \quad (a + bx|x) = (x^2|x).$$

$$\Leftrightarrow \int_0^1 a + bx \, dx = \int_0^1 x^2 \, dx \quad \text{且} \quad \int_0^1 ax + bx^2 \, dx = \int_0^1 x^3 \, dx.$$

$$\Leftrightarrow a + \frac{1}{2}b = \frac{1}{3} \quad \text{且} \quad \frac{1}{2}a + \frac{1}{3}b = \frac{1}{4}.$$

求解该方程组得出 $a = \frac{1}{6}$ 和 $b = 1$，因此 $\text{proj}_U v = \frac{1}{6} + x$。

有了 proj_U v 的定义，我们可以获得一些直觉，了解为什么 Gram-Schmidt 过程会产生一组正交基。如同定理 5.1，设 v_1, ..., v_n 是欧氏空间 V 的任意一组基，w_1, ..., w_n 是由 Gram-Schmidt 过程产生的一组正交基。对 k = 1, ..., n 设 U_k = span(w_1, ..., w_k)。那么 w_1 = v_1，w_2 = v_2 - proj_{U_1} v_2，并且一般来说

$$w_{k+1} = v_{k+1} - \text{proj}_{U_k} v_{k+1} \quad \text{对 } k = 1, \dots, n-1.$$

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_323_0.png)

### 图 5.5
Gram-Schmidt 过程。

在过程的每一步中，我们添加一个新向量 w_{k+1}，它与所有先前的 w_1, ..., w_k 正交（参见图 5.5）。

下一个定理使我们更接近目标，即定义*最佳逼近*的概念。该定理指出，给定子空间 $U$ 中离向量 $v$ 最近的向量是向量 $\text{proj}_U v$。如果我们考虑之前的示例 $U = \text{span}(i, j)$，这在直观上是合理的。如果我们希望最小化 $u \in U$ 时的距离 $|v - u|$，由于 $v - \text{proj}_U v$ 垂直于 $U$，我们应该取 $u = \text{proj}_U v$。

### 定理 5.8
设 $U$ 是内积空间 $V$ 的子空间，$\dim U < \infty$，且取 $v \in V$。那么对于所有 $u \in U$ 但 $u \neq \text{proj}_U v$，我们有 $|v - \text{proj}_U v| < |v - u|$。

### 证明 5.15
首先，取任意 $u \in U$ 但 $u \neq \text{proj}_U v$，并写出 $v - u = (v - \text{proj}_U v) + (\text{proj}_U v - u)$（注意 $\dim U < \infty$ 确保 $\text{proj}_U v$ 存在）。由于 $\text{proj}_U v - u \in U$ 且我们已看到 $v - \text{proj}_U v \in U^\perp$，我们有 $(v - \text{proj}_U v | \text{proj}_U v - u) = 0$。现在，由 Lemma 5.1 g，

$|v - u|^2 = |v - \text{proj}_U v|^2 + |\text{proj}_U v - u|^2 > |v - \text{proj}_U v|^2 \quad (\text{因为 } u \neq \text{proj}_U v).$

*由此可得* $|v - u| > |v - \text{proj}_U v|$。

在内积空间 $\mathbb{R}^n$ 具有标准内积的情况下，这种逼近称为**最小二乘**逼近，因为如果 $v = [a_1, \dots, a_n]$ 且 $u = [b_1, \dots, b_n]$，则

$|v - u| = \sqrt{(a_1 - b_1)^2 + \dots + (a_n - b_n)^2}.$

因此，对于固定的 $v$，如果我们最小化平方和 $(a_1 - b_1)^2 + \dots + (a_n - b_n)^2$，则我们得到最佳逼近。我们可以将 $i = 1, \dots, n$ 的 $a_i - b_i$ 视为 $u$ 与 $v$ 在第 $i$ 个坐标上的误差。

## 练习

- 1. 计算以下每个内积空间 $V$ 的 compv 和 proj_U v，内积如第 5.1 节所定义。

  - a. $V = \mathbb{R}^5$ 且 $u = [1, 0, -2, -1, 2]$ 且 $v = [2, -1, -2, 0, 1]$。

  - b. $V = M_{33}$ 且 $u = \begin{bmatrix} 1 & 0 & -1 \\ 2 & 1 & -1 \\ 0 & -1 & 2 \end{bmatrix}$ 且 $v = \begin{bmatrix} 2 & 1 & 0 \\ -1 & 1 & -2 \\ 2 & 0 & -1 \end{bmatrix}$

  - c. $V = P_2$ 且 $u = 1 + 2x - x^2$ 且 $v = x - 2x^2$。

- 2. 对于以下给定的每个内积空间 $V$，内积如第 5.1 节所定义，子空间 $U$ 和向量 $v$，使用 Gram-Schmidt 过程（如示例 5.27 所示）计算 proj_U v。

  - a. $V = \mathbb{R}^3$ 且 $U = \{ [a, 2a + b, -a - 2b] : a, b \in \mathbb{R} \}$ 且 $v = [1, 1, 1]$。

