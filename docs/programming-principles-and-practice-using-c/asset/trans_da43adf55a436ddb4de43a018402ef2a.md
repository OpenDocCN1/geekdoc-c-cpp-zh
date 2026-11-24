
当没有填充颜色时，矩形是透明的；这就是你能看到黄色 rect100 的一个角的原因。

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_486_0.png)

我们可以在窗口中移动图形（§14.2.3）。例如：

```
rect11.move(400,0);        // to the right of rect21
rect11.set_fill_color(Color::white);
win12.set_label("rectangles 2");
```

这会产生

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_486_1.png)

注意，只有白色 rect11 的一部分能放入窗口。放不下的部分会被“裁剪”；也就是说，它在屏幕上任何地方都不显示。

还要注意，图形是层叠放置的。这就像你在桌上放纸张一样。先放的会在最下面。我们的 Window（§13.3）提供了一种简单的重新排序图形的方法。你可以告诉窗口将一个图形放到最上方（使用 Window::put_on_top()）。例如：

```
win12.put_on_top(rect100);
win12.set_label("rectangles 3");
```

这会产生

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_487_0.png)

注意，即使我们给（除一个以外的所有）矩形填充了颜色，仍然可以看到构成矩形的线条。如果不喜欢这些轮廓，可以将其移除：

```
rect100.set_color(Color::invisible);
rect11.set_color(Color::invisible);
rect12.set_color(Color::invisible);
rect21.set_color(Color::invisible);
rect22.set_color(Color::invisible);
```

我们得到

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_488_0.png)

注意，当填充颜色和线条颜色都设置为 invisible 时，rect22 将不再可见。

因为 Rectangle 需要同时处理线条颜色和填充颜色，所以它的 draw_lines() 有点混乱：

```
void Rectangle::draw_lines() const
{
    if (fill_color().visibility()) {    // fill
        fl_color(fill_color().as_int());
        fl_rectf(point(0).x,point(0).y,w,h);
    }

    if (color().visibility()) {    // lines on top of fill
        fl_color(color().as_int());
        fl_rect(point(0).x,point(0).y,w,h);
    }
}
```

正如你所见，FLTK 提供了用于绘制矩形填充（fl_rectf()）和矩形轮廓（fl_rect()）的函数。默认情况下，我们两者都绘制（线条/轮廓在上方）。

## 13.10 管理无名对象

迄今为止，我们为所有图形对象都命名了。当需要大量对象时，这变得不可行。举例来说，让我们绘制 FLTK 调色板中 256 种颜色的简单颜色图表；也就是说，制作 256 个彩色正方形，并将它们排列成一个 16×16 矩阵，以显示颜色值相近的颜色之间的关系。首先，这是结果：

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_489_0.png)

给这 256 个正方形命名不仅乏味，而且愚蠢。左上角正方形显而易见的“名称”是它在矩阵中的位置 (0,0)，其他任何正方形也同样通过坐标对 (i, j) 来标识（“命名”）。本示例需要的是一个对象矩阵。我们曾考虑使用 vector<Rectangle>，但结果发现它不够灵活。例如，拥有一个包含无名对象（元素）且这些对象不全是同一类型的集合会很有用。我们在 §14.3 中讨论了该灵活性问题。在此，我们只展示我们的解决方案：一种可以容纳有名对象和无名对象的 vector 类型：

```
template<class T> class Vector_ref {
public:
    // ...
    void push_back(T&); // add a named object
    void push_back(T*); // add an unnamed object

    T& operator[](int i); // subscribing: read and write access
    const T& operator[](int i) const;

    int size() const;
};
```

使用它的方式与标准库 vector 非常相似：

```
Vector_ref<Rectangle> rect;
```

```
Rectangle x(Point(100,200),Point(200,300));
rect.push_back(x); // add named
rect.push_back(new Rectangle(Point(50,60),Point(80,90))); // add unnamed
for (int i=0; i<rect.size(); ++i) rect[i].move(10,10); // use rect
```

我们在第 17 章解释 new 运算符，Vector_ref 的实现将在附录 E 中介绍。目前，只需知道我们可以使用它来容纳无名对象即可。new 运算符后面跟着一个类型名称（这里是 Rectangle），可选地后跟一个初始化列表（这里是 (Point(50,60),Point(80,90))）。有经验的程序员会很高兴地听到，本示例中我们没有引入内存泄漏。

