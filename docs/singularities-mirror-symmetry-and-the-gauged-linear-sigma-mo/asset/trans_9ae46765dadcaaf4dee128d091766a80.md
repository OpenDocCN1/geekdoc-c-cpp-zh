

## 定义 5.6. 修正 $\mathbb{P}^1$ 的一个“参考副本”并将其记为 $\mathbb{P}^1$。准映射图空间 $QG(V//G, \beta)$ 是栈，其在方案 $S$ 上的对象为预稳准映射 $(\mathcal{C}, \mathscr{P}, \vec{u})$，并附加数据

$\phi : \mathcal{C} \to \mathbb{P}^1$

该数据将 $\mathcal{C} \to S$ 的每个几何纤维限制为同构。两个对象 $(\mathcal{C}, \mathscr{P}, \vec{u}, \phi)$ 和 $(\mathcal{C}', \mathscr{P}', \vec{u}', \phi')$ 在 $QG(V//G, \beta)(S)$ 中的同构是一个交换图

![](img/7f7c40051ee673381f85912431adc094_19_0.png)

使得 $\mathcal{C}' \simeq \mathcal{C}$ 与到 $S$ 的映射交换，且方形是纤维化的。

当 $S$ 为 Spec($\mathbb{C}$) 时，附加数据 $\phi$ 将 $\mathcal{C}$ 实现为 $\mathbb{P}^1$。因此，$QG(V//G, \beta)$ 的闭点与从 $\mathbb{P}^1$ 到 $V//G$ 的准映射一一对应。此外，注意 $\phi$ 防止自同构的存在，因此我们不需要标记点来实现稳定性。根据 [**9**, Thm 7.2.2]，空间 $QG(V//G, d)$ 是有限类型的正规 Deligne-Mumford 栈。在下一个示例中，我们将 $QG(\mathbb{P}^n, d)$ 识别为光滑方案。

## 栈示例 5.7 (由方案表示的模uli栈)。

我们已经看到（示例 4.3），从 $\mathbb{P}^1$ 到 $\mathbb{P}^n$ 的次数为 $d$ 的准映射是 $\Gamma(\mathbb{P}^1, \mathscr{O}(d))^{\oplus n+1}$ 中的非零元素。然而，两个这样的截面定义同构准映射当且仅当它们相差一个复数标量（示例 5.2）。因此，我们天真地期望

$QG(\mathbb{P}^n, d) = \big( \Gamma(\mathbb{P}^1, \mathscr{O}(d)^{\oplus n+1} \setminus \{0\}) / \mathbb{C}^* \cong \mathbb{P}^N,$

其中 $N = dn + d + n$。确实，该空间带有如下的准映射范畴族。在 $\mathbb{P}^N$ 上我们有平凡曲族 $\mathbb{P}^1 \times \mathbb{P}^N$，在该族上有向量丛 $V = \mathscr{O}_{\mathbb{P}^N}(1)^{\oplus n+1} \otimes \mathscr{O}_{\mathbb{P}^1}(d)$。$\mathbb{P}^N \times \mathbb{P}^1$ 的一个元素可写作 $(\sigma, x)$，其中 $\sigma \in \Gamma(\mathbb{P}^1, \mathscr{O}(d)^{\oplus n+1})$ 是两个变量中 $n+1$ 个次数为 $d$ 的齐次多项式组成的向量，且 $\mathbf{x} = (x, y)$。范畴准映射由 $V$ 的截面给出，该截面将 $(\sigma, \mathbf{x})$ 发送到 $\sigma(\mathbf{x})$。

$\mathbb{P}^N$ 上的范畴族定义了一个映射 $F : \mathbb{P}^N \to QG(\mathbb{P}^n, d)$，根据示例 4.3 和 5.2，该映射在闭点上是双射。可以看出 $QG(\mathbb{P}^n, d)$ 是一个光滑代数空间（参见示例 6.1 和 7.1）。由于 $\mathbb{P}^N$ 也是光滑的，因此 $F$ 必须是同构（参见 [**26**, Lem 3.6.2]）。

## 6. 通过完备阻碍理论构造虚拟循类

我们想要定义 $X//G$ 的不变量，它们是在模空间 $\overline{\mathcal{M}}_{g,n}(X//G, \beta)$ 上的积分。但这些空间可能不是光滑的，甚至不是等维的，因此通常的积分定义没有意义。我们需要选择某个类作为（虚拟）基本类，以便定义积分。获得这样的类的一种方法是通过完备阻碍理论和 Behrend-Fantechi [**2**] 的内在法态锥构造。我们将总结他们的构造；有关更彻底但仍然初等的介绍，请参见 [**1**]。

设 \( X \) 是带有映射到 Artin 栈 \( Y \) 的 Deligne-Mumford 栈。我们假设 \( X \) 和 \( Y \) 是分离的且局部有限类型，并且映射 \( X \to Y \) 是 *相对 Deligne-Mumford 类型*，这是一个在我们的示例中始终满足的技术条件。在这种情况下，\( X \) 相对于 \( Y \) 的 *相对余切复形* 是准干涉层导出范畴 \( D^{\le 0}(X) \) 中的某个对象 \( \mathcal{L}_{X/Y}^\bullet \)。\( \mathcal{L}_{X/Y}^\bullet \) 的一个性质是 \( H^0(\mathcal{L}_{X/Y}^\bullet) \) 同构于 Kähler 微分层 \( \Omega_{X/Y}^1 \)。

\( X \) 上的相对完备阻碍理论是一个完备复形 \( E^\bullet \in D^{[-1,0]}(X) \) 和一个态射 \( \phi : E^\bullet \to \mathcal{L}_{X/Y}^\bullet \)，使得 \( h^0(\phi) \) 是同构且 \( h^{-1}(\phi) \) 是满射。从这些数据，Behrend-Fantechi 构造

- 一个相对内在法态锥 \( \mathfrak{C}_{X/Y} \)，它是 $X$ 上的 Artin 栈
- 一个锥栈 \( \mathfrak{C} \to X \)，它通过闭嵌入 \( \mathfrak{C}_{X/Y} \hookrightarrow \mathfrak{C} \) 包含内在法态锥

根据第二点，内在法态锥是 \( \mathfrak{C} \) 的闭子栈；直观地说，由 \( E^\bullet \) 诱导的虚拟类是内在法态锥与 \( \mathfrak{C} \) 的 0-截面的交。符号地，

\( [X]^{\text{vir}} := 0^!_\mathfrak{E}[\mathfrak{C}_{X/Y}] \in A_{\dim Y + k + E^{\bullet - \text{rk}} E^{-1}}(X) \)。

符号 \( 0^!_\mathfrak{E} \) 在 [2] 中定义。完备阻碍理论的一个附带用途是使用以下结果检测栈何时光滑（参见 [2, Prop 7.3]）。

### 示例 6.1. 设 \( X \) 和 \( Y \) 如上所述，并设 \( \phi : E^\bullet \to \mathcal{L}_{X/Y}^\bullet \) 是一个相对完备阻碍理论。如果 \( E^{-1} = 0 \)，则我们说 *阻碍消失*。如果是这种情况，并且此外 \( E^0 \) 是局部自由的，那么 \( h^0(E^\bullet) = E^0 \) 是局部自由的，但 \( h^0(\phi) \) 是同构，因此 \( h^0(\mathcal{L}_{X/Y}^\bullet) = \Omega_{X/Y}^1 \) 是局部自由的且 \( X \to Y \) 是光滑的。在这种情况下，Behrend-Fantechi 的构造返回 \( X \) 的通常基本类；即，\( [X]^{\text{vir}} = [X] \)。

在 \( \overline{\mathcal{M}}_{g,n}^s(V//G, \beta) \) 上有一个自然的相对完备阻碍理论。该栈有一个遗忘映射到属 $g$ 曲线上主 $G$-丛的模uli栈

\( \mu : \overline{\mathcal{M}}_{g,n}^s(V//G, \beta) \to \mathcal{B}\mu_M \)。

该映射通过遗忘准映射数据中的截面给出。

### 定理 6.2. [9, Thm 7.1.6] 在 \( \overline{\mathcal{M}}_{g,n}^s(V//G, \beta) \) 上，设 \( \pi : \mathcal{C} \to \overline{\mathcal{M}}_{g,n}^s(V//G, \beta) \) 为普适曲线，设 \( \mathfrak{P} \) 表示普适主丛，并设 \( q : \mathfrak{P} \times_G V \to \mathcal{C} \) 为相关向量丛，其中 \( T_\rho \) 是该映射的相对切丛。那么复形

\( \left( R^\bullet \pi_* (u^* T_\rho) \right)^\vee \).

是 \( \overline{\mathcal{M}}_{g,n}^s(V//G, \beta) \) 的一个 \( \mu \)-相对完备阻碍理论。

根据 [9]，类似的结果对准映射图空间 \( QG(V//G, \beta) \) 成立。

### 栈示例 6.3 (完备阻碍理论). 我们计算 $QG(\mathbb{P}^n, d)$ 上的相对完备阻碍理论，并表明它恢复了 $\mathbb{P}^N$ 的通常基本类。根据栈示例 5.7，相对完备阻碍理论是复形

\( \left( R^\bullet \pi_* (u^* T_\rho) \right)^\vee = \left( R^\bullet \pi_* (\mathscr{O}_{\mathbb{P}^1}(d) \otimes \mathscr{O}_{\mathbb{P}^1}(1)^{\oplus n+1}) \right)^\vee \)。
其中 $\pi : \mathbb{P}^N \times \mathbb{P}^1 \to \mathbb{P}^N$ 是投影到第一个因子。根据投影公式，这是复形的对偶
$$R^i\pi_*(\mathscr{O}_{\mathscr{P}}(d)) \otimes \mathscr{O}_{\mathbb{P}^N}(1)^{\boxtimes n+1} \to R^i\pi_*(\mathscr{O}_{\mathscr{P}}(d)) \otimes \mathscr{O}_{\mathbb{P}^N}(1)^{\boxtimes n+1}.$$

第二项消失，因此 $\mu$-相对完备阻碍理论是次数 0 中的向量丛 $\mathscr{O}_{\mathbb{P}^N}^{\oplus d+1} \otimes \mathscr{O}_{\mathbb{P}^N}(1)^{\boxtimes n+1} = \mathscr{O}_{\mathbb{P}^N}(1)^{\boxtimes n+1}$。根据示例 6.1，该理论定义的虚拟类是 $\mathbb{P}^N$ 上的通常基本类。

## 7. 准映射 I-函数

对于任何正有理数 $\epsilon$，我们有一个正规分离的 Deligne-Mumford 栈 $\overline{\mathcal{M}}_{0,n}(V // G, \beta)$，带有一个正规阻碍理论。这正是我们需要的，以便将 $V // G$ 的不变量定义为这些空间上的积分。如第 2 节末尾所讨论，当 $\epsilon$ 至少为 2 时，这些不变量等于 Gromov-Witten 不变量。[8] 的镜像定理将这些不变量与图模uli空间 $QG(V // G, \beta)$ 上的定位剩余相关联，用于 $\epsilon = 0^+$ 稳定性参数（参见定义 5.6）。$QG(V // G, \beta)$ 上的剩余由 *准映射 I-函数* 索引。与其他 Gromov-Witten 生成函数相比，I-函数的优势在于它可以用闭式公式写出。本节的目标是将准映射 I-函数定义为索引 $QG(V // G, \beta)$ 上某些定位剩余的形式幂级数。

我们已经知道从 [9, Thm 7.2.2] $QG(V // G, \beta)$ 是一个 Deligne-Mumford 栈，但实际上更多的是：它是一个代数空间。

### 栈示例 7.1 ($QG(V // G, \beta)$ 是代数空间). 根据 [14, Thm 2.2.5]，只需证明该空间中的准映射具有平凡自同构群。基本上，这是因为准映射被要求泛地映射到 $V^s$，并且根据第 2 节的假设，$G$ 在 $V^s$ 上作用具有平凡稳定子群。设 $\sigma : \mathbb{P}^1 \to \mathscr{P} \times_G V$ 是一个准映射，并假设 $\phi$ 是与 $\sigma$ 交换的 $\mathscr{P}$ 的自同构。在 $\mathscr{P}$ 平凡的局部图 $U$ 中，设 $\sigma_U : U \to V$ 和 $\phi_U : U \to G$ 是 $\sigma$ 和 $\phi$ 的坐标表示。那么 $\phi_U(u)\sigma_U(u) = \sigma_U(u)$。

对于 $U$ 中不是基点的每个 $u$，我们知道 $\sigma_U(u) \in V^s$，因此该方程暗示 $\phi_U(u) = 1$ 在 $G$ 中。因此 $\phi_U$ 在 $U$ 的稠密子集上是恒等映射，因此在整个 $U$ 上也是。

为了将 I-函数的系数定义为定位剩余，我们需要在 $QG(V // G, \beta)$ 上有一个 $C^*$-作用。该空间带有如下的 $C^*$ 作用。设 $x_0, x_1$ 是 $\mathbb{P}^1$ 上的齐次坐标，并让 $\mathbb{C}^*$ 按如下方式作用于 $\mathbb{P}^1$：
$$\lambda \cdot [x_0 : x_1] = [\lambda x_0 : x_1], \quad \lambda \in \mathbb{C}^*.$$

这诱导了 $QG(V // G, \beta)$ 上的作用，给出为
$$\lambda(\mathcal{C}, \mathscr{P}, \tilde{u}, \phi) = (\mathcal{C}, \mathscr{P}, \tilde{u}, \lambda \circ \phi).$$

$\mathbb{C}^*$ 的不动点轨迹是 $QG(V // G, \beta)$ 的闭子空间，其在方案 $S$ 上的对象是被作用固定的族。

### 栈示例 7.2 (群作用的不动点轨迹). 固定图准映射的基点是什么？如果在 Spec($\mathbb{C}$) 上的图准映射 $(\mathcal{C}, \mathscr{P}, \tilde{u}, \phi)$ 是 $\mathbb{C}^*$-不动的，那么对于每个 $\lambda \in \mathbb{C}^*$，我们有一个图 (5.1)，其中 $(\mathcal{C}', \mathscr{P}', \tilde{u}', \phi') = (\mathcal{C}, \mathscr{P}, \tilde{u}, \lambda \circ \phi)$ 且 $\phi$ 是同构。那么 (5.1) 中的映射 $\mathcal{C}' \to \mathcal{C}$ 必须是

