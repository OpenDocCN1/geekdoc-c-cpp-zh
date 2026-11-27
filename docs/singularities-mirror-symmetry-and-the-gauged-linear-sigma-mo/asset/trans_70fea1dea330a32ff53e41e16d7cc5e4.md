

## 奇异性理论与镜像对称

Todor Milanov

### 摘要。

本系列讲座的主要目的是概述奇异性理论中K. Saito的原始形式理论，并利用该理论阐述Fermat型Calabi-Yau orbifolds的镜像对称。我们还提出了一种有效的方法，以显式计算关于Novikov变量的Gromov-Witten不变量的解析延拓。

## 1. Givental的高类重构

遵循Dubrovin [5]，我们回顾Frobenius流形的概念。然后通过定义半单Frobenius流形的所谓*总祖先势*来继续（参见[6, 7]）。

### 1.1. Frobenius流形。

假设B是复流形，\(\mathcal{T}_B\)是B上的全纯向量场层。流形B配备了以下结构：

- (F1) 一个非退化对称双线性配对
  
  \((\cdot, \cdot) : \mathcal{T}_B \otimes \mathcal{T}_B \to \mathcal{O}_B.\)

- (F2) Frobenius乘法：交换结合乘法
  
  \(\bullet : \mathcal{T}_B \otimes \mathcal{T}_B \to \mathcal{T}_B,\)
  使得 \((v_1 \bullet v_2, w) = (v_1, v_2 \bullet w) \forall v_1, v_2, w \in \mathcal{T}_B.\)

- (F3) 单位向量场：全局向量场 \(e \in \mathcal{T}_B(B)\)，使得
  
  \(e \bullet v = v, \nabla^{\text{L.C.}}_v e = 0, \forall v \in \mathcal{T}_B,\)
  
  其中 \(\nabla^{\text{L.C.}}\) 是配对 \((\cdot, \cdot)\) 的Levi-Civita连接。

- (F4) 欧拉向量场 \(E \in \mathcal{T}_B(B)\)，使得
  
  \(E(v_1, v_2) - ([E, v_1], v_2) - (v_1, [E, v_2]) = (2 - D)(v_1, v_2)\)
  
  对于某个常数 \(D \in \mathbb{C}.\)

给定数据(F1)-(F4)，我们在向量丛 $TB \times \mathbb{C}^* \to B \times \mathbb{C}^*$ 上定义所谓的Dubrovin连接

\(\nabla_v := \nabla^{\text{L.C.}}_v - z^{-1}v^\bullet, \quad v \in \mathcal{T}_B,\)
\(\nabla_{\partial/\partial z} := \frac{\partial}{\partial z} - z^{-1}\theta + z^{-2}E^\bullet,\)

其中 \(z\) 是 \(\mathbb{C}^* = \mathbb{C} \setminus \{0\}\) 上的标准坐标，\(v^\bullet\) 是由向量场 \(v\) 的Frobenius乘法定义的 \(\mathcal{T}_B\) 的一个自同态，而 \(\theta : \mathcal{T}_B \to \mathcal{T}_B\) 是由以下定义的 \(\mathcal{O}_B\)-模态射

\(\theta(v) := \nabla^{\text{L.C.}}_v(E) - \left(1 - \frac{D}{2}\right)v.\)

**定义 1.1.** 满足性质(F1)-(F4)的数据 \(((\cdot, \cdot)^\bullet, e, E)\)，如果相应的Dubrovin连接是平坦的，则称为共形维 \(D\) 的 *Frobenius结构*。

Dubrovin连接的平坦性意味着配对 \((\cdot, \cdot)\) 的Levi-Civita连接 \(\nabla^{\text{L.C.}}\) 是平坦的。假设 \(B\) 是可缩的，并固定一个参考点 \(t^e \in B\)。利用关于 \(\nabla^{\text{L.C.}}\) 的平行输运，将切丛 \(TB = B \times H\) 平凡化，其中 \(H := T_{t^e}B\)。向量空间 \(H\) 自然地与平坦向量场空间相识别。固定 \(H\) 的一组基 \(\{\phi_\alpha\}_{\alpha=1}^N\)。对偶基 \(\{\phi^\alpha\}_{\alpha=1}^N \subset H^*\) 由全局全纯1-形式组成。Frobenius流形的公理意味着 \(\phi^\alpha\) 是闭的，因此，对于某些全纯函数 \(t_\alpha\)，有 \(\phi^\alpha = dt_\alpha\)。虽然 \(t = (t_1, \dots, t_N)\) 可能不是 \(B\) 上的全局坐标，但它们总是局部全纯坐标。此外，根据定义，坐标向量场 \(\partial/\partial t_\alpha = \phi_\alpha\)。

### 1.2. Givental的 \(R\)-矩阵。假设 \(B\) 是一个Frobenius流形。

