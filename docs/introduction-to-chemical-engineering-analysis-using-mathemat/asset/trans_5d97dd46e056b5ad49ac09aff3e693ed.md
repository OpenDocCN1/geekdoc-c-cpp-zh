
当吸附速率恰好被解吸速率平衡时，情况也是如此。我们可以按如下方式计算固体上组分 i 的质量：

```
\frac{d m_{i,s}}{dt} = 0 = k_a C_{i,g} \left(m_{i,s,tot} - m_{i,s}\right) - k_{d,s} m_{i,s}
```

```
Clear [m_istot, m_iseq, ka, kd, Cg]
```

```
Solve [ka Cg (m_istot - m_iseq) - kd m_iseq == 0, m_iseq]
```

```
\left\{ \left\{ m_{iseq} \rightarrow \frac{Cg \ ka \ m_{istot}}{Cg \ ka + kd} \right\} \right\}
```

完整的、随时间变化的解来自物料衡算方程的求解。两个解如下所示：

> (* 右侧表达式需要除以克数，以便绘图时使其无量纲 *)

```
m_is_t_ := N \left[ - \frac{Cg \left(-1 + e^{-(Cg ka + kd) t}\right) ka m_{istot}}{Cg ka + kd} \right]
```

```
ka = 10 \frac{cm^3}{sec * g};
kd = .001 \frac{1}{sec};
pi = 1 atm;
Mwi = 100 \frac{g}{mole};
T = 300 K;
R = 82.05 \frac{cm^3 atm}{mole * K};
Cg = \frac{pi Mwi}{R T};
\epsilon = 0.4;
V = 2 10^6 cm^3;
\rho s = 2. g cm^{-3};
```

```
As = 10^7 cm^2 g^-1;
C_istot = 10^14 cm^-2 1 mole / 6.02 10^23 Mwi;
Print[
"The mass concentration of i on the adsorbent C_istot =", %]
m_istot = C_istot V ρs;
```

```
Print[
"The total mass of i that could be on the adsorbent assuming 1 molecule per site is
m_istot = ", m_istot]
```

```
(* In the following two expressions the unit of mass needs to be eliminated for plotting *)
m_iseq = (Cg ka m_istot) / (Cg ka + kd);
Print["The total mass of i on the adsorbent at equilibrium =", %]
m_iseq / (ρs ε V) 1000 mg / g;
Print["The mg of i per g of adsorbent =", %]
```

吸附剂上组分 i 的质量浓度 C_istot = 1.661 10^-8 g / cm^2
假设每个位点 1 个分子，吸附剂上可能存在的组分 i 的总质量为
m_istot = 664452.g
吸附剂上组分 i 的平衡总质量 = 648489.g
每克吸附剂上的组分 i 毫克数 = 405.306mg / g

现在我们可以绘制质量随时间变化的时间依赖关系图。请记住，Mathematica 绘图需要纯数字。因此，我们将把时间单位放在 t 旁边的参数中（sec）：

