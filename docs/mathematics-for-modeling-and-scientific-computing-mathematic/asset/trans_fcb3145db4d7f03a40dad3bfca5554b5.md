

这对应于使用“中点规则”对 \(\int_{t_n}^{t_n + \Delta t} f(s, y(s)) \, ds\) 的近似。然而，由于我们不知道 \(y(t_n + \Delta t/2)\) 的值，我们用显式欧拉法得到的其近似值 \(y^*\) 来替换它。

在深入分析这些方法之前，我们强调两点重要内容：

- 如上所述，微分方程解的数值近似以及针对这些问题开发的数学方法之所以合理，是因为这些解关于时间变量的显式表达式通常是未知的。尽管如此，通过在具有已知显式解的问题上测试数值方法来评估其性能始终是有用的。这种实验确认确保了给定数值分析的鲁棒性。

- 在以下各节中，我们将尝试估计误差 \(y_n - y(t_n)\)。这些估计涉及解及其可能的一些导数。这些计算假设解是“相当正则”的，甚至可能超出定理 1.1 所提供的简单 \(C^1\) 正则性。

## 1.2.2. 数值 ODE 方法分析的基本概念

为了分析这些数值方法的行为并证明它们确实定义了对 [1.1] 解的适当近似，我们现在将引入一定数量的定义，这些定义将使我们能够形式化我们所称的数值近似的“属性”。回顾一下，工作区间 \([0, T]\) 被细分为由以下内容分隔的区间

\[
\Delta t = \max \{t_n - t_{n-1}, n \in \{1, ..., N_{\Delta t} = T/\Delta t\}\}.
\]

给定初始数据 \(y_0 = y_{\text{init}}\)，一个数值方案以如下形式的关系定义点 \(y_1, ..., y_{N_{\Delta t}}\)

\[
y_{n+1} = y_n + t_{n+1} - t_n \Phi(t_n, \Delta t, y_n) = y_n + \Delta t \Phi(t_n, \Delta t, y_n) \quad [1.13]
\]

对于 \(n \in \{0, ..., N_{\Delta t} - 1\}\)。在整个讨论中，我们假设函数 \(\Phi\) 以规则的方式依赖于这些参数。采用此记法，对于显式欧拉方案 [1.11]，我们简单地有 \(\Phi(t, h, y) = f(t, y)\)。对于隐式欧拉方案 [1.12]，我们有 \(\Phi(t, h, y) = f(t + h, \phi(t, h, y))\)，其中 \(\phi(t, h, y)\) 是方程 \(z - y_n - \Delta t f(t + h, z) = 0\) 的解，目前我们假设该解存在且唯一。将讨论调整为具有可变时间步长的方案将很容易。主要概念如下：当序列 \(y_0, y_1, ..., y_N\) 的元素“类似”于解 \(y(0), y(t_1), ..., y(t_N) = y(T)\) 的评估值时，该方案被称为 *收敛* 的。更正式地，我们可以陈述如下。

### 定义 1.2.-- 我们说方案 [1.13] 是 *收敛* 的，如果，给定与初始值 \( y_{\text{init}} = y_0 \) 关联的 [1.1] 的解 \( t \mapsto y(t) \)，则有

\[
\lim_{\Delta t \to 0} \sup_{n \in \{0, ..., N_{\Delta t}\}} |y_n - y(t_n)| = 0.
\]

为了证明一个方案是收敛的，有必要定义新的概念来表征数值方案的“属性”。一致性概念评估方案与方程的一致性：如果我们在 [1.13] 中用在点 \( t_n \) 处评估的解来替换近似值 \( y_n \)，就会出现一个误差，但当 \( \Delta t \to 0 \) 时，该误差必须趋于 0，有时可以作为步长 \( \Delta t \) 的函数精确计算。稳定性概念控制每个时间步的误差累积，因为更具体地说，不同的 \( y(t_n) \) 并不完全满足 [1.13]。

### 定义 1.3.-- 我们说方案 [1.13] 是 *一致* 的，如果，给定与初始值 \( y_{\text{init}} \) 关联的 [1.11] 的解 \( t \mapsto y(t) \)，以及

\[
\epsilon_n = \frac{y(t_{n+1}) - y(t_n)}{\Delta t} - \Phi(t_n, \Delta t, y(t_n)),
\]

我们有

\[
\lim_{\Delta t \to 0} \left( \Delta t \sum_{n=0}^{N_{\Delta t}-1} |\epsilon_n| \right) = 0.
\]

我们说方案 [1.13] 是 *一致性阶数 p* 的，如果存在一个与 \( \Delta t \) 无关的 \( C > 0 \)，使得有

\[
\Delta t \sum_{n=0}^{N_{\Delta t}-1} |\epsilon_n| \le C \Delta t^p.
\]

注意.-- 如果我们引入分段常数函数

\[
\epsilon_{\Delta t} : t \in [0, T] \longmapsto \sum_{n=0}^{N_{\Delta t}-1} \epsilon_n \mathbf{1}_{n \Delta t \le t < (n+1) \Delta t}
\]

那么要研究的量可以被解释为该函数的 \( L^1 \) 范数

\[
\Delta t \sum_{n=0}^{N_{\Delta t}-1} |\epsilon_n| = \int_0^T |\epsilon_{\Delta t}(t)| \, dt.
\]

定义 1.3 中引入的量 \(\epsilon_n\) 称为 *局部一致性误差*。在实践中，该量可以以一致的方式控制，也就是说，找到一个 \( C > 0 \)，使得对于所有 \( 0 < \Delta t \le \Delta t_* \) 和每个 \( n \in \mathbb{N} \)，我们有

