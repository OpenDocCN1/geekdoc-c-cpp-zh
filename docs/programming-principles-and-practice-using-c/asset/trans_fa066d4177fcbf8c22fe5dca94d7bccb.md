

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_480_0.png)

基本上，Open_polyline 是一个花哨的词，指我们在幼儿园玩“连点成图”时遇到的东西。类 Open_polyline 的定义如下：

```
struct Open_polyline : Shape {
    // open sequence of lines
    void add(Point p) { Shape::add(p); }
};
```

是的，这就是完整的定义。Open_polyline 除了其名称和从 Shape 继承的内容之外，实际上没有任何其他内容。Open_polyline 的 add() 函数存在的目的仅仅是允许 Open_polyline 的用户访问 Shape 中的 add()（即 Shape::add()）。我们甚至不需要定义 draw_lines()，因为 Shape 默认将添加的 Points 解释为一系列连线。

## 13.7 Closed_polyline

Closed_polyline 与 Open_polyline 非常相似，只不过我们还会从最后一个点向第一个点绘制一条线。例如，我们可以使用 §13.6 中为 Open_polyline 使用过的相同点来构建一个 Closed_polyline：

```
Closed_polyline cpl;
cpl.add(Point(100,100));
cpl.add(Point(150,200));
cpl.add(Point(250,250));
cpl.add(Point(300,200));
```

结果（当然）与 §13.6 相同，只是多出了那条最终的闭合线：

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_481_0.png)

Closed_polyline 的定义如下：

```cpp
struct Closed_polyline : Open_polyline { // closed sequence of lines
    void draw_lines() const;
};

void Closed_polyline::draw_lines() const
{
    Open_polyline::draw_lines(); // first draw the "open polyline part"
    // then draw closing line:
    if (color().visibility()) {
        fl_line(point(number_of_points()-1).x,
                point(number_of_points()-1).y,
                point(0).x,
                point(0).y);
    }
}
```

Closed_polyline 需要自己的 draw_lines() 来绘制连接最后一个点和第一个点的那条闭合线。幸运的是，我们只需处理 Closed_polyline 与 Shape 提供的功能之间不同的那个小细节。这一点很重要，有时被称为“按差异编程”。我们只需编写派生类（这里是 Closed_polyline）相对于基类（这里是 Open_polyline）所提供功能中不同的部分。

那么，我们如何绘制那条闭合线呢？我们使用 FLTK 的线条绘制函数 fl_line()。它接受四个 int，表示两个点。因此，这里再次使用了底层图形库。但是请注意，与其他所有情况一样，对 FLTK 的提及被保留在我们类的实现中，而不是暴露给用户。用户代码不需要提及 fl_line()，也不需要知道点以整数对形式隐式出现的接口。如果我们愿意，可以用另一个 GUI 库替换 FLTK，对用户代码的影响非常小。

## 13.8 Polygon

Polygon 与 Closed_polyline 非常相似。唯一的区别是，对于 Polygon，我们不允许线条相交。例如，上面的 Closed_polyline 是一个多边形，但我们可以添加另一个点：

```
cpl.add(Point(100,250));
```

结果是

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_482_0.png)

根据经典定义，这个 Closed_polyline 不是多边形。我们该如何定义 Polygon，以便在不违反几何规则的前提下，正确捕捉其与 Closed_polyline 的关系？上面的介绍中包含一个强烈的提示。Polygon 是线条不相交的 Closed_polyline。或者，我们可以强调形状是由点构建的方式，并说 Polygon 是一个 Closed_polyline，其中我们无法添加一个定义线段的 Point，该线段会与 Polygon 的现有线条之一相交。

基于这个想法，我们这样定义 Polygon：

```cpp
struct Polygon : Closed_polyline { // closed sequence of nonintersecting lines
    void add(Point p);
    void draw_lines() const;
};
```

```cpp
void Polygon::add(Point p)
{
    // check that the new line doesn't intersect existing lines
    Shape::add(p);
}
```

