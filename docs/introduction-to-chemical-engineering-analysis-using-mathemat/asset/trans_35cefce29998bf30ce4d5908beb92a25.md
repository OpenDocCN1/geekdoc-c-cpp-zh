

我们可能会遇到的另一种方程是线性一阶微分方程（LFODE）。示例如下：

```
Clear[C1, y, y0, x]
```

```
DSolve[{∂x y[x] + C1 y[x] == g[x], y[0]==y0}, y[x], x]
```

```
y[x], x]
```

```
{{{y[x] -> e^(-C1 x) (y0 + ∫[0 to x] e^(C1 K[1]) g[K[1]] dK[1])}}}
```

这个解是隐式的，意味着它没有被完全求值。我们可以从右侧有一个对函数 g 进行积分且以哑变量 K[1] 表示的事实看出这一点。此外，我们还看到指数也涉及该变量。在指定 g[x] 之前，我们无法找到此问题的完整解。我们可以看到当 g[x] = x^2 或 Sin[x] 时会发生什么，即针对特定函数形式：

```
Clear[C1, y0]
```

```
DSolve[{∂x y[x] + C1 y[x] == x^2, y[0]==y0}, y[x], x]
```

```
(* Let g[x] = x^2 *)
```

```
{{{y[x] -> e^(-C1 x) (-2 + 2 e^(C1 x) - 2 C1 e^(C1 x) + x^2 C1 e^(C1 x) + x^2 C1^2 y0) / C1^2}}}
```

```
Clear[C1, y0]
```

```
DSolve[{∂x y[x] + C1 y[x] == Sin[x], y[0]==y0}, y[x], x](* Let g[x] = Sin[x] *)
```

```
{{{y[x] -> e^(-C1 x) ((1 + y0 + C1^2 y0 - e^(C1 x) Cos[x] + C1 e^(C1 x) Sin[x]) / (1 + C1^2))}}}
```

这些解比较复杂，因此在应用之前验证它们至关重要。

```
Clear[C1, y0]
```

```
y1[x] := e^(-C1 x) (-2 + 2 e^(C1 x) - 2 C1 e^(C1 x) + x^2 C1 e^(C1 x) + x^2 C1^2 y0) / C1^2
```

```
(* Assign y[x] *)
```

```
Simplify[∂x y1[x] + C1 y1[x] == x^2]
```

```
(* Test the validity *)
```

True

```
Clear[C1, y0]
```

```
y2[x_]:= \frac{e^{-C1x}((1+y0)C1^2y0 - e^{C1x}Cos[x] + C1 e^{C1x} Sin[x])}{1+C1^2}
```

```
Simplify [∂x y2[x] + C1 y2[x] == Sin[x]]
```

True

最后，给定 C1 和 y0 的一组参数值，我们可以同时绘制两个解，y1 用红色（打印版本中为中灰色），y2 用蓝色（打印版本中为深灰色），以查看它们在特定范围内随 x 增加的行为：

```
C1 = 1;
```

```
y0 = 10;
```

```
Plot[{y1[x], y2[x]}, {x, 0, 10},
PlotStyle -> {Hue[0], Hue[0.6]},
PlotLabel -> {"red = y1[ x ]", "blue = y2[ x ]"},
AxesLabel -> {x, "yn[x]"}]
```

{red = y1[ x ], blue = y2[ x ]}

![](img/569f825c09fd7a09537e25a7bcf35cf2_111_0.png)

如预期，我们可以看到在较小的 x 值下（直到大约 2）两个解重合度很高，然后它们的行为显著偏离。如果我们想了解参数敏感性，可以将 C1 的值降低 10^2，然后提高 10，并为这两种情况重新绘制图形：

```
C1 = .01;
y0 = 10;
Plot[{y1[x], y2[x]}, {x, 0, 10},
PlotStyle -> {Hue[0], Hue[0.6]},
PlotLabel -> {"red = y1[x]=", "blue = y2[x]="},
AxesLabel -> {x, "yn[x]"}]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_112_0.png)

```
C1 = 10;
y0 = 10;
Plot[{y1[x], y2[x]}, {x, 0, 10},
PlotStyle -> {Hue[0], Hue[0.6]},
PlotLabel -> {"red = y1[x]=", "blue = y2[x]="},
AxesLabel -> {x, "yn[x]"}]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_113_0.png)

```
Remove[y1, y2, y0, C1, C2, g, g0, x1, x2]
```

## NDSolve

现在我们转向 NDSolve 来求解微分方程的数值解。一个好的起点是开始求解我们刚才用 DSolve 符号求解的那些方程。我们不仅仅是求解方程，而是要给解命名，可以称其为 y2：

```
Clear[C1, y0, soln, y, y0]
(* Clear all parameters *)
y0 = 10;
(* Set parameters *)
C1 = 1;
(* Specify the equation, initial conditions and variable range *)
soln = NDSolve[{y'[x] + C1 y[x] == Sin[x], y[0] == y0} ,
y[x], {x, 0, 10}]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_113_1.png)

我们发现，数值解以插值函数的形式呈现，在积分范围内有效。这比拥有一个值表或值列表要整洁得多。要使用插值函数，我们必须为其指定一个函数名，然后就可以应用它并探索数值解的行为。为此，我们使用之前用过的命令结构，如下所示：

```
ny2[x_]:=Evaluate[y[x]/.soln]
```

```
(* This command assigns a new function to the interpolating function *)
```

简单来说，这意味着将名为 y2 的解中找到的插值函数 y[x] 赋给 ny2[x]。现在可以绘制此函数了：

```
Plot[ny2[x], {x, 0, 10}]
```

```
(* Plot the interpolating function *)
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_114_0.png)

