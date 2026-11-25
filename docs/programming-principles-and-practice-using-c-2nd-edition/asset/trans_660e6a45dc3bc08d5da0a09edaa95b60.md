

为了简化代码并尽量减少出错的机会（也尽量减少令人沮丧的调试），我们定义了一个小类来为我们完成计算：

```cpp
class Scale {
    int xbase; // coordinate base
    int ybase; // base of values
    double scale;
public:
    Scale(int x0, int yb, double s) : xbase(x0), ybase(yb), scale(s) { }
    int operator()(int v) const { return xbase + (v - ybase) * scale; } // v -> x
};
```

我们需要一个类，因为计算依赖于三个常量值，我们不希望不必要地重复它们。鉴于此，我们可以定义

```cpp
Scale xs (xoffset, base_year, xscale);
Scale ys (ymax - yoffset, 0, -yscale);
```

请注意，我们将 ys 的缩放因子设为负数，以反映这样一个事实：y 坐标向下增长，而我们通常希望较高的值由图表上较高的点来表示。现在我们可以使用 xs 将年份转换为 x 坐标。同样，我们可以使用 ys 将百分比转换为 y 坐标。

## 15.6.4 构建图表

最后，我们具备了以相当优雅的方式编写图表代码的所有先决条件。我们首先创建一个窗口并放置坐标轴：

```cpp
Window win (Point(100,100), xmax, ymax, "Aging Japan");
Axis x (Axis::x, Point(xoffset, ymax - yoffset), xlength,
    (end_year - base_year) / 10,
    "year 1960 1970 1980 1990 "
    "2000 2010 2020 2030 2040");
x_label.move(-100, 0);
Axis y (Axis::y, Point(xoffset, ymax - yoffset), ylength, 10, "% of population");
Line current_year(Point(xs(2000), ys(0)), Point(xs(2000), ys(100)));
current_year.set_style(Line_style::dash);
```

坐标轴在 Point(xoffset,ymax-yoffset) 处交叉，表示 (1960,0)。请注意刻度是如何放置以反映数据的。在 y 轴上，我们有十个刻度，每个代表 10% 的人口。在 x 轴上，每个刻度代表十年，刻度的精确数量是根据 base_year 和 end_year 计算的，因此如果我们更改该范围，坐标轴会自动重新计算。这是代码中避免“魔法常量”的一个好处。x 轴上的标签违反了这条规则：它只是通过调整标签字符串，直到数字在刻度下方位置正确为止的结果。要做得更好，我们需要为每个“刻度”单独设置一组标签。

请注意标签字符串的奇特格式。我们使用了两个相邻的字符串字面量：

```
"year 1960 1970 1980 1990 2000 "
"2000 2010 2020 2030 2040"
```

相邻的字符串字面量会被编译器连接，因此这等同于

```
"year 1960 1970 1980 1990 2000 2010 2020 2030 2040"
```

这是一个有用的“技巧”，用于排列长字符串字面量，以使我们的代码更易读。

current_year 是一条垂直线，用于将硬数据与预测数据分开。请注意 xs 和 ys 是如何用来精确放置和缩放这条线的。

有了坐标轴，我们就可以处理数据了。我们定义了三个 Open_polylines，并在读取循环中填充它们：

```cpp
Open_polyline children;
Open_polyline adults;
Open_polyline aged;
```

```cpp
for (Distribution d; ifs>>d; ) {
    if (d.year<base_year || end_year<d.year) error("year out of range!");
    if (d.young+d.middle+d.old != 100)
        error("percentages don't add up");
    const int x = xs(d.year);
    children.add(Point(x,ys(d.young)));
    adults.add(Point(x,ys(d.middle)));
    aged.add(Point(x,ys(d.old)));
}
```

使用 xs 和 ys 使数据的缩放和放置变得简单。“小类”，例如 Scale，可以极大地简化记法并避免不必要的重复——从而提高可读性并增加正确性的可能性。

为了使图表更易读，我们为每个图表添加标签并应用颜色：

```cpp
Text children_label {Point(20,children.point(0).y),"age 0-14"};
children.set_color(Color::red);
children_label.set_color(Color::red);
```

```cpp
Text adults_label {Point(20,adults.point(0).y),"age 15-64"};
adults.set_color(Color::blue);
adults_label.set_color(Color::blue);
```

