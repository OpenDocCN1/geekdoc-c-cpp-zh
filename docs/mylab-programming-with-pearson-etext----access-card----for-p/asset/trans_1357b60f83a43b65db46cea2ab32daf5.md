

## DISPLAY 12.5 命名空间演示（第 2 部分，共 2 部分）

```
13
14 void big_greeting( );
15
16 int main( )
17 {
18   {
19     using namespace savitch2;
20     greeting( );
21   }
22
23   {
24     using namespace savitch1;
25     greeting( );
26   }
27
28   big_greeting( );
29
30   return 0;
31 }
32
33 namespace savitch1
34 {
35   void greeting( )
36   {
37     cout << "Hello from namespace savitch1.\n";
38   }
39 }
40
41 namespace savitch2
42 {
43   void greeting( )
44   {
45     cout<< "Greetings from namespace savitch2.\n";
46   }
47 }
48
49 void big_greeting( )
50 {
51   cout<< "A Big Global Hello!\n";
52 }
```

此块中的名称使用命名空间 savitch2、std 和全局命名空间中的定义。

此块中的名称使用命名空间 savitch1、std 和全局命名空间中的定义。

此处的名称仅使用命名空间 std 和全局命名空间中的定义。

### 示例对话

来自命名空间 savitch2 的问候。
来自命名空间 savitch1 的问候。
一个大大的全球问候！

## 自我测试练习

- 7. 考虑显示 12.5 中所示的程序。我们能否使用 greeting 代替 big_greeting？

- 8. 在自我测试练习 7 中，我们看到你不能为以下函数添加定义（添加到全局命名空间）：

```
void greeting ();
```

- 你能为以下函数声明添加定义到全局命名空间吗？

```
void greeting(int how_many);
```

- 9. 一个命名空间可以有多个命名空间分组吗？

## 限定名称

假设你面临以下情况：你有两个命名空间，ns1 和 ns2。你想使用在 ns1 中定义的函数 fun1 和在命名空间 ns2 中定义的函数 fun2。复杂之处在于 ns1 和 ns2 都定义了一个函数 my_function。（假设本讨论中所有函数都不带参数，因此重载不适用。）使用以下内容不是个好主意：

```
using namespace ns1;
using namespace ns2;
```

这将为 my_function 提供冲突的定义。你需要一种方式来表示你正在使用命名空间 ns1 中的 fun1 和命名空间 ns2 中的 fun2，而不使用命名空间 ns1 和 ns2 中的其他任何内容。以下称为 using 声明，它们就是你的答案：

```
using ns1::fun1;
using ns2::fun2;
```

形式为

```
using Name_Space::One_Name
```

使命名空间 Name_Space 中的名称 One_Name（的定义）可用，但不使 Name_Space 中的任何其他名称可用。请注意，你之前已经见过作用域解析运算符 ::。例如，在显示 12.2 中，我们有以下函数定义：

```
void DigitalTime::advance(int hours_added, int minutes_added)
{
    hour = (hour + hours_added) % 24;
    advance(minutes_added);
}
```

在这里，:: 表示我们正在为类 DigitalTime 定义函数 advance，而不是任何其他类中任何其他名为 advance 的函数。同样，

```
using ns1::fun1;
```

表示我们正在使用命名空间 ns1 中定义的名为 fun1 的函数，而不是任何其他命名空间中任何其他名为 fun1 的函数。

现在假设你打算使用命名空间 ns1 中定义的名称 fun1，但你打算只使用一次（或少数几次）。你可以使用命名空间名称和作用域解析运算符来命名该函数（或其他项目），如下所示：

```
ns1::fun1();
```

在指定参数类型时，常使用这种形式。例如，考虑

```
int get_number(std::istream input_stream)
...
```

在函数 get_number 中，参数 input_stream 的类型是 istream，其中 istream 在 std 命名空间中定义。如果对类型名称 istream 的这种使用是你需要的来自 std 命名空间的唯一名称（或者如果你需要的所有名称都同样使用 std:: 限定），那么你不需要

```
using namespace std;
```

## 关于命名空间的一个微妙之处（可选）

using 声明（例如

```
using std::cout;
```

）和 using 指令（例如

