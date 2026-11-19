

证明。(i) (a) 对于所有 $x \in \mathbb{R}^n$ 和 $y \in \mathbb{R}^m$，

$Ax \cdot y = x \cdot A^\top y = (A^\top)^\top x \cdot y.$

因此，

\(\forall y \in \mathbb{R}^m, \ Ax \cdot y = (A^\top)^\top x \cdot y, \ \Rightarrow \forall x \in \mathbb{R}^n, \ Ax = (A^\top)^\top x, \ \Rightarrow A = (A^\top)^\top.\)

(b) 根据定义，

$[Im A]^\perp = \{ y \in \mathbb{R}^m : Ax \cdot y = 0, \ \forall x \in \mathbb{R}^n \}.$

但是

$0 = Ax \cdot y = x \cdot A^\top y, \ \forall x \in \mathbb{R}^n \ \Rightarrow A^\top y = 0 \ \Rightarrow y \in \text{Ker } A^\top.$

反之，

$y \in \text{Ker } A^\top \ \Rightarrow A^\top y = 0 \ \Rightarrow \forall x \in \mathbb{R}^n, \ x \cdot A^\top y = 0$

且

$0 = x \cdot A^\top y = Ax \cdot y, \ \forall x \in \mathbb{R}^n \ \Rightarrow y \in [Im A]^\perp.$

(c) 通过将 (5.6) 中的 $A$ 替换为 $A^\top$ 并使用恒等式 (5.5)，

$[Im A^\top]^\perp = \text{Ker } (A^\top)^\top = \text{Ker } A \ \Rightarrow ([Im A^\top]^\perp)^\perp = (\text{Ker } A)^\perp.$

最后，根据定理 5.1，由于 $Im A^\top$ 是线性子空间 $(Im A^\top)^{\perp \perp} = Im A^\top.$

(ii) 根据线性性质，凸（锥）的像是凸（锥）。对于闭集，为每个 $x \in \mathbb{R}^n$ 引入 *等价类* $[x] = x + \text{Ker } A$ 的 *商空间* $\mathbb{R}^n / \text{Ker } A$。由于 $A$ 是线性的，$A[x] = A(x + \text{Ker } A) = \{Ax\}$ 且映射

$[x] \mapsto \tilde{A}[x] \stackrel{\text{def}}{=} Ax : \mathbb{R}^n / \text{Ker } A \to \text{Im } A$

定义良好、线性且双射。因此，$\tilde{A}$ 和 $\tilde{A}^{-1}$ 是连续的，任何闭集 $[U]$ 的像是闭集。由于 $AU = \tilde{A}[U]$，$AU$ 是闭集。$\square$

## 5.2 对偶锥

我们现在通过仅要求正性而非等于零来削弱正交性的概念。

### 定义 5.1。

令 $U \subset \mathbb{R}^n$。

- (i) 与 $U$ 关联的集合

$U^* \stackrel{\text{def}}{=} \{ y \in \mathbb{R}^n : y \cdot x \ge 0, \ \forall x \in U \}.$ (5.8)

如果 $U = \varnothing$，则 $U^* = \mathbb{R}^n$。集合 $U^*$ 将被称为 $U$ 的对偶。$\square$

- (ii) 定义 $U$ 的 *双对偶* $U^{**}$ 为 $(U^*)^*$。$\square$

集合 \( U^* \) 证明是 $\mathbb{R}^n$ 中的一个闭凸锥。因此，即使 $U$ 在 $\mathbb{R}^n$ 中不是一个锥，我们也将称 \( U^* \) 为 $U$ 的对偶锥。\( U^* \) 的对偶 \( U^{**} \) 将被称为 $U$ 的双对偶锥。

### 定理 5.3。

给定 \( U \subseteq \mathbb{R}^n \)，集合 \( U^* \) 是 $\mathbb{R}^n$ 中的一个闭凸锥。

**证明。** 我们首先证明对于所有 \( \lambda > 0 \) 和 \( h \in U^* \)，\( \lambda h \in U^* \)。确实，根据定义，
\( h \cdot x \ge 0, \forall x \in U \text{ and } \lambda > 0 \Rightarrow (\lambda h) \cdot x = \lambda h \cdot x \ge 0. \)
因此，\( U^* \) 是 $\mathbb{R}^n$ 中的一个锥。要证明凸性，使用定理 3.1。只需验证 (3.3) 成立。对于 \( U^* \) 中的所有 \( h_1 \) 和 \( h_2 \)，
\( (h_1 + h_2) \cdot x = h_1 \cdot x + h_2 \cdot x \ge 0, \forall x \in U \)
因为每一项对于所有 \( x \in U \) 都是正的。最后，要证明 \( U^* \) 是闭的，我们表明 \( U^* \) 的所有极限点 \( h \) 都属于 \( U^* \)。确实，如果
\( \exists \{h_n\} \subset U^* \text{ such that } h_n \to h, \)
那么，根据内积的连续性，对于 \( U \) 中的所有 x，
\( 0 \le h_n \cdot x \to h \cdot x \Rightarrow \forall x \in U, \ h \cdot x \ge 0. \)
这证明了 \( U^* \) 是闭的，并完成了证明。

