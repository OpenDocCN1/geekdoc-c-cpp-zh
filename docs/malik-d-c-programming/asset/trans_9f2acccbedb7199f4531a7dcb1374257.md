

```cpp
double rectangleType::perimeter() const
{
    return 2 * (length + width);
}
void rectangleType::print() const
{
    cout << "Length = " << length
         << "; Width = " << width;
}
rectangleType::rectangleType(double l, double w)
{
    setDimension(l, w);
}
rectangleType::rectangleType()
{
    length = 0;
    width = 0;
}
```

现在考虑以下类 boxType 的定义，它派生自类 rectangleType：

```cpp
class boxType: public rectangleType
{
public:
    void setDimension(double l, double w, double h);
    //Function to set the length, width, and height
    //of the box.
    //Postcondition: length = l; width = w; height = h;
    double getHeight() const;
    //Function to return the height of the box.
    //Postcondition: The value of height is returned.
    double area() const;
    //Function to return the surface area of the box.
    //Postcondition: The surface area of the box is
    //calculated and returned.
    double volume() const;
    //Function to return the volume of the box.
    //Postcondition: The volume of the box is
    //calculated and returned.
    void print() const;
    //Function to output the length, width, and height of a box.
    boxType();
    //Default constructor
    //Postcondition: length = 0; width = 0; height = 0;
    boxType(double l, double w, double h);
    //Constructor with parameters
    //Postcondition: length = l; width = w; height = h;

private:
    double height;
};
```

图 11-3 显示了类 boxType 的 UML 类图及其继承层次结构。

![](img/aa84ba351d82a9d82a66bc1df372151c_795_0.png)

图 11-3 类 boxType 的 UML 类图及其继承层次结构

从类 boxType 的定义可以清楚地看出，类 boxType 派生自类 rectangleType，并且是公有继承。因此，类 rectangleType 的所有公有成员都是类 boxType 的公有成员。类 boxType 还重写（重新定义）了函数 print 和 area。

通常，在编写派生类成员函数的定义以指定对基类公有成员函数的调用时，我们执行以下操作：

- 如果派生类重写了基类的公有成员函数，那么要指定对该基类公有成员函数的调用，请使用基类名称，后跟作用域解析运算符 ::，再后跟带有适当参数列表的函数名。例如，要调用类 rectangleType 的函数 area，语句为：rectangleType::area()。

- 如果派生类没有重写基类的公有成员函数，则可以使用函数名和适当的参数列表来指定对该公有成员函数的调用。（有关在派生类中重载的基类成员函数，请参见以下注释。）

如果派生类重载了基类的公有成员函数，那么在编写派生类成员函数的定义时，要指定对该（重载的）基类成员函数的调用（取决于编译器），您可能需要使用基类名称，后跟作用域解析运算符 ::，再后跟带有适当参数列表的函数名。有关示例，请参见本节后面给出的函数 setDimension（类 boxType）的定义。

接下来，让我们编写类 boxType 的成员函数 print 的定义。

类 boxType 有三个成员变量：length、width 和 height。类 boxType 的成员函数 print 打印这些成员变量的值。要编写类 boxType 的函数 print 的定义，请牢记以下几点：

- 成员变量 length 和 width 是类 rectangleType 的私有成员，因此不能在类 boxType 中直接访问。因此，在编写类 boxType 的函数 print 的定义时，我们不能直接访问 length 和 width。

- 类 rectangleType 的成员变量 length 和 width 只能通过类 rectangleType 的公有成员函数被类 boxType 访问。因此，在编写类 boxType 的成员函数 print 的定义时，我们必须调用类 rectangleType 的成员函数 print 来打印 length 和 width 的值。打印 length 和 width 的值后，我们可以直接输出 height 的值，因为它是类 boxType 的成员。

要在 boxType 的成员函数 print 的定义中调用 rectangleType 的成员函数 print，必须使用以下语句：

```cpp
rectangleType::print();
```

此语句确保我们调用的是基类 rectangleType 的成员函数 print，而不是类 boxType 的。

类 boxType 的成员函数 print 的定义如下：

```cpp
void boxType::print() const
{
    rectangleType::print(); //to print the length and width
    cout << " Height = " << height;
}
```

让我们编写类 boxType 其余成员函数的定义。

函数 setDimension 的定义如下：

```cpp
void boxType::setDimension(double l, double w, double h)
{
    rectangleType::setDimension(l, w);

    if (h >= 0)
        height = h;
    else
        height = 0;
}
```

请注意，在前面的函数 setDimension 的定义中，对类 rectangleType 的成员函数 setDimension 的调用前面加上了类名和作用域解析运算符，尽管类 boxType 重载（而不是重写）了函数 setDimension。

函数 getHeight 的定义如下：

```cpp
double boxType::getHeight() const
{
    return height;
}
```

类 boxType 的成员函数 area 用于确定盒子的表面积。要确定盒子的表面积，我们需要访问盒子的长度和宽度，它们被声明为类 rectangleType 的私有成员。因此，我们使用类 rectangleType 的成员函数 getLength 和 getWidth 分别获取长度和宽度。因为类 boxType 不包含任何名为 getLength 或 getWidth 的成员函数，所以我们可以调用类 rectangleType 的这些成员函数，而无需将它们与基类名称耦合。

```cpp
double boxType::area() const
{
    return 2 * (getLength() * getWidth()
        + getLength() * height
        + getWidth() * height);
}
```

类 boxType 的成员函数 volume 用于确定盒子的体积。要确定盒子的体积，可以将盒子的长度、宽度和高度相乘，或者将盒子底面积乘以其高度。让我们使用第二种方法来编写成员函数 volume 的定义。为此，您可以使用类 rectangleType 的成员函数 area 来确定底面积。因为类 boxType 重写了成员函数 area，所以要指定对类 rectangleType 的成员函数 area 的调用，我们使用基类名称和作用域解析运算符，如下面的定义所示：

```cpp
double boxType::volume() const
{
    return rectangleType::area() * height;
}
```

在下一节中，我们将讨论在编写派生类构造函数的定义时如何指定对基类构造函数的调用。

## 派生类和基类的构造函数

派生类可以有自己的私有成员变量，因此派生类可以显式包含自己的构造函数来初始化它们。当我们声明派生类对象时，该对象继承基类的成员，但派生类对象不能直接访问基类的私有（数据）成员。派生类的成员函数也是如此。也就是说，派生类的成员函数不能直接访问基类的私有成员。

因此，派生类的构造函数只能（直接）初始化从基类继承的（公共数据）成员。因此，当声明派生类对象时，它还必须触发基类某个构造函数的执行。此外，对基类构造函数的这种触发是在派生类构造函数定义的头部中指定的。

首先，让我们编写类 boxType 的默认构造函数的定义。请回顾，如果一个类包含默认构造函数，并且在声明对象时未指定任何值，则默认构造函数将执行并初始化对象。因为类 rectangleType 包含默认构造函数，所以在编写类 boxType 的默认构造函数定义时，我们不指定基类的任何构造函数。

```cpp
boxType::boxType()
{
    height = 0.0;
}
```

要编写类 boxType 带参数构造函数的定义，我们首先编写类 boxType 构造函数的头部，其中包括基类和派生类构造函数所需的所有参数；即 boxType 和 rectangleType 所需的所有参数。然后，为了触发带参数的基类构造函数的执行，我们在派生类构造函数定义的头部添加一个冒号 (:)，后跟基类构造函数的名称及其参数。实际上，我们通过冒号将基类构造函数“附加”到派生类构造函数上。派生类构造函数获取其自身和基类构造函数所需的所有参数，然后将基类参数传递给其构造函数。