\[
|\epsilon_n| \le C \Delta t^p.
\]

这种估计意味着该方案是阶数 \( p \) 的：在时间区间 \([0, T]\) 上（其中 \( T = N_{\Delta t} \Delta t \)），*全局一致性误差*受以下控制

\[
\Delta t \sum_{n=0}^{N_{\Delta t}-1} |\epsilon_n| \le C N_{\Delta t} \Delta t (\Delta t)^p = C T (\Delta t)^p.
\]

重要的是，在这些估计中，常数 \( C \) 通常依赖于解 \( y \) 在 \([0, T]\) 上的导数的 \( L^\infty \) 范数；因此，它也是最终时间 \( T \) 的函数。确定此类估计还要求解超出皮卡-林德勒夫定理所要求的单纯 \( C^1 \) 类具有规则性。事实上，存在一个实用标准来确定一种方法是否一致。

### 命题 1.2.- 如果对于所有 \( t \) 和 \( y \) 都有 \(\Phi(t, 0, y) = f(t, y)\)，那么 [1.13] 是一致的。

### 证明.- 回顾一下，步长 \(\Delta t > 0\) 和达到最终时间 \( T \) 所需的间隔数量由关系 \( T = N_{\Delta t} \Delta t \) 相关联。首先，请注意

\[
\Delta t \sum_{n=0}^{N_{\Delta t}-1} |\epsilon_n| = \Delta t \sum_{n=0}^{N_{\Delta t}-1} \left| \frac{y(t_n + \Delta t) - y(t_n)}{\Delta t} - \Phi(t_n, \Delta t, y(t_n)) \right|
\]
\[
= \Delta t \sum_{n=0}^{N_{\Delta t}-1} \left| \int_0^1 (f(t_n + \tau \Delta t, y(t_n + \tau \Delta t)) - \Phi(t_n, \Delta t, y(t_n))) \, \mathrm{d}\tau \right|.
\]

对于 \( t \in [0, T] \)，解 \( t \mapsto y(t) \) 保持在紧致域 \( K \subset \mathbb{R}^D \) 内。函数

\( t \mapsto y(t) \)、\( (t, y) \mapsto f(t, y) \) 和 \( (t, h, y) \mapsto \Phi(t, h, y) \)

分别在紧致域 \([0, T]\)、\([0, T] \times K\) 和 \([0, T] \times [0, 1] \times K\) 上是连续的，因此是一致连续的。设 \( \alpha > 0 \)。那么，存在一个 \( \delta(\alpha) > 0 \)，使得对于所有 \( 0 < h < \delta(\alpha) \)、\( t \in [0, T] \) 和 \( \tau \in [0, 1] \)，我们有

\[
|f(t + h\tau, y(t + h\tau)) - \Phi(t, h, y(t))| \le |f(t + h\tau, y(t + h\tau)) - f(t, y(t))|
\]
\[
+ |\Phi(t, 0, y(t)) - \Phi(t, h, y(t))| \le \alpha.
\]

由此可得

\[
\Delta t \sum_{n=0}^{N_{\Delta t}-1} |\varepsilon_n| \le \Delta t \sum_{n=0}^{N_{\Delta t}-1} \alpha = \alpha \Delta t N_{\Delta t} \le T \alpha.
\]

对于所有 \( 0 < \Delta t < \delta(\alpha) \) 都成立，因为 \( N_{\Delta t} = T/\Delta t \)。

### 定义 1.4.— 如果考虑由 [1.13] 定义的 \( y_1, \dots, y_{N_{\Delta t}} \) 和由以下定义的元素 \( z_1, \dots, z_{N_{\Delta t}} \)，则方案 [1.13] 被称为 *稳定* 的

\[
z_{n+1} = z_n + \Delta t \Phi(t_n, \Delta t, z_n) + \eta_n
\]

给定 \( z_0 \) 和 \( \eta_1, \dots, \eta_{N_{\Delta t}} \)，存在一个与 \( \Delta t \) 无关的 \( M > 0 \)，使得

\[
|y_n - z_n| \le M \left( |y_{\text{init}} - z_0| + \sum_{j=0}^{n-1} |\eta_j| \right).
\]

一致性和稳定性属性的结合使我们能够确定一个方案是收敛的。

### 定理 1.9.— 形式为 [1.13] 且既稳定又一致的方案是收敛的。

### 证明.— 我们将使用稳定性属性，取 \( z_n = y(t_n) \)，\( \eta_n = \Delta t \epsilon_n \)，使得

\[
\max_{n \in \{0, \dots, N_{\Delta t}\}} |y_n - y(t_n)| \le M \left( |y_0 - y(0)| + \Delta t \sum_{n=0}^{N_{\Delta t}-1} |\epsilon_n| \right)
\]

对某些 \( M > 0 \) 成立。当然，我们以 ODE 规定的初始值开始方案：\( y_0 = y(0) \)。方案的一致性确保

\[
\max_{n \in \{0, \dots, N_{\Delta t}\}} |y_n - y(t_n)| \xrightarrow[\Delta t \to 0]{} 0.
\]

如果方案具有阶数 \( p \)，则

\[
\max_{n \in \{0, \dots, N_{\Delta t}\}} |y_n - y(t_n)| \le M C T \Delta t^p
\]

（这里，重要的是要回顾，该估计涉及最终时间 \( T \)，即使是通过常数 \( C \)；特别是，请注意，对于给定的精度，最终时间 \( T \) 越大，步长 \( \Delta t \) 就必须越小）。

