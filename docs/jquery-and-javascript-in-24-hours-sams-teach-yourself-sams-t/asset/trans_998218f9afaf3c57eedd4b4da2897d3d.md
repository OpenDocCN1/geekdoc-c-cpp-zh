

```cpp
void Rectangle::setUpperLeft(Point location)
{
    upperLeft = location;
    upperRight.setY(location.getY());
    upperLeft.setX(location.getX());
    top = location.getY();
    left = location.getX();
}

void Rectangle::setLowerLeft(Point location)
{
    lowerLeft = location;
    lowerRight.setY(location.getY());
    upperLeft.setX(location.getX());
    bottom = location.getY();
    left = location.getX();
}

void Rectangle::setLowerRight(Point location)
{
    lowerRight = location;
    lowerRight.setY(location.getY());
    lowerRight.setX(location.getX());
    bottom = location.getY();
    right = location.getX();
}

void Rectangle::setUpperRight(Point location)
{
    upperRight = location;
    upperLeft.setY(location.getY());
    upperRight.setX(location.getX());
    top = location.getY();
    right = location.getX();
}

void Rectangle::setTop(int newTop)
{
    top = newTop;
    upperLeft.setY(top);
    upperRight.setY(top);
}

void Rectangle::setLeft(int newLeft)
{
    left = newLeft;
    upperLeft.setX(left);
    lowerLeft.setX(left);
}

void Rectangle::setBottom(int newBottom)
{
    bottom = newBottom;
    lowerLeft.setY(bottom);
    lowerRight.setY(bottom);
}

void Rectangle::setRight(int newRight)
{
    right = newRight;
    upperRight.setX(right);
    lowerRight.setX(right);
}

int Rectangle::getArea() const
{
    int width = right - left;
    int height = top - bottom;
    return (width * height);
}

// compute area of the rectangle by finding corners,
// establish width and height and then multiply
int main()
{
    // initialize a local Rectangle variable
    Rectangle myRectangle(100, 20, 50, 80);

    int area = myRectangle.getArea();

    std::cout << "Area: " << area << std::endl;
    std::cout << "Upper Left X Coordinate: ";
    std::cout << myRectangle.getUpperLeft().getX() << std::endl;
}
```

运行清单 9.4 中的 Rectangle 程序时，输出如下：

```
Area: 3000
Upper Left X Coordinate: 20
```

清单 9.3 中的第 3-14 行声明了 Point 类，用于存储图表上的特定 x, y 坐标。

成员变量 x 和 y 在第 12-13 行声明，用于保存坐标值。在该类使用的笛卡尔坐标系中，随着 x 坐标增加，点在图表上向右移动；随着 y 坐标增加，点向上移动。其他图表可能使用不同的坐标系统。

Point 类使用内联访问器来获取和设置在第 7–10 行声明的 x 和 y 坐标。由于 Point 类使用默认构造函数和析构函数，因此必须显式设置其坐标。

第 16 行开始声明 Rectangle 类。Rectangle 由表示矩形四个角的四个点组成。

Rectangle 的构造函数（第 19 行）接受四个整数，分别名为 newTop、newLeft、newBottom 和 newRight。构造函数的四个参数被复制到四个成员变量中，然后建立四个点。

除了访问器函数外，Rectangle 还在第 42 行声明了一个名为 getArea() 的函数。getArea() 函数不将面积存储为变量，而是在清单 9.4 的第 87–92 行计算面积。为此，它计算矩形的宽度和高度，然后将这两个值相乘。

获取矩形左上角的 x 坐标需要访问 upperLeft 点并询问该点的 x 值。由于 getUpperLeft() 是 Rectangle 的成员函数，它可以直接访问 Rectangle 的私有数据，包括 upperLeft 成员变量。由于 upperLeft 是一个 Point 对象，而点的 x 值是私有的，getUpperLeft() 无法直接访问此数据。相反，它必须使用公共访问器 getX() 来获取该值。

清单 9.4 的第 96 行是实际程序主体的开始。直到第 99 行，才没有分配内存，也没有执行任何内容。前面的行唯一完成的事情是告诉编译器如何创建 Point 和 Rectangle 对象，以防将来需要。

