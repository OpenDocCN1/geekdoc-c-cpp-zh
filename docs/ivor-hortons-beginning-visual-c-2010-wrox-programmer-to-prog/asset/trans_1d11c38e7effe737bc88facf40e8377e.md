

Draw() 函数不会在每次调用时都创建一个新的 Pen 对象。一个积极的副作用是，现在添加使用不同线条样式绘制的功能将变得轻而易举，因为只需要更改笔的属性即可。

## 标准笔

有时，你可能不希望对所使用的 Pen 对象的属性拥有完全的灵活性。在这种情况下，可以使用 System::Drawing::Pens 类，该类定义了大量标准笔，用于以给定颜色绘制宽度为 1 的线条。例如，Pens::Black 和 Pens::Beige 是分别用于绘制黑色和米色线条的标准笔。请注意，无法修改标准笔——所见即所得。有关标准笔颜色的完整列表，请查阅 Pens 类的文档。

## 定义矩形

将封装 CLR Sketcher 矩形的类定义添加到 Elements.h：

```
public ref class Rectangle : Element
{
protected:
    int width;
    int height;

public:
    Rectangle(Color color, Point p1, Point p2)
    {
        pen = gcnew Pen(color);
        this->color = color;
        position = Point(Math::Min(p1.X, p2.X), Math::Min(p1.Y, p2.Y));
        width = Math::Abs(p1.X - p2.X);
        height = Math::Abs(p1.Y - p2.Y);
        boundRect = System::Drawing::Rectangle(position, Size(width, height));
    }

    virtual void Draw(Graphics^ g) override
    {
        g->DrawRectangle(pen, position.X, position.Y, width, height);
    }
}
```

矩形由左上角位置以及宽度和高度定义，因此你已定义类成员来存储这些值。与 Sketcher 的 MFC 版本一样，你需要从传递给构造函数的点计算出左上角的坐标。在这里，你使用一个构造函数将类的继承成员 boundRect 定义为 System::Drawing::Rectangle，该构造函数的第一个参数是指定左上角的 Point 对象。第二个参数是封装矩形宽度和高度的 System::Drawing::Size 对象。Draw() 函数使用传递给 Draw() 函数的 Graphics 对象 g 的 DrawRectangle() 函数在窗体上绘制矩形。

## 定义圆

Elements.h 中 Circle 类的定义也非常简单：

```
public ref class Circle : Element
{
protected:
    int width;
    int height;

public:
    Circle(Color color, Point center, Point circum)
    {
        pen = gcnew Pen(color);
        this->color = color;
        int radius = safe_cast<int>(Math::Sqrt(
            (center.X-circum.X)*(center.X-circum.X) +
            (center.Y-circum.Y)*(center.Y-circum.Y)));
        position = Point(center.X - radius, center.Y - radius);
        width = height = 2*radius;
        boundRect = System::Drawing::Rectangle(position, Size(width, height));
    }

    virtual void Draw(Graphics^ g) override
    {
        g->DrawEllipse(pen, position.X, position.Y, width, height);
    }
};
```

传递给构造函数的两个点分别是圆心和圆周上的一个点。半径是这两个点之间的距离，由 Math::Sqrt() 函数计算得出。要绘制圆，你需要矩形的宽度和高度来围住圆，这两个值均为半径的两倍。要绘制圆，你使用 Graphics 对象 g 的 DrawEllipse() 函数。

## 定义曲线

表示曲线的类稍微棘手一些，因为你将把它绘制为连接一组点的一系列线段。与 Sketcher 的 MFC 版本一样，你需要一种方法在 Curve 对象中存储任意数量的点。STL/CLR 容器看起来是一个有前途的解决方案，而 vector<Point> 容器是存储曲线上点的不错选择。基于此，Curve 类定义如下：

