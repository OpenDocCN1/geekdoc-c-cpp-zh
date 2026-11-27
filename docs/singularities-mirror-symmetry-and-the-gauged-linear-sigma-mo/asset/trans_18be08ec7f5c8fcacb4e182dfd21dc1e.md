

![](img/7f7c40051ee673381f85912431adc094_70_0.png)

图 5. 左侧图像是定位图的示例，右侧图像是相应定点子集中映射的示意图。右侧图像中的内三角形表示由点 $p_1, p_2,$ 和 $p_3$ 张成的 $\mathbb{P}^4$ 内部的 $\mathbb{P}^2$。此定点子集中的映射将曲线的两个分量收缩（一个支撑标记点 $q_1, q_2,$ 和 $q_3$，另一个支撑标记点 $q_4$ 和 $q_6$）。未收缩的分量均映射到 $\mathbb{P}^4$ 中相应的 $T$-不变直线上，作为指示次数的多重覆盖，其中任何特殊点都在 $\mathbb{P}^4$ 中的两个相应 $T$-定点处完全分支。

其中
$$
V(j_v, I_v, E_v) = \frac{5\alpha_j}{\prod_{j' \neq j} (\alpha_j - \alpha_{j'})} \int_{\overline{\mathcal{M}}_{0, n(v)+1}} \frac{\prod_{k \in I_v} \psi_k^{a_k} \psi_v^{a_{v_k}}}{\prod_{E \in E_v} \left( \frac{\alpha_j - \alpha_{j'}}{d_v} - \psi_v \right)},
$$
$$
E(d, j, j') = \frac{1}{d} \frac{\prod_{k=0}^{5d} (5\alpha_0 + k \frac{\alpha_j - \alpha_{j'}}{d})}{\prod_{k=0}^{4d} \prod_{(1, k, 0)} (\alpha_j - \alpha_l + k \frac{\alpha_j - \alpha_{j'}}{d})},
$$

且
$$
F(j) = \left( \frac{5\alpha_j}{\prod_{j' \neq j} (\alpha_j - \alpha_{j'})} \right)^{-1},
$$

其中，在顶点项中，我们对不稳模空间做出特殊约定：
$$
\int_{\overline{\mathcal{M}}_{0, 2}} \frac{\psi_1^k}{z - \psi_2} = (-z)^k \quad \text{and} \quad \int_{\overline{\mathcal{M}}_{0, 1}} \frac{1}{z - \psi_1} = z.
$$

如果你从未在 $\overline{\mathcal{M}}_{0, n}$ 上计算过 $\psi$-类积分，下面的练习是弦方程的一个有趣应用。

### 练习 4.2.2. 证明

$$
\int_{\overline{\mathcal{M}}_{0,n}} \psi_1^{a_1} \cdots \psi_n^{a_n} = \binom{n-3}{a_1, \dots, a_n}.
$$

结合定理 4.2.1，练习 4.2.2 提供了一种计算五重体任何属零 GW 不变量的算法。作为第一个示例，感兴趣的读者可以恢复以下经典结果。

### 练习 4.2.3. 光滑五重体包含 2875 条直线。

这一切似乎颇具希望；然而，图求和的复杂度以惊人的速度增长，计算很快就变得难以想象，即使使用我们可用的最强大计算机也是如此。如果你不信服，不妨尝试下面的练习。

### 练习 4.2.4. 枚举 $\overline{\mathcal{M}}_{0,0}(\mathbb{P}^4, d)$ 中的 $T$-定点子集，其中 $d=2,3,4$。

因此，为了证明如定理 4.1.1 这样的显式结果，我们需要在定位图中寻找并利用递归组合结构。

## 5. Gromov-Witten 镜像定理的证明

在本讲中，我们通过研究前一讲描述的定位图的组合结构中产生的递归，证明了五重体的属零 GW 镜像定理。

### 定理 4.1.1 的证明

我们从定理 4.1.1 的左边开始。推前到 $H^*(\mathbb{P}^n)$，我们得到

$$
i_* J(\tau, z) = 5Hz + 5H\tau(-z) + \sum_{n,d} \frac{q^d}{n!} \left\langle \tau(\psi)^n \right\rangle \frac{H^i}{z - \psi} \bigg|_{0,n+1,d}^{\text{GW}} H^{4-i},
$$

我们可以安全地包含项 $i=4$，因为相应的不变量消失。升到等变共轭学，然后限制到定点基，我们可以写成

$$
J(\tau, z) := \frac{i_*^t J(\tau, \tau z)}{e(N_{\mathbb{P}^n/\mathbb{P}^n})} = \frac{5\alpha_j}{\prod_{k \neq j} (\alpha_j - \alpha_k)} (z + \tau_j(-z)) + \sum_{n,d} \frac{q^d}{n!} \left\langle \tau(\psi)^n \right\rangle \frac{\rho_j}{z - \psi} \bigg|_{0,n+1,d}^{\text{GW}},
$$

其中，$\tau_j(z)$ 通过将 $\tau(z)$ 中的 $H$ 替换为 $\alpha_j$ 得到，而 $\rho_j = \frac{\prod_{k \neq j} (H - \alpha_j)}{\prod_{k \neq j} (\alpha_k - \alpha_j)}$ 表示在 $j$ 个定点处限制为单位的等变共轭学类。$J$ 中的相关子可通过上一讲的定位公式计算。每个贡献图都有一个杰出顶点 $v_0$，它支撑第 $(n+1)$ 个标记点。我们将图分为两类（参见图 6）：

- (1) $\text{val}(v_0) = 2$ 的图；以及
- (2) $\text{val}(v_0) > 2$ 的图。

请注意，每个类型 (2) 的图都可以通过以唯一方式取若干个类型 (1) 的图，将它们的杰出顶点识别为单个顶点，并可能在新的杰出顶点处添加一些额外点来获得。因此，在顶点 $v_0$ 之外，类型 (2) 图的贡献等于类型 (1) 图贡献之和。我们现在来研究顶点 $v_0$ 处发生了什么。

![](img/7f7c40051ee673381f85912431adc094_72_0.png)

### 图 6. 类型 (1) 的图（左）和类型 (2) 的图（右）。

对于类型 (1) 的图，顶点 $v_0$ 的贡献为

(9)
$$
\frac{5\alpha_j}{\prod_{j' \neq j} (\alpha_j - \alpha_{j'})} \frac{1}{z} + \frac{1}{d_0} \frac{-\alpha_j \alpha_n}{d_0}
$$

该表达式可以展开为 $z$ 的幂级数。对于类型 (2) 的图，顶点 $v_0$ 的贡献为

(10)
$$
\frac{5\alpha_j}{\prod_{j' \neq j} (\alpha_j - \alpha_{j'})} \int_{\overline{\mathcal{M}}_{0, \text{val}(v_0)}} \frac{\prod_{k \in L_j} \tau_j(\psi_k)}{\prod_{e \in E_{v_0}} \left( \frac{\alpha_j - \alpha'_e}{d_e} - \psi_e \right)} \frac{1}{z - \psi_{n+1}},
$$

其中，分母展开为 $\psi$-类的幂级数。因此，为了计算类型 (2) 图的贡献，可以计算相应类型 (1) 图的贡献，将它们各自乘以 \(F(j)\) 以抵消 (9) 中的前因子，将每个 \(z\) 替换为适当的 \(-\psi_e\)，然后如在 (10) 中一样计算 \(\overline{\mathcal{M}}_{0, \text{val}(v_0)}\) 上的积分。

为了更简洁地总结上述讨论，通过公式定义幂级数 \(T_j(z)\)

$$
T_j(-z) := F(j) \cdot (\text{contributions of all graphs of type (1)}).
$$

然后

(11)
$$
J_j(\tau, z) = \frac{5\alpha_j}{\prod_{j' \neq j} (\alpha_j - \alpha_{j'})} \left( z + \tau_j(-z) + T_j(-z) + \sum_{n \ge 2} \frac{1}{n!} \int_{\overline{\mathcal{M}}_{0, n+1}} \frac{(\tau_j(\psi) + T_j(\psi))^n}{z - \psi_{n+1}} \right),
$$

其中（根据 (9)）我们可以写成

(12)
$$
T_j(-z) = \sum_{j' \neq j} \frac{T_j^{d, j'}}{z - \frac{\alpha_j - \alpha_{j'}}{d}}.
$$

此外，通过从类型 (1) 的图中移除顶点 \(v_0\) 和边 \(e_0\)，我们可以看到

(13)
$$
T_j^{d, j'} = q^d F(j) E(d, j, j') F(j') J_{j'} \left( \tau, z = \frac{\alpha_j - \alpha_{j'}}{d} \right).
$$

方程 (11)、(12) 和 (13) 从 \(\tau(z)\) 确定 \(J(\tau, z)\)。要理解原因，请注意，(11) 中的 \(q^{\le d}\) 项由 \(T_j(z)\)（以及 \(\tau_j(z)\)）中的 \(q^{\le d}\) 项确定，而边移除递归 (13) 将 \(T_j(z)\) 的 \(q^{\le d}\) 项计算为 \(J_{j'}(\tau, z)\) 的 \(q^{<d}\) 项。

因此，为了证明定理 4.1.1，我们必须证明

(14)
$$
I_J(q, z) := \frac{i_*^t i_*(\tau, z)}{e(N_{\mathbb{P}^n/\mathbb{P}^n})} = z \sum_{d \ge 0} q^d \frac{\prod_{l=0}^{5d} (5\alpha_l + kz)}{\prod_{l=0}^d \prod_{(i, j, k) \neq (0, 0, 0)} (\alpha_i - \alpha_l + kz)}
$$

也可以写成 (11) 的形式，其中某些 \(\widetilde{T}_J^d\) 满足边移除递归 (13)。由于 (14) 具有与 (12) 相同的单极点，并在 \(z = 0\) 处具有更高阶极点，部分分式分解意味着

$$
I_J(q, z) = \frac{5\alpha_j}{\prod_{j' \neq j} (\alpha_j - \alpha_{j'})} \left( z + \tau_j(-z) + \widetilde{T}_J(-z) + \mathcal{O}(z^{-1}) \right)
$$

其中

$$
\widetilde{T}_J(-z) = \sum_{j' \neq j \atop d \ge 0} \frac{\widetilde{T}_J^{d, j'}}{z - \frac{\alpha_{j'} - \alpha_j}{k}}.
$$

此外，下一个练习是直接计算，验证 \(q\)-级数 \(\widetilde{T}_J^{d, j'}\) 满足 (13)。

### 练习 5.0.1. 证明

$$
\text{Res}_{z = \frac{-\alpha_{j'} - \alpha_j}{k}} I_J(q, z) = q^d E(d, j, j') F(j') I_{J'}\left( q, z = \frac{\alpha_{j'} - \alpha_j}{d} \right).
$$

因此，剩下唯一需要验证的是 \(I_J(q, z)\) 具有 (11) 的形式；换句话说，我们需要检查

(15)
$$
I_J(q, z) = \frac{5\alpha_j}{\prod_{j' \neq j} (\alpha_j - \alpha_{j'})} \left( z + \tau_j(-z) + \widetilde{T}_J(-z) + \sum_{n \ge 2} \frac{1}{n!} \int_{\overline{\mathcal{M}}_{0, n+1}} \frac{(\tau_j(\psi) + \widetilde{T}_j(\psi))^n}{z - \psi_{n+1}} \right).
$$

这将验证 \(J\) 和 \(I\) 在 \(q\) 的次数上满足相同的递归，因此它们从 \(\tau_j(z)\) 以完全相同的方式确定。最后这一检查遵循与定理 2.2.1 证明相同的论证。为了读者方便，我们概述主要步骤，并将细节留作练习。

定义模空间

$$
\overline{\mathcal{G}M}_{0, n, d} = \{(C; q_1, \dots, q_n; D; g) \} / \sim
$$

其中

- $(C; q_1, \dots, q_n)$ 是一个预稳定的、$n$ 标记的、属零曲线；
- $D$ 是 $C$ 上一个有效的次数-$d$ 除子，支撑在标记点和节点之外；
- $g : C \to \mathbb{P}^1$ 是一个次数-1 映射；以及
- 稳定性：对于所有 $\epsilon > 0$，$\omega_{C/\log} \otimes \mathcal{O}(dD) \otimes g^*\mathcal{O}_{\mathbb{P}^1}(3)$ 是丰富的。

定义一个 $T$-等变虚类：

$$
[\overline{\mathcal{G}M}_{0, n, d}]^{vir} := \frac{e(R^0\pi_*(\mathcal{O}(5D) \otimes \mathcal{O}_{\alpha_n}))}{e(R^0\pi_*(\oplus_{j \neq j'} \mathcal{O}(D) \otimes \mathcal{O}_{\alpha_j - \alpha_{j'}}))} \cap [\overline{\mathcal{G}M}_{0, n, d}].
$$

模空间 \(\overline{\mathcal{G}M}_{0, n, d}$ 具有一个 C<sup>∗</sup>-作用，以及一个杰出定点子集 \(i_{r_0} : \Gamma_0 \unknown \overline{\mathcal{G}M}_{0, n, d}$。定义

$$
\mathcal{J}_J(t, q, z) := -2 \sum_{n, d \ge 0} \frac{q^d i_{r_0}^*[\overline{\mathcal{G}M}_{0, n+1, d}]^\text{vir} \cap t(\psi)^n}{n! e(N_{r_0})}.

