
单位为 mol/升。目前为止的单位如下：

area * speed * concentration\(^2\)
\(\AA^2 \left( \frac{m}{sec} \right) \left( \frac{mol}{liter} \right)^2\)

反应速率的典型单位为 \(\frac{mol}{liter \cdot sec}\)。因此我们需要消去纳米和米，并将摩尔的指数从二降为一。并且请回顾：

\(\AA^2 \left( \frac{1nm}{10\AA} \right)^2 \left( \frac{1m}{10^9nm} \right)^2 \left( \frac{m}{sec} \right) \left( \frac{100cm}{m} \right)^3 \left( \frac{100cm^3}{1000cm^3} \right) \left( \frac{1liter}{mol} \right) \left( 6.02 \times 10^{23} \right) \left( \frac{mol^2}{liter^2} \right)\)
\(\left( \frac{100^3 \times 6.02 \times 10^{23}}{10^2 \times 10^{18} \times 1000} \right) \left( \frac{\AA^2 \cdot nm^2 \cdot m^3 \cdot liter}{\AA^2 \cdot nm^2 \cdot sec \cdot m^3 \cdot cm^3 \cdot mol} \right) \left( \frac{mol^2}{liter^2} \right)\)
\(\left( \frac{6.02 \times 10^{29}}{10^{21}} \right) \left( \frac{mol}{liter \cdot sec} \right)\)
\(\left( 6.02 \times 10^6 \right) \left( \frac{mol}{liter \cdot sec} \right)\)

我们可以核对一下：

\(\left( \frac{100^3 \times 6.02 \times 10^{23}}{10^2 \times 10^{18} \times 1000} \right) \left( \frac{\AA^2 \cdot nm^2 \cdot m^3 \cdot liter}{\AA^2 \cdot nm^2 \cdot sec \cdot m^3 \cdot cm^3 \cdot mol} \right) \left( \frac{mol^2}{liter^2} \right)\)
\(\frac{6.02 \times 10^6 mol}{liter \cdot sec}\)

因此，我们可以将所有参数以其“自然单位”代入数学表达式，乘以 \(6.02 \times 10^6\)，结果将以摩尔每升每秒为单位。

- da = .96;
- db = 1.12;
- R = 8.314;
- T = 773;
- ma = 3.2 10^-2;
- mb = 2.8 10^-2;

```
μ = ma * mb/(ma + mb);
R = 8.314;
R1 = 0.08205;
PO2 = 0.2;
PN2 = 0.8;
(6.02) (π) () (PO2/R1 / T)
(PN2/R1/T)
851733.mol
liter
sec
```

在这种情况下，每秒每升约有 852,000 摩尔，并且如果每次碰撞都导致反应，这将是一个非常大的反应速率。让我们看看原因。如果气体是理想的，那么在这个温度下，一升气体大约为 0.016 摩尔：

```
P = 1 atm;
V = 1L;
R1 = 0.08205((Latm)/(molK));
T = 773K;
PV
R1T
(P
R1T)/( 851732.7mol
L sec )
*10^9 nsec/ sec
```

```
0.0157667mol
1.8511371623804126 × 10^-8 sec
18.5114nsec
```

以每秒每升 8.52 × 10^5 摩尔的恒定速率，500°C（773K）下的一升空气将在不到 19 纳秒内完全转化为 NO。这显然是错误的。为什么？

之所以错误，是因为它没有考虑碰撞的能量学。当气体的平均温度为 773K 时，有些分子处于较低“温度”，而有些分子处于“高温”。但是，我们不认为分子具有温度；它们具有速度和能量。事实上，麦克斯韦-玻尔兹曼分布描述了此类分子在任何给定温度下的能量分布。让我们现在来看一下。用三维标量速度表示，对于总数为 \(N_0\) 的分子集合，速度在 v 到 v + dv 之间的分子比例 \(\frac{dN}{N_o}\) 为：

```
\frac{dN}{N_o} = \left( \frac{m}{2\pi k_B T} \right)^{3/2} 4\pi v^2 \text{Exp} \left[ - \frac{mv^2}{2k_B T} \right] dv
```

这里 \(k_B\) 是玻尔兹曼常数，其大小等于焦耳中的气体常数除以阿伏伽德罗常数。我们可以将此分布绘制为速度的函数，并在不同温度下绘制。

