
# 第3章
## 可去奇点

我们将研究柯西-黎曼方程、拉普拉斯方程和极小曲面方程的可去奇点。由于这些方程具有散度形式 $\mathrm{div}[\phi\langle Du\rangle]=0$，上一章建立的分部积分定理是一个自然工具。我们通过豪斯多夫测度定义可去集，大多不带任何拓扑限制。这些结果由简短而简单的论证建立，这些论证依赖于偏微分方程弱解与强解之间的关系。关于分布和弱解的一些基本事实将不加证明地陈述。我们并未试图综述有关可去奇点的漫长历史。

### 3.1. 分布

*多重指标*是一个 $n$ 元组 $\alpha := (\alpha_1, \dots, \alpha_n)$，其中 $\alpha_i$ 是非负整数。令 $|\alpha| := \sum_{i=1}^{n} \alpha_i$ 且

$$D^{\alpha} := D_1^{\alpha_1} \cdots D_n^{\alpha_n} = \left( \frac{\partial}{\partial \xi_1} \right)^{\alpha_1} \cdots \left( \frac{\partial}{\partial \xi_n} \right)^{\alpha_n}.$$

注意，若 $|\alpha|=0$，则对任意 $f : \mathbb{R}^n \to \mathbb{C}$ 有 $D^{\alpha}f = f$。

设 $\Omega \subset \mathbb{R}^n$ 是一个开集。采用约定 (1.1.2)，我们说 $C_c^{\infty}(\Omega; \mathbb{C})$ 中的序列 $\{\varphi_i\}$ *在检验函数意义下收敛于零*，如果下列条件成立：

- (i) 对某个开集 $U \Subset \Omega$，$\{\varphi_i\}$ 是 $C_c^{\infty}(U;\mathbb{C})$ 中的序列；
- (ii) 对每个多重指标 $\alpha$，$\lim |D^{\alpha} \varphi_i||_{L^{\infty}(\Omega;\mathbb{C})} = 0$。

配备该收敛性的复线性空间 $C_c^{\infty}(\Omega;\mathbb{C})$ 记为 $\mathcal{D}(\Omega;\mathbb{C})$，$\mathcal{D}(\Omega;\mathbb{C})$ 的元素称为*检验函数*。$\mathcal{D}(\Omega;\mathbb{C})$ 中由所有实值检验函数组成的实线性子空间记为 $\mathcal{D}(\Omega)$。

*分布*是线性泛函 $L: \mathcal{D}(\Omega;\mathbb{C}) \to \mathbb{C}$，使得

$$\lim L(\varphi_i)=0$$

对每个 $\mathcal{D}(\Omega; \mathbb{C})$ 中在检验函数意义下收敛于零的序列 $\{\varphi_i\}$ 成立。所有分布构成的复线性空间记为 $\mathcal{D}'(\Omega; \mathbb{C})$。实线性空间 $\mathcal{D}'(\Omega)$ 类似地定义。

**注 3.1.1.** 在下文例 3.6.5 中，我们在实值检验函数空间 $\mathcal{D}(\Omega)$ 中定义局部凸拓扑 $\mathcal{S}$，使得分布空间 $\mathcal{D}'(\Omega)$ 是 $(\mathcal{D}(\Omega), \mathcal{S})$ 的对偶空间。熟悉复局部凸空间的读者会立即认识到，可以在复值检验函数空间 $\mathcal{D}(\Omega; \mathbb{C})$ 中定义类似的拓扑 [64，第 6.2 节]。

**例 3.1.2.** 设 $f \in L^1_{loc}(\Omega; \mathbb{C})$，设 $\mu$ 是 $\Omega$ 中的拉东测度，并设 $v \in L^1_{loc}(\Omega; \mathbb{R}^n)$。线性泛函

$L_f : \varphi \mapsto \int_\Omega f \varphi dx : \mathcal{D}(\Omega; \mathbb{C}) \to \mathbb{C},$ (1)

$L_\mu : \varphi \mapsto \int_\Omega \varphi d\mu : \mathcal{D}(\Omega; \mathbb{C}) \to \mathbb{C},$ (2)

