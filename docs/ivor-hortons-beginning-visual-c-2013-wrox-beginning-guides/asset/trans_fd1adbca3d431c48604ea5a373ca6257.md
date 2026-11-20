

## 类类型之间的强制转换

你已经看到如何将派生类对象的地址存储在指向基类类型的变量中，例如，类型为 `CContainer*` 的变量可以存储 `CBox` 对象的地址。那么，如果你有一个存储在类型为 `CContainer*` 的指针中的地址，可以将其强制转换为类型 `CBox*` 吗？确实可以，`dynamic_cast` 运算符专门用于此类操作。其工作原理如下：

```cpp
CContainer* pContainer { new CGlassBox {2.0, 3.0, 4.0} };
CBox* pBox{ dynamic_cast<CBox*>(pContainer) };
CGlassBox* pGlassBox { dynamic_cast<CGlassBox*>(pContainer) };
```

第一条语句将在堆上创建的 `CGlassBox` 对象的地址存储在类型为 `CContainer*` 的基类指针中。第二条语句将 `pContainer` 沿类层次结构向下强制转换为类型 `CBox*`。第三条语句将 `pContainer` 中的地址强制转换为其实际类型 `CGlassBox*`。

你可以将 `dynamic_cast` 运算符应用于引用和指针。`dynamic_cast` 与 `static_cast` 的区别在于，`dynamic_cast` 在运行时检查强制转换的有效性，而 `static_cast` 运算符不检查。如果 `dynamic_cast` 操作无效，结果为 `nullptr`。编译器依赖程序员来保证 `static_cast` 操作的有效性，因此如果你希望避免程序突然终止，应始终对类层次结构中的向上和向下强制转换使用 `dynamic_cast`，并检查 `nullptr` 结果。

### 定义转换运算符

你可以在类中定义将对象转换为另一种类型的运算符函数。转换可以是基本类型或类类型。例如，假设你想测试 `CBox` 对象的尺寸是否与默认值 1 不同。你可以通过为 `CBox` 对象定义转换为 `bool` 类型的运算符函数来实现这一点。例如，你可以在 `CBox` 类定义中定义以下成员：

```cpp
operator bool()
{
   return m_Length == 1 && m_Width == 1 && m_Height == 1;
}
```

这定义了函数 `operator bool()`。当 `CBox` 对象的所有尺寸均为 1 时，该函数返回 `true`，否则返回 `false`。转换运算符函数的名称始终是 `operator` 关键字后跟目标类型名称。函数名称中的目标类型是返回类型，因此无需另外指定返回类型。

在 `CBox` 类中定义 `operator bool()` 函数后，你可以这样写：

```cpp
CBox box1; // Calls default constructor
if(box1) // Implicit conversion of box1 to bool
   std::cout << "box1 has default dimensions." << std::endl;
```

`if` 表达式必须是 `bool` 类型，因此编译器会为 `box1` 插入对 `operator bool()` 函数的调用，使 `if` 表达式变为 `box1.operator bool()`。

你还可以写如下内容：

```cpp
CBox box2 { 1, 2, 3 };
bool isDefault {true};
isDefault = box2; // Implicit conversion to bool
```

将 `box2` 的值赋给 `isDefault` 也需要隐式转换，因此会插入运算符函数调用。当然，你也可以编写显式转换：

```cpp
isDefault = static_cast<bool>(box2); // Explicit conversion
```

该语句也会调用 `operator bool()`，因此等同于：

```cpp
isDefault = box2.operator bool();
```

## 显式转换运算符

你可能不希望允许使用转换运算符函数的隐式转换。这在类类型之间的转换中尤其常见。你可以通过在转换运算符函数前加上 `explicit` 关键字来防止这种情况。现在，任何需要隐式类型转换的语句编译都会失败并显示错误消息。

只有显式转换才能正确编译。

## 嵌套类

你可以将一个类的定义放在另一个类的定义内部，在这种情况下，你定义了一个嵌套类。嵌套类看起来像是封闭类的静态成员，并受成员访问说明符的约束，就像类的任何其他成员一样。如果你将嵌套类定义放在类的私有部分中，则该类只能从封闭类的作用域内引用。如果你将嵌套类指定为公有，则该类可以从封闭类外部访问，但在这种情况下，嵌套类名称必须由外部类名称限定。

嵌套类可以自由访问封闭类的所有静态成员。所有实例成员都可以通过封闭类类型的对象、或对象的指针或引用来访问。封闭类只能访问嵌套类的公有成员，但在封闭类中为私有的嵌套类中，成员通常被声明为公有，以允许封闭类中的函数自由访问整个嵌套类。