**定义 1.2.** 如果存在 \(t_0\) 在 \(B\) 中的开邻域 \(B_0\) 以及 \(B_0\) 上的坐标 \(u(t) = (u_1(t), \dots, u_N(t))\)，称为 *规范坐标*，使得

\(\frac{\partial}{\partial u_i} \bullet \frac{\partial}{\partial u_j} = \delta_{i,j} \frac{\partial}{\partial u_j}, \quad \left(\frac{\partial}{\partial u_i}, \frac{\partial}{\partial u_j}\right) = \frac{\delta_{i,j}}{\Delta_j},\)

其中 \(\Delta_j \in \mathcal{O}_B(B_0)\) 且对于所有 \(t \in B_0\)，\(\Delta_j(t) \neq 0\)，则点 \(t_0 \in B\) 称为 *半单*。

所有不是半单的点 \(t \in B\) 的子集 \(\mathcal{K}\) 称为 *焦点集*。它要么是空子集，要么是整个流形 \(B\)，要么是解析超曲面。在这些讲座中，我们将关注 \(\mathcal{K} \neq B\) 的情况。

假设 \(t_0 \in B\) 是一个半单点，且 \(B_0\) 是 \(t_0\) 的一个具有规范坐标 \(u(t) = (u_1(t), \dots, u_N(t))\) 的邻域。让我们构造切丛 \(TB_0 = B_0 \times H\) 的一个平凡化，\((t, v) \mapsto (t, \Psi(t)v)\)，

其中

\(\Psi(t)e_i = \sqrt{\Delta_i} \frac{\partial}{\partial u_i} = \sum_{a=1}^N \sqrt{\Delta_i} \frac{\partial t_a}{\partial u_i} \phi_a,\)

其中 \(\{e_i\}_{i=1}^N\) 是 \(\mathbb{C}^N\) 的标准基。

### 命题 1.3.

存在一个唯一的级数

\( R(t, z) = 1 + \sum_{k=1}^{\infty} R_k(t) z^k, \quad R_k(t) \in \text{End}(\mathbb{C}^N), \)

使得

\(\nabla \left( \Psi(t) R(t, z) e^{U(t)/z} \right) = 0,\)

其中 \( U(t) \) 是一个对角矩阵，其对角元为 \( u_1(t), \dots, u_N(t) \)。该级数满足辛条件 \( R(t, z)R(t, -z)^\text{T} = 1 \)，其中 \( ^\text{T} \) 是关于Frobenius配对的转置。

### 1.3. 量化形式主义。

给定一个配备非退化配对 \((\cdot, \cdot)\) 的向量空间 \( H \) 和一个向量 \( e \in H \)，我们构造向量空间 \( \mathcal{H} := H[[z]] \)，即系数在 \( H \) 中的 \( z \) 的形式Laurent级数空间。形式

\(\Omega(f_1, f_2)(z) = \text{Res}_{z=0} (f_1(-z), f_2(z)) dz\)

将 \( \mathcal{H} \) 变为一个辛向量空间。

令 \(\{\phi^\alpha\}_{\alpha=1}^N \subset H\) 成为关于配对 \((\cdot, \cdot)\) 与 \(\{\phi_\alpha\}_{\alpha=1}^N\) 对偶的基。那么以下线性函数

\( p_{k, \alpha}(f) := \Omega(f, \phi_\alpha z^k), \quad q_{k, \alpha}(f) := \Omega(\phi^\alpha(-z)^{-k-1}, f) \)

是在 \( \mathcal{H} \) 上的Darboux坐标。最后，让我们还引入 *Fock空间*

\(\mathbb{C}_\hbar[q_{k, \alpha} + \delta_{1, \alpha} c_a (1 \le a \le N, k \ge 0)],\)

其中 \(\mathbb{C}_\hbar\) 是 \(\hbar^{\frac{1}{2}}\) 的形式Laurent级数域，常数 \(c_a\) 是 \(e\) 在基 \(\{\phi_\alpha\}\) 中的坐标，即 \(e = \sum_{\alpha=1}^N c_\alpha \phi_\alpha\)。量化形式主义由Fock空间的两个射影表示组成。第一个定义在 \(\mathcal{H}\) 上的二次Hamilton量的Poisson Lie代数上，第二个定义在 \(\mathcal{H}\) 的无穷小辛变换的Lie代数上。

- 1) 假设 \( h \in \mathbb{C}[p_{k, \alpha}, q_{k, \alpha}] \) 是一个任意的形式级数。那么我们定义

\(\widehat{h} := h(\widehat{p}, \widehat{q}) \text{ ,}\)

其中

\(\widehat{p}_{k, \alpha} = \sqrt{\hbar} \frac{\partial}{\partial q_{k, \alpha}}, \quad \widehat{q}_{k, \alpha} = \frac{1}{\sqrt{\hbar}} q_{k, \alpha}\)

