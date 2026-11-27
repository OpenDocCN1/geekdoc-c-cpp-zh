

若 \([C_M] \in A_0([F/A])\)，其中 \([A \to F]\) 是 \(M\) 上完备阻碍理论的对偶。纯维 \(\text{rank}A\) 的 DM 堆栈 \(C_M\) 由以下纤维积定义：

![](img/7f7c40051ee673381f85912431adc094_132_0.png)

零截面 \(0_F : M \to F\) 的 Gysin 映射 \(0_F^! : A_*(F) \to A_{*-\text{rank}F}(M)\) 定义了一个 *虚基本类*

\([M]^{\text{vir}} := 0_F^![C_M] \in A_{\text{rank}A-\text{rank}F}(M)_\mathbb{Q}.\)

这里，\(\text{rank}A - \text{rank}F\) 被称为 *虚维度*。

## 示例 3.2.

设 \(M\) 和 \(F\) 如上。注意，Gysin 映射 \(0_F^!\) 是 \(A^{\text{rank}F}(M \to F)_\mathbb{Q}\) 中的一个双变类，其中 \(M \to F\) 由零截面给出（记作 \(0_F\)）。设 \(s : M \to F\) 为 \(F\) 的任意截面。由于 \(0_F\) 是一个双变类，根据（定义的一部分），我们有一个同态

(3.1) \(0_F^! : A_*(M) \to A_{*+\text{rank}F}(s^{-1}(0))_\mathbb{Q}.\)

这个同态称为 * refined 欧勒类*，记作 \(e^!(F) \cap -\).

假设 \(M\) 是光滑的。那么，\([T_M \xrightarrow{ds} F]|_{s^{-1}(0)}\) 成为 \(s^{-1}(0)\) 的一个完备阻碍理论。通过考虑到法锥 \(M_{s^{-1}(0)/M}^D\) 的形变，可以证明

\([s^{-1}(0)]^{\text{vir}} = 0_F^![C_{s^{-1}(0)/M}] = e^!(F) \cap [M] =: e^!(F).\)

设 \(i : s^{-1}(0) \to M\) 为一个嵌入。已知

\(i_*e^!(F) = e(F) \cap [M] =: e(F) \in A_{\dim M-\text{rank}F}(M)_\mathbb{Q},\)

其中 \(e(-)\) 代表一个欧勒类。

## 示例 3.3.

设 \(Q\) 为 \(\mathbb{C}\) 上的光滑射影品种，设 \(C\) 为 \(\mathbb{C}\) 上的射影图式。设 \(f : C \to Q\) 为图式的一个态射。\(f\) 的形变空间和阻碍空间分别为 \(H^0(C, f^*T_Q)\) 和 \(H^1(C, f^*T_Q)\)，其中 \(T_Q\) 是 \(Q\) 的切丛。因此，在稳定映射的模空间 \(\overline{\mathcal{M}}_{g,k}(Q,d)\) 上（回顾，这里每一点是一个带有态射 \(f : C \to Q\) 的曲线 \(C\)），形变空间和阻碍空间的族分别记作 \(\mathbb{R}^\bullet\pi_*f^*T_Q\) 和 \(\mathbb{R}^\bullet\pi_*f^*T_Q\)，其中 \(\pi : \overline{\mathcal{C}} \to \overline{\mathcal{M}}_{g,k}(Q,d)\) 是普适曲线，\(f : \mathcal{C} \to Q\) 是普适态射。它们是双项复形 \(\mathbb{R}\pi_*f^*T_Q\) 的核与余核。注意，由于 \(\overline{\mathcal{M}}_{g,k}(Q,d)\) 已知是射影的，它具有一个局部自由的双项表示。这是 \(\overline{\mathcal{M}}_{g,k}(Q,d)\) 的一个完备阻碍理论（相对于 \(\overline{\mathcal{M}}_{g,k}\)，即属 \(g\) 带 \(k\) 个标记点的预稳定曲线的模空间）。由于 \(\overline{\mathcal{M}}_{g,k}\) 是一个光滑 Artin 堆栈，我们得到一个绝对完备阻碍理论；此过程在 4.1 节中简要说明。反之，任何完备阻碍理论都与形变空间和阻碍空间相关（参见 [2]）。

## 示例 3.4.

一个光滑射影品种 \(Q\) 称为 *凸的*，如果对于任何属 0 曲线 \(C\) 和态射 \(f : C \to Q\)，都有 \(H^1(C, f^*T_Q) = 0\)。对于凸的 \(Q\)，\(\overline{\mathcal{M}}_{0,k}(Q,d)\) 的一个（相对）完备阻碍理论 \(\mathbb{R}\pi_*f^*T_Q\) 是一个局部自由层（在 0 次）。注意，诱导的绝对完备阻碍理论也是 0 次上的一个局部自由层。在此情况下，我们有 \( C_{\overline{\mathcal{M}}_{0,k}(Q,d)} = \overline{\mathcal{M}}_{0,k}(Q,d) \)。这意味着

