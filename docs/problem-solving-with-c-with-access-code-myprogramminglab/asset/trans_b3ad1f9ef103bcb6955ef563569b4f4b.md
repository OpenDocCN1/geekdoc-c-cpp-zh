

名称（实际上是这些名称的定义）可以通过 using 指令使其可用。

```
using namespace Name_Space_Name;
```

例如，以下取自显示 12.5，将函数声明放在命名空间 savitch1 中：

```
namespace savitch1
{
    void greeting( );
}
```

如果你再看一遍显示 12.5，你会发现函数 greeting 的定义也放在命名空间 savitch1 中。这是通过以下额外的命名空间分组完成的：

```
namespace savitch1
{
    void greeting( )
    {
        cout << "Hello from namespace savitch1.\n";
    }
}
```

请注意，对于单个命名空间，你可以拥有任意数量的这些命名空间分组。在显示 12.5 中，我们为命名空间 savitch1 使用了两个命名空间分组，为命名空间 savitch2 使用了另外两个分组。

在命名空间中定义的每个名称在命名空间分组内都可用，但这些名称也可以提供给命名空间外的代码。命名空间 savitch1 中的那个函数声明和函数定义可以通过 using 指令使其可用：

```
using namespace savitch1;
```

如显示 12.5 所示。

## 显示 12.5 命名空间演示（第 1 部分，共 2 部分）

```
1 #include <iostream>
2 using namespace std;
3
4 namespace savitch1
5 {
6     void greeting( );
7 }
8
9 namespace savitch2
10 {
11     void greeting( );
12 }
```

## 显示 12.5 命名空间演示（第 2 部分，共 2 部分）

```
13
14   void big_greeting();
15
16   int main()
17   {
18     {
19       using namespace savitch2;
20       greeting();
21     }
22
23     {
24       using namespace savitch1;
25       greeting();
26     }
27
28     big_greeting();
29     return 0;
30   }
31
32
33   namespace savitch1
34   {
35     void greeting()
36     {
37       cout << "Hello from namespace savitch1.\n";
38     }
39   }
40
41   namespace savitch2
42   {
43     void greeting()
44     {
45       cout << "Greetings from namespace savitch2.\n";
46     }
47   }
48
49   void big_greeting()
50   {
51     cout << "A Big Global Hello!\n";
52   }
```

此块中的名称使用命名空间 savitch2、std 和全局命名空间中的定义。

此块中的名称使用命名空间 savitch1、std 和全局命名空间中的定义。

此处的名称仅使用命名空间 std 和全局命名空间中的定义。

## 示例对话

来自命名空间 savitch2 的问候。
来自命名空间 savitch1 的问候。
一个大的全球问候！

## 自测练习

- 7. 考虑显示 12.5 中所示的程序。我们能否使用名称 `greeting` 来代替 `big_greeting`？

- 8. 在自测练习 7 中，我们看到你无法为以下函数添加定义（到全局命名空间）：`void greeting();` 你能为以下函数声明添加到全局命名空间中的定义吗？`void greeting(int how_many);`

- 9. 一个命名空间可以有多个命名空间分组吗？

## 限定名称

假设你面临以下情况：你有两个命名空间，`ns1` 和 `ns2`。你想要使用在 `ns1` 中定义的函数 `fun1` 和在命名空间 `ns2` 中定义的函数 `fun2`。复杂之处在于 `ns1` 和 `ns2` 都定义了一个函数 `my_function`。（假设本讨论中所有函数都不带参数，因此重载不适用。）使用以下内容不是个好主意：

```
using namespace ns1;
using namespace ns2;
```

这将为 `my_function` 提供冲突的定义。你需要一种方式来表示你正在使用命名空间 `ns1` 中的 `fun1` 和命名空间 `ns2` 中的 `fun2`，而不使用命名空间 `ns1` 和 `ns2` 中的其他内容。以下称为 **using 声明**，它们就是你的答案：

```
using ns1::fun1;
using ns2::fun2;
```

