

```
m \cdot \left( \dot{\varphi}^2 \cdot \frac{L}{2} \cdot \cos \varphi + \dot{\varphi} \cdot \frac{L}{2} \cdot \sin \varphi \right) = Ax - k_x \cdot B \cdot \sin(\varphi) \cdot sign(\varphi \cdot \dot{\varphi}) \cdot \left( \int_0^{\xi} \dot{\varphi}^2 \cdot d\xi \right) \quad (10)
```

从方程 (9) 和 (10) 积分后，得到 (11, 12)：

```
\ddot{\varphi} = \frac{1}{J_A} \cdot \left[ M(t, \varphi, \dot{\varphi}) - c \cdot \varphi - k_x \cdot B \cdot sign(\varphi) \cdot \dot{\varphi}^2 \cdot \frac{L^4}{4} \right] . \quad (11)
```

```
Ax = m \cdot \left( \dot{\varphi}^2 \cdot \frac{L}{2} \cdot \cos(\varphi) + \frac{1}{J_A} \cdot \left[ M(t, \varphi, \dot{\varphi}) - c \cdot \varphi - k_x \cdot B \cdot sign(\varphi) \cdot \dot{\varphi}^2 \cdot \frac{L^4}{4} \right] \cdot \frac{L}{2} \cdot \sin(\varphi) \right) + \quad (12)
+k_x \cdot B \cdot \sin(\varphi) \cdot sign(\varphi \cdot \dot{\varphi}) \cdot \dot{\varphi}^2 \cdot \frac{L^2}{3} .
```

优化准则（全冲量）为：

```
K = \int_0^{\tau} \left( m \cdot \left\{ \dot{\varphi}^2 \cdot \frac{L}{2} \cdot \cos(\varphi) + \frac{1}{J_A} \cdot \left[ M(t, \varphi, \dot{\varphi}) - c \cdot \varphi - k_x \cdot B \cdot sign(\varphi) \cdot \dot{\varphi}^2 \cdot \frac{L^4}{4} \right] \cdot \frac{L}{2} \cdot \sin(\varphi) \right\} + \quad (13)
+k_x \cdot B \cdot \sin(\varphi) \cdot sign(\varphi \cdot \dot{\varphi}) \cdot \dot{\varphi}^2 \cdot \frac{L^2}{3} \right) \cdot dt,
```

方程 (13) 将用于求解优化问题。

## 3.1 优化任务

使用庞特里亚金最大原理求解具有一自由度系统（11）的最优控制问题包括以下步骤 [8 - 13]：

- 1. 优化准则的制定 (13)：

```
K = \int_0^{\tau} Ax \cdot dt .
```

- 2. 将方程 (9) 和方程 (13) 转换为含新变量 \(\varphi_0\)、\(\varphi_1\) 和 \(\varphi_2\)（相位坐标）的三个一阶方程：

```
\varphi_0 = (-1) \cdot \left[ m \cdot \left[ \varphi_2^2 \cdot \frac{L}{2} \cdot \cos(\varphi_1) + \frac{1}{J_A} \cdot \left[ M(t, \varphi_1, \varphi_2) - c \cdot \varphi_1 - k_x \cdot B \cdot sign(\varphi_2) \cdot \varphi_2^2 \cdot \frac{L^4}{4} \right] \cdot \frac{L}{2} \cdot \sin(\varphi_1) \right] + \quad (14)
+k_x \cdot B \cdot \sin(\varphi_1) \cdot sign(\varphi_1 \cdot \varphi_2) \cdot \varphi_2^2 \cdot \frac{L^2}{3} , \right]
\dot{\varphi}_1 = \varphi_2 ;
\dot{\varphi}_2 = \frac{1}{J_A} \cdot \left[ M(t, \varphi_1, \varphi_2) - c \cdot \varphi_1 - k_x \cdot B \cdot sign(\varphi_2) \cdot \varphi_2^2 \cdot \frac{L^4}{4} \right]
```

根据庞特里亚金最大原理的程序，哈密顿量 (H) 为 [9-12]：

```
H = \psi_0 \cdot (-1) \cdot \left[ m \cdot \varphi_2^2 \cdot \frac{L}{2} \cdot \cos(\varphi_1) + \frac{1}{J_A} \cdot \left[ M(t, \varphi_1, \varphi_2) - c \cdot \varphi_1 - k_x \cdot B \cdot sign(\varphi_2) \cdot \varphi_2^2 \cdot \frac{L^4}{4} \right] \cdot \frac{L}{2} \cdot \sin(\varphi_1) + k_x \cdot B \cdot \sin(\varphi_1) \cdot sign(\varphi_1 \cdot \varphi_2) \cdot \varphi_2^2 \cdot \frac{L^2}{3} \right] + \psi_1 \cdot \varphi_2 + \psi_2 \cdot \frac{1}{J_A} \cdot \left[ M(t, \varphi_1, \varphi_2) - c \cdot \varphi_1 - k_x \cdot B \cdot sign(\varphi_2) \cdot \varphi_2^2 \cdot \frac{L^4}{4} \right] .
```

此处 \( H = \psi - \Phi\)，其中 (10, 11)

```
\(\psi = \begin{cases} \psi_0 \\ \psi_1 \\ \psi_2 \end{cases} ;\)
```

```
\(\Phi = \begin{cases} \Phi_0 \\ \Phi_1 \\ \Phi_2 \end{cases} ,\)
```

\(\Phi_0, \Phi_1, \Phi_2\) - 系统方程 (14) 的右侧。