这与基于解析解之前得到的图形看起来相同。如果我们需要函数的值表，可以按以下方式获取：

```
Table[{x, ny2[x]}, {x, 0, 10, .5}]//TableForm
```

| 0. | 10. |
| --- | --- |
| 0.5 | 6.16949 |
| 1. | 4.01332 |
| 1.5 | 2.80624 |
| 2. | 2.08374 |
| 2.5 | 1.5617 |
| 3. | 1.08832 |
| 3.5 | 0.609909 |
| 4. | 0.140735 |
| 4.5 | -0.266722 |
| 5. | -0.550544 |
| 5.5 | -0.664194 |
| 6. | -0.593766 |
| 6.5 | -0.364947 |
| 7. | -0.038883 |
| 7.5 | 0.301489 |
| 8. | 0.570951 |
| 8.5 | 0.702386 |
| 9. | 0.662919 |
| 9.5 | 0.461795 |
| 10. | 0.148002 |

很明显，对于像这样的相对简单的线性方程，DSolve 和 NDSolve 互相重复。然而，当方程变为非线性时，可能无法找到解析解。此时 NDSolve 不再仅仅是重复，而是取代了 DSolve。例如，如果在上一个微分方程中 y[x] 是二次出现而非线性出现，DSolve 将不会返回解：

```
Clear[C1, y0]
DSolve[{D[y[x], x] + C1 y[x]^2 == Sin[x], y[0] == y0}, y[x], x]
```

```
DSolve[{C1 y[x]^2 + y'[x] == Sin[x], y[0] == y0} , y[x], x]
```

相比之下，NDSolve 可以做到并且做得很好：

```
Clear[C1, y0]

y0 = 10;

C1 = 0.01;

y3 = NDSolve[{y'[x] + C1 y[x]^2 == Sin[x], y[0] == y0} , y[x], {x, 0, 10}];

ny3[x_]:=Evaluate[y[x]/.y3]

plny3 = Plot[ny3[x], {x, 0, 10}, PlotStyle -> Hue[0.6]]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_116_0.png)

为了学习，我们现在可以回过头来比较这个非线性方程的解与线性版本。为了在数值上做到这一点，我们必须将 C1 的新值设为 0.01 来求解方程：

```
Clear[C1, y0]

y0 = 10;
```

```
C1 = 0.01;
(* Numerically solve the linear equation *)
y2 = NDSolve[{D[y[x], x] + C1 y[x] == Sin[x], y[0] == y0}, y[x], {x, 0, 10}];
(* Assign the function *)
ny2[x_]:=Evaluate[y[x]/.y2]
plny2 = Plot[ny2[x], {x, 0, 10}, PlotRange -> {{0, 10}, {0, 12}}, PlotStyle -> Hue[0]];
(* Plot the solutions to the linear and the non-linear equations *)
Show[plny2, plny3, PlotLabel -> {"red = ny2=", "blue = ny3"},
AxesLabel -> {x, "ny[x]"}]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_117_0.png)

NDSolve 是求解一个或一组微分方程的非常强大的方法。它可用于复杂的常微分方程以及求解偏微分方程。我们已使用它来求解简单方程，且所有选项均设置为默认值。然而，对于更困难的问题，能够更改选项使其更有可能找到解。请参阅 NDSolve 以了解这些选项及其更改方法。

## NDSolve

符号

NDSolve[eqns, u, {x, x_min, x_max}] 为自变量 x 在 x_min 到 x_max 范围内的函数 u 求解常微分方程 eqns 的数值解。

NDSolve[eqns, u, {x, x_min, x_max}, {y, y_min, y_max}] 在矩形区域上求解偏微分方程 eqns。

NDSolve[eqns, u, {x, y} ∈ Ω] 在区域 Ω 上求解偏微分方程 eqns。

NDSolve[eqns, u, {t, t_min, t_max}, {x, y} ∈ Ω] 在区域 Ω 上求解时相关偏微分方程 eqns。

NDSolve[eqns, {u_1, u_2, ...}, ...] 求解函数 u_i。

文档 本地 | Web

选项 -> AccuracyGoal -> Automatic ... (共 16 个)

属性 {Protected}

全名 System`NDSolve

## NonlinearModelFit

建模的另一种强大方法是使用函数 NonlinearModelFit。使用此函数，我们可以将非线性数据拟合到我们自己选择的函数。语法如下：

```
NonlinearModelFit[Data, Model, Parameters, IndependentVariable]
```

与其他函数一样，有许多不同的选项可以更改，以使拟合过程对于任何给定问题或数据集更加稳健。为了了解如何使用 NonlinearModelFit，让我们回到刚才求解的微分方程：

∂t y[x] + C1 y[x]^2 == Sin[x], y[0] == y0

我们可以使用此方程的解生成一个数据集，然后拟合到一个函数。在此示例中，我们将数据拟合到傅里叶级数。通过此示例，我们将很好地掌握如何使用 Mathematica 进行非线性拟合，并且还可以一路上学习一些其他新技巧。

首先，我们可以重新求解该方程：

```
(* Clear all parameters and variables *)
```

```
Clear[a0, t, b, c, e, f, ny3]
```

```
Clear[z1, y0]
```

