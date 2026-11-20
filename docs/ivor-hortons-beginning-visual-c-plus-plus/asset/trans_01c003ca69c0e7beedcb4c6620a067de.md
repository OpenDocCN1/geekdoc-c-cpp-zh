

```cpp
public delegate void UBHandler(ThisClass^, int value);
int main(array<System::String ^> ^args)
{
   array<ThisClass^>^ things = { gcnew ThisClass(5.0), gcnew ThisClass(10.0),
                                 gcnew ThisClass(15.0), gcnew ThisClass(20.0),
                                 gcnew ThisClass(25.0)
                               };

   UBHandler^ ubh = gcnew UBHandler(&ThisClass::Sum); // Create a delegate object

   // Call the delegate for each things array element
   for each(ThisClass^ thing in things)
      ubh(thing, 3);

   ubh += gcnew UBHandler(&ThisClass::Product); // Add a function to the delegate

   // Call the new delegate for each things array element
   for each(ThisClass^ thing in things)
      ubh(thing, 2);

   return 0;
}
```

代码片段 Ex9_18.cpp

此示例生成以下输出：

```
Sum result = 8
Sum result = 13
Sum result = 18
Sum result = 23
Sum result = 28
product result = 7
Sum result = 10
product result = 12
product result = 20
Sum result = 17
product result = 30
Sum result = 22
product result = 40
Sum result = 27
product result = 50
```

## 工作原理

UBHandler委托类型由以下语句声明：

```cpp
public delegate void UBHandler(ThisClass^, int value);
```

UBHandler委托对象是无绑定委托，可以调用ThisClass类型对象的实例函数，只要它们具有一个int类型的单个参数和void返回类型。

示例中的ThisClass类定义与您在上一节中看到的相同。它有两个实例函数——Sum()和Product()——它们的参数类型为int，返回类型为void，因此UBHandler类型的委托可以调用其中一个或两个。

您在main()中使用以下语句创建ThisClass对象句柄数组：

```cpp
array<ThisClass^>^ things = { gcnew ThisClass(5.0), gcnew ThisClass(10.0),
 gcnew ThisClass(15.0), gcnew ThisClass(20.0),
 gcnew ThisClass(25.0)
 };
```

初始化列表中的五个对象各自封装了不同的double类型值，因此对于Sum()和Product()函数调用，输出中涉及的对象易于识别。

您使用以下语句创建委托对象：

```cpp
UBHandler^ ubh = gcnew UBHandler(&ThisClass::Sum); // Create a delegate object
```

调用由句柄ubh引用的委托对象会为任何ThisClass类型的对象调用Sum()函数，您对things数组中的每个对象都执行此操作：

```cpp
for each(ThisClass^ thing in things)
 ubh(thing, 3);
```

for each循环遍历things数组中的每个元素，因此在循环体中，您使用数组中的一个元素作为第一个参数调用委托。这会导致为thing对象调用Sum()函数，参数为3。因此，此循环生成前五行输出。

接下来，您创建一个新委托：

```cpp
ubh += gcnew UBHandler(&ThisClass::Product); // Add a function to the delegate
```

此语句创建一个指向Product()函数的新UBHandler委托，并将其与由ubh引用的现有委托合并。结果是另一个委托，其调用列表中包含指向Sum()和Product()函数的指针。

最后一个循环为things数组中的每个元素调用ubh委托，参数值为2。结果是每个ThisClass对象都会以参数值2调用Sum()和Product()，因此该循环生成接下来的十行输出。

虽然您在这里以非常简单的方式使用了无绑定委托，但它们为您的程序提供了巨大的灵活性。例如，您可以将无绑定委托作为参数传递给函数，以便同一函数在不同时间调用不同的实例函数组合，从而使委托成为一种函数选择器。委托调用函数的顺序是它们在调用列表中出现的顺序，因此委托为您提供了控制函数调用顺序的手段。

## 创建事件

如前所述，事件信号涉及委托，委托包含在事件发生时要调用的函数指针。您在程序中使用的大多数事件都与按钮或菜单项等控件相关联，这些事件源于用户与您的程序的交互，但您也可以在自己的程序代码中定义和触发事件。

事件是引用类的成员，您使用`event`关键字和委托类名来定义它：

