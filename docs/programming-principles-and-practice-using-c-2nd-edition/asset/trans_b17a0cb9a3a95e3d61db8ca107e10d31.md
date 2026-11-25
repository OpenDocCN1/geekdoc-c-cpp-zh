

一些图形/GUI系统将矩形视为特殊对象的原因之一，是判断哪些像素位于矩形内部的算法，比其他形状（如 Polygons 和 Circles）简单得多——因此也快得多。因此，“填充颜色”（即矩形内部空间的颜色）这一概念在矩形中的使用比其他形状更为常见。我们可以在构造函数中设置填充颜色，或通过操作 set_fill_color() 进行设置（由 Shape 提供，连同其他与颜色相关的服务）：

```
Rectangle rect00 (Point(150,100),200,100);
Rectangle rect11 (Point(50,50),Point(250,150));
Rectangle rect12 (Point(50,150),Point(230,250)); // just below rect11
Rectangle rect21 (Point(250,50),200,100); // just to the right of rect11
Rectangle rect22 (Point(250,150),200,100); // just below rect21
```

```
rect00.set_fill_color(Color::yellow);
rect11.set_fill_color(Color::blue);
rect12.set_fill_color(Color::red);
rect21.set_fill_color(Color::green);
```

This produces

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_495_0.png)

当没有填充颜色时，矩形是透明的；这就是你能看到黄色 rect00 的一个角的原因。

我们可以在窗口中移动图形（§14.2.3）。例如：

```
rect11.move(400,0); // to the right of rect21
rect11.set_fill_color(Color::white);
win12.set_label("rectangles 2");
```

This produces

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_496_0.png)

请注意，只有白色 rect11 的一部分适合窗口。不适合的部分会被“裁剪”；也就是说，它在屏幕上的任何位置都不会显示。

还要注意，图形是层叠放置的。这就像你在桌子上放一叠纸一样。你放的第一张会在最底部。我们的 Window（§E.3）提供了一种重新排序图形的简单方法。你可以告诉窗口将一个图形放在最上方（使用 Window::put_on_top()）。例如：

```
win12.put_on_top(rect00);
win12.set_label("rectangles 3");
```

This produces

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_497_0.png)

请注意，即使我们填充了（除一个以外的所有）矩形，仍然可以看到构成矩形的线条。如果不喜欢这些轮廓，可以将其移除：

```
rect00.set_color(Color::invisible);
rect11.set_color(Color::invisible);
rect12.set_color(Color::invisible);
rect21.set_color(Color::invisible);
rect22.set_color(Color::invisible);
```

We get

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_497_1.png)

请注意，当填充颜色和线条颜色都设置为 invisible 时，rect22 将不再可见。

由于 Rectangle 需要同时处理线条颜色和填充颜色，因此它的 drawLines() 有点混乱：

```cpp
void Rectangle::drawLines() const
{
    if (fill_color().visibility()) {   // if fill
        fl_color(fill_color().as_int());
        fl_rectf(point(0).x,point(0).y,w,h);
    }

    if (color().visibility()) {    // if lines on top of fill
        fl_color(color().as_int());
        fl_rect(point(0).x,point(0).y,w,h);
    }
}
```

如你所见，FLTK 提供了用于绘制矩形填充（fl_rectf()）和矩形轮廓（fl_rect()）的函数。默认情况下，我们两者都绘制（线条/轮廓在上方）。

## 13.10 管理未命名对象

到目前为止，我们为所有图形对象都命名了。当需要大量对象时，这变得不可行。例如，让我们绘制 FLTK 调色板中 256 种颜色的简单颜色图表；也就是说，让我们制作 256 个彩色正方形，并以 16×16 矩阵的形式绘制它们，以显示颜色值相近的颜色之间的关系。首先，这是结果：

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_498_0.png)

为那 256 个正方形命名不仅乏味，而且愚蠢。左上角正方形显而易见的“名称”是它在矩阵中的位置 (0,0)，任何其他正方形同样由坐标对 (i,j) 标识（“命名”）。本示例需要的是对象矩阵的等价物。我们曾考虑使用 vector<Rectangle>，但结果证明不够灵活。例如，拥有一组未命名对象（元素）且它们不全是同一类型会很有用。我们在 §14.3 中讨论了该灵活性问题。在此，我们将介绍我们的解决方案：一种可以容纳命名对象和未命名对象的 vector 类型：

