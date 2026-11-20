

```
m_Contents = new char[length];
strcpy_s(m_Contents, length, initCB.m_Contents); // Copy string
}
```

使用 initCB 对象调用 CBox 拷贝构造函数。这会初始化正在创建的对象的基类部分，因此一切正常。如果你通过添加基类拷贝构造函数调用来修改示例，输出如下：

```
CBox constructor called
CCandyBox constructor called
CCandyBox copy constructor called
CCandyBox copy constructor called
Volume of chocoBox is 24
Volume of chocolateBox is 24
CCandyBox destructor called
CBox destructor called
CCandyBox destructor called
CBox destructor called
```

这表明所有构造函数和析构函数都按正确顺序被调用，并且 chocolateBox 对象中 CBox 部分的拷贝构造函数在 CCandyBox 拷贝构造函数之前被调用。chocolateBox 对象的体积现在与其初始化对象相同，这正是应有的结果。

因此，你还有另一条需要牢记的金科玉律。

> 如果你为派生类编写任何类型的构造函数，你就有责任初始化派生类对象的所有成员，包括所有继承的成员。

当然，如前一章所示，如果你想让在堆上分配内存的类尽可能高效，应该使用右值引用参数的版本重载拷贝构造函数。你可以将以下内容添加到 CCandyBox 类中来处理此问题：

```
// Move constructor
CCandyBox(CCandyBox&& initCB) : CBox (std::move(initCB))
{
std::cout << "CCandyBox move constructor called" << std::endl;
m_Contents = initCB.m_Contents;
initCB.m_Contents = 0;
}
```

你仍然需要调用基类移动构造函数来初始化基类成员。

## 阻止类派生

可能会出现这种情况：你希望确保你的类不能用作基类。

你可以通过将类指定为 final 来实现这一点。以下是如何阻止从 CBox 类派生：

```
class CBox final
{
// Class details as before...
};
```

类名后面的 `final` 修饰符告诉编译器不允许从 `CBox` 类派生。如果你以这种方式修改 Ex9_05 中的 `CBox` 类，代码将无法编译。

请注意，`final` 不是关键字；它只是在上下文中具有特殊含义。你不允许将关键字用作名称，而例如，你可以将 `final` 用作变量名。

## 类成员作为友元

在第 7 章中，你了解了如何将函数声明为类的友元。这使友元函数有权自由访问类的任何成员。当然，友元函数可以是另一个类的成员，这没有任何理由禁止。

假设你定义一个 `CBottle` 类来表示瓶子：

```
// Bottle.h
#pragma once

class CBottle
{
public:
    CBottle(double height, double diameter) :
        m_Height(height), m_Diameter(diameter) {}

private:
    double m_Height;        // Bottle height
    double m_Diameter;      // Bottle diameter
};
```

你现在需要一个类来表示一打瓶子的包装，该类会自动具有自定义尺寸以容纳特定类型的瓶子。你可以按如下方式定义它——尽管它目前无法编译：

```
// Carton.h
#pragma once
class CBottle;              // Forward declaration

class CCarton
{
public:
    CCarton(const CBottle& aBottle)
    {
        m_Height = aBottle.m_Height;        // Bottle height
        m_Length = 4.0*aBottle.m_Diameter;  // Four rows of ...
        m_Width = 3.0*aBottle.m_Diameter;   // ...three bottles
    }

private:
    double m_Length;        // Carton length
    double m_Width;         // Carton width
    double m_Height;        // Carton height
};
```

现在我们有两个类定义，它们相互引用对方的类类型。Carton.h 中 CBottle 类的前置声明至关重要；没有它，编译器将不知道 CBottle 指的是什么。前置声明始终需要用于解决两个或多个类之间的循环引用。CCarton 构造函数将高度设置为与其要容纳的瓶子相同，长度和宽度根据瓶子的直径设置，以便 12 个瓶子能放入盒子。如你现在所知，这行不通。CBottle 类的数据成员是私有的，因此 CCarton 构造函数无法访问它们。如你也知道，CBottle 类中的友元声明可以解决这个问题：

```
// Bottle.h
#pragma once
class CCarton;        // Forward declaration

class CBottle
{
public:
    CBottle(double height, double diameter) :
        m_Height {height}, m_Diameter {diameter} {}

private:
    double m_Height;        // Bottle height
    double m_Diameter;      // Bottle diameter
};

// Let the Carton constructor in
friend CCarton::CCarton(const CBottle& aBottle);
```

这里的友元声明与你在第 7 章中看到的唯一区别是，你必须将类名和作用域解析运算符与友元函数名一起放置以标识它。你必须为 CCarton 类有一个前置声明，因为友元函数引用了它。

你可能认为这样会正确编译，但存在一个问题。你在 CBottle 类和 CCarton 类中互相放置了前置声明以解决循环依赖，但这仍然无法让类编译。问题出在 CCarton 构造函数。它出现在 CCarton 类定义中，编译器在先编译 CBottle 类之前无法编译此函数。另一方面，它在先编译 CCarton 类之前无法编译 CBottle 类。解决此问题的唯一方法是将 CCarton 构造函数定义放在 .cpp 文件中，从而在编译 CCarton 类时无需编译它。保存 CCarton 类定义的头文件将是：

```
// Carton.h
#pragma once
class CBottle;        // Forward declaration

class CCarton
{
public:
    CCarton(const CBottle& aBottle);

private:
    double m_Length;        // Carton length
    double m_Width;
    double m_Height;
};
```

Carton.cpp 文件的内容将是：

```
// Carton.cpp
#include "Carton.H"
#include "Bottle.H"

CCarton::CCarton(const CBottle& aBottle)
{
    m_Height = aBottle.m_Height;    // Bottle height
    m_Length = 4.0*aBottle.m_Diameter;  // Four rows of ...
    m_Width  = 3.0*aBottle.m_Diameter;  // ...three bottles
}
```

现在，编译器可以编译两个类定义和 carton.cpp 文件。

## 友元类

你可以通过将一个类声明为 _友元类_，来允许一个类的所有成员函数访问另一个类的所有数据成员。你可以通过在 `CBottle` 类定义中添加 _友元_ 声明，将 `CCarton` 类定义为 `CBottle` 类的友元：

```
friend CCarton;
```

在 `CBottle` 类中有此声明后，`CCarton` 类的所有函数成员都可以自由访问 `CBottle` 类的所有数据成员。

## 类友元的限制

类友元不是互惠的。将 `CCarton` 类设为 `CBottle` 类的友元，并不意味着 `CBottle` 类是 `CCarton` 类的友元。如果你希望如此，必须在 `CCarton` 类中为 `CBottle` 类添加 _友元_ 声明。

类友元也不会被继承。如果你以 `CBottle` 为基类定义另一个类，`CCarton` 类的成员将无法访问其数据成员，甚至包括从 `CBottle` 继承的成员也不行。

## 虚函数

让我们更仔细地看看继承成员函数的行为及其与派生类成员函数的关系。你可以向 `CBox` 类添加一个函数来输出 `CBox` 对象的体积。简化后的类则变为：

```
// Box.h in Ex9_06
#pragma once
#include <iostream>

class CBox        // Base class
```