有了 Rectangle 和 Vector_ref，我们就可以玩转颜色了。例如，我们可以编写上面所示 256 种颜色的简单颜色图表：

```
Vector_ref<Rectangle> vr;
for (int i = 0; i<16; ++i)
for (int j = 0; j<16; ++j) {
vr.push_back(new Rectangle(Point(i*20,j*20),20,20));
vr[vr.size()-1].set_fill_color(i*16+j);
win20.attach(vr[vr.size()-1]);
}
```

我们创建了一个包含 256 个 Rectangle 的 Vector_ref，在窗口中以 16×16 矩阵的形式图形化组织。我们给这些 Rectangle 赋予颜色 0、1、2、3、4，依此类推。每个 Rectangle 创建后，我们将其附加到窗口，以便将其显示：

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_490_0.png)

## 13.11 文本

显然，我们希望能够在显示中添加文本。例如，我们可能想要为 §13.8 中的那个“奇怪”的 Closed_polyline 添加标签：

```
Text t(Point(200,200),"A closed polyline that isn't a polygon");
t.set_color(Color::blue);
```

我们得到

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_491_0.png)

基本上，Text 对象定义了从一个 Point 开始的一行文本。该 Point 将是文本的左下角。将字符串限制为单行的原因是为了实现跨系统的可移植性。不要尝试插入换行符；它在你的窗口中可能也可能不会表示为换行符。字符串流（§11.4）对于为 Text 对象组合要显示的字符串很有用（示例见 §12.7 和 §12.8）。Text 的定义如下：

```
struct Text : Shape {
    // the point is the bottom left of the first letter
    Text(Point x, const string& s)
    : lab(s), fnt(fl_font()), fnt_sz(fl_size())
    { add(x); }
    void draw_lines() const;

    void set_label(const string& s) { lab = s; }
    string label() const { return lab; }

    void set_font(Font f) { fnt = f; }
    Font font() const { return fnt; }

    void set_font_size(int s) { fnt_sz = s; }
    int font_size() const { return fnt_sz; }

private:
    string lab;    // label
    Font fnt;
    int fnt_sz;
};
```

Text 有自己的 draw_lines()，因为只有 Text 类知道其字符串是如何存储的：

```
void Text::draw_lines() const
{
    fl_draw(lab.c_str(),point(0).x,point(0).y);
}
```

字符的颜色的确定方式与由线条组成的图形（例如 Open_polyline 和 Circle）中的线条颜色完全相同，因此你可以使用 set_color() 选择颜色，并通过 color() 查看当前使用的颜色。字符大小和字体的处理方式类似。预定义的字体数量较少：

```
class Font { // character font
public:
enum Font_type {
    helvetica=FL_HELVETICA,
    helvetica_bold=FL_HELVETICA_BOLD,
    helvetica_italic=FL_HELVETICA_ITALIC,
    helvetica_bold_italic=FL_HELVETICA_BOLD_ITALIC,
    courier=FL_COURIER,
    courier_bold=FL_COURIER_BOLD,
    courier_italic=FL_COURIER_ITALIC,
    courier_bold_italic=FL_COURIER_BOLD_ITALIC,
    times=FL_TIMES,
    times_bold=FL_TIMES_BOLD,
    times_italic=FL_TIMES_ITALIC,
    times_bold_italic=FL_TIMES_BOLD_ITALIC,
    symbol=FL_SYMBOL,
    screen=FL_SCREEN,
    screen_bold=FL_SCREEN_BOLD,
    zapf_dingbats=FL_ZAPF_DINGBATS
};

Font(Font_type f) : f(f) { }
Font(int f) : f(f) { }

int as_int() const { return f; }
private:
int f;
};
```

定义 Font 时使用的类定义风格与我们定义 Color（§13.4）和 Line_style（§13.5）时使用的风格相同。

## 13.12 圆

仅为了表明世界并非完全由矩形组成，我们提供了 Circle 类和 Ellipse 类。Circle 由一个中心和一个半径定义：

```
struct Circle : Shape {
    Circle(Point p, int rr); // center and radius
    void draw_lines() const;

    Point center() const;
    int radius() const { return r; }
    void set_radius(int rr) { r=rr; }
private:
    int r;
};
```

我们可以这样使用 Circle：

```
Circle c1(Point(100,200),50);
Circle c2(Point(150,200),100);
Circle c3(Point(200,200),150);
```