$F_v : \varphi \mapsto -\int_\Omega v \cdot D\varphi dx : \mathcal{D}(\Omega) \to \mathbb{R}$ (3)

是分布的例子。分布 $F_v$ 称为 $v$ 的分布散度，因为若 $v \in C^1(\Omega; \mathbb{R}^n)$，分部积分给出

$F_v(\varphi) = \int_\Omega \varphi \div v dx = L_{\div v}(\varphi)$

对每个检验函数 $\varphi \in \mathcal{D}(\Omega)$。

设 $\alpha$ 是一个多重指标。若 $f \in C^{|\alpha|}(\Omega; \mathbb{C})$，则反复应用分部积分定理得到

$\langle L_{D^\alpha f}, \varphi \rangle = \int_\Omega \varphi(x) D^\alpha f(x) dx$
$= (-1)^{|\alpha|} \int_\Omega f(x) D^\alpha \varphi(x) dx = (-1)^{|\alpha|} \langle L_f, D^\alpha \varphi \rangle$

对每个 $\varphi \in \mathcal{D}(\Omega; \mathbb{C})$。由于对任意分布 $L$，线性泛函

$\varphi \mapsto (-1)^{|\alpha|} \langle L, D^\alpha \varphi \rangle : \mathcal{D}(\Omega; \mathbb{C}) \to \mathbb{C}$

是分布，上式提示定义分布 $D^\alpha L$ 为

$\langle D^\alpha L, \varphi \rangle := (-1)^{|\alpha|} \langle L, D^\alpha \varphi \rangle$

对每个检验函数 $\varphi \in \mathcal{D}(\Omega; \mathbb{C})$。注意，

$D^\alpha L_f = L_{D^\alpha f}$

只要 $f \in C^{|\alpha|}(\Omega; \mathbb{C})$。关于检验函数和分布的更多信息可在许多标准教材中找到，例如 [64，第 6 章] 或 [27，第 5 章]。

### 3.2. 微分方程

具有常系数的*线性微分算子*是表达式

$$ A := \sum_{|\alpha|\le k} c_\alpha D^\alpha $$

其中 $k \in \mathbb{N}$，且对每个满足 $|\alpha| \le k$ 的多重指标 $\alpha$，$c_\alpha \in \mathbb{C}$。在开集 $\Omega \subset \mathbb{R}^n$ 中，我们考虑偏微分方程 $Au = 0$ 的两类解。

- **强解**是复值函数 $u \in C^k(\Omega;\mathbb{C})$，使得对每个 $x\in\Omega$ 有 $Au(x)=0$。
- **弱解**是复值函数 $u \in L^1(\Omega;\mathbb{C})$，使得 $Au=0$，其中 $A$ 如例 3.1.2 中 (1) 所定义。

因此，如果对

$$ \sum_{|\alpha|\le k} (-1)^{|\alpha|} c_\alpha \int_\Omega u(x) D^\alpha \varphi(x)\, dx = \langle Au,\varphi\rangle = 0 $$

成立，则 $u \in L^1(\Omega;\mathbb{C})$ 是 $Au=0$ 的弱解，其中 $\varphi \in \mathcal{D}(\Omega;\mathbb{C})$ 是任意检验函数。

对于多重指标 $\alpha = (\alpha_1,\ldots,\alpha_n)$ 和 $\mathbb{R}^n$ 中的 $x = (\xi_1,\ldots,\xi_n)$，令

$$ x^\alpha := \xi_1^{\alpha_1}\cdots \xi_n^{\alpha_n} $$

其中当 $\alpha_i=0$ 时 $\xi_i^{\alpha_i}=1$。复值函数

$$ p_A : x \mapsto \sum_{|\alpha|=k} c_\alpha x^\alpha : \mathbb{R}^n \to \mathbb{C} $$

称为 $A$ 的*特征多项式*。如果对每个 $x \in \mathbb{R}^n\setminus\{0\}$ 有 $p_A(x) \ne 0$，则算子 $A$ 称为*椭圆型*。注意，$A$ 的椭圆性由*主系数*决定，即由满足 $|\alpha| = k$ 的 $c_\alpha$ 决定。

