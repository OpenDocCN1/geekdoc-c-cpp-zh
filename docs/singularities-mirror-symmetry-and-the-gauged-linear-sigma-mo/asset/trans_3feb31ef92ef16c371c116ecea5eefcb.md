

$SL(F_{A^T})/J(F_{A^T})$. 我们得到一个双重轨形 $X_{A^T}/\widetilde{G}^T$ 作为 $X_A$ 的镜像。一般来说，对于任何满足 $J(F_A) \subset H \subset SL(F_A)$ 的群 $H$，可以定义轨形 $X_A/\widetilde{H}$ 的 Berglund-Hübsch-Krawitz 镜像。在这种更一般的构造下，BHK 对偶是真正的对偶：镜像的镜像得到原始轨形。此外，多项式 $F_A$ 的 BHK 对偶自然地扩展到由以下描述的超曲面铅笔：

$F_A - (d^T)\psi x_0 \cdots x_n,$

其中 $d^T = \sum q_i$ 是双重权重之和。

Berglund-Hübsch-Krawitz 镜像对称涉及代数以及空间的对应关系。Fan, Jarvis 和 Ruan 为 Landau-Ginzburg 模型构建了一种 Gromov-Witten 风格的理论，即 FJRW 理论；详细讨论见 [FJR13]。该理论涉及由 $G$ 的元素构建的 Frobenius 代数。Chiodo 和 Ruan 在 [CR11] 中证明，$X/G$ 的 FJRW 理论与 $X_A/\widetilde{G}$ 的 Chen-Ruan 轨形共振论之间存在同构。当 $X_A/\widetilde{G}$ 和 $X_{A^T}/\widetilde{G}^T$ 承认 crepant 分辨率时，可以利用该同构恢复 Hodge 菱形之间的经典镜像关系。

## 3. 仿射点计数

在他的论文 [Per13] 中，Peruničić 表明，如果 $\det A \mid (p-1)$，则存在一个公式，用于计算由 $F_A$ 在 $\mathbb{F}_p^{n+1} \pmod p$ 中截出的仿射变种上的点数，该公式仅取决于矩阵 $A^T$。尽管该论证归结为初等组合论，但它突出了 BHK 镜像对称中感兴趣的对象，并暗示了 $X_A$ 的算术与其镜像结构之间更深层次的联系。让我们讨论细节，并纠正 [Per13] 中的一个小错误，作为热身。

### 提议 3.1 (定理 4.3.2, [Per13]).
设 $F_A$ 为可逆多项式，并假设 $\det A \mid (p-1)$。对于任何有理向量 $\vec{\xi} = (\xi_0, \dots, \xi_n)$，令 $\text{age}(\vec{\xi}) = \sum \xi_i$ 且

$\nu(\xi) = \frac{(p-1)!}{\prod_{i=0}^n ((p-1)\xi_i)!}.$

令 $\Xi$ 为 $(A^T)^{-1}$ 的列的正整数线性组合的集合：

$\Xi = \{(A^T)^{-1}\vec{v} \mid v_0, \dots, v_n \in \mathbb{Z}^+\}.$

那么，仿射超曲面 $\{\vec{x} \in \mathbb{F}_p^n \mid F_A(\vec{x}) = 0\}$ 上的点数 $\nu(A)$ 满足同余式

$\nu(A) \equiv (-1)^n \sum_{\substack{\xi \in \Xi \\ \text{age}(\xi)=1}} \nu(\xi) \pmod p.$

提议 3.1 的证明利用了 $\nu \equiv \sum_{\vec{x} \in \mathbb{F}_p^n} (1 - F_A(\vec{x})^{p-1}) \pmod p$ 这一事实，并结合了多项式定理。注意，不需要 Calabi-Yau 条件：尽管我们将在此专注于该情况，但提议 3.1 适用于更一般的可逆多项式。

### 示例 3.2.
设 $F_A = x_0^2 x_1 + x_1^2 x_2 + x_2^3$。$A$ 的权重为 $(1, 1, 1)$，$A^T$ 的权重为 $(2, 1, 1)$。我们有 $\det A = 12$；取 $p = 73$。集合 $\Xi$ 包含一个元素，即向量 $(\frac{1}{2}, \frac{1}{4}, \frac{1}{4})$。我们计算：