在第 99 行，通过传递 top、left、bottom 和 right 的值来定义一个 Rectangle 对象。

在第 101 行，声明了一个局部整数变量 area。该变量保存所创建 Rectangle 的面积，并用 Rectangle 的 getArea() 函数返回的值对其进行初始化。

Rectangle 的客户端可以创建一个 Rectangle 对象并获取其面积，而无需查看 getArea() 的实现。

通过查看清单 9.3 中的头文件（其中包含 Rectangle 类的声明），程序员知道 getArea() 返回一个 int。getArea() 如何实现这一点不是 Rectangle 类用户需要关心的。事实上，Rectangle 的作者可以更改该函数，而不会影响使用 Rectangle 类的程序。

## 摘要

C++ 程序员根本不必使用类或对象。程序可以简单地由变量和函数组成，从而无需掌握面向对象编程的复杂概念。

很少有程序员走这条路。为什么呢？因为如果将程序设计为一系列相互交互的类，你可以更加高效。

开发类可以使代码更具可重用性。如果一个程序中有用的对象在另一个程序中也有用，则可以重用该类。字处理器的 Spellchecker 类可以添加到 Web 浏览器或任何用户编写文本的其他工具中。拼写检查对象的功能在任何程序中都以相同的方式工作。

类还可以使代码更可靠。程序所需的任务与完成工作所需的数据一起打包。将程序视为一组对象，每个对象都有特定任务要执行，工作就会被分散和组织。当问题出现时，更容易确定错误发生的类。

## 问答

**问.** 如果使用 const 函数来更改类可能会导致编译器错误，为什么我不应该直接省略 const 关键字并确保避免错误呢？

**答.** 如果你的函数在逻辑上不应该更改类，使用 const 关键字是让编译器帮助你发现愚蠢错误的好方法。例如，考虑如果 getSpeed() 函数包含以下行会发生什么

```
if (speed == 100) std::cout << "Maximum speed reached\n";
```

如果 getSpeed() 函数被声明为 const，编译器会捕获此代码中的错误。该语句本应检查 speed 是否等于 100，但意外地将值 100 赋给了成员变量。（错误地使用了赋值运算符 =，而不是相等运算符 ==。）由于此赋值在常量函数中更改了类，编译器会发现该错误。仅通过扫描代码很难发现这种错误——眼睛通常只看到它期望看到的内容。更重要的是，程序可能看起来运行正常，但 speed 现在已被设置为一个虚假的数字。

问. 蝗草冰淇淋是如何得名的，考虑到昆虫作为甜点原料会令人反感？

答. 怪罪新奥尔良的一款饮料。

术语 grasshopper 已被用来描述几种不同的绿色食品和液体，包括甜点、派和鸡尾酒。如果你去酒吧点一杯 grasshopper，你会得到一款深绿色的饮料，由薄荷利口酒、巧克力利口酒和鲜奶油调制而成。

蝗草派由奥利奥饼干、融化的棉花糖、薄荷利口酒、巧克力利口酒和打发的奶油制成。

蝗草奶昔和冰淇淋由薄荷利口酒味的薄荷冰淇淋制成。

所有这些蝗草的起源是 Tujague’s，这是新奥尔良第二古老的餐厅，也是该鸡尾酒首次调制的地方。当 Philibert Guichet 在 1919 年发明这款饮料时，他选择这个名字是因为它的“蝗草绿”颜色。

## 工作坊

在这一小时里，你又了解了更多关于类的知识，是时候回答几个问题并做一些练习来巩固你的知识了。

## 测验

- 1. 以下哪项不是 C++ 头文件的常见文件扩展名？

- A. .hpp

- B. .cpp

- C. .h

- 2. 如果未定义 Point 类，Rectangle.cpp 和 Rectangle.hpp 中会发生什么？

- A. 会发生编译器错误。

- B. 程序运行不正确。

- C. 结果各不相同。

- 3. 在哪里可以将类函数设为内联？

- A. 在类声明中

- B. 在类实现中

- C. 两者皆可

