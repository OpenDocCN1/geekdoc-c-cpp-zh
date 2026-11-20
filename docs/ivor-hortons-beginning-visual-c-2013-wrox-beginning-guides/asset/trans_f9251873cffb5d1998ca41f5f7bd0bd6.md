

```cpp
std::cout << "CCandyBox constructor2 called" << std::endl;
size_t length{ strlen(str) + 1 };
m_Contents = new char[length];
strcpy_s(m_Contents, length, str);
}

// Constructor to set contents - calls default CBox constructor automatically
explicit CCandyBox(const char* str = "Candy*")
{
    std::cout << "CCandyBox constructor1 called" << std::endl;
    size_t length{ strlen(str) + 1 };
    m_Contents = new char[length];
    strcpy_s(m_Contents, length, str);
}

CCandyBox(const CCandyBox& box) = delete;
CCandyBox& operator=(const CCandyBox& box) = delete;

~CCandyBox()                                  // Destructor
{
    std::cout << "CCandyBox destructor called" << std::endl;
    delete[] m_Contents;
}
};
```

Ex9_04.cpp 中 main() 的代码如下：

```cpp
// Ex9_04.cpp
// Using the protected access specifier
#include <iostream>                               // For stream I/O
#include "CandyBox.h"                             // For CBox and CCandyBox

int main()
{
    CCandyBox myCandyBox;
    CCandyBox myToffeeBox{ 2, 3, 4, "Stickjaw Toffee" };
    std::cout << "myCandyBox volume is " << myCandyBox.volume() << std::endl
              << "myToffeeBox volume is " << myToffeeBox.volume() << std::endl;

    // std::cout << myToffeeBox.m_Length;   // Uncomment this for an error

    return 0;
}
```

## 工作原理

在本示例中，您通过调用派生类成员函数 volume() 来计算两个 CCandyBox 对象的体积。该函数访问继承的成员 m_Length、m_Width 和 m_Height 以生成结果。这些成员在基类中声明为 protected，在派生类中保持 protected。程序输出如下：

- CBox 构造函数已调用
- CCandyBox 构造函数1已调用
- CBox 构造函数已调用
- CCandyBox 构造函数2已调用
- myCandyBox 的体积为 1
- myToffeeBox 的体积为 24
- CCandyBox 析构函数已调用
- CBox 析构函数已调用
- CCandyBox 析构函数已调用
- CBox 析构函数已调用

输出表明两个 CCandyBox 对象的体积均计算正确。第一个对象具有通过调用默认 CBox 构造函数生成的默认尺寸，因此体积为 1；第二个对象具有在其定义中指定的初始尺寸。

输出还显示了构造函数和析构函数的调用顺序，您可以看到每个派生类对象是如何分两步销毁的。派生类对象的析构函数调用顺序与该对象的构造函数调用顺序相反。这是一条始终适用的一般规则。构造函数的调用从基类构造函数开始，然后是派生类构造函数；而当对象被销毁时，先调用派生类的析构函数，随后调用基类析构函数。

您可以通过取消 main() 中 return 语句前一行的注释，来证明基类的 protected 成员在派生类中仍保持 protected。如果这样做，您将得到以下错误消息：

```
error C2248: 'CBox::m_Length': cannot access protected member declared in class 'CBox'
```

这清楚地表明 m_Length 是不可访问的。

## 继承类成员的访问级别

如果在派生类定义中未为基类指定访问说明符，则默认说明符为 private。这会导致基类的继承 public 和 protected 成员在派生类中变为 private。基类的 private 成员仍保持对基类私有，因此在派生类中不可访问。事实上，无论在派生类定义中如何指定基类，它们都始终保持对基类私有。

将基类指定为 public 会使基类成员在派生类中保持与在基类中相同的访问级别，因此 public 成员保持 public，protected 成员保持 protected。

最后一种可能是将基类声明为 protected。这会使基类的继承 public 成员在派生类中变为 protected。基类的 protected 和 private 成员在派生类中保留其原始访问级别。图 9-3 对此进行了总结，该图显示了从 CBox 派生的类 CBox、CCandyBox 和 CCBox。

这可能看起来有点复杂，但您可以将其归纳为派生类继承成员的以下三条规则：

- > 基类的 private 成员在派生类中永远不可访问。
- > 将基类定义为 public 不会更改其成员在派生类中的访问级别。
- > 将基类定义为 protected 会将其 public 成员更改为派生类中的 protected。

![](img/a15a882028969bf2beb78a417e3d0eec_486_0.png)

图 9-3

