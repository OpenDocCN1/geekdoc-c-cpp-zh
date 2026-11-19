
当然。两个隔室的体积分别为 V^I 和 V^II。每个分子都有其自身的渗透性，我们假设它们相互独立地渗透。物料衡算方程为：

```
dC_B^I/dt V^I = - P_{m,B} Am ( C_B^I - C_B^{II} )
dC_D^I/dt V^I = - P_{m,D} Am ( C_D^I - C_D^{II} )
dC_B^{II}/dt V^{II} = P_{m,B} Am ( C_B^I - C_B^{II} )
dC_D^{II}/dt V^{II} = P_{m,D} Am ( C_D^I - C_D^{II} )
```

这四个方程描述了该系统。我们可以看到，无论膜的哪一侧浓度较高，这些方程都仍然适用，因为如果它们要有效，就必须如此。浓度可以按单位体积的质量或单位体积的摩尔数表示，我们将假设为前者。如果 B 和 D 是气体，我们可以用压力来表示这些方程。在所有四个方程中，右侧只是组分的通量乘以膜的面积。隔室的体积是恒定的，因此可以将它们移到右侧：

```
dC_B^I/dt = - P_{m,B} Am ( C_B^I - C_B^{II} ) / V^I
dC_D^I/dt = - P_{m,D} Am ( C_D^I - C_D^{II} ) / V^I
dC_B^{II}/dt = P_{m,B} Am ( C_B^I - C_B^{II} ) / V^{II}
dC_D^{II}/dt = P_{m,D} Am ( C_D^I - C_D^{II} ) / V^{II}
```

这种重排提供了一个有用的时间常数；它是 PmAm/V 的比值，其量纲为时间的倒数。因此，该组的倒数是一个时间常数或特征时间。请注意，V/Am 是一个特征长度，1/Pm 是单位长度的时间，因此它们的乘积是一个时间。

我们可以解析地求解这些方程。对于渗透侧初始 B 和 D 浓度为零，而滞留侧初始 B 和 D 浓度非零的情况：

```
Clear[PmB, PmD, Am, VI, VII, CIBo, CIDo, pII, pIII, pIV]
VI = VII;
memsol =
Flatten[
Simplify[
DSolve[
{CIB'[t] == - PmB Am / VI (CIB[t] - C2B[t]),
CID'[t] == - PmD Am / VI (CID[t] - C2D[t]),
C2B'[t] == + PmB Am / VII (CIB[t] - C2B[t]),
C2D'[t] == + PmD Am / VII (CID[t] - C2D[t]),
CIB[0] == CIBo, CID[0] == CIDo,
C2B[0] == 0, C2D[0] == 0,
{CIB[t], C2B[t], CID[t], C2D[t]}, t]
]
];
CIB[t_]:=Evaluate[CIB[t]/.memsol[[1]]]
C2B[t_]:=Evaluate[C2B[t]/.memsol[[2]]]
CID[t_]:=Evaluate[CID[t]/.memsol[[3]]]
C2D[t_]:=Evaluate[C2D[t]/.memsol[[4]]]
```

```
CIBo = 1;
CIDo = 1;
PmB = 10^-4;
PmD = 10^-6;
VII = 1;
pII = Plot[C2B[t], {t, 0, VI / (PmB Am)}],
DisplayFunction -> Identity,
AxesLabel -> {t, "C1B[t]"},
PlotStyle -> Hue[0], PlotRange -> All];
pIII = Plot[C2D[t], {t, 0, VI / (PmB Am)}],
DisplayFunction -> Identity,
AxesLabel -> {t, "C1D[t]"},
PlotStyle -> Hue[0.8], PlotRange -> All];
pII2 = Plot[C2B[t], {t, 0, VI / (PmB Am)}],
DisplayFunction -> Identity,
AxesLabel -> {t, "C2B[t]"},
PlotStyle -> {Hue[0],
```

```
Dashing[{0.15, 0.05}], PlotRange -> All];
```

