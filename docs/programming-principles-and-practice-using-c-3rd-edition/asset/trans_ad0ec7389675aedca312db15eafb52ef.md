

- [6] 使用 Striped_rectangle 的技术定义一个 Striped_circle。
- [7] 使用 Striped_rectangle 的技术定义一个 Striped_closed_polyline（这需要一些算法上的创造性）。
- [8] 定义一个表示正八边形的类 Octagon。编写一个测试来测试它的所有函数（由你定义或从 Shape 继承而来）。
- [9] 定义一个类 Rounded，它类似于 Rectangle，只是带有圆角。使用你可以在 www.stroustrup.com/programming.html 的 PPP 支持代码中找到的类 Arc。测试它。
- [10] 定义一个类 Box，它是一个像 Rectangle 这样的封闭形状（因此具有填充颜色），只是带有圆角。使用你可以在 www.stroustrup.com/programming.html 的 PPP 支持代码中找到的类 Pie。
- [11] 定义一个 Group，它是 Shapes 的容器，对 Group 的各个成员应用合适的操作。提示：Vector_ref。使用 Group 定义一个跳棋（西洋跳棋）棋盘，其中棋子可以在程序控制下移动。
- [12] 定义一个类 Pseudo_window，尽可能使其看起来像一个 Window，无需费太大力气。它应该有圆角、标签和控制图标。也许你可以添加一些假的“内容”，例如图像。它不需要真正做任何事情。让它出现在 Simple_window 内是可以接受的（并且确实推荐的）。
- [13] 定义一个从 Shape 派生的 Binary_tree 类。将层数作为参数（levels=0 表示没有节点，levels=1 表示一个节点，levels=2 表示一个顶部节点带有两个带有两个子节点的节点，levels=3 表示一个顶部节点带有两个子节点，每个子节点又带有两个子节点，以此类推）。让一个节点由一个小圆表示。用线连接节点（按惯例）。附注：在计算机科学中，树通常从顶部节点向下生长（有趣但合乎逻辑地，常被称为根）。
- [14] 修改 Binary_tree，使用虚函数来绘制其节点。然后，从 Binary_tree 派生一个新类，覆盖该虚函数以使用不同的节点表示（例如三角形）。
- [15] 修改 Binary_tree，接受一个参数（或多个参数）以指示用于连接节点的线条类型（例如，向下的箭头或向上的红色箭头）。注意本练习和上一个练习如何使用两种替代方法使类层次结构更灵活、更有用。
- [16] 向 Binary_tree 添加一个操作，向节点添加文本。你可能需要修改 Binary_tree 的设计以优雅地实现这一点。选择一种识别节点的方式；例如，你可以给出字符串 "lrlr" 用于在二叉树中向左、向右、向左、向右、向左下导航（根节点将同时匹配初始 l 和初始 r）。
- [17] 定义一个带有四个虚函数 on()、off()、set_level(int) 和 show() 的 Controller 类。从 Controller 派生至少两个类。一个应该是一个简单的测试类，其中 show() 打印出类是设置为开启还是关闭以及当前级别是什么。第二个派生类应该以某种方式控制 Shape 的线条颜色；“级别”的确切含义由你决定。尝试找到第三个可以用这样的 Controller 类控制的“东西”。
- [18] C++ 标准库中定义的异常，例如 exception、runtime_error 和 out_of_range（§4.6.3），被组织成一个类层次结构（带有一个返回字符串的虚函数 what()，该字符串据说解释了哪里出错了）。搜索你的信息来源，了解 C++ 标准异常类层次结构，并绘制其类层次结构图。

## 后记

软件的理想不是构建一个能做所有事情的单一程序。理想是构建大量紧密反映我们概念的类，它们协同工作，使我们能够以优雅的方式构建应用程序，付出最小的努力（相对于任务的复杂性），具有足够的性能，并且对产生的结果是正确的有信心。这样的程序是可理解且可维护的，而仅仅是为了尽快完成特定工作而随意拼凑的代码则不是。类、封装（由 private 和 protected 支持）、继承（由类派生支持）和运行时多态性（由虚函数支持）是我们用于构建系统的最强大工具之一。

