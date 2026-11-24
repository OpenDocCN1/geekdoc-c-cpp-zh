
让我们回到 Lines 的设计。类 Lines 的成员函数是如何实现的？Lines 仅提供两个操作。add() 函数只是将由一对点定义的线添加到要显示的线集合中：

```
void Lines::add(Point p1, Point p2)
{
    Shape::add(p1);
    Shape::add(p2);
}
```

是的，需要 Shape:: 限定符，因为否则编译器会将 add(p1) 视为试图调用 Lines 的 add() 而非 Shape 的 add() 的（非法）尝试。draw_lines() 函数绘制使用 add() 定义的线：

```
void Lines::draw_lines() const
{
    if (color().visibility())
        for (int i=1; i<number_of_points(); i+=2)
            fl_line(point(i-1).x,point(i-1).y,point(i).x,point(i).y);
}
```

也就是说，Lines::draw_lines() 每次取两个点（从点 0 和 1 开始），并使用底层库的线绘制函数（fl_draw()）绘制它们之间的线。可见性是 Lines 的 Color 对象（§13.4）的属性，因此我们必须在绘制前检查线是否应可见。

如在第 14 章中所述，draw_lines() 由“系统”调用。我们不需要检查点的数量是否为偶数——Lines 的 add() 只能添加点对。函数 number_of_points() 和 point() 定义在类 Shape（§14.2）中，具有其明显的含义。这两个函数提供对 Shape 点的只读访问。成员函数 draw_lines() 被定义为 const（参见 §9.7.4），因为它不修改形状。

我们没有为 Lines 提供构造函数，因为从没有点开始，然后根据需要 add() 点的模型比任何构造函数都更灵活。我们本可以为简单情况（例如 1、2 和 3 条线）或任意数量的线提供构造函数，但似乎没有真正的需求。如果存疑，就不要添加功能。如果需求得到证明，你随时可以向设计中添加内容，但很少能从已投入使用的代码中移除设施。

## 13.4 Color

Color 是我们用来表示颜色的类型。我们可以这样使用 Color：

```
grid.set_color(Color::red);
```

这将 grid 中定义的线着色为红色，因此我们得到

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_475_0.png)

Color 定义了颜色的概念，并为一些更常见的颜色提供了符号名称：

```
struct Color {
    enum Color_type {
        red=FL_RED,
        blue=FL_BLUE,
        green=FL_GREEN,
        yellow=FL_YELLOW,
        white=FL_WHITE,
        black=FL_BLACK,
        magenta=FL_MAGENTA,
        cyan=FL_CYAN,
        dark_red=FL_DARK_RED,
        dark_green=FL_DARK_GREEN,
        dark_yellow=FL_DARK_YELLOW,
        dark_blue=FL_DARK_BLUE,
        dark_magenta=FL_DARK_MAGENTA,
        dark_cyan=FL_DARK_CYAN
    };

    enum Transparency { invisible = 0, visible=255 };

    Color(Color_type cc) :c(Fl_Color(cc)), v(visible) {}
    Color(Color_type cc, Transparency vv) :c(Fl_Color(cc)), v(vv) { }
    Color(int cc) :c(Fl_Color(cc)), v(visible) { }
    Color(Transparency vv) :c(Fl_Color(0)), v(vv) { } // default color

    int as_int() const { return c; }

    char visibility() const { return v; }
    void set_visibility(Transparency vv) { v=vv; }

private:
    char v; // invisible and visible for now
    Fl_Color c;
};
```

### Color 的目的是

- 隐藏实现的颜色概念，即 FLTK 的 Fl_Color 类型
- 为颜色常量提供作用域
- 提供简单的透明度版本（可见和不可见）

### 你可以选择颜色

- 从命名颜色列表中选择，例如 Color::dark_blue。
- 通过从大多数屏幕显示良好的小“调色板”中选择颜色，方法是指定 0–255 范围内的值；例如，Color(99) 是深绿色。有关代码示例，参见 §13.9。
- 通过选择 RGB（红、绿、蓝）系统中的值，这里不予解释。如果需要，请自行查询。特别是，在网上搜索“RGB color”会给出许多来源，例如 www.hypersolutions.org/rgb.html 和 www.pit.edu/~nisg/web/cgi/rgb.html。另参见练习 13 和 14。