并且 \( : : \) 是正则序，即首先应用微分。注意 \(\widehat{h}\) 是一个形式微分算子。一般来说，它可能无法作用于Fock空间。

- 2) 假设现在 \( A \in \text{End}(\mathcal{H}) \) 是一个无穷小辛变换，即，

\(\Omega(Af_1, f_2) + \Omega(f_1, Af_2) = 0, \quad \forall f_1, f_2 \in \mathcal{H}.\)

那么映射 \( f \mapsto Af \) 可以被视为 \(\mathcal{H}\) 上的一个线性Hamilton向量场，其Hamilton量为

\( h_A(f) = \frac{1}{2} \Omega(Af, f). \)

根据定义，$f = \sum_{k,a} (q_{k,a} \phi_a z^k + p_{k,a} \phi^a (-z)^{-k-1})$，所以 $h_A$ 是 $p$ 和 $q$ 的二次函数。我们定义 \(\widehat{A} := h_A\)，换句话说，

\(\widehat{A} = \sum_{k,i \ge 0} \sum_{1 \le i,j \le N} \left( \frac{1}{2\hbar} \Omega(A_i \phi^i z^k, \phi^j z^k) q_{k,i} q_{j,j} + \Omega(A_i \phi^i z^k, \phi^j (-z)^{-1-k}) q_{k,i} \frac{\partial}{\partial q_{j,j}} \right.\)
\(\left. + \frac{\hbar}{2} \Omega(A \phi^i (-z)^{-k-1}, \phi^j (-z)^{-l-1}) \frac{\partial^2}{\partial q_{k,i} \partial q_{l,j}} \right).\)

### 1.4. 总祖先势。

根据定义，Witten-Kontsevich tau函数用于定义在属g且带有n个标记点的稳定Riemann曲面的模空间 \(\overline{\mathcal{M}}_{g,n}\) 上的某些交点数，这些曲面最多具有节点奇异性。更精确地说，

\(\mathcal{D}_{pt}(h, t) = \exp \left( \sum_{g,n=0}^\infty \frac{\hbar^{g-1}}{n!} \int_{\overline{\mathcal{M}}_{g,n}} \mathbf{t}(\psi_1) \cdots \mathbf{t}(\psi_n) \right),\)

其中 \(\mathbf{t}(\psi) = \sum_{k=0}^\infty t_k \psi^k\)，\(h\) 和 \(t_k (k \ge 0)\) 是形式变量，而 \(\psi_i (1 \le i \le n)\) 是 \(\overline{\mathcal{M}}_{g,n}\) 上由第i个标记点处的余切线形成的orbifold线丛的第1 Chern类。Witten（参见[20]）猜想并由Kontsevich（参见[10]）证明，\(\mathcal{D}_{pt}\) 是KdV层级的一个tau函数。

如果 \(t \in B \setminus \mathcal{K}\) 是一个半单点，那么我们定义

(1.1) \(\mathcal{A}_i(h, \mathbf{q}) := \left( \Psi(t) R(t, z) \Psi(t)^{-1} \right)^{\wedge} \prod_{i=1}^N \mathcal{A}_i^{(i)}(h, \mathbf{q}),\)

其中记号如下：算子级数 \(\Psi(t) R(t, z) \Psi(t)^{-1}\) 是形式为 \(e^A\) 的辛变换，其中 \(A\) 是一个无穷小辛变换。其量化定义为 \(e^A\)。形式幂级数 \(\mathcal{A}_i^{(i)}(h, \mathbf{q})\) 通过以下替换从Witten-Kontsevich tau函数得到：

\(h \mapsto h \Delta_i, \quad t_k \mapsto \delta_{k,1} + q_k(u_i),\)

其中 \(\mathbf{q} = (q_0, q_1, \dots)\) 是取值在 \(H\) 上的形式向量变量序列。\(q_k\) 关于基 \(\{\phi_a\}\) 的坐标将记为 \(q_{k,a}\)。那么

\(q_k(u_i) = \sum_{a=1}^N q_{k,a} \frac{\partial u_i}{\partial \theta_a}.\)

形式幂级数 (1.1) 称为相应的半单Frobenius结构的 *总祖先势*。很容易检查 \(\mathcal{A}_i(h, \mathbf{q})\) 是Fock空间的一个元素。

## 2. 奇异性理论中的对偶子空间

Frobenius流形的首批例子可以在K. Saito的工作中找到（参见[18]）。Frobenius流形的概念当时尚不存在。Saito研究了他称为 *原始* 的某些全纯形式的周期。特别是，他在带有孤立临界点的全纯函数的miniversal展开的基上引入了一种平坦结构。结果表明，Saito的平坦结构与Frobenius流形的平坦结构一致。在这次讲座中，我们希望概述Saito的理论。