\( [\overline{\mathcal{M}}_{0,k}(Q,d)]^{vir} = [\overline{\mathcal{M}}_{0,k}(Q,d)], \)

即，虚基本类是基本类。

## 示例 3.5.

\(Q\) 上的一个向量丛 \(U\) 称为 _凸的_，如果对于任何属 0 曲线 \(C\) 和态射 \(f : C \to Q\)，都有 \(H^1(C, f^*U) = 0\)。设 \(P := s^{-1}(0)\) 为 \(Q\) 上凸丛 \(U\) 的一个截面 \(s\) 的零点集（它是空间 \(Q\) 中的一个局部完全交集）。由于

\( \mathbb{R}\pi_* f^* T_P \to \phi^* \mathbb{R}\pi_* f^* T_Q \to \phi^* \mathbb{R}\pi_* f^* U \) 是一个精确三角，其中 \(\phi : \overline{\mathcal{M}}_{0,k}(P,d) \longrightarrow \overline{\mathcal{M}}_{0,k}(Q,d)\) 是由 \(P \subset Q\) 诱导的嵌入，\(\phi^*\mathbb{R}\pi_* f^* T_Q \to \phi^*\mathbb{R}\pi_* f^* U\) 的锥的 \(((-1)\text{-移位})\) 是 \(\overline{\mathcal{M}}_{0,k}(P,d)\) 的一个相对完备阻碍理论。

再假设 \(Q\) 是凸的。设 \(F := \mathbb{R}\pi_* f^* U\) 为一个局部自由层。根据示例 3.2，我们有

\( [\overline{\mathcal{M}}_{0,k}(P,d)]^{vir} = e^!(F) \text{ 且 } \phi_*[\overline{\mathcal{M}}_{0,k}(P,d)]^{vir} = e(F). \)

设 \(M\) 和 \([A \xrightarrow{d} F]\) 如上。再假设存在一个余截 \(\sigma : F \to \mathcal{O}_M\)，使得 \(\sigma \circ d = 0\)。设 \(Y := (p^*\sigma \circ f_P)^{-1}(0)\) 和 \(X := Z(\sigma)\)，其中 \(p : F \to M\) 是一个投影。闭子堆栈 \(Z(\sigma) \subset M\) 的定义在示例 2.1 中介绍。我们有一个闭浸入序列

\( X \subset M \subset Y \subset F, \)

其中第二个嵌入 \(M \subset Y\) 由 \(F\) 的零截面给出。Kiem 和 Li 在 [11] 中证明了 \(C_M \subset Y\)。在同一篇论文中，他们构造了一个余截定位的 Gysin 映射

\( 0^!_{F,\sigma} : A_*(Y) \to A_{*-\text{rank}F}(X)_\mathbb{Q}. \)

使得

\( A_*(Y) \longrightarrow A_*(F) \quad \downarrow 0^!_{F,\sigma} \quad \quad \downarrow \phi_* \quad A_*(X)_\mathbb{Q} \longrightarrow A_*(M)_\mathbb{Q} \) (3.2)

是交换的。注意，水平态射是由闭浸入诱导的适当前推。它们定义了一个 _余截定位虚基本类_

\( [M]^{vir} := 0^!_{F,\sigma}[C_M] \in A_{\text{rank}A-\text{rank}F}(X)_\mathbb{Q}. \)

因此，根据 (3.2)，我们有 \([M]^{vir}_\sigma = [M]^{vir}\)。

## 3.2. 通过定位切恩字符构造虚类.

设 \(M\)、\([A \xrightarrow{d} F]\)、\(p : F \to M\)、\(\sigma : F \to \mathcal{O}_M\)、\(Y\) 和 \(X\) 如上。\(F\) 上的以下链

\( \cdots \to \mathbb{G}_k \wedge^{2k} p^* F^\vee \xrightarrow{\wedge p^*\sigma^* + i_{t_F}} \mathbb{G}_k \wedge^{2k-1} p^* F^\vee \xrightarrow{\wedge p^*\sigma^* + i_{t_F}} \mathbb{G}_k \wedge^{2k} p^* F^\vee \to \cdots \)

仅在 \(Y\) 上可以是一个复形。为了记号简洁，我们将这个在 \(Y\) 上（而非在 \(F\) 上）的复形记作 \((p^*\sigma, t_F)\)，并也称其为 Koszul 复形。\(Y\) 上的一个 2-周期复形 \((p^*\sigma, t_F)\) 在 \(X\) 之外是精确的。因此，我们有一个同态

\( \text{ch}_X^Y((p^*\sigma, t_F)) : A_*(Y) \to A_*(X)_\mathbb{Q}. \)

在 [12] 中，已证明：

## 定理 3.6 ([12]).

