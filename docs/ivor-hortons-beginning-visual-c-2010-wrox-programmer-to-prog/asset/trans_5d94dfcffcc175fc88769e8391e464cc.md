

位于输出函数原型之前的 CBox 类。对 CBox 类提供不完整定义的语句很简单：

```
class CBox;
```

该语句仅标识名称 CBox 指向一个在此点尚未定义的类，但这足以让编译器知道 CBox 是一个类的名称，从而允许它处理函数 Output() 的原型。如果没有表明 CBox 是一个类的指示，原型将导致生成错误消息。

## 纯虚函数

你可能希望在基类中包含一个虚函数，以便在派生类中重新定义它以适应该类的对象，但在基类中无法为该函数提供有意义的定义。

例如，你可以设想有一个 CContainer 类，它可用作定义 CBox 类、CBottle 类或 CTeapot 类的基类。CContainer 类不会有数据成员，但你可能希望提供一个虚成员函数 Volume()，以便对任何派生类进行多态调用。由于 CContainer 类没有数据成员，因此也没有尺寸，你无法为 Volume() 函数编写合理的定义。不过，你仍然可以定义该类，包括成员函数 Volume()，如下所示：

```
// Container.h for Ex9_10
#pragma once
#include <iostream>
#include <iomanip>
using std::endl;

class CContainer // Generic base class for specific containers
{
public:
   // Function for calculating a volume - no content
   // This is defined as a 'pure' virtual function, signified by '= 0'
   virtual double Volume() const = 0;

   // Function to display a volume
   virtual void ShowVolume() const
   {
      cout << endl
           << "Volume is " << Volume();
   }
};
```

虚函数 Volume() 的语句通过在函数头中放置等号和零来定义它没有内容。这称为纯虚函数。从该类派生的任何类必须要么定义 Volume() 函数，要么将其重新定义为纯虚函数。由于你已将 Volume() 声明为 const，因此它在任何派生类中的实现也必须是 const。请记住，同名且参数列表相同的 const 和非 const 版本的函数是不同的函数。换句话说，函数的 `const` 版本是非 `const` 版本的重载。

该类还包含函数 `ShowVolume()`，用于显示派生类对象的体积。由于它被声明为 `virtual`，可以在派生类中替换，但如果没有替换，则会调用此处所示的基类版本。

## 抽象类

包含纯虚函数的类称为抽象类。之所以称为抽象类，是因为你无法定义包含纯虚函数的类的对象。它仅存在于定义从中派生的类的目的。如果从抽象类派生的类仍将基类的纯虚函数定义为纯虚函数，那么它也是抽象类。

你不应从前面的 `CContainer` 类示例得出结论，认为抽象类不能有数据成员。抽象类可以同时拥有数据成员和函数成员。纯虚函数的存在是判定给定类是否为抽象类的唯一条件。同样，抽象类可以有多个纯虚函数。在这种情况下，派生类必须为其基类中的每个纯虚函数提供定义；否则，它也将是抽象类。如果你忘记将派生类版本的 `Volume()` 函数设为 `const`，那么派生类仍然是抽象类，因为它包含 `const` 的纯虚 `Volume()` 成员函数，以及你定义的非 `const` `Volume()` 函数。

## 试一试：抽象类

你可以实现一个 `CCan` 类（可能表示啤酒或可乐罐），连同原始的 `CBox` 类，并将两者都从前一节中定义的 `CContainer` 类派生。`CBox` 类作为 `CContainer` 的子类的定义如下：

```
// Box.h for Ex9_10
#pragma once
#include "Container.h"    // For CContainer definition
#include <iostream>
using std::cout;
using std::endl;

class CBox: public CContainer    // Derived class
{
   public:
   // Function to show the volume of an object
   virtual void showVolume() const
   {
      cout << endl
           << "CBox usable volume is " << Volume();
   }

   // Function to calculate the volume of a CBox object
   virtual double Volume() const
   { return m_Length*m_Width*m_Height; }

// Constructor
CBox(double lv = 1.0, double wv = 1.0, double hv = 1.0)
  :m_Length(lv), m_Width(wv), m_Height(hv) {}

protected:
  double m_Length;
  double m_Width;
  double m_Height;
};
```

