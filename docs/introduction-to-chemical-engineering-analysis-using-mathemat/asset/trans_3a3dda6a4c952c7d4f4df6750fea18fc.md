

> (* 此处我们将所有行一起显示。无论代表 RHS 的行在哪里与代表 LHS 的水平线相交，我们就有解 *)

+   {2.04376, 5.59119, 9.90842, 14.6685, 19.635}

![](img/569f825c09fd7a09537e25a7bcf35cf2_205_0.png)

这种方法虽然有趣，但与通过数值求解问题所能获得的结果相比，显得有些过时。

然而，要进行数值求解，我们实际上执行的是完全相同的计算：我们选择一个液位值，计算左侧，然后对得到的方程关于时间进行反向求解。为此，我们使用命令 NSolve。该过程的示例在 h = 2.5 英尺的中点处给出：

```
Clear[h, L, R, qf]
h = 2.5
L = 20; (* Parameter values *)
R = 5;
qf = 10;
```

```
NSolve \left[ \frac{1}{2} \sqrt{(2R - h)h} \left( -R + \frac{2R^2 \text{ArcTan} \left[ \frac{\sqrt{h}}{\sqrt{2R - h}\sqrt{h}} \right]}{\sqrt{2R - h}\sqrt{h}} \right) + h == \frac{q t}{2L} \right]
```

```
(* Here NSolve will solve for the time at which the two sides of the equation are equal *)
```

2.5

```
{{t -> 30.7092}}
```

求解后我们发现，精确时间为 30.7 分钟。（我们可以通过将命令包裹在 NumberForm 中来让 Mathematica 限制有效数字。）当然，我们真正想看到的是该水箱液位随时间变化的图表。为此，我们需要对许多不同的液位重复此过程，然后绘制得到的时间和液位对。

```
L = 20;
```

```
R = 5; (* Parameters *)
```

```
q = 10;
```

```
Print["Here are the time values"]
```

```
ntimes = Table[NSolve \left[ \frac{1}{2} \sqrt{(2R - h)h} \left( -R + \frac{2R^2 \text{ArcTan} \left[ \frac{\sqrt{h}}{\sqrt{2R - h}\sqrt{h}} \right]}{\sqrt{2R - h}\sqrt{h}} \right) + h == \frac{q t}{2L} \right], \{h, .005, 5, .25\} ]
```

```
(* ^ We are repeating the previous calculation from a level of 0.005 to 5 ft with 0.25 ft increments, it gives a list of time values for each h value *)
```

```
Print[
```

```
"Here are the levels corresponding to the time values from above"]
```

```
levels = Table[h, {h, .005, 5, .25}]
```

```
(* Creates a corresponding list of the h values *)
```

```
Print["These are the dyads of time and level"]
timeleveldat =
Transpose[
Partition[Join[Flatten[t /. ntimes], levels],
Length[levels]]]
```

```
(* ↑ The times and their corresponding h values must be joined, then flattened, partitioned and transposed to be in the proper form for ListPlot ↓ *)
```

```
pllevdat = ListPlot[timeleveldat,
PlotStyle -> {PointSize[0.01], Hue[0.08]},
AxesLabel -> {"t/min", "h[t]/ft"}];
```

```
(* ↑ Here we plot the time – level pairs, but we suppress the output with “;” so that we can Show it with a horizontal line that at the maximum level in the tank and the cutoff for our solution. ↓ *)
```

```
Print[
"This is the plot of the dyads we computed and the maximum level in the tank"]
Show[pllevdat,
Epilog -> {RGBColor[0, 0, 1], Line[{{0, 5}, {80, 5}}]}]
```

```
(* Epilog does as its name suggests, in this case it adds the line for the maximum level of the tank, RGBColor is set to generate a blue line *)
```

以下是时间值

```
{{(t -> 0.00298098), (t -> 1.07753)}, {(t -> 2.97999), (t -> 5.40505)},
{(t -> 8.23512)}, {(t -> 11.399)}, {(t -> 14.8464)}, {(t -> 18.5388)},
{(t -> 22.4448)}, {(t -> 26.5381)}, {(t -> 30.7959)}, {(t -> 35.1977)},
{(t -> 39.7253)}, {(t -> 44.3618)}, {(t -> 49.0915)}, {(t -> 53.8996)},
{(t -> 58.772)}, {(t -> 63.6951)}, {(t -> 68.656)}, {(t -> 73.6418)}}
```

以下是与上述时间值对应的液位

(0.005, 0.255, 0.505, 0.755, 1.005, 1.255, 1.505, 1.755, 2.005, 2.255, 2.505, 2.755,
3.005, 3.255, 3.505, 3.755, 4.005, 4.255, 4.505, 4.755)

以下是时间和液位的配对

