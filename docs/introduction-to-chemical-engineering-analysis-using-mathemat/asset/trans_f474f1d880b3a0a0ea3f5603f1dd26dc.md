

图表是此问题的关键。该三角形的一条直角边为 r[t]，另一条为 R - h[t]，而这条线是斜边。勾股定理将这三者联系起来：

R^2 = (R - h[t])^2 + r[t]^2

求解关于 h[t] 的 r[t]：

```
Solve [R ^ 2 == Expand [(R - h[t]) ^ 2] + r[t] ^ 2, r[t]]
```

```
{{ {r[t] -> -Sqrt[2 R h[t] - h[t]^2]}, {r[t] -> Sqrt[2 R h[t] - h[t]^2]} }}
```

第一个解不符合物理实际，因此我们将第二个解代入 dV[t] 的表达式中：

dV[t] = A[t] dh[t]
= 2 L r[t] dh[t]
= 2 L Sqrt[2 R h[t] - h[t]^2] dh[t]

将其代入总质量平衡（假设所有密度在各处均恒定且相等），我们得到：

Sqrt[2 R h[t] - h[t]^2] dh[t]/dt = qf / 2L

求解此方程，我们可以求助于 DSolve：

```
Clear[t, h, qf, R, L]
```

```
DSolve[{Sqrt[2 R h[t] - h[t]^2] == ..., h[0] == 0}, h[t], t]
```

..DSolve：对于通解的某些分支，给定的边界条件会导致空解。

当生成此错误消息时，Mathematica 文档告诉我们：“当方程不完整无法指定解，或方程不一致时，将生成此消息。”

这可能发生的原因之一是解从零开始的初始条件开始，这会导致除以零的问题。如果我们重新设置初始条件，使其从某个尚未指定的值 h0 开始，则可能会找到解，如下所示：

```
Clear[r, h, qf, R, L]
```

```
DSolve[{{Sqrt[2 R h[t] - h[t]^2] ==, h[0] == h0}, h[t], t]
```