$\nu(A) \equiv (-1)^2 \frac{72!}{(72/2)!(72/4)!(72/4)!} \pmod{73}$
$\equiv 67 \pmod{73}.$

可以验证 $\nu(A) = 5761$，它确实等价于 $67 \pmod{73}$。

### 示例 3.3.
设 $F_A = x_0^2 x_1 + x_1^2 x_2 + x_2^3 x_3^3$。$A$ 的权重为 $(2, 1, 1, 1)$，$A^T$ 的权重为 $(5, 1, 2, 2)$。我们有 $\det A = 250$；取 $p = 251$。集合 $\Xi$ 包含一个元素，即向量 $(\frac{1}{2}, \frac{1}{10}, \frac{1}{5}, \frac{1}{5})$。我们计算：

$\nu(A) \equiv (-1)^3 \frac{250!}{(250/2)!(250/10)!(250/5)!(250/5)!} \pmod{251}$
$\equiv 6 \pmod{251}.$

由于 $(A^T)^{-1}$ 的列生成群 $\text{Aut}(A^T)$，因此用 $\text{Aut}(A^T)$ 的元素来重新表述提议 3.1 是自然而然的。

### 定义 3.4.
设 $g = (e^{2\pi i \xi_0}, \dots, e^{2\pi i \xi_n})$ 为以标准形式写出的对角对称，即假设每个 $\xi_i$ 满足 $0 \le \xi_i < 1$。那么 $g$ 的 _age_ 由以下给出：

$\text{age}(g) = \sum_{i=0}^n \xi_i.$

当不会引起混淆时，我们将把 $g$ 与相应的 $\xi$ 向量 $(\xi_0, \dots, \xi_n)$ 识别。

### 备注 3.5.
Peruničić 论文（[**Per13**, 定理 4.3.2]）中给出的提议 3.1 版本对所有满足 $\text{age}(g) = 1$ 的群元素 $g \in \text{Aut}(A^T)$ 求和。然而，该说法有误：这样的和可能导致多余项。例如，如果我们取如示例 3.2 中的 $F_A = x_0^2 x_1 + x_1^2 x_2 + x_2^2 x_3^2$，则 $\text{Aut}(A^T)$ 包含由 $(0, \frac{1}{2}, \frac{1}{2})$ 给出的群元素，它向和中贡献了一个多余的 $\frac{(p-1)!}{(p-1)^{p/4}}$。

### 定义 3.6.
如果 $g \in \text{Aut}(A)$ 在每个变量 $x_0, \dots, x_n$ 上作用非平凡，即相应的 $\xi$ 向量不含零，则称 $g$ 为窄元。否则，称 $g$ 为宽元。

如果 $\xi \in \Xi$，则由 $\xi$ 确定的 $\text{Aut}(A)$ 元素 $g$ 必须是窄元，因为 $(A^T)^{-1}$ 的列是线性无关的。当 $A$（因此也是 $A^T$）满足 Calabi-Yau 条件时，$\Xi$ 中恰有一个元素，即向量 $(\frac{d_0}{d}, \dots, \frac{d_n}{d})$，其中 $q_0, \dots, q_n$ 为双重权重。相应的群元素生成 $J(F_A)$，即相关加权射影空间的平凡对称。

Chiodo 和 Ruan 在 [**CR11**] 中观察到，在他们的 Landau-Ginzburg/Calabi-Yau 对应关系下，$G^T$ 的每个窄元都在 $H_{CR}^n(X_{A^T}/G^T)$ 中产生一个由超平面生成的共振论类。特别是，对于任何满足 $J(F_A) \subset G \subset SL(F_A)$ 的 $G$，都有 $J(F_{A^T}) \subset G^T$。由于它具有 age 1，$J(F_A)$ 的生成元 $(\frac{d_0}{d}, \dots, \frac{d_n}{d})$ 在 $H_{CR}^{n-n+1}(X_{A^T}/G^T)$ 中产生一个元素。

