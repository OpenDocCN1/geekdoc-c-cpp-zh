

从处理程序的列表中移除右侧（HandlerClass::Fun1），并创建一个指向其余函数的新对象。

> 注意 委托的调用列表必须至少包含一个函数指针。如果使用减法运算符移除了所有函数指针，则结果将为 nullptr。

当使用带有两个参数的委托构造函数时，第一个参数是对 CLR 堆上对象的引用，第二个参数是该对象类型的实例函数的地址。因此，此构造函数创建一个委托，其中包含指向由第二个参数指定的实例函数的指针，该函数属于由第一个参数指定的对象。以下是创建此类委托的方法：

```
HandlerClass^ obj = gcnew HandlerClass;
Handler^ handler2 = gcnew Handler(obj, &HandlerClass::Fun3);
```

第一条语句创建 HandlerClass 类型的对象，第二条语句创建 Handler 类型的委托，指向 HandlerClass 对象 obj 的 Fun3() 函数。

该委托期望一个 int 类型的参数，因此可以使用以下语句调用它：

```
handler2(70);
```

这将导致为 obj 调用 Fun3()，参数值为 70，因此输出为：

```
Function3 called with value 71
```

obj 的 value 字段中存储的值为 1，因为你使用默认构造函数创建了该对象。Fun3() 函数体中的语句将 value 字段与函数参数相加——因此输出中显示 71。

因为两者类型相同，你可以将 handler 的调用列表与 handler2 委托的列表合并：

```
Handler^ handler = gcnew Handler(HandlerClass::Fun1); // Delegate object
handler += gcnew Handler(HandlerClass::Fun2);
```

```
HandlerClass^ obj = gcnew HandlerClass;
Handler^ handler2 = gcnew Handler(obj, &HandlerClass::Fun3);
handler += handler2;
```

在此，你重新创建 handler 以引用一个委托，该委托包含指向静态函数的指针以及 obj 的 Fun3() 实例函数。现在可以使用以下语句调用该委托：

```
handler(50);
```

这将产生以下输出：

```
Function1 called with value 50
Function2 called with value 50
Function3 called with value 51
```

如你所见，调用委托会调用两个静态函数加上 obj 的 Fun3() 成员，因此你可以使用单个调用列表为委托组合静态和非静态函数。让我们将一些片段组合到一个示例中，以确保它确实能正常工作。

## 试一试 创建和调用委托

以下是你迄今所见关于委托的各种内容的集合：

![](img/cd2ccde59e96c04ece6f9813fb59cffa_657_0.png)

// Ex9_17.cpp: main project file.
// Creating and calling delegates
#include "stdafx.h"

using namespace System;

public ref class HandlerClass
{
public:
    static void Fun1(int m)
    {
        Console::WriteLine(L"Function1 called with value {0}", m);
    }

    static void Fun2(int m)
    {
        Console::WriteLine(L"Function2 called with value {0}", m);
    }

    void Fun3(int m)
    {
        Console::WriteLine(L"Function3 called with value {0}", m+value);
    }

    void Fun4(int m)
    {
        Console::WriteLine(L"Function4 called with value {0}", m+value);
    }

    HandlerClass():value(1){}

    HandlerClass(int m):value(m)
    {
    }

protected:
    int value;
};

public delegate void Handler(int value);    // Delegate declaration

int main(array<System::String ^> ^args)
{

Handler^ handler = gcnew Handler(HandlerClass::Fun1); // Delegate object
Console::WriteLine(L"Delegate with one pointer to a static function:*");
handler->Invoke(90);

handler += gcnew Handler(HandlerClass::Fun2);
Console::WriteLine(L"\nDelegate with two pointers to static functions:*");
handler->Invoke(80);

HandlerClass^ obj = gcnew HandlerClass;
Handler^ handler2 = gcnew Handler(obj, &HandlerClass::Fun3);
handler += handler2;
Console::WriteLine(L"\nDelegate with three pointers to functions:*");
handler(70);

Console::WriteLine(L"\nShortening the invocation list...*");
handler -= gcnew Handler(HandlerClass::Fun1);
Console::WriteLine(L"\nDelegate with pointers to one static and one instance function:*");
handler(60);

return 0;
}
```

此示例产生以下输出：

```
Delegate with one pointer to a static function:
Function1 called with value 90