```
(3.3) \(\text{td}(F|_X) \cdot \text{ch}_X^Y(p^*\sigma, t_F) = 0_{F|_X} : A_*(Y) \to A_*(X)_\mathbb{Q}.\)
```

当 \(\sigma = 0\) 时，定理 3.6 在 [13, Proposition 2.3(vi)] 中得到证明。在 [12] 中，[13] 中关于 \(\sigma = 0\) 情况的结果被用于证明 (3.3)。证明的其他部分通过 \(\mathbb{A}^1\)-同伦性质完成。Kiem 和作者证明了所谓的 \(\mathbb{A}^1\)-同伦性质的分裂原理，这是证明 (3.3) 的关键。

## 分裂原理.

设 \(Y\) 为一个 DM 堆栈。假设给定以下内容：

- (1) \(Y\) 上向量丛的一个短精确序列，

```
\(0 \to K \xrightarrow{f} E \xrightarrow{g} Q \to 0.\)
```

- (2) 存在截面 \(\beta : \mathcal{O}_Y \to E\) 和 \(\beta_K : \mathcal{O}_Y \to K\).

- (3) 存在余截 \(\alpha : E \to \mathcal{O}_Y\) 和 \(\alpha_Q : Q \to \mathcal{O}_Y\).

假设以下内容成立：

- (1) \(\alpha \circ \beta = 0\).

- (2) \(\alpha = \alpha_Q \circ g\).

- (3) \(Z(\alpha, \beta) = Z(\alpha_Q) \cap Z(\beta_K)(=: X)\).

- (4) \(\alpha_Q\) 和 \(\beta_K\) 是正规截面。

那么我们有

```
(3.4) \(\text{ch}_X^Y((\alpha, \beta)) = (-1)^{\text{rank}Q} \text{td}(E|_X)^{-1} i_{Z(\alpha_Q, \beta)}^! \circ i_{Z(\beta_K)}^!,\)
```

其中 \(i_{Z(\alpha_Q, \beta)}^!\) 和 \(i_{Z(\beta_K)}^!\) 分别是关于 \(Z(\alpha_Q, \beta)\) 和 \(Z(\beta_K)\) 到 \(Z(\beta_K)\) 和 \(Y\) 的正规浸入的 Gysin 拉回。注意，假设 (3) 和 (4) 可以减弱以得到 (3.4) 的类似陈述（参见 [12, Lemma 2.4]）。

## 注释 3.7.

分裂原理证明的关键思想是在 \(Y \times \mathbb{A}^1\) 上构造一个与 \(E\) 同秩的向量丛 \(P\)、一个截面 \(\beta_P\) 和 \(P\) 的一个余截 \(\alpha_P\)，使得其对 \(\lambda \in (\mathbb{A}^1 \setminus \{0\})\) 的限制是带有 \(\beta\) 和 \(\alpha\) 的 \(E\)，而其对 \(\lambda = 0\) 的限制是带有 \(\beta_K \oplus 0\) 和 \(0 \oplus \alpha_Q\) 的 \(K \oplus Q\)。这可以通过以下方式完成：设 \(P\) 为

```
\(\widehat{K} \xrightarrow{(\text{id}_K, f)} \widehat{K} \oplus \widehat{E},\)
```

的余核，其中 \(\widehat{K}\) 和 \(\widehat{E}\) 分别是 \(K\) 和 \(E\) 到 \(Y \times \mathbb{A}^1\) 的拉回。一个截面 \(((1-\lambda)\beta_K, \lambda\beta) : \mathcal{O}_{Y \times \mathbb{A}^1} \to \widehat{K} \oplus \widehat{E}\) 通过复合定义 \(P\) 上的一个截面 \(\beta_P\)。一个余截 \((0, \alpha) : \widehat{K} \oplus E \to \mathcal{O}_{Y \times \mathbb{A}^1}\) 可以分解以定义 \(P\) 上的一个余截 \(\alpha_P\)。注意 \(\alpha_P \circ \beta_P = 0\)。通过正规态射 \(\{\lambda\} \hookrightarrow \mathbb{A}^1\) 对 \(\text{ch}_{X \times \mathbb{A}^1}^{Y \times \mathbb{A}^1}((\alpha_P, \beta_P))\) 的 Gysin 拉回，利用 \(\mathbb{A}^1\)-同伦性质证明了分裂原理。

## 注释 3.8.

(3.3) 的证明如下：设 \(p : M' := Bl_{Z(\sigma)}M \to M\) 为 \(M\) 沿 \(Z(\sigma)\) 的爆破，设 \(D\) 为一个例外除数，

![](img/7f7c40051ee673381f85912431adc094_134_0.png)

设 \(K\) 为 \(M'\) 上由 \(p^*F \to \mathcal{O}_{M'}(-D)\) 的核定义的向量丛。设 \(Y' := Y \times_M M'\) 为一个纤维积，设 \(q : Y' \to M'\) 为一个自然态射。

我们有以下内容：

