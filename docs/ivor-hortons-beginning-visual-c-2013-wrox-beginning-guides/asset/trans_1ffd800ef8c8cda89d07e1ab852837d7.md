

```
{
    public:
    // Function to show the volume of an object
    void showVolume() const
    {
        std::cout << "\nCBox usable volume is " << volume() << std::endl;
    }

    // Function to calculate the volume of a CBox object
    double volume() const
    { return m_Length*m_Width*m_Height; }

    // Constructor
    explicit CBox(double lv = 1.0, double wv = 1.0, double hv = 1.0)
    : m_Length {lv}, m_Width {wv}, m_Height {hv} {}

    protected:
    double m_Length;
    double m_Width;
    double m_Height;
};
```

现在，你只需为任何需要的对象调用 showVolume() 函数，即可输出 CBox 对象的可用体积。构造函数在初始化列表中设置数据成员值，因此其函数体中不需要任何语句。数据成员是 protected 的，因此可被任何派生类的成员函数访问。

假设你想为一种名为 CGlassBox 的不同种类的盒子派生一个类，用于存放玻璃器皿。内容物易碎，并且因为添加了包装材料来保护它们，所以盒子的容量小于基本 CBox 对象的容量。因此你需要一个不同的 volume() 函数来考虑这一点，于是将其添加到派生类中：

```
// GlassBox.h in Ex9_06
#pragma once
#include "Box.h"

class CGlassBox : public CBox        // Derived class
{
public:
    // Function to calculate volume of a CGlassBox
    // allowing 15% for packing
    double volume() const
    { return 0.85*m_Length*m_Width*m_Height; }

    // Constructor
    CGlassBox(double lv, double wv, double hv): CBox {lv, wv, hv} {}
};
```

派生类可能还有其他成员，但我们将保持简单，暂时专注于继承函数的工作方式。派生类的构造函数在其初始化列表中调用基类构造函数以设置数据成员值。其函数体中不需要任何语句。你有一个 volume() 函数的新版本来替换基类中的版本，其思想是当你为 CGlassBox 对象调用时，可以让继承的函数 showVolume() 调用成员函数 volume() 的派生类版本。

## 试试看：使用继承的函数

你可以通过创建具有相同尺寸的基类和派生类对象，然后验证是否计算了正确的体积，来非常简单地了解派生类在实践中的工作原理。实现此目的的 main() 函数如下：

```
// Ex9_06.cpp
// Behavior of inherited functions in a derived class
#include <iostream>
#include "GlassBox.h"     // For CBox and CGlassBox

int main()
{
   CBox myBox {2.0, 3.0, 4.0};          // Define a base box
   CGlassBox myGlassBox {2.0, 3.0, 4.0}; // Define derived box - same size

   myBox.showVolume();                  // Display volume of base box
   myGlassBox.showVolume();             // Display volume of derived box
   return 0;
}
```

### 工作原理

如果运行此示例，它将产生以下输出：

```
CBox usable volume is 24
CBox usable volume is 24
```

这不仅枯燥重复，而且灾难性。它根本没有按你想要的方式工作，唯一有趣的是为什么。显然，第二次调用是针对派生类 CGlassBox 对象这一事实没有被考虑到。你可以从输出中体积的错误结果中看出这一点。CGlassBox 对象的体积肯定应该小于具有相同尺寸的基本 CBox 对象。

错误输出的原因是，showVolume() 中的 volume() 函数调用被编译器一次性地设置为基类中定义的版本。showVolume() 是基类函数，在编译 CBox 时，对 volume() 的调用会在那时解析为基类的 volume() 函数；编译器不知道任何其他 volume() 函数。由于函数调用在程序执行前就被固定，这被称为函数调用的静态解析。这也称为早期绑定，因为所选的特定 volume() 函数是在程序编译期间而不是在执行时绑定到 showVolume() 调用的。

我们原本希望的是，在任何给定实例中使用哪个 volume() 函数调用的问题，能在程序执行时得到解决。这种操作被称为动态绑定，或晚期绑定。我们希望 showVolume() 调用的 volume() 版本由正在处理的对象类型决定，而不是由编译器在程序执行前任意固定。