```
tmax = 150;
Plot[ [m_iseq / (ρs ε V) 1000, {t, 0, tmax}],
AxesLabel -> {"t/s", "mg i / g adsorbent"},
PlotStyle -> Hue[0], PlotRange -> All,
Epilog -> Line[{{0, m_iseq 1000}, {tmax, m_iseq 1000 / (ρs ε V)}}]]
]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_383_0.png)

在这种情况下，平衡在每克吸附剂含 80 mg 吸附质的水平时达到。

一个听起来简单的不同实验是将吸附剂暴露于一定体积的气体中，然后测量组分 i 的蒸汽压力随时间的变化。这与我们刚刚分析的程序具有相同的目的，但更复杂。稍加分析就会明白原因。设 V_o 为在已知压力和温度下气体所占据的体积。一旦两个体积连接起来，系统的总体积为 Vtot = εV + V_o，基础是占据空间但不吸附的固体。在两者之间打开阀门后，初始压力 P_1 由以下公式给出：

P_o V_o = P_1 (\epsilon V + V_o) \implies P_1 = \frac{P_o V_o}{(\epsilon V + V_o)}

这是应使用的正确初始压力吗，还是在计算初始压力时也应考虑吸附剂的内部空隙？这样做会在体积中增加一项，即固体内部的空隙分数。这不是固体颗粒之间的空隙，而是固体颗粒内部的空隙。如果多孔吸附剂相的未占据分数为 \(\xi\)，则此额外体积为 \(\xi Vp\)，其中 Vp 是颗粒体积，等于 \((1 - \epsilon) V\)。修正后的初始压力将为：

\(P_o V_o = P_1 (\epsilon V + V_o + \xi Vp) \implies P_1 = \frac{P_o V_o}{(\epsilon V + V_o + \xi(1-\epsilon)V)}\)

假设我们可以计算出合理的初始压力，然后将压力作为时间函数进行测量，数据将拟合到吸附剂颗粒与多孔固体吸附剂相之间气相的质量衡算方程的微分或积分表达式中。吸附质只有在落在吸附剂表面后才会被吸附。因此，我们使用床中吸附剂的总表面积。这由 \((1 - \epsilon) A_s \rho_g V\) 得出，其中 \(\epsilon\) 再次是吸附剂颗粒床的空隙分数，\(A_s\) 是每克（或千克）吸附剂的表面积。\(\rho_g\) 是吸附剂的密度（单位体积的质量），V 是颗粒床的总体积，包括颗粒之间的空隙。

在左侧的微分项中，我们注意到对于气相，该相的体积为 \(\epsilon V\)，而对于吸附剂相，体积为 \((1 - \epsilon) V\)。显然 \(\epsilon V + (1 - \epsilon) V = V\) 即单元中的总体积。

## 吸附质气相质量衡算：

\[
\frac{d\epsilon C_{i,g} V}{dt} = -(1-\epsilon)\rho_s A_s (k_{a,i} C_{i,g} (C_{i,s,tot} - C_{i,s}) - k_{d,i} C_{i,s}) V
\]
\[
\frac{dC_{i,g}}{dt} = \frac{(1-\epsilon)}{\epsilon} \rho_s A_s (k_{a,i} C_{i,g} (C_{i,s,tot} - C_{i,s}) - k_{d,i} C_{i,s})
\]

该方程指出，气相中吸附质 i 的浓度变化率等于吸附到吸附剂表面的速率与组分 i 从该表面解吸并返回气相的速率之差。

在某些情况下，将此方程改写为组分 i 的分压形式很方便。改写如下：如果我们假设组分 i 在气相中表现为理想气体，那么我们知道 i 的气相质量浓度与其蒸汽压之间的关系如下：

\(P_i V = n_i \ R \ T\)

组分 i 的分压乘以其占据的体积等于 i 的摩尔数与 R T 的乘积。这重新排列以给出每单位体积的摩尔数：

$$\frac{P_i}{RT} = \frac{n_i}{V}$$
$$\frac{P_i}{RT} MW_i = \frac{n_i}{V} MW_i$$
$$\frac{P_i}{RT} MW_i = \frac{n_i MW_i}{V}$$
$$\frac{P_i}{RT} MW_i = C_{i,g}$$
$$P_i = C_{i,g} \frac{RT}{MW_i}$$

我们可以以类似的方式处理速率方程。首先，我们可以将左侧乘以以 \(\left(\frac{RT}{RT}\right)\left(\frac{MW_i}{MW_i}\right)\) 形式的单位1。

$$\left(\frac{RT}{RT}\right)\left(\frac{MW_i}{MW_i}\right) \frac{dC_{i,g}}{dt} = -\frac{(1-\epsilon)}{\epsilon} \rho_s A_s (k_a C_{i,g} (C_{i,s,tot} - C_{i,s}) - k_{d,s} C_{i,s})$$

然后我们将 \(\frac{RT}{MW_i}\) 带入导数内部，将 i 的浓度转换为 i 的分压，然后重新排列：

$$\left(\frac{MW_i}{RT}\right) \frac{d\left(\frac{RT}{MW_i} C_{i,g}\right)}{dt} = -\frac{(1-\epsilon)}{\epsilon} \rho_s A_s (k_a C_{i,g} (C_{i,s,tot} - C_{i,s}) - k_{d,s} C_{i,s})$$

其中

$$\left(\frac{RT}{MW_i} C_{i,g}\right) = P_{i,g}$$
$$\left(\frac{MW_i}{RT}\right) \frac{dP_{i,g}}{dt} = -\frac{(1-\epsilon)}{\epsilon} \rho_s A_s k_d C_{i,g} (C_{i,s,tot} - C_{i,s}) - k_{d,s} C_{i,s}\]

\[
\frac{dP_{i,g}}{dt} = \frac{(1-\epsilon)}{\epsilon} \rho_s A_s (k_a \frac{RT}{MW_i} C_{i,g} (C_{i,s,tot} - C_{i,s}) - k_{d,s} \frac{RT}{MW_i} C_{i,s})
\]
\[
\frac{dP_{i,g}}{dt} = \frac{(1-\epsilon)}{\epsilon} \rho_s A_s (k_a P_{i,g} (C_{i,s,tot} - C_{i,s}) - \frac{RT}{MW_i} k_{d,s} C_{i,s})
\]

我们可以用气相中组分 i 的摩尔分数 x_{i,g} 来重新表达此方程，其中 P_{i,g} = x_{i,g} P_{tot}，这很有用，因为摩尔分数在 0 到 1 之间变化：

\[
\frac{dP_{i,g}}{dt} = \frac{(1-\epsilon)}{\epsilon} \rho_s A_s (k_a P_{i,g} (C_{i,s,tot} - C_{i,s}) - \frac{RT}{MW_i} k_{d,s} C_{i,s})
\]
\[
\frac{dx_{i,g}}{dt} = - \frac{(1-\epsilon)}{\epsilon} \rho_s A_s (k_a x_{i,g} (C_{i,s,tot} - C_{i,s}) - \frac{RT}{MW_i P_{tot}} k_{d,s} C_{i,s})
\]

该方程与我们为先前情况编写的方程非常相似，因此一旦我们也拥有吸附剂相的质量衡算，它看起来似乎很简单，因为我们有两个未知数的两个方程。事实上，它们并不容易求解，因为气体压力是时间的函数，而在先前情况下它是常数，并且它与吸附剂表面上 i 的浓度变化相乘，后者也是时间依赖的。压力与表面浓度的乘积，两者都是时间依赖函数，这使得解析求解（即符号求解）更加困难，因为它将非线性引入方程中。先前实验的优势在于其设计围绕着易于执行和解析求解的分析展开。

我们还需要为吸附质和吸附剂相编写质量衡算方程。离开气相的每个 i 分子都会出现在吸附剂表面的吸附分子中。因此，吸附的净速率与 i 从气相损失的净速率相同，符号相反：

### 吸附剂中/上的吸附质质量衡算：

\[
\frac{dC_{i,s}(1-\epsilon)\rho_s A_s V}{dt} = (1-\epsilon)\rho_s A_s V (k_a C_{i,g} (C_{i,s,tot} - C_{i,s}) - k_{d,s} C_{i,s})
\]

将吸附速率的第一项乘以单位1：

\[
\frac{dC_{i,s}}{dt} = (\frac{RT}{RT}) (\frac{MW_i}{MW_i}) (k_a C_{i,g} (C_{i,s,tot} - C_{i,s}) - k_{d,s} C_{i,s})
\]

重新排列、重新分组并重新表达：

\[
\frac{dC_{i,s}}{dt} = (\frac{MW_i}{RT}) (k_a C_{i,g} (\frac{RT}{MW_i}) (C_{i,s,tot} - C_{i,s}) - k_{d,s} C_{i,s})
\]
