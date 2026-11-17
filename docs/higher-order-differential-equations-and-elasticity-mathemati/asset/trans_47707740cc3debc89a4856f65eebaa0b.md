

涉及一次（两次）分部积分，因此有一个（两个）负号，即相当于一个负号（正号）。在板厚与横向挠度 $\zeta - h$ 可比的中间情况下，强线性弯曲由 (6.529a) 的组合 (6.529b) 指定：(i) 各向异性面内应力 (6.528b)；和 (ii) 各向同性板的弱线性弯曲 (6.528a)。将 (i) 从各向同性扩展到各向异性和正交各向异性板（子节 6.8.3–6.8.11）是在继续考虑（子节 6.8.17–6.8.20）板的屈曲或弹性失稳之前进行的。扩展很重要，因为：(i) 各向同性板例如对应于无加筋的恒定厚度均质板（图 6.26a）；(ii) 板可能在一个方向上有加筋（图 6.26b），例如

![](img/04d3e1c1ff59f4b3da2fbddfb62f9081_276_0.png)

![](img/04d3e1c1ff59f4b3da2fbddfb62f9081_276_1.png)

![](img/04d3e1c1ff59f4b3da2fbddfb62f9081_276_2.png)

图 6.26 以矩形板（图 6.24c）为例，它可以是：(a) 各向同性，如果在所有方向上具有相同的性质；(b) 等正交加筋或 (c) 不等正交加筋的存在会产生一种特定的各向异性，称为正交各向异性，因为存在正交对称平面，如正交晶系晶体。

圆柱体中的环向**框架**；(iii) 更常见的是，机身中除了框架外还有正交加筋（图 6.26c），如**纵梁**；(iv) 与机身蒙皮类似，**机翼蒙皮**也可能以**纵梁**和**肋**的形式具有正交加筋。所有这些都会导致各向异性板；另一种情况是**复合板**，由多层不同方向的纤维粘合而成。对各向异性弹性材料（子节 6.8.7–6.8.16）的考虑从连续可变介质的基本方程（子节 6.8.2–6.8.6）开始。

### 6.8.3 惯性、体力和表面力

考虑（图 6.27）一个三维区域 $L$，其中：(i) **质量**元素 $dm$ 具有**速度** (6.535a)，等于位移向量的时间导数；(ii) 内部 $L-\partial L$ 受到单位体积 $dV$ 上密度为 $F$ 的**力**的作用；(iii) 边界 $\partial L$ 也受到单位面积 $dA$ 上密度或**应力向量** $T$ 的力的作用。(i) 惯性、(ii) 体力和 (iii) 表面力的平衡由 (6.535b) 指定：

$$v \equiv \frac{du}{dt}; \qquad \frac{d}{dt} \left[ \int_L v \, dm \right] = \int_{L-\partial L} f \, dV + \int_{\partial L} T \, dA. \qquad (6.535a, b)$$

![](img/04d3e1c1ff59f4b3da2fbddfb62f9081_277_0.png)

**图 6.27** 梁（图 6.1–6.7）和杆（图 6.8–6.10）[膜（图 6.11–6.18）和板（图 6.19–6.26）] 是一（二）维弹性体的特殊情况，其性质可以在三维域 $L$ 中考虑，该域具有体积元素 $dV$ 和带有单位外法向量 $N$ 及面积元素 $dS = N \, dS$ 的闭合规则边界 $\partial L$。对于固体和流体，体力 $F$ 和表面力或应力 $T$ 都与质量元素 $dm$ 以速度 $v$ 运动相关的惯性力平衡。

力的积分形式平衡 (6.535b) 可以通过将 (6.535b) 右侧最后一个表面积分转换为体积积分，重新表述为微分形式；转换为索引表示法（参见 III.91–III.95b），应力向量通过 (6.536a) 应力张量与单位外法向量相关，因此 (6.535b) 右侧的最后一项变为 (6.536b)：

$$T_i = T_{ij} N_j; \int_{\partial \mathcal{L}} T_i dA = \int_{\partial \mathcal{L}} T_{ij} N_j dA = \int_{\partial \mathcal{L}} T_{ij} dA_j = \int_{\mathcal{L}} (\partial_j T_{ij}) dV, \quad (6.536a-d)$$

其中引入了面积元素 (6.536c) 并应用了散度定理 (III.94.1a–d) ≡ (6.536d)。将 (6.536d) 代入 (6.535b) 得到体积积分 (6.537b)：

$$\rho \equiv \frac{dm}{dV}; \int_{\mathcal{L}} \left[ \frac{d}{dt} (\rho v_i) - f_i - \partial_j T_{ij} \right] dV = 0, \quad (6.537a, b)$$

其中引入了质量密度 (6.537a) 或单位体积质量。由于 (6.537b) 对任意体积都成立，因此得出（问题 277）动量方程 (6.538)，陈述以下各项之间的平衡：(i) 等于线性动量时间导数的惯性力，线性动量等于速度乘以质量密度；(ii) 单位体积力；(iii) 应力张量的散度：

$$\frac{d}{dt} (\rho v_i) = f_i + \partial_j T_{ij}. \quad (6.538)$$

如果质量密度与时间无关 (6.539a)，则平衡体力和表面应力的惯性力为 (6.539b) 质量密度与加速度 (6.539c) 的乘积：

