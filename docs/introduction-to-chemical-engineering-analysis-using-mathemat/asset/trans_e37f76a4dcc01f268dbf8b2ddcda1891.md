

对进行准确和精确的测量至关重要。它还使得只能使用少量的染料成为可能，这一点很重要，以便在体积方面保持稳态。最后，少量体积、高浓度的注射可以快速完成。

我们如何建模此类问题？为了进行分析，我们需要引入并熟悉两个新函数：Dirac Delta 函数和 UnitStep（或 Heaviside）函数。Dirac Delta 函数强度无限且宽度无限小——就像一束激光脉冲。我们可以想象它以如下方式产生。我们首先考虑一个相当宽的脉冲，例如下面绘制的函数：

```
f[t_] = \frac{1}{\theta \pi} \text{Exp} \left[ - \left( \frac{t}{\theta} \right)^2 \right]

\theta = 2;

Plot[Sqrt[1/(\theta \text{Pi})]Exp[-(t/\theta)^2], {t, -5, 5},

PlotRange -> All]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_297_0.png)

我们可以通过减小“时间常数”$\theta$的值来在时间上使该函数变尖锐，如下面三个图所示：

```
Clear[θ, f, a]

f[θ_, t_] := N[Sqrt[1/(π θ)] Exp[-(t/θ)^2]]
```

```
θ = {1., .5, .1};
a = Table[
 Plot[f[θ, t], {t, -2, 2},
  PlotRange -> All,
  PlotStyle -> Hue[2n + .1],
  AxesLabel -> {t, "f[t]"}
 ][[n]],
 {n, 1, Length[θ]}];
Grid[{a}]
Show[a]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_298_0.png)

随着 θ 减小且函数变尖锐，在 -∞ 到 +∞ 的范围内，该函数的更多值变为零。

```
Clear[θ, f, a]
f[θ_, t_] := N[Sqrt[1/(θ Pi)] Exp[-(t/θ)^2]]
θ = {.1, .05, .01};
a = Table[
 Plot[f[θ, t], {t, -2, 2},
  PlotRange -> All,
  PlotStyle -> Hue[2n + 1],
  AxesLabel -> {t, "f[t]"}
 ][[n]],
 {n, 1, Length[θ]}];
Grid[{a}]
Show[a]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_299_0.png)

当我们减小时间常数时，函数在 t = 0 及其附近变得更强烈。在 θ -> 0 的极限下这样做，将其转化为强度无限、持续时间无限短的脉冲。一旦我们了解更多关于其属性以及它在 Mathematica 中的实现方式，就可以使用这个 Dirac Delta 函数。

如果我们从一个简单的 Table 函数开始，我们会发现，如果我们要求在 -5 到 5 的区间内取 "i"，我们会得到这些整数的一个简单向量：

```
Clear[t, x]
Table[t, {t, -2, 2}]
```

{-2, -1, 0, 1, 2}

在相同区间上取 f[t] 会得到一个向量，其每个元素都是在整数处求值的 f[t]：

```
Clear[t, x, f]
```

```
Table[f[t], {t, -2, 2}]
```

{f[-2], f[-1], f[0], f[1], f[2]}

当我们让 f[t] 成为分布函数并使用较小的 θ ~ 0.1 值时，则

```
f[t_]:=Sqrt[1/(0.01 Pi)]Exp[-(t/(0.1))^2]
```

```
Table[f[t], {t, -2, 2}]
```

{1.0805187371933992 x 10^-173,
 2.0988281156772085 x 10^-43,
 5.6419,
 2.0988281156772085 x 10^-43,
 1.0805187371933992 x 10^-173}

我们看到，对于测试的每个 t 值，f[t] 的值都接近于零，除了 t = 0 处。

接下来，看看在相同 t 值范围内使用 DiracDelta[t] 时会发生什么。DiracDelta[t] 的值在各处都恒等于零，除了 t = 0 处，在那里结果 DiracDelta[0.] 从形式上保持未求值：

```
Table[N[DiracDelta[t]], {t, -2, 2, 1}]
```

{0., 0., DiracDelta[0.], 0., 0.}

唯一非零的元素是落在 t = 0 点的那个元素，这是因为在其他每个点上，DiracDelta 函数按定义恒等于零。这是强度无限且持续时间无限短的结果。我们可以通过在 DiracDelta 的参数中放置另一个整数来显示此脉冲的位置，如下所示：

```
Table[N[DiracDelta[t - 5]], {t, -5, 5}]
```

{0., 0., 0., 0., 0., 0., 0., 0., 0., 0., DiracDelta[0.]}

在这种情况下，函数的非零值已被推到 t 区间的正端点。如果我们对染料质量 m_dye 与 DiracDelta 的乘积进行积分，我们将得到：

```
Clear[t, m_dye]
```

```
Integrate[DiracDelta[t] m_dye, {t, -5, 5}]
```

m_dye

对时间进行积分时，积分结果仅为 m_dye。现在，我们可以使用这种技术来找出在搅拌容器中染料浓度如何随时间变化。我们需要写出并积分染料的组分平衡才能得到答案，因为假设罐体积不随时间变化。我们将使用以下方程作为染料质量变化率：

```
\frac{dc_{dye}[t]}{dt} = \frac{m_{dye} DiracDelta[t] - c_{dye}[t] qex}{V}
```

注意我们如何在平衡中使用了 DiracDelta，它具有逆时间的量纲。[这是因为 DiracDelta 函数在时间上从负无穷到正无穷的积分为 1，而 1 是无量纲的。因此，在这种情况下，DiracDelta 函数具有逆时间的量纲。] 在 t = 0 时，理论上，所有染料质量被注入，并且是“瞬时”完成的。在所有其他时间，染料质量输入项恒等于零。我们可以对其进行解析积分：

```
Clear[qex, t, r, t0, V, cdye]
```

```
Simplify[
 DSolve[
  {cdye'[t] == (m_dye DiracDelta[t] - cdye[t] qex)/V,
   cdye[t0] == 0}, cdye[t], t
 ]
]
```

{{cdye[t] -> \frac{e^{-\frac{qex t}{V}}(HeavisideTheta[t] - HeavisideTheta[t0]) m_{dye}}{V}}}

我们发现积分看起来像指数衰减，只是现在出现了一个新函数——HeavisideTheta 函数。DiracDelta 函数的不定积分是 HeavisideTheta 函数，它是无量纲的。为了查看 HeavisideTheta 函数随时间的行为，我们可以绘制它：

```
Plot[HeavisideTheta[t], {t, -5, 5},
 AxesLabel -> {t, "Heaviside[t]"}, PlotStyle -> Hue[0]]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_302_0.png)