函数 \(\Phi_0, \Phi_1, \Phi_2\) 的计算遵循以下微分方程 [9 - 12]：

```
\(\dot{\Phi}_0 = \frac{\partial H}{\partial \varphi_0} ; \dot{\Phi}_1 = \frac{\partial H}{\partial \varphi_1} ; \dot{\Phi}_2 = \frac{\partial H}{\partial \varphi_2} ,\)
```

其中左侧是关于时间 t 的导数：\(\dot{\Phi}_{0,1,2} = \frac{d\Phi_{0,1,2}}{dt} .\)

从方程 (15) 和 (18) 得到用于求解函数 \(\psi_0, \psi_1, \psi_2\) 的非线性微分方程组。求解此类系统超出了本报告的范围，因为它取决于未知力矩 \( M(t, \varphi, \omega)\)。但如果激励力矩 \( M(t, \varphi, \omega)\) 不依赖于相位坐标 \(\varphi = \varphi_1, \omega = \varphi_2\)，则可从哈密顿量得出一些结论和建议：

```
M = M(t).
```

在此情况下，任意时刻两个最后向量函数 \(\psi\) 和 \(\Phi\) 的标量积（哈密顿量 H [11]）必须为最大（上确界）——在此线性 B 情况下 [8 - 12]。为获得此类最大值（上确界），控制作用 B(t) 必须在 B(t) = B_1；B(t) = B_2 的范围内，仅取决于函数 (19) 或 (20) 的符号：

```
sign \left\{ \frac{m}{J_A} \left[ k_x \cdot B \cdot sign(\varphi_2) \frac{L^2}{4} \right] \frac{1}{2} \cdot \sin(\varphi_1) + k_x \cdot B \cdot \sin(\varphi_1) \cdot sign(\varphi_1 \cdot \varphi_2) \frac{L^2}{3} \right\} \ge 0, \quad (19)
B = B_2;
```

```
sign \left\{ \frac{m}{J_A} \left[ k_x \cdot B \cdot sign(\varphi_2) \frac{L^2}{4} \right] \frac{1}{2} \cdot \sin(\varphi_1) + k_x \cdot B \cdot \sin(\varphi_1) \cdot sign(\varphi_1 \cdot \varphi_2) \frac{L^2}{3} \right\} \le 0. \quad (20)
B = B_1;
```

从不等式 (19) 和 (20) 在实际系统综合中，可推荐以下准最优控制作用 (21)：

```
B = [B_2 \cdot (0,5 - 0,5 \cdot sign(\varphi_1 - \varphi_2)) + B_1 \cdot (0,5 + 0,5 \cdot sign(\varphi_1 - \varphi_2))] ,
```

或

```
B = [B_2 \cdot (0,5 - 0,5 \cdot sign(\varphi_1 - \varphi_2)) + B_1 \cdot (0,5 + 0,5 \cdot sign(\varphi_1 - \varphi_2))]. \quad (21)
```

## 3.2 具有时谐激励和区域自适应控制的混合系统综合

在具有时谐激励力矩 M 的时域情况下为（参见方程 (9) 和 (11)）：

```
M(t) = M_0 \cdot \sin(k \cdot t).
```

建模结果如图 20 - 25 所示。所有图 20 - 25 的图形说明均在图下方给出。

![](img/0d4685a922a097ef5678003d775e0a5f_293_0.png)

图 20. 相平面中尾部角运动——角速度作为角度的函数

![](img/0d4685a922a097ef5678003d775e0a5f_294_0.png)

图 21. 尾部角加速度作为角度的函数。过渡过程结束时图形对称

![](img/0d4685a922a097ef5678003d775e0a5f_294_1.png)

图 22. 时域中尾部角加速度 \(\varepsilon = \ddot{\phi}$（参见方程 (9)）。实际上，尾部角加速度在一次振荡后达到稳态循环

![](img/0d4685a922a097ef5678003d775e0a5f_294_2.png)

图 23. 时域中的冲量 \(\Delta x(t)$（参见方程 (12)）。冲量相对于零水平不对称（不对称为负）

![](img/0d4685a922a097ef5678003d775e0a5f_295_0.png)

图 24. 冲量 Ax(t) 作为角度 φ 的函数。
冲量相对于零水平不对称（不对称为负）

```
IAx_n := \sum_n Ax_n
```

![](img/0d4685a922a097ef5678003d775e0a5f_295_1.png)

图 25. 时域中 Ax(t) 的负平均值。
枢轴对船体的推力（机器鱼运动所必需）

## 3.3 具有自适应激励和自适应区域控制的系统综合

在自适应激励情况下，力矩 M 可用作角速度的函数，形式为 [3, 4]：

```
M(t) = M_0 \cdot \operatorname{sign}(\alpha).
```

建模结果如图 26. - 31 所示。所有图 26. - 31 的图形说明均在图下方给出。

![](img/0d4685a922a097ef5678003d775e0a5f_296_0.png)

图 26. 相平面中尾部角运动——角速度作为角度的函数。由于水阻力大，过渡过程非常短。自适应激励比谐波激励更有效（参见图 20）

![](img/0d4685a922a097ef5678003d775e0a5f_296_1.png)

图 27. 尾部角加速度作为角度的函数。过渡过程结束时图形比图 22 所示图形更对称

![](img/0d4685a922a097ef5678003d775e0a5f_296_2.png)

图 28. 时域中尾部角加速度 \(\varepsilon = \ddot{\psi}$（参见方程 (9)）。通常，尾部角加速度在半次振荡后达到稳态循环

