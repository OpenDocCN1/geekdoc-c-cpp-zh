

## 关于黎曼流形粒子运动量子化的外相位空间路径积分方法的说明 - Nash嵌入定理的应用

通过对黎曼光滑流形使用Nash嵌入，我们提出了一种用于黎曼流形中单粒子运动量子化的受限相位空间路径积分。

### 11.1 引言

撰写路径积分表示以描述粒子（脊旋量或标量）在黎曼流形中的量子传播的课题，仍然是寻找引力量子化一致框架的核心主题。在过去几十年中，我们看到了该主题上几项重要研究的出现。然而，所有这些工作都充分依赖于传播假设发生的黎曼流形的内在几何属性（参见[1]-[4]作为参考文献的简短示例列表）。

在本说明中，我们提出了一种略有不同的路径积分量子化几何框架，基于Nash的一项深刻定理，该定理大致断言：给定d维 \(C^\infty\)-流形 \(\{M, g_{\mu\nu}(x)\}\) 上的每个黎曼度量，总是可以从适当欧几里得空间中的浸入 \(f^A : M \rightarrow R^{S(d)} (f^A \in C^1(M)\) 且 \(\text{rank } D_z f^A = d\)) 中获得，该空间的维度严格大于 \(d\) (\(S(d) \ge 2d - 1\)) ([5],[6])。其结果是，可以预见将度量场 \(g_{\mu\nu}(x)\) 写为

$$ g_{\mu\nu}(x) = \sum_{A=1}^{S(d)} \frac{\partial f^A}{\partial x^\mu} \frac{\partial f^A}{\partial x^\nu} \stackrel{\text{def}}{=} \frac{\partial f^A}{\partial x^\mu} \frac{\partial f_A}{\partial x^\nu} \qquad (11.1) $$

这里 \(\{x\} \in Dom(f^A)\) 是 \(R^{S(d)}\) 的一个点（其本身包含 \(x\) 所属的流形 \(M\) 的图表）。注意，eq. (11.1) 是针对 \(f^A(x^\gamma)_{\gamma=1,\dots,d}\) 的一组非线性一阶偏微分方程，源项 \(g_{\mu\nu}(x)\) 显式给出作为输入。

### 11.2 相位空间路径积分表示

因此，让我们通过用新的外坐标重写流形上自由运动的拉格朗日量来开始我们的分析。

$$ \overbrace{\mathcal{L}(X^\gamma, \dot{X}^\gamma)}^{\mathcal{L}(Q^A, \dot{Q}^A)} = \overbrace{\frac{1}{2} M g_{ij}(X^\mu(\sigma)) \left( \frac{\partial X^i}{\partial Q^A} \frac{\partial X^j}{\partial Q^B} \right) (\sigma)}^{\frac{1}{2} M \delta_{AB} \left( \frac{dQ^A}{d\sigma} \frac{dQ^B}{d\sigma} \right) (\sigma)} \quad (11.2) $$

其中新的粒子“外”坐标显式给出为

$$ X^A(\sigma) = f^A(X^1(\sigma), ..., X^d(\sigma)) \quad (11.3) $$

与 \(A = 1, ..., S(d)\) 并且我们还假设逆函数关系成立（高等微积分的常规逆定理([2])假设至少局部适用）。即：

$$ X^i(\sigma) = G^i(Q^A(\sigma)) \quad (11.4) $$

加上运动上的 \((S(d) - d)\) 个光滑约束，当在非受限（绝对惯性）参考系 \(R^{S(d)}\) 中观察时

$$ \Phi^\ell(Q^B) = 0 \quad \ell = 1, ..., S(d) - d. \quad (11.5) $$

在经典层面上，由eq. (11.2)给出的黎曼流形 \((M, g_{\mu\nu}(x))\) 中的内在自由运动，完全等价于外空间 \(R^{S(d)}\) 中的经典运动，但现在完全受到eq. (11.5)给出的约束。

因此，我们有自由流形运动方程

