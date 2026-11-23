

## DISPLAY 16.1 不使用异常处理处理特殊情况

```
#include <iostream>
using namespace std;
int main()
{
    int donuts, milk;
    double dpg;
    cout << "Enter number of donuts:\n";
    cin >> donuts;
    cout << "Enter number of glasses of milk:\n";
    cin >> milk;
    if (milk == 0)
    {
        cout << donuts << " donuts, and No Milk!\n"
            << "Go buy some milk.\n";
    }
    else
    {
        dpg = donuts/static_cast<double>(milk);
        cout << donuts << " donuts.\n"
            << milk << " glasses of milk.\n"
            << "You have " << dpg
            << " donuts for each glass of milk.\n";
    }
    cout << "End of program.\n";
    return 0;
}
```

## 示例对话

```
Enter number of donuts:
12
Enter number of glasses of milk:
0
12 donuts, and No Milk!
Go buy some milk.
End of program.
```

在显示 16.2 中，我们使用异常重写了显示 16.1 中的程序。这只是一个玩具示例，在这种情况下你可能不会使用异常。然而，它确实给我们提供了一个简单的示例。尽管整个程序并不更简单，但至少 try 和 catch 单词之间的部分更清晰，这暗示了使用异常的优势。看

## DISPLAY 16.2 使用异常处理实现相同功能（第 1 部分，共 2 部分）

```
1 #include <iostream>
2 using namespace std;
3
4 int main()
5 {
6    int donuts, milk;
7    double dpg;
8
9    try
10    {
11       cout << "Enter number of donuts:\n";
12       cin >> donuts;
13       cout << "Enter number of glasses of milk:\n";
14       cin >> milk;
15       if (milk == 0)
16          throw donuts;
17
18       dpg = donuts/static_cast<double>(milk);
19       cout << donuts << " donuts.\n"
20            << milk << " glasses of milk.\n"
21           << "You have " << dpg
22           << " donuts for each glass of milk.\n";
23    }
24    catch(int e)
25    {
26       cout << e << " donuts, and No Milk!\n"
27            << "Go buy some milk!\n";
28    }
29    cout << "End of program.\n";
30    return 0;
31 }
```

## 示例对话 1

```
Enter number of donuts:
12
Enter number of glasses of milk:
6
12 donuts.
6 glasses of milk.
You have 2 donuts for each glass of milk.
```

## 示例对话 2

```
Enter number of donuts:
12
Enter number of glasses of milk:
0
12 donuts, and No Milk!
Go buy some milk.
End of program.
```

查看 try 和 catch 单词之间的代码。该代码基本上与显示 16.1 中的代码相同，但这个新程序没有使用大的 if-else 语句（在显示 16.1 中以颜色显示），而是有以下较小的 if 语句（加上一些简单的非分支语句）：

```
if (milk <= 0)
    throw donuts;
```

这个 if 语句表示，如果没有牛奶，则执行某些特殊操作。该特殊操作在 catch 单词之后给出。其思想是，正常情况由 try 单词之后的代码处理，而 catch 单词之后的代码仅在特殊情况下使用。因此，我们将正常情况与特殊情况分开了。在这个玩具示例中，这种分离并不能给我们带来太多好处，但在其他情况下它将证明非常有用。让我们来看看细节。

C++ 中处理异常的基本方式由 try-throw-catch 三部分组成。try 块的语法为

```
try
{
    Some_Code
}
```

这个 try 块包含基本算法的代码，用于告诉计算机在一切顺利时该做什么。它被称为 try 块，因为你不能 100% 确定一切都会顺利，但你想“试一试”。

现在如果出了问题，你想抛出一个异常，这是一种表示出了问题的方式。当我们添加 throw 时，基本轮廓如下：

```
try
{
    Code_To_Try
    Possibly_Throw_An_Exception
    More_Code
}
```

以下是包含 throw 语句的 try 块示例（从显示 16.2 复制）：

```
try
{
    cout << "Enter number of donuts:\n";
    cin >> donuts;
    cout << "Enter number of glasses of milk:\n";
    cin >> milk;
    if (milk == 0)
        throw donuts;
    dpg = donuts/static_cast<double>(milk);
    cout << donuts << " donuts.\n"
         << milk << " glasses of milk.\n"
         << "You have " << dpg
         << " donuts for each glass of milk.\n";
}
```

以下语句抛出 int 值 donuts：

`throw donuts;`

抛出的值（在此例中为 donuts）有时称为异常，执行 throw 语句称为抛出异常。你可以抛出任何类型的值。在此例中，抛出的是一个 int 值。

## throw 语句

### 语法

```
throw Expression_for_Value_To_Be_Thrown;
```

