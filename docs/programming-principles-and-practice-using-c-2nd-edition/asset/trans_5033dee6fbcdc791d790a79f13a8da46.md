

- 17. C++ 标准库中定义的异常，例如 exception、runtime_error 和 out_of_range（§5.6.3），被组织成一个类层次结构（带有一个有用的虚函数 what()），该函数返回一个字符串，声称解释出了什么问题。请查阅你的信息来源，了解 C++ 标准异常类层次结构，并绘制其类层次结构图。

## 后记

软件的理想不是构建一个能做所有事情的单一程序。理想是构建大量紧密反映我们概念的类，它们协同工作，使我们能够优雅地构建应用程序，付出最小的努力（相对于任务的复杂性），具有足够的性能，并且对产生的结果是正确的有信心。这样的程序是可理解和可维护的，而仅仅为了尽快完成特定工作而随意拼凑的代码则不是。类、封装（由 private 和 protected 支持）、继承（由类派生支持）和运行时多态性（由虚函数支持）是我们用于构建系统的最强大工具之一。

## 绘制函数和数据

> 最好是好的敌人。
> ——伏尔泰

如果你从事任何经验性领域，你需要绘制数据图。如果你从事任何使用数学建模现象的领域，你需要绘制函数图。本章讨论此类图形的基本机制。一如既往，我们展示这些机制的用法，并讨论其设计。关键示例是绘制一个参数的函数以及显示从文件读取的值。

- 15.1 简介
- 15.2 绘制简单函数
- 15.3 函数
- 15.3.1 默认参数
- 15.3.2 更多示例
- 15.3.3 Lambda 表达式
- 15.4 坐标轴
- 15.5 近似
- 15.6 绘制数据
- 15.6.1 读取文件
- 15.6.2 布局
- 15.6.3 缩放数据
- 15.6.4 构建图形

### 15.1 简介

与如果可视化成为你的主要职业时你将使用的专业软件系统相比，这里介绍的设施很原始。我们的主要目标不是输出的优雅，而是理解如何生成此类图形输出以及所使用的编程技术。你会发现，这里介绍的设计技术、编程技术和基本数学工具比所介绍的图形设施具有更长期的价值。因此，请不要太快地浏览代码片段——它们包含的有趣内容远不止它们计算和绘制的形状。

### 15.2 绘制简单函数

让我们开始。让我们看看我们可以绘制什么以及绘制它们需要什么代码。特别是，看看所使用的图形接口类。首先，这里是一个抛物线、一条水平线和一条斜线：

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_553_0.png)

实际上，由于本章是关于绘制函数的，那条水平线不只是一条水平线；它是绘制函数所得到的结果：

```
double one(double) { return 1; }
```

这是我们能想到的最简单的函数：它是一个带有一个参数的函数，对于每个参数都返回 1。由于我们不需要该参数来计算结果，因此无需为其命名。对于每个作为参数传递给 one() 的 x，我们得到 y 值 1；也就是说，该线由所有 x 的 (x,y)==(x,1) 定义。

像所有初学者的数学论证一样，这有些琐碎和吹毛求疵，所以让我们看看一个稍微复杂一点的函数：

```
double slope(double x) { return x/2; }
```

这是生成斜线的函数。对于每个 x，我们得到 y 值 x/2。换句话说，(x,y)==(x,x/2)。两条线相交的点是 (2,1)。

现在我们可以尝试更有趣的东西，即这本书中似乎反复出现的平方函数：

```
double square(double x) { return x*x; }
```

如果你还记得高中几何（即使你不记得），这定义了一个抛物线，其最低点在 (0,0)，关于 y 轴对称。换句话说，(x,y)==(x,x*x)。因此，抛物线与斜线接触的最低点是 (0,0)。

这里是绘制这三个函数的代码：

```
constexpr int xmax = 600;    // window size
constexpr int ymax = 400;

constexpr int x_orig = xmax/2;   // position of (0,0) is center of window
constexpr int y_orig = ymax/2;
constexpr Point orig (x_orig,y_orig);

constexpr int r_min = -10;   // range [-10:11]
constexpr int r_max = 11;

constexpr int n_points = 400;  // number of points used in range

constexpr int x_scale = 30;  // scaling factors
constexpr int y_scale = 30;
```

