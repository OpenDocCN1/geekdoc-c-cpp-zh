

如果问题被认为是在区间 \(x \in [0, 1]\) 上提出的，给定狄利克雷条件 \(u(0) = 0 = u(1)\)，这意味着向量 \(U^{n+1} = (u_1^{n+1}, ..., u_J^{n+1})\)，其中 \((j+1)\Delta x = 1\)，是通过求解线性系统得到的

\((I - \kappa \Delta t A) U^{n+1} = U^n + \Delta t F^{n+1},\)

其中矩阵 \(A\) 在 [3.5] 中定义。如果问题被认为具有周期条件，则线性系统写为

\((I - \kappa \Delta t A_\#) U^{n+1} = U^n.\)

与 \(A_\#\) 在 [3.3] 中定义。

此处的一致性误差定义为

\(\varepsilon_j^{n+1} = \frac{u((n+1)\Delta t, j\Delta x) - u(n\Delta t, j\Delta x)}{\Delta t}\)
\(- \kappa \frac{u((n+1)\Delta t, (j+1)\Delta x) - 2u((n+1)\Delta t, j\Delta x) + u((n+1)\Delta t, (j-1)\Delta x)}{\Delta x^2}\)
\(- \Delta t f((n+1)\Delta t, j\Delta x).\)

该方案关于时间为一阶精度，关于空间变量为二阶精度，因为 \(\varepsilon_j^n\) 满足

\(|\varepsilon_j^n| \le C(\Delta t + \Delta x^2)\)

（其中 \(C > 0\) 取决于 \(\|u\|_{C^4([0,T] \times [0, 2\pi])}\)）。让我们先来研究冯·诺依曼稳定性。

### 提议 3.4.- 方案 [3.6] 无条件 \(L^2\)-稳定。

### 证明.- 这次我们有

\(\widehat{u^n}(k) + \Delta t \widehat{F^{n+1}}(k)\)
\(= \sum_{j=0}^J e^{-i(j+1/2)k\Delta x} \frac{2 \sin(k\Delta x/2)}{k} \left(u_j^{n+1} - \kappa \frac{\Delta t}{\Delta x^2} (u_{j+1}^{n+1} - 2u_j^{n+1} + u_{j-1}^{n+1})\right)\)
\(= \sum_{j=0}^J e^{-i(j+1/2)k\Delta x} \frac{2 \sin(k\Delta x/2)}{k} u_j^{n+1} \left( 1 - \kappa \frac{\Delta t}{\Delta x^2} (e^{-ik\Delta x} - 2 + e^{ik\Delta x}) \right)\)
\(= \sum_{j=0}^J e^{-i(j+1/2)k\Delta x} \frac{2 \sin(k\Delta x/2)}{k} u_j^{n+1} \left( 1 + 4\kappa \frac{\Delta t}{\Delta x^2} \sin^2(k\Delta x/2) \right).\)

放大因子现在表示为

\(0 \le M(k) = \frac{1}{1 + 4\kappa \frac{\Delta t}{\Delta x^2} \sin^2(k\Delta x/2)} \le 1\)

并且我们有

\(\widehat{u^{n+1}}(k) = M(k)(\widehat{u^n}(k) + \Delta t \widehat{F^{n+1}}(k)).\)

我们立即从这个稳定性估计中得出结论。

至于显式方案，我们可以结合稳定性和一致性特性，并利用它们来求解方案的收敛性。

### 推论 3.1.– 方案 [3.6] 是收敛的，其含义是，对于固定的 $0 < T = N \Delta t < \infty$，我们有

\(\lim_{\Delta t \to 0, \Delta x \to 0} \left\{ \sup_{n \in \{0, \dots, N\}} \left( \Delta x \sum_{j=0}^J |u_j^n - u(n \Delta t, j \Delta x)|^2 \right) \right\}^{1/2} = 0.\)

为了建立关于 $L^\infty$ 范数的相同结果，我们将利用 \(\mathbb{I} - \kappa \Delta t A\) 是一个 \(M\)-矩阵这一事实（参见定义 2.3 和定理 2.7）。我们将利用这一点来推断方案 [3.6] 保持最大原理，是 \(L^\infty\)-稳定的，并且最终是收敛的。

### 提议 3.5.– 对于所有 $\Delta t, \Delta x > 0$，方案 [3.6] 具有以下性质：

- i) 如果 \( u_{init} \ge 0 \) 且 \( f \ge 0 \)，则对所有 \( n, j \)，\( u_j^n \ge 0 \)；
- ii) 如果 \( f = 0 \) 且 \( 0 \le u_{init} \le M \)，则对所有 \( n, j \)，\( 0 \le u_j^n \le M \)；
- iii) 该方案无条件 \( L^\infty-\)稳定：\( \sup_j |u_j^n| \le \sup_j |u_j^0| + n \Delta t \|f\|_\infty \)。