形式为 `using Name_Space::One_Name` 的 using 声明使来自命名空间 `Name_Space` 的名称 `One_Name`（的定义）可用，但不使 `Name_Space` 中的任何其他名称可用。请注意，你之前已经见过作用域解析运算符 `::`。例如，在显示 12.2 中我们有以下函数定义：

```
void DigitalTime::advance(int hours_added, int minutes_added)
{
    hour = (hour + hours_added) % 24;
    advance(minutes_added);
}
```

在这种情况下，`::` 表示我们正在为类 DigitalTime 定义函数 advance，而不是任何其他类中任何其他名为 advance 的函数。同样，

```
using ns1::fun1;
```

表示我们正在使用命名空间 ns1 中定义的名为 fun1 的函数，而不是任何其他命名空间中 fun1 的任何其他定义。

现在假设你打算使用命名空间 ns1 中定义的名称 fun1，但你打算只使用一次（或少数几次）。你可以使用命名空间名称和作用域解析运算符来命名该函数（或其他项目），如下所示：

```
ns1::fun1();
```

在指定参数类型时，常使用这种形式。例如，考虑

```
int get_number(std::istream input_stream)
```

...

在函数 get_number 中，参数 input_stream 的类型是 istream，其中 istream 在 std 命名空间中定义。如果对类型名称 istream 的这种使用是你从 std 命名空间中需要的唯一名称（或者如果你需要的所有名称都同样使用 std:: 限定），那么你不需要

```
using namespace std;
```

## 关于命名空间的一个微妙之处（可选）

using 声明（例如）和 using 指令（例如）之间有两个区别：

```
using std::cout;
```

和 using 指令（例如）：

```
using namespace std;
```

区别如下：

- 1. using 声明（如 using std::cout;）仅使命名空间中的一个名称对你的代码可用，而 using 指令（如 using namespace std;）使命名空间中的所有名称可用。

- 2. using 声明将一个名称（如 cout）引入你的代码，以便不能再对该名称进行其他使用。但是，using 指令仅潜在地引入命名空间中的名称。

第 1 点很明显。第 2 点有一些微妙之处。例如，假设命名空间 ns1 和 ns2 都为 my_function 提供定义，但没有其他名称冲突。那么以下内容不会产生问题：

```
using namespace ns1;
using namespace ns2;
```

前提是（在这些指令的作用域内）你的代码中从不使用冲突名称 my_function。另一方面，以下内容是非法的，即使函数 my_function 从未被使用：

```
using ns1::my_function;
using ns2::my_function;
```

有时这个微妙之处可能很重要，但它不会影响大多数常规代码。

## 自测练习

- 10. 为名为 wow 的 void 函数编写函数声明。函数 wow 有两个参数，第一个参数类型为 speed，定义在 speedway 命名空间中，第二个参数类型为 speed，定义在 indy500 命名空间中。

- 11. 考虑显示 11.4 中类 Money 定义的以下函数声明：

```
void input(istream& ins);
void output(ostream& outs) const;
```

重写这些函数声明，使它们不需要前面加上

```
using namespace std;
```

（你不需要回头查看显示 11.4 来完成此操作。）

## 未命名命名空间

我们在显示 12.1 和 12.2 中对类 DigitalTime 的定义使用了三个辅助函数：digit_to_int、read_hour 和 read_minute。这些辅助函数是 ADT 类 DigitalTime 实现的一部分，因此我们将它们的定义放在实现文件（显示 12.2）中。但是，这并不能真正隐藏这三个函数。我们希望这些函数局限于类 DigitalTime 的实现文件。但是，按我们所做的，它们并非如此。特别是，我们不能在使用类 DigitalTime 的应用程序中定义另一个名为 digit_to_int（或 read_hour 或 read_minute）的函数。这违反了信息隐藏原则。为了真正隐藏这些辅助函数并使其局限于 DigitalTime 的实现文件，我们需要将它们放在一个称为未命名命名空间的特殊命名空间中。