```
Show[GraphicsArray[{{pII, pII2}, {pIII, pIV}}]]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_477_0.png)

我们可以看到，在等于 VI / (PmB Am) 的时间段内，滞留侧 B 的浓度急剧下降，渗透侧 B 的浓度急剧上升。两侧几乎达到 B 物种的平衡，每个单元达到 0.5 浓度单位。另一种物种 D 几乎刚刚开始穿过膜传输。达到平衡需要大约 10^2 倍更长的时间。如果这种分离是可行的，膜的选择性将相当高，因为渗透侧的 D 相比 B 非常少。连续尝试这种方法将非常好，以查看系统的工作效果。

## 连续渗透

连续过程需要在滞留侧设有进料和出料，并在渗透侧至少设有出料流。我们可以在渗透侧设有额外的“扫除”流，但这对分析帮助不大。新的物理情况如下：

![](img/569f825c09fd7a09537e25a7bcf35cf2_478_0.png)

保留侧和渗透侧组分 B 和 D 的物料衡算方程变为：

```
\frac{dC_B^I V^I}{dt} = (C_{Bf}^I - C_B^I) q^I - P_{m,B} \, \text{Am} \, (C_B^I - C_B^{II})
\frac{dC_D^I V^I}{dt} = (C_{Df}^I - C_D^I) q^I - P_{m,D} \, \text{Am} \, (C_D^I - C_D^{II})
\frac{dC_B^{II} V^{II}}{dt} = -C_B^{II} q^{II} + P_{m,B} \, \text{Am} \, (C_B^I - C_B^{II})
\frac{dC_D^{II} V^{II}}{dt} = -C_D^{II} q^{II} + P_{m,D} \, \text{Am} \, (C_D^I - C_D^{II})
```

当系统在稳态下运行时，导数恒为零。我们可以将等式两边除以体积，得到：

```
0 = (C_{Bf}^I - C_B^I) \frac{q^I}{V^I} - \frac{P_{m,B} \, \text{Am}}{V^I} (C_B^I - C_B^{II})
0 = (C_{Df}^I - C_D^I) \frac{q^I}{V^I} - \frac{P_{m,D} \, \text{Am}}{V^I} (C_D^I - C_D^{II})
0 = -C_B^{II} \frac{q^{II}}{V^{II}} + \frac{P_{m,B} \, \text{Am}}{V^{II}} (C_B^I - C_B^{II})
0 = -C_D^{II} \frac{q^{II}}{V^{II}} + \frac{P_{m,D} \, \text{Am}}{V^{II}} (C_D^I - C_D^{II})
```

方程中现在有两个特征时间，第一个是停留时间 \((\frac{V}{\dot{V}})^{-1}\)，第二个是渗透时间 \(\left(\frac{P_m A_m}{V}\right)^{-1}\)。我们有四个方程、两个进口浓度、四个出口浓度、两个流速、两个渗透性和一个面积，总共 13 个变量和参数。如果我们知道 B 和 D 的两个进口浓度、它们的两个渗透性、两个体积以及膜的面积和滞留流速，那么我们手头就有其中的八个，剩下四个需要计算，如果我们测量其中一个。假设我们测量渗透流速。那么我们应该能够计算出四个出口浓度：

```
(* Clear all variable and parameter names *)
Clear[PmB, PmD, Am, VI, VII, qI, qII, CB1, CD1, CB2, CD2, solmem, CBIf]

VI = VII;
PmB = 10^-4;
PmD = 10^-6;
VII = 1;
x = 5; (* Parameter values *)
Am = 10^2;
CBIf = .1;
CDIf = 0.1;
qI = 10;
qII = qI;
```

```
(* Coupled steady state equations *)
solmem = Flatten[
Simplify[
Solve[
{ 0 == (CBIf - CB2) \frac{qI}{VI} - \frac{PmB Am}{VI}(CB1 - CB2),
0 == (CDIf - CD1) \frac{qI}{VI} - \frac{PmD Am}{VI}(CD1 - CD2),
0 == -CB2 \frac{qII}{VII} + \frac{PmB Am}{VII}(CB1 - CB2),
0 == -CD2 \frac{qII}{VII} + \frac{PmD Am}{VII}(CD1 - CD2)\bigg\},
{CB1, CD1, CB2, CD2}]
]
];
```

```
(* Extraction of solutions from solmem *)

CB1ss = NumberForm[Evaluate[CB1/.solmem], {3, 3}];
CD1ss = NumberForm[Evaluate[CD1/.solmem], {3, 3}];
CB2ss = NumberForm[Evaluate[CB2/.solmem], {3, 3}];
CD2ss = NumberForm[Evaluate[CD2/.solmem], {3, 3}];

Print["The steady state concentrations are: "]
Print[" CB1ss = ", CB1ss]
Print[" CD1ss = ", CD1ss]
Print[" CB2ss = ", CB2ss]
Print[" CD2ss = ", CD2ss]
```

稳态浓度为：
CB1ss = 0.067
CD1ss = 0.099
CB2ss = 0.033
CD2ss = 0.001

我们可能想知道该系统达到稳态需要多长时间。为此，我们必须求解刚才在稳态下考察过的同一组方程，但作为时间函数求解。我们还将在渗透侧加入一个进料流，以模拟扫除流对该系统动态的影响。渗透侧的这一流将用于持续扫除膜的下侧以清除渗透液。如果流速远大于体积，理想情况下，我们将获得接近零的渗透液浓度和最大渗透速率。此时我们仍只需考虑组分衡算。从经济角度看，如果滞留液是有价值的产品且渗透液可以稀释到非常低的浓度，使用扫除气的这种方法可能可行。我们将使用相同的数字和方程，只是 qII 将固定在单元渗透侧的进口和出口处。

```
Clear[PmB, PmD, Am, VI, VII, CIB, CID, C2B, C2D,
CIBo, CIDo, pII, pIII, pIV, r]
CB1ss = 0.067;
CD1ss = 0.099;
CB2ss = 0.033;
CD2ss = 0.001;
CIBo = 0.000001;
CIDo = 0.000001;
VI = 1;
PmB = 10^-4;
PmD = 10^-6;
VII = VI;
x = 5;
Am = 10^6;
CBIf = .1;
CDIf = 0.1;
qI = 10;
qII = 10;
n = 5;
```
