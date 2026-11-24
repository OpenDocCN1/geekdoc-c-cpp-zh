

example. 通过查询 Cells 属性返回的集合是一个对象，您必须将其强制转换为 Range 对象才能将其存储在 Range 引用中。

```
Excel.Range range = (Excel.Range)excel.Cells[5, 10];
```

使用 Visual C# 4.0，查询 Cells 属性返回的值现在是 dynamic，运行时可以在不需要强制转换的情况下确定正确的类型，如以下代码示例所示。

```
Excel.Range range = excel.Cells[5, 10]; // No cast required
```

Question: 如果省略 COM 方法的参数，RCW 将使用什么值作为默认值？

## 其他阅读材料

## 处理 COM 方法调用中的异常

当您调用 COM 对象中的方法时，它可以报告错误条件。COM 对象通常从方法返回 HRESULT 值来报告错误。S_OK 值表示方法调用成功。任何其他值都表示错误，该值本身指定错误原因。RCW 不会将 HRESULT 值作为返回值传回托管客户端应用程序。相反，RCW 要么根本不返回任何值，要么返回定义 COM 方法的代码中标记有 [retval] COM 特性的任何参数的值。（retval 是 Microsoft IDL (MIDL) 编译器使用的特性，用于指示参数应作为返回值进行封送处理。）

如果 COM 方法尝试传回除 S_OK 以外的 HRESULT 值，CLR 会捕获它并引发托管异常。它引发的托管异常取决于 HRESULT 的值。CLR 自动将几个已知的 COM HRESULT 值映射到等效的托管异常。例如，HRESULT 值 E_NULLREFERENCE 会导致 CLR 引发 NullReferenceException 异常。您可以在 Visual Studio 2005 文档中找到 HRESULT 映射的完整列表。

如果 COM 方法返回未识别的 HRESULT 值，CLR 会引发 COMException 异常。COM 方法返回的 HRESULT 值可在 COMException 对象的 ErrorCode 属性中获取。此外，如果 COM 对象支持 COM IErrorInfo 接口，则 COMException 对象的 Message 属性将填充 IErrorInfo.GetDescription 方法返回的字符串，Source 属性将填充 IErrorInfo.GetSource 方法的返回值，HelpLink 属性包含 IErrorInfo.GetHelpFile 和 IErrorInfo.GetHelpContext 方法返回的信息。

## 不使用主互操作程序集进行部署

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_433_0.png)

## 关键点

大型 COM 库和组件的一些 PIAs 可能定义大量类型和方法。因此，PIA 也可能非常大。此外，在 .NET Framework 4 之前，您必须确保应用程序使用的每个 PIA 都已正确部署到安装应用程序的每台计算机上。部署 PIA 需要管理员权限。

.NET Framework 4 现在支持智能的无 PIA 应用程序部署。在设计时将 PIA 添加到应用程序时，PIA 公开名为 Embed Interop Types 的属性。如果将此属性设置为 true，则在生成应用程序时，应用程序中使用的该 PIA 的互操作类型将编译到应用程序的程序集中。因此，您不需要随应用程序部署 PIA。此外，应用程序的程序集将仅包含应用程序使用的 PIA 中的类型；任何未引用的类型都将被省略。这确保了应用程序程序集的大小尽可能小。

Question: 如果您指定无 PIA 部署，在部署使用 COM 组件的应用程序时，是否仍需要部署 COM 组件？

## 实验室：将 Visual C# 代码与动态语言和 COM 组件集成

- 练习 1：将使用动态语言编写的代码集成到 Visual C# 应用程序中
- 练习 2：从 Visual C# 应用程序使用 COM 组件

| 虚拟机 | 10266A-GEN-DEV |
| 用户名 | Student |
| 密码 | Pa$$w0rd |

预计时间：60 分钟

## 目标

完成本实验室后，您将能够：

- 从 Visual C# 应用程序实例化使用动态语言定义的对象并调用其方法。
- 从 Visual C# 应用程序实例化 COM 组件并调用其方法。

## 简介

在本实验室中，您将使用 DLR 从 Visual C# 应用程序访问在 IronRuby 或 IronPython 脚本中定义的对象。您还将使用 COM 互操作从 Visual C# 应用程序实例化和使用 COM 组件。

## 实验室设置

对于本实验室，您将使用可用的虚拟机环境。在开始本实验室之前，您必须：