在这里，我们继承了 Closed_polyline 对 draw_lines() 的定义，从而节省了不少工作并避免了代码重复。不幸的是，我们必须检查每一次 add()。这会产生一个低效的（阶数为 N 平方）算法——定义一个有 N 个点的 Polygon 需要调用 N*(N-1)/2 次 intersect()。实际上，我们假设 Polygon 类将用于点数较少的多边形。例如，创建一个有 24 个点的 Polygon 涉及 24*(24-1)/2 == 276 次 intersect() 调用。这可能可以接受，但如果我们想要一个有 2000 个点的多边形，将需要大约 2,000,000 次调用，我们可能会寻找更好的算法，这可能需要修改接口。

无论如何，我们可以这样创建一个多边形：

```
Polygon poly;
poly.add(Point(100,100));
poly.add(Point(150,200));
poly.add(Point(250,250));
poly.add(Point(300,200));
```

显然，这创建了一个 Polygon，它（直到最后一个像素）与我们最初的 Closed_polyline 相同：

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_483_0.png)

确保 Polygon 真正表示一个多边形，结果证明出奇地复杂。我们从 Polygon::add() 中省略的交点检查，可以说是整个图形库中最复杂的部分。如果你对几何中的琐碎坐标操作感兴趣，可以看看代码。即便如此，我们还没有完成。考虑一下尝试只用两个点创建一个 Polygon。我们最好对此进行防护：

```cpp
void Polygon::draw_lines() const
{
    if (number_of_points() < 3) error("less than 3 points in a Polygon");
    Closed_polyline::draw_lines();
}
```

问题是，Polygon 的不变式“点表示一个多边形”直到所有点都定义后才能验证；也就是说，我们没有——如强烈建议的那样——在构造函数中建立 Polygon 的不变式。将“至少三个点”的检查放在 Polygon::draw_lines() 中是一个相当不光彩的技巧。另请参见练习 18。

## 13.9 Rectangle

屏幕上最常见的形状是矩形。原因部分是文化上的（我们的大多数门、窗户、图片、墙壁、书架、页面等也都是矩形的），部分是技术上的（在矩形空间内保持坐标比在任何其他形状的空间中都更简单）。无论如何，矩形如此常见，以至于 GUI 系统直接支持它们，而不仅仅是将其视为碰巧有四个角和直角的多边形。

```cpp
struct Rectangle : Shape {
    Rectangle(Point xy, int hh, int ww);
    Rectangle(Point x, Point y);
    void draw_lines() const;
    int height() const { return h; }
    int width() const { return w; }
    private:
    int h; // height
    int w; // width
};
```

我们可以通过两个点（左上角和右下角）或一个点（左上角）加上宽度和高度来指定矩形。构造函数可以这样定义：

```cpp
Rectangle::Rectangle(Point xy, int ww, int hh)
    : w(ww), h(hh)
{
    if (h<=0 || w<=0)
        error("Bad rectangle: non-positive side");
    add(xy);
}
```

```cpp
Rectangle::Rectangle(Point x, Point y)
    :w(y.x-x.x), h(y.y-x.y)
{
    if (h<=0 || w<=0)
        error("Bad rectangle: non-positive width or height");
    add(x);
}
```

每个构造函数都适当地初始化成员 h 和 w（使用成员初始化语法；参见 §9.4.4），并将左上角点存储在 Rectangle 的基类 Shape 中（使用 add()）。此外，它还执行一个简单的合理性检查：我们并不真正想要宽度或高度为负的 Rectangles。

一些图形/GUI 系统将矩形视为特殊形状的原因之一是，确定哪些像素在矩形内部的算法比其他形状（如 Polygons 和 Circles）简单得多，因此也快得多。因此，“填充颜色”（即矩形内部空间的颜色）的概念在矩形中比在其他形状中更常用。我们可以在构造函数中设置填充颜色，或通过 set_fill_color() 操作设置（由 Shape 连同其他与颜色相关的服务一起提供）：

```cpp
Rectangle rect00(Point(150,100),200,100);
Rectangle rect11(Point(50,50),Point(250,150));
Rectangle rect12(Point(50,150),Point(250,250)); // just below rect11
Rectangle rect21(Point(250,50),200,100); // just to the right of rect11
Rectangle rect22(Point(250,150),200,100); // just below rect21

rect00.set_fill_color(Color::yellow);
rect11.set_fill_color(Color::blue);
rect12.set_fill_color(Color::red);
rect21.set_fill_color(Color::green);
```

这将产生

