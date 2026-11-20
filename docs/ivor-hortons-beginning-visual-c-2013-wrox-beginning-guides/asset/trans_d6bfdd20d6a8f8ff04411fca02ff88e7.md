

double m_Length;
double m_Width;
double m_Height;
});

CandyBox.h 头文件应包含：

```cpp
// CandyBox.h in Ex9_03
#pragma once
#include <cstring>      // For strlen() and strcpy()
#include <iostream>
#include "Box.h"

class CCandyBox : public CBox
{
public:
    char* m_Contents;

    // Constructor to set dimensions and contents
    // with explicit call of CBox constructor
    CCandyBox(double lv, double wv, double hv, const char* str = "Candy") : CBox(lv, wv, hv)
    {
        std::cout << "CCandyBox constructor2 called" << std::endl;
        size_t length = (strlen(str) + 1);
        m_Contents = new char[length];
        strcpy_s(m_Contents, length, str);
    }

    // Constructor to set contents
    // calls default CBox constructor automatically
    explicit CCandyBox(const char* str = "Candy")
    {
        std::cout << "CCandyBox constructor1 called" << std::endl;
        size_t length = (strlen(str) + 1);
        m_Contents = new char[length];
        strcpy_s(m_Contents, length, str);
    }

    CCandyBox(const CCandyBox& box) = delete;
    CCandyBox& operator=(const CCandyBox& box) = delete;    // Destructor
    ~CCandyBox()
    {
        delete[] m_Contents;
    }
};
```

在此处，iostream 头文件的 #include 预处理指令并非严格必需，因为 Box.h 中已包含相同代码，但加上它们也无妨。相反，将这些语句放在此处还意味着，即使你后来从 Box.h 中移除了这段代码（因为那里不再需要它），CandyBox.h 仍然可以编译。

Ex9_03.cpp 的内容如下：

```cpp
// Ex9_03.cpp
// Calling a base constructor from a derived class constructor
#include <iostream>   // For stream I/O
#include "CandyBox.h"           // For CBox and CCandyBox

int main()
{
   CBox myBox {4.0, 3.0, 2.0};
   CCandyBox myCandyBox;
   CCandyBox myMintBox {1.0, 2.0, 3.0, "Wafer Thin Mints"};
   std::cout << " myBox occupies " << sizeof myBox      // Show how much memory
             << " bytes" << std::endl                 // the objects require
             << " myCandyBox occupies " << sizeof myCandyBox
             << " bytes" << std::endl
             << " myMintBox occupies " << sizeof myMintBox
             << " bytes" << std::endl;

   std::cout << " myMintBox volume is "      // Get volume of a
             << myMintBox.volume() << std::endl;   // CCandyBox object

   return 0;
}
```

## 工作原理

除了在派生类中添加构造函数外，你还在每个构造函数中添加了一条输出语句，以便知道何时调用哪个构造函数。派生类构造函数函数头中，冒号后面出现了对 `CBox` 构造函数的显式调用。这种表示法与你在构造函数中用于初始化成员的表示法完全相同：

```cpp
// Calling the base class constructor
CCandyBox(double lv, double wv, double hv, const char* str = "Candy"):   CBox {lv, wv, hv}
{
   ...
}
```

调用基类构造函数的表示法与在初始化列表中初始化其他成员完全一致，因为你本质上是在初始化派生类对象的 `CBox` 子对象。此前，你在初始化列表中显式调用了 double 成员 `m_Length`、`m_Width` 和 `m_Height` 的默认构造函数。在这里，你调用的是 `CBox` 的构造函数。这会导致你选择的特定 `CBox` 构造函数在 `CCandyBox` 构造函数代码执行之前被调用。

如果构建并运行此示例，将产生以下输出：

```
CBox constructor called
CBox constructor called
CCandyBox constructor1 called
CBox constructor called
CCandyBox constructor2 called
myBox occupies 24 bytes
myCandyBox occupies 32 bytes
myMintBox occupies 32 bytes
myMintBox volume is 6
```

下表解释了构造函数调用：

| 输出 | 正在构造的对象 |
| :--- | :--- |
| CBox constructor called | myBox |
| CBox constructor called | myCandyBox |
| CCandyBox constructor1 called | myCandyBox |
| CBox constructor called | myMintBox |
| CCandyBox constructor2 called | myMintBox |

第一行是由于 CBox 对象 myBox 的定义中对 CBox 构造函数的调用引起的。第二行源于定义 CCandyBox 对象 myCandyBox 时自动调用基类构造函数。请注意，基类构造函数始终在派生类构造函数之前被调用。基类是派生类构建的基础，因此必须先创建基类。

下一行是由于为 myCandyBox 对象调用了你版本的默认派生类构造函数。之所以调用此构造函数，是因为该对象未进行初始化。第四行源于在我们为 CCandyBox 对象编写的新构造函数中显式调用 CBox 类构造函数。CCandyBox 对象的尺寸参数被传递给基类构造函数。接下来是来自新派生类构造函数本身的输出，因此构造函数再次被调用，先是基类，然后是派生类。

从你所看到的内容应该可以清楚，当派生类构造函数执行时，始终会调用基类构造函数来创建派生类对象的基础部分。如果你不指定基类构造函数，编译器会安排调用默认基类构造函数。表格中的最后一行显示，myMintBox 对象基础部分的初始化工作正常，私有成员由 CBox 构造函数初始化。

仅可由基类成员函数访问的基类私有成员并不总是方便。在许多情况下，你希望能够从派生类内部访问基类的私有成员。如你所料，C++ 提供了一种方法来实现这一点。

## 声明受保护的类成员

除了类成员的 public 和 private 访问说明符外，你还可以将成员声明为 protected。protected 关键字在类中具有与 private 关键字相同的效果：受保护的成员只能由该类的成员函数和该类的友元函数访问（也可由友元类的成员函数访问——你将在本章后面学习友元类）。受保护的基类成员可以从任何派生类函数访问。使用 protected 关键字，你可以重新定义 CBox 如下：

```cpp
// Box.h in Ex9_04
#pragma once
#include <iostream>

class CBox
{
public:
    // Base class constructor
    explicit CBox(double lv = 1.0, double wv = 1.0, double hv = 1.0):
        m_Length {lv}, m_Width {wv}, m_Height {hv}
    {
        std::cout << "CBox constructor called" << std::endl;
    }
    // CBox destructor - just to track calls
    ~CBox()
    {
        std::cout << "CBox destructor called" << std::endl;
    }
protected:
    double m_Length;
    double m_Width;
    double m_Height;
};
```

这些数据成员在实际中仍然是私有的，因为普通全局函数无法访问它们，但派生类的成员函数仍然可以访问它们。

## 试一试：使用受保护的成员

你可以使用这个版本的 CBox 派生一个新版本的 CCandyBox 类，通过其自身的成员函数 volume() 来访问基类成员，从而演示受保护数据成员的用法：

```cpp
// CandyBox.h in Ex9_04
#pragma once
#include "Box.h"
#include <cstring> // For strlen() and strcpy()
#include <iostream>
class CCandyBox : public CBox
{
public:
    char* m_Contents;
    // Derived class constructor to calculate volume
    double volume() const
    {
        return m_Length*m_Width*m_Height;
    }
    // Constructor to set dimensions & contents with explicit CBox constructor call
    CCandyBox(double lv, double wv, double hv,
        const char* str = "Candy") : CBox {lv, wv, hv}
    {
```