$$ \begin{cases} \frac{d}{dt} \left\{ \frac{\partial \mathcal{L}}{\partial (\dot{X}^i)} \right\} = \frac{\partial \mathcal{L}}{\partial X^i} \ X^i(\sigma) = A^i = \vec{A} \ X^i(\sigma) = B^i = \vec{B} \end{cases} \quad (11.6) $$

在数学上等价于现在在外欧几里得空间 \(R^{S(d)}\) 中受约束的运动([4]; 第45-51页)。因此，我们在环境空间 \(R^{S(d)}\) 上有新的欧拉-拉格朗日方程组

$$ \left( \frac{d}{dt} \left\{ \frac{\partial L}{\partial \dot{Q}^A} \right\} - \frac{\partial L}{\partial Q^A} \right) = \left( \sum_{\ell=1}^{S(d)-d} \lambda(Q^B, \sigma) \left\{ \frac{\partial \Phi^\ell}{\partial Q^A}(Q^B, \sigma) \right\} \right) \quad (11.7) $$

其中拉格朗日未定乘数 \(\lambda(Q^B, \sigma)\) 是广义坐标 \((Q^B)\) 和时间 \(\sigma\) 的函数。它们由约束确定，至少在合适的流形图表中局部确定

$$ \sum_{\ell=1}^{S(d)-d} \left( \frac{\partial \Phi^\ell}{\partial Q^A} \cdot \delta Q^A \right) \equiv 0. \tag{11.8} $$

注意，方程组eq. (11.7)-eq. (11.8)必须与初始条件一起添加

$$ Q^A(0) = f^A(\vec{A}) \quad \dot{Q}^A(0) = (\nabla f(\vec{A}), \vec{B})_{R^{S(d)-d}}. \tag{11.9} $$

让我们现在转到我们提出的用于在 \(R^{S(d)}\) 中量化这个受限经典系统的相位空间路径积分（eq. (11.2)-eq. (11.5)）。因此，让我们简要展示关于哈密顿约束路径积分框架的那些基本结果([5])。

首先我们考虑这样一个系统的经典作用泛函。它由以下给出

$$ S = \int_0^T d\sigma \left( \sum_{A=1}^{S(d)} P_A \dot{Q}^A - H(P_A, Q^A) - \sum_{\ell=1}^{S(d)-d} \lambda_\ell(Q^B) \Phi^\ell(Q^B) \right). \tag{11.10} $$

变量集 \(\{P_A, Q^A\}\) 构成相位空间 \(R^{2S(d)}\)，\(\Phi^\ell\) 是约束。它们显然满足泊松代封闭性质（在我们的模型中，所有泊松代结构常数自然消失）。即通过显式检查：

$$ \{H, \Phi^\ell\}_{PB} = \sum_{A=1}^{S(d)} \left( \overbrace{\frac{\partial}{\partial Q^A} \left( \frac{1}{2} P^B P_B \right)}^{=-P_A} \overbrace{\frac{\partial}{\partial Q^A} \left( \Phi^\ell(Q^A) \right)}^{=\nabla \Phi^\ell} \right) - \left( \frac{\partial}{\partial Q^A} \left( \frac{1}{2} P^B P_B \right) \right) \overbrace{\frac{\partial}{\partial P^A} \left( \Phi^\ell(Q^A) \right)}^{=0} \right) = \left( \frac{d Q^A}{d \sigma} \right) \cdot \nabla \Phi^\ell(Q^A) = \frac{d}{d \sigma} \{ \Phi^\ell(Q^A(\sigma)) \} = 0 \tag{11.11} $$

并且还有结果

$$ \{\Phi^A, \Phi^B\}_{PB} = 0. \tag{11.12} $$

这里 \(\{,\}_{PB}\) 表示取泊松括号的常规操作。

关于受限经典动力学这些量子化框架的一个重要结果是，必须固定一种“测距”，仅为了确保在沿物理轨迹评估系统相位空间的物理变量 \(\Omega(Q^A, P^A)\) 时，它们不依赖于拉格朗日乘数的选择，即：必须有

