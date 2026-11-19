

```
{Cg[1]'[r] == 2.0273 * 10^-7 + 24000.Cs[1][r] + Cg[1][r](-0.000747 + 240000.Cs[1][r]),
Cs[1]'[r] == 1.00 * 10^-11 Cg[1][r] - 0.01 Cg[1][r] -
0.001 Cs[1][r], Cg[1][0] == 0, Cs[1][0] == 0),
{Cg[1][r], Cs[1][r]}, {r, 0, tmax});
Plot[solns[[1, 1, 2]], {r, 0, tmax}, PlotRange -> All]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_460_0.png)

我们在结果中看到数值不稳定性。我们可以探索不同的数值求解方法，例如扩展龙格-库塔法等，但我们处理这个问题还有另一种方法，即对方程进行无量纲化。通过无量纲化，参数被合并，方程通常变得不那么刚性。此外，因变量函数的值将落在零到一之间的区域内。

我们将从任意单元 n 的表面浓度方程开始：

```
∂t Cs[n][r][t] == ka(CsTot - Cg[n][r][t] Cs[1][r] - kd Cs[1][t]
```

接下来，我们通过将气相浓度 Cg[n][t] 乘以形式为 Cg[0][t] / Cg[0][t] 的单位，将其转换为分数浓度，这是供给流中的浓度且永不变化。这个 Cg[0][t] 是系统能达到的最大浓度，因此：

\(\partial_t \text{frs}[n][t] == (\text{ka Cg}[0][t] \text{frg}[n][t](1 - \text{frs}[n][t]) - \text{kd frs}[n][t])\)

最后，我们不再使用实际时间单位，而是将时间相对于滞留时间进行归一化。滞留时间 \(\theta = \frac{\text{Ac}\rho\text{Az}}{q}\)，我们将让 \(\tau\) 成为无量纲时间单位，且等于 \(\frac{t}{\theta}\)：

\(\theta \partial_t \text{frs}[n][t] = \partial_\tau \text{frs}[n][\tau]\)

因此

\(\partial_\tau \text{frs}[n][t] == (\text{ka}\theta\text{Cg}[0][t] \text{frg}[1][t](1 - \text{frs}[n][t]) - \text{kd}\theta\text{frs}[n][t])\)

该方程是无量纲的。我们转向气相方程。我们已经知道如何过渡到 frg[n][t]，即通过用 Cg[0][t] 逐项除以各项，过渡到 frs[n][t] 通过用 Cstot 除以各项，以及过渡到 \(\tau\) 通过用 \(\theta\) 乘以各项。这给出了：

\(\partial_\tau \text{frg}[n][t] == (1 - \text{frg}[n][t]) - \left( \frac{1 - \epsilon}{\epsilon} \right) (\text{ka } \theta \rho \text{s As Cstot frg}[n][t](1 - \text{frs}[n][t]) \\ - \frac{\text{kd } \theta \rho \text{s As Cstot}}{\text{Cg}[0][t]} \text{frs}[n][t] \right)\)

这些是气相和表面分数浓度的无量纲版本。

我们像之前一样设置问题，先只检查一个单元的结果，以查看系数的外观和方程的行为。以下是再次列出的参数值：

```
Clear[ka, kd, Cg, Cs, Cg0, \(\Delta\)z, Acr, q, \(\rho\)s,
As, Cstot , \(\epsilon\), nmax, solns, frg, frs]
tmax = 100;
nmax = 1;
\(\rho\)s = 2;
As = 1.2 * 10^7;
\(\epsilon\) = .5;
Cstot = 10^-9;
ka = 100;
```

```
kd = 0.001;
q = 1.;
Δz = 633./nmax;
Acr = 3160.;
Cg[0][r] = 4 * 10^-4;
```

接下来，我们可以计算构成因变量函数系数的各组。所有这四组都是无量纲组。让我们看看它们在数量级上的表现：

| 量 | 数值 |
|---|---|
| Θ = Acr Δz / q | 2.00028 × 10⁶ |
| θ = Acr Δz / q nmax | 2.00028 × 10⁶ |
| ka θ ρs As Cstot | 4.80067 × 10⁶ |
| kd θ ρs As Cstot / Cg[0][r] | 120017. |
| kaθ Cg[0][r] | 80011.2 |
| kdθ | 2000.28 |

这些组之间大约相差三个数量级，但这远小于有量纲形式方程中的系数。这令人鼓舞。当我们尝试求解方程时会发生什么？

```
eqns =
{∂t frg[1][t] == (-1 - frg[1][t]) -
(1 - ε) (ka θ ρs As Cstot frg[1][t](1 - frs[1][t]) - kd θ ρs As Cstot frs[1][t]) / Cg[0][t] ,
∂t frs[1][t] == (ka θ Cg[0][t] frg[1][t](1 - frs[1][t]) - kd θ frs[1][t]),
frg[1][0] == 0, frs[1][0] == 0}
vars = {frg[1][t], frs[1][t]}
solns = NDSolve[eqns, vars, {t, 0, tmax}]
Plot[solns[[1, 1, 2]], {t, 0, tmax}, PlotRange -> All,
AxesLabel -> {t, frg[1]}]
Plot[solns[[1, 2, 2]], {t, 0, tmax}, PlotRange -> All,
AxesLabel -> {frs[1]}, PlotStyle -> Hue[0]]
```

```
{frg[1]'[t] == -1 - frg[1][t] - 4.80067 x 10^6 frg[1][t](1 - frs[1][t]) - 120017. frs[1][t],
frs[1]'[t] == 80011.2 frg[1][t](1 - frs[1][t]) - 2000.28 frs[1][t], frg[1][0] == 0,
frs[1][0] == 0}
```

```
{frg[1][t], frs[1][t]}
{{frg[1][t] -> InterpolatingFunction [ ] [t], frs[1][t] -> InterpolatingFunction [ ] [t]}}
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_463_0.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_464_0.png)