当你想要定义仅在另一个类型内部使用的类型时，嵌套类特别有用。在这种情况下，嵌套类可以声明为私有。下面是一个示例：

```cpp
// A push-down stack to store CBox objects
#pragma once

class CBox; // Forward class declaration

class CStack
{
private: // Defines items to store in the stack
struct CItem
{
    CBox* pBox; // Pointer to the object in this node
    CItem* pNext; // Pointer to next item in the stack or null

    // Constructor
    CItem(CBox* pB, CItem* pN) : pBox {pB}, pNext {pN} {}
};

CItem* pTop {};       // Pointer to item that is at the top

public:
CStack()=default;     // Constructor

// Inhibit copy construction and assignment
CStack(const CStack& stack) = delete;
CStack& operator=(const CStack& stack) = delete;

// Push a Box object onto the stack
void push(CBox* pBox)
{
    pTop = new CItem(pBox, pTop);   // Create new item and make it the top
}

// Pop an object off the stack
CBox* pop()
{
    if(!pTop)                       // If the stack is empty
        return nullptr;             // return null

    CBox* pBox = pTop->pBox;        // Get box from item
    CItem* pTemp = pTop;            // Save address of the top item
    pTop = pTop->pNext;             // Make next item the top
    delete pTemp;                   // Delete old top item from the heap
    return pBox;
}

// Destructor
virtual ~CStack()
{
    CItem* pTemp {};
    while(pTop)                     // While pTop not null
    {
        pTemp = pTop;
        pTop = pTop->pNext;
        delete pTemp;
    }
}
```

`CStack` 类定义了一个用于存储 `CBox` 对象的 push-down 栈。准确地说，它存储指向 `CBox` 对象的指针，因此所指向的对象仍然是使用 `CStack` 类的代码的责任。嵌套结构 `CItem` 定义了栈中保存的项目。我选择将 `CItem` 定义为嵌套结构而不是嵌套类，因为结构的成员默认为公有。你可以将 `CItem` 定义为类，然后将成员指定为公有，以便它们可以从 `CStack` 的函数中访问。栈被实现为 `CItem` 对象的链表，每个对象存储指向 `CBox` 对象的指针以及栈中下一个 `CItem` 对象的地址。`push()` 函数将 `CBox` 对象压入栈，`pop()` 函数将对象从栈中弹出。

将对象压入栈会创建一个新的 `CItem` 对象，保存要存储的对象的地址加上前一个栈顶项的地址。栈顶项最初为 `nullptr`。从栈中弹出对象会返回 `pTop` 中对象的地址。栈顶项被删除，下一项成为栈顶。

因为 `CStack` 对象在堆上创建 `CItem` 对象，所以需要一个析构函数来在销毁 `CStack` 对象时删除任何剩余的 `CItem` 对象。该过程沿栈向下进行，在将下一项的地址保存在 `pTop` 后删除栈顶项。让我们看看是否有效。

## 尝试一下：使用嵌套类

此示例使用 Ex9_12 中的 `CContainer`、`CBox` 和 `CGlassBox` 类，因此请创建一个空的 Win32 控制台项目 Ex9_13，并将包含这些类定义的头文件添加到其中。然后将 `Stack.h` 添加到项目中，该文件包含前一节中 `CStack` 类的定义，并将 Ex9_13.cpp 添加到项目中，内容如下：

```cpp
// Ex9_13.cpp
// Using a nested class to define a stack
#include "Box.h" // For CBox and CContainer
#include "GlassBox.h" // For CGlassBox (and CBox and CContainer)
#include "Stack.h" // For the stack class with nested struct CItem
#include <iostream> // For stream I/O
using namespace std;

int main()
{
   CBox* pBoxes[] { new CBox{2.0, 3.0, 4.0},
                    new CGlassBox{2.0, 3.0, 4.0},
                    new CBox{4.0, 5.0, 6.0},
                    new CGlassBox{4.0, 5.0, 6.0} };

   std::cout << "The boxes have the following volumes:\n";
   for (const CBox* pBox : pBoxes)
      pBox->showVolume(); // Output the volume of a box

   std::cout << "\nNow pushing the boxes on the stack...\n";
   CStack stack; // Create the stack
   for (CBox* pBox : pBoxes) // Store box pointers in the stack
      stack.push(pBox);

   std::cout << "\nPopping the boxes off the stack presents them in reverse order:\n";
   CBox* pTemp {};
   while (pTemp = stack.pop())
      pTemp->showVolume();

   for (CBox* pBox : pBoxes) // Delete the boxes
      delete pBox;

   return 0;
}
```

