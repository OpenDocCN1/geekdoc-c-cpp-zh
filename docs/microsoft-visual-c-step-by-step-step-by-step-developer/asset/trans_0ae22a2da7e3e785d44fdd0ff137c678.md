

this.Real = real;
this.Imaginary = 0;
}
}
...

- 3. 将下面以粗体显示的隐式转换运算符添加到 Complex 结构体中：

```
struct Complex
{
    ...
    public static implicit operator Complex(int from) => new Complex(from);
    ...
}
```

此运算符通过返回使用你在上一步中创建的构造函数构建的 Complex 结构体的新实例，将 int 转换为 Complex 对象。

- 4. 将下面以粗体显示的显式转换运算符添加到 Complex 结构体中：

```
struct Complex
{
    ...
    public static explicit operator int(Complex from) => from.Real;
    ...
}
```

此运算符接受一个 Complex 对象并返回 Real 属性的值。此转换会丢弃复数的虚部。

- 5. 在“代码和文本编辑器”窗口中显示 Program.cs 文件。然后将下面以粗体显示的代码添加到 doWork 方法的末尾：

```
static void doWork()
{
    ...
    Console.WriteLine("Current value of temp is {temp}");
    if (temp == 2)
    {
        Console.WriteLine("Comparison after conversion: temp == 2");
    }
    else
    {
        Console.WriteLine("Comparison after conversion: temp != 2");
    }
    temp += 2;
    Console.WriteLine("Value after adding 2: temp = {temp}");
}
```

这些语句测试将 int 转换为 Complex 对象的隐式运算符。if 语句将 Complex 对象与 int 进行比较。编译器生成的代码会先将 int 转换为 Complex 对象，然后调用 Complex 结构体的 == 运算符。向 temp 变量添加 2 的语句会将 int 值 2 转换为 Complex 对象，然后使用 Complex 结构体的 + 运算符。

- 6. 将下面以粗体显示的语句添加到 doWork 方法的末尾：

```
static void doWork()
{
    ...
    int tempInt = temp;
    Console.WriteLine("Int value after conversion: tempInt == {tempInt}");
}
```

第一条语句尝试将 Complex 对象赋值给 int 变量。第二条语句显示结果。

- 7. 在“生成”菜单上，选择“重新生成解决方案”。

解决方案生成失败，编译器在“错误列表”窗口中报告以下错误：

```
Cannot implicitly convert type 'ComplexNumbers.Complex' to 'int'. An explicit conversion exists (are you missing a cast?)
```

将 Complex 对象转换为 int 的运算符是显式转换运算符，因此你必须指定强制转换。

- 8. 修改尝试将 Complex 值存储在 int 变量中的语句以使用强制转换，如下所示：

```
int tempInt = (int)temp;
```

- 9. 在“调试”菜单上，选择“启动但不调试”。然后验证解决方案是否生成成功，并且显示的最后四条消息如下所示：

```
Current value of temp is (2 + 0i)
Comparison after conversion: temp == 2
Value after adding 2: temp = (4 + 0i)
Int value after conversion: tempInt == 4
```

- 10. 关闭应用程序，然后返回到 Visual Studio 2022。

## 摘要

在本章中，你学习了如何重载运算符以及提供特定于类或结构体的功能。你实现了几个常见的算术运算符，并创建了可用于比较类实例的运算符。最后，你学习了如何创建隐式和显式转换运算符。

- 如果要继续学习下一章，请保持 Visual Studio 2022 运行，并转到第 23 章“使用任务提高吞吐量”。

- 如果要立即退出 Visual Studio 2022，请在“文件”菜单上选择“退出”。如果出现保存对话框，请选择“是”并保存项目。

## 快速参考

| 要 | 执行此操作 |
| --- | --- |
| 实现运算符 | 编写关键字 public 和 static，后跟返回类型，后跟关键字 operator，后跟正在声明的运算符符号，后跟括号内的适当参数。在方法体中实现运算符的逻辑。例如：`public static Complex { public static bool operator==(Complex lhs, Complex rhs) { ... // Implement logic for == operator } ... }` |
| 定义转换运算符 | 编写关键字 public 和 static，后跟关键字 implicit 或 explicit，后跟关键字 operator，后跟数据正在转换为的类型，后跟作为括号内单个参数的数据正在转换自的类型。例如：`struct Complex { ... public static implicit operator Complex(int from) { ... // code to convert from an int } ... }` |

## 第四部分

## 使用 C# 生成通用 Windows 平台应用程序

- 第 23 章 使用任务提高吞吐量 .... 559
- 第 24 章 通过执行异步操作提高响应时间 .... 599
- 第 25 章 为通用 Windows 平台应用实现用户界面 .... 641
- 第 26 章 在通用 Windows 平台应用中显示和搜索数据 .... 687
- 第 27 章 从通用 Windows 平台应用访问远程数据库 .... 717

到目前为止，你已对 C# 语言的语法和语义有了深入的掌握。现在是时候探讨如何利用这些知识来充分利用 Windows 11 提供的功能，构建可在从台式机到智能手机等各种设备上不加修改地运行的应用程序。你可以使用通用 Windows 平台 (UWP) 应用程序框架构建在不同环境中运行的应用程序。UWP 应用程序可以检测并适应其运行所在的硬件。它们可以通过触摸屏或语音命令接收输入，并且 UWP 应用可以设计为感知其运行所在设备的位置和方向。你还可以构建云连接的应用程序；这些应用程序不绑定到特定计算机，而是可以在用户登录到另一台设备时跟随用户。简而言之，Visual Studio 2022 提供了开发高度移动、高度图形化、高度连接的应用程序所需的工具，这些应用程序几乎可以在任何地方运行。

第四部分将向你介绍构建 UWP 应用程序的要求。你将看到作为 .NET 一部分开发的异步编程模型示例。你还将学习如何构建连接到云以以自然且易于导航的方式检索和呈现复杂信息的 UWP 应用程序。

## 使用任务提高吞吐量

完成本章后，你将能够：

- 描述在应用程序中实现并行操作的好处。
- 解释并行化与可用处理器核心数量之间的关系。
- 使用 Task 类和 Parallel 类在应用程序中创建和运行并行操作。
- 取消长时间运行的任务并处理并行操作引发的异常。

在本书的大部分内容中，你学习了如何使用 C# 编写以单线程方式运行的程序。所谓单线程，是指在任一时刻，程序执行一条指令。然而，这并不总是应用程序采用的最高效方法。如果你拥有合适的处理资源，将某些应用程序划分为可并发运行的并行执行路径，可能会使其运行得更快。

本章旨在通过最大限度地利用可用处理能力来提高应用程序的吞吐量。具体而言，你将学习如何使用 Task 对象将有效的多任务处理应用于计算密集型应用程序。

### 为什么使用并行处理执行多任务？

在应用程序中执行多任务主要有两个原因：

- **提高响应能力** 长时间运行的操作可能涉及不需要处理器时间的任务。常见示例包括读取或写入本地磁盘以及跨网络发送和接收数据等 I/O 密集型操作。在这两种情况下，程序在等待操作完成时浪费 CPU 周期是没有意义的，因为程序本可以做更有用的事情，例如响应用户输入。大多数移动设备用户都将这种响应能力视为理所当然，例如，他们不希望平板电脑在发送和接收电子邮件时简单地停止。第 24 章“通过执行异步操作提高响应时间”将更详细地讨论此主题。

