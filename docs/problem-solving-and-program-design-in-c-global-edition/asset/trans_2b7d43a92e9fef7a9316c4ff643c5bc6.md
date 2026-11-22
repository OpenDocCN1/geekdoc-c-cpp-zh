

### TABLE 3.1 Some Mathematical Library Functions

| 函数 | 标准头文件 | 用途：示例 | 参数 | 结果 |
| :--- | :--- | :--- | :--- | :--- |
| abs(x) | <stdlib.h> | 返回其整数参数的绝对值：如果 x 为 -5，abs(x) 为 5 | int | int |
| ceil(x) | <math.h> | 返回不小于 x 的最小整数值：如果 x 为 45.23，ceil(x) 为 46.0 | double | double |
| cos(x) | <math.h> | 返回角度 x 的余弦值：如果 x 为 0.0，cos(x) 为 1.0 | double (radians) | double |
| exp(x) | <math.h> | 返回 e，其中 e = 2.71828...：如果 x 为 1.0，exp(x) 为 2.71828 | double | double |
| fabs(x) | <math.h> | 返回其 double 类型参数的绝对值：如果 x 为 -6.432，fabs(x) 为 6.432 | double | double |
| floor(x) | <math.h> | 返回不大于 x 的最大整数值：如果 x 为 45.23，floor(x) 为 45.0 | double | double |
| log(x) | <math.h> | 返回 x 的自然对数（x > 0.0）：如果 x 为 2.71828，log(x) 为 1.0 | double | double |
| log10(x) | <math.h> | 返回 x 的以 10 为底的对数（x > 0.0）：如果 x 为 100.0，log10(x) 为 2.0 | double | double |
| pow(x, y) | <math.h> | 返回 x^y：如果 x 为负数，y 必须是整数：如果 x 为 0.16 且 y 为 0.5，pow(x, y) 为 0.4 | double, double | double |
| sin(x) | <math.h> | 返回角度 x 的正弦值：如果 x 为 1.5708，sin(x) 为 1.0 | double (radians) | double |
| sqrt(x) | <math.h> | 返回 x 的非负平方根（√x，x ≥ 0.0）：如果 x 为 2.25，sqrt(x) 为 1.5 | double | double |
| tan(x) | <math.h> | 返回角度 x 的正切值：如果 x 为 0.0，tan(x) 为 0.0 | double (radians) | double |

### EXAMPLE 3.2

我们可以使用 C 函数 pow（幂）和 sqrt 来计算形式为 ax² + bx + c = 0 的一元二次方程在 x 上的根。

两个根定义为

$$root_1 = \frac{-b + \sqrt{b^2 - 4ac}}{2a} \qquad root_2 = \frac{-b - \sqrt{b^2 - 4ac}}{2a}$$

当判别式（$b^2 - 4ac$）大于零时。如果我们假设情况如此，可以使用这些赋值语句为 root_1 和 root_2 赋值。

```c
/* Compute two roots, root_1 and root_2, for disc > 0.0 */
disc = pow(b,2) - 4 * a * c;
root_1 = (-b + sqrt(disc)) / ( 2 * a);
root_2 = (-b - sqrt(disc)) / ( 2 * a);
```

在上面的第一个赋值语句中，表达式以 pow(b, 2) 开头，它以 b 和 2 作为参数调用函数 pow；当表达式被求值时，函数结果（b²）会替换函数调用。

### EXAMPLE 3.3

如果我们知道三角形两边（b 和 c）的长度以及它们之间的角度（以度为单位，α），可以使用以下公式计算第三边（a）的长度（参见图 3.8）。

$$a^2 = b^2 + c^2 - 2bc \cos \alpha$$

要使用数学库的余弦函数（cos），必须以弧度而非度数表示其参数角度。要将角度从度数转换为弧度，需将角度乘以 π/180。如果假设 PI 表示常数 π，则以下 C 赋值语句计算未知边长：

```c
a = sqrt(pow(b,2) + pow(c,2)
       - 2 * b * c * cos(alpha * PI / 180.0));
```

### FIGURE 3.8

未知边 a 的三角形

![](img/e2e5ec857f54673e4aa2136a3f11f564_142_0.png)

## A Look at Where We Are Heading

C 还允许我们编写自己的函数。假设我们已经编写了函数 find_area 和 find_circum：

- 函数 find_area(r) 返回半径为 r 的圆的面积。
- 函数 find_circum(r) 返回半径为 r 的圆的周长。

我们可以在本章前面展示的两个程序中重用这些函数（参见图 3.3 和 3.5）。图 3.3 中的程序计算圆的面积和周长。以下语句

```c
area = find_area(radius);
circum = find_circum(radius);
```

可用于求出这些值。每个赋值语句的表达式部分都是以 radius（圆的半径）作为参数的函数调用。每个函数执行返回的结果存储在程序的输出变量（area 或 circum）中。

对于平垫圈程序（图 3.5），可以使用以下语句

```c
rim_area = find_area(edge_radius) - find_area(hole_radius);
```

