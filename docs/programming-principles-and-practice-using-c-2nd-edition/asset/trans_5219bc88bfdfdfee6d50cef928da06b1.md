
不，它们都会被编译器编译掉（“内联”）。调用 number of points() 占用的内存字节数和执行的指令数，与直接调用 points.size() 完全相同。

这些访问控制的考量和决策很重要。我们本可以提供 Shape 的这个近似最小版本：

```
struct Shape {        // close-to-minimal definition — too simple — not used
    Shape(){}
    Shape(initializer_list<Point>);
    void draw() const;        // deal with color and draw_lines
    virtual void draw_lines() const;    // draw the appropriate lines
    virtual void move(int dx, int dy);  // move the shape +=dx and +=dy
    virtual ~Shape();

    vector<Point> points;       // not used by all shapes
    Color icolor;
    Line_style ls;
    Color flcolor;
};
```

那些额外的 12 个成员函数和两行访问说明（private: 和 protected:）增加了什么价值？基本答案是，保护表示可确保它不会以类设计师未预料到的方式发生变化，从而让我们以更少的努力编写更好的类。这是关于“不变式”（§9.4.3）的论点。在这里，在我们定义从 Shape 派生的类时，会指出这些优点。一个简单的例子是，早期版本的 Shape 使用了

```
Fl_Color icolor;
int line_style;
```

这被证明过于限制（int 类型的线条样式不优雅地支持线条宽度，Fl_Color 无法容纳不可见），并导致了一些混乱的代码。如果这两个变量是公有的，并在用户代码中使用，我们只能以破坏该代码为代价来改进我们的接口库（因为它提到了 icolor 和 line_style 这两个名称）。

此外，访问函数通常提供记号上的便利。例如，s.add(p) 比 s.points.push_back(p) 更易读、更易写。

## 14.2.3 绘制形状

我们现在已经描述了类 Shape 的几乎所有内容，除了它的真正核心：

```
void draw() const; // deal with color and call draw_lines
virtual void draw_lines() const; // draw the lines appropriately
```

Shape 最基本的工作是绘制形状。我们可以从 Shape 中移除所有其他功能，或者让它不拥有自己的数据，而不会造成重大的概念损害（参见 §14.4），但绘制是 Shape 的核心业务。它使用 FLTK 和操作系统的基本机制来实现这一点，但从用户的角度来看，它仅提供两个函数：

- draw() 应用样式和颜色，然后调用 draw_lines()。
- draw_lines() 将像素放置到屏幕上。

draw() 函数并未使用任何新颖的技术。它只是调用 FLTK 函数来设置 Shape 中指定的颜色和样式，调用 draw_lines() 在屏幕上执行实际绘制，然后尝试将颜色和样式恢复到调用之前的状态：

```
void Shape::draw() const
{
    Fl_Color oldc = fl_color();
    // there is no good portable way of retrieving the current style
    fl_color(color.as_int()); // set color
    fl_line_style(fl_style(), ls.width()); // set style
    draw_lines();
    fl_color(oldc); // reset color (to previous)
    fl_line_style(0); // reset line style to default
}
```

不幸的是，FLTK 不提供获取当前样式的方法，因此样式只是被设置为默认值。这就是我们有时为了简单性和可移植性而不得不接受的妥协。我们不认为在我们的接口库中实现该功能是值得的。

请注意，Shape::draw() 不处理填充颜色或线条的可见性。这些由各个 draw_lines() 函数处理，因为它们更了解如何解释这些内容。原则上，所有颜色和样式处理都可以委托给各个 draw_lines() 函数，但那会相当重复。

现在考虑一下我们如何处理 draw_lines()。仔细想一想，你会意识到，Shape 函数很难为每种形状绘制所有需要绘制的内容。要做到这一点，要求每种形状的每一个像素都以某种方式存储在 Shape 对象中。如果我们保留 vector<Point> 模型，我们就必须存储大量的点。更糟的是，“屏幕”（即图形硬件）已经这样做了——而且做得更好。

