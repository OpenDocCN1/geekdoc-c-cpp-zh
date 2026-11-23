

命名空间提供了超出组件名称的标识。使用命名空间，可以使用更有意义的标题（例如，System），后跟一个分组（例如，Text），将一组包含类似功能的类分组在一起。例如，System.Text 命名空间包含一个名为 StringBuilder 的强大类。要引用此类，可以使用 System.Text.StringBuilder 的完全限定命名空间引用，如下所示：

```
Dim ab As New System.Text.StringBuilder()
```

命名空间的结构并不反映构成该命名空间的类的物理继承关系。例如，System.Text 命名空间包含另一个名为 RegularExpressions 的子命名空间。该命名空间包含多个类，但它们不继承或以其他方式引用构成 System.Text 命名空间的类。

图 4-6 显示了 System 命名空间如何包含 Text 子命名空间，而 Text 子命名空间又包含一个名为 RegularExpressions 的子命名空间。这两个子命名空间（Text 和 RegularExpressions）都包含这些类继承模型中的若干对象，如图所示。

![](img/855329d412afe94041d9d66af91073f1_275_0.png)

图 4-6

如图 4-6 所示，虽然每个命名空间中的某些类确实相互继承，而且所有类最终都继承自泛型 Object，但 System.Text.RegularExpressions 中的类不继承自 System.Text 中的类。

为了强调命名空间的实用性，我们可以从图 4-6 中举出另一个很好的示例。如果在应用程序中引用 System.Drawing.Imaging.Encoder，那么你引用的是与图 4-6 中所示的命名空间（System.Text.Encoder）完全不同的 Encoder 类。能够清晰识别名称相同但功能截然不同的类，并消除歧义，这是命名空间的又一优势。

如果你是经验丰富的 COM 开发人员，可能会注意到，与反映项目程序集与类之间一对一关系的 ProgID 不同，单个命名空间可以使用子命名空间来扩展对类的有意义描述。System 命名空间作为使用 Visual Studio 创建的每个项目默认导入的一部分，不仅包含默认的 Object 类，还包含许多其他类，这些类是每个 .NET 语言的基础。

如果你需要的类在项目中不可用怎么办？问题可能出在项目的引用上。例如，默认情况下，用于以编程方式访问 Active Directory 对象的 System.DirectoryServices 命名空间不属于你的项目程序集。使用它需要向项目程序集添加引用。引用命名空间的概念与在 VB6 中引用 COM 对象的功能非常相似。

事实上，既然说了这么多关于引用的内容，查看向项目添加其他命名空间的示例可能是个好主意。不过，在这样做之前，你应该了解命名空间的实际实现方式。

命名空间在 .NET 程序集中实现。System 命名空间在 Visual Studio 提供的名为 System.dll 的程序集中实现。通过引用此程序集，项目可以引用在该程序集中实现的所有 System 子命名空间。使用前面的表格，项目可以导入和使用 System.Text 命名空间，因为其实现在 System.dll 程序集中。但是，虽然它被列出，但除非项目引用实现此 System 命名空间子项的程序集（即 System.Data.dll），否则无法导入或使用 System.Data 命名空间。

让我们创建一个示例项目，以便你可以检查命名空间在其中的作用。使用 Visual Studio 2010，创建一个名为 Namespace Sampler 的新 Visual Basic 窗体应用程序项目。

Microsoft.VisualBasic.Compatibility.VB6 库默认不属于 Visual Basic 2010 项目。要访问此命名空间提供的类，需要将其添加到项目中。可以通过使用“添加引用”对话框（在 Visual Studio 解决方案资源管理器中右键单击“项目名称”节点即可打开）来完成此操作。“添加引用”对话框有五个选项卡，每个选项卡包含项目可引用的元素：

- .NET — 此选项卡包含可在 GAC 中找到的 .NET 程序集。除了提供程序集名称外，你还可以获取程序集的版本以及编译该程序集的框架版本。此选项卡中找到的最后一个数据点是计算机上程序集的位置。
- COM — 此选项卡包含所有可用的 COM 组件。它提供组件名称、TypeLib 版本和组件路径。
- Projects — 此选项卡包含解决方案中各个项目的任何自定义 .NET 程序集。
- Browse — 此选项卡使你可以在网络上查找任何组件文件（.dll、.tlb、.olb、.ocx、.exe 或 .manifest）。
- Recent — 此选项卡列出最近创建的引用，以便快速引用。

“添加引用”对话框如图 4-7 所示。

可用的 .NET 命名空间按组件名称列出。这与命名空间名称相同。在对话框中，你可以看到几个列，它们提供组件的命名空间、组件的版本号、特定组件面向的 .NET Framework 版本以及文件的路径位置。你可以单击感兴趣的组件来选择单个命名空间进行引用。按住 Ctrl 键并单击鼠标按钮可让你选择多个命名空间进行引用。

要选择一组命名空间，首先单击对话框中范围内的第一个或最后一个组件，然后按住 Shift 键并使用鼠标选择范围内的其他组件来完成范围选择。选择完所有感兴趣的组件后，单击“确定”。

![](img/855329d412afe94041d9d66af91073f1_276_0.png)

图 4-7 中的示例正在从 Microsoft.VisualBasic 命名空间导入一些命名空间，尽管只做了一次选择。这种实现虽然一开始有点令人惊讶，但非常强大。首先，它展示了命名空间的可扩展性。这是因为单个 Microsoft.VisualBasic.Compatibility.VB6 命名空间实际上在两个独立的程序集中实现。如果你还引用 Microsoft.VisualBasic.Compatibility 命名空间以及 Microsoft.VisualBasic.Compatibility.Data 命名空间，你将看到（通过 Visual Studio 中的对象浏览器）Microsoft.VisualBasic.Compatibility.VB6 命名空间实际上同时存在于这两个位置，如图 4-8 所示。

![](img/855329d412afe94041d9d66af91073f1_277_0.png)

图 4-8

其次，这种实现使你只能包含所需的类——在此示例中，即与 VB6（Visual Basic 6）环境或数据库工具相关的类，或两者兼有。

关于 Microsoft.VisualBasic 命名空间，有几点值得注意。首先，此命名空间让你可以访问 VB6 开发人员多年来拥有的所有函数。Microsoft 已在 .NET Framework 中实现了这些函数，并使其可在 .NET 项目中使用。由于它们并非旨在在 .NET Framework 中使用，因此使用它们绝对不会带来性能损失，但你很可能会在较新的 .NET 命名空间中找到它们提供的功能。其次，与命名空间名称所暗示的相反，此命名空间可供所有 .NET 语言使用，这意味着即使是 C# 开发人员也可以在需要时使用 Microsoft.VisualBasic 命名空间。

## 命名空间和引用

为了突出其对每个项目的重要性，引用（包括命名空间）不再隐藏在视图之外，仅在打开对话框后才可用，如同 VB6 中那样。如图 4-9 的解决方案资源管理器窗口所示，每个新项目都包含一组

![](img/855329d412afe94041d9d66af91073f1_277_1.png)

图 4-9

