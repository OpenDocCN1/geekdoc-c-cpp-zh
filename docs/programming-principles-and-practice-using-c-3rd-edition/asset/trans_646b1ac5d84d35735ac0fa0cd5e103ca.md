

![](img/6af7720f6819df1efc73b9c641320024_400_0.png)

```
Function s4 (dcos, r_min, r_max, orig, 400, 30, 30);
s4.set_color(Color::blue);

Function s5 (sloping_cos, r_min, r_max, orig, 400, 30, 30);
s5.set_color(Color::green);

x.label.move(-160, 0);
x.notches.set_color(Color::dark_red);
```

除了添加这两个函数之外，我们还移动了 x 轴的标签，并且（仅为了展示如何操作）稍微改变了其刻度的颜色。

最后，我们绘制了一个对数函数、一个指数函数、一个正弦函数和一个余弦函数：

```
Function f1 (dlog, 0.000001, r_max, orig, 200, 30, 30); // log() logarithm, base e
Function f2 (dsin, r_min, r_max, orig, 200, 30, 30); // sin()
f2.set_color(Color::blue);

Function f3 (dcos, r_min, r_max, orig, 200, 30, 30); // cos()
Function f4 (dexp, r_min, r_max, orig, 200, 30, 30); // exp() exponential e^x
```

由于 log(0) 未定义（在数学上为负无穷），我们将 log 的范围从一个很小的正数开始。

这很混乱，仅仅是我们可以做的事情的一个示例，而不是风格推荐。

我们没有为这些函数加标签，而是使用了颜色。

结果是

![](img/6af7720f6819df1efc73b9c641320024_401_0.png)

### 13.3.3 Lambda 表达式

仅为了将函数作为参数传递给 Function 而定义一个函数可能会很乏味。因此，C++ 提供了一种表示法，用于定义在需要的位置充当函数的东西。例如，我们可以这样定义 sloping_cos 形状：

```
Function s5([(double x) { return cos(x)+slope*x; }], r_min, r_max, orig, 400, 30, 30);
```