为了避免这额外的工作和额外的存储，Shape 采用了另一种方法：它给每个 Shape（即每个从 Shape 派生的类）一个机会，来定义绘制它意味着什么。Text、Rectangle 或 Circle 类可能有自己独特的绘制方式。事实上，大多数类都有。毕竟，这些类“确切地知道”它们应该代表什么。例如，Circle 由一个点和一个半径定义，而不是，比如说，大量的线段。仅在需要时从点和半径生成 Circle 所需的位图，并不算太难或太昂贵。因此，Circle 定义了自己的 draw_lines()，我们希望调用它，而不是 Shape 的 draw_lines()。这就是 Shape::draw_lines() 声明中的 virtual 的含义：

```
struct Shape {
    // ...
    virtual void draw_lines() const; // let each derived class define its
    // ... // own draw_lines() if it so chooses
};
```

```
struct Circle : Shape {
    // ...
    void draw_lines() const; // “override” Shape::draw_lines()
    // ...
};
```

因此，如果 Shape 是 Circle，Shape 的 draw_lines() 必须以某种方式调用 Circle 的一个函数；如果 Shape 是 Rectangle，则调用 Rectangle 的一个函数。draw_lines() 声明中的 virtual 一词确保了这一点：如果从 Shape 派生的类定义了自己的 draw_lines()（与 Shape 的 draw_lines() 具有相同的类型），则会调用该 draw_lines()，而不是 Shape 的 draw_lines()。第 13 章展示了如何为 Text、Circle、Closed_polyline 等实现这一点。在派生类中定义一个函数，以便可以通过基类提供的接口使用它，这称为重写（overriding）。

请注意，尽管 draw_lines() 在 Shape 中起着核心作用，但它是 protected 的：它不打算由“普通用户”调用——那是 draw() 的作用——而只是作为 draw() 和从 Shape 派生的类使用的“实现细节”。

这完成了我们来自 §12.2 的显示模型。驱动屏幕的系统了解 Window。Window 了解 Shape，并可以调用 Shape 的 draw()。最后，draw() 调用特定种类形状的 draw_lines()。在用户代码中调用 gui_main() 会启动显示引擎。

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_535_0.png)

什么是 gui_main？到目前为止，我们在代码中还没有实际见过 gui_main。相反，我们使用 wait_for_button()，它以一种更简单的方式调用显示引擎。

Shape 的 move() 函数只是移动每个相对于当前位置存储的点：

```
void Shape::move(int dx, int dy) // move the shape +=dx and +=dy
{
    for (int i=0; i<points.size(); ++i) {
        points[i].x+=dx;
        points[i].y+=dy;
    }
}
```

与 draw_lines() 类似，move() 是 virtual 的，因为派生类可能有需要移动而 Shape 不知道的数据。例如，参见 Axis（§12.7.3 和 §15.4）。

move() 函数对 Shape 来说在逻辑上不是必需的；我们只是为了方便并提供另一个虚函数示例而提供了它。每种在其 Shape 中未存储点的 Shape 类型都必须定义自己的 move()。

## 14.2.4 复制与可变性

Shape 类声明了删除的拷贝构造函数和拷贝赋值运算符：

```
Shape(const Shape&) = delete;        // prevent copying
Shape& operator=(const Shape&) = delete;
```

其效果是消除原本默认的拷贝操作。例如：

```
void my_fct(Open_polyline& op, const Circle& c)
{
    Open_polyline op2 = op;        // error: Shape's copy constructor is deleted
    vector<Shape> v;
    v.push_back(c);                // error: Shape's copy constructor is deleted
    // . . .
    op = op2;                      // error: Shape's assignment is deleted
}
```

但拷贝在很多地方都很有用！看看那个 push_back()：没有拷贝，甚至很难使用 vector（push_back() 将其参数的副本放入其 vector 中）。为什么有人要通过禁止拷贝来给程序员制造麻烦？如果默认拷贝操作可能会造成麻烦，你就禁止它们。作为“麻烦”的典型示例，看看 my_fct()。我们无法将 Circle 拷贝到 v 中 Shape 大小的元素“槽”中；Circle 有半径，而 Shape 没有，因此 sizeof(Shape) < sizeof(Circle)。如果允许 push_back(v)，Circle 就会被“切片”，对生成的 Shape 元素的任何未来使用很可能导致崩溃；Circle 操作会假设存在一个尚未被拷贝的半径成员（r）：

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_536_0.png)

op2 的拷贝构造和对 op 的赋值都存在完全相同的问题。考虑：

```
Marked_polyline mp {"x"};
Circle c{10};
my_fct(mp,c);        // the Open_polyline argument refers to a Marked_polyline
```
