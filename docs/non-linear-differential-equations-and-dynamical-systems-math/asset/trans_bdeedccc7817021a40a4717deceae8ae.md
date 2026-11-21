

在原点和无穷远处均成立；(iii) 过 X_min 作一水平线，与特征曲线在点 C 相交，过 C 作垂线，与 Y 在 C_1(C_2) 相交，指定 y 的最小值 y_min（最大值 y_max）；(iv) 同样，过 Y_min 作一垂线，与特征曲线在点 B 相交，过 B 作水平线，与 X 在 B_1(B_2) 相交，指定 x 的最小值 x_min（最大值 x_max）；(v) 系统的所有可能状态均对应于 B 和 C 之间特征曲线上的一点 A，其水平（垂直）投影与 X 在 (A_1, A_2) 相交 [与 Y 在 (A', A'') 相交]；(vi) 因此，过 (A', A'') 的水平线和过 (A_1, A_2) 的垂线在四点 (A'_1, A'_2, A''_1, A''_2) 相交，这些点位于积分曲线上。竞争种群 (4.467a-c) 具有 [问题 148] 常数 E 的积分曲线 (4.471a-c)，对应：(i) 图 4.32a 中的极限环；以及 (ii) 图 4.32b 中两个种群具有相同周期和相位滞后的振荡。后者（图 4.32b）可解释为：(i) 在时刻 t_0，猎物种群处于最小值，捕食者种群既不在最大值也不在最小值；(ii) 捕食者不易找到猎物，因此捕食者种群减少，使猎物种群得以增加 t_0 < t < t_1；(iii) 在时刻 t_2，捕食者种群处于最小值，而猎物种群仍在增加；(iv) 在时刻 t_3，猎物种群处于最大值，捕食者易于找到猎物，因此捕食者种群继续增加；(v) 在时刻 t_4，捕食者种群达到最大值，而猎物种群继续减少；(vi) 猎物种群在 t_5 = t_0 + τ 时回到最小值，相隔一个周期 τ，循环重新开始。

## 4.9.3 极限环的存在与识别

以下两项准则可用于指示极限环：(i) 迭代映射（子节 4.8.10）是一个定点 (4.465a) 或趋向于一个定点 (4.465b)；以及 (ii) 线性化系具有一对复共轭特征值（子节 4.9.4）。因此，如果将实系数动力系统的参数作为函数计算复特征值，当它们到达虚轴时，极限环可以存在，前提是它是稳定的。下列定理涉及极限环的不存在：在域 (4.477c) 内散度（问题 149）不消失的具有连续可微强迫向量的动力系统 (4.477a, b) 在该域内不能有极限环：

```
{x, y} = u, v ∈ C^1(D) : R ≡ du/dx + dv/dy ≠ 0 in D. (4.477a-c)
```

证明基于以下矛盾：(i) 在 $D$ 中散度有固定符号 (4.478a)，根据散度定理，积分 (4.478b) 也具有相同的固定符号：

```
$R > 0: \quad 0 > \iint_D (\frac{\partial u}{\partial x} + \frac{\partial v}{\partial y}) dS = \int_{\partial D} (v dx - u dy); \quad (4.478a, b)$
```

(ii) 如果存在极限环，积分 (4.478b) 为零 (4.479)：

```
$\int_{\partial D} (v dx - u dy) = \oint ((v - uw) dt = 0. \quad (4.479)$
```

因此 (4.479) 与 (4.478a, b) 不兼容。例如，速度为 $\vec{v}$ 且在所有点对应膨胀或收缩的可压缩流 (4.480a) 不能有极限环；只有在不同点存在膨胀和收缩时，极限环才可能：

```
$\mathcal{D} = \nabla . v < 0; \quad q/\epsilon = \nabla . \vec{E} > 0, \quad (4.480a, b)$
```

同样，(4.480b) 在介电常数为 $\epsilon$ 的介电中，仅具有正或负电荷密度 $q$ 的静电场 $\vec{E}$ 不能有极限环；只有在存在异号电荷时，极限环才可能。其解释是，同号（异号）电荷相互排斥（吸引），因此极限环不可能（可能）。极限环的存在引发了其稳定性问题。非线性系统的稳定性可以从相应的线性动力系统中推断，如下所示（子节 4.9.4）。

## 4.9.4 动力系统轨道的稳定性

第三个李雅普诺夫定理（子节 9.2.16）可以在非线性动力系统 (4.1a, b) $\equiv$ (4.481b, d) 的稳定性（问题 150）特殊情况下表述，该系统具有连续二阶导数的强迫向量 (4.481a, c)：

```
$u \in c^2(|R^2|): \quad \frac{dx}{dt} = u(x,y) = ax + by + O(x^2, y^2, xy), \quad (4.481a, b)$
```

```
$v \in c^2(|R^2|): \quad \frac{dx}{dt} = v(x,y) = cx + dy + O(x^2, y^2, xy), \quad (4.481c, d)$
```

与相应的线性系统相同；由特征值 (4.38a, b) ≡ (4.482a–d) 指定：

```
0 = \left| \begin{matrix} a - \lambda & b \\ c & d - \lambda \end{matrix} \right| = (a - \lambda)(d - \lambda) - bc = \lambda^2 - (a + d)\lambda + ad - bc = (\lambda - \lambda_+)(\lambda - \lambda_-), \quad (4.482a–d)
```

意味着如果 (4.483a) 两个特征值（至少一个特征值）具有（具有）负（正）实部，则系统稳定（不稳定）（4.483b）[部分 (4.483c)]：

```
2\lambda_{\pm} = a + d \pm |(a - d)^2 + bc|^{1/2} = \begin{cases} 0 > \text{Re}(\lambda_{\pm}) \ge \text{Re}(\lambda_-) : & \text{stable}; \\ 0 < \text{Re}(\lambda_{\pm}) \ge \text{Re}(\lambda_-) : & \text{unstable}. \end{cases} \quad (4.483a–c)
```

该定理可应用于由连续可微函数 (4.484a) 指定的二阶系统 (4.484b)（问题 151）：

```
f(x, \dot{x}, t) \in C^1(| R^3): \quad \ddot{x} = f(x, \dot{x}, t) = -ax + b\dot{x} + O(x^2, \dot{x}^2, x\dot{x}); \quad (4.484a, b)
```

这对应于线性二阶系统 (2.81b) ≡ (4.484b) ≡ (4.484d)：

```
\ddot{x} + 2\lambda\dot{x} + \omega_0^2 x = 0: \quad a = \omega_0^2 \begin{cases} > 0 & \text{attractor} \\ < 0 & \text{repeller} \end{cases}, \quad b = -2\lambda \begin{cases} < 0 & \text{damping} \\ > 0 & \text{amplification} \end{cases} \quad (4.484d–f)
```

包括吸引子或排斥子 (4.484e) 与阻尼或放大 (4.484f) 的四种组合。系统 (4.484c) 等价于相应的自治系统 (4.485a, b)：

```
v = \dot{x}, \dot{v} = ax + by; \quad 0 = \left| \begin{matrix} -\lambda & 1 \\ a & b - \lambda \end{matrix} \right| = \lambda^2 - \lambda b + a = (\lambda - \lambda_+)(\lambda - \lambda_-); \quad (4.485a–c)
```

其特征值 (4.485c) 为 (4.486a)：

```
2\lambda_{\pm} = b \pm \sqrt{b^2 - 4a}; \quad a < 0: \quad \lambda_+ > 0 > \lambda_-.. \quad (4.486a–c)
```

在排斥子 (4.486b) 的情况下，一个特征值为正 (4.486c)，导致不稳定。

在吸引子 (4.487a) 的情况下，两个特征值具有正 (4.487b) [负 (4.487c)] 实部，对应放大（阻尼）导致不稳定（稳定）：

```
a > 0: \quad \text{Re}(\lambda_{\pm}) \begin{cases} > 0 & \text{if} \quad b > 0, \\ < 0 & \text{if} \quad b < 0. \end{cases} \quad (4.487a-c)
```

结果 (4.487b) [(4.487c)] 源自 (4.488a-c) [(4.488d-f)]：

```
b > 0: \quad \text{Re}(\lambda_{\pm}) = \begin{cases} \text{Re}\left\{b \pm i |4a - b^2|^{1/2}\right\} = b > 0 & \text{if} \quad b^2 < 4a, \\ b \pm |b^2 - 4a|^{1/2} > 0 & \text{if} \quad b^2 > 4a; \end{cases} \quad (4.488a-c)
```

```
b < 0: \quad \text{Re}(\lambda_{\pm}) = \begin{cases} \text{Re}\left\{b \pm i |4a - b^2|^{1/2}\right\} = b < 0 & \text{if} \quad b^2 < 4a, \\ b \pm |b^2 - 4a|^{1/2} < 0 & \text{if} \quad b^2 > 4a. \end{cases} \quad (4.488d-f)
```

因此，由连续可微函数指定的非线性二阶微分方程 (4.484b)（问题 151）为：(i) 对于排斥子始终不稳定 (4.486b, c)；(ii) 对于吸引子 (4.487a)，在放大（阻尼）情况下不稳定 (4.487b) [稳定 (4.487c)]。动力系统的另一个方面是有限平面（子节 4.9.5–4.9.6）或无穷远处（子节 4.9.5–4.9.8）奇点的存在。

## 4.9.5 奇点或平衡点的指标

考虑一个孤立的奇点或平衡点 (4.489a)，在其周围画一个圆 (4.489b, c) [图 4.33a]，该圆不包含任何其他奇点或平衡点：

```
z_0 = x_0 + iy_0, \quad z = x + iy: \quad z - z_0 = re^{i\theta}; \quad (4.489a-c)
```

在圆 (4.489c) 的每一点上，画可微积分曲线 (4.490a) 的切向量 (4.490b)：

```
\{ \dot{x}, \dot{y} \} = u, v(x, y) \in C^1(|R^2): \quad u + iv = we^{i\alpha}. \quad (4.490a, b)
```