```
template<class T> class Vector_ref {
public:
    void push_back(T&);        // add a named object
    void push_back(T*);        // add an unnamed object

    T& operator[](int i);      // subscripting: read and write access
    const T& operator[](int i) const;

    int size() const;

};
```

使用它的方式与标准库 vector 非常相似：

```
Vector_ref<Rectangle> rect;

Rectangle x (Point(100,200),Point(200,300));
rect.push_back(x);        // add named

rect.push_back(new Rectangle(Point(30,60),Point(80,90))); // use function

for (int i=0; i<rect.size(); ++i) rect[i].move(10,10);    // use rect
```

我们在第 17 章中解释 new 运算符，Vector_ref 的实现将在附录 E 中介绍。目前，只需知道我们可以使用它来容纳未命名对象即可。new 运算符后跟类型名称（此处为 Rectangle），可选地后跟初始化列表（此处为 (Point(30,60),Point(80,90))）。有经验的程序员会很高兴地听到，本示例中我们没有引入内存泄漏。

有了 Rectangle 和 Vector_ref，我们就可以玩转颜色。例如，我们可以绘制上面所示的 256 种颜色的简单颜色图表：

```
Vector_ref<Rectangle> vr;

for (int i = 0; i<16; ++i)
    for (int j = 0; j<16; ++j) {
        vr.push_back(new Rectangle(Point(i*20,j*20),20,20));
        vr[vr.size()-1].set_fill_color(Color(i*16+j));
        win.attach(vr[vr.size()-1]);
    }
}
```

我们创建一个包含 256 个 Rectangle 的 Vector_ref<Rectangle>，在窗口中以 16×16 矩阵的图形方式组织。我们给这些 Rectangle 分配颜色 0、1、2、3、4，依此类推。创建每个 Rectangle 后，我们将其附加到窗口，以便将其显示：

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_500_0.png)

## 13.11 文本

显然，我们希望能够在显示中添加文本。例如，我们可能希望为 §13.8 中我们的“奇怪”Closed 折线添加标签：

```
Text t(Point(200,200), "A closed polyline that isn't a polygon");
t.set_color(Color::blue);
```

We get

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_501_0.png)

基本上，Text 对象定义从 Point 开始的一行文本。该 Point 将是文本的左下角。将字符串限制为单行的原因是确保跨系统的可移植性。不要尝试插入换行符；它在窗口中可能也可能不会表示为换行符。字符串流（§11.4）对于为 Text 对象组合要显示的字符串很有用（示例见 §12.7.7 和 §12.7.8）。Text 的定义如下：

```
struct Text : Shape {
  // If the Point is the bottom left of the first letter
  Text(Point x, const string& s)
    : lab(x) {
    add(x);
  }

  void draw_lines() const;

  void set_label(const string& s) { lab = s; }
  string label() const { return lab; }

  void set_font(Font f) { int fnt = f; }
  Font font() const { return int fnt; }

  void set_font_size(int s) { int_sz = s; }
  int font_size() const { return int sz; }
}
```

```
private:
    string lab; // label
    Font fnt (fl_font());
    int fnt_sz ((fl_size()<14)?14:fl_size());
};
```

如果你希望字体字符大小小于 14 或大于 FLTK 默认值，则必须显式设置。这是一个保护用户免受底层库行为可能变化影响的测试示例。在此情况下，FLTK 的一次更新以导致字符变小的方式更改了其默认值，从而破坏了现有程序，我们决定防止该问题。

我们将初始化器作为成员初始化器提供，而不是作为构造函数初始化列表的一部分，因为初始化器不依赖于构造函数参数。

Text 有其自己的 draw_lines()，因为只有 Text 类知道其字符串的存储方式：

```
void Text::draw_lines() const
{
    fl_draw(lab.c_str(),point(0).x,point(0).y);
}
```

字符的颜色的确定方式与由线条组成的形状（如 Open_polyline 和 Circle）中的线条完全相同，因此你可以使用 set_color() 选择颜色，并通过 color() 查看当前使用的颜色。字符大小和字体的处理方式类似。预定义字体数量较少：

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
```