- 启动 10266A-GEN-DEV 虚拟机，然后使用以下凭据登录：
- 用户名：Student
- 密码：Pa$$w0rd

## 实验室场景

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_437_0.png)

Fabrikam, Inc. 使用除 Visual C# 以外的技术和编程语言来驱动其开发的一些设备。此外，Fabrikam, Inc. 将 Microsoft Office 等软件产品的功能集成到其某些应用程序中。您被要求将使用这些技术编写的一些组件集成到支持各种设备的 Visual C# 软件中。

## 练习 1：将使用动态语言编写的代码集成到 Visual C# 应用程序中

## 场景

Fabrikam, Inc. 拥有大量包含经过验证和彻底测试的代码的 Python 和 Ruby 脚本。虽然 Visual C# 现在是 Fabrikam, Inc. 的首选开发语言，但使用 Visual C# 重新实现并完全测试这些脚本将耗费大量时间和成本。相反，您被要求将这些脚本提供的功能直接集成到 Visual C# 应用程序中。

您将使用 DLR 调用 IronRuby 脚本和 IronPython 脚本（两种语言的脚本均已提供），使用这些脚本中定义的类型创建对象，并调用这些对象公开的方法。

本练习的主要任务如下：

- 1. 检查 Python 和 Ruby 代码。
- 2. 打开入门项目。
- 3. 创建 Python 对象并调用 Python 方法。
- 4. 测试 Python 代码。
- 5. 创建 Ruby 对象并调用 Ruby 方法。
- 6. 测试 Ruby 代码。

## 任务 1：检查 Python 和 Ruby 代码

- 1. 以 Student 身份登录到 10266A-GEN-DEV 虚拟机，密码为 Pa$$w0rd。
- 2. 打开 Visual Studio 2010。
- 3. 使用记事本打开 E:\Labfiles\Lab 15\Python 文件夹中的 Shuffler.py 文件。
- 4. 在记事本中检查 Python 代码。

Shuffler.py 文件包含一个名为 Shuffler 的 Python 类，该类提供一个名为 Shuffle 的方法。Shuffle 方法接受一个名为 data 的参数，该参数包含一组项目。Shuffle 方法实现 Fisher-Yates-Durstenfeld 算法，以随机打乱 data 集合中的项目。

Python 类还公开一个名为 CreateShuffler 的函数，用于创建 Shuffler 类的新实例。您将从 Visual C# 使用此方法创建 Shuffler 对象。

- 5. 关闭记事本。

- 6. 使用记事本打开 E:\Labfiles\Lab 15\Ruby 文件夹中的 Trapezoid.rb 文件。

- 7. 在记事本中检查 Ruby 代码。

Trapezoid.rb 文件包含一个名为 Trapezoid 的 Ruby 类，用于建模简单的梯形。构造函数期望左下角顶点的角度、底边长度、顶边长度和梯形的高度。其余边长和角度将被计算。

> 注意：Trapezoid 类建模的是可能梯形的一个子集。底边长度必须大于顶边长度，且指定的顶点必须是锐角。

边长、每个顶点的角度和高度作为属性公开。

to_s 方法返回梯形的字符串表示形式。

> 注意：to_s 方法是 .NET Framework 中 ToString 方法的 Ruby 等效项。DLR 中的 Ruby 绑定器会自动将对 Ruby 对象调用 ToString 方法的调用转换为对 to_s 方法的调用。

area 方法计算梯形的面积。

Ruby 文件还提供一个名为 CreateTrapezoid 的函数，用于创建 Trapezoid 类的新实例。

- 8. 关闭记事本。

## 任务 2：打开入门项目

- 打开 E:\Labfiles\Lab 15\Starter\DynamicLanguageInterop 文件夹中的 DynamicLanguageInterop 解决方案。

## 任务 3：创建 Python 对象并调用 Python 方法

- 1. 检查 InteropTestWindow.xaml 文件。

此窗口包含两个选项卡，分别标记为 Python Test 和 Ruby Test。

Python Test 选项卡使您可以在 Data 框中键入值并指定这是文本还是数值数据。单击 Shuffle 时，数据将被打包成数组并传递给 Python Shuffler 对象的 Shuffle 方法。打乱后的数据将显示在 Shuffled Data 框中。

创建 Python 对象并调用 Shuffle 方法的功能尚未实现；您将在本任务中完成此操作。

