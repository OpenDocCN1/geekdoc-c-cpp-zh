

TestClass 类提供了一个名为 TestMethod 的方法的重载版本；一个版本接受整数参数，另一个版本接受动态对象。

代码显示了对 TestMethod 方法的两次调用；两者都指定动态对象作为参数。但是，在第一种情况下，DLR 确定该参数实际上是整数，而不是对在其他地方定义的对象的引用，因此它遵循 Visual C# 重载解析规则并调用接受整数参数的 TestMethod 方法版本。在第二种情况下，参数不是整数，因此接受动态对象作为参数的 TestMethod 方法版本运行。

> 注意：以这种方式引用动态对象时，DLR 遵循一个明确定义的过程来确定类型。它首先检查对象，看它是否是 COM 组件；如果是，它将动态引用传递给 COM 对象。如果不成功，DLR 确定该对象是否是通过使用绑定器（例如 Python 或 Ruby 对象）访问的某些其他动态类型的引用。同样，如果是这种情况，该对象将作为动态引用传递。如果该对象不是 COM 组件或动态类型的引用，DLR 确定它必须是 .NET Framework 类型的引用，并使用一种称为反射的技术来确定其实际类型。然后 DLR 使用确定的类型来选择要调用的重载。

```
class TestClass
{
    public void TestMethod(int x)
    {
        Console.WriteLine("Parameter is an integer");
    }

    public void TestMethod(dynamic x)
    {
        Console.WriteLine("Parameter is dynamic");
    }
}

...

TestClass testObject = new TestClass();
dynamic data = 99;
testObject.TestMethod(data); // calls TestMethod(int x)
dynamic data2 = "Hello";
testObject.TestMethod(data2); // calls TestMethod(dynamic x)
```

重要的是要意识到，任何接受 *动态* 参数的方法都不能对该参数的实际类型或其包含的数据做出任何假设；你应该以处理 *对象* 参数的同样方式来处理 *动态* 参数。

## 动态对象的限制

DLR 的当前实现存在一些限制。具体来说，你不能通过 *动态* 引用调用扩展方法，也不能将匿名方法或 lambda 表达式作为参数传递给 *动态* 对象的方法。

问题：你认为为什么不能将 lambda 表达式作为参数传递给 *动态* 对象的方法？

## 演示：从 Visual C# 调用 Python 代码

在本演示中，你将看到如何：

- 从 Visual C# 引用 Python 脚本
- 在 Visual C# 中创建 Python 对象
- 从 Visual C# 调用 Python 方法

## 目标

在本演示中，你将看到如何：

- 从 Visual C# 引用 Python 脚本。
- 在 Visual C# 中创建 Python 对象。
- 从 Visual C# 调用 Python 方法。

## 演示步骤

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 1026A-GEN-DEV 虚拟机。
- 2. 打开 E:\\Demofiles\\Mod15 文件夹中的 Python 文件 CustomerDB.py。
- 3. 逐行查看代码。在 Python 文件中指出以下项目：
  - Customer 类。
  - CustomerDB 类。
  - GetNewCustomer 方法。
  - GetCustomerDB 方法。
- 4. 关闭 Python 文件。
- 5. 启动 Visual Studio。
- 6. 打开 E:\Demofiles\Mod15\PythonInteroperability 文件夹中的 PythonInteroperability 解决方案。
- 7. 显示项目的代码：
- 8. 逐行查看 Main 方法中的代码。
- 9. 显示解决方案使用的引用。
- 10. 生成并运行应用程序。
- 11. 关闭控制台窗口。
- 12. 关闭 Visual Studio。

## 第 2 课
### 从 Visual C# 访问 COM 组件

- 从 Visual C# 应用程序与 COM 进行互操作
- 创建 COM 互操作程序集
- 使用运行时可调用包装器实例化 COM 组件
- 调用 COM 对象上的方法
- 无需主互操作程序集进行部署

COM 是一项成熟的技术，现在有大量有用的 COM 组件可供使用。Microsoft 在 Windows® 操作系统中广泛使用 COM。同样，许多其他组织在 COM 上进行了大量投资。对大多数组织来说，使用 .NET Framework 重新实现基于 COM 组件的现有功能可能成本高昂且耗时。COM 组件在非托管空间中执行，但你可以使用 COM Interop 将这些组件集成到 .NET Framework 应用程序中。

## 目标

完成本课后，你将能够：

- 描述从 Visual C# 与 COM 进行互操作时可能出现的问题。
- 将 COM 互操作程序集添加到 Visual C# 应用程序中。
- 从 Visual C# 应用程序实例化 COM 对象。
- 将参数从 Visual C# 传递到 COM 对象公开的方法，并处理 COM 方法返回的值。
- 解释如何配置应用程序以启用不需要主互操作程序集 (PIA) 的部署。

## 从 Visual C# 应用程序与 COM 进行互操作

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_420_0.png)

## 关键点

Visual C# 代码使用 CLR 运行。COM 组件使用操作系统提供的设施在非托管环境中执行。要将 COM 组件纳入 Visual C# 应用程序，你必须执行以下任务：

- 实例化 COM 组件。为此，你必须请求操作系统创建非托管对象。
- 调用 COM 组件上的方法。COM 组件是面向对象的项目，它们公开可供你调用的方法。但是，COM 使用与 Visual C# 不同的一组数据类型，因此在调用 COM 对象上的方法时，你必须将所提供的参数从 Visual C# 使用的格式转换为 COM 所需的格式。同样，当 COM 方法可能返回值时，你必须准备好将此值从 COM 格式转换回 Visual C# 期望的格式。
- 在使用完 COM 组件后将其销毁。当你使用 Visual C# 创建托管对象时，CLR 会销毁它并回收其使用的资源。COM 对象在 CLR 的管辖范围之外运行，因此你必须显式销毁它们。

幸运的是，.NET Framework 提供了可以简化这些任务的工具。你可以使用运行时可调用包装器 (RCW) 从 Visual C# 应用程序创建、管理和与 COM 组件通信。RCW 充当 COM 对象的代理。它隐藏了 COM 和 .NET Framework 运行时之间的差异。RCW 的总体目标是使 COM 对象在 Visual C# 应用程序中显示为与任何其他普通托管对象相同。

## CLR 如何与 COM 对象交互

CLR 从包含描述 COM 组件的元数据的程序集创建 RCW。此程序集称为互操作程序集。互操作程序集描述了组件实现的自定义 COM 接口和类。

Visual C# 应用程序使用互操作程序集来确定 COM 组件公开的类型和方法。当 Visual C# 应用程序尝试实例化互操作程序集中某个类定义的对象时，CLR 会查找并加载 COM 组件的库，并在非托管空间中创建该组件的实例。然后 CLR 创建 RCW 以代表 Visual C# 应用程序与 COM 对象通信。COM 对象通过 RCW 将任何响应发送到 Visual C# 应用程序（COM 对象将 RCW 视为客户端，并不知道它只是托管应用程序的代理）。

RCW 向 COM 组件中的方法公开托管接口。托管应用程序调用这些方法。RCW 将 Visual C# 应用程序提供的参数转换为 COM 组件所需的格式，然后调用 COM 组件中的相应方法。COM 组件返回的数据通过 RCW 封送回，在传递到你的应用程序之前将其转换回 Visual C# 期望的格式。

问题：为什么从 Visual C# 应用程序调用 COM 组件时有必要创建 RCW？