```
public ref class Curve : Element
{
private:
    vector<Point>^ points;

public:
    Curve(Color color, Point p1, Point p2)
    {
        pen = gcnew Pen(color);
        this->color = color;
        points = gcnew vector<Point>();
        position = p1;
        points->push_back(p2 - Size(position));

        // Find the minimum and maximum coordinates
        int minX = p1.X < p2.X ? p1.X : p2.X;
        int minY = p1.Y < p2.Y ? p1.Y : p2.Y;
        int maxX = p1.X > p2.X ? p1.X : p2.X;
        int maxY = p1.Y > p2.Y ? p1.Y : p2.Y;
        int width = Math::Max(2, maxX - minX);
        int height = Math::Max(2, maxY - minY);
        boundRect = System::Drawing::Rectangle(minX, minY, width, height);
    }

    // Add a point to the curve
    void AddPoint(Point p)
    {
        points->push_back(p - Size(position));

        // Modify the bounding rectangle to accommodate the new point
        if(p.X < boundRect.X)
        {
            boundRect.Width = boundRect.Right - p.X;
            boundRect.X = p.X;
        }
        else if(p.X > boundRect.Right)
        {
            boundRect.Width = p.X - boundRect.Left;
        }

        if(p.Y < boundRect.Y)
        {
            boundRect.Height = boundRect.Bottom - p.Y;
            boundRect.Y = p.Y;
        }
        else if(p.Y > boundRect.Bottom)
        {
            boundRect.Height = p.Y - boundRect.Top;
        }
    }

    virtual void Draw(Graphics^ g) override
    {
        Point previous(position);
        Point temp;
        for each(Point p in points)
        {
            temp = position + Size(p);
            g->DrawLine(pen, previous, temp);
            previous = temp;
        }
    }
};
```

不要忘记向 Elements.h 添加 cliext/vector 头文件的 #include 指令。你还需要为 cliext 命名空间添加 using 指令。

你最初从曲线上的前两个点创建 Curve 对象。第一个点 p1 定义曲线的位置，因此你将其存储在 position 中。因为你是相对于原点绘制曲线，所以第二个点必须相对于 position 指定，因此你通过减去从 p2 构造的 Size 对象来计算此值，并将结果存储在 points 容器中。Point 类定义的加法和减法运算符分别用于添加或减去 Size 对象。Size 是一个值类，具有 Width 和 Height 属性，通常用于矩形。在 Point 类的加法和减法运算符中，Width 被视为 X 分量，Height 被视为 Y 分量。你通过修改每个点的坐标使其相对于 position 定义，然后调用 Add() 成员函数将后续点添加到 vector<Point> 容器中。

构造函数通过获取最小和最大坐标值，并分别使用这些值来确定左上角点坐标以及矩形的宽度和高度，从而根据前两个点为曲线创建初始边界矩形。曲线可能是一条垂直或水平线，这会导致宽度或高度为 0，因此宽度和高度始终设置为至少 2。Add() 函数更新 boundRect 引用的对象，以容纳其添加到容器中的新点。

System::Drawing::Rectangle 对象的 Right 属性对应于左上角位置的 x 坐标与宽度之和。Bottom 属性是 y 坐标与高度之和。这些属性是只读的。还有 Left 和 Top 属性也是只读的，它们分别对应矩形左边缘的 x 坐标和上边缘的 y 坐标。System::Drawing::Rectangle 对象的 x、y、Width 和 Height 属性分别是左上角的 x 和 y 坐标以及宽度和高度；你可以获取和设置这些属性。

你在 Draw() 方法中开始绘制曲线，首先将 previous 变量初始化为 position，这定义了第一条线段的起点。然后，你遍历 points 容器中的点，通过将从 p 构造的 Size 对象添加到 position 来获取每个点的绝对坐标。Graphics 对象的 DrawLine() 成员绘制线条；然后，你将最后一个绝对点存储在 previous 中，以便它成为下一条线段的起点。在下一章中，你将能够大大改进这种相当笨拙的绘制曲线机制。

## 实现 MouseMove 事件处理程序

MouseMove 事件处理程序会创建当前类型的临时 Element 对象。向 Form1 类添加一个名为 tempElement 的私有成员，类型为 Element^，用于存储对临时元素的引用，并在 Form1 构造函数的初始化列表中将其初始化为 nullptr。此临时元素最终将由 MouseUp 事件处理程序存储到草图中，因为 MouseUp 事件标志着元素绘制过程的结束，但你将在下一章中处理此问题。不要忘记在 Form1.h 头文件开头添加 Elements.h 头文件的 #include 指令；否则，编译器将无法识别 Element 类型，代码也无法编译。

你希望仅在 Form1 类的 drawing 成员为 true 时才在 MouseMove 事件处理程序中创建元素，因为这是 MouseDown 事件处理程序记录元素绘制已开始的方式。以下是你之前添加到 Form1 类的 MouseMove 事件处理程序的实现代码：

```
private: System::Void Form1_MouseMove(System::Object^ sender,
System::Windows::Forms::MouseEventArgs^ e)
{

