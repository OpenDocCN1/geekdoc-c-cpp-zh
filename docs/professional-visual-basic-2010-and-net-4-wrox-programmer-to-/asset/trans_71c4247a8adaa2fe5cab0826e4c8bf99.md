

## 了解 COM

在深入探讨 COM/.NET 互操作性之前，了解 COM 的主要概念很重要。本节并不试图对 COM 做过多深入探讨，只是浅尝辄止。虽然基本概念本质上很简单，但底层技术绝非简单。有关软件的最难懂的书籍中，有些以 COM 为主题，我们无意增加此类书籍的数量。

COM 是 Microsoft 第一次全面尝试创建一种与编程语言无关的标准。其理念是，组件之间的接口将根据二进制标准进行定义。这意味着，你第一次可以从 VC++ 应用程序中调用 VB 组件，反之亦然。还可以通过分布式 COM (DCOM) 在另一个进程中甚至另一台机器上调用组件。不过，这里不会涉及进程外服务器，因为绝大多数开发的组件都是进程内组件。

COM 组件实现一个或多个接口，其中一些是系统提供的标准接口。除了必需的接口外，COM 组件还会添加由组件开发者定义的自定义接口。接口定义了应用程序可以调用的各种方法。一旦指定，接口定义应该是不可侵犯的，因此即使底层代码发生变化，使用该接口的应用程序也不需要重新编译。当然，在实际中，事物会随时间变化，有时如果增加了新功能，则应定义一个新接口，在保留原始接口内容的基础上添加额外功能。事实上，许多标准 Microsoft 接口都发生过这种情况。例如，IClassFactory2 接口通过添加管理授权对象创建的功能来扩展 IClassFactory 接口。

- 使应用程序和组件协同工作的关键是绑定。COM 提供两种形式的绑定：早期绑定和晚期绑定：
  - 在早期绑定中，应用程序在编译时使用类型库来确定如何链接到组件接口中的方法。类型库可以作为扩展名为 `.tlb` 的独立文件存在，也可以作为包含组件代码的 DLL 的一部分存在。
  - 在晚期绑定中，编译时应用程序与其组件之间不建立连接。相反，当应用程序实际运行时，COM 运行时会在组件中搜索所需成员的位置。这种优势被两个主要劣势所抵消：它比早期绑定慢，并且如果发生类型不匹配或成员错误（例如，调用了错误的方法，或调用了正确的方法但参数数量错误），则不会在编译时捕获，而是会为最终用户创建运行时错误。

当没有显式引用类型库时，有两种方法可以标识 COM 组件：通过类 ID (CLSID)，它实际上是一个 GUID；以及通过 ProgID，它是一个字符串，类似于 "MyProject.MyComponent"。这些都在注册表中交叉引用。事实上，COM 大量使用注册表来维护应用程序、其组件及其接口之间的链接。经验丰富的 COM 程序员对注册表了如指掌。

VB6 封装了 COM 的许多实现细节，以至于许多 VB6 程序员都不知道自己正在开发 COM 组件。例如，如果你创建一个包含 VB6 类实例的 DLL，那么你实际上已经创建了一个 COM 对象，甚至没有特意请求一个。本章展示了这一过程相对容易。

COM 与 .NET 之间显然存在相似之处。事实上，你可以看到从两层 ProgID 到 .NET 命名空间模型的演变。然而，.NET 显然是在 COM 的二进制协议定义之后出现的，因此在很大程度上，要使它们协同工作，你只需在 COM 对象周围包装一个外壳将其转换为 .NET 程序集，反之亦然。

## COM 和 .NET 在实践中

要了解这种无缝集成是如何工作的，我们需要模拟一个旧版情况。假设你的企业依赖于一个很久以前由已经离开组织的员工编写的特定 COM 对象。你所知道的关于该组件的一切是，其中的代码可以正常工作，并且你需要在 .NET 应用程序中使用它。

在这种情况下，你有一个，可能是两个选择。如果你拥有 COM 组件的源代码（并非总是如此）并且有足够的时间（预算），那么你可以将对象升级到 .NET 并继续将其作为 .NET 程序集进行维护。对于纯粹主义者，或者对于希望迁移到 64 位解决方案的人来说，这是理想的解决方案。Visual Studio 确实提供了基于 COM 对象的 VB6 升级，但它对使用指定为抽象类的接口的 COM 对象处理不佳。它也无法处理用 C++ 编写的 COM 对象，因此如果你考虑升级，需要考虑使用 .NET 手动重新创建对象提供的核心逻辑所需的时间。

