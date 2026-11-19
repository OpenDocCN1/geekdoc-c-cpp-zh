
As = 1.2 10^7(* cm^2 g^-1 *);
C_stot = 1. 10^-9(* g / cm^2 *);
tmax = 150000

我们可以按如下方式设置解及其图形表示。首先清除关键变量名。然后建立微分方程的解。这些方程按我们之前推导的方式输入。初始条件是容器中气体的密度基于压力为1 atm，这给出了 \(\rho_{go}\)。我们已将吸附剂表面上吸质的初始表面浓度设为零。

```
Clear[$\rho$g, cs, t]
b = NDSolve[
{
\(\partial_t \rho g[r] == (\frac{\rho f - \rho g[r]}{\epsilon V} q - \frac{(1 - \epsilon) \rho s A s}{\epsilon} (k a \rho g[r] (C_{stot} - c s[r]) - k d c s[r]),
\(\partial_t c s[r] == (k a \rho g[r] (C_{stot} - c s[r]) - k d c s[r]),
\(\rho g[0] == \rho g0,
c s[0] == 0,
{\rho g[r], c s[r]}, {t, 0, tmax}]
\(\rho \rho g[t_] := Evaluate[\rho g[r] /. b]
c c s[t_] := Evaluate[c s[r] /. b]
{{\rho g[r] -> InterpolatingFunction[[]][t], c s[r] -> InterpolatingFunction[[]][t]}}
```

数值解被赋予函数名 \(\rho \rho g [t]\) 和 ccs [t]。给出了 \(\rho \rho g [t]\) 的三个图表，纵轴范围递减以观察行为。我们包含了一条对应进料气体密度的水平线。关于表面浓度，我们绘制了 cs [t] 的实际值以及相对于 C_stot 的比值。在两个图表中，最大浓度均作为水平线包含在内。

```
b1 = Plot[\(\rho \rho g[t], {t, 0, tmax},
AxesLabel ->
{"t (s)", "conc in the gas phase (g/cm^3)"},
Epilog -> Line[{{0, ρf}, {tmax, ρf}]],
PlotRange -> {{0, tmax}, {0, ρf}}, PlotStyle -> Hue[0]]
```

```
b2 = Plot[ρρg[t], {t, 0, tmax},
AxesLabel ->
{{"t (s)", "conc in the gas phase (g/cm^3)"}},
Epilog -> Line[{{0, ρf}, {tmax, ρf}]],
PlotRange -> {{0, tmax}, {0.95ρf, ρf}},
PlotStyle -> Hue[0]]
```

```
b3 = Plot[ρρg[t], {t, 0, tmax},
AxesLabel ->
{{"t (s)", "conc in the gas phase (g/cm^3)"}},
Epilog -> Line[{{0, ρf}, {tmax, ρf}]],
PlotStyle -> Hue[0]]
```

```
b4 = Plot[ccs[t], {t, 0, tmax},
AxesLabel -> {{"t (s)", "CCs [ t ] (g/cm^2)"}} ,
Epilog -> Line[{{0, C_stot}, {tmax, C_stot}}],
PlotRange -> {{0, tmax}, {0, 1.1 C_stot}}]
```

```
b5 = Plot[ccs[t] / C_stot , {t, 0, tmax},
AxesLabel -> {{"t (s)", "CCs [ t ] C_stot (Unitless)"}},
Epilog -> Line[{{0, 1}, {tmax, 1}}],
PlotRange -> {{0, tmax}, {0, 1}}]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_406_0.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_406_1.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_406_2.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_407_0.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_407_1.png)

在这组参数下我们观察到，容器中气体的密度上升约16小时（60,000秒），然后达到进料气体的密度并不再变化。这是因为容器内的压力不能高于供给流中的压力。密度上升是平滑的，解在整个计算过程中似乎都是稳定的。吸附过程的上升时间更短，该过程在约8小时（30,000秒）时停止。吸附剂表面上吸质的浓度达到平衡，其值仅为基于纯表面积论证的可用位点约80%的覆盖度。这是因为平衡由吸附和解吸速率常数决定，我们稍后将看到这一点。这里我们看到的行为总体上符合我们对该过程的预期。

现在我们可以回到准稳态及其推导结果的问题。回顾一下，结果表明表面浓度将随时间线性变化，且该直线的斜率将为以下表达式：

Cs[t] \approx \frac{(\rho f - \rho g_0)q}{(1 - \epsilon) A_s \rho_s V} t

```
tmax = 40000;
b5 = Plot[((\rho f - \rho g_0)q / ((1 - \epsilon) A_s \rho_s V)) t, {t, 0, tmax}],
PlotStyle -> Hue[0.3]];
b3 = Plot[ccs[t], {t, 0, tmax},
AxesLabel -> {"t (s)", "CCs [t] (g/cm^2)"},
Epilog -> Line[{{0, C_stot}, {tmax, C_stot}}],
PlotRange -> {{0, tmax}, {0, 1.1 C_stot}}];
Show[b3, b5]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_408_0.png)

尽管表面浓度的早期行为是线性的，但准稳态近似的预测拟合效果很差，不接近正确的斜率。如果我们回头看吸附速率，可以看出早期速率应由

