

过程开始时的一个短暂瞬态，当盐浓度达到稳态值时。在此期间，盐层厚度急剧下降，然后随时间线性下降。为简单起见，我们将所有单位保留为厘米和秒，小时作为时间单位更为合适。

在以下代码中，我们已将涉及秒的参数和时间改为小时。

```
"The tank parameters are.":
r = 100; (* 100 cm *)
Ai = N [π r^2];
VI0 = 100Ai; (* VI0 is the volume of the tanks and its wall is 100 cm high *)
VII0 = 100000; (* VII0 is the volume of the salt *)
th = VII0/Ai; (* This gives the thickness of the layer at the bottom of the tank *)

"These are the salt and solvent parameters":
ρsolvent = 1;
ρsalt = 2;
a = 1;
b = 1;
Ksp = 1*10^-3;
γ = 1;
cl0 = 10^-10; (* The initial concentration of salt in the solvent phase *)
(* The mass transfer coefficient and flow rates *)
Km = 7.3*10^-3 * 60 * 60;
(* cm /sec *60 sec / min*60 min / hr *)
q0 = 60 * 60; (* cm^3 / sec * 60 sec /min * 60 min / hr *)
(* This is the maximum time for the integration *)
tmax = N [2.5*10^5 /60 /60];
(* This specifies the exit flow in terms of the inlet flow rate, which is a constant *)
qex[t_]:=q0
ρI[t_]:=N[ρsolvent + γcl[t]]

(* This is a function for the saturation solubility in g /cm³ *)
csatd = N [(Ksp)^(1/νs)]

(* The set of mass balances to be solved *)
eqns = {
    ∂t (ρI[t] VI[t]) == ρsolvent q0 - ρI[t] qex[t],
    VI[0] == VI0,
    ∂t (cl[t] VI[t]) == Km Ai (csatd - cl[t]) -
    cl[t] qex[t], cl[0] == cl0,
    ∂t (VII[t])== -Km Ai (csatd - cl[t]) / ρsalt,
    VII[0] == VII0};
soln = NDSolve[
    eqns,
    {VI[t], VII[t], cl[t]},
    {t, 0, tmax}];

(* Here we assign the solutions to functions *)
cOne[t_]:=Evaluate[cl[t]/.soln[[1]]]
vOne[t_]:=Evaluate[VI[t]/.soln[[1]]]
vTwo[t_]:=Evaluate[VII[t]/.soln[[1]]]
Plot[N[cOne[t]], {t, 0, tmax},
    PlotRange -> {{0, tmax},
    {0, cOne[tmax]}},
    AxesLabel -> {"t/hr", "c_{salt}[t]"},
    PlotStyle -> Hue[0.4]]
Plot[vTwo[t]/Ai, {t, 0, tmax},
    PlotRange -> {{0, tmax},
    {0, vTwo[0]/Ai}},
    AxesLabel -> {"t/hr", "TH[t]"},
    PlotStyle -> Hue[0.9],
    PlotLabel -> "Change in salt slab thickness, TH/cm"
]
```

0.0316228

![](img/569f825c09fd7a09537e25a7bcf35cf2_335_0.png)

盐板厚度变化，TH/cm

![](img/569f825c09fd7a09537e25a7bcf35cf2_335_1.png)

在头10个小时左右，盐板厚度显著减小。之后，速率减慢为缓慢的线性下降。因此，模型表明，要么需要从化学上或通过温度调节控制溶解度的参数，要么过程应每十小时停止并重新启动。否则，去除速率将过长、低效，且可能在经济上不可接受。由于该过程处于无法打开进行观察的单元中，可能难以测量其实际进展，因此模型成为评估过程可能进展的重要工具。

## 液-液系统

### 完全连续

### 稳态：平衡级

液-液萃取用于从化学品生产到环境清理的许多不同应用。可以通过将水与杂质的更好溶剂接触来从水中萃取有机物，该溶剂也与水不混溶。当涉及两个液相时，我们有新的平衡考虑因素需要考虑，而在盐的情况下，我们只有一个，即溶解度，因为第二相是纯盐。相在用于接触它们的单元内体积不会改变。现在转移组分有两个“溶解度”——每个相一个。这些最好称为组分分别在每个相中溶解的平衡浓度。

这种液-液萃取在实验台水平的化学合成工作中是常规操作。待萃取的溶液通常是水溶液，并含有所需化合物。首先将其加入分液漏斗。然后，将一种密度较小、与目标化合物具有更高亲和力的不混溶有机溶剂作为上层加入。该溶剂对目标的“更高亲和力”意味着目标在其中比在水中更易溶。在密封漏斗并倒置后，混合物剧烈摇晃一段时间。然后将漏斗放回支架上，让两种不混溶液体分离。较轻的有机溶剂（现在含有目标分子）从顶部倒出或虹吸出。该过程通常重复三次。然后蒸发有机溶剂或减少其体积以回收产品，水相被丢弃。