```
f[v_-, T_-] := [ (m / 2 pi kB T) ^ {3/2} 4 pi v^2 Exp [ - m v^2 / 2 kB T ] ]
kB = 1.38 10^-23; (* Joule/K *)
m = .028 / (6.02 10^23); (* kg / molecule *)
Table[Plot[ f[v, T], {v, 0, 2500}, PlotRange -> All,
PlotStyle -> Hue[T/500]], {T, {300, 500, 700, 900}}];
Show[%,
AxesLabel ->
{"v,(m/s)", "probability density, (s/m)"}]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_602_0.png)

我们可以看到，随着温度参数的增加，（蓝色到淡紫色 - 印刷版中从半深灰到中灰），分布的宽度增加，最大值转移到更高的速度。我们可以通过变量变换将分布改写为能量形式。我们通过观察动能等于 \(\frac{mv^2}{2}\) 来做到这一点。我们需要找到导数 \(\partial_{KE}v\)，然后在分布函数中进行替换：

```
v = \left( \frac{2KE}{m} \right)^{\frac{1}{2}}
```

```
\sqrt{2} \sqrt{\frac{KE}{m}}
```

∂KEv//PowerExpand

```
\frac{1}{\sqrt{2}\sqrt{KE}\sqrt{m}}
```

因此 \(\partial_{KE}v = \frac{1}{\sqrt{2}\sqrt{KE}\sqrt{m}}\partial E\)，并且通过变量变换我们有：

```
\left( \frac{M}{2\pi RT} \right)^{3/2} 4\pi \frac{2KE}{M} \text{Exp} \left[ - \frac{Mv^2}{2RT} \right] \frac{1}{\sqrt{2}\sqrt{KE}\sqrt{m}} dE
```

我们可以将其展开并简化为：

```
\frac{e n M}{2 e^{-m RT} \sqrt{\pi n}}
```

```
\left( \frac{M}{2\pi RT} \right)^{3/2} 4\pi \frac{2KE}{M} \text{Exp} \left[ - \frac{Mv^2}{2RT} \right] \frac{1}{\sqrt{2}\sqrt{KE}\sqrt{m}} dE
```

```
\frac{2 dE e^{- \frac{Mv^2}{2RT}} \sqrt{KE} \left( \frac{M}{RT} \right)^{3/2}}{\sqrt{m} M \sqrt{\pi}}
```

```
\frac{2 e^{- \frac{KE M}{m RT}} \sqrt{KE} \text{PowerExpand} \left[ M^{-3/2} \left( \frac{M}{RT} \right)^{3/2} \right]}{\sqrt{\pi}}
```

KEM

$$\frac{2e}{mRT} \sqrt{\frac{KE}{\pi R^{3/2} T^{3/2}}}$$

现在，我们将分布作为能量的函数进行绘图，并将每分子质量转换为每摩尔质量后，我们得到：

```
fE[KE_, T_] := \frac{2}{\sqrt{\pi R^{3/2} T^{3/2}}} \sqrt{KE} \text{Exp} \left[ - \frac{KE}{N_{Av} k_b T} \right]
```

```
k_b = 1.38 10^-23; (* Joule/K *)
m = .028 / (6.02 10^23); (* kg / molecule *)
N_Av = 6.02 10^23;
R = N_Av k_b;
```

```
Table[Plot[fE[KE, T], {KE, 0, 100000],
PlotRange -> All, PlotStyle -> Hue[T/350]],
(T, {200, 400, 600, 1000, 1200}]];
Show[%,
AxesLabel ->
{"E(Joule)", "probability density 1/E (Joule)^-1"},
Epilog -> Line[{{85000, 0}, {85000, 10^-4}}]]]
```

```
Table[Plot[fE[KE, T], {KE, 80000, 100000],
PlotRange -> All, PlotStyle -> Hue[T/350]],
(T, {200, 400, 600, 1000, 1200}]];
Show[%,
AxesLabel ->
{"E(Joule)", "probability density 1/E (Joule)^-1"},
Epilog -> Line[{{85000, 0}, {85000, 10^-7}}]]]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_605_0.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_605_1.png)

我们将图表绘制到 100,000 焦耳，这大约相当于每摩尔 25 千卡。我们注意到，随着温度参数的增加，分布变宽，并且最大值的偏移远不如速度分布中那么明显。分布的宽度表明，在较高温度下具有更高能量的分子更多。垂直线标记在 85,000 焦耳，即 85 千焦。虽然函数在该区域看起来为零，但实际上并非如此。它们表明，对于活化能较高的反应，具有足够能量的分子的概率很小。这说明了催化剂为什么如此重要。通过降低反应的活化能，它们增加了具有足够能量发生反应的分子数量，尽管实际效果比这所暗示的更复杂。

那么，回到反应速率和反应速率常数，基于麦克斯韦-玻尔兹曼分布以及反应发生需要碰撞的要求，我们有理由将碰撞频率与速率常数的阿伦尼乌斯表达式及其对温度的指数依赖结合起来。气相反应物 A 和 B 之间气相反应的整体速率表达式则变为：

rt = \left( 6.02 10^5 \right) \left( \pi \frac{(da + db)^2}{4} \right) \left( \sqrt{\frac{8RT}{\pi \mu}} \right) \text{Exp} \left[ \frac{-1000 Ea}{R T} \right] \left( \frac{PO2}{R1 T} \right) \left( \frac{PN2}{R1 T} \right) \left( \frac{mol}{L sec} \right)

其中速率常数为：

\left( 6.02 10^5 \right) \left( \pi \frac{(da + db)^2}{4} \right) \left( \sqrt{\frac{8RT}{\pi \mu}} \right) \text{Exp} \left[ \frac{-1000 Ea}{R T} \right]

在这个模型中，A-因子不仅仅是一个经验常数，它是从动力学理论中根本推导出来的。我们可以按如下方式评估给定温度和压力下速率常数和反应速率的大小，活化能为每摩尔 85 千焦耳：

```
da = .96;
db = 1.12;
R = 8.314;
T = 600;
ma = 3.2 10^-2;
mb = 2.8 10^-2;
\mu = ma * mb/(ma + mb);
R = 8.314;
R1 = 0.08205;
PO2 = 0.2;
PN2 = 0.8;
Ea = 85;
```

```
Print["The magnitude of the rate constant is"]
```

6.02 \times 10^5 \left( \frac{\pi (da + db)^2}{4} \right) \sqrt{\frac{8RT}{\pi \mu}} \exp \left( - \frac{1000 Ea}{RT} \right)

```
(* rate constant *)
```

```
Print["The magnitude of the rate is"]
```

rt = 6.02 \times 10^5 \left( \frac{\pi (da + db)^2}{4} \right) \sqrt{\frac{8RT}{\pi \mu}} \exp \left( - \frac{1000 Ea}{RT} \right) \left( \frac{PO2}{R1 T} \right) \left( \frac{PN2}{R1 T} \right)