毫无疑问，你不会对 C++ 确实提供了一种方法来做到这一点感到惊讶，否则整个讨论都将是徒劳的！你需要一种称为虚函数的东西。

## 什么是虚函数？

虚函数是基类中使用关键字 virtual 声明的函数。如果你将基类中的函数指定为 virtual，并且该函数在派生类中被重新定义，这会向编译器发出信号，表明你不希望对其进行早期绑定。你想要的是，程序中任何给定点调用的函数应根据其被调用的对象类型来选择。

## 试试看：修复 CGlassBox

为了使此示例按原本希望的方式工作，你只需在两个类中 volume() 函数的定义上添加 virtual 关键字即可。你可以在新项目 Ex9_07 中尝试此操作。CBox 的定义应该如下：

```
// Box.h in Ex9_07
#pragma once
#include <iostream>

class CBox
{ // Base class
public:
  // Function to show the volume of an object
  void showVolume() const
  {
    std::cout << "CBox usable volume is " << volume() << std::endl;
  }

  // Function to calculate the volume of a CBox object
  virtual double volume() const
  {
    return m_Length*m_Width*m_Height;
  }

  // Constructor
  explicit CBox(double lv = 1.0, double wv = 1.0, double hv = 1.0) :
    m_Length{ lv }, m_Width{ wv }, m_Height{ hv } {}

protected:
  double m_Length;
  double m_Width;
  double m_Height;
};
```

GlassBox.h 头文件的内容应该是：

```
// GlassBox.h in Ex9_07
#pragma once
#include "Box.h"

class CGlassBox : public CBox // Derived class
{
public:
  // Function to calculate volume of a CGlassBox allowing 15% for packing
  virtual double volume() const
  { return 0.85*m_Length*m_Width*m_Height; }

  // Constructor
  CGlassBox(double lv, double wv, double hv): CBox{lv, wv, hv} {}
};
```

Ex9_07.cpp 文件中 main() 的版本与前一个示例相同。

### 工作原理

仅在 volume() 的定义中添加了小小的 virtual 一词，这个版本的程序将产生以下输出：

```
CBox usable volume is 24
CBox usable volume is 20.4
```

这现在显然做到了你最初想要的事情。第一次使用 CBox 对象 myBox 调用 showVolume() 时，会调用 CBox 类的 volume() 版本。第二次使用 CGlassBox 对象 myGlassBox 调用时，会调用派生类中定义的版本。

请注意，尽管你在派生类中函数 volume() 的定义中加入了 virtual 关键字，但这样做并非必要。将基类版本的函数指定为 virtual 就足够了。不过，我建议你确实在派生类的虚函数中指定该关键字，因为这可以让任何阅读类定义的人清楚地知道它们是虚函数，并且是动态选择的。

要使函数表现为虚函数，它在任何派生类中都必须与基类中的函数具有相同的名称、参数列表和返回类型，并且如果基类函数是 const，派生类函数也必须是 const。如果你尝试使用不同的参数或返回类型，或者将一个声明为 const 而另一个不声明，虚函数机制将无法工作。

虚函数的操作是一种异常强大的机制。你可能听说过与面向对象编程相关的术语多态性，这指的是虚函数功能。具有多态性的事物可以以不同的面目出现，比如杰基尔博士，或者像选举前后的政客。调用虚函数会根据其被调用的对象类型产生不同的效果。

请注意，派生类 CGlassBox 中的 volume() 会从派生类函数的视图中隐藏基类版本。如果你想从派生类函数中调用 volume() 的基类版本，你需要使用作用域解析运算符，并将函数称为 CBox::volume()。

## 确保虚函数正确操作

正如我在上一节中所说，要使函数表现为虚函数，它在任何派生类中都必须与基类中的函数具有相同的名称、参数列表和返回类型。不过，犯错并不困难。如果你忘记在 Ex9_07 的 CGlassBox 中将 volume() 指定为 const，程序仍然会编译——只是无法正确工作。当派生类中的函数与其本应重写的基类函数具有不同的签名时，你根本没有重写基类函数。你可以告诉编译器，派生类中的虚函数