## 绘制函数和数据

> 最好是好的敌人。– 伏尔泰

如果你从事任何经验科学领域，你需要绘制数据图。如果你从事任何使用数学建模现象的领域，你需要绘制函数图像。本章讨论了此类图形的基本机制。一如既往，我们展示了这些机制的使用，并讨论了它们的设计。关键示例是绘制一个参数的函数以及显示从文件读取的值。

- §13.1 简介
- §13.2 绘制简单函数
- §13.3 Function
  - 默认参数；更多示例；Lambda 表达式
- §13.4 Axis
- §13.5 近似
- §13.6 绘制数据
  - 读取文件；常规布局；缩放数据；构建图形

### 13.1 简介

与你若将此类可视化作为主要职业时会使用的专业软件系统相比，这里介绍的设施很原始。我们的主要目标不是输出的优雅，而是理解如何生成此类图形输出以及所使用的编程技术。你会发现，这里介绍的设计技术、编程技术和基本数学工具比所介绍的图形设施具有更长期的价值。因此，请不要太快地浏览代码片段——它们包含的内容远不止它们计算和绘制的形状。

### 13.2 绘制简单函数

让我们开始。让我们看看我们可以绘制什么以及绘制它们需要什么代码。特别是，查看所使用的图形接口类。首先，这里是一个抛物线、一条水平线和一条斜线：

![](img/6af7720f6819df1efc73b9c641320024_394_0.png)

实际上，由于本章是关于绘制函数的，那条水平线不只是一条水平线；它是我们从绘制函数中得到的

```
double one(double) { return 1; }
```

这是我们能想到的最简单的函数：它是一个带有一个参数的函数，对于每个参数都返回 1。由于我们不需要该参数来计算结果，因此无需为其命名。对于每个作为参数传递给 one() 的 x，我们得到 y 值 1；也就是说，该线由所有 x 的 (x,y)==(x,1) 定义。

像所有初学者的数学论证一样，这有些琐碎和吹毛求疵，所以让我们看看一个稍微复杂一点的函数：

```
double slope(double x) { return 0.5*x; } // the slope is 0.5
```

这是生成斜线的函数。对于每个 x，我们得到 y 值 0.5*x。换句话说，(x,y)==(x,0.5*x)。两条线相交的点是 (2,1)。

现在我们可以尝试一些稍微有趣的东西，即这本书中反复出现的平方函数：

```
double square(double x) { return x*x; }
```

如果你记得高中几何（即使你不记得），这定义了一个抛物线，其最低点在 (0,0) 并且关于 y 轴对称。换句话说，(x,y)==(x,x*x)。因此，抛物线与斜线接触的最低点是 (0,0)。

以下是绘制这三个函数的代码：

```
constexpr int xmax = 600; // window size
constexpr int ymax = 400;

constexpr int x_orig = xmax/2; // position of (0,0) is center of window
constexpr int y_orig = ymax/2;
constexpr Point orig(x_orig,y_orig);

constexpr int r_min = -10; // range [-10:11]
constexpr int r_max = 11;

constexpr int n_points = 400; // number of points used in range

constexpr int x_scale = 30; // scaling factors
constexpr int y_scale = 30;

Simple_window win(Point(100,100),xmax,ymax,"Three functions");

Function s(one,r_min,r_max,orig,n_points,x_scale,y_scale);
Function s2(slope,r_min,r_max,orig,n_points,x_scale,y_scale);
Function s3(square,r_min,r_max,orig,n_points,x_scale,y_scale);

win.attach(s);
win.attach(s2);
win.attach(s3);
win.wait_for_button();
```

首先，我们定义一堆常量，这样就不必在代码中到处使用“魔术常量”。然后，我们创建一个窗口，定义函数，将它们附加到窗口，最后将控制权交给图形系统以进行实际绘制。

除了三个 Function s、s2 和 s3 的定义外，所有这些都是重复和“样板代码”：