请注意使用构造函数，允许从 Color::type 或普通 int 创建颜色。每个构造函数都会初始化成员 c。你可能会认为 c 名称太短、太晦涩，不宜使用，但由于它仅在 Color 的小范围内使用，且不打算供一般用途，这大概没问题。我们将成员 c 设为私有，以保护它免受用户直接使用。对于数据成员 c 的表示，我们使用 FLTK 类型 Fl_Color，我们并不真正想暴露给用户。然而，将颜色视为表示其 RGB（或其他）值的 int 非常常见，因此我们提供了 as_int() 以供此用途。请注意，as_int() 是 const 成员，因为它实际上不会更改其作用的 Color 对象。

透明度由成员 v 表示，它可以保存 Transparency::visible 和 Transparency::invisible 值，含义显而易见。你可能会惊讶于“不可见颜色”可能有用，但使复合形状的一部分不可见可能非常有用。

## 13.5 Line_style

当我们在窗口中绘制多条线时，可以通过颜色、样式或两者来区分它们。线样式是用于勾勒线条的图案。我们可以这样使用 Line_style：

```
grid.set_style(Line_style::dot);
```

这将 grid 中的线显示为一系列点，而不是实线：

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_477_0.png)

这有点“稀释”了网格，使其更加低调。通过调整宽度（粗细），我们可以调整网格线以符合我们的品味和需求。

Line_style 类型如下所示：

```
struct Line_style {
    enum Line_style_type {
        solid=FL_SOLID, // -----
        dash=FL_DASH, // - - - -
        dot=FL_DOT, // .......
        dashdot=FL_DASHDOT, // - . - .
        dashdotdot=FL_DASHDOTDOT, // - . . - .
    };
    Line_style(Line_style_type ss):s(ss), w(0) { }
    Line_style(Line_style_type lst, int ww):s(lst), w(ww) { }
    Line_style(int ss):s(ss), w(0) { }
    int width() const { return w; }
    int style() const { return s; }
private:
    int s;
    int w;
};
```

定义 Line_style 的编程技巧与我们用于 Color 的完全相同。在这里，我们隐藏了 FLTK 使用普通 int 来表示线样式的事实。为什么要隐藏这样的东西？因为正是这样的细节可能会随着库的演变而改变。下一个 FLTK 版本可能会有 FL_linestyle 类型，或者我们可能将接口类重定向到其他 GUI 库。无论哪种情况，我们都不希望我们的代码和用户的代码中充斥着我们碰巧知道表示线样式的普通 int。

大多数时候，我们根本不担心样式；我们只是依赖默认值（默认宽度和实线）。默认线宽由构造函数在我们未明确指定时定义。设置默认值是构造函数的用途之一，良好的默认值可以显著帮助类的用户。

请注意，Line_style 有两个“组件”：适当的样式（例如，使用虚线或实线）和宽度（所用线条的粗细）。宽度以整数表示。默认宽度为 1。我们可以这样请求一条粗虚线：

```
grid.set_style(Line_style(Line_style::dash,2));
```

这将产生

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_478_0.png)

请注意，颜色和样式适用于形状的所有线条。这是将许多线条分组到单个图形对象（如 Lines、Open_polyline 或 Polygon）的优势之一。如果我们想单独控制线条的颜色或样式，必须将它们定义为单独的 Lines。例如：

```
horizontal.set_color(Color::red);
vertical.set_color(Color::green);
```

这将给我们

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_479_0.png)

## 13.6 Open_polyline

Open_polyline 是由一系列点定义的一系列连接线段组成的形状。Poly 是希腊语中“多”的意思，polyline 是由许多线条组成的形状的相当常规的名称。例如：

```
Open_polyline opl;
opl.add(Point(100,100));
opl.add(Point(150,200));
opl.add(Point(250,250));
opl.add(Point(300,200));
```

这将绘制通过连接点所得到的形状：
