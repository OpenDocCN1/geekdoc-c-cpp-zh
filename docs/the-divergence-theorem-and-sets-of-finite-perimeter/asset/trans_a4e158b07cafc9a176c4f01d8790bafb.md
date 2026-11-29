
## 10.4. 对偶性

设 \(X^* = (X, \mathcal{U})^*\) 是局部凸空间 \((X, \mathcal{U})\) 的对偶空间。每个 \(x \in X\) 定义一个线性泛函

$$f_x: x^* \mapsto \langle x^*, x \rangle: X^* \to \mathbb{R}$$

显然，在第 1.2 节末尾定义的弱*拓扑 \(\mathcal{W}^*\) 是 \(X^*\) 中最小局部凸拓扑，使得泛函

$$f_x: (X^*, \mathcal{W}^*) \to \mathbb{R}$$

对每个 \(x \in X\) 都连续。由 [64, 定理 3.10 和第 3.14 节] 可知，每个连续线性泛函 \(f: (X^*, \mathcal{W}^*) \to \mathbb{R}\) 都具有 \(f = f_x\) 的形式，其中某个 \(x \in X\)。因此

$$\mathfrak{E}: x \mapsto f_x: X \to (X^*, \mathcal{W}^*)^*$$

是一个满射线性映射，称为*求值映射*。哈恩-巴拿赫定理表明 \(\mathfrak{E}\) 也是单射 [64, 定理 3.4 (b)]。

若 \(\mathcal{V}\) 是 \(X^*\) 中比 \(\mathcal{W}^*\) 更大的局部凸拓扑，则 \((X^*, \mathcal{W}^*)^* \subset (X^*, \mathcal{V})^*\)。在这种情况下，求值映射

$$\mathfrak{E}: X \to (X^*, \mathcal{V})^*$$

仍然有定义且是单射，但可能不是满射。下面不加证明地陈述的麦基-阿伦斯定理 [27, 定理 8.3.2] 描述了 \(X^*\) 中所有满足 \((X^*, \mathcal{V})^* = (X^*, \mathcal{W}^*)^*\) 的拓扑 \(\mathcal{V}\)，等价地，描述了所有使得求值映射 \(\mathfrak{E}: X \to (X^*, \mathcal{V})^*\) 是单射的拓扑 \(\mathcal{V}\)。

在 \(X\) 中，使 \((X, \mathcal{U})^*\) 中所有线性泛函仍然连续的*最小*局部凸拓扑称为 \(X\) 中的*弱拓扑*，记为 \(\mathcal{W}\)。换句话说，\(\mathcal{W}\) 是 \(X\) 中最小局部凸拓扑，使得 \((X, \mathcal{W})^* = (X, \mathcal{U})^*\)。若集合 \(E \subset X\) 在 \((X, \mathcal{W})\) 中是紧的，则称 \(E\) 是*弱紧*的。为强调起见，\((X, \mathcal{U})\) 的紧子集有时称为*原紧*集。

**定理 10.4.1（麦基-阿伦斯）。** 设 \((X, \mathcal{U})\) 是局部凸空间，设 \(\mathcal{W}\) 是 \(X\) 中的弱拓扑，并设 \(\mathcal{V}\) 是对偶空间 \(X^* = (X, \mathcal{U})^*\) 中的局部凸拓扑。求值映射

$$\mathfrak{E}: X \to (X^*, \mathcal{V})^*$$

是双射当且仅当存在一个由 \(X\) 的弱紧子集组成的族 \(\mathcal{C}\)，使得 \(\mathcal{V}\) 由半范数

$$\|x^*\|_C := \sup\{|\langle x^*, x\rangle| : x \in C\}$$

定义，其中 \(x^* \in X^*\) 且 \(C \in \mathcal{C}\)。

对于局部凸空间 \((X, \mathcal{U})\)，\((X, \mathcal{U})^*\) 中的强拓扑 \(\mathfrak{S}^*\) 在第 1.2 节末尾定义。它可描述为在 \((X, \mathcal{U})\) 的每个有界子集上一致收敛的拓扑。