在镜像对称下，我们得到 $H_{CR}^{n-1,1}(X_A/\tilde{G})$ 中的一个相应元素。特别是，当 $G = J(F_A)$ 时，我们可以使用普通共振论而非 Chen-Ruan 共振论。在这种情况下，提议 3.1 告诉我们，对于某些素数 $p$，我们可以计算 $X_A$ 上的仿射锥（mod $p$）上的点数，从而计算 $X_A$（mod $p$）上的点数，用 $H^{n-1,1}(X_A)$ 中某个特定类相关的信息来表示。在接下来的章节中，我们将以不同的方式观察这种关联，即指出 zeta 函数的某个因子（其根为单位根）与对应于全纯形式变形的 $H^{n-1,1}(X_A)$ 元素之间的关系。我们还将给出许多点计数的更一般的超几何公式。

在 [AP15] 中，Aldi 和 Perrucini 采用了另一种策略来研究镜像对应关系的算术和共振论结构。Borisov 在 [Bor13] 中给出了 BHK 镜像对称的顶点代数表述，将与 A-模型和 B-模型相关的环统一在单一代数结构中。Aldi 和 Perrucini 在 $p$-adic D-模块的设置中实现了这种顶点代数构造，并表明它可以与 Frobenius 作用兼容。接下来的挑战是将这种结构与特定的算术或几何预测联系起来。

## 4. 公因子

在 20 世纪 90 年代初，Greene, Plesser 和 Roan 在 [GPR92] 中表明，可以使用非 Fermat 铅笔的离散群商来构造 $\mathbb{P}^3$ 中光滑五次曲线的镜像族。同样，Fermat 铅笔不是可用于构造 $\mathbb{P}^3$ 中光滑四次曲线镜像的唯一高对称铅笔。替代方案是某些可逆铅笔；我们在表 1 中列出了它们。

| 家族 | 方程 | $SL(F_A)/J(F_A)$ |
| :--- | :--- | :--- |
| $F_4$ | $x_0^4 + x_1^4 + x_2^4 + x_3^4 - 4\psi x_0x_1x_2x_3$ | $(\mathbb{Z}/4\mathbb{Z})^2$ |
| $F_2L_2$ | $x_0^4 + x_1^4 + x_2^3x_3 + x_2x_3^3 - 4\psi x_0x_1x_2x_3$ | $\mathbb{Z}/8\mathbb{Z}$ |
| $F_1L_3$ | $x_0^4 + x_1^3x_2 + x_1x_2^3 + x_3^3x_1 - 4\psi x_0x_1x_2x_3$ | $\mathbb{Z}/7\mathbb{Z}$ |
| $L_2L_2$ | $x_0^3x_1 + x_1^3x_0 + x_2^3x_3 + x_3^3x_2 - 4\psi x_0x_1x_2x_3$ | $\mathbb{Z}/4\mathbb{Z} \times \mathbb{Z}/2\mathbb{Z}$ |
| $L_4$ | $x_0^3x_1 + x_1^3x_2 + x_2^3x_3 + x_3^3x_0 - 4\psi x_0x_1x_2x_3$ | $\mathbb{Z}/5\mathbb{Z}$ |

这些铅笔的 zeta 函数在 [DKSSVW18] 中被研究过。对于每个使相应的 K3 曲面 $X_{o,\psi}$ 光滑且非退化的 $\psi$，zeta 函数 $Z(X_{o,\psi}/\mathbb{F}_q, T)$ 共享一个次数为 3 的公因子 $R_\psi(T)$（参见 [DKSSVW18, 定理 5.1.3]，并注意我们已抑制了对 $q$ 的依赖）。

当 $\mathbb{F}_q$ 包含足够多的单位根时，有

(4.1)
$$Z(X_{o,\psi}/\mathbb{F}_q, T) = \frac{1}{(1-T)(1-qT)^{19}(1-q^2T)R_\psi(T)}.$$

我们说 zeta 函数 $Z(X_{o,\psi})$ 是 *潜在相等* 的。令 $Y_\psi$ 为由 Fermat 铅笔的 Greene-Plesser 商构造的镜像四次曲线族。那么对于任何 $\phi$，$Z(X_{o,\psi})$ 和 $Z(Y_\psi)$ 都是潜在相等的。

