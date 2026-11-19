

提供直径约0.5微米的微小液滴，活化剂与空气中的氧气结合，引发单体转化为聚合物。当基底在喷枪下移动时，聚合物液滴撞击并凝固在固体基底上，在表面形成固体薄膜，该薄膜在添加到聚合物中的活化剂作用下迅速固化，活化剂进一步交联聚合物。活化剂的体积和质量与聚合物的体积和质量相比，在本分析水平上足够小，可以忽略不计。此外，固化过程的速率将被视为瞬时。

喷嘴末端有一个圆形面积的孔口，\( A_o \)。所有聚合物和活化剂都必须通过该孔口面积。单位时间单位面积内通过该区域的质量流量称为 \( flux \)。离开孔口后，喷雾区域扩展为基底上方的锥形区域。静止基底上的喷雾区域近似为圆形。圆形撞击区域的半径与喷嘴和基底之间的距离 L 相关。假设实验表明，撞击该区域的质量是均匀的，即处处相同。基底的宽度等于撞击区域的直径，因此如果以恒定速度在喷嘴下移动，它将被均匀涂覆，不考虑端部效应。

根据此描述，我们应该能够预测聚合物涂层厚度作为输送速率和基底速度的函数。假设单体和活化剂的密度相等。喷嘴周围的总质量平衡为：

```
\frac{dm[t]}{dt} = \dot{m}_{in} - \dot{m}_{out}
```

显然，喷嘴内不应有净积聚，这意味着它几乎总是在稳态下运行。事实上，此类喷雾器的设计标准是具有近乎瞬时的启动和关闭时间。因此，我们可以说入口质量流量必须等于出口质量流量。

```
\dot{m}_{in} = \dot{m}_{out}
```

喷枪入口的质量流量由单体和活化剂的质量流量之和给出。两种液体的密度近乎相同，单体的体积流量是活化剂流量的五倍。因此，孔口处的质量流出量为常数：

```
\dot{m}_{out} = \rho_{monomer} * q_{monomer}
```

当

```
\rho_{activator} * q_{activator} \rightarrow small
```

则

```
\dot{m}_{out} \sim \rho_{monomer}q_{monomer} = \dot{m}_{o}
```

孔口处的质量通量 J<sub>o</sub> 是质量流出量除以孔口面积，\frac{\dot{m}_{out}}{A<sub>o</sub>}。由于喷雾以直圆锥形式扩散，基底处的质量通量 J<sub>s</sub> 小于孔口处的通量，并且作用在更大的面积 \( A_s \) 上。要解决我们的问题，必须知道这一点。按定义，通量与面积的乘积为质量流量。根据质量守恒，流向基底的质量流量必须与孔口处的质量流量相同。因此，我们可以按以下步骤进行：

\(\dot{m}_s = \dot{m}_o\)
\(J_o A_o = J_s A_s\)
\(J_s \frac{A_s}{A_o} = J_o\)

让我们回顾一下已知条件。我们知道喷嘴处的质量流出量，并且可以根据孔口面积 \( A_o \)、到基底的距离 L 以及喷雾离开喷嘴所成的角度 alpha 来计算撞击面积。因此，下一步必须用 alpha、L 和 \( A_o \) 来表示撞击面积。

![](img/569f825c09fd7a09537e25a7bcf35cf2_214_0.png)

从该几何图中我们可以看到，孔口半径为 r，它通过 alpha 的正切与 l 相关。同样，撞击区域的半径 R 也通过 alpha 的正切与 (l + L) 相关（tan \(\alpha = \frac{r}{l}\)）。距离 l 未知。它对应于喷雾器内三角形的顶点。我们可以用已知的 alpha 和 r 来求解它。然后，我们可以将两个比率设为相等，并用 L 表示来求解 R。

```
Clear[R, L, l, r, l, \alpha]
Solve[{l == Tan[\alpha], l == \frac{R}{(L+l)}, {l, R}}]
```

```
({l -> r Cot[α], R -> r + L Tan[α]})
```

基底处的撞击面积 $A_s$ 为 $\pi R^2$，因此基底处的撞击通量为：

```
$A_o = \pi(r + L \tan[\alpha])^2$;
$J_o = \frac{\dot{m}_{out}}{A_o}$
$J_o = \frac{\dot{m}_{out}}{(\pi(r + L \tan[\alpha])^2)}$
```

