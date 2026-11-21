

通过沿特征曲线积分。这些曲线由微分方程定义

```
\frac{d}{ds}X(s; t, x) = f'(\rho(s, X(s; t, x))), \quad X(t; t, x) = x. \quad [3.44]
```

因此，\(X(s; t, x)\) 是时刻 \(t\) 处于位置 \(x\) 的粒子在时刻 \(s\) 的位置，且受速度场 \((t, x) \mapsto f'(\rho(t, x))\) 的作用。链式法则再次导出

```
\frac{d}{ds} \left[ \rho(s, X(s; t, x)) \right] = \nabla_{t,x} \rho(s, X(s; t, x)) \cdot \frac{d}{dt} \begin{pmatrix} s \\ X(s; t, x) \end{pmatrix}
= (\partial_t \rho)(s, X(s; t, x)) + \partial_x X(s; t, x) (\partial_x \rho)(s, X(s; t, x))
= (\partial_t \rho + f'(\rho) \partial_x \rho)(s, X(s; t, x)) = 0.
```

由此我们得到

```
\rho(t, x) = \rho_{init}(X(0; t, x)), \quad [3.45]
```

其中 \(\rho_{init}\) 是问题 [3.43] 在 \(t=0\) 时的初始数据。然而，与线性情况相反，表达式 [3.45] 现在具有 *隐式* 性质，因为特征曲线本身通过公式 [3.44] 依赖于解 \(\rho\)。我们仍可利用解沿特征曲线守恒的事实 \(\rho(t, X(t; 0, x)) = \rho_{init}(x)\)，将 [3.44] 改写为如下形式

```
\frac{d}{dt} X(t; 0, x) = f'(\rho(t, X(t; 0, x))) = f'(\rho_{init}(x)), \quad X(0; 0, x) = x.
```

由此可得

```
X(t; 0, x) = x + t f'(\rho_{init}(x)).
```

对于固定的 \(t > 0\)，我们用 \(\phi_t\) 表示函数 \(x \mapsto \phi_t(x) = x + t f'(\rho_{init}(x))\)。要将 \(\rho(t, x)\) 表示为初始数据 \(\rho_{init}\) 的函数，我们必须确定函数 \(\phi_t\) 的逆函数，该逆函数给出 \(X(0; t, x)\)，即时刻 \(t\) 离开位置 \(x\) 的粒子在时刻 0 的位置。我们注意到 \(\phi'_t(x) = 1 + t f''(\rho_{init}(x)) \rho'_{init}(x)\) 不一定具有恒定符号。因此，当 \(f\) 为凸函数且 \(\rho_{init}\) 单调递增时，\(\phi_t\) 在 \(\mathbb{R}\) 上具有逆函数（因为在这种情况下，\(\phi'_t(x) > 0\)，所以 \(x \mapsto \phi_t(x)\) 严格单调递增），但一般来说，可能存在 \(t > 0\) 的时刻，使得 \(\phi_t\) 不可逆。此时公式 [3.44] 和 [3.45] 将不再有意义。

现在让我们考虑另一种揭示正则性丢失现象的方法。令 \(v(t, x) = \partial_x \rho(t, x)\)。对 [3.43] 求导，我们得到

\(\partial_t v + f'(\rho)\partial_x v = -f''(\rho)v^2.\)

我们限于 Burgers 方程的情况，其中 \(f(\rho) = \rho^2/2\)。因此，\(f''(\rho) = 1\)，并且沿特征曲线，\(v\) 满足里卡蒂方程：\(V(t) = v(t, X(t; 0, x))\) 满足

\(\frac{d}{dt} V = -V^2.\)

该方程的解形式为 \(V(t) = \frac{1}{t+1/V(0)}\)。换句话说，我们有

\(v(t, x) = \left( t + \frac{1}{\partial_x \rho_{\text{Init}}(X(0; t, x))} \right)^{-1}.\) [3.46]

![](img/37e215dcb7e89ca3a6f4fef860ad1174_370_0.png)

**图 3.41.** Burgers 方程解的正则性丢失。关于本图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

然而，里卡蒂方程的解不是全局定义的（因为函数 \(x^2\) 不是一致 Lipschitz 的）：如果 \(V(0) < 0\)，则存在 \(0 < T < \infty\)，使得当 \(t \to T\) 时 \(V(t) = \frac{1}{t+1/V(0)} \to \infty\)。因此，当 \(\rho_{\text{Init}}\) 递减时，公式 [3.46] 对所有时间都无意义。图 3.41 说明了这一现象。它展示了 Burgers 方程在正时刻的解，初始数据正则但非单调（具体为高斯剖面）。我们注意到解在位置 \(x \simeq 1.43\) 处表现出不连续性。特别是，我们注意到解 \(\rho(t,x)\) 保持有界；相比之下，其空间导数 \(\partial_x \rho(t,x)\) 在该位置和时刻趋向于无穷大。因此我们理解了特征线分析的缺陷：由于 [3.44] 右边的项不是 Lipschitz 的，柯西-利普希茨定理的假设不成立，特征曲线无法对所有 \((t,x)\) 定义。

即使考虑正则初始数据，期望 [3.43] 的解对所有时间都保持正则也是完全不现实的。因此我们必须在弱解框架内工作。

### 定义 3.4。

我们说，函数 \(\rho \in L^1_{loc}(]0, \infty[ \times \mathbb{R})\) 是与初始数据 \(\rho_{init}\) 关联的 [3.43] 的 *弱解*，当且仅当 \(f(\rho) \in L^1_{loc}(]0, \infty[ \times \mathbb{R})\) 且对于所有测试函数 \(\varphi \in C^1_c(]0, \infty[ \times \mathbb{R})\)，都有

```
-\int_0^\infty \int_{\mathbb{R}} (\rho \partial_t \phi + f(\rho) \partial_x \phi)(t,x) \, dx \, dt - \int_{\mathbb{R}} \rho_{init}(x) \varphi(0,x) \, dx = 0. \quad [3.47]
```

我们注意到 [3.47] 中出现的积分本身有意义，即使 \(\rho\) 可能是不连续的。该公式来自将 [3.43] 乘以 \(\varphi\) 并进行分部积分。因此，这一概念使我们能够考虑 [3.43] 的不连续解。实际上，我们可以刻画 [3.43] 解的不连续性。确实，让我们假设 \((t,x) \mapsto \rho(t,x)\) 是 [3.43] 的一个弱解，在曲线 \(\Gamma = \{(x,t) \in \mathbb{R} \times [0, \infty[, x = s(t)\}\) 的两侧均为 \(C^1\) 类。函数 \(t \mapsto s(t)\) 刻画了奇异性的传播。我们记 \(\Omega^- = \{(x,t) \in \mathbb{R} \times ]0, \infty[, x < s(t)\}\) 和 \(\Omega^+ = \{(x,t) \in \mathbb{R} \times [0, \infty[, x > s(t)\}\)。我们用 \(\nu^\pm = (\nu_x^\pm, \nu_t^\pm)\) 表示 \(\Gamma\) 的法向量，指向 \(\Omega^\pm\) 的外侧。更具体地，我们有

```
\nu^- = \frac{1}{\sqrt{1 + |s'(t)|^2}} \begin{pmatrix} -1 \\ \dot{s}(t) \end{pmatrix}, \quad \nu^+ = -\nu^- .
```

设 \(\varphi\) 为一个支集严格包含于 \(]0, \infty[ \times \mathbb{R}\) 内的测试函数。由于 \(\rho\) 满足 [3.47]，我们有

```
0 = - \iint (\rho \partial_t \phi + f(\rho) \partial_x \phi) \, dx \, dt = - \iint_{\Omega^-} ... \, dx \, dt - \iint_{\Omega^+} ... \, dx \, dt
= \iint_{\Omega^-} (\partial_t \rho + \partial_x f(\rho)) \phi \, dx \, dt + \iint_{\Omega^+} (\partial_t \rho + \partial_x f(\rho)) \phi \, dx \, dt
- \int_{\Gamma^-} (\rho \nu_t^- + f(\rho) \nu_x^-) \phi \, d\gamma - \int_{\Gamma^+} (\rho \nu_t^+ + f(\rho) \nu_x^+) \phi \, d\gamma .
```

这里我们用 \(\Gamma^\pm\) 表示 \(\Omega^\pm\) 的边界。由于 \(\rho\) 是 [3.43] 在区域 \(\Omega^\pm\) 内的正则解，我们有

```
\int\int_{\Omega^\pm} (\partial_t \rho + \partial_x f(\rho)) \phi \, dx \, dt = 0.
```

考虑到 \(\Gamma^\pm = \Gamma\) 且 \(\nu^- = -\nu^+\) 的事实，我们得到

```
0 = - \iint (\rho \partial_t \phi + f(\rho) \partial_x \phi) \, dx \, dt
= \int_\Gamma [(\rho^+ - \rho^-) \nu_t^- + (f(\rho^+) - f(\rho^-)) \nu_x^-] \phi \, d\gamma
```

其中 \(\rho^\pm\) 表示 \(\rho\) 从 \(\Omega^\pm\) 侧趋向 \(\Gamma\) 的极限。由此我们推导出 \(\rho\) 和 \(f(\rho)\) 跳跃之间的以下关系——称为 Rankine-Hugoniot 关系：

```
(\rho^+ - \rho^-) \dot{s} - (f(\rho^+) - f(\rho^-)) = [\rho] \dot{s} - [f(\rho)] = 0.
```

![](img/37e215dcb7e89ca3a6f4fef860ad1174_372_0.png)

**图 3.42.** 不连续曲线和 Rankine-Hugoniot 关系

正则性丢失现象的识别可以追溯到19世纪中叶，当时 Challis 展示了一个悖论：等熵气体动力学方程（我们稍后将遇到）的解在某些时刻可以在同一点取不同值 [CHA 48]。随后 Stokes 建立了跳跃关系 [STO 48]，之后 Riemann [RIE 58/59]、Rankine [RAN 70] 和 Hugoniot [HUG 87, HUG 89] 将分析推进得更深。然而，考虑不连续解带来了新的困难：我们意识到此类非线性问题的弱解不是唯一的。例如，对于 Burgers 方程 \(f(\rho) = \rho^2/2\)，取恒为零的初始数据 \(\rho_{\text{init}}(x) = 0\)，我们可以证明 \(\rho_1(t, x) = 0\) 和 \(\rho_2(t, x) = \mathbb{1}_{-1/2 \le x < 0} - \mathbb{1}_{0 < x \le t/2}\) 均按定义 3.4 是解（它们都满足 Rankine-Hugoniot 关系，对于 \(\rho_2\) 分别取 \(s(t) = -t/2\)、\(s(t) = 0\) 和 \(s(t) = +t/2\) 以刻画该函数的三条不连续曲线，参见图 3.43）。因此，困难在于找到一个标准，使我们能够从所有弱解中选择一个（且仅一个）特定解。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_373_0.png)

**图 3.43.** 恒为零初始数据下 Burgers 方程的非熵解。

### 定义 3.5。

若对所有凸函数 \(\eta\)，用 \(q\) 表示 \(\eta' f'\) 的一个原函数，则 [3.43] 的一个弱解 \(\rho\) 被称为 *熵解*，当且仅当有

\(-\int_0^\infty \int_{\mathbb{R}} (\eta(\rho)\partial_t \phi + q(\rho)\partial_x \phi)(t,x) \, \mathrm{d}x \, \mathrm{d}t - \int_{\mathbb{R}} \eta(\rho_{\text{init}}(x))\phi(0,x) \, \mathrm{d}x \le 0 \quad [3.48]\)

对所有正测试函数 \(\phi \ge 0\) 成立。（我们有时将其写成缩写形式 “\(\partial_t \eta(\rho) + \partial_x q(\rho) \le 0\)”，并称函数 \((\eta, q)\) 构成一对熵-熵通量。）