能够更改派生类中继承成员的访问级别为您提供了一定的灵活性，但请不要忘记，您不能放宽基类中指定的级别；只能使访问级别更加严格。这表明，如果您希望能够在派生类中更改访问级别，基类需要具有 public 成员。这似乎与将数据封装在类中以防止未经授权访问的理念相悖，但，正如您将看到的，通常情况下，您定义的基类仅作为其他类的基础，而不打算用于自行实例化对象。

## 派生类中的拷贝构造函数

请记住，当您用同一类的对象初始化对象时，会自动调用拷贝构造函数。请看以下语句：

```cpp
CBox myBox {2.0, 3.0, 4.0};    // Calls constructor
CBox copyBox {myBox};          // Calls copy constructor
```

第一条语句调用接受三个 double 类型参数的构造函数，第二条语句调用拷贝构造函数。如果您不定义拷贝构造函数，编译器会提供一个默认版本，它将初始化对象的成员逐个复制到新对象的对应成员中。为了让您在执行过程中看到发生了什么，您可以向 CBox 类添加自己的拷贝构造函数版本。然后，您可以使用此类作为基类来定义 CCandyBox 类：

```cpp
// Box.h in Ex9_05
#pragma once
#include <iostream>

class CBox   // Base class definition
{
public:
  // Base class constructor
  explicit CBox(double lv = 1.0, double wv = 1.0, double hv = 1.0):
    m_Length {lv}, m_Width {wv}, m_Height {hv}
  {
    std::cout << "CBox constructor called" << std::endl;
  }

  // Copy constructor
  CBox(const CBox& initB)
  {
    std::cout << "CBox copy constructor called" << std::endl;
    m_Length = initB.m_Length;
    m_Width = initB.m_Width;
    m_Height = initB.m_Height;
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

请不要忘记，拷贝构造函数的参数必须指定为引用，否则按值复制参数会导致无限次递归调用自身。当示例中的拷贝构造函数被调用时，它会输出一条消息，因此您可以从输出中看到这种情况何时发生。您需要向 CCandyBox 类添加类似的拷贝构造函数。

### 尝试一下：派生类中的拷贝构造函数

将以下拷贝构造函数代码添加到 Ex9_04 中派生类 CCandyBox 的 public 部分，以替换已删除的拷贝构造函数：

```cpp
// Derived class copy constructor
CCandyBox(const CCandyBox& initCB)
{
    std::cout << "CCandyBox copy constructor called" << std::endl;
    size_t length{ strlen(initCB.m_Contents) + 1 };
    m_Contents = new char[length]; // Get new memory
    strcpy_s(m_Contents, length, initCB.m_Contents); // Copy string
}
```

现在，您可以使用以下 main() 函数运行上一示例的新版本（Ex9_05），以查看新拷贝构造函数的工作原理：

```cpp
// Ex9_05
// Using the copy constructor in a derived class
#include <iostream> // For stream I/O
#include "CandyBox.h" // For CBox and CCandyBox

int main()
{
CCandyBox chocBox (2.0, 3.0, 4.0, "Chockies"); // Declare and initialize
CCandyBox chocolateBox (chocBox); // Use copy constructor

std::cout << "Volume of chocBox is " << chocBox.volume() << std::endl
<< "Volume of chocolateBox is " << chocolateBox.volume() << std::endl;

return 0;
}
```

## 工作原理

本示例生成以下输出：

CBox 构造函数已调用
CCandyBox 构造函数2已调用
CBox 构造函数已调用
CCandyBox 拷贝构造函数已调用
chocBox 的体积为 24
chocolateBox 的体积为 1
CCandyBox 析构函数已调用
CBox 析构函数已调用
CCandyBox 析构函数已调用
CBox 析构函数已调用

乍看之下这似乎没问题，但实际上有问题。输出的第三行显示，对于 chocolateBox 对象的 CBox 部分调用的是默认构造函数，而不是拷贝构造函数。因此，该对象具有默认尺寸，而非初始化对象的尺寸，导致体积不正确。原因在于，当您为派生类对象编写构造函数时，您有责任确保派生类对象的成员（包括继承的成员）得到正确初始化。

解决此问题的方法是在 CCandyBox 类拷贝构造函数的初始化列表中调用基类部分的拷贝构造函数。拷贝构造函数随后变为：

```cpp
// Derived class copy constructor
CCandyBox(const CCandyBox& initCB) : CBox {initCB}
{
    std::cout << "CCandyBox copy constructor called" << std::endl;
    size_t length{ strlen(initCB.m_Contents) + 1 };
```

