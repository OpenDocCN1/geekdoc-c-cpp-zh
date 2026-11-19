

0==(Caf - Ca) \frac{q}{V} - (1 - \epsilon) \frac{k K1 Ca}{1 + K1 Ca}.
0== - Cb \frac{q}{V} + (1 - \epsilon) \frac{k K1 Ca}{1 + K1 Ca}.
{Ca, Cb};
{Ca, Cb};
{Ca = ststsolns[[2, 1, 2]],
Cb = ststsolns[[2, 2, 2]]];
Plot[{Ca, Cb}, {z, 0, zmax},
Ticks -> {{0, Round[zmax/2, 1], Round[zmax, 1]},
{0, 5, 1.}},
PlotStyle -> {Hue[0], Hue[.6]},
PlotRange -> {{0, Round[zmax, 1]}, {0, Caf}},
PlotLabel -> {"CSTR", "k'="k", "K1="K1", "q="q"}}]
]
Show[cstrstsplt[0.5, .01, 10, 10]]

### (CSTR, 0.5 = k, 0.001 = K1, 10 = q)

![](img/569f825c09fd7a09537e25a7bcf35cf2_759_0.png)

将 PFR 和 CSTR 的结果放在同一张图上，我们发现：

```
Show[{pfr1[0.5, .01, 10, 10],
cstrstst[0.5, .01, 10, 10]}]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_760_0.png)

我们可以看到，在相同条件下，PFR 出口的转化率大于 CSTR。这是因为 PFR 中没有逆向混合。

我们可以改变 PFR 和 CSTR 的流量几个数量级，以观察会发生什么。这是通过将两个函数合并为一个 Table 并将结果绘制为 GraphicsArray 来完成的。

```
Table [{pfr1 [0.5, .01, 10^n, 10],
cstrstst [0.5, .01, 10^n, 10]}, {n, -1, 1, 1}];
Show[
GraphicsGrid[%]
]
```

### (PFR, 0.5 = k, 0.01 = K1, 0.1 = q, 10 = τ)
### (CSTR, 0.5 = k, 0.01 = K1, 0.1 = q)
### (PFR, 0.5 = k, 0.01 = K1, 1 = q, 10 = τ)
### (CSTR, 0.5 = k, 0.01 = K1, 1 = q)
### (PFR, 0.5 = k, 0.01 = K1, 0.01 = q, 10 = τ)
### (CSTR, 0.5 = k, 0.01 = K1, 0.01 = q)

对于 PFR，在较小的 q 值下，浓度交叉点会移向更短的停留时间。对于 CSTR，趋势相同，随着 q 的增加，转化率下降。事实上，我们可以发现，即使在 q = 1 时，CSTR 仍未实现原料的完全转化。请记住，两种情况之间唯一的区别是 CSTR 在其整个体积内都充分混合，而 PFR 仅在径向充分混合，在轴向则完全不混合。因此，这导致了经常被引用的经验法则，即 PFR 比 CSTR 更高效。在相同的反应器体积下，可以实现更高的转化率；或者，为了实现等效的转化率，PFR 的体积可以小于 CSTR 的体积。

在之前的计算中，我们假设 K1 很小。这迫使反应速率趋向于一级依赖。因此，如果我们改变 K1 几个数量级，使动力学从一级反应范围延伸到零级反应，PFR 与 CSTR 的比较会如何？为此，我们将流量固定在 q = 10，并将 K1 从 10^-3 改变到 10^0。

comps2 =

```
Table [{pfr1[0.5, 1, 10^n, 10., 10],
cstrstst[0.5, 1, 10^n, 10., 10]}, {n, -4, -1, 1}];
Show[GraphicsGrid[comps2]]
```

### (PFR, 0.5 = k, 0.0001 = k1, 0.1 = q, 10 = τ)
![](img/569f825c09fd7a09537e25a7bcf35cf2_762_0.png)

### (CSTR, 0.5 = k, 0.0001 = k1, 0.1 = q)
![](img/569f825c09fd7a09537e25a7bcf35cf2_762_1.png)

### (PFR, 0.5 = k, 0.001 = k1, 0.1 = q, 10 = τ)
![](img/569f825c09fd7a09537e25a7bcf35cf2_762_2.png)

### (CSTR, 0.5 = k, 0.001 = k1, 0.1 = q)
![](img/569f825c09fd7a09537e25a7bcf35cf2_762_3.png)

### (PFR, 0.5 = k, 0.01 = k1, 0.1 = q, 10 = τ)
![](img/569f825c09fd7a09537e25a7bcf35cf2_762_4.png)

### (CSTR, 0.5 = k, 0.01 = k1, 0.1 = q)
![](img/569f825c09fd7a09537e25a7bcf35cf2_762_5.png)

### (PFR, 0.5 = k, 0.1 = k1, 0.1 = q, 10 = τ)
![](img/569f825c09fd7a09537e25a7bcf35cf2_762_6.png)

### (CSTR, 0.5 = k, 0.1 = k1, 0.1 = q)
![](img/569f825c09fd7a09537e25a7bcf35cf2_762_7.png)

结果表明，即使吸附平衡常数增加，PFR 显示的结果也优于 CSTR，直到 K1 = 0.1 的最后一个值。对于等温反应系统，唯一例外的情况是动力学整体为负级反应，此时 CSTR 实际上会比 PFR 更高效，否则 PFR 更好。在其他条件相同的情况下，PFR 将以更小的体积获得相同的转化率，或在相同体积下获得更高的转化率。

## 混合对选择度的影响：CSTR 和 PFR 中的串联及串并联反应

在上一章中，我们研究了串联和串并联动力学。混合程度会影响此类反应网络中各种产物的选择度。选择度是指任一产物所占的百分比。要计算产率，我们取转化率和选择度的乘积。因此，产率是一个分数的分数。

我们可以先计算 CSTR 与 PFR 中串联网络的选择度和产率。考虑最简单的串联反应网络：

A \(\longrightarrow\) B \(\longrightarrow\) D

\(r_{ab} = k_1 C_A\);

\(r_{bd} = k_2 C_B\)

针对这些物种和动力学，CSTR 和 PFR 的 Module 函数分别写为 "cstrABD" 和 "pfrABD"，如下所示。

```
Clear["Global`*"]

cstrABD[k1_, k2_, q_, r_]:=
Module[{cCaf = 1, V = 1000},

Acr = N[π r^2];

zmax = \frac{V}{Acr};

stsolns = Solve[
{0==(cCaf - cCa) q/V - k1cCa,
 0 == - cCb q/V + k1cCa - k2cCb,
 0 == - cCD1 q/V + k2cCb },
{cCa, cCb, cCD1}];
cCA = stsolns[[1, 1, 2]];
cCB = stsolns[[1, 2, 2]];
cCD1 = stsolns[[1, 3, 2]];

(Print["CSTR Conversion of A = ",
 Round[(1 - (cCA/cCaf)), .01]*100"%"];
Print["Selectivity to B = ",
 Round[(cCB/(cCA + cCB + cCD1)), 0.0001*100"%"];
Print["Selectivity to D1 = ",
 Round[(cCD1/(cCA + cCB + cCD1)), 0.01*100"%"];
Print["Yield of B = ",
 Round[((1 - (cCA/cCaf)) (cCB/(cCA + cCB + cCD1)), 0.01]*100"%"];
Print["Yield of D1 = ",
 Round[((1 - (cCA/cCaf)) (cCD1/(cCA + cCB + cCD1)), 0.01]*100"%"];

Plot[{cCa, cCb, cCD1}, {t, 0, zmax},
PlotStyle-> {Hue[0.6], Hue[0.], Hue[0.8]}],
AxesLabel -> {z, "Cstr"},
PlotRange->{{0, zmax}, {0, cCaf}},
PlotLabel -> {k1="k1", k2="k2", q="q"}]]
]
```

```
Clear[CA, CB, CD1]
```

```
pfrABD[k1_, k2_, q_, r_]:=Module[{A0 = 1, V = 1000},
Acr = N[π r^2];
vz = Acr / A;
zmax = V / Acr;
sln = NDSolve[{vz D[A[z], z] == -k1 A[z],
vz D[B[z], z] == +k1 A[z] - k2 B[z],
vz D[D1[z], z] == k2 B[z],
A[0] == A0, B[0] == 0, D1[0] == 0},
{A[z], B[z], D1[z]}, {z, 0, zmax}];
```

```
CA[z_]:=Evaluate[A[z]/.sln];
CB[z_]:=Evaluate[B[z]/.sln];
CD1[z_]:=Evaluate[D1[z]/.sln];
```

```
(Print["PFR Conversion of A = ",
Round[1 - (CA[zmax]/A0), .01]*100"%"];
```

```
Print["Selectivity to B = ",
Round[(CB[zmax]/(CB[zmax] + CD1[zmax])), .01]*100"%"];
Print["Selectivity to D1 =",
Round[CD1[zmax]/(CB[zmax] + CD1[zmax]), 0.01]*100"%"];
```

```
Print["Yield to B =",
Round[(1 - (CA[zmax]/A0))
(CB[zmax]/(CB[zmax] + CD1[zmax])), .01]*100"%"];
```

```
Print["Selectivity to D1 =",
Round[CD1[zmax]/(CB[zmax] + CD1[zmax]), 0.01]*100"%"];
```

```
AA = Plot[{CA[z]}, {z, 0, zmax}, PlotRange -> All,
PlotStyle -> {Dashed, Hue[0.6]},
PlotLabel -> "CA[z]"],
```

```
BB = Plot[{CB[z]}, {z, 0, zmax}, PlotRange -> All,
PlotStyle -> {Dashed, Hue[0]},
PlotLabel -> "CB[z]"],
```

```
D1D1 = Plot[{CD1[z]}, {z, 0, zmax}, PlotRange -> All,
PlotStyle -> {Dashed, Hue[0.8]},
PlotLabel -> "CD1[z]"],
Show[{AA, BB, D1D1}, PlotLabel -> " "]
}]
```

```
pfrABD[.4, .03, 10, 10]
```

```
PFR Conversion of A ={100%}
Selectivity to B ={5%}
Selectivity to D1 ={95%}
Yield to B ={5%}
Selectivity to D1 ={95%}
{ . . . }
```

```
cstrABD[0.4, 0.03, 10, 10]
```

```
CSTR Conversion of A = 98%
Selectivity to B =24.39%
Selectivity to D1 =73%
Yield of B =24%
Yield of D1 =71%
{}
```

```
Show[
{pfrABD[0.4, 0.03, 10, 10],
cstrABD[0.4, 0.03, 10, 10]}
]
```

```
PFR Conversion of A ={100%}
Selectivity to B ={5%}
Selectivity to D1 ={95%}
Yield to B ={5%}
Selectivity to D1 ={95%}
CSTR Conversion of A = 98%
Selectivity to B =24.39%
Selectivity to D1 =73%
Yield of B =24%
Yield of D1 =71%
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_768_0.png)

两个反应器的体积相同，这对本次比较至关重要。如果我们希望生产的物种是 B（印刷版中为红色 - 深灰色），那么在相同体积和流量条件下，具有完美混合的 CSTR 产生的产率高于 PFR。这是 PFR 效率更高的结果。然而，请注意，如果我们通过在 z = 0.3 处截断 PFR 使其体积变为 1000/100 = 100，那么对于体积为 1000 的 CSTR 生产 B 而言，缩小后的 PFR 将更适合生产 B。

接下来，我们重写这两段代码以处理另一种极限情况，即 A 的并联反应生成 B 或 E，而 B 进一步反应生成 E。

```
r_ab = k1 C_A; r_bd = k2 C_B;
A → B → D
r_ae = k3 C_A
E
```

我们将采用与前一个示例中相同的两个速率常数的数值，这使得 B 的生成速率是 D 生成速率的两倍。这些代码分别称为 "cstrABAD" 和 "pfrABAD"。

```
Clear["Global`*"]
cstrABAD[k1_, k2_, k3_, q_, r_]:=

