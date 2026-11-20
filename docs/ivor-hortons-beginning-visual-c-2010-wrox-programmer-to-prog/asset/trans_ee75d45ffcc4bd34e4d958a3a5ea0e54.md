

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
product result = 24
Sum result = 22
product result = 30
product result = 35
product result = 40
Sum result = 27
product result = 50
```

## 工作原理

UBHandler 委托类型由以下语句声明：

```cpp
public delegate void UBHandler(ThisClass^, int value);
```

UBHandler 委托对象是无绑定委托，可以为 ThisClass 类型的对象调用实例函数，前提是它们具有一个 int 类型的单个参数和 void 返回类型。

示例中的 ThisClass 类定义与你在上一节中看到的相同。它有两个实例函数 — Sum() 和 Product() — 它们的参数类型为 int，返回类型为 void，因此 UBHandler 类型的委托可以调用其中一个或两个。

你在 main() 中使用以下语句创建一个指向 ThisClass 对象的句柄数组：

```cpp
array<ThisClass^>^ things = { gcnew ThisClass(5.0), gcnew ThisClass(10.0),
                              gcnew ThisClass(15.0), gcnew ThisClass(20.0),
                              gcnew ThisClass(25.0)
                            };
```

初始化列表中的五个对象分别封装了不同的 double 类型值，因此在调用 Sum() 和 Product() 函数时，输出中涉及的对象易于识别。

你使用以下语句创建委托对象：

```cpp
UBHandler^ ubh = gcnew UBHandler(&ThisClass::Sum); // Create a delegate object
```

通过句柄 ubh 调用委托对象会为任何 ThisClass 类型的对象调用 Sum() 函数，你对 things 数组中的每个对象都执行此操作：

```cpp
for each(ThisClass^ thing in things)
```

```cpp
ubh(thing, 3);
```

for each 循环遍历 things 数组中的每个元素，因此在循环体中，你使用数组中的一个元素作为第一个参数调用委托。这会导致 thing 对象以参数 3 调用 Sum() 函数。因此，该循环生成前五行输出。

接下来，你创建一个新委托：

```cpp
ubh += gcnew UBHandler(&ThisClass::Product); // Add a function to the delegate
```

该语句创建一个指向 Product() 函数的新 UBHandler 委托，并将其与 ubh 引用的现有委托合并。结果是另一个委托，其调用列表中包含 Sum() 和 Product() 函数的指针。

最后一次调用使用参数值 2 对 things 数组中的每个元素调用 ubh 委托。结果是每个 ThisClass 对象都会以参数值 2 调用 Sum() 和 Product()，因此该循环生成接下来的十行输出。

虽然你在此处以非常简单的方式使用了无绑定委托，但它们为你的程序提供了巨大的灵活性。例如，你可以将无绑定委托作为参数传递给函数，从而使同一函数在不同时间调用不同的实例函数组合，使委托成为一种函数选择器。委托调用函数的顺序即它们在调用列表中出现的顺序，因此委托为你提供了控制函数调用顺序的手段。

## 创建事件

如前所述，事件的信号涉及委托，委托包含在事件发生时要调用的函数的指针。你在程序中使用的大多数事件都是与按钮或菜单项等控件关联的事件，这些事件源于用户与你的程序的交互，但你也可以在自己的程序代码中定义和触发事件。

事件是引用类的成员，你使用 event 关键字和委托类名来定义它：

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

Door 类具有一个名为 Knock 的事件成员，它对应 DoorHandler 类型的委托。此处 Knock 是类的实例成员，但你可以使用 static 关键字将事件指定为静态类成员。你还可以将事件声明为虚拟。当触发 Knock 事件时，它可以调用 DoorHandler 委托指定的参数列表和返回类型的函数。

Door 类还有一个公共函数 TriggerEvents()，它触发两个 Knock 事件，每个事件带有不同的参数。参数会传递给已注册以接收 Knock 事件通知的函数。如你所见，触发事件本质上与调用委托相同。

你可以定义一个可能处理 Knock 事件的类，如下所示：

```cpp
public ref class AnswerDoor
{
public:
    void ImIn(String^ name)
    {
        Console::WriteLine(L"Come in {0}, it's open.", name);
    }

    void ImOut(String^ name)
    {
        Console::WriteLine(L"Go away {0}, I'm out.", name);
    }
};
```

AnswerDoor 类有两个公共函数成员，它们可能处理 Knock 事件，因为它们都具有 DoorHandler 委托声明中标识的参数列表和返回类型。

在注册接收 Knock 事件通知的函数之前，你需要创建一个 Door 对象。你可以这样创建 Door 对象：

```cpp
Door^ door = gcnew Door;
```

现在，你可以这样在 door 对象中注册一个函数以接收 Knock 事件通知：

```cpp
AnswerDoor^ answer = gcnew AnswerDoor;
door->Knock += gcnew DoorHandler(answer, &AnswerDoor::ImIn);
```

第一条语句创建 AnswerDoor 类型的对象 — 你需要它，因为 ImIn() 和 ImOut() 函数不是静态类成员。然后，你将 DoorHandler 委托类型的实例添加到 Door 类的 Knock 成员中。这与将函数指针添加到委托的过程完全相同，你可以以同样的方式添加更多处理程序函数，以便在触发 Knock 事件时调用。我们可以在示例中看到它的运行情况。

## 尝试一下：处理事件

此示例使用前一节中的类来定义、触发和处理事件：

![](img/cd2ccde59e96c04ece6f9813fb59cffa_664_0.png)

```cpp
// Ex9_19.cpp : main project file.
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
        Console::WriteLine(L"Come in {0}, it's open.", name);
    }

    void ImOut(String^ name)
    {
        Console::WriteLine(L"Go away {0}, I'm out.", name);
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

```
Come in Fred, it's open.
Come in Jane, it's open.
Go away Fred, I'm out.
Go away Jane, I'm out.
```

## 工作原理

你首先在 main() 中创建两个对象：

```cpp
Door^ door = gcnew Door;
AnswerDoor^ answer = gcnew AnswerDoor;
```

door 对象具有一个名为 Knock 的事件成员，而 answer 对象具有可以注册以响应 Knock 事件调用的成员函数。

下一条语句将 answer 对象的 ImIn() 成员注册为接收 door 对象 Knock 事件通知：

```cpp
door->Knock += gcnew DoorHandler(answer, &AnswerDoor::ImIn);
```

