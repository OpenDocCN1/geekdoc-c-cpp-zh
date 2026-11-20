

```
gcnew GlassBox(2.0, 3.0, 4.0),
gcnew Box(4.0, 5.0, 6.0),
gcnew GlassBox(4.0, 5.0, 6.0)
);
```

Box 和 GlassBox 类实现了 IContainer 接口，因此你可以将这些类型对象的地址存储在类型为 IContainer 句柄的变量中。这样做的好处是，你将能够多态地调用 IContainer 接口类的函数成员。

你在 for each 循环中列出 Box 和 GlassBox 对象的体积：

```
for each(IContainer^ container in containers)
{
   container->ShowVolume();   // Output the volume of a box
}
```

循环体展示了多态的实际运作；会调用 container 引用的特定类型对象的 ShowVolume() 函数，正如你从输出中所见。

你以与前一个示例基本相同的方式将 containers 数组的元素压入堆栈。将元素从堆栈弹出也与前一个示例类似：

```
Object^ item;
while((item = stack->Pop()) != nullptr)
   safe_cast<IContainer^>(item)->ShowVolume();
```

循环体表明，你可以使用 safe_cast 将句柄转换为接口类型，其方式与转换为 ref 类类型完全相同。然后你就能使用该句柄多态地调用 ShowVolume() 函数。

使用接口类不仅是定义表示标准类接口的函数集的有用方法，也是在程序中应用多态的一种强大机制。

## 类和程序集

C++/CLI 应用程序始终位于一个或多个程序集中，因此 C++/CLI 类始终位于一个程序集中。到目前为止我们为每个示例定义的类都包含在一个简单的可执行程序集中，但你可以创建包含自己的库类的程序集。C++/CLI 为类添加了可见性说明符，用于确定给定类是否可从其所在程序集（称为其父程序集）之外访问。除了原生 C++ 中的 public、private 和 protected 成员访问说明符外，C++/CLI 还为类成员添加了额外的访问说明符，用于确定它们可以在不同程序集中从何处访问。

## 类和接口的可见性说明符

你可以将非嵌套类、接口或枚举的可见性指定为 private 或 public。public 类在其所在程序集之外可见且可访问，而 private 类仅在其父程序集内可访问。类、接口和枚举类默认为 private，因此仅在其父程序集内可见。要将类指定为 public，只需使用 public 关键字，如下所示：

```
public interface class IContainer
{
    // Details of the interface...
};
```

此处的 IContainer 接口在外部程序集中可见，因为你已将其定义为 public。如果省略 public 关键字，该接口默认为 private，且仅可在其父程序集内使用。如果需要，你可以显式地将类、枚举或接口指定为 private，但这并非必需。

## 类和接口成员的访问说明符

C++/CLI 为类成员添加了三个额外的访问说明符：internal、public protected 和 private protected。它们的效果在类定义的注释中有所描述：

```
public ref class MyClass    // Class visible outside assembly
{
public:
    // Members accessible from classes inside and outside the parent assembly

internal:
    // Members accessible from classes inside the parent assembly

public protected:
    // Members accessible in types derived from MyClass outside the parent assembly
    // and in any classes inside the parent assembly

private protected:
    // Members accessible in types derived from MyClass inside the parent assembly
};
```

显然，类必须为 public，成员访问说明符才能允许从父程序集之外访问。当访问说明符涉及两个关键字（例如 private protected）时，程序集内部适用限制较少的关键字，而程序集外部适用限制较多的关键字。你可以颠倒关键字对的顺序，因此 protected private 与 private protected 具有相同的含义。

要使用其中一些说明符，你需要创建一个由多个程序集组成的应用程序，因此让我们将 Ex9_15 重新创建为一个类库程序集加上一个使用该类库的应用程序程序集。

## 试一试：创建类库

要创建类库，你可以先使用类库模板创建一个名为 Ex9_16lib 的 CLR 项目。该项目包含一个头文件 Ex9_16lib.h，内容如下：

```
// Ex9_16lib.h
#pragma once
using namespace System;
namespace Ex9_16lib
{
   public ref class Class1
   {
      // TODO: Add your methods for this class here.
   };
}
```