如果将对象升级到 .NET 组件对你来说不是一个选择，那么你真正能做的就是按原样将 DLL 作为 COM 对象包含，在包含 .NET Framework 的服务器上注册它，并使用 .NET 互操作性工具集成这两种技术。展望未来，因为 COM 是一种 32 位协议，要么你需要考虑从头开始编写组件，那么你将永久依赖 32 位兼容性，要么你需要以 32 位模式运行 64 位机器，这需要与现有组件进行互操作，本章实现的就是这种选择。

因此，对于本示例，你需要一个真正的旧版 COM 对象。本章使用一个 VB6 组件在 .NET 应用程序中进行集成。在下一节中，本章将时间倒回，使用 VB6 来创建所需的经典组件。如果你对 VB6 不太感兴趣，可以随意跳过本节。无论如何，创建的 DLL 都可作为本书代码下载的一部分获得。

### 旧版组件

对于旧版组件，假设你有一个需要进行多项计算的分析引擎。由于这些计算性质高度复杂，其开发交给了专家，而应用程序的用户界面交给了一些 UI 专家。指定了一个 COM 接口，所有计算都必须符合该接口。此接口命名为 IMegaCalc，并具有以下方法：

| 方法 | 说明 |
|---|---|
| Sub AddInput(InputValue as Double) | 将输入值添加到计算中 |
| Sub DoCalculation() | 执行计算 |
| Function GetOutput() as Double | 从计算中获取输出 |
| Sub Reset() | 为下一次计算重置 |

以下步骤使用 VB6 创建一个可以从 .NET 引用的 ActiveX DLL。如果你不想使用 VB6，可以使用代码下载中包含的此 DLL 副本。本章的 VB6 文件夹中包含所有预先编译好的 VB6 项目，可用于注册和使用。你可以跳转到注册组件部分。

### 实现组件

为了本示例的目的，你将要执行的实际计算相当平凡：组件将计算一系列数字的平均值。创建一个名为 MeanCalculator2 的 ActiveX DLL 项目。通过选择项目 > 引用时打开的引用对话框中的 MegaCalculator2 DLL，为你将要实现的接口添加对类型库的引用。

完成后，继续编写平均值计算的代码。你在一个名为 MeanCalc 的类中完成此操作：

```
Option Explicit
Dim mintValue As Integer
Dim mdblValues() As Double
Dim mdblMean As Double
Private Sub Class_Initialize()
    Reset
End Sub
Private Sub MeanCalc_AddInput(InputValue As Double)
    mintValue = mintValue + 1
    ReDim Preserve mdblValues(mintValue)
    mdblValues(mintValue) = InputValue
End Sub
Private Sub MeanCalc_DoCalculation()
    Dim intValue As Integer
    mdblMean = 0#
    If (mintValue = 0) Then Exit Sub
    For ivalue = 1 To mintValue
        mdblMean = mdblMean + mdblValues(ivalue)
    Next ivalue
    mdblMean = mdblMean / mintValue
End Sub
Private Function MeanCalc_GetOutput() As Double
    MeanCalc_GetOutput = mdblMean
End Function
Private Sub MeanCalc_Reset()
    mintValue = 0
End Sub
```

来自 MeanCalc 的代码片段

### 步骤 2：注册旧版组件

如果你走到这一步，那么你现在应该已经拥有旧版组件了。在同一台机器上开发新的 .NET 应用程序时，你不需要做更多事情，因为你的组件已经由构建过程注册。但是，如果你在全新的机器上工作，则必须在那里注册它。为此，打开命令窗口（在 Windows Vista 和 Windows 7 上，确保以管理员权限启动命令窗口），并使用位于 `C:\Windows\system32` 的 `regsvr32.exe` 通过以下命令注册它：

```
regsvr32 MeanCalculator2.dll
```

你应该会看到图 28-1 所示的结果。

![](img/855329d412afe94041d9d66af91073f1_975_0.png)

图 28-1

### .NET 应用程序

对于本章使用的 .NET 应用程序，你只需要实例化 MeanCalc 对象并让它为你计算平均值。为了实现这一点，在 Visual Basic 中创建一个名为 CalcApp 的 .NET Windows 窗体应用程序项目。布局后，窗体如图 28-2 所示。

两个文本框分别名为 txtInput 和 txtOutput，第二个不允许用户输入。三个命令按钮分别名为 btnAdd、btnCalculate 和 btnReset。