这些看起来正如我们所期望的，这是一个良好的结果。还记得解析解中的 Heaviside 函数吗？看看这个解中 frg[1] 的阶跃。这就像我们正在查看该解析解的一个空间切片。对于这种吸附和解吸值的选择，分数表面浓度几乎线性上升到其最大值。这一切之所以成为可能，是因为我们对方程进行了无量纲化。并且，为我们的努力，我们不仅得到了更易求解的方程，还获得了第一组无量纲数。

现在，我们可以稍微修改一下代码，使用 Table 生成方程和初始条件，然后查看将此单元分解为 n 个单元的情况，其中 n 变得很大。

```
Clear[ka, kd, Cg, Cs, Cg0, Δz, Acr, q, ρs,
As, Cstot , ϵ, nmax, solns, frg, frs]
tmax = 750;
nmax = 10;
ρs = 2;
As = 1.2 * 10^7;
ϵ = .5;
Cstot = 10^-9;
ka = 100;
```

```
kd = 0.001;
q = 1.;
Δz = 633./nmax;
Acr = 3160.;
Cg[0][r] = 4 * 10^-4;
θ = Acr Δz / q nmax;
frg[0][r] = 1;
des = Table[{n, frg[n][r] == (frg[n - 1][r] - frg[n][r]) -
(1 - ε) / ε (ka θ ρs As Cstot frg[n][r] (1 - frs[n][r]) -
kd θ ρs As Cstot frs[n][r] / Cg[0][r]),
frs[n][r] ==
(ka θ Cg[0][r] (frg[n][r] (1 - frs[n][r]) -
kd θ frs[n][r]),
frg[n][0] == 0, frs[n][0] == 0}, {n, 1, nmax}];
vars = Flatten[Table[{frg[n][r], frs[n][r]},
{n, 1, nmax}]];
cstrs = Flatten[des];
solns = NDSolve[cstrs, vars, {t, 0, tmax}];
gfr = Table[Plot[solns[[1, n, 2]], {t, 0, tmax},
PlotRange -> {{0, tmax}, {0, 1.1}}],
AxesLabel -> {t, frg[n]}, {n, 1, 2nmax, 2}]
sfr = Table[Plot[solns[[1, n, 2]], {t, 0, tmax},
PlotRange -> {{0, tmax}, {0, 1.1}}],
AxesLabel -> {t, frs[n]}, PlotStyle -> Hue[0.1]],
{n, 2, 2nmax, 2}]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_466_0.png)
![](img/569f825c09fd7a09537e25a7bcf35cf2_466_1.png)
![](img/569f825c09fd7a09537e25a7bcf35cf2_466_2.png)
![](img/569f825c09fd7a09537e25a7bcf35cf2_466_3.png)
![](img/569f825c09fd7a09537e25a7bcf35cf2_466_4.png)
![](img/569f825c09fd7a09537e25a7bcf35cf2_466_5.png)
![](img/569f825c09fd7a09537e25a7bcf35cf2_466_6.png)
![](img/569f825c09fd7a09537e25a7bcf35cf2_466_7.png)
![](img/569f825c09fd7a09537e25a7bcf35cf2_466_8.png)
![](img/569f825c09fd7a09537e25a7bcf35cf2_466_9.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_467_0.png)
![](img/569f825c09fd7a09537e25a7bcf35cf2_467_1.png)
![](img/569f825c09fd7a09537e25a7bcf35cf2_467_2.png)
![](img/569f825c09fd7a09537e25a7bcf35cf2_467_3.png)
![](img/569f825c09fd7a09537e25a7bcf35cf2_467_4.png)
![](img/569f825c09fd7a09537e25a7bcf35cf2_467_5.png)
![](img/569f825c09fd7a09537e25a7bcf35cf2_467_6.png)
![](img/569f825c09fd7a09537e25a7bcf35cf2_467_7.png)
![](img/569f825c09fd7a09537e25a7bcf35cf2_467_8.png)
![](img/569f825c09fd7a09537e25a7bcf35cf2_467_9.png)

这些图形作为理解动态的手段是完全可以接受的。但是，可视化此信息的更优雅方式是将每个结果放入一个 3D 网格中，以同时在位置和时间上显示结果。我们可以通过使用 ParametricPlot3D 来实现这一点，它包装了一个表函数，在 z 的不同值（即不同位置）上创建每个时间点的图：

```
Table[{n Δz, t, First[frg[n][t] /. solns]},
{n, 1, nmax}]
```

```
ParametricPlot3D[
Evaluate[
Table[{t / tmax, n Δz / 633, First[frg[n][t] /. solns]},
{n, 1, 2 nmax, 1}], {t, 0, tmax},
PlotRange -> {{0, tmax / tmax}, {0, nmax Δz / 633},
{0, 1.1}}, AxesLabel -> {t, z, "frg[z,t]"},
PlotStyle -> Hue[{t / tmax} / N]]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_468_0.png)