未着色的行与 CBox 类的先前版本相同。CBox 类基本上与前一个示例中的相同，只不过这次你指定它是从 CContainer 类派生的。Volume() 函数在此类中完全定义（如果要使用此类来定义对象，则必须如此）。唯一的其他选择是将其指定为纯虚函数，因为它在基类中是纯的，但那样我们就无法创建 CBox 对象了。

你可以在 Can.h 头文件中像这样定义 CCan 类：

```
// Can.h for Ex9_10
#pragma once
#include "Container.h"        // For CContainer definition
extern const double PI;        // PI is defined elsewhere

class CCan: public CContainer
{
  public:
    // Function to calculate the volume of a can
    virtual double Volume() const
    { return 0.25*PI*m_Diameter*m_Diameter*m_Height; }

    // Constructor
    CCan(double hv = 4.0, double dv = 2.0): m_Height(hv), m_Diameter(dv) {}

  protected:
    double m_Height;
    double m_Diameter;
};
```

CCan 类还基于公式 πr²h 定义了一个 Volume() 函数，其中 h 是罐子的高度，r 是罐子横截面的半径。体积计算为高度乘以底面积。函数定义中的表达式假设已定义全局常量 PI，因此我们有 extern 语句，指示 PI 是在其他地方定义的类型为 const double 的全局变量——在此程序中，它在 Ex9_10.cpp 文件中定义。还要注意，我们在 CBox 类中重新定义了 ShowVolume() 函数，但在 CCan 类中没有。当我们获得一些程序输出时，你可以看到这会产生什么效果。

你可以使用包含 main() 函数的以下源文件来测试这些类：

```
// Ex9_10.cpp
// Using an abstract class
#include "Box.h"              // For CBox and CContainer
#include "Can.h"              // For CCan (and CContainer)
#include <iostream>
       // For stream I/O
using std::cout;
using std::endl;

const double PI = 3.14159265;   // Global definition for PI

int main(void)
{
   // Pointer to abstract base class
   // initialized with address of CBox object
   CContainer* pC1 = new CBox(2.0, 3.0, 4.0);

   // Pointer to abstract base class
   // initialized with address of CCan object
   CContainer* pC2 = new CCan(6.5, 3.0);

   pC1->ShowVolume();            // Output the volumes of the two
   pC2->ShowVolume();            // objects pointed to
   cout << endl;

   delete pC1;                   // Now clean up the free store
   delete pC2;                   // ...

   return 0;
}
```

代码片段 Ex9_10.cpp

## 工作原理

在此程序中，你声明了两个指向基类 CContainer 的指针。虽然你无法定义 CContainer 对象（因为 CContainer 是抽象类），但你仍然可以定义指向 CContainer 的指针，然后用它来存储派生类对象的地址；事实上，你可以用它来存储任何类型为 CContainer 直接或间接子类的对象的地址。指针 pC1 被赋予由运算符 new 在自由存储区中创建的 CBox 对象的地址。第二个指针以类似方式被赋予 CCan 对象的地址。

当然，由于派生类对象是动态创建的，当你使用完它们后，必须使用 delete 运算符来清理自由存储区。你在第 4 章中学习过 delete 运算符。

此示例生成的输出如下：

```
CBox usable volume is 24
Volume is 45.9458
```

由于你在 CBox 类中定义了 ShowVolume()，因此会为 CBox 对象调用该函数的派生类版本。你没有在 CCan 类中定义此函数，因此会为 CCan 对象调用 CCan 类继承的基类版本。由于 Volume() 是在两个派生类中实现的虚函数（必然如此，因为它在基类中是纯虚函数），因此对它的调用在程序执行时通过选择所指向对象所属类的版本来解析。因此，对于指针 pC1，会调用类 CBox 中的版本，而对于指针 pC2，会调用类 CCan 中的版本。因此，在每种情况下，你都会得到正确的结果。

