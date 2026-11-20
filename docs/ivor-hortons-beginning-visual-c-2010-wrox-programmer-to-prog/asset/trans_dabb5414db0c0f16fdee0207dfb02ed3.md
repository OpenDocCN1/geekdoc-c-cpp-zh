

使用 ref class 关键字定义引用类——这两个词之间用一个或多个空格分隔，共同表示一个关键字。以下是 Ex7_07 示例中的 CBox 类重新定义为引用类后的形式。

```cpp
ref class Box
{
public:
    // No-arg constructor supplying default field values
    Box() : Length(1.0), Width(1.0), Height(1.0)
    {
        Console::WriteLine(L"No-arg constructor called.");
    }

    // Constructor definition using an initialization list
    // Box(double lv, double bv, double hv):
    Length(lv), Width(bv), Height(hv)
    {
        Console::WriteLine(L"Constructor called.");
    }

    // Function to calculate the volume of a box
    double Volume()
    {
        return Length*Width*Height;
    }

private:
    double Length;    // Length of a box in inches
    double Width;     // Width of a box in inches
    double Height;    // Height of a box in inches
};
```

首先需要注意的是，我已移除了类名中的 c 前缀和成员名中的 m_ 前缀，因为这种命名法不推荐用于 C++/CLI 类。在 C++/CLI 类中，无法为函数和构造函数参数指定默认值，因此必须向 Box 类添加一个无参构造函数来实现此功能。无参构造函数仅将三个私有字段初始化为 1.0。

## 尝试使用引用类类型

以下示例使用了您在上一节中看到的 Box 类。

![](img/cd2ccde59e96c04ece6f9813fb59cffa_454_0.png)

```cpp
// Ex7_15.cpp : main project file.
// Using the Box reference class type

#include "stdafx.h"

using namespace System;

ref class Box
{
public:
    // No-arg constructor supplying default field values
    Box(): Length(1.0), Width(1.0), Height(1.0)
    {
        Console::WriteLine(L"No-arg constructor called.");
    }
    // Constructor definition using an initialization list
    Box(double iv, double bv, double hv):
        Length(iv), Width(bv), Height(hv)
    {
        Console::WriteLine(L"Constructor called.");
    }
    // Function to calculate the volume of a box
    double Volume()
    {
        return Length*Width*Height;
    }

private:
    double Length;    // Length of a box in inches
    double Width;     // Width of a box in inches
    double Height;    // Height of a box in inches
};

int main(array<System::String ^> ^args)
{
    Box^ aBox;
    Box^ newBox = gcnew Box(10, 15, 20); // Handle of type Box^
    aBox = gcnew Box; // Initialize with default Box
    Console::WriteLine(L"Default box volume is {0}", aBox->Volume());
    Console::WriteLine(L"New box volume is {0}", newBox->Volume());
    return 0;
}
```

代码片段 Ex7_15.cpp

此示例的输出为：

Constructor called.
No-arg constructor called.
Default box volume is 1
New box volume is 3000

## 工作原理

main() 中的第一条语句创建一个指向 Box 对象的句柄。

```
Box^ aBox;    // Handle of type Box^
```

此语句不会创建对象，仅创建跟踪句柄 aBox。aBox 变量默认初始化为 nullptr，因此目前不指向任何对象。相比之下，值类类型的变量始终包含一个对象。

下一条语句创建一个指向新 Box 对象的句柄。

```
Box^ newBox = gcnew Box(10, 15, 20);
```

将调用接受三个参数的构造函数在堆上创建 Box 对象，并将地址存储在句柄 newBox 中。如您所知，ref 类类型的对象始终在 CLR 堆上创建，并通常使用句柄引用。

通过调用无参构造函数创建 Box 对象，并将其地址存储在 aBox 中。

```
aBox = gcnew Box; // Initialize with default Box
```

此对象的 Length、Width 和 Height 字段均设置为 1.0。

最后，输出您创建的两个 Box 对象的体积。

```
Console::WriteLine(L"Default box volume is {0}", aBox->Volume());
Console::WriteLine(L"New box volume is {0}", newBox->Volume());
```

因为 aBox 和 newBox 是句柄，所以使用 -> 运算符调用它们所引用对象的 Volume() 函数。

## 为引用类类型定义拷贝构造函数

您不太可能经常这么做，但如果按值将引用类类型的对象传递给函数，则必须实现一个公共拷贝构造函数；这种情况可能出现在 CLR 的标准模板库实现中（您将在第 10 章了解）。拷贝构造函数的参数必须是 const 引用，因此 Box 类的拷贝构造函数可定义如下：

```
Box(const Box% box) : Length(box.Length), Width(box.Width), Height(box.Height)
{}
```

一般来说，允许将类型 T 的 ref 类型对象按值传递给函数的 ref 类 T 的拷贝构造函数形式如下：

```
T(const T% t)
{
// Code to make the copy...
}
```

偶尔，您可能还需要实现一个接受句柄作为参数的拷贝构造函数。以下是为 Box 类实现此功能的方法：

```
Box(const Box^ box) : Length(box->Length), Width(box->Width), Height(box->Height)
{}
```

如您所见，此版本与前一个版本几乎没有区别。

## 类属性

属性是值类或引用类的一个成员，您访问它就像访问字段一样，但它实际上并不是字段。属性与字段的主要区别在于，字段名指向一个存储位置，而属性名不指向存储位置——它会调用一个函数。属性拥有 `get()` 和 `set()` 访问器函数，分别用于获取和设置其值，因此当您使用属性名获取其值时，幕后实际上是在调用该属性的 `get()` 函数；当您在赋值语句左侧使用属性名时，则是在调用其 `set()` 函数。如果某个属性仅定义了 `get()` 函数，则它被称为 **只读属性**，因为 `set()` 函数不可用于设置属性值。某个属性可能仅定义了 `set()` 函数，在这种情况下，它被称为 **只写属性**。

类可以包含两种不同类型的属性：标量属性和索引属性。标量属性是通过属性名访问的单个值，而索引属性是一组值，您通过属性名后方方括号中的索引来访问这些值。`String` 类拥有标量属性 `Length`，它可提供字符串中的字符数；对于 `String` 对象 `str`，您使用表达式 `str->Length` 访问 `Length` 属性，因为 `str` 是一个句柄。当然，要访问存储在变量 `val` 中的值类对象名为 `MyProp` 的属性，您将使用表达式 `val.MyProp`，就像访问字段一样。字符串的 `Length` 属性是只读属性的示例，因为未为其定义 `set()` 函数——您无法设置字符串的长度，因为 `String` 对象是不可变的。`String` 类还允许您将字符串中的单个字符作为索引属性来访问。对于字符串句柄 `str`，您可以使用表达式 `str[2]` 访问第三个索引属性，它对应字符串中的第三个字符。

属性可以与特定对象相关联且专属于该对象，在这种情况下，这些属性被称为实例属性。`String` 对象的 `Length` 属性是实例属性的示例。您还可以将属性指定为 `static`，在这种情况下，属性与类相关联，且该类类型的所有对象的属性值都相同。让我们更深入地探讨属性。

### 定义标量属性

标量属性具有一个值，您在类中使用 `property` 关键字定义标量属性。标量属性的 `get()` 函数必须具有与属性类型相同的返回类型，而 `set()` 函数必须具有与属性类型相同的参数。以下是您之前看到的 `Height` 值类中属性的示例。

```cpp
value class Height
{
    private:
    // Records the height in feet and inches
    int feet;
    int inches;
    literal int inchesPerFoot = 12;
    literal double inchesToMeters = 2.54/100;

    public:
```