有趣的是，在过程规模上，所有相同的事情都会完成，但通常是为大规模生产而连续进行。然而，批次过程可以扩大到更大的体积，这在生产特种化学品（如香料、香精或高附加值药品）的过程中完成。我们将考虑在稳态下运行的连续过程。物理情况如下所示：

![](img/569f825c09fd7a09537e25a7bcf35cf2_337_0.png)

含有所需产品（或污染物）的较密水相进料在接触器中与较密度较小的纯溶剂混合。充分混合的流体从该单元流出并进入分液器单元，其中两个相被给予足够的时间完全分离。如果两个相能够快速且完全分离，则可以连续进行；否则，该过程是半连续的，或不连续（批次模式）。一旦进入单元，两种液体充分混合，但在分液器单元中它们被充分分离，如示意图所示。上层由含有产品的较轻有机溶剂组成，较重的水相可以再次萃取（如果有更多产品可以经济回收），如果纯净可以丢弃，或在其他地方重复使用。有机溶剂可以在另一个单元中通过汽化减少体积。产品可以作为固体（或液体）回收，有机溶剂可以冷凝并送回分离单元以供重复使用。对该单元的分析需要对构成它的子单元进行分析。

我们将强制两种不混溶液体（一种水相，另一种有机相）充分混合的接触器称为单元1。两种液体的混合物将被送入分液器单元，这是一个大型储罐，其中两种不混溶液体可以分离。这是单元2。分液器中的轻液富集了产品i，因为产品在有机溶剂中比在水相液体中更易溶。由于两种液体分离且有机层更轻、密度更小，它悬浮在水相液体之上。因此，它可以从较重的水相中虹吸出来。

离开分液器后，有机液体被输送到另一个单元，单元3，该单元剥离溶剂，将产品留为微晶固体，并准备好进行进一步的下游纯化和加工。剥离后的溶剂被送回接触器的溶剂进料。

水相液体从分液器（单元2）底部输送出去。根据该液体中是否残留任何产品i，如果经济划算，可以再次萃取。如果不是，则该水可以在其他地方使用，或符合所有环境保护法律的前提下丢弃。

我们从单元1顶部的纯有机溶剂进料流开始分析。溶剂流（s）具有密度 \(\rho_s\) 和流量 \(q_s\)。它与来自回流流（rs）的溶剂混合，该回流流具有密度 \(\rho_{rs}\) 和流量 \(q_{rs}\)，并且可能含有少量残留产品i的浓度，因此浓度为 \(C_{i,rs}\)。两个流合并为一个流量为 \(q_{s,f}\) 的流，其中sf代表溶剂进料，密度为 \(\rho_{s,f}\)，i的浓度为 \(C_{i,s,f}\)。在混合三通（纯流和回流流合并处）的稳态质量平衡为：

```
(mass flow of pure solvent into the tee) + (mass flow of recycled solvent into the tee)
= (total mass flow of solvent out of the tee)
```

```
\(\rho_s q_s + \rho_{rs} q_{rs} = \rho_{s,f} q_{s,f}\)
```

```
(mass flow of i into the tee) = (mass flow of i out of the tee)
```

```
\(C_{i,rs} q_{rs} = C_{i,s,f} q_{s,f}\)
```

接下来，我们注意到含有产品的重水相流和溶剂流正在被送入充分混合接触器（单元1）的顶部。从数学上讲，因为我们假设两个流是“充分混合”的，所以它们被认为是瞬间完全混合的。因此，在这种情况下的完美混合是水相液体在有机液体中的完美分散。我们可以将水相液体想象为在有机液体中分散为无限小的球体。产品i从水相转移到有机液体发生在球面上，其驱动力是产品在有机液体中的溶解度远高于在水中的溶解度。在单元1的出口处，两种不混溶液体已被混合。我们还可以假设产品i的转移是瞬时的，也就是说，我们可以通过假设两种液体之间建立平衡，在初始分析中暂时搁置质量转移过程的动力学。

在稳态下，该充分混合单元的物料平衡为：

```
(mass flow of the heavy phase (h.f: heavy feed ))
+ (mass flow of the light phase i.e. solvent (s, f: solvent,feed ))
= (mass flow of the mixture (m,c: mixture from contactor) out of the contactor)
```

```
\(\rho_{h,f} q_{h,f} + \rho_{s,f} q_{s,f} = \rho_{m,c} q_{m,c}\)
```

```
(mass flow of the product i in the heavy phase (i.h.f: product i, in the heavy phase, feed)
+(mass flow of product i in the light phase i.e. solvent (sf))
= (mass flow of the product i in the mixture (mc) out of the contactor)
```

```
\(C_{i,h,f} q_{h,f} + C_{i,s,f} q_{s,f} = C_{i,m,c} q_{m,c}\)
```

