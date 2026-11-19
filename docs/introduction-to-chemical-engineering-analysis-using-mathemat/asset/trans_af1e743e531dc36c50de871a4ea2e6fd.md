

![](img/569f825c09fd7a09537e25a7bcf35cf2_78_0.png)

最后，我们可以通过在 Show 命令中调用 ListPlot、plgdataset 和 Plot、plflg，将数据点和这条线放在同一张图上：

```
Show[plflg, plgdataset]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_78_1.png)

这看起来不错，但当线穿过数据点时，数据点很难看清，而且我们应该给坐标轴加上标签。我们可以增大数据点的半径，使其显示得更清晰，也可以改变穿过点的线的颜色。为了完成这两项任务，我们介绍 PlotStyle、PointSize 和 Hue 命令。了解这些命令的作用以及所需语法和参数的一种方法是使用 "?" 命令。具体来说，每当你不确定某个命令的作用或要求时，输入两个问号后跟命令名称即可。我们现在就对这三个命令分别试一下：

### ?PlotStyle

符号
PlotStyle 是绘图及相关函数的一个选项，用于指定对象绘制的样式。

### ?PointSize

符号
PointSize[d] 是一个图形指令，指定随后的点（如果可能）将以直径为 d 的圆形区域显示。直径 d 以绘图总宽度的分数给出。
文档 本地 | Web >
属性 {Protected, ReadProtected}
全名 System`PointSize

### ?Hue

符号
Hue[h] 是一个图形指令，指定随后的对象将以与色相 h 对应的颜色显示。Hue[h, s, b] 以色相、饱和度和亮度来指定颜色。
Hue[h, s, b, a] 指定不透明度 a。
文档 本地 | Web >
属性 {Protected, ReadProtected}
全名 System`Hue

回到 ListPlot 和 Plot，我们可以分别在每个中将 PlotStyle 与 PointSize 和 Hue 结合使用，以使图表更易于解读和理解：

```
pllgdataset = ListPlot[lgdataset, PlotStyle -> PointSize[0.015]]
```

(* Replotting the data with larger points *)

![](img/569f825c09fd7a09537e25a7bcf35cf2_80_0.png)

```
pltflg = Plot[flg, {x, 0, 50}, PlotStyle -> Hue[0]]
```

(* Replotting the best fit line in red *)

![](img/569f825c09fd7a09537e25a7bcf35cf2_80_1.png)

```
Show[pllgdataset, pltflg](* Showing the data and the line again together *)
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_81_0.png)

这比之前好多了，但我们仍然应该给 x 轴和 y 轴加上标签，为什么不把它们称为 t（表示时间）和 Log[Y(t)（表示位置 Y 作为时间函数的对数）呢？为此，我们需要 AxesLabel 命令，它具有以下属性：

### ??AxesLabel

![](img/569f825c09fd7a09537e25a7bcf35cf2_81_1.png)

我们将把每个轴的标签放在一组花括号内，然后再放在引号内，这样它们就不会被解释为要计算的函数，而仅仅是字符串。

```
Show[pllgdataset, pltflg, AxesLabel -> {t, "Log[Y(t)]"}(* Add axes labels *)
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_82_0.png)

Plot 和 ListPlot 之间还有另一个有用的区别，尤其是在探索函数行为时。例如，如果我们有兴趣观察 x Sin[x]^2 这样的函数，可以从 Plot 命令开始，渲染结果如下：

```
Plot[x Sin[x]^2, {x, 0, 1000}]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_82_1.png)

点太多，图形只不过是一个边缘粗糙的三角形。相反，使用 ListPlot 可以渲染同一个函数，并看到更多的结构。

```
fnewdata = Table[{x, x Sin[x]^2}, {x, 0, 1000, .5}];
```

```
ListPlot[fnewdata]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_83_0.png)

然后我们可以采用同一个函数，并询问如果乘以 Cos[x] 然后乘以 Cos[x]^2，这种行为会如何变化：

```
Table[{x, x Sin[x]^2 Cos[x]}, {x, 0, 1000, 0.25}];
```

```
ListPlot[%]
```

```
Table[{x, x Sin[x]^2 Cos[x]^2}, {x, 0, 1000, 0.25}];
```

```
ListPlot[%]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_84_0.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_84_1.png)

或者，也许我们好奇将 x 的幂从 1 提高到 2 再到 5 会产生什么效果：

```
Table[{x, x Sin[x]^2 Cos[x]}, {x, 0, 1000, 0.25}];
```