**推论 10.4.2。** 设 \(\mathcal{C} = \{C_k\}\) 是局部凸空间 \((X, \mathcal{U})\) 中的局部化序列，并设 \(\mathcal{U}_{\mathcal{C}}\) 是 \(\mathcal{U}\) 由 \(\mathcal{C}\) 的局部化。若 \(X^* = (X, \mathcal{U}_{\mathcal{C}})^*\)，则求值映射 \(\mathfrak{E} : X \to (X^*, \mathfrak{S}^*)^*\) 是双射。

**证明。** 根据定理 10.3.3 (2)，\((X, \mathcal{U}_{\mathcal{C}})\) 的每个有界子集都包含于某个 \(C_k\) 中。因此 \(X^*\) 中的强拓扑 \(\mathfrak{S}^*\) 由半范数

$$\|x^*\|_{C_k} = \sup\{|\langle x^*, x\rangle| : x \in C_k\}$$

定义，其中 \(x^* \in X^*\) 且 \(k = 1,2,\ldots\)。由于每个 \(C_k\) 是原紧的，因此它是弱紧的。该推论由麦基-阿伦斯定理得出。事实上，强拓扑 \(\mathfrak{S}^*\) 是 \(X^*\) 中的*阿伦斯拓扑*；参见 [27, 第 8.3.3 节]。 \(\square\)

用布尔巴基的术语，推论 10.4.2 表明空间 \((X, \mathcal{U}_{\mathcal{C}})\) 是*半自反*的 [9, 第 87 页]。

## 10.5. 空间 \(BV_c(\Omega)\)

我们假设 \(\Omega \subset \mathbb{R}^n\) 是一个固定的开集，并令

$$BV_c(\Omega) := \{f \in BV(\mathbb{R}^n) : \operatorname{spt} f \subset \Omega\}.$$

**注记 10.5.1。** 由于 \(BV(\mathbb{R}^n)\) 的元素是等价类，只有结合约定 1.3.2，\(BV_c(\Omega)\) 的定义才有意义；根据该约定，我们假设对每个 \(f \in BV(\Omega)\)，

$$\operatorname{spt} f = \operatorname{ess\,spt} f.$$

我们将 \(BV_c(\Omega)\) 中的原拓扑 \(\mathfrak{U}\) 定义为 \(L^1\) 范数 \(\|\cdot\|_{L^1(\Omega)}\) 给出的度量拓扑。选取开集 \(\Omega_k \Subset \Omega_{k+1}\)，使得 \(\Omega = \bigcup_{k=1}^\infty \Omega_k\)。利用定理 5.5.12，注意到

$$BV_k := \{g \in BV_c(\Omega) : \operatorname{spt} g \subset \operatorname{cl}\Omega_k \text{ 且 } \|Dg\|(\Omega) \le k\}$$

是赋范空间 \((BV_c(\Omega), \|\cdot\|_{L^1(\Omega)})\) 的紧子集。因此 \(\{BV_k\}\) 是一个局部化序列。在本书余下部分，我们用 \(\mathcal{T}\) 表示局部化拓扑 \(\mathfrak{U}_{(BV_k)}\)。若 \(X \subset BV_c(\Omega)\) 且不会发生混淆，我们写 \((X,\mathcal{T})\) 而不是繁琐的 \((X,\mathcal{T}\llcorner X)\)。

令 \(\mathcal{D}_k = BV_k \cap \mathcal{D}(\Omega)\)，我们在 \(\mathcal{D}(\Omega)\) 中有两个拓扑：

$$\mathcal{T} := \mathcal{T}\llcorner \mathcal{D}(\Omega) \quad \text{且} \quad \tilde{\mathcal{T}} := [\mathfrak{U}\llcorner \mathcal{D}(\Omega)]_{\{\mathcal{D}_k\}}.$$