ka \(\rho_G C_{s,tot}\) 控制，这应为表面浓度的正确斜率。我们可以将其添加到图表中进行验证。

```
b7 = Plot[ka C_stot * t, {t, 0, 40000},
PlotStyle -> Hue[0.1]];
Show[b3, b5, b7]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_409_0.png)

表面浓度的极早期行为由此结果得到很好的预测，这很合乎逻辑。同样，如果我们看完整表达式，这也是合理的：

\(k_a \rho_g (C_{s,tot} - C_s) - k_d C_s\)

推理是 \(\rho_g\) 将接近 \(\rho_{go}\) 且保持不变，\(C_{s,tot}\) 将远大于 \(C_s\)，且 \(C_s\) 与 \(k_d\) 的乘积将小到可以忽略不计，因此：

在 t \(\simeq\) 0 时

\(k_a \rho_g (C_{s,tot} - C_s) - k_d C_s \rightarrow k_a \rho_g C_{s,tot}\)

这一项在过程早期的短时间内接近常数。

如果我们想要接近准稳态运行，可以通过将流速 q 调整到较低值，使得输送速率等于早期吸附速率来实现。这意味着

\(k_a \rho_g C_{s,tot} \approx \frac{(\rho_f - \rho_g)q}{(1 - \epsilon)A_s \rho_s V} \Rightarrow q \approx k_a \rho_{go} C_{s,tot} * \left( \frac{(\rho_f - \rho_{go})}{(1 - \epsilon)A_s \rho_s V} \right)^{-1}\)

我们可以直接计算 q 的这个值：

```
ka pgo Cs,tot
6.500101564086939 x 10^-14
(rhof - rhogo) / (As rho s V (1 - epsilon))
2.256979709752411 x 10^-18
%%%
28800.
```

根据此结果，如果 q = 28 800 cm^3/秒，供给速率将在早期被吸附速率平衡。

```
q = 28800;
tmax = 40000;
b8 = Plot[((rhof - rhogo)q / ((1 - epsilon)As rho s V))t, {t, 0, tmax},
PlotStyle -> Hue[0.3]];
Show[b3, b5, b8, b7]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_410_0.png)

图表上有四个曲线，但 b8 和 b7 的图现在完全重合。如果我们现在回到整体模型，可以保持其他所有参数不变，但将 q 重置为这个新的较小值，看看会发生什么。

为了提高效率，我们将所有三个输入单元合并为一个单元。我们还在图表名称的数字末尾加上 b 进行重命名，以表明它们对应新条件，并将其设为虚线。我们抑制它们的输出，然后与原始图表一起显示。

```
Clear[ka, kd, xi, ci, PP1, T, R, co, ε, V, ρs, As]
Pf=.
Cstot=.
ka = 10^-1(* cm^3 / g sec *);
kd = 10^-5(* sec^-1 *);
Mw = 16;
T = 300(* K *);
R = 82.05(* cm^3 atm / mole K *);
Pf = 1.1 (* atm *);
ρf = Pf / (R * T * 1/Mw);
Pg = 1;
ρgo = Pg / (R * T * 1/Mw);
q = 28800(* cm^3 / sec *);
ε = 0.4; (* unitless *)
V = 2 10^6(* cm^3 *);
ρs = 2.*( g / cm^3 *);
As = 1.2 10^7(* cm^2 / g *);
```

```
C_stot = 1. 10^-9(* g / cm^2 *);
tmax = 150000
Clear[ρg, cs, t]
b = NDSolve[
{ ∂t ρg[t] == ((ρf - ρg[t]) q / εV) - ((1 - ε) ρs As / ε) (ka ρg[t] (Cstot - cs[t]) - kd cs[t]),
∂t cs[t] == (ka ρg[t] (Cstot - cs[t]) - kd cs[t]), ρg[0] == ρgo, cs[0] == 0),
{ρg[t], cs[t]}, {t, 0, tmax}];
ρρg[t_] := Evaluate[ρg[t]/.b]
ccs[t_] := Evaluate[cs[t]/.b]
```

```
b1b = Plot[ρρg[t], {t, 0, tmax},
AxesLabel ->
{{"t (s)", "conc in the gas phase (g/cm^3)"}},
Epilog -> Line[{{0, ρf}, {tmax, ρf}}],
PlotRange -> {{0, tmax}, {0, ρf}},
PlotStyle -> {Dashed, Hue[0]}];
```

```
b2b = Plot[ρρg[t], {t, 0, tmax},
AxesLabel ->
{{"t (s)", "conc in the gas phase (g/cm^3)"}},
Epilog -> Line[{{0, ρf}, {tmax, ρf}}],
PlotRange -> {{0, tmax}, {0.95 ρf, ρf}},
PlotStyle -> {Dashed, Hue[0]}];
```

```
b3b = Plot[ρρg[t], {t, 0, tmax},
AxesLabel ->
{{"t (s)", "conc in the gas phase (g/cm^3)"}},
Epilog -> Line[{{0, ρf}, {tmax, ρf}}],
PlotStyle -> {Dashed, Hue[0]}];
```
