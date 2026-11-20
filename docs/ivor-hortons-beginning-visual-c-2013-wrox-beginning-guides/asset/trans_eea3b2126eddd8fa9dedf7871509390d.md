
你无疑会希望不时创建固定的类对象，就像你可能定义为 const 的 pi 或 inchesPerFoot 等值一样。假设你想将 CBox 对象定义为 const——例如，因为它是一个非常重要的标准尺寸盒子。你可以使用以下语句定义它：

```
const CBox standard {3.0, 5.0, 8.0};
```

既然你已经定义了尺寸为 3 x 5 x 8 的标准盒子，你就不希望它被更改。特别是，你不希望允许更改其数据成员的值。你如何确定它们不会被更改呢？

好吧，你已经做到了。如果你将对象定义为 const，编译器将不允许为其调用可能更改它的成员函数。你可以通过将前面示例中对象 cigar 的定义修改为以下内容，轻松地证明这一点：

```
const CBox cigar {8.0, 5.0, 1.0}; // Declare cigar box
```

如果尝试带着此更改编译程序，你将看到错误消息：

```
error C2662: 'CBox::compare' : cannot convert 'this' pointer
from 'const CBox' to 'CBox &' Conversion loses qualifiers
```

这是由调用 cigar 的 compare() 成员的 if 语句引起的。你定义为 const 的对象将始终具有 const this 指针，因此编译器不允许调用任何不假设 this 指针为 const 的成员函数。你需要找出如何在成员函数中使 this 指针为 const。

## 类的 const 成员函数

要使成员函数中的 this 为 const，你必须在类定义中将函数定义为 const。以下是使用 CBox 的 compare() 和 volume() 成员的方法：

```
class CBox
{
public:
    // Constructor definition
    explicit CBox(double lv = 1.0, double wv = 1.0, double hv = 1.0) :
        m_Length {lv}, m_Width {wv}, m_Height {hv}
    {
        cout << "Constructor called." << endl;
    }

    // Function to calculate the volume of a box
    double volume() const
    {
        return m_Length*m_Width*m_Height;
    }

    // Function to compare two boxes which returns true (1)
    // if the first is greater than the second, and false (0) otherwise
    bool compare(const CBox& xBox) const
    {
        return this->volume() > xBox.volume();
    }
}
private:
    double m_Length;    // Length of a box in inches
    double m_Width;     // Width of a box in inches
    double m_Height;    // Height of a box in inches
};
```

你可以在下载中找到此代码，文件名为 Ex7_10A.cpp。要指定成员函数为 const，请将 const 关键字附加到函数头部。请注意，这只能用于类成员函数。它不适用于普通全局函数。将函数声明为 const 仅对类成员函数有意义。其效果是使函数中的 this 指针为 const。这意味着在函数定义中，数据成员不能出现在赋值语句的左侧；编译器会将其标记为错误。const 成员函数不能调用同类的非 const 成员函数，因为这可能会修改对象。这意味着，由于 compare() 调用 volume()，volume() 成员也必须定义为 const。当 volume() 函数定义为 const 时，你可以将 compare() 函数的参数设为 const。当 volume() 是类的非 const 成员时，将 compare() 函数参数设为 const 会导致编译器报出 C2662 错误消息。当你将对象定义为 const 时，为其调用的成员函数必须定义为 const；否则，程序将无法编译。compare() 函数现在可与 const 和非 const 对象一起使用。

## 类外的成员函数定义

当 const 成员函数的定义出现在类外部时，定义的头部必须添加 const 关键字，就像类内部的定义一样。你应始终将不修改其被调用的类对象的成员函数定义为 const。考虑到这一点，CBox 类可以定义为：

```
class CBox
{
public:
    // Constructor
    explicit CBox(double lv = 1.0, double wv = 1.0, double hv = 1.0);
    double volume() const;     // Calculate the volume of a box
    bool compare(const CBox& xBox) const; // Compare two boxes
private:
    double m_Length;    // Length of a box in inches
    double m_Width;     // Width of a box in inches
    double m_Height;    // Height of a box in inches
};
```

这假设所有函数成员（包括构造函数）都在类外部定义。volume() 和 compare() 成员均已定义为 const。volume() 函数现在定义为：

```
double CBox::volume() const
{
    return m_Length*m_Width*m_Height;
}
```

compare() 函数的定义是：

```
bool CBox::compare(const CBox& xBox) const
{
   return this->volume() > xBox.volume();
}
```

如你所见，const 修饰符出现在两个定义中。如果省略它，代码将无法编译。带有 const 修饰符的函数与不带 const 修饰符的函数是不同的函数，即使名称和参数完全相同。确实，你可以在类中同时拥有函数的 const 和非 const 版本，有时这非常有用。

按所示定义类后，构造函数也需要单独定义，如下所示：

```
CBox::CBox(double lv, double wv, double hv) :
   m_Length {lv}, m_Width {wv}, m_Height {hv}
{
   cout << "Constructor called." << endl;
}
```

## 对象数组

创建对象数组的方式与创建基本类型元素数组的方式完全相同。你不初始化的对象数组中的每个元素都会导致调用默认构造函数。

## 试一试：类对象数组

本示例中 CBox 的定义包含一个特定的默认构造函数：

```
// Ex_11.cpp
// Using an array of class objects
#include <iostream>
using std::cout;
using std::endl;

class CBox                                         // Class definition at global scope
{
public:
   // Constructor definition
   // explicit CBox(double lv = 1.0, double hv = 1.0) :
   //    m_Length {lv }, m_Width {wv }, m_Height { hv }
   //{
   //   cout << "Constructor called." << endl;
   //}

   CBox()                                          // Default constructor
   {
      cout << "Default constructor called." << endl;
      m_Length = m_Width = m_Height = 1.0;
   }

   // Function to calculate the volume of a box
   double volume() const
   {
       return m_Length*m_Width*m_Height;
   }

private:
    double m_Length;    // Length of a box in inches
    double m_Width;     // Width of a box in inches
    double m_Height;    // Height of a box in inches
};

int main()
{
    CBox boxes[5];        // Array of CBox objects defined
    CBox cigar(8.0, 5.0, 1.0);    // Define cigar box
    cout << "Volume of boxes[3] = " << boxes[3].volume() << endl
         << "Volume of cigar = " << cigar.volume() << endl;

    return 0;
}
```

程序生成以下输出：

```
Default constructor called.
Default constructor called.
Default constructor called.
Default constructor called.
Default constructor called.
Constructor called.
Constructor called.
Volume of boxes[3] = 1
Volume of cigar = 40
```

### 工作原理

你修改了接受参数的构造函数，使其只提供两个默认值，并添加了一个默认构造函数，该构造函数在显示调用消息后将数据成员初始化为 1。现在你可以看到 *哪个* 构造函数在 *何时* 被调用。构造函数现在具有非常不同的参数列表，因此编译器不可能混淆它们。

从输出可以看出，默认构造函数被调用了五次，每次对应 boxes 数组的一个元素。另一个构造函数被调用以创建 cigar 对象。从输出可以清楚地看出，默认构造函数初始化工作正常，因为数组元素 boxes[3] 的体积为 1。

当然，你可以在定义对象数组时对其进行初始化。例如：

CBox boxes[5] {CBox (1,2,3),CBox (1,2,3)};

初始值在初始化列表中定义。前两个元素将通过调用带有三个参数的构造函数来初始化。其余三个元素将使用默认构造函数。

## 类的静态成员

类的数据成员和函数成员都可以定义为 static。由于上下文是类，因此比类外部 static 关键字的效果要多一些内容。我们将首先查看静态数据成员。