包含关系 \(\mathcal{T}\llcorner \mathcal{D}(\Omega) \subset \tilde{\mathcal{T}}\) 可能是真包含，且拓扑 \(\tilde{\mathcal{T}}\) 可能不是局部凸的。根据命题 10.2.2 (2)，等式 \(\mathcal{T}\llcorner \mathcal{D}(\Omega) = \tilde{\mathcal{T}}\) 成立的必要条件是 \(\mathcal{T}\llcorner \mathcal{D}(\Omega)\) 是序列拓扑。容易看出该条件也是充分的。它是否成立尚不清楚。

**命题 10.5.2。** 线性泛函 \(F : \mathcal{D}(\Omega) \to \mathbb{R}\) 是电荷当且仅当它关于 \(\mathcal{T}\) 连续。

**证明。** 假设 \(F\) 是电荷。固定 \(k \in \mathbb{N}\) 并选取 \(\varepsilon > 0\)。根据定义 10.1.2，存在 \(\theta > 0\)，使得对每个 \(\varphi \in \mathcal{D}_{2k}\)，有 \(F(\varphi) \le \varepsilon\|\varphi\|_{L^1(\Omega_k)} + 2\varepsilon k\)。若 \(\varphi, \psi \in \mathcal{D}_k\) 且 \(\|\varphi - \psi\|_{L^1(\Omega_k)} < \varepsilon\)，则 \(\varphi - \psi \in \mathcal{D}_{2k}\)，且

$$F(\varphi) - F(\psi) = F(\varphi - \psi) \le (\theta + 2k)\varepsilon.$$

因此 \(F \llcorner \mathcal{D}_k\) 关于 \(\mathfrak{U}\) 一致连续。根据引理 5.5.6，空间 \((BV_k, \mathfrak{U})\) 是 \((\mathcal{D}_k, \mathfrak{U})\) 的完备化。我们推出 \(F\) 有唯一的 \(\mathfrak{U}\) 连续延拓到 \(BV_k\)。由于这对每个 \(k \in \mathbb{N}\) 都成立，泛函 \(F\) 有到 \(BV_c(\Omega)\) 的延拓，且根据命题 10.2.1 (ii)，该延拓关于 \(\mathcal{T}\) 连续。特别地，\(F\) 关于 \(\mathcal{T}\) 连续。

反之，假设 \(F\) 关于 \(\mathcal{T}\) 连续，从而根据命题 10.2.1 (3)，它也关于 \(\tilde{\mathcal{T}}\) 连续。选取 \(\varepsilon > 0\) 和开集 \(U \Subset \Omega\)。取 \(k \in \mathbb{N}\) 使得 \(U \subset \Omega_k\)。由于 \(F\) 在 \(\mathcal{D}_k\) 上关于 \(\mathfrak{U}\) 连续，存在 \(\eta > 0\)，使得对每个满足 \(\|D\psi\|_{L^1(U;\mathbb{R}^n)} \le 1\) 和 \(\|\psi\|_{L^1(U)} \le \eta\) 的 \(\psi \in \mathcal{D}(U)\)，有 \(F(\psi) \le \varepsilon\)。现在令 \(\theta := \varepsilon/\eta\)，并选取 \(\varphi \in \mathcal{D}(U)\) 使得 \(\|D\varphi\|_{L^1(U;\mathbb{R}^n)} = 1\)。令 \(c := \|\varphi\|_{L^1(U)}\)，我们区分两种情形。

- (i) 若 \(c \le \eta\)，则 \(F(\varphi) \le \varepsilon = \varepsilon\|D\varphi\|_{L^1(U;\mathbb{R}^n)}\)。
- (ii) 若 \(c > \eta\)，令 \(\psi := (\eta/c)\varphi\)。由于 \(\|\psi\|_{L^1(U)} = \eta\) 且
  $$\|D\psi\|_{L^1(U;\mathbb{R}^n)} = (\eta/c)\|D\varphi\|_{L^1(U;\mathbb{R}^n)} = \eta/c < 1,$$
  我们得到 \(F(\psi) \le \varepsilon = \eta\theta\)，从而
  $$F(\varphi) = (c/\eta)F(\psi) \le c\theta = \theta\|\varphi\|_{L^1(U)}.$$

