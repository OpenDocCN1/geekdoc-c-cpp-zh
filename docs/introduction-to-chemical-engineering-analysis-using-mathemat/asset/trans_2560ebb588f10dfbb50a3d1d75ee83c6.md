
在容器内的压力与供给流的压力相同。此时间可指定为 \( t_{fin} \)。气相和吸附剂上的所有质量均通过供给流进入容器。因此，容器内气体的总质量为气体密度（在 \( t_{fin} \) 时）、体积流量与时间的乘积：

气体总质量 = \( \rho_f q t_{fin} \)

该质量由容器内空隙中的气体和被吸附的气体组成：

气体总质量 = 气相质量 + 吸附气体质量

\( (\rho_f - \rho_g[t_{fin}]) q t_{fin} = \rho_g[t_{fin}] \epsilon V + C_s[t_{fin}] (1-\epsilon) V \rho_s A_s \)

在 \( t_{fin} \) 之前的任何给定时间，上述表达式同样成立：

\( (\rho_f - \rho_g[t]) q t = \rho_g[t] \epsilon V + C_s[t] (1-\epsilon) V \rho_s A_s \)

我们可以通过对时间求导并交换两边位置来推导变化率：

\[
\frac{d}{dt}[(\rho_f - \rho_g[t]) q t] = \frac{d}{dt}[\rho_g[t] \epsilon V + C_s[t] (1-\epsilon) V \rho_s A_s]
\]

\[
\frac{d}{dt}[\rho_g[t] \epsilon V + C_s[t] (1-\epsilon) V \rho_s A_s] = (\rho_f - \rho_g[t]) q
\]

这是该系统的总物料衡算。

下一步是分别考察气相和吸附剂，将此纳入考量：

气相：

\[
\frac{dC_g}{dt} \epsilon V = C_f q - (1 - \epsilon) rate_{i,ads,net} A_s \rho_s V
\]

请注意，我们在此以容器内和供给流中的气体浓度来表达。当只涉及一种组分时，密度与浓度相同。此外，\( \rho_f \) 为常数，求导时会消失。因此我们可以将其改写为：

\[
\frac{d\rho_g[t] \epsilon V}{dt} = (\rho_f - \rho_g[t]) q - (1 - \epsilon) rate_{i,ads,net} A_s \rho_s V
\]

左侧的密度 \(\rho_g[t]\) 会随时间增加。右侧第一项中的密度，即对流流动项，是进料的固定密度 \(\rho_f\)，其初始压力和密度高于容器内的压力和密度 \(\rho_g[t]\)。右侧的另一个密度是吸附剂的骨架密度 \(\rho_s\)，它也是常数。

在吸附剂相中，组分 i 的质量变化率由吸附净速率给出：

固相：

\[
\frac{dC_s(1-\epsilon)A_s\rho_s V}{dt} = (1 - \epsilon) \text{rate}_{\text{ads, net}} A_s \rho_s V
\]

请注意，尽管气相衡算包含气体进入系统的质量流动的对流流动项，但吸附剂相质量衡算不包含。在此质量衡算中，我们使用吸附在吸附剂表面的气体浓度。

如果将两个衡算方程相加，我们将回到总物料衡算：

\[
\frac{d\rho_g[t]\epsilon V}{dt} = (\rho_f - \rho_g[t]) q - (1 - \epsilon) \text{rate}_{i,\text{ads, net}} A_s \rho_s V
\]

\[
+ \frac{dC_s(1-\epsilon)A_s\rho_s V}{dt} = (1 - \epsilon) \text{rate}_{\text{ads, net}} A_s \rho_s V
\]

\[
\frac{d\rho_g[t]\epsilon V}{dt} + \frac{dC_s(1-\epsilon)A_s\rho_s V}{dt} = (\rho_f - \rho_g[t]) q
\]

