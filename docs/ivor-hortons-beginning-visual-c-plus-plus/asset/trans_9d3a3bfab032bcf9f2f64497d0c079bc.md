

应用程序，这可能会引起很多问题，对象的碎片散落在堆内存中，并且可能会出现更严重的问题，具体取决于涉及的对象的性质。

解决方案很简单。你需要调用能够动态解析——即在程序执行时解析。你可以通过在类中使用虚析构函数来组织这一点。正如我第一次讨论虚函数时所说，将基类函数声明为虚函数就足以确保任何派生类中具有相同名称、参数列表和返回类型的所有函数也都是虚函数。这同样适用于析构函数，如同普通成员函数一样。你需要在 Container.h 中的类 CContainer 的析构函数定义上添加关键字 virtual，使得类定义如下：

```
class CContainer // Generic base class for containers
{
public:
  // Destructor
  virtual ~CContainer()
  {
    cout << "CContainer destructor called" << endl;
  } // Rest of the class as before
};
```

现在，所有派生类中的析构函数都自动成为虚函数，即使你没有显式地将它们指定为虚函数。当然，如果你希望代码绝对清晰，你可以自由地将它们指定为虚函数。

如果使用此修改重新运行示例，它将产生以下输出：

```
CBox usable volume is 24
Delete CBox
CBox destructor called
CContainer destructor called

CBox usable volume is 102
Delete CGlassBox
CGlassBox destructor called
CBox destructor called
CContainer destructor called

Volume is 45.9458
CBox usable volume is 20.4
CGlassBox destructor called
CBox destructor called
CContainer destructor called
CCan destructor called
CContainer destructor called
```

如你所见，现在所有对象都按照正确的析构函数调用顺序被销毁。销毁动态对象产生的析构函数调用序列与程序中相同类型的自动对象相同。

此时你可能会心中产生疑问：构造函数可以声明为虚函数吗？答案是否定的——只有析构函数和其他成员函数可以。

> 注意 当使用继承时，将基类析构函数始终声明为虚函数是个好主意，理应如此。类析构函数的执行有一点小开销，但在大多数情况下你不会注意到。使用虚析构函数可确保你的对象被正确销毁，并避免可能出现的程序崩溃。

## 类类型之间的强制类型转换

你已经看到，如何将派生类对象的地址存储在指向基类类型的变量中，例如，类型为 CContainer* 的变量可以存储 CBox 对象的地址。那么，如果你有一个存储在类型为 CContainer* 的指针中的地址，你可以将其强制转换为类型 CBox* 吗？确实可以，dynamic_cast 运算符专门用于此类操作。其工作原理如下：

```
CContainer* pContainer = new CGlassBox(2.0, 3.0, 4.0);
CBox* pBox = dynamic_cast<CBox*>(pContainer);
CGlassBox* pGlassBox = dynamic_cast<CGlassBox*>(pContainer);
```

第一条语句将在堆上创建的 CGlassBox 对象的地址存储在类型为 CContainer* 的基类指针中。第二条语句将 pContainer 沿类层次结构向上转换为类型 CBox*。第三条语句将 pContainer 中的地址转换为其实际类型 CGlassBox*。

你可以将 dynamic_cast 运算符应用于引用和指针。dynamic_cast 与 static_cast 的区别在于，dynamic_cast 运算符在运行时检查强制转换的有效性，而 static_cast 运算符不检查。如果 dynamic_cast 操作无效，结果为 null。编译器依赖程序员来保证 static_cast 操作的有效性，因此你在对类层次结构进行向上和向下转换时应始终使用 dynamic_cast，并检查是否为 null 结果，以避免因使用空指针而导致程序突然终止。

## 嵌套类

你可以将一个类的定义放在另一个类的定义内部，在这种情况下，你就定义了一个嵌套类。嵌套类看起来像是封闭它的类的静态成员，并受成员访问说明符的约束，就像类的任何其他成员一样。如果你将嵌套类的定义放在类的 private 部分中，则该类只能从封闭类的作用域内引用。如果你将嵌套类指定为 public，则该类可以从封闭类外部访问，但在这种情况下，嵌套类名称必须由外部类名称限定。