[(double x) { return cos(x)+slope*x; } 是一个 Lambda 表达式；也就是说，它是一个无名函数，可以在需要作为参数的位置直接定义。[] 被称为 Lambda 引入符。在 Lambda 引入符之后，Lambda 表达式指定所需的参数（参数列表）以及要执行的操作（函数体）。返回类型可以从 Lambda 体中推导。在这里，返回类型是 double，因为那是 cos(x)+slope(x) 的类型。如果我们愿意，可以使用后置返回类型表示法（§7.4.10）显式指定返回类型：

```
Function s5([(double x) -> double { return cos(x)+slope*x; }], r_min, r_max, orig, 400, 30, 30);
```

在我们的 Function 示例中，我们本可以使用 Lambda 表达式，而不是命名函数，来解决重载问题（§13.3）。例如：

```
Function f3([(double d) { return cos(d); }], r_min, r_max, orig, 200, 30, 30); // use cos(double)
```

如果我们只在一个地方需要 cos(double)，这样做是有意义的；但如果我们需要反复使用它，则不然。

为 Lambda 表达式指定返回类型很少有必要。主要原因是 Lambda 表达式应保持简单，以避免成为错误和混淆的来源。如果一段代码做了重要的事情，它应该被命名，并且可能需要注释，以便除原程序员以外的人也能理解。我们建议对任何不容易放在一两行中的内容使用命名函数。

Lambda 引入符可以用于让 Lambda 表达式访问局部变量（§21.2.3）。

## 13.4 坐标轴

无论在哪里呈现数据（例如，§13.6.4），我们都使用 Axis，因为没有允许我们理解其比例的信息的图表通常是可疑的。一个 Axis 由一条线、该线上的若干“刻度”以及一个文本标签组成。Axis 构造函数计算坐标轴线和（可选地）用作该线上刻度的线：

```
struct Axis : Shape {     // representation left public
    enum Orientation { x, y, z };
    Axis(Orientation d, Point xy, int length, int number_of_notches=0, string label = "");
    void draw_specifics(Painter& painter) const override;
    void move(int dx, int dy) override;
    void set_color(Color c);
    Text label;
    Line line;
    Lines notches;
};
```

label 和 notches 对象被设为公共，以便用户可以操作它们。例如，您可以给刻度设置与线不同的颜色，并 move() 标签到更方便的位置。Axis 是由若干半独立对象组成的对象示例。

Axis 构造函数放置线，并在 number_of_notches 大于零时添加“刻度”：

```
Axis::Axis(Orientation d, Point xy, int length, int n, string lab)
    :label(Point(0,0),lab), line(xy, (d==x) ? Point(xy.x+length,xy.y) : Point(xy.x,xy.y-length))
{
    if (length<0) error("bad axis length");
    switch (d) {
    case Axis::x:
        if (0<n) {        // add notches
            int dist = length/n;
            int x = xy.x+dist;
            for (int i = 0; i<n; ++i) {
                notches.add(Point(x,xy.y),Point(x,xy.y-5));
                x += dist;
            }
        }
        label.move(xy.x+length, xy.y+20);    // put the label under the line
        break;
    case Axis::y:
        if (0<n) {                    // add notches
            int dist = length/n;
            int y = xy.y+dist;
            for (int i = 0; i<n; ++i) {
                notches.add(Point(xy.x,y),Point(xy.x-5,y));
                y += dist;
            }
        }
        label.move(xy.x-10, xy.y-length);    // put the label at top
        break;
    case Axis::z:
        error("z axis not implemented");
    }
}
```

与大多数现实世界代码相比，这个构造函数非常简单，但请好好看一下它，因为它并不完全平凡，并且说明了一些有用的技术。请注意，我们如何将线存储在 Axis 的 Shape 部分中（使用 Shape::add()），但刻度存储在一个单独的对象（notches）中。这样，我们就可以独立操作线和刻度；例如，我们可以为每个设置自己的颜色。同样，标签放置在相对于其坐标轴的固定位置，但由于它是一个单独的对象，我们始终可以将其移动到更好的位置。我们使用枚举 Orientation 为用户提供方便且不易出错的表示法。

由于 Axis 有三个部分，当我们想要将 Axis 作为一个整体进行操作时，必须提供函数。例如：

```
void Axis::draw_specifics(Painter& painter) const
{
    line.draw_specifics(painter);    // the line
    notches.draw(painter);    // the notches may have a different color from the line
    label.draw(painter);    // the label may have a different color from the line
}
```

我们对刻度和标签使用 draw() 而不是 draw_specifics()，以便能够使用存储在它们中的颜色。线存储在 Axis::Shape 本身中，并使用存储在那里的颜色。我们可以单独设置线、刻度和标签的颜色，但从风格上讲，通常最好不要这样做，因此我们提供一个函数将三者都设置为相同的颜色：

```
void Axis::set_color(Color c)
{
    line.set_color(c);
    notches.set_color(c);
    label.set_color(c);
    redraw();
}
```

同样，Axis::move() 将 Axis 的所有部分一起移动：

```
void Axis::move(int dx, int dy)
{
    line.move(dx,dy);
    notches.move(dx,dy);
    label.move(dx,dy);
    redraw();
}
```

## 13.5 近似

在这里，我们给出了绘制函数的另一个小示例：我们“动画化”了指数函数的计算。目的是帮助您了解数学函数（如果您还不了解的话），展示图形如何用于说明计算，为您提供一些可阅读的代码，最后警告计算中常见的问题。

计算指数函数的一种方法是计算级数

$e^x \equiv 1 + x + \frac{x^2}{2!} + \frac{x^3}{3!} + \frac{x^4}{4!} + \cdots$

我们计算的这个序列的项数越多，e^x 的值就越精确；也就是说，我们计算的项数越多，结果中数学上正确的位数就越多。我们将计算这个序列，并在每一项之后绘制结果。这里的感叹号用于常见的数学含义：阶乘；也就是说，我们按顺序绘制这些函数：

```
exp0(x) = 0       // no terms
exp1(x) = 1       // one term
exp2(x) = 1+x     // two terms; pow(x,1)/fac(1)==x
exp3(x) = 1+x+pow(x,2)/fac(2)
exp4(x) = 1+x+pow(x,2)/fac(2)+pow(x,3)/fac(3)
exp5(x) = 1+x+pow(x,2)/fac(2)+pow(x,3)/fac(3)+pow(x,4)/fac(4)
...
```

每个函数都比前一个函数更接近 e^x 的近似值。在这里，pow(x,n) 是标准库函数，返回 x^n。标准库中没有阶乘函数，因此我们必须定义自己的：

```
int fac(int n)    // factorial(n); n!
{
    int r = 1;
    while (n>1) {
        r*=n;
        --n;
    }
    return r;
}
```