Delegate with two pointers to static functions:
Function1 called with value 80
Function2 called with value 80

Delegate with three pointers to functions:
Function1 called with value 70
Function2 called with value 70
Function3 called with value 71

Shortening the invocation list...

Delegate with pointers to one static and one instance function:
Function2 called with value 60
Function3 called with value 61
```

## 工作原理

你在上一节中看到了 main() 中出现的所有操作。你可以显式使用 Invoke() 函数调用委托，也可以直接使用委托句柄后跟其参数列表。从输出可以看出，一切按预期工作。

尽管示例显示的委托可以包含指向带单个参数的函数的指针，但委托可以指向带有任意数量参数的函数。例如，你可以像这样声明委托类型：

```
delegate void MyHandler(double x, String^ description);
```

此语句声明 MyHandler 委托类型，该类型只能指向返回类型为 void 且带有两个参数的函数，第一个参数类型为 double，第二个参数类型为 String^。

## 未绑定委托

你迄今所见的委托都是绑定委托的示例。它们之所以被称为绑定委托，是因为它们各自在调用列表中都有一组固定的函数。你也可以创建未绑定委托；未绑定委托针对给定类型的对象，指向具有给定参数列表和返回类型的实例函数。因此，同一个委托可以调用指定类型的任何对象的实例函数。以下是声明未绑定委托的示例：

```
public delegate void UBHandler(ThisClass^, int value);
```

第一个参数指定 UBHandler 类型委托可以为其调用实例函数的 this 指针的类型；该函数必须具有一个 int 类型的参数和 void 返回类型。因此，UBHandler 类型的委托只能调用 ThisClass 类型对象的函数，但可以是该类型的任何对象。这听起来可能有点限制，但事实证明非常有用；例如，你可以使用该委托为数组中每个 ThisClass^ 类型的元素调用函数。

你可以像这样创建 UBHandler 类型的未绑定委托：

```
UBHandler^ ubh = gcnew UBHandler(ThisClass::Sum);
```

构造函数的参数是 ThisClass 类中具有所需参数列表和返回类型的函数的地址。

以下是 ThisClass 的定义：

```
public ref class ThisClass
{
public:
    void Sum(int n)
    {
        Console::WriteLine(L"Sum result = {0}", value + n); }
    void Product(int n)
    {
        Console::WriteLine(L"Product result = {0}", value*n); }
    ThisClass(double v) : value(v) {}

private:
    double value;
};
```

Sum() 函数是 ThisClass 类的公共实例成员，因此调用 ubh 委托可以为该类类型的任何给定对象调用 Sum() 函数。

当调用未绑定委托时，第一个参数是要为其调用调用列表中函数的对象，后续参数是这些函数的参数。以下是你可能调用 ubh 委托的方式：

```
ThisClass^ obj = gcnew ThisClass(99.0);
ubh(obj, 5);
```

第一个参数是指向你在 CLR 堆上通过将值 99.0 传递给类构造函数而创建的 ThisClass 对象的句柄。ubh 调用的第二个参数是 5，因此会导致为 obj 引用的对象以参数 5 调用 Sum() 函数。

你可以使用 + 运算符组合未绑定委托，以创建调用多个函数的委托。当然，所有函数都必须与委托兼容，因此对于 ubh，它们必须是 ThisClass 类中具有一个 int 类型参数和 void 返回类型的实例函数。以下是一个示例：

```
ubh += gcnew UBHandler(&ThisClass::Product);
```

调用 ubh 引用的新委托会为 ThisClass 类型的对象同时调用 Sum() 和 Product() 函数。让我们看看它的实际效果。

## 试一试 使用未绑定委托

此示例使用上一节中的代码片段来演示未绑定委托的操作：

![](img/cd2ccde59e96c04ece6f9813fb59cffa_660_0.png)

// Ex9_18.cpp : main project file.
// Using an unbound delegate

#include "stdafx.h"

using namespace System;

public ref class ThisClass
{
public:
    void Sum(int n)
    { Console::WriteLine(L"Sum result = {0} ", value+n); }

    void Product(int n)
    { Console::WriteLine(L"product result = {0} ", value*n); }

    ThisClass(double v) : value(v) {}

private:
    double value;
};