**例 3.2.1.** 下列线性微分算子是椭圆型的。

- (1) *拉普拉斯*算子

$$ \Delta := D_1^2 + \cdots + D_n^2, $$

因为对每个 $x\in\mathbb{R}^n$ 有 $p_\Delta(x)=|x|^2$。

- (2) 当 $n=2$ 且 $i:=\sqrt{-1}$ 时，*全纯*算子

$$ \bar{\partial} := D_1 + iD_2, $$

因为对每个 $x=(\xi_1,\xi_2)\in\mathbb{R}^2$ 有 $p_{\bar{\partial}}(x)=\xi_1+i\xi_2$。

显然，方程 $Au = 0$ 的每个强解也是弱解。反之一般不成立，但下面的定理（证明见 [64，定理 8.12 的推论]）断言，当 $A$ 是椭圆型算子时，强解和弱解本质上相同。

**定理 3.2.2.**

设 $\Omega \subset \mathbb{R}^n$ 是开集，设 $A$ 是具有常系数的线性微分算子，并设 $u_w \in L^1(\Omega; \mathbb{C})$ 是方程 $Au = 0$ 的弱解。若 $A$ 是椭圆型的，则存在强解 $u_s \in C^\infty(\Omega; \mathbb{C})$，使得对几乎所有 $x \in \Omega$ 有 $u_s(x) = u_w(x)$。

### 3.3. 全纯函数

本节始终假设 $\Omega$ 是复平面 $\mathbb{C}$ 的开子集。复值函数 $f \in C^1(\Omega; \mathbb{C})$ 称为全纯的，如果柯西-黎曼方程

$\bar{\partial}f(z) = 0$

对所有 $z \in \Omega$ 成立，等价地，如果复导数 $f'(z)$ 在每个 $z \in \Omega$ 处存在。

在 $\mathbb{C}$ 与 $\mathbb{R}^2$ 之间作显然的等同后，我们可以按定义 2.3.1 的意义讨论复值函数的可容许性。具体而言，$f : \Omega \to \mathbb{C}$ 是可容许的，如果存在数 $0 \le s_k < 1$ 以及互不相交、可能为空集的集合 $E_k$，使得 $f$ 在 $\Omega - \bigcup_{k=1}^\infty E_k$ 中逐点 Lipschitz，并且对每个 $k = 1, 2, \dots$，下列条件成立：

- (i) $E_k$ 是 $\mathcal{H}^{1+s_k}$-有限的，且对每个 $z \in E_k$ 有 $H_{s,k}f(z) < \infty$；
- (ii) $\mathcal{H}^{1+s_k}(E_k) > 0$ 蕴含对每个 $z \in E_k$ 有 $H_{s,k}f(z) = 0$。

符号 $Adm(\Omega; \mathbb{C})$ 的含义不言自明。

下面的定理推广了 A.S. Besicovitch [2] 的著名经典结果。

**定理 3.3.1.**

设 $f \in Adm(\Omega; \mathbb{C})$ 在几乎所有 $z \in \Omega$ 处具有复导数 $f'(z)$。则可以在不连续点处重新定义 $f$，使其变为全纯函数。

**证明。**

由于 $f'(z)$ 在几乎所有 $z \in \Omega$ 处存在，柯西-黎曼条件 $\bar{\partial}f(z) = 0$ 对几乎所有 $z \in \Omega$ 成立。若 $z = x + iy$ 且 $f = u + iv$，则

$\bar{\partial}f = \frac{\partial u}{\partial x} - \frac{\partial v}{\partial y} + i \left( \frac{\partial v}{\partial x} + \frac{\partial u}{\partial y} \right) = \div(u, -v) + i \div(v, u)$

其中向量场 $(u, -v)$ 和 $(v, u)$ 属于 $Adm(\Omega; \mathbb{R}^2)$。经过简单计算，分部积分定理给出

$\int_\Omega f \bar{\partial}\varphi = - \int_\Omega \varphi \bar{\partial}f = 0$ (*)