### 示例 5.1。

令 \( U = \mathbb{R}^n \)。根据定义，\( h \in (\mathbb{R}^n)^* \) 当且仅当
\( \forall x \in \mathbb{R}^n, \ h \cdot x \ge 0 \Rightarrow h \cdot (\pm x) \ge 0 \Rightarrow \pm h \cdot x \ge 0 \Rightarrow h \cdot x = 0. \)
由于这对所有 \( x \in \mathbb{R}^n \) 都成立，\( h = 0 \) 且 \( (\mathbb{R}^n)^* = \{0\} \)。

### 示例 5.2。

令 \( U = B_r(0) \)，其中 \( r > 0 \)。根据定义，\( h \in B_r(0)^* \) 当且仅当
\( \forall x \in B_r(0), \ h \cdot x \ge 0 \Rightarrow h \cdot (\pm x) \ge 0 \Rightarrow \pm h \cdot x \ge 0 \Rightarrow h \cdot x = 0. \)
此外，对于所有 \( 0 \neq x \in \mathbb{R}^n \)，
\( \frac{r}{2\|x\|}x \in B_r(0) \text{ and } h \cdot \left( \frac{r}{2\|x\|}x \right) = 0 \Rightarrow \forall x \in \mathbb{R}^n, \ h \cdot x = 0 \)
并且必然 \( h = 0 \) 且 \( B_r(0)^* = \{0\} \)。

### 示例 5.3。

令 \( U = \{(x,y) : y \ge 0\} \)。根据定义，\( h = (x^*, y^*) \in U^* \) 当且仅当
\( \forall x \in \mathbb{R}, \forall y \ge 0, \ x^*x + y^*y \ge 0 \)
\( \Rightarrow \forall x \in \mathbb{R}, \ x^*x \ge 0 \text{ and } \forall y \ge 0, \ y^*y \ge 0 \Rightarrow x^* = 0 \text{ and } y^* \ge 0. \)
反之，如果 \( x^* = 0 \) 且 \( y^* \ge 0 \)，那么对于所有 \( x \in \mathbb{R} \) 和所有 \( y \ge 0 \)，
\( x^*x + y^*y = y^*y \ge 0 \Rightarrow (x^*, y^*) \in U^* \)
且 \( U^* = \{(x^*, y^*) : y^* \ge 0 \text{ 且 } x^* = 0\} \)。

### 示例 5.4。

令 $U = \{(x, y) : x \ge 0 \text{ 且 } y \ge 0\}$。根据定义，$(x^*, y^*) \in U^*$ 当且仅当

$\forall x \ge 0, \forall y \ge 0, \quad x^* x + y^* y \ge 0$

$\Rightarrow \forall x \ge 0, \quad x^* x \ge 0 \text{ and } \forall y \ge 0, \quad y^* y \ge 0 \Rightarrow x^* \ge 0 \text{ and } y^* \ge 0.$

反之，如果 $x^* \ge 0$ 且 $y^* \ge 0$，那么对于所有 $x \ge 0$ 和所有 $y \ge 0$，

$x^* x + y^* y \ge 0 \Rightarrow (x^*, y^*) \in U^*$

且 $U^* = \{(x^*, y^*) : y^* \ge 0 \text{ 且 } x^* \ge 0\} = U.$

我们将需要以下性质。

### 定理 5.4。

(i) 对于 $\mathbb{R}^n$ 的任何子集 $U_1$ 和 $U_2$，

$U_1 \subset U_2 \Rightarrow U_2^* \subset U_1^*.$ (5.9)

(ii) 给定 $U \subset \mathbb{R}^n$，

$(\overline{U})^* = U^*, \quad (\mathbb{R}^+ U)^* = U^*, \quad (\text{co } U)^* = U^*, \quad (\overline{\mathbb{R}^+ \text{co } U})^* = U^*,$ (5.10)

其中 co $U$ 是 $U$ 的凸包：

$\text{co } U \stackrel{\text{def}}{=} \{ \lambda x + (1 - \lambda) y : \forall x, y \in U, \lambda \in [0, 1] \}.$ (5.11)

### 注释 5.1。

给定 $U \subset \mathbb{R}^n$ 使得 $0 \in \text{int } U$，则 $U^* = \{0\}$。确实，存在一个球 $B_r(0) \subset U$。因此，根据示例 5.2，$U^* \subset B_r(0)^* = \{0\}$。

### 定理 5.4 的证明。

(i) 对于所有 $h \in U_2^*$，

$h \cdot x \ge 0, \quad \forall x \in U_2$