### 证明.- 点 i) 是 \(\mathbb{I} - \kappa \Delta t A\) 是一个 \(M\)-矩阵这一事实的直接结果。然后我们将方案写成如下形式

\(\left( 1 + 2\kappa \frac{\Delta t}{\Delta x^2} \right) u_j^{n+1} - \kappa \frac{\Delta t}{\Delta x^2} u_{j+1}^{n+1} - \kappa \frac{\Delta t}{\Delta x^2} u_{j-1}^{n+1} = u_j^n + \Delta t f((n+1)\Delta t, j\Delta x)\)

这导致

\(\left( 1 + 2\kappa \frac{\Delta t}{\Delta x^2} \right) \sup_j |u_j^{n+1}| \le \sup_k |u_k^n| + \Delta t \|f\|_\infty + 2\kappa \frac{\Delta t}{\Delta x^2} \sup_k |u_k^{n+1}|,\)

由此我们推导出 iii)，从而推导出 ii)。

### 推论 3.2.- 方案 [3.6] 是收敛的，其含义是，对于固定的 \(0 < T = N \Delta t < \infty\)，我们有

\(\lim_{\Delta t \to 0, \Delta x \to 0} \left( \sup_{n \in \{0, \dots, N\}, j} |u_j^n - u(n\Delta t, j\Delta x)| \right) = 0.\)

我们可以尝试提高时间上的一致性阶数，以获得两个变量均为二阶的方案。一个想法是使用中心时间方案，用 \(\frac{u_j^{n+1} - u_j^{n-1}}{2\Delta t}\) 近似 \(\partial_t u\)，但除了定义第一次迭代的问题外，由此得到的方案是不稳定的（参见图 3.5）。另一种方法是复制用于常微分方程的方法，该方法导致克兰克-尼科尔森方案。更一般地，对于 \(0 \le \theta \le 1\)，我们构造以下方案

\(u_j^0 = u_{\text{init}}(j\Delta x),\)
\(u_j^{n+1} = u_j^n + \kappa \frac{\Delta t}{\Delta x^2} \left( \theta(u_{j+1}^{n+1} - 2u_j^{n+1} + u_{j-1}^{n+1}) + (1-\theta)(u_{j+1}^n - 2u_j^n + u_{j-1}^n) \right).\) [3.7]

数值解通过求解线性系统来更新

\((\mathbb{I} - \theta \kappa \Delta t A)U^{n+1} = (\mathbb{I} + (1-\theta)\kappa \Delta t A)U^n.\)

### 引理 3.3.- 方案 [3.7] 的一致性误差对于 \(0 \le \theta \le 1\) 且 \(\theta \neq 1/2\)，在时间上为一阶，在空间上为二阶；对于 \(\theta = 1/2\)，在两个变量上均为二阶：

\(\varepsilon_j^n = \frac{u((n+1)\Delta t, j\Delta x) - u(n\Delta t, j\Delta x)}{\Delta t} - \kappa \theta \frac{u((n+1)\Delta t, (j+1)\Delta x) - 2u((n+1)\Delta t, j\Delta x) + u((n+1)\Delta t, (j-1)\Delta x)}{\Delta x^2} - \kappa (1-\theta) \frac{u(n\Delta t, (j+1)\Delta x) - 2u(n\Delta t, j\Delta x) + u(n\Delta t, (j-1)\Delta x)}{\Delta x^2}\)

满足

\(|\varepsilon_j^n| \le C(\Delta t + \Delta x^2) \quad \text{if } 0 \le \theta \le 1 \text{ and } \theta \neq 1/2, \quad |\varepsilon_j^n| \le C(\Delta t^2 + \Delta x^2) \quad \text{if } \theta = 1/2.\)

在此陈述中，常数 $C$ 取决于 \(\partial_{t,x}^k u\) 的 \(L^\infty\) 范数，直到足够大的索引 \(k \ge 4\)。对这一方案族的兴趣，特别是对于 \(\theta = 1/2\) 的情况，由以下稳定性分析所加强。

### 提议 3.6.- 方案 [3.7] 对于所有 $1/2 \le \theta \le 1$ 无条件 $L^2$-稳定；对于 $0 \le \theta < 1/2$，在条件 $\kappa \frac{\Delta t}{\Delta x^2} \le \frac{1}{2(1-2\theta)}$ 下它是稳定的。

### 证明 - 对于这个方案，我们得到关系