\[
\frac{d [\rho_g[t]\epsilon V + C_s[t](1-\epsilon)V\rho_s A_s]}{dt} = (\rho_f - \rho_g[t]) q

让我们思考一下该系统中发生了什么，以及数学在告诉我们什么。为此，请再次查看气相质量衡算方程。确实，这是一个衡算，因为气相中质量的变化率等于供给到容器的气体速率与容器内吸附速率之差。

\[
\frac{d\rho_g[t]\epsilon V}{dt} = (\rho_f - \rho_g[t]) q - (1 - \epsilon) \text{rate}_{\text{ads, net}} A_s \rho_s V
\]

如果供给到容器的速率大于吸附速率，压力将高于吸附剂。如果情况相反，压力实际上会下降，尽管在实际系统中这不太可能发生。可以通过控制器（人工、机械或电子）监控系统，快速调整供给流量，使容器内的压力保持近似恒定。也就是说：

\[
\text{if } \rho_g \approx \text{constant, then } \frac{d\rho_g\epsilon V}{dt} \approx 0
\]

and

\[
(\rho_f - \rho_g)q = (1 - \epsilon) \text{rate}_{ads,net} A_s \rho_s V
\]

\[
(\rho_f - \rho_g)q = (1 - \epsilon) A_s \rho_s V [ k_a \rho_g (C_{s,tot} - C_s) - k_d C_s ]
\]

\[
\frac{(\rho_f - \rho_g)q}{(1 - \epsilon) A_s \rho_s V} = [ k_a \rho_g (C_{s,tot} - C_s) - k_d C_s ]
\]

当气相浓度不变时，会得到这个方程。这意味着流入单元的质量速率恰好被吸附速率平衡。这个非常好的结果现在可以用来替换吸附气体质量衡算右侧的显式吸附速率：

\[
\frac{dC_s(1-\epsilon)A_s\rho_sV}{dt} = (\rho_f - \rho_g)q
\]

我们可以检查单位一致性：

\[
\frac{dC_s}{dt} = \frac{(\rho_f - \rho_g)q}{(1-\epsilon)A_s\rho_sV} \equiv \left(\frac{g}{\text{cm}^3}\right) \left(\frac{\text{cm}^3}{\text{sec}}\right) \left(\frac{\text{cm}^2}{\text{g}}\right) \left(\frac{1}{\text{cm}^3}\right) \equiv \frac{g}{\text{cm}^2\text{sec}}
\]

鉴于气相浓度恒定，吸附剂表面的浓度会立即积分为时间的线性形式：

\[
C_s[t] = \frac{(\rho_f - \rho_g)q}{(1-\epsilon)A_s\rho_sV} t = \text{Constant} * t
\]

因此，我们有一个处于准稳态的系统，之所以这样称呼，是因为气相压力保持恒定，即使吸附剂表面的浓度随时间线性增加。我们还注意到，可以吸附在表面上的质量没有数学上的限制。要终止这个解，我们需要额外的信息。

使用与之前相同的参数，并加上输送流的密度和该流的体积流量，我们可以计算将吸附剂加载到容量所需的时间。这将是吸附剂的总质量容量（给定为 \((C_{stot}(1-\epsilon)\rho_s A_s V)\)）与质量输送速率（气体密度与流量的乘积 \(((\rho_f - \rho_g)q)\)，并带有从秒到小时的转换系数）的比值：

```
q = 10000(* cm^3/sec *);
C_stot = 1. * 10^-8(* g/cm^3 *);
ε = 0.4; (* unitless *)
V = 2 * 10^6 (* cm^3 *);
ρs = 2.(* g cm^-3 *);
As = 1.2 * 10^7 (* cm^2 g^-1 *);
Pf = 1.5(* atm *);
Pg = 1.0(* atm *)
Mw = 16;

ρf = \frac{Pf}{R * T} * (\frac{g}{Mw}) (* \frac{g}{cm^3} *);
ρg = \frac{Pg}{R * T} * (\frac{g}{Mw}) (* \frac{g}{cm^3} *);

\frac{C_{stot}(1-ε)ρs As V}{((ρf - ρg)q)};
\frac{C_{stot}(1-ε)ρs As V}{3600((ρf - ρg)q)};
```

基于此，吸附剂在需要再生或更换之前，可以使用刚过 24 小时。

试图用这个结果做更多事情很诱人，但我们必须小心。请再次查看这个方程：

\[
\frac{(ρf - ρg)q}{(1-ε) A_s ρ_s V} = [k_a ρ_g (C_{s,tot} - C_s) - k_d C_s]
\]

左侧的每个参数都是常数。这意味着右侧也应该是常数。但是，我们刚刚发现表面浓度的变化是时间的线性函数。使右侧速率函数如此有趣和有用的是它是自限的。随着表面浓度增长，并与最大表面浓度在数值上越来越接近，吸附的驱动力减弱，脱附变得更加重要。这是该系统动力学中的关键行为。然而，我们找到的解中没有这种动力学。当计算能力有限时，做简化假设更为重要。但现在我们可以在不做假设的情况下数值计算解，所以让我们现在就这么做。

在不做任何简化假设的情况下，我们可以数值求解该系统的方程。再次，我们需要设置一大堆参数。我们总是从清除先前模型中的参数和变量名称的值开始。我们将吸附速率常数设置为 0.1 cm^3 g^-1 sec^-1，脱附速率常数设置为 10^-5 sec^-1。对于分子量，我们将使用甲烷的分子量，16 g/mol。温度将为 300 开尔文。供给流的压力将设置为 1.1 atm，容器内气体的初始压力将为 1 atm。单元的总体积将为 \(2 \times 10^6\) cm^3，骨架密度将为 2 g/cm^3，比表面积将为 \(1.2 \times 10^7\) cm^2/g，总共有 \(10^{-9}\) g/cm^2 的可能位点可被吸质占据，吸附剂床的空隙率将为 0.4。

```
Clear[ka, kd, xi, ci, PP1, T, R, co, ε, V, ρs, As]
Pf = .,
Cstot = .,
ka = 10^-1(* cm^3 / (g sec) *);
kd = 10^-5(* sec^-1 *);
Mw = 16;
T = 300(* K *);
R = 82.05(* cm^3 atm / mole K *);
Pf = 1.1 (* atm *);
ρf = Pf / (R * T * 1/Mw);
Pg = 1;
ρgo = Pg / (R * T * 1/Mw);
q = 100000(* cm^3 / sec *);
ε = 0.4; (* unitless *)
V = 2 * 10^6(* cm^3 *);
ρs = 2.(* g cm^-3 *);
```