并且由于 $U_1 \subset U_2$，

$h \cdot x \ge 0, \quad \forall x \in U_1 \quad \Rightarrow \quad h \in U_1^*.$

(ii) (a) $((\overline{U})^* = U^*)$ 根据部分 (i)，$U \subset \overline{U}$ 蕴含 $(\overline{U})^* \subset U^*$。如果 $h \in U^*$ 且 $x \in \overline{U}$，那么存在一个序列 $\{x_n\} \subset U$ 使得 $x_n \to x$。由于 $h \in U^*$，那么

$h \cdot x_n \ge 0, \quad \forall n,$

并且，根据标量积的连续性，取极限，

$h \cdot x \ge 0 \quad \Rightarrow \forall h \in U^*, \quad h \cdot x \ge 0, \quad \forall x \in \overline{U} \quad \Rightarrow h \in \overline{U}^*.$

(b) ($U^* = (\mathbb{R}^+ U)^*$) 根据部分 (i)，$U \subset \mathbb{R}^+ U$ 蕴含 $(\mathbb{R}^+ U)^* \subset U^*$。给定 $h \in U^*$，对于所有 $x \in U$ 和 $\lambda > 0$，

$h \cdot (\lambda x) = \lambda h \cdot x \ge 0 \quad \Rightarrow h \in (\mathbb{R}^+ U)^*.$

(c) ($U^* = (co U)^*$) 根据部分 (i)，$U \subset co U$ 蕴含 $(co U)^* \subset U^*$。给定 $x^* \in U^*$，对于 $U$ 中的所有 $x$ 和 $y$ 以及 $\lambda \in [0, 1]$，

$x^* \cdot (\lambda x + (1 - \lambda)y) = \lambda x^* \cdot x + (1 - \lambda)x^* \cdot y \ge 0 \Rightarrow x^* \in (co U)^*.$

从前三个恒等式，我们得到第四个

$(\overline{\mathbb{R}^+ co U})^* = (\mathbb{R}^+ co U)^* = (co U)^* = U^*.$

对偶性不区分 $\mathbb{R}^n$ 的子集 $U$ 与由 $U$ 在 $\mathbb{R}^n$ 中生成的闭凸锥。

### 定理 5.5。

(i) 对于任何 $U \subset \mathbb{R}^n$，$U \subset (U^*)^*$ 并且如果 $U = C$，$\mathbb{R}^n$ 中的一个非空闭凸锥，那么

$C = (C^*)^*.$ (5.12)

对于所有 $U \subset \mathbb{R}^n$，

$(U^*)^* = \overline{\mathbb{R}^+ co U}.$ (5.13)

(ii) 令 $U_1 \subset \mathbb{R}^n$ 并令 $U_2$ 为 $\mathbb{R}^n$ 中的一个闭凸锥。那么

$U_1 \subset U_2 \Longleftrightarrow U_2^* \subset U_1^*.$ (5.14)

证明。(i) 如果 $x \in U$，那么根据 $U^*` 的定义，

$\forall x^* \in U^*, x^* \cdot x \ge 0 \Rightarrow x \in (U^*)^* \Rightarrow U \subset (U^*)^*.$

现在假设 $U = C`，$\mathbb{R}^n` 中的一个闭凸锥。给定 $z \in (C^*)^*`，考虑以下极小化问题：

$\inf_{x \in C} f(x), f(x) \stackrel{\text{def}}{=} \frac{1}{2} \| x - z \|^2.$

这个问题在 $x_0 \in C` 处有唯一解。确实，$f` 是连续的且 $C` 是闭凸集。此外，$f` 在无穷处具有增长性质（第 2 章定理 5.5）。因此它在 $C` 中具有有界下截面（第 2 章定理 5.4）。然后根据第 2 章定理 5.3，存在一个极小化点 $x_0 \in C`。由于 $f` 在 $\mathbb{R}^n` 上是 $C^2` 类且其黑森矩阵是单位矩阵，$f` 是严格凸的且 $x_0 \in C` 是唯一的。此外，由于 $C` 是 $\mathbb{R}^n` 中的一个闭凸锥，极小化点 $x_0 \in C` 由定理 3.2 的推论 1(iii) 中的 (3.10) 完全刻画：

$\nabla f(x_0) \cdot x_0 = (x_0 - z) \cdot x_0 = 0 \text{ and } \forall x \in C, \nabla f(x_0) \cdot x - (x_0 - z) \cdot x \ge 0.$ (5.15)

我们现在证明 $x_0 = z`。根据 $C^*` 的定义，(5.15) 中的第二个不等式蕴含

$(x_0 - z) \in C^*.$ (5.16)

另一方面，从 (5.15) 中的第一个等式，

$\| x_0 - z \|^2 = (x_0 - z) \cdot x_0 - (x_0 - z) \cdot z = -(x_0 - z) \cdot z$ (5.17)