\(\{\Omega, \Phi^\ell\}_{PB} = \sum_\ell d_\ell^\Phi \Phi^\ell\) (11.13)

以及

\(\frac{d\Omega}{d\sigma} = \{H, \Omega\}_{PB} + \sum_\ell \lambda_\ell \{\Phi^\ell, \Omega\}.\) (11.14)

这种测距固定程序可以通过在系统相位空间上引入一组满足以下书写条件的曲面 \(\chi^\ell(Q^A, P^A) = 0\) 来实现-根据参考文献[5] -

- a) \(\{\chi^\ell, \chi^k\}_{PB} = 0\) (11.15)
- b) \(det \left[ \left\{ \{\chi^\ell, \Phi^r\} \right\}_{PB} \right]_{r=1,...,S(d)-d \atop \ell=1,...,S(d)-d} \neq 0.\) (11.16)

如果是这种情况，在我们的情况中总是如此，如易见，可以执行一个正则变换，将测距固定函数 \(\chi^\ell(Q^A, P^A) \equiv \pi^\ell\) 转换为新的正则动量。因此，让 \(Q^i\) 成为与 \(\pi^\ell\) 共轭的坐标，\(Q^*, P^*\) 为剩余的正则变量集。注意，我们总是可以求解系统 \(\Phi^\ell = 0\)，并找到 \(Q^a = Q^a(Q^*, \pi^*)\)。因此，约束条件 \(\Phi^\ell = 0\) 和补充条件 \(\chi^\ell\) 定义了新的物理相位空间 \(\Gamma^*\)。在 \(\Gamma^*\) 内，我们有

\(\pi^\ell \equiv 0 \quad \ell = 1, ..., S(d)-d\)
\(Q^a = Q^a(Q^*, \pi^*).\) (11.17)

本研究将充分使用的主要结果([8])如下：量子力学评估算符的矩阵元素由以下相位空间路径积分显式给出（我们已将势 \(V(X^i) \equiv \tilde{V}(Q^A)\) 重新引入运动拉格朗日量，而无需进一步的数学复杂化）

$$ \left\langle \left( Q_{out}^A, T \right) \left| \exp \left( \frac{iH}{\hbar} T \right) \right| \left( Q_{in}^A, 0 \right) \right\rangle = \int \exp \left\{ \frac{i}{\hbar} \int_0^T d\sigma \left( \sum_{A=1}^{S(d)} P_A \dot{Q}^A - \overbrace{H(P_A, Q^A)}^{P^B P_B + \tilde{V}(Q^A)} \right) (2\pi)^{S(d)-d} \right. \times \left[ \left( \det \left[ \{ \chi^i, \Phi^r \} \right]_{\ell=1, \dots, S(d)-d \atop r=1, \dots, S(d)-d} \right) \times \prod_{\ell=1}^{S(d)-d} \delta \left( \chi^\ell(Q^A, P^A) \right) \right. \times \delta \left( \Phi^r(Q^A) \left( \prod_{\ell=1}^{S(d)} D^{F'}[Q^i(\sigma)] D^{F'}[P^i(\sigma)] \right) \right) \times \delta^{S(d)(d)} \left( Q^A(0) - Q_{in}^A \right) \delta^{S(d)(d)} \left( Q^A(T) - Q_{out}^A \right) \Bigg]. \tag{11.18} $$

注意，（至少在我们的提议中）似乎不存在直接用原始流形变量 \((X_{out}^i, T | X_{in}^i, 0)\) 表示的矩阵元素的路径积分不变表达式。

在我们的方法中，通过充分使用Nash定理，只有当度量流形绝对嵌入框架的外空间 \(R^{S(d)}\) 中的内在几何设置被视为通常的全纯机械约束时，才能在黎曼流形上进行量子力学。

作为有用的说明，可以证明，得到的相位空间路径积分eq. (11.18)不依赖于补充条件 \(\chi^\ell(Q^A, P^A)\) 的具体选择([8])。

作为原始费曼拉格朗日框架中的一个有用点，费曼传播可以轻松地在外空间中重写为在