{([0.00298098, 0.005], [1.07753, 0.255], [2.97999, 0.505], [5.40505, 0.755], [8.23512, 1.005],
(11.399, 1.255), [14.8464, 1.505], [18.5388, 1.755], [22.4448, 2.005], [26.5381, 2.255],
(30.7959, 2.505), [35.1977, 2.755], [39.7253, 3.005], [44.3618, 3.255], [49.0915, 3.505],
[53.8996, 3.755], [58.772, 4.005], [63.6951, 4.255], [68.656, 4.505], [73.6418, 4.755})

这是我们计算的配对及水箱最大液位的图表

![](img/569f825c09fd7a09537e25a7bcf35cf2_208_0.png)

创建这些点很麻烦。我们可能需要一个随时可用的液位随时间变化的图表，以便随时查找液位或反之亦然。此时合理的做法是将这些点拟合为时间函数。我们可以使用简单的幂律 h[t] = a t^n 中的两个参数来实现：

# timeleveldat

{([0.00298098, 0.005], [1.07753, 0.255], [2.97999, 0.505], [5.40505, 0.755], [8.23512, 1.005],
(11.399, 1.255), [14.8464, 1.505], [18.5388, 1.755], [22.4448, 2.005], [26.5381, 2.255],
(30.7959, 2.505), [35.1977, 2.755], [39.7253, 3.005], [44.3618, 3.255], [49.0915, 3.505],
[53.8996, 3.755], [58.772, 4.005], [63.6951, 4.255], [68.656, 4.505], [73.6418, 4.755])

```
Clear[a, t, n]
FindFit[timeleveldat, at^n, {a, n}, t]
(* FindFit has the syntax of [data, model, parameters, independent variables ] *)
(a -> 0.21636, n -> 0.716687)
```

我们现在已经对一个模型进行了拟合，新的拟合函数简单且显式，但具有特定性。它表明，对于这个半圆水箱装置，液位作为时间函数密切遵循以下表达式：

```
hsc[t_]:=0.216 t^0.717
(* The fitted function of time *)
Plot[hsc[t], {t, 0, 80},
AxesLabel -> {"t/min", "h [t] / ft"}];
(* The plot of the fitted function, suppressed *)
Show[% , pllevdat,
Epilog -> {RGBColor[0, 1, 0], Line[{{0, 5}, {80, 5}}]}]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_209_0.png)

当 a 取 0.216、n 取 0.716 时，我们得到与数据非常吻合的拟合。值得注意的是，这个统计推导的函数拟合效果如此之好，却并未让我们深入了解实际发生了什么。

## 球形水箱

以下是填充球形水箱的一个简单案例。流入水箱的液体流量同样是常数，我们希望能够预测液位作为时间的函数。

![](img/569f825c09fd7a09537e25a7bcf35cf2_210_0.png)

总质量平衡语句如常：

```
dV[r[t]]/dt = q
```

体积的微分变化与液位的微分变化：

```
dV[r[t]] = Adh[t] = pi*r[t]^2*dh[t]
```

因此

```
r[t]^2 * dh[t]/dt = q/pi
```

接下来，需要 r[t] 和 h[t] 之间的关系。球体圆形面左下角的三角形斜边为 R，两条直角边分别为 r[t] 和 R - h[t]。与半圆柱槽的情况一样，可以将勾股定理应用于这个直角三角形，得到：

```
R^2 = r[t]^2 + (R - h[t])^2
```

同样，我们可以用 h[t] 表示 r[t]：

```
Remove[R, r, h]
Solve[R^2 == r[t]^2 + Expand[(R - h[t])^2], r[t]]
{{r[t] -> -Sqrt[2 R - h[t]] Sqrt[h[t]]}, {r[t] -> Sqrt[2 R - h[t]] Sqrt[h[t]]}}
```

回到微分方程，我们将此结果代入 r[t]。然后我们需要求解 h[t]：

$$\sqrt{2Rh[t] - h[t]^2} \frac{dh[t]}{dt} = \frac{q}{\pi}$$

这正是我们在上一个半圆柱槽问题中遇到的同一个方程：

$$\sqrt{2Rh[t] - h[t]^2} \frac{dh[t]}{dt} = \frac{q}{2L}$$

求解方法将相同。主要区别在于水箱现在是轴对称的，如同圆锥水箱一样，这导致右侧出现 $\pi$ 而不是 $2L$。请回顾，球体是通过将半圆形面绕中心轴旋转 $\pi$ 弧度形成的。半圆柱水箱是通过将相同的半圆形面沿直线平移距离 L 构建的。这种对称性非常有趣，在求解更复杂的问题时将很有用，但此时我们只是顺便指出它们。

总结本节，尽管我们考察的不同几何形状下液位作为时间函数各不相同，但如果输入流量恒定且相同，那么无论几何形状如何，水箱中的体积始终相同。我们考察的不同几何形状引发的问题，可以看作是方程左侧的问题。注意到这一点，我们回顾，在这些情况下，控制体积由容器本身界定，容器中的积累量是方程的左侧。因此，容器的几何形状体现在那里是合理的。一切都很吻合。最后，水箱的几何形状可以通过设计进行操纵，使水箱成为一台模拟计算机。我们看到了如何这样做来求平方根和立方根。还可以找到其他几何形状，以提供其他时间依赖关系，这些可能值得考虑。

## 在圆盘上沉积聚合物涂层

在许多工业过程中，一种材料被沉积到另一种材料上。从不粘煎锅的制造到计算机芯片，这种过程很常见。这里我们将考虑从喷嘴向下方移动的带材沉积流体。在这个特定过程中，底材以某个速度 $v_z$ 在喷雾喷嘴下方平移。同时，含有聚合物的小液滴喷雾撞击底材。液滴是通过在喷雾枪中对液体混合物进行超声处理产生的。超声处理的作用不仅

