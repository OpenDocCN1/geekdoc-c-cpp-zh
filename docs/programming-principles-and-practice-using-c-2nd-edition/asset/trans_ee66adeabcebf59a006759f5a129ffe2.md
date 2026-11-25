
这大部分与编程技术无关。这里，我们将展示一个从文件读取并显示数据的简单示例。所示数据代表了近一个世纪以来日本不同年龄段的人群。2008线右侧的数据是预测值：

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_571_0.png)

我们将使用此示例来讨论呈现此类数据所涉及的编程问题：

- 读取文件
- 缩放数据以适应窗口
- 显示数据
- 为图表加标签

我们不会深入艺术细节。基本上，这是“极客图表”，而非“图形艺术”。显然，当你需要时，可以在艺术上做得更好。

给定一组数据，我们必须考虑如何最佳地显示它。为简化问题，我们将只处理使用二维易于显示的数据，但这占大多数人所处理数据的很大一部分。请注意，柱状图、饼图及类似的常见显示方式，本质上只是以花哨方式展示的二维数据。三维数据通常可以通过生成一系列二维图像、将多个二维图叠加到单个窗口中（如“日本年龄”示例所做），或为各个点添加信息标签来处理。如果我们想超越这一点，就必须编写新的图形类或采用另一个图形库。

因此，我们的数据基本上是值对，例如 <年份,儿童数量>。如果我们有更多数据，例如 <年份,儿童数量,成人数量,老年人数量>，我们只需决定想要绘制哪一对值（或哪几对值）。在我们的示例中，我们简单地绘制了 (年份,儿童数量)、(年份,成人数量) 和 (年份,老年人数量)。

观察一组 (x,y) 值对的方式有很多种。在考虑如何绘制此类集合时，重要的是要考虑一个值是否在某种程度上是另一个值的函数。例如，对于 <年份,钢产量> 值对，将钢产量视为年份的函数并以连续线显示数据是非常合理的。Open polyline（§13.6）是绘制此类数据的明显选择。如果 y 不应被视为 x 的函数，例如 <人均国内生产总值,国家人口>，则可以使用 Marks（§13.15）来绘制未连接的点。

现在，回到我们的日本年龄分布示例。

### 15.6.1 读取文件

年龄分布文件由如下行组成：

```
( 1960 : 30 64 6 )
( 1970 : 24 69 7 )
( 1980 : 23 68 9 )
```

冒号后的第一个数字是人口中儿童（0–14岁）的百分比，第二个是成人（15–64岁）的百分比，第三个是老年人（65岁以上）的百分比。我们的任务是读取这些数据。请注意，数据的格式略显不规则。和往常一样，我们必须处理此类细节。

为简化该任务，我们首先定义一个名为 Distribution 的类型来保存数据项，并定义一个输入运算符来读取此类数据项：

```
struct Distribution {
    int year, young, middle, old;
};

istream& operator>>(istream& is, Distribution& d)
    // assume format : year : young middle old

    char ch1 = 0;
    char ch2 = 0;
    char ch3 = 0;
    Distribution dd;

    if (is >> ch1 >> dd.year
        >> ch2 >> dd.young >> dd.middle >> dd.old
        >> ch3) {
        if (ch1!='(' || ch2!=':' || ch3!=')') {
            is.clear(ios_base::failbit);
            return is;
        }
    }
    else
        return is;

    d = dd;
    return is;
}
```

这是第10章中思想的直接应用。如果这段代码对你不够清晰，请复习该章。我们不需要定义 Distribution 类型和 >> 运算符。然而，与“只读取数字并绘制它们”的蛮力方法相比，它简化了代码。我们使用 Distribution 将代码拆分为逻辑部分，以帮助理解和调试。不要害怕引入类型“只是为了让代码更清晰”。我们定义类，以使代码更直接地对应我们对代码中概念的思考方式。即使对于代码中仅非常局部使用的“小”概念，例如表示某年年龄分布的一行数据，这样做也非常有帮助。

有了 Distribution，读取循环变为：

```
string file_name = "japanese-age-data.txt";
ifstream ifs (file_name);
if (!ifs) error("can't open ",file_name);

// ...

for (Distribution d; ifs>>d; ) {
    if (d.year<base_year || end_year<d.year)
        error("year out of range");
    if (d.young+d.middle+d.old != 100)
        error("percentages don't add up");

    // ...
}
```

也就是说，我们尝试打开文件 japanese-age-data.txt，如果找不到该文件则退出程序。通常不建议像我们在这里这样将文件名“硬编码”到源代码中，但我们将此程序视为一个小型“一次性”工作示例，因此不想用那些更适合长期应用的设施来增加代码负担。另一方面，我们确实将 japanese-age-data.txt 放入了一个命名的字符串变量中，因此如果我们想使用它（或其部分代码）来做其他事情，程序很容易修改。

读取循环检查读取的年份是否在预期范围内，以及百分比是否加起来等于100。这是对数据的基本合理性检查。由于 >> 检查每个单独数据项的格式，我们没有在主循环中进行进一步检查。

### 15.6.2 布局

那么，我们希望屏幕上显示什么？你可以在 §15.6 的开头看到我们的答案。数据似乎要求三条 Open_polylines——每个年龄组一条。这些图表需要标签，我们决定在窗口左侧为每条线写一个“标题”。在这种情况下，这比常见的替代方案（将标签放在线本身的某个位置）似乎更清晰。此外，我们使用颜色来区分图表并关联其标签。

我们希望用年份标记 x 轴。穿过 2008 年的垂直线指示图表从硬数据过渡到预测数据的位置。

我们决定直接使用窗口的标签作为图表的标题。

使图表代码既正确又美观可能出人意料地棘手。主要原因是我们需要进行大量关于大小和偏移量的琐碎计算。为简化此过程，我们首先定义一组符号常量，以定义我们如何使用屏幕空间：

```cpp
constexpr int xmax = 600; // window size
constexpr int ymax = 400;
constexpr int xoffset = 100; // distance from left-hand side of window to y axis
constexpr int yoffset = 60; // distance from bottom of window to x axis
constexpr int xspace = 40; // space beyond axis
constexpr int yspace = 40;
constexpr int xlength = xmax-xoffset-xspace; // length of axes
constexpr int ylength = ymax-yoffset-yspace;
```

基本上，这定义了一个矩形空间（窗口），其中包含另一个矩形（由坐标轴定义）：

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_575_0.png)

我们发现，如果没有这样的“示意图”来了解窗口中事物的位置以及定义它们的符号常量，当我们的输出不符合预期时，我们就会迷失并感到沮丧。

### 15.6.3 缩放数据

接下来，我们需要定义如何将数据放入该空间。我们通过缩放数据使其适应坐标轴定义的空间来实现这一点。为此，我们需要缩放因子，即数据范围与坐标轴范围之间的比率：

```
constexpr int base_year = 1960;
constexpr int end_year = 2040;

constexpr double xscale = double(xlength)/(end_year-base_year);
constexpr double yscale = double(ylength)/100;
```

我们希望缩放因子（xscale 和 yscale）是浮点数——否则我们的计算可能会受到严重的舍入错误影响。为避免整数除法，我们在除法之前将长度转换为 double（§4.3.3）。

现在，我们可以通过减去其基值（1960）、使用 xscale 进行缩放并加上 xoffset，将数据点放置在 x 轴上。y 值的处理方式类似。我们发现，当我们尝试反复这样做时，永远无法记得完全正确。这可能是一个简单的计算，但它很琐碎且冗长。为了
