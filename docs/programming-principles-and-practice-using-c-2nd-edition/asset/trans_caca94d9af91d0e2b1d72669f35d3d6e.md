
我们将首先介绍完整的类，然后讨论其细节：

```
class Shape { // deals with color and style and holds sequence of lines
public:
    void draw() const; // deal with color and draw lines
    virtual void move(int dx, int dy); // move the shape +=dx and +=dy

    void set_color(Color col);
    Color color() const;

    void set_style(Line_style sty);
    Line_style style() const;

    void set_fill_color(Color col);
    Color fill_color() const;

    Point point(int i) const; // read-only access to points
    int number_of_points() const;

    Shape(const Shape&) = delete; // prevent copying
    Shape& operator=(const Shape&) = delete;

    virtual ~Shape() { }
protected:
    Shape() { }
    Shape(initializer_list<Point> lst); // add() the Points to this Shape

    virtual void draw_lines() const; // draw the appropriate lines
    void add(Point p); // add p to points
    void set_point(int i, Point p); // points[i]=p;
private:
    vector<Point> points; // not used by all shapes
    Color lcolor (fl_color()); // color for lines and characters (with default)
    Line_style ls (0);
    Color fcolor (Color::invisible); // fill color
};
```

这是一个相对复杂的类，旨在支持多种图形类，并表示屏幕上形状的一般概念。然而，它仍然只有四个数据成员和15个函数。此外，这些函数都非常简单，以便我们能够专注于设计问题。在本节的其余部分，我们将逐一介绍成员，并解释它们在设计中的作用。

## 14.2.1 抽象类

首先考虑Shape的构造函数：

```
protected:
Shape() { }
Shape(initializer_list<Point> lst); // add() the Points to this Shape
```

构造函数是protected的。这意味着它们只能直接从派生自Shape的类中使用（使用:Shape表示法）。换句话说，Shape只能作为Line和Open_polyline等类的基类。该protected:的目的是确保我们不会直接创建Shape对象。例如：

```
Shape ss; // error: cannot construct Shape
```

Shape的设计仅作为基类。在这种情况下，即使允许人们直接创建Shape对象，也不会发生什么特别糟糕的事情，但通过限制使用，我们保留了对Shape进行修改的可能性，这些修改可能使其不适合直接使用。此外，通过禁止直接创建Shape对象，我们直接模拟了这样一个观念：我们不能拥有/使用一般的形状，只能使用特定的形状，例如Circle和Closed_polyline。想想看！一个形状长什么样？唯一合理的回答是反问“哪种形状？”我们用Shape表示的形状概念是一个抽象概念。这是一个重要且经常有用的设计观念，因此我们不想在程序中妥协它。允许用户直接创建Shape对象将会践踏我们将类视为概念直接表示的理想。

默认构造函数将成员设置为默认值。同样，用于实现的底层库FLTK“显露无遗”。然而，用户不会直接提及FLTK的颜色和样式概念。它们只是我们Shape、Color和Line_style类实现的一部分。vector<Point>默认为空向量。

初始化列表构造函数也使用默认初始化器，然后将其参数列表中的元素add()到Shape中：

```
Shape::Shape(initializer_list<Point> lst)
{
    for (Point p : lst) add(p);
}
```

如果一个类只能用作基类，则它是抽象类。实现这一点的另一种——更常见——方法称为纯虚函数；参见§14.3.5。可以用于创建对象的类——即抽象类的对立面——称为具体类。请注意，abstract和concrete只是日常区分的技术术语。我们可能会去商店买一台相机。然而，我们不能只要求一台相机就带回家。哪个品牌的相机？哪个特定型号的相机？camera一词是一个概括；它指代一个抽象概念。Olympus E-M5指代一种特定的相机，我们（支付大量现金后）可能会获得其特定实例：一台带有唯一序列号的特定相机。因此，“camera”很像抽象（基）类；“Olympus E-M5”很像具体（派生）类，而我手中的实际相机（如果我买了它）很像一个对象。

该声明

```
virtual ~Shape() { }
```