```
ListPlot[%]
```

```
Table[{x, x^2 Sin[x]^2 Cos[x]}, {x, 0, 1000, 0.25}];
```

```
ListPlot[%]
```

```
Table[{x, x^5 Sin[x]^2 Cos[x]}, {x, 0, 1000, 0.25}];
```

```
ListPlot[%]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_85_0.png)

这里我们来看一般函数 Sin[x]^j Cos[x]^m Tan[x]^n 的变体：

```
Table[{x, Sin[x]^2 Cos[x] Tan[x]}, {x, 0, 1000, 0.25}];
```

```
ListPlot[%]
```

```
Table[{x, Sin[x]^2 Cos[x]^2 Tan[x]}, {x, 0, 1000, 0.25}];
```

```
ListPlot[%]
```

```
Table[{x, Sin[x]^2 Cos[x]^2 Tan[x]^2}, {x, 0, 1000, 0.25}];
```

```
ListPlot[%]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_86_0.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_86_1.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_87_0.png)

为了总结本节，让我们比较 Sin[x]/x 与 Sin[RandomReal[x]]/RandomReal[x]。首先我们将使用 Plot，然后使用 ListPlot 来查看差异，并对每个数据集进行傅里叶变换，再绘制绝对值的平方，以了解我们可以学到关于规律性和行为的什么：

```
Plot[Sin[x]/x, {x, 0.1, 1000}]
```

```
Table[{x, Sin[x]/x}, {x, 0.1, 1000, .25}];
```

```
ListPlot[%]
```

```
ListPlot[%, Joined -> True]
```

```
Fourier[%], FourierParameters -> {1, 1}];
```

```
Abs[%]^2;
```

```
ListPlot[Abs[%]^2, Joined -> True]
```

```
Plot[Sin[RandomReal[x]]/RandomReal[x], {x, 0.1, 1000}]
```

```
Table[{x, Sin[RandomReal[x]]/RandomReal[x]}, {x, 0.1, 1000, 0.25}];
```

```
ListPlot[%]
```

```
ListPlot[%, Joined -> True]
```

```
Fourier[%], FourierParameters -> {1, 1}];
```

```
Abs[%]^2;
```

### ListPlot[Abs[%]^2, Joined -> True]

![](img/569f825c09fd7a09537e25a7bcf35cf2_88_0.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_88_1.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_89_0.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_89_1.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_90_0.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_90_1.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_91_0.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_91_1.png)

函数 \(\frac{\text{Sin}[x]}{x}\) 是一个连续递减的函数（sinc 函数）。Plot 与 ListPlot 渲染效果的比较非常有趣，后者更赏心悦目。当我们重新绘制 ListPlot 并强制将点连接起来时，渲染结果看起来与 Plot 得到的结果完全一样，正如它应该的那样。事实上，它们并不不同，只是看起来不同。傅里叶变换的结果相对不出人意料，结果的线性表明该函数本身相当规则。更有趣的结果是涉及 RandomReal 的结果，它生成 0 到 1 之间的随机数。结果与递增实数的情况相似，但显然不相同。与第一种情况一样，当点被连接时，结果看起来与 Plot 得到的结果相同。傅里叶变换看起来像是在非随机情况的傅里叶变换周围的随机游走。

读者可能会问，这重要吗？答案是这些特定的结果可能并不重要，对于那些更擅长进行心理可视化的人来说，他们可能预料到了。然而，重要的是，使用 Mathematica 并只需少量编程，就可以非常轻松地开始进行数学实验。这很重要，因为构建小型学习模型，然后分析和阐述它们，使我们能够建立起视觉化和直观的理解。虽然构建直观理解对纯数学可能有用也可能没用，但对于进行物理科学和工程来说，它无疑是重要的。最后，而且毫不抱歉地说，使用 ListPlot 渲染这些函数既美丽又迷人。它们具有某种审美吸引力，必定能满足大脑寻找模式的欲望。审美与科学一直相伴相行，因此能够即时沉浸其中可能也很重要，而且纯粹是有趣的。这是数学在其最原始状态下的乐趣！

使用 Mathematica 的众多好处之一是，只需少量代码，一个人就可以轻松地开始进行“实验”数学。例如，假设一名学生想要探索基于 Sin[x] 和 Cos[x] 的函数族，这很容易做到。我们从 Sin 函数开始，它具有众所周知且可预测的周期性行为：