嵌套类可以自由访问封闭类的所有静态成员。所有实例成员都可以通过封闭类类型的对象，或指向对象的指针或引用来访问。封闭类只能访问嵌套类的 public 成员，但在封闭类中为 private 的嵌套类中，成员通常被声明为 public，以便从封闭类的函数中对整个嵌套类进行自由访问。

当你想要定义一种仅在另一种类型内部使用的类型时，嵌套类特别有用，在这种情况下，嵌套类可以声明为 private。下面是一个示例：

```
// A push-down stack to store Box objects
class CStack
{
private:
    // Defines items to store in the stack
    struct CItem
    {
        CBox* pBox;        // Pointer to the object in this node
        CItem* pNext;      // Pointer to next item in the stack or null

        // Constructor
        CItem(CBox* pB, CItem* pN) : pBox(pB), pNext(pN) {}
    };

    CItem* pTop;           // Pointer to item that is at the top

public:
    // Constructor
    CStack() : pTop(nullptr) {}

    // Push a Box object onto the stack
    void Push(CBox* pBox)
    {
        pTop = new CItem(pBox, pTop);  // Create new item and make it the top
    }

    // Pop an object off the stack
    CBox* Pop()
    {
        if(!pTop)            // If the stack is empty
            return nullptr;  // return null

        CBox* pBox = pTop->pBox;   // Get box from item
        CItem* pTemp = pTop;       // Save address of the top item
        pTop = pTop->pNext;        // Make next item the top
        delete pTemp;              // Delete old top item from the heap
        return pBox;
    }

    // Destructor
    ~CStack()
    {
        CItem* pTemp(nullptr);
        while(pTop)            // While pTop not null
        {
            pTemp = pTop;
            pTop = pTop->pNext;
            delete pTemp;
        }
    }
};
```

CStack 类定义了一个用于存储 CBox 对象的 push-down 栈。准确地说，它存储的是指向 CBox 对象的指针，因此被指向的对象仍然是使用栈的代码的责任。嵌套结构 CItem 定义了存储在栈中的项目。我选择将 CItem 定义为嵌套结构而不是嵌套类，因为结构的成员默认为 public。你可以将 CItem 定义为类，然后将成员指定为 public，以便它们可以从 CStack 类的函数中访问。栈是作为一组 CItem 对象实现的，每个 CItem 对象存储一个指向 CBox 对象的指针，加上栈中下一个 CItem 对象的地址。CStack 类中的 push() 函数将 CBox 对象压入栈顶，pop() 函数将对象从栈顶弹出。

将对象压入栈涉及创建一个新的 CItem 对象，该对象存储要存储的对象的地址加上之前位于栈顶的项目的地址——第一次将对象压入栈时，这为 null。将对象从栈中弹出返回 pTop 中的项目地址。顶部项目被删除，下一个项目成为栈顶的项目。

因为 CStack 对象在堆上创建 CItem 对象，我们需要一个析构函数，以确保在销毁 CStack 对象时删除任何剩余的 CItem 对象。该过程是沿栈向下进行，在将下一个项目的地址保存在 pTop 之后删除顶部项目。让我们看看是否有效。

## 尝试使用嵌套类

本示例使用 Ex9_12 中的 CContainer、CBox 和 CGlassBox 类，因此请创建一个空的 WIN32 控制台项目 Ex9_13，并将包含这些类定义的头文件添加到其中。然后将 Stack.h 添加到项目中，其中包含上一节中 CStack 类的定义，并将 Ex9_13.cpp 添加到项目中，内容如下：

```
// Ex9_13.cpp
// Using a nested class to define a stack
#include "Box.h"                        // For CBox and CContainer
#include "GlassBox.h"                   // For CGlassBox (and CBox and CContainer)
#include "Stack.h"                      // For the stack class with nested struct Item
#include <iostream>                     // For stream I/O
using std::cout;
using std::endl;

int main()
{
   CBox* pBoxes[] = { new CBox(2.0, 3.0, 4.0),
                      new CGlassBox(2.0, 3.0, 4.0),
                      new CBox(4.0, 5.0, 6.0),
                      new CGlassBox(4.0, 5.0, 6.0)
                    };

   int nBoxes = sizeof pBoxes/sizeof pBoxes[0];
   cout << "The array of boxes have the following volumes:";
   for (int i = 0 ; i < nBoxes ; i++)
      pBoxes[i]->ShowVolume();         // Output the volume of a box

   cout << endl << endl;
}

