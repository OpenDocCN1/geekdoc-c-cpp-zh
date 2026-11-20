

在此上下文中，它们之间。当使用泛型类类型时，类型参数会替换 `T`；`T` 通过类的定义被类型参数替换，因此相比原始版本，泛型类类型的一个主要优势在于它在不失去任何灵活性的前提下更加安全。原始类的 `Push()` 成员接受任何句柄，因此你可以将 `MyClass^`、`String^` 或实际上任何句柄类型的对象混合推入同一个栈；而泛型类型的实例仅接受指定为类型参数的类型的对象，或接受具有该类型参数作为基类的类型的对象。

查看 `Pop()` 函数的实现。原始版本在栈顶项为 null 时返回 `nullptr`，但对于类型参数你不能返回 `nullptr`，因为类型参数可能是值类型。解决方案是返回 `T()`，这是类型 `T` 的无参数构造函数调用。这对于值类型相当于 `0`，对于句柄则相当于 `nullptr`。

> 注意 你可以使用 `where` 关键字对泛型类类型参数指定约束，方式与你在第 6 章为泛型函数所做的相同。

你可以像这样从 `Stack<>` 泛型类型创建一个存储 `Box` 对象句柄的栈：

```
Stack<Box^>^ stack = gcnew Stack<Box^>;
```

类型参数 `Box^` 放在尖括号之间，该语句在 CLR 堆上创建一个 `Stack<Box^>` 对象。此对象允许将类型为 `Box^` 的句柄推入栈，也允许将任何以 `Box` 为直接或间接基类的类型的句柄推入栈。你可以使用 Ex9_14 的修订版来试一下。

## 试一试：使用泛型类类型

创建一个名为 Ex9_21 的新 CLR 控制台程序，然后将头文件 `Container.h`、`Box.h` 和 `GlassBox.h` 从 Ex9_14 复制到此项目的目录中。通过在“解决方案资源管理器”选项卡中右键单击“头文件”并从上下文菜单中选择“添加 ➤ 现有项目”将这些头文件添加到项目。然后，你可以向项目添加一个新头文件 `Stack.h`，并输入前一节中看到的泛型 `Stack` 类定义。不要忘记在文件开头添加 `#pragma once` 指令。

```
// Ex9_21.cpp : main project file.

// Using a nested class to define a stack

#include "stdafx.h"
#include "Box.h"                        // For Box and Container
#include "GlassBox.h"                   // For GlassBox (and Box and Container)
#include "Stack.h"                      // For the generic stack class

using namespace System;

int main(array<System::String ^> ^args)
{
    array<Box^> boxes = { gcnew Box(2.0, 3.0, 4.0),
                          gcnew GlassBox(2.0, 3.0, 4.0),
                          gcnew Box(4.0, 5.0, 6.0),
                          gcnew GlassBox(4.0, 5.0, 6.0)
                        };

    Console::WriteLine(L"The array of boxes have the following volumes:");
    for each(Box^ box in boxes)
        box->ShowVolume();        // Output the volume of a box

    Console::WriteLine(L"\nNow pushing the boxes on the stack...");
    Stack<Box^>^ stack = gcnew Stack<Box^>;        // Create the stack
    for each(Box^ box in boxes)
        stack->Push(box);

    Console::WriteLine();
    Console::WriteLine(L"Popping the boxes off the stack presents them in reverse order:");
    Box^ item;
    while((item = stack->Pop()) != nullptr)
        safe_cast<Container^>(item)->ShowVolume();

    // Try the generic Stack type storing integers
    Stack<int>^ numbers = gcnew Stack<int>;        // Create the stack
    Console::WriteLine(L"\nNow pushing integers onto the stack:");
    for(int i = 2 ; i<12 ; i += 2)
    {
        Console::Write(L"{0,5}", i);
        numbers->Push(i);
    }

    int number;
    Console::WriteLine(L"\n\nPopping integers off the stack produces:");
    while((number = numbers->Pop()) != 0)
        Console::Write(L"{0,5}", number);

    Console::WriteLine();
    return 0;
}
```