来计算垫圈的边缘面积。此语句比原始程序中显示的语句（第 39 和 40 行）更清晰。

### EXERCISES FOR SECTION 3.2

### Self-Check

- 1. 使用 C 函数重写以下数学表达式：
  - a. \(\sqrt{u + v} \times u^2\)
  - b. \(\log_e(x^y)\)
  - c. \(\sqrt{(x - y)^3}\)
  - d. \(|xy - w/z|\)

- 2. 求以下表达式的值：
  - a. log10(10000.0)
  - b. ceil(16.2)
  - c. floor(-7.5) * pow(3.0, 2.0)
  - d. floor(21.8 + 0.8)
  - e. sqrt(ceil(fabs(-7.4)))

### Programming

- 1. 编写语句，计算并显示两个 double 类型变量 x 和 y 的绝对差（|x - y|）。
- 2. 编写一个完整的 C 程序，提示用户输入两个 3D 点（x1, y1, z1）和（x2, y2, z2）的坐标，并使用以下公式显示它们之间的距离：distance = \sqrt{(x_1 - x_2)^2 + (y_1 - y_2)^2 + (z_1 - z_2)^2}

## 3.3 Top-Down Design and Structure Charts

top-down design
一种问题求解方法，先将问题分解为主要子问题，然后求解这些子问题以解决原问题
structure chart
一种文档工具，显示问题中子问题之间的关系

解决问题所需的算法通常比我们迄今所见的更复杂，程序员必须将问题分解为子问题以开发程序解决方案。在尝试求解某一层级的子问题时，我们会在更低层级引入新的子问题。这一过程称为自顶向下设计，它从顶层的原问题逐层推进到更低层级的子问题。将问题拆分为相关子问题的过程类似于算法的细化过程。下面的案例研究介绍了一种文档工具——结构图，它将帮助你跟踪子问题之间的关系。

### CASE STUDY Drawing Simple Diagrams

### PROBLEM

你想在打印机或屏幕上绘制一些简单的图形。两个示例是图 3.9 中的房子和女性火柴人。

### ANALYSIS

房子是通过在矩形上方显示一个没有底边的三角形形成的。火柴人由一个圆形、一个三角形和一个没有底边的三角形组成。我们可以使用以下四个基本组件绘制这两个图形：

- 一个圆
- 一条基线
- 平行线
- 相交线

### FIGURE 3.9 House and Stick Figure

![](img/e2e5ec857f54673e4aa2136a3f11f564_144_0.png)

### DESIGN

要创建火柴人，可以将问题分解为三个子问题。

### INITIAL ALGORITHM

- 1. 绘制一个圆。
- 2. 绘制一个三角形。
- 3. 绘制相交线。

### ALGORITHM REFINEMENTS

因为三角形不是基本组件，你必须细化步骤 2，生成以下子问题：

### Step 2 Refinement

- 2.1 绘制相交线。
- 2.2 绘制一个底边。

你可以使用结构图来显示原问题及其子问题之间的关系，如图 3.10 所示，其中原问题（第 0 层）以较深颜色显示，其三个从属子问题显示在第 1 层。子问题“绘制一个三角形”也以颜色显示，因为它有自己的子问题（显示在第 2 层）。

子问题同时出现在算法和结构图中。算法（而非结构图）显示执行每个步骤以求解问题的顺序。结构图仅说明子问题彼此之间以及相对于原问题的从属关系。

### FIGURE 3.10 Structure Chart for Drawing a Stick Figure

![](img/e2e5ec857f54673e4aa2136a3f11f564_145_0.png)

### EXERCISES FOR SECTION 3.3

### Self-Check

- 1. 在软件开发方法的哪个阶段应用自顶向下设计将问题分解为合适的子问题？
- 2. 为图 3.9 中绘制房子的问题绘制结构图。

## 3.4 Functions Without Arguments

程序员在程序中实现自顶向下设计的一种方式是定义自己的函数。通常，程序员会为结构图中的每个子问题编写一个函数子程序。在本节中，我们展示如何使用和定义自己的函数，重点介绍没有参数且不返回值的简单函数。

作为使用函数的自顶向下设计示例，你可以使用图 3.11 中的 main 函数来绘制一个人的火柴人。在图 3.11 中，三个算法步骤被编码为对三个函数子程序的调用。例如，以下语句

```c
draw_circle();
```

调用一个函数（draw_circle），该函数实现算法步骤“绘制一个圆”。我们调用函数 draw_circle 就像调用函数 printf 一样。函数名后的空括号表示 draw_circle 不需要参数。

| 字段 | 内容 |
|---|---|
| **标题** | 函数调用语句（无参数函数） |
| **语法** | `fname();` |
| **示例** | `draw_circle();` |
| **解释** | 调用函数 fname。fname 执行完毕后，函数调用之后的程序语句将被执行。 |

### Function Prototypes

就像 C 中的其他标识符一样，函数在被引用之前必须声明。声明函数的一种方法是在...之前插入一个函数原型