定义了一个虚析构函数。目前我们不会使用它，因此将解释留到§17.5.2，我们将在那里展示一个用法。

## 14.2.2 访问控制

Shape类将所有数据成员声明为private：

```
private:
    vector<Point> points;
    Color lcolor (fl_color());    // color for lines and characters (with default)
    Line_style ls (0);
    Color fcolor (Color::invisible);    // fill color
```

数据成员的初始化器不依赖于构造函数参数，因此我在数据成员声明中指定了它们。一如既往，vector的默认值为“空”，因此我不必明确说明。构造函数将应用这些默认值。

由于Shape的数据成员被声明为private，我们需要提供访问函数。有几种可能的样式来做到这一点。我们选择了一个我们认为简单、方便且易读的样式。如果我们有一个表示属性X的成员，我们提供一对函数X()和set_X()，分别用于读取和写入。例如：

```
void Shape::set_color(Color col)
{
    lcolor = col;
}
```

```
Color Shape::color() const
{
    return lcolor;
}
```

这种样式的主要不便之处在于，你不能将成员变量命名为与其读取函数相同的名称。一如既往，我们为函数选择了最方便的名称，因为它们是公共接口的一部分。我们如何命名私有变量则无关紧要。请注意我们使用const的方式，以指示读取函数不会修改其Shape（§9.7.4）。

Shape维护一个名为points的Point向量，以支持其派生类。我们提供add()函数用于向points添加Point：

```
void Shape::add(Point p) // protected
{
    points.push_back(p);
}
```

当然，points最初为空。我们决定为Shape提供一个完整的功能接口，而不是让用户（甚至派生自Shape的类的成员函数）直接访问数据成员。对一些人来说，提供功能接口是不言而喻的，因为他们认为将类的任何数据成员设为public都是糟糕的设计。对另一些人来说，我们的设计似乎过于限制，因为我们不允许直接写入派生类的所有成员。

从Shape派生的形状，例如Circle和Polygon，知道其点的含义。基类Shape并不“理解”这些点；它只存储它们。因此，派生类需要控制如何添加点。例如：

- Circle和Rectangle不允许用户添加点；那根本说不通。多一个点的矩形是什么？（§12.7.6）
- Lines只允许添加点对（而不是单个点；§13.3）。
- Open_polyline和Marks允许添加任意数量的点。
- Polygon只允许通过检查交点的add()添加点（§13.8）。

我们将add()设为protected（即仅可从派生类访问），以确保派生类控制如何添加点。如果add()是public（任何人都可以添加点）或private（只有Shape可以添加点），这种功能与我们形状理念的紧密匹配就不可能实现。

同样，我们将set_point(i)设为protected。一般来说，只有派生类才知道点的含义以及是否可以在不违反不变量的情况下更改它。例如，如果我们有一个定义为六个点集合的Regular_hexagon类，更改单个点会使结果图形“不是正六边形”。另一方面，如果我们更改矩形的一个点，结果仍然是一个矩形。事实上，在我们的示例类和代码中，我们没有发现set_point()的需求，因此提供set_point()只是为了确保我们可以读取和设置Shape的每个属性这一规则成立。例如，如果我们想要一个Mutable_rectangle，我们可以从Rectangle派生它并提供更改点的操作。

我们将Point向量points设为private，以防止其被不希望的修改。为了使其有用，我们还需要提供对它的访问：

```
void Shape::set_point(int i, Point p)     // not used: not necessary so far
{
    points[i] = p;
}

Point Shape::point(int i) const
{
    return points[i];
}

int Shape::number_of_points() const
{
    return points.size();
}
```

在派生类成员函数中，这些函数的用法如下：

```
void Lines::draw_lines() const
// draw lines connecting pairs of points
{
    for (int i=1; i<number_of_points(); i+=2)
        fl_line(point(i-1).x,point(i-1).y,point(i).x,point(i).y);
}
```

你可能会担心所有这些平凡的访问函数。它们效率低下吗？它们会减慢程序速度吗？它们会增加生成代码的大小吗？