类库有自己的命名空间，此处命名空间名称默认为 Ex9_16lib。如果需要，你可以将此名称更改为更合适的名称。库中类的名称由命名空间名称限定，因此在访问库中任何类的任何外部源文件中，都需要针对该命名空间的 using 指令。要放入库中的类的定义位于命名空间的大括号之间。命名空间内有一个默认的 ref 类，但你可以用自己的类替换它。请注意，Class1 类是 public 的；所有要在另一个程序集中可见的类都必须指定为 public。

将 Ex9_16lib.h 的内容修改为：

```
// Ex9_16lib.h
#pragma once
using namespace System;
namespace Ex9_16lib
{
   // IContainer.h for Ex9_16
   public interface class IContainer
   {
      virtual double Volume();   // Function for calculating a volume
      virtual void ShowVolume(); // Function to display a volume
   };

   // Box.h for Ex9_16
   public ref class Box : IContainer
   {
   public:
      // Function to show the volume of an object
      virtual void ShowVolume()
      {
         Console::WriteLine(L"Box usable volume is {0}", Volume());
      }
      // Function to calculate the volume of a Box object
      virtual double Volume()
      {
         return m_Length*m_Width*m_Height;
      }

      // Constructor
      Box() : m_Length(1.0), m_Width(1.0), m_Height(1.0) {}

      // Constructor
      Box(double lv, double wv, double hv)
      : m_Length(lv), m_Width(wv), m_Height(hv) {}

   public protected:
      double m_Length;
      double m_Width;
      double m_Height;
   };
```

```
// Stack.h for Ex9_16
public ref class Stack
{
private:
   // Defines items to store in the stack
   ref struct Item
   {
      Object^ Obj; // Handle for the object in this item
      Item^ Next; // Handle for next item in the stack or nullptr

      // Constructor
      Item(Object^ obj, Item^ next) : Obj(obj), Next(next) {}
   };

   Item^ Top; // Handle for item that is at the top

public:
   // Push an object onto the stack
   void Push(Object^ obj)
   {
      Top = gcnew Item(obj, Top); // Create new item and make it the top
   }

   // Pop an object off the stack
   Object^ Pop()
   {
      if (Top == nullptr) // If the stack is empty
         return nullptr; // return nullptr

      Object^ obj = Top->Obj; // Get box from item
      Top = Top->Next; // Make next item the top
      return obj;
   }
};
```

IContainer 接口类、Box 类和 Stack 类现在都在这个库中。这些类原始定义的更改已用阴影标出。每个类现在都是 public 的，这使它们可从外部程序集访问。Box 类中的字段是 public protected 的，这意味着它们在派生类中作为 protected 字段继承，但就父程序集内的类而言，它们是 public 的。你实际上并未从父程序集内的其他类引用这些字段，因此在这种情况下，你也可以将 Box 类中的字段保留为 protected。

成功构建此项目后，包含类库的程序集位于文件 Ex9_16lib.dll 中。如果构建的是调试版本，该文件位于项目目录的 debug 子目录中；如果构建的是发布版本，则位于 release 子目录中。.dll 扩展名表示这是一个动态链接库，或 DLL。你现在需要另一个使用你的类库的项目。

## 试一试：使用类库

像往常一样，在其自己的解决方案中添加一个名为 Ex9_16 的新 CLR 控制台项目。然后你可以按如下方式修改 Ex9_16.cpp：

```
// Ex9_16.cpp : main project file.
// Using a class library in a separate assembly
#include "stdafx.h"
#include "GlassBox.h"
#using <Ex9_16lib.dll>

using namespace System;
using namespace Ex9_16lib;

int main(array<System::String ^> ^args)
{
    array<IContainer^>^ containers = { gcnew Box(2.0, 3.0, 4.0),
                                       gcnew GlassBox(2.0, 3.0, 4.0,
                                                      gcnew Box(4.0, 5.0, 6.0),
                                                      gcnew GlassBox(4.0, 5.0, 6.0)
                                                    )};

    Console::WriteLine(L"The array of containers have the following volumes:");
    for each(IContainer^ container in containers)
        container->ShowVolume();    // Output the volume of a box

    Console::WriteLine(L"\nNow pushing the containers on the stack...");

    Stack^ stack = gcnew Stack;    // Create the stack
    for each(IContainer^ container in containers)
        stack->Push(container);

    Console::WriteLine(
        L"Popping the containers off the stack presents them in reverse order:");
    Object^ item;
    while((item = stack->Pop()) != nullptr)
```