{{ {h[t] -> InverseFunction[1/2 Sqrt[-1 (-2 R + #1)] (-R + #1 - (2 R^2 Log[Sqrt[#1] + Sqrt[-2 R + #1]])/(Sqrt[#1] Sqrt[-2 R + #1])] &), [ (Sqrt[-h0 (h0 - 2 R)] (h0^(3/2) Sqrt[h0 - 2 R] - Sqrt[h0] Sqrt[h0 - 2 R] R - 2 R^2 Log[Sqrt[h0] + Sqrt[h0 - 2 R]]) / (2 Sqrt[h0] Sqrt[h0 - 2 R]) + (t qf)/(2 L) ] } }}

这是一个结果，但由于涉及 InverseFunction 和 PureFunctions，我们无法轻易实现，替代方案是进行积分。

右侧的原函数显而易见：

\(\int \frac{q_f}{2L} dt\)

\(\frac{q_f t}{2L}\)

左侧是形式为 \(\int \sqrt{ax^2 + bx + c} dx\) 的积分，如果是不定积分，则易于积分，即原函数：

```
Clear[x, a, b, c]
```

\(\int \sqrt{ax^2 + bx + c} dx\)

\(\frac{(b + 2ax)\sqrt{c + x(b + ax)}}{4a} - \frac{(b^2 - 4ac) \log[b + 2ax + 2\sqrt{a}\sqrt{c + x(b + ax)}]}{8a^{3/2}}\)

我们可以按如下方式求左侧的原函数：

\(\int \sqrt{2 R h[t] - h[t]^2} dh[t]\)

\(\frac{1}{2} \sqrt{-h[t](-2R + h[t])} \left( -R - \frac{R^2 \text{ArcTan}[\frac{R - h[t]}{\sqrt{2R - h[t]}\sqrt{h[t]}}]}{\sqrt{2R - h[t]}\sqrt{h[t]}} + h[t] \right)\)

这看起来好一些，我们可以看到，虽然这不是一个简单的函数，但也并不十分复杂。然而，它确实有一些复杂之处。

请记住，在此问题中，水槽的端面是半圆形的。这意味着当水槽满时，液位将达到最大值，等于半圆端面的半径 R。我们推导出的解中包含这个分数：

\frac{R^2 \text{ArcTan} \left[ \frac{R - h[t]}{\sqrt{2 R - h[t]} h[t]} \right]}{\sqrt{(2 R - h[t]) h[t]}}

当 h[t] = R 时，该分数会趋于无穷大。我们还看到，初始条件 h[0] = 0 也是一个问题。同样，分数会趋于无穷大。我们现在还可以看到，InverseFunction 就是反正切函数。那么我们有什么？我们有一个在 h[0] = 0 和 h[t] = R 之间有效，但在两个端点处无效的解。在表达式行为良好的区域，无法对 h[t] 进行显式求解，我们得到的是 h[t] 的隐式解。

一种方法是使用隐式解来数值或图形求解 h[t]。图形方法今天不常用，但值得举例说明，因为它能加强对函数及其产生的数字的良好“感觉”。我们将首先看图形解。如你无疑记得，该方法是找到使等式两边相等的该方程的解。我们可以将每一边视为两个不同函数的陈述，它们在某些点相交；这些交点即为解。如果我们绘制这两个函数的图像，就可以找到这些点。在 Mathematica 中做这件事非常容易，如下所示。

设油箱半径为 5 英尺，长度为 26 英尺。我们应先求出油箱的总体积，以便为流量选择一个数值，使其不需要太长时间就能在油箱液位产生真正变化。为了求最大体积，我们希望对以下方程进行积分：左边从 0 到 Vmax，右边从 0 到 hmax = R：

dV[t] == 2 L \sqrt{2 R h[t] - h[t]^2} dh[t]

```
Clear[v, L, R, h, t]
\int_0^{Vmax} dv[t] == \int_0^R 2 L \sqrt{2 R h[t] - h[t]^2} dh[t] //
Simplify
Vmax == L \sqrt{-R^2} \left( 2 \sqrt{R^2} \log \left[ \sqrt{-R} + \sqrt{R} \right] - R \log [-2 R] \right)
```

这个结果不是我们期望的，它是积分的更一般解的产物。我们希望得到 R 为正值（即大于零）的解。我们可以在此引入 Assuming。我们将其包裹在右边，并插入 R > 0：

```
\int_0^{Vmax} dv[t] == Assuming [ R > 0, \int_0^R 2L \sqrt{2Rh[t] - h[t]^2} dh[t] ]
```

```
Vmax == \frac{1}{2} L \pi R^2
```

最大体积结果正好是我们所知道的，即圆形端面面积的一半乘以水槽长度。这对我们迄今的所有工作提供了非常好的验证。

```
Vmax[R_, L_] := N[\frac{1}{2} L \pi R^2]
```

```
Vmax[5, 26](*5 feet radius and 26 feet in length *)
```

1021.02

这个半圆水槽的体积略超过 1000 ft^3。我们可以选择 10 ft^3 min^-1 作为合理的流量。溢出到最大容量的时间大约为 100 分钟。为了以图形方式求解问题，我们将等式左边和右边写成两个独立的函数。然后选择一个 h 值，将其绘制为水平线，而将右边作为时间的函数进行绘制。交点给出了在所选参数值下达到该液位的时间。我们会选择另一个 h 值，并通过新图像找到新的 t 值。在开始之前，值得注意的是 h[t] 的大小绝不能超过 R，否则将不符合物理实际。无论是否符合物理实际，在等式左边为 h 代入错误超过 R 的值都非常容易。如果这样做，数学将通过给出虚数（复数）解来告知我们的错误。

```
lhs[h_] := N [ \frac{1}{2} \sqrt{(2R - h)h} \left( -R + \frac{2R^2 ArcTan \left[ \frac{\sqrt{h}}{\sqrt{2R - h}} \right]}{\sqrt{2R - h}\sqrt{h}} + h \right) ]
```

```
(* The left-hand side as function of h *)
```

```
rhs[t_] := \frac{q}{2L}t
(* The right-hand side as a function of time *)

L = 26;
R = 5; (* Parameters *)
q = 10;
lhs[2.5]
```

```
Graphics[{RGBColor[1, 0, 0],
Line[{{0, lhs[2.5]}, {50, lhs[2.5]}}]}];
```

```
Plot[{rhs[z]}, {z, 0, 50}, PlotStyle -> Hue[0.6]]
```

```
Show[%, %%, AxesLabel -> {"t/min", "LHS==RHS"}]
```

7.67731

![](img/569f825c09fd7a09537e25a7bcf35cf2_203_0.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_204_0.png)

从中我们可以看到，液位的一半点将在略超过 40 分钟时出现。我们可以在 40 分钟附近重新绘制以获得更准确的结果，但正如我们将看到的，有更好的方法。要找到从 1 英尺液位开始、以 1 英尺为步长的一组解，我们可以使用以下代码来创建所需的图形：

```
Table[lhs[h], {h, 1, 5, 1}]
```

```
(* These are the values of the left-hand side (LHS) for values of h from 1 to 5 in increments of 1 *)
```

```
Graphics[
Table[{RGBColor[5/5, .35, 0], Line[{{0, lhs[h]}, {80, lhs[h]}}]}, {h, 1, 5, 1}];
```

```
(* This gives us a series of horizontal lines of different colors at each of the five values of the LHS *)
```

```
Plot[{rhs[z]}, {z, 0, 80}, PlotStyle -> Hue[0.6]];
```

```
(* Here we plot the right-hand side (RHS) versus time, and then we suppress the output with "; *" *)
```

```
Show[%, %%, AxesLabel -> {"t/min", "LHS==RHS"}]