Heaviside 阶梯函数在各处都为零，直到 t = 0，然后它变为单位值并永远保持。我们可以将解重写为时间的函数：

```
Clear[qex, t, t0, V, cdye, m]
```

```
cdye[t_] := (m_dye/V) Exp[-qex t/V] (HeavisideTheta[t] - HeavisideTheta[t0])
```

```
m_dye = 10;
qex = 1;
V = 100;
t0 = -5;
```

```
pl1 = Plot[cdye[t], {t, -100, 500],
 AxesLabel -> {t, "cdye[t]"}, PlotStyle -> Hue[0.8]]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_303_0.png)

在这里，脉冲在时间“零”处注入，浓度瞬间不连续地跳变到 0.1 的幅度，然后开始作为时间函数呈指数下降。如果单元混合良好，我们应该看到这个特征曲线。

为了使此结果更一般化，我们可以对两个轴（即浓度和时间）进行无量纲化。染料浓度可以参考时间零处的最大浓度 cdye[0]。但时间轴呢？我们如何对其进行无量纲化？我们将使用“滞留时间”作为参考时间。滞留时间是等于单元体积的液体完全通过单元所需的时间。滞留时间是体积与体积流量的比率，即 \(\tau = \frac{V}{q_{ex}}\)。我们可以以无量纲形式重绘图形：

```
m_dye = 10;
qex = 1;
V = 100;
tro = -1;
tau = V/qex;
```

```
cdye[0] = 1;

ndcdye[tr_] := E^(-tr) (UnitStep[tr] - UnitStep[tro])

Plot[
 ndcdye[tr],
 {tr, -1, 5},
 AxesLabel -> {"tr", "n.d.cdye[tr]"},
 PlotStyle -> Hue[0.4]
]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_304_0.png)

时间轴是“约化”时间，即实际时间与滞留时间的比率，\(t_r = \frac{t}{\tau}\)，y 轴是无量纲化的染料浓度。如果我们绘制无量纲浓度随约化时间的实验变化，它应该非常接近这条曲线。实际系统偏离的程度，是衡量系统偏离理想“混合良好”极限的程度。

## 混合

考虑以下情况。在这个实验中，一切与上一个实验相同，除了有两个混合良好的罐而不是一个。相同的总流量 qex 是 di-