```cpp
public delegate void DoorHandler(String^ str);

// Class with an event member
public ref class Door
{
public:
    // An event that will call functions associated
    // with an DoorHandler delegate object
    event DoorHandler^ Knock;

    // Function to trigger events
    void TriggerEvents()
    {
        Knock("Fred");
        Knock("Jane");
    }
};
```

`Door`类有一个名为`Knock`的事件成员，它对应于`DoorHandler`类型的委托。这里`Knock`是类的实例成员，但您可以使用`static`关键字将事件指定为静态类成员。您还可以将事件声明为`virtual`。当触发`Knock`事件时，它可以调用由`DoorHandler`委托指定的参数列表和返回类型的函数。

`Door`类还有一个公共函数`TriggerEvents()`，它触发两个`Knock`事件，每个事件带有不同的参数。参数将传递给已注册以接收`Knock`事件通知的函数。如您所见，触发事件本质上与调用委托相同。

您可以像这样定义一个可能处理`Knock`事件的类：

```cpp
public ref class AnswerDoor
{
public:
    void ImIn(String^ name)
    {
        Console::WriteLine(L"Come in {0}, it's open.",name);
    }

    void ImOut(String^ name)
    {
        Console::WriteLine(L"Go away {0}, I'm out.",name);
    }
};
```

AnswerDoor类有两个公共函数成员，它们可能处理Knock事件，因为它们都具有DoorHandler委托声明中标识的参数列表和返回类型。

在注册接收Knock事件通知的函数之前，您需要创建一个Door对象。您可以像这样创建Door对象：

```cpp
Door^ door = gcnew Door;
```

现在，您可以像这样在door对象中注册一个函数以接收Knock事件通知：

```cpp
AnswerDoor^ answer = gcnew AnswerDoor;
door->Knock += gcnew DoorHandler(answer, &AnswerDoor::ImIn);
```

第一个语句创建AnswerDoor类型的对象——您需要这个对象，因为ImIn()和ImOut()函数不是静态类成员。然后，您将DoorHandler委托类型的一个实例添加到Door类的Knock成员中。这与将函数指针添加到委托的过程完全相同，您可以以同样的方式添加更多处理程序函数，以便在触发Knock事件时调用。我们可以在示例中看到它的运行情况。

## 尝试一下：处理事件

此示例使用前一节中的类来定义、触发和处理事件：

![](img/285328c3dc38864544b261ce1963585c_664_0.png)

```cpp
// Ex9_09.cpp : main project file.
// Defining, triggering and handling events.
#include "stdafx.h"

using namespace System;

public delegate void DoorHandler(String^ str);

// Class with an event member
public ref class Door
{
public:
    // An event that will call functions associated
    // with a DoorHandler delegate object
    event DoorHandler^ Knock;

    // Function to trigger events
    void TriggerEvents()
    {
        Knock(L"Fred");
        Knock(L"Jane");
    }
};

// Class defining handler functions for Knock events
public ref class AnswerDoor
{
    public:
    void ImIn(String^ name)
    {
        Console::WriteLine(L"Come in {0}, it's open.",name);
    }

    void ImOut(String^ name)
    {
        Console::WriteLine(L"Go away {0}, I'm out.",name);
    }
};

int main(array<System::String ^> ^args)
{
    Door^ door = gcnew Door;
    AnswerDoor^ answer = gcnew AnswerDoor;

    // Add handler for Knock event member of door
    door->Knock += gcnew DoorHandler(answer, &AnswerDoor::ImIn);

    door->TriggerEvents();    // Trigger Knock events

    // Change the way a Knock is dealt with
    door->Knock -= gcnew DoorHandler(answer, &AnswerDoor::ImIn);
    door->Knock += gcnew DoorHandler(answer, &AnswerDoor::ImOut);
    door->TriggerEvents();    // Trigger Knock events

    return 0;
}
```

代码片段 Ex9_19.cpp

执行此示例将生成以下输出：

Come in Fred, it's open.
Come in Jane, it's open.
Go away Fred, I'm out.
Go away Jane, I'm out.

## 工作原理

您首先在main()中创建两个对象：

```cpp
Door^ door = gcnew Door;
AnswerDoor^ answer = gcnew AnswerDoor;
```

door对象有一个名为Knock的事件成员，answer对象具有可以注册以响应Knock事件调用的成员函数。

下一个语句将answer对象的ImIn()成员注册为接收door对象Knock事件通知：

```cpp
door->Knock += gcnew DoorHandler(answer, &AnswerDoor::ImIn);
```