执行 throw 语句时，封闭 try 块的执行将停止。如果 try 块后面跟着合适的 catch 块，则控制流转移到 catch 块。throw 语句几乎总是嵌入在分支语句中，例如 if 语句。抛出的值可以是任何类型。

### 示例

```
if (milk < 0)
    throw donuts;
```

正如名称所暗示的，当某物被“抛出”时，某物从一个地方移动到另一个地方。在 C++ 中，从一个地方移动到另一个地方的是控制流（以及抛出的值）。当抛出异常时，周围 try 块中的代码停止执行，另一部分代码（称为 **catch 块**）开始执行。执行 **catch 块** 的过程称为捕获异常或处理异常。当抛出异常时，它最终应由某个 **catch 块** 处理（捕获）。在显示 16.2 中，合适的 **catch 块** 紧随 **try 块** 之后。我们在此重复 **catch** 块：

```
catch(int e)
{
    cout << e << " donuts, and No Milk!\n"
         << "Go buy some milk.\n";
}
```

这个 **catch 块** 非常类似于带有 **int** 类型参数的函数定义。它不是函数定义，但在某些方面，**catch 块** 就像一个函数。它是一段独立的代码，当你的程序遇到（并执行）以下内容时（在前面的 **try 块** 中）：

`throw Some_int;`

因此，这个 **throw 语句** 类似于函数调用，但它不是调用函数，而是调用 **catch 块** 并指示执行 **catch 块** 中的代码。**catch 块** 通常被称为 **异常处理程序**，这个术语暗示 **catch 块** 具有类似函数的特性。那么，**catch 块** 中以下行中的标识符 e 是什么？

`catch(int e)`

该标识符 e 看起来像参数，并且行为非常像参数。因此，我们将此 e 称为 **catch 块参数**。（但请记住，这并不意味着 **catch 块** 是一个函数。）**catch 块参数** 有两个作用：

- **catch 块参数** 前面有一个类型名，用于指定 **catch 块** 可以捕获的抛出值的类型。
- **catch 块参数** 为捕获的抛出值提供一个名称，以便你可以在 **catch 块** 中编写代码来处理捕获的抛出值。

我们将按相反顺序讨论 **catch 块参数** 的这两个功能。在本小节中，我们将讨论将 **catch 块参数** 用作被抛出并捕获的值的名称。在本章后面标题为“多个抛出和捕获”的小节中，我们将讨论哪个 **catch 块**（哪个异常处理程序）将处理抛出的值。我们当前的示例只有一个 catch 块。catch 块参数的常见名称是 e，但你可以使用任何合法标识符来替代 e。

让我们看看显示 16.2 中的 catch 块是如何工作的。当抛出值时，try 块中代码的执行结束，控制权传递给紧随 try 块之后的 catch 块（或块）。显示 16.2 中的 catch 块在此重现：

```
catch(int e)
{
   cout << e << " donuts, and No Milk!\n"
      << "Go buy some milk.\n";
}
```

当抛出值时，抛出的值必须是 int 类型，此特定 catch 块才适用。在显示 16.2 中，抛出的值由变量 donuts 给出，由于 donuts 是 int 类型，此 catch 块可以捕获抛出的值。

假设 donuts 的值为 12，milk 的值为 0，如显示 16.2 中的第二个示例对话所示。由于 milk 的值不是正数，if 语句中的 throw 语句被执行。在这种情况下，变量 donuts 的值被抛出。当显示 16.2 中的 catch 块捕获 donuts 的值时，donuts 的值被代入 catch 块参数 e，并执行 catch 块中的代码，产生以下输出：

```
12 donuts, and No Milk!
Go buy some milk.
```

如果 donuts 的值为正，则不执行 throw 语句。在这种情况下，整个 try 块被执行。在 try 块中的最后一条语句执行后，catch 块之后的语句被执行。请注意，如果未抛出异常，则忽略 catch 块。

这听起来像是 try-throw-catch 设置等同于 if-else 语句。它几乎是等同的，除了抛出的值。try-throw-catch 设置类似于 if-else 语句，但增加了向其中一个分支发送消息的能力。这听起来与 if-else 语句没什么不同，但在实践中却是一个巨大的差异。

为了更正式地总结，try 块包含一些我们假设包含 throw 语句的代码。throw 语句通常仅在特殊情况下执行，但当它执行时，它会抛出某种类型的值。当抛出异常（例如显示 16.2 中的 donuts 值）时，try 块就结束了。try 块中其余的所有代码都被忽略，控制权传递给合适的 catch 块。catch 块仅适用于紧随其前的 try 块。如果抛出异常，则该异常对象被代入 catch 块参数，并执行 catch 块中的语句。例如，如果你查看显示 16.2 中的对话，你会发现一旦用户