```
Function s (one,r_min,r_max,orig,n_points,x_scale,y_scale);
Function s2 (slope,r_min,r_max,orig,n_points,x_scale,y_scale);
Function s3 (square,r_min,r_max,orig,n_points,x_scale,y_scale);
```

```
win.attach(s);
win.attach(s2);
win.attach(s3);
win.wait_for_button();
```

首先，我们定义一堆常量，这样就不必在代码中到处撒“魔法常量”。然后，我们创建一个窗口，定义函数，将它们附加到窗口，最后将控制权交给图形系统来进行实际绘制。

除了三个函数 s、s2 和 s3 的定义外，所有这些都是重复和“样板代码”：

```
Function s (one,r_min,r_max,orig,n_points,x_scale,y_scale);
Function s2 (slope,r_min,r_max,orig,n_points,x_scale,y_scale);
Function s3 (square,r_min,r_max,orig,n_points,x_scale,y_scale);
```

每个 `Graph_lib` 指定如何在窗口中绘制其第一个参数（一个接受一个 `double` 参数并返回 `double` 的函数）。第二个和第三个参数给出 x 的范围（要绘制的函数的参数）。第四个参数（这里是 orig）告诉 `function` 原点 (0,0) 应位于窗口中的何处。

如果你觉得许多参数令人困惑，我们同意。我们的理想是尽可能少的参数，因为太多参数会令人困惑并为错误提供机会。但是，在这里我们需要它们。我们将在以后解释最后三个参数（§15.3）。但是，首先，让我们为我们的图表加上标签：

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_555_0.png)

我们总是努力使我们的图表自解释。人们并不总是阅读周围的文本，好的图表会被移动，因此周围的文本“丢失”。我们作为图片本身一部分放入的任何内容最有可能被注意到，并且——如果合理的话——最有可能帮助读者理解我们正在显示的内容。在这里，我们只是在每个图表上放置一个标签。“标记”的代码是三个 Text 对象（参见 §13.11）：

```
Text ts (Point(100,y_orig-40),"one");
Text ts2 (Point(100,y_orig+y_orig/2-20),"x/2");
Text ts3 (Point(x_orig-100,20),"x*x");
win.set_label("Function graphing: label functions");
win.wait_for_button();
```

从本章开始，我们将省略将形状附加到窗口、为窗口加标签以及等待用户点击“下一步”的重复代码。

但是，那张图片仍然不可接受。我们注意到 s2 在 (0,0) 处与 s3 相切，而 one 在 (2,1) 处与 s3 相交，但这太微妙了；我们需要坐标轴来给读者一个关于正在发生什么的明确线索：

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_556_0.png)

坐标轴的代码是两个 Axis 对象（§15.4）：

```
constexpr int xlength = xmax-40;    // make the axes a bit smaller
constexpr int ylength = ymax-40;

Axis x (Axis::x,Point(20,y_orig),
    xlength, xlength/x_scale, "one notch == 1");
Axis y (Axis::y,Point(x_orig,ylength+20),
    ylength, ylength/y_scale, "one notch == 1");
```

使用 xlength/x_scale 作为刻度数可确保一个刻度表示 1、2、3 等值。坐标轴在 (0,0) 处交叉是惯例。如果你更喜欢它们沿左边和底边（这与数据显示的惯例一致，参见 §15.6），你当然可以这样做。区分坐标轴和数据的另一种方法是使用颜色：

```
x.set_color(Color::red);
y.set_color(Color::red);
```

我们得到

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_557_0.png)

这是可以接受的，不过出于美观原因，我们可能希望顶部有一些空白空间，以匹配底部和两侧。将 x 轴的标签进一步向左推可能也是个更好的主意。我们留下这些瑕疵是为了能够提及它们——总是有更多美学细节我们可以改进。程序员艺术的一部分是知道何时停止，并将节省的时间用于更好的事情（例如学习新技术或睡眠）。记住：“最好是好的敌人。”

### 15.3 函数

Function 图形接口类定义如下：

```
struct Function : Shape {
// if the function parameters are not stored
```