此示例生成以下输出：

```
The array of boxes have the following volumes:
Box usable volume is 24
Box usable volume is 20.4
Box usable volume is 120
Box usable volume is 102
```

现在将箱子推入栈中...

将箱子从栈中弹出会以相反顺序显示它们：

```
Box usable volume is 102
Box usable volume is 120
Box usable volume is 20.4
Box usable volume is 24
Now pushing integers onto the stack:
2 4 6 8 10 12
Popping integers off the stack produces:
12 10 8 6 4 2
```

## 工作原理

用于存储 Box 对象句柄的栈在以下语句中定义：

```
Stack<Box^>^ stack = gcnew Stack<Box^>; // Create the stack
```

类型参数是 Box^，因此栈存储 Box 对象的句柄或 GlassBox 对象的句柄。将对象推入栈和从栈中弹出对象的代码与 Ex9_14 中完全相同，输出也相同。这里的区别在于，如果类型没有 Box 作为直接或间接基类，则无法将对象推入栈，因此泛型类型保证所有对象都是 Box 对象。

现在存储整数需要一个新的 Stack<> 对象：

```
Stack<int>^ numbers = gcnew Stack<int>; // Create the stack
```

原始版本使用同一个非泛型 Stack 对象来存储 Box 对象引用和整数，从而演示了栈操作中完全缺乏类型安全。在这里，你将泛型类的类型参数指定为值类型 int，因此 Push() 函数仅接受此类型的对象。

从栈中弹出对象的循环演示了在 Pop() 函数中返回 T() 确实会对类型 int 返回 0，对句柄类型 Box^ 返回 nullptr。

## 泛型接口类

你可以像定义泛型引用类一样定义泛型接口，泛型引用类可以基于泛型接口定义。为了展示其工作原理，你可以定义一个可由泛型类 Stack<> 实现的泛型接口。以下是泛型接口的定义：

```
// Interface for stack operations
generic<typename T> public interface class IStack
{
   void Push(T obj); // Push an item onto the stack
   T Pop();          // Pop an item off the stack
};
```

此接口有两个函数，用于标识栈的推入和弹出操作。

实现 IStack<> 泛型接口的泛型 Stack<> 类的定义是：

```
generic<typename T> ref class Stack : IStack<T>
{
private:
    // Defines items to store in the stack
    ref struct Item
    {
        T Obj;        // Handle for the object in this item
        Item^ Next;   // Handle for next item in the stack or nullptr
    };

    // Constructor
    Item(T obj, Item^ next) : Obj(obj), Next(next) {}

    Item^ Top;        // Handle for item that is at the top

public:
    // Push an object onto the stack
    virtual void Push(T obj)
    {
        Top = gcnew Item(obj, Top);  // Create new item and make it the top
    }

    // Pop an object off the stack
    virtual T Pop()
    {
        if(!Top)        // If the stack is empty
            return T(); // return null equivalent

        T obj = Top->Obj;   // Get object from item
        Top = Top->Next;    // Make next item the top
        return obj;
    }
};
```

与前一个泛型 Stack<> 类定义相比，更改部分已加阴影。在泛型类定义的第一行中，类型参数 T 被用作接口 IStack 的类型参数，因此用于 Stack<> 类实例的类型参数也适用于该接口。类中的 Push() 和 Pop() 函数现在必须指定为 virtual，因为接口中的函数是 virtual。你可以将包含 IStack 接口的头文件添加到前一个示例中，修改示例中的泛型 Stack<> 类定义，然后重新编译程序，以查看其使用泛型接口的运行情况。

## 泛型集合类

集合类是以特定方式组织和存储对象的类；链表和栈是集合类的典型示例。System::Collections::Generic 命名空间包含实现强类型集合的多种泛型集合类。可用的泛型集合类包括以下内容：

