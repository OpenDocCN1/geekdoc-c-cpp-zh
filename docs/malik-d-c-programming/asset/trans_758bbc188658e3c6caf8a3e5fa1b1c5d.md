

**基类。** 派生类继承基类的属性。因此，与其从头开始创建完全新的类，不如利用继承来降低软件开发的复杂性。

每个派生类反过来又可以成为未来派生类的基类。继承可以是单继承，也可以是多继承。在**单继承**中，派生类源自单个基类；在**多继承**中，派生类源自多个基类。本章主要讨论单继承。

继承可以被视为一种树状或层次结构，其中基类与其派生类一起显示。请考虑图 11-1 所示的树形图。

![](img/aa84ba351d82a9d82a66bc1df372151c_789_0.png)

图 11-1 继承层次结构

在此图中，shape 是基类。类 circle 和 rectangle 源自 shape，类 square 源自 rectangle。每个 circle 和每个 rectangle 都是 shape。每个 square 都是 rectangle。

派生类的一般语法为：

```
class className: memberAccessSpecifier baseClassName
{
    member list
};
```

其中 memberAccessSpecifier 为 public、protected 或 private。当未指定 memberAccessSpecifier 时，默认为私有继承。（我们将在本章后面讨论受保护继承。）

## 示例 11-1

假设我们已定义一个名为 shape 的类。以下语句指定类 circle 源自 shape，且为公有继承。

```cpp
class circle: public shape
{
    .
    .
    .
};
```

另一方面，请考虑类 circle 的以下定义：

```cpp
class circle: private shape
{
    .
    .
    .
};
```

这是私有继承。在此定义中，shape 的公有成员成为类 circle 的私有成员。因此，任何类型为 circle 的对象都不能直接访问这些成员。circle 的前一个定义等效于：

```cpp
class circle: shape
{
    .
    .
    .
};
```

也就是说，如果我们不使用 memberAccessSpecifier public 或 private，则基类的公有成员默认作为私有成员被继承。

关于基类和派生类的以下事实应牢记。

- 1. 基类的私有成员仍然是基类私有的；因此，派生类的成员不能直接访问它们。换句话说，当你编写派生类成员函数的定义时，即使基类的私有成员是派生类的成员，派生类也不能直接访问它们。

- 2. 基类的公有成员可以由派生类继承为公有成员或私有成员。也就是说，基类的公有成员可以成为派生类的公有成员或私有成员。这意味着，基类中原本是公有成员的内容，要么在派生类中保持为公有成员，要么成为私有成员。

- 3. 派生类可以包含额外的成员——数据和/或函数。

- 4. 派生类可以重新定义基类的公有成员函数。也就是说，在派生类中，你可以拥有一个与基类中的函数具有相同名称、参数个数和参数类型的成员函数，但函数体中的代码不同。然而，这种重新定义仅适用于派生类的对象，不适用于基类的对象。

- 5. 基类的所有成员变量也是派生类的成员变量。同样，基类的成员函数（除非被重新定义）也是派生类的成员函数。（在派生类中访问基类成员时，请记住规则 1。）

下一节将描述与继承相关的两个重要问题。第一个问题是在派生类中重新定义基类的成员函数。在讨论此问题时，我们还将说明如何在派生类中访问基类的私有（数据）成员。第二个关键继承问题与构造函数有关。派生类的构造函数不能直接访问基类的私有成员变量。因此，我们需要确保当派生类的构造函数执行时，从基类继承的私有成员变量也会被初始化。

## 重新定义（覆盖）基类的成员函数

假设类 derivedClass 源自类 baseClass。进一步假设 derivedClass 和 baseClass 都有一些成员变量。那么，类 derivedClass 的成员变量包括其自身的成员变量以及 baseClass 的成员变量。假设 baseClass 包含一个名为 print 的函数，用于打印 baseClass 的成员变量的值。现在，derivedClass 包含除了从 baseClass 继承的成员变量之外的成员变量。假设你想包含一个打印 derivedClass 成员变量值的函数。你可以为该函数指定任何名称。但是，在类 derivedClass 中，你也可以将此函数命名为 print（与 baseClass 使用的名称相同）。这称为重新定义（或覆盖）基类的成员函数。接下来，我们将通过示例说明如何重新定义基类的成员函数。

> **注意** 若要在派生类中重新定义基类的公有成员函数，派生类中对应的函数必须具有相同的名称、参数个数和参数类型。换句话说，在派生类中被重新定义的函数名称必须与基类中的名称相同，且参数集相同。如果基类和派生类中对应的函数名称相同但参数集不同，则这是派生类中的函数重载，这也是允许的。

请考虑以下类的定义：

```cpp
class rectangleType
{
public:
    void setDimension(double l, double w);
    //Function to set the length and width of the rectangle.
    //Postcondition: length = l; width = w;

    double getLength() const;
    //Function to return the length of the rectangle.
    //Postcondition: The value of length is returned.

    double getWidth() const;
    //Function to return the width of the rectangle.
    //Postcondition: The value of width is returned.

    double area() const;
    //Function to return the area of the rectangle.
    //Postcondition: The area of the rectangle is
    //               calculated and returned.

    double perimeter() const;
    //Function to return the perimeter of the rectangle.
    //Postcondition: The perimeter of the rectangle is
    //               calculated and returned.

    void print() const;
    //Function to output the length and width of
    //the rectangle.

    rectangleType();
    //Default constructor
    //Postcondition: length = 0; width = 0;

    rectangleType(double l, double w);
    //Constructor with parameters
    //Postcondition: length = l; width = w;

private:
    double length;
    double width;
};
```

图 11-2 显示了类 rectangleType 的 UML 类图。

![](img/aa84ba351d82a9d82a66bc1df372151c_793_0.png)

## 图 11-2 类 rectangleType 的 UML 类图

类 rectangleType 有 10 个成员。

假设类 rectangleType 的成员函数定义如下：

```cpp
void rectangleType::setDimension(double l, double w)
{
    if (l >= 0)
        length = l;
    else
        length = 0;

    if (w >= 0)
        width = w;
    else
        width = 0;
}
```

```cpp
double rectangleType::getLength() const
{
    return length;
}
```

```cpp
double rectangleType::getWidth() const
{
    return width;
}
```

```cpp
double rectangleType::area() const
{
    return length * width;
}
```