\(\sum_{j=0}^J e^{-i(j+1/2)k\Delta x} \frac{2\sin(k\Delta x/2)}{k} u_j^{n+1} \left( 1 + 4\theta\kappa \frac{\Delta t}{\Delta x^2} \sin^2(k\Delta x/2) \right) = \sum_{j=0}^J e^{-i(j+1/2)k\Delta x} \frac{2\sin(k\Delta x/2)}{k} u_j^n \left( 1 - 4(1-\theta)\kappa \frac{\Delta t}{\Delta x^2} \sin^2(k\Delta x/2) \right) + \Delta t \widehat{F^{n+1}}(k).\)

放大因子则变为

\(M(k) = \frac{1 - 4(1-\theta)\kappa \frac{\Delta t}{\Delta x^2} \sin^2(k\Delta x/2)}{1 + 4\theta\kappa \frac{\Delta t}{\Delta x^2} \sin^2(k\Delta x/2)}\)

并且我们有

\(|\widehat{u^{n+1}}(k)| \le |M(k)\widehat{u^n}(k)| + \Delta t |\widehat{F^{n+1}}(k)|,\)

因为 $1 + 4\theta\kappa \frac{\Delta t}{\Delta x^2} \sin^2(k\Delta x/2) \ge 1$。我们总是有 $M(k) \le 1$，但估计 $M(k) \ge -1$ 给出

\(4\kappa \frac{\Delta t}{\Delta x^2} \sin^2(k\Delta x/2) (1-2\theta) \le 2.\)

当 $\theta \ge 1/2$ 时，此关系始终满足；否则，我们需要设置 $4\kappa \frac{\Delta t}{\Delta x^2} \le \frac{1}{2-2\theta}$。

通过重复上面讨论的论证，我们可以推导出方案关于 $L^2$ 范数的收敛性。

### 推论 3.3.- 设 $0 \le \theta \le 1$；如果 $0 \le \theta < 1/2$，我们还假设 $\kappa \frac{\Delta t}{\Delta x^2} \le \frac{1}{2(1-2\theta)}$。那么，方案 [3.7] 是收敛的，其含义是，对于固定的 $0 < T = N \Delta t < \infty$，我们有

$$
\lim_{\Delta t \to 0, \Delta x \to 0} \left( \sup_{n \in \{0, \dots, N\}} \left( \Delta x \sum_{j=0}^J |u_j^n - u(n \Delta t, j \Delta x)|^2 \right) \right) = 0.
$$

在 \(\theta = 1/2\) 的情况下，误差为二阶：它由 \(\Delta t^2 + \Delta x^2\) 控制。然而，此结果仅适用于 \(L^2\) 范数：该方案关于 \(L^\infty\) 范数工作，代价是新的约束，同样要求时间步长为 \(\Delta x^2\) 阶，如以下稳定性分析所示。

### 提议 3.7.- 假设 $\kappa \frac{\Delta t}{\Delta x^2} \le \frac{1}{2(1-\theta)}$。那么，方案 [3.7] 具有以下性质：

- i) 如果 $u_{\text{init}} \ge 0$ 且 $f \ge 0$，则对所有 $n, j$，$u_j^n \ge 0$；
- ii) 如果 $f = 0$ 且 $0 \le u_{\text{init}} \le M$，则对所有 $n, j$，$0 \le u_j^n \le M$；
- iii) 该方案是 $L^\infty$-稳定的：$\sup_j |u_j^n| \le \sup_j |u_j^0| + n \Delta t \|f\|_\infty$。

在这种情况下，它是收敛的，其含义是，对于固定的 $0 < T = N \Delta t < \infty$，我们有

$$
\lim_{\Delta t \to 0, \Delta x \to 0} \left( \sup_{n \in \{0, \dots, N\}, j} |u_j^n - u(n \Delta t, j \Delta x)| \right) = 0.
$$

### 证明.- 在矩阵形式中，方案写为

$$
(I - \theta \kappa \Delta t A) U^{n+1} = (I + (1 - \theta) \kappa \Delta t A) U^n + \Delta t F^{n+1/2}. \quad [3.8]
$$

我们已经看到 $(I - \theta \kappa \Delta t A)$ 是一个 $M$-矩阵；因此，$U^{n+1}$ 的分量为正，前提是 (3.8) 右侧的分量也为正。假设 $f \ge 0$ 且 $U^n$ 的分量为正，当 $(I + (1 - \theta) \kappa \Delta t A)$ 的所有分量为正时，这得到满足。因此，这要求 $1 - 2(1 - \theta) \kappa \frac{\Delta t}{\Delta x^2} \ge 0$。

## 3.1.3. 有限元离散化

我们构造一个数值近似

$$
u_h(t, x) = \sum_{n=0}^N \sum_{j=1}^M u_j^n \mathbf{1}_{[n \Delta t, (n+1) \Delta t]} \phi_j(x)
$$