$$\frac{d\rho}{dt} = 0; \quad f_i + \partial_j T_{ij} = \rho \frac{dv_i}{dt} = \rho a_i, \quad a_i \equiv \frac{dv_i}{dt}, \quad (6.539a-d)$$

定义 (6.539d) 为速度对时间的导数。特别是，（问题 278）在无应力 (6.540a) 且质量密度与时间无关 (6.540b) 的情况下，得出牛顿 (1686) 定律，陈述单位体积力 (6.540c) 平衡质量密度与加速度的乘积：

$$T_{ij} = 0 = \frac{d\rho}{dt}; \quad f_i = \rho a_i. \quad (6.540a-c)$$

质量密度随时间变化的一般情况 (6.538)，还包括表面应力和体力，将在后续内容中保留，例如下一节在考虑力矩平衡（子节 6.8.4）时。

### 6.8.4 力矩平衡和应力对称性

力 F 的力矩 M 定义为 (6.541a) 位置向量的外积：

$$M = x \wedge f \Leftrightarrow M_i = e_{ijk} x_j f_k, \quad (6.541a, b)$$

或者等价地通过 (6.541b) 在索引表示法中涉及三维或三索引置换符号 (III.51.82a–c) \(\equiv\) (6.542a–c)：

$$e_{ijk} = \begin{cases} +1 & \text{if } (i,j,k) \text{ is an even permutation of } (1,2,3), \\ -1 & \text{if } (i,j,k) \text{ is an odd permutation of } (1,2,3), \\ 0 & \text{if any pair of indices } i,j,k=1,2,3 \text{ is repeated.} \end{cases} \quad (6.542a-c)$$

将 (6.541b) 应用于 (6.538) 得到积分形式的力矩平衡 (6.543)：

$$\int_L e_{ijk} x_j \left[ \frac{d}{dt}(\rho v_k) - f_k \right] dV = \int_{\partial L} e_{ijk} x_j T_k dA; \quad (6.543)$$

微分形式的力矩平衡通过在使用 (6.536a) 后对 (6.543) 右侧应用散度定理 (III.94.1a–d) 得到，导致：

$$\int_{\partial L} e_{ijk} x_j T_k dA = \int_{\partial L} e_{ijk} x_j T_k N dA = \int_{\partial L} e_{ijk} x_j T_k dA = \int_L \partial (e_{ijk} x_j T_k) dV. \quad (6.544)$$

将 (6.544) 代入 (6.543) 得到体积积分：

$$0 = \int_L e_{ijk} \left\{ x_j \left[ \frac{\partial}{\partial t}(\rho v_k) - f_k \right] - \partial (x_j T_k) \right\} dV, \quad (6.545)$$

其中置换符号 (6.542a–c) 不求导，因为其分量是常数。由于 (6.545) 对任意体积有效，被积函数必须为零，导致 (6.546a)：

$$e_{ijk} T_k (\partial x_j) = e_{ijk} x_j \left[ \frac{\partial}{\partial t}(\rho v_k) - f_k - \partial T_k \right] = 0, \quad (6.546a, b)$$

其中右侧为零 (6.546b)，由力平衡 (6.538) 得出。位置向量的交叉导数等于 (6.547a, b) 单位矩阵 (6.305a, b)：

$$\frac{\partial x_k}{\partial x_j} = \delta_{kj} = \begin{cases} 1 & \text{if } k=j, \\ 0 & \text{if } k \neq j. \end{cases} \quad (6.547a, b)$$

因此 (6.546a) \(\equiv\) (6.548a)：

$$0 = e_{ijk} T_{ik} (\partial_k x_j) = e_{ijk} T_{ik} \delta_{kj} = e_{ijk} T_{ij} \Rightarrow T_{ij} = T_{ji}, \quad (6.548a, b)$$

证明应力张量是对称的 (6.548b)，因为置换符号 (6.542a–c) 是反对称的。正式证明如下：

$$0 = 2 e_{ijk} T_{ij} = (e_{ijk} - e_{ikj}) T_{ij} = e_{ijk} (T_{ij} - T_{ji}), \quad (6.549a-e)$$

其中：(i) 在 (6.549a) 中使用了置换符号 (6.542a–c) 的反对称性；(ii) 表示对 i, j = 1, 2, 3 求和的哑指数 (j, k) 可以在 (6.549b) 的第二项中互换；(iii) 从 (6.549c) 得出 (6.548b)。已证明（问题 279）惯性力和体力以及表面应力 (6.538) 的力矩平衡 (6.543; 6.541b) 意味着应力张量是对称的 (6.548b)，与二维特殊情况（子节 II.4.2.1 和图 II.4.5）一致。力平衡（子节 6.8.3）和力矩平衡（子节 6.8.4）之后是位移所做的功（子节 6.8.5）。

### 6.8.5 动能和变形功

图 6.27 中物体的位移 \(\delta u_i\) 对应于 (6.538) 的体力和表面力所做的功 (6.550)：

$$\delta W = \int_L f_i \delta u_i dV + \int_{\partial L} T_i \delta u_i dA. \quad (6.550)$$

将 (6.550) 右侧第二项中的应力向量替换为应力张量 (6.536a) 得到 (6.551a)：

$$\int_{\partial L} T_i \delta u_i dA = \int_{\partial L} T_{ij} \delta u_i N_j dA = \int_{\partial L} T_{ij} \delta u_i N_j dA = \int_L \partial_j (T_{ij} \delta u_i) dV, \quad (6.551a, b)$$