```cpp
Text aged_label {Point(20,aged.point(0).y),"age 65+"};
aged.set_color(Color::dark_green);
aged_label.set_color(Color::dark_green);
```

最后，我们需要将各种 Shape 附加到 Window 并启动 GUI 系统（§14.2.3）：

```cpp
win.attach(children);
win.attach(adults);
win.attach(aged);
```

```cpp
win.attach(children_label);
win.attach(adults_label);
win.attach(aged_label);
```

```cpp
win.attach(x);
win.attach(y);
win.attach(current_year);
```

```cpp
gui_main();
```

所有代码都可以放在 main() 内部，但我们更倾向于将辅助类 Scale 和 Distribution 以及 Distribution 的输入运算符保留在外部。

万一你忘记了我们正在制作什么，这里再次展示输出：

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_579_0.png)

## 练习

### 函数图表练习：

- 1. 创建一个标记为 "Function graphs" 的空 600×600 窗口。
- 2. 请注意，你需要根据课程网站中“安装 FLTK”注释中指定的属性创建一个项目。
- 3. 你需要将 Graph.cpp 和 Window.cpp 移动到你的项目中。
- 4. 添加一个 x 轴和一个 y 轴，每个长度为 400，标记为 "1 == 20 pixels"，并且每 20 个像素有一个刻度。坐标轴应在 (300,300) 处交叉。
- 5. 将两个坐标轴都设为红色。

在以下内容中，为每个要绘制的函数使用单独的 Shape：

- 1. 在范围 [-10,11] 中绘制函数 double one(double x) { return 1; }，(0,0) 位于 (300,300)，使用 400 个点且不进行缩放（在窗口中）。
- 2. 将其更改为使用 x 缩放 20 和 y 缩放 20。
- 3. 从现在起，对所有图表使用该范围、缩放等。
- 4. 将 double slope(double x) { return x/2; } 添加到窗口。
- 5. 在斜率的左下端点上方一点处，使用 Text "x/2" 为其添加标签。

- 6. 将 double square(double x) { return x*x; } 添加到窗口。
- 7. 将余弦函数添加到窗口（不要编写新函数）。
- 8. 将余弦函数设为蓝色。
- 9. 编写一个函数 sloping_cos()，它将余弦函数添加到 slope()（如上定义）中，并将其添加到窗口。

## 类定义练习：

- 1. 定义一个包含 string name 和 int age 的结构体 Person。
- 2. 定义一个 Person 类型的变量，用 “Goofy” 和 63 初始化它，并将其写入屏幕（cout）。
- 3. 为 Person 定义输入（>>）和输出（<<）运算符；从键盘（cin）读取一个 Person 并将其写入屏幕（cout）。
- 4. 为 Person 提供一个初始化 name 和 age 的构造函数。
- 5. 将 Person 的表示设为私有，并提供 const 成员函数 name() 和 age() 来读取 name 和 age。
- 6. 修改 >> 和 << 以适用于重新定义的 Person。
- 7. 修改构造函数以检查 name 的长度是否在 (0:150) 之间，并且 name 不包含任何字符 : ; " ' ! * ^ % $ @ # !。在出错时使用 error()。进行测试。
- 8. 从输入（cin）读取一系列 Person 到 vector<Person> 中；再将它们写入屏幕（cout）。使用正确和错误的输入进行测试。
- 9. 将 Person 的表示更改为使用 first_name 和 second_name 而不是 name。如果不提供名和姓，则视为错误。务必同时修复 >> 和 <<。进行测试。

## 复习

- 1. 什么是单参数函数？
- 2. 什么时候会使用（连续）线来表示数据？什么时候使用（离散）点？
- 3. 哪个函数（数学公式）定义了斜率？
- 4. 什么是抛物线？
- 5. 如何创建 x 轴？y 轴？
- 6. 什么是默认参数，什么时候会使用它？
- 7. 如何将函数相加？
- 8. 如何为绘制的函数着色和添加标签？
- 9. 当我们说一个级数逼近一个函数时，是什么意思？
- 10. 为什么在编写绘图代码之前要先勾勒出图表的布局？
- 11. 你如何缩放图表以使输入能够适配？
- 12. 你如何在不进行试错的情况下缩放输入？