```
using namespace std;
```

）之间有两个区别。

区别如下：

- 1. using 声明（如 using std::cout;）只使命名空间中的一个名称对你的代码可用，而 using 指令（如 using namespace std;）使命名空间中的所有名称可用。

- 2. using 声明将一个名称（如 cout）引入你的代码，因此不能再对该名称进行其他使用。然而，using 指令仅可能引入命名空间中的名称。

第 1 点很明显。第 2 点有些微妙之处。例如，假设命名空间 ns1 和 ns2 都为 my_function 提供定义，但没有其他名称冲突。那么以下内容不会产生问题：

```
using namespace ns1;
using namespace ns2;
```

前提是（在这些指令的作用域内）冲突名称 `my_function` 在你的代码中从未被使用。另一方面，以下内容是非法的，即使函数 `my_function` 从未被使用：

```
using ns1::my_function;
using ns2::my_function;
```

有时这个微妙之处可能很重要，但它不会影响大多数常规代码。

## 自我测试练习

- 10. 为名为 `wow` 的 `void` 函数编写函数声明。函数 `wow` 有两个参数，第一个参数类型为 `speed`，定义在 speedway 命名空间中，第二个参数类型为 `speed`，定义在 indy500 命名空间中。

- 11. 考虑显示 11.4 中类 `Money` 定义的以下函数声明。

  `void input(istream& ins);`
  `void output(ostream& outs) const;`

  重写这些函数声明，使它们不需要以下前缀：

  `using namespace std;`

  （你不需要回头查看显示 11.4 来完成此操作。）

## 未命名命名空间

我们在显示 12.1 和 12.2 中对类 DigitalTime 的定义使用了三个辅助函数：`digit_to_int`、`read_hour` 和 `read_minute`。这些辅助函数是 ADT 类 `DigitalTime` 实现的一部分，因此我们将它们的定义放在了实现文件（显示 12.2）中。然而，这并不能真正隐藏这三个函数。我们希望这些函数局限于类 `DigitalTime` 的实现文件。然而，按我们目前的做法，它们并非如此。特别是，我们不能在使用类 `DigitalTime` 的应用程序中定义另一个名为 `digit_to_int`（或 `read_hour` 或 `read_minute`）的函数。这违反了信息隐藏原则。为了真正隐藏这些辅助函数并使其局限于 `DigitalTime` 的实现文件，我们需要将它们放在一个称为 `unnamed namespace` 的特殊命名空间中。

编译单元是一个文件，例如类实现文件，连同文件中 #include 的所有文件，例如类的接口头文件。每个编译单元都有一个未命名命名空间。未命名命名空间的命名空间分组的写法与任何其他命名空间相同，但不给出名称，如下例所示：

```
namespace
{
    void sample_function()
    .
    .
    .
} // unnamed namespace
```

在未命名命名空间中定义的所有名称都局限于编译单元，因此这些名称可以在编译单元之外用于其他目的。例如，显示 12.6 和 12.7 展示了类 DigitalTime 的接口和实现文件的重写版本（也是我们的最终版本）。请注意，辅助函数（read_hour、read_minute 和 digit_to_int）都在未命名命名空间中，因此局限于编译单元。如显示 12.8 所示，未命名命名空间中的名称可以在编译单元之外用于其他目的。在显示 12.8 中，函数名 read_hour 被应用程序中的另一个不同函数重用。

## DISPLAY 12.6 将类放入命名空间——头文件

```
1 //Header file dtime.h: This is the interface for the class DigitalTime.
2 //Values of this type are times of day. The values are input and output in
3 //24-hour notation, as in 9:30 for 9:30 AM and 14:45 for 2:45 PM.
4
5 #ifndef DTIME_H
6 #define DTIME_H
7
8 #include <iostream>
9 using namespace std;
10
11 namespace dtimesavitch
12 {
13     class DigitalTime
14     {
15         <The definition of the class DigitalTime is the same as in Display 12.1.>
16     };
17 } //end dtimesavitch
18
19 #endif //DTIME_H
```

命名空间 dtimesavitch 的一个分组。
命名空间 dtimesavitch 的另一个分组
在实现文件 dtime.cpp 中。