分析的下一部分是求解基底在以 $v_z$ 速度在喷嘴下移动时，在给定 $J_o$ 的情况下聚合物在基底上的质量积聚。如果基底不移动，质量将积聚在圆形撞击区域上。对于刚性固体聚合物，我们将开始生长一个圆形截面且厚度增加的沉积层。随着沉积层远离基底生长，L 将减小，因此圆形沉积区域也会减小。我们可以想象，我们将生长一个大致呈圆锥台形，最终呈圆锥形的沉积层。如果我们允许沉积进行一段时间 $\tau$，使厚度增长到 $\delta$，然后将基底移动距离 2R，再沉积一段时间 $\tau$，并继续这种分步过程，我们将得到一系列厚度近乎均匀的圆形沉积层。圆形沉积层之间还会有近乎未覆盖的区域。这将是一个半连续过程。如果 $\tau$ 变得非常短，该过程将开始趋近于连续过程，尤其是如果我们每次只移动基底 2R 的某个分数时。

![](img/569f825c09fd7a09537e25a7bcf35cf2_215_0.png)

冷却周期 = 2R   冷却时间 = tau

![](img/569f825c09fd7a09537e25a7bcf35cf2_215_1.png)

冷却周期 ~R   冷却时间 = tau

![](img/569f825c09fd7a09537e25a7bcf35cf2_215_2.png)

连续冷却

在连续过程中，我们通过以连续速度移动来使 \(\tau\) 缩小到很小的值。现在在喷嘴下花费的时间仅为 \(\tau = 2R/v_z\)，即喷雾器下的“驻留时间”。通过这种平移，圆形喷雾区域变成近乎矩形，除了边缘之外。我们可以用通常的方式为聚合物写出质量平衡，选择喷雾区域和生长中的聚合物薄膜作为控制体：

```
\(\frac{dm[t]}{dt} = \dot{m}_{in}\)

\(\frac{d [\rho_{polymer} V[t]_{deposit}]}{dt} = \dot{m}_{in}\)

\(\frac{d [\rho_{polymer} A[t]_{deposit} \delta[t]]}{dt} = \dot{m}_{in}\)

\(\frac{d [w[z[t]] \delta[t]]}{dt} = \frac{\dot{m}_{in}}{\rho_{polymer}}\)
```

此时，我们可以认识到 w 与 R 相关，并将其代入：

```
w = 2R
```

```
\(\frac{d [z[t] \delta[t]]}{dt} = \frac{\dot{m}_{in}}{2 R \rho_{polymer}}\)
```

但是 R 与距离 L、角度 \(\alpha\) 以及孔口尺寸 r 相关。

```
2 R = 2 (r + L Tan[\alpha])
```

这引出了以下方程

```
\(\frac{d [z[t] \delta[t]]}{dt} = \frac{\dot{m}_{in}}{2(r + L \text{Tan}[\alpha]) \rho_{polymer}}\)
```

对左侧应用链式法则，我们得到：

```
\(\delta[t] \frac{dz[t]}{dt} + z[t] \frac{d\delta[t]}{dt} = \frac{\dot{m}_{in}}{2(r + L \text{Tan}[\alpha]) \rho_{polymer}}\)
```

如果基底以固定速度平移，我们可以说 z[t]，即基底在任意时间的位置，只是时间的线性函数：

```
z[t] = v_z t + c
```

z[0] = c = z_o

这留给我们这个方程，以求解厚度作为时间的函数。通过重新排列，我们可以看到这是一个非线性微分方程，必须相应地处理它：

\(\delta[t] v_z + (v_z t + z_o) \frac{d\delta[t]}{dt} = \frac{\dot{m}_{in}}{2(r + L Tan[\alpha])\rho_{polymer}}\)
\((v_z t + z_o) \frac{d\delta[t]}{dt} = \frac{\dot{m}_{in}}{2(r + L Tan[\alpha])\rho_{polymer}} - \delta[t] v_z\)
\(\frac{d\delta[t]}{\left( \frac{\dot{m}_{in}}{2(r + L Tan[\alpha])\rho_{polymer}} - \delta[t]v_z \right)} = \frac{dt}{(v_z t + z_o)}\)

\(\frac{dx}{(c1 - bx)} = \frac{dt}{(at + z_o)}\)

这表明方程是可分离的，且两边的形式表明原函数将涉及对数函数。对这两边进行不定积分可得：

```
DSolve[{ {(v_z t + z_o) \partial_t \delta[t] == K - \delta[t]v_z, \delta[0] == 0 } },
\delta[t], t]
```

\(\left\{ \left\{ \delta[t] \rightarrow \frac{Kt}{t + z_o} \right\} \right\}\)

因此，涂层厚度与喷嘴处的质量流量成正比，与基底在喷嘴下移动的速度成反比。当基底初始位置为 z_o = 0 时，我们有：

\(\delta = \frac{K}{v_z} = \frac{\dot{m}_{in}}{2v_z(r + L Tan[\alpha])\rho_{polymer}}\)

这个问题归结为仅两个项。我们应该检查维度。

\(length = \frac{\left( \frac{mass}{time} \right)}{\left( \frac{length}{time} \right) (length) \left( \frac{mass}{length^3} \right)}\)

