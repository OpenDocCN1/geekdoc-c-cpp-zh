

定义所有类时，最好都将其放在命名空间中，Visual Studio 2010 环境遵循此建议，使用项目名称作为顶级命名空间。.NET Framework 类库也遵循此建议；.NET Framework 中的每个类都位于某个命名空间内。例如，Console 类位于 System 命名空间内。这意味着它的全名实际上是 System.Console。

当然，如果每次使用类时都要写出其全名，那情况与添加限定词前缀，甚至直接给类命名为 SystemConsole 这类全局唯一名称而不使用命名空间相比，也好不到哪里去。幸运的是，你可以在程序中使用 using 指令来解决这个问题。如果你回到 Visual Studio 2010 中的 TextHello 程序，并在“代码和文本编辑器”窗口中查看 Program.cs 文件，你会注意到文件顶部有以下语句：

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
```

using 语句将命名空间引入作用域。在同一文件的后续代码中，你不再需要显式地使用对象所属的命名空间来限定对象。所示的四个命名空间包含使用频率极高的类，因此 Visual Studio 2010 在每次创建新项目时都会自动添加这些 using 语句。你可以在源文件顶部添加更多 using 指令。

以下练习将更深入地演示命名空间的概念。

## 尝试使用全名

- 1. 在显示 Program.cs 文件的“代码和文本编辑器”窗口中，将文件顶部的第一个 using 指令注释掉，如下所示：

  //using System;

- 2. 在“生成”菜单上，单击“生成解决方案”。

  生成失败，且“错误列表”窗口显示以下错误消息：

  The name 'Console' does not exist in the current context.

- 3. 在“错误列表”窗口中，双击错误消息。

  导致错误的标识符将在 Program.cs 源文件中被突出显示。

- 4. 在“代码和文本编辑器”窗口中，编辑 Main 方法以使用全限定名 System.Console。

  Main 应如下所示：

  static void Main(string[] args)
  {
      System.Console.WriteLine("Hello World");
  }

> **注意** 当你键入 System 时，IntelliSense 会显示 System 命名空间中所有项的名称。

- 5. 在“生成”菜单上，单击“生成解决方案”。

这次生成应该会成功。如果不成功，请确保 Main 与前面代码中显示的完全一致，然后再次尝试生成。

- 6. 通过在“调试”菜单上单击“启动但不调试”来运行应用程序，以确保它仍然可以正常工作。

## 命名空间和程序集

using 语句只是将命名空间中的项引入作用域，并使你无需在代码中完全限定类名。类被编译到程序集中。程序集是通常具有 .dll 文件扩展名的文件，尽管严格而言，具有 .exe 文件扩展名的可执行程序也是程序集。

一个程序集可以包含许多类。.NET Framework 类库包含的类（例如 System.Console）提供在与 Visual Studio 一起安装在你的计算机上的程序集中。你会发现 .NET Framework 类库包含成千上万个类。如果它们都放在同一个程序集中，该程序集将非常庞大且难以维护。（如果 Microsoft 更新了单个类中的单个方法，则必须将整个类库分发给所有开发人员！）

出于此原因，.NET Framework 类库被拆分为多个程序集，按其包含的类所关联的功能区域进行划分。例如，有一个“核心”程序集包含所有常用类（如 System.Console），还有其他程序集包含用于操作数据库、访问 Web 服务、构建图形用户界面等的类。如果要使用程序集中的某个类，必须向项目添加对该程序集的引用。然后，你可以在代码中添加 using 语句，将该程序集中命名空间的项引入作用域。

应当注意，程序集与命名空间之间不一定存在一对一的对应关系；单个程序集可以包含多个命名空间中的类，单个命名空间也可以跨越多个程序集。这一切起初听起来非常令人困惑，但你很快就会习惯。

使用 Visual Studio 创建应用程序时，你选择的模板会自动包含对相应程序集的引用。例如，在 TextHello 项目的“解决方案资源管理器”中，展开“引用”文件夹。你会发现，控制台应用程序会自动包含对名为 Microsoft.CSharp、System、System.Core、System.Data、System.Data.DataExtensions、System.Xml 和 System.Xml.Linq 的程序集的引用。你可以通过右键单击“引用”文件夹并单击“添加引用”来向项目添加其他程序集的引用——你将在后续练习中执行此任务。

### 创建图形应用程序

到目前为止，你已使用 Visual Studio 2010 创建并运行了一个基本的控制台应用程序。Visual Studio 2010 编程环境还包含创建基于 Windows 的图形应用程序所需的一切。你可以交互式设计 Windows 应用程序的窗体式用户界面。然后，Visual Studio 2010 会生成程序语句来实现你设计的用户界面。

Visual Studio 2010 为图形应用程序提供两种视图：设计视图和代码视图。你使用“代码和文本编辑器”窗口来修改和维护图形应用程序的代码和逻辑，并使用“设计视图”窗口来布局用户界面。你可以随时在两个视图之间切换。

在接下来的一组练习中，你将学习如何使用 Visual Studio 2010 创建图形应用程序。此程序将显示一个简单的窗体，其中包含一个可用于输入姓名的文本框，以及一个按钮，单击该按钮时会在消息框中显示个性化的问候语。

> > **注意** Visual Studio 2010 提供两个用于构建图形应用程序的模板——Windows 窗体应用程序模板和 WPF 应用程序模板。Windows 窗体是随 .NET Framework 1.0 版首次出现的技术。WPF（即 Windows Presentation Foundation）是随 .NET Framework 3.0 版首次出现的增强型技术。它在 Windows 窗体基础上提供了许多附加功能和功能，对于所有新开发，你应考虑优先使用 WPF 而非 Windows 窗体。

### 在 Visual Studio 2010 中创建图形应用程序

- 如果你使用的是 Visual Studio 2010 Standard 或 Visual Studio 2010 Professional，请执行以下操作来创建新的图形应用程序：

  - 1. 在“文件”菜单上，指向“新建”，然后单击“项目”。

  “新建项目”对话框将打开。

- 2. 在左窗格的“已安装的模板”下，单击 Visual C#。
- 3. 在中间窗格中，单击 WPF 应用程序图标。
- 4. 确保“位置”字段指向你的“文档”文件夹下的 \Microsoft Press\Visual CSharp Step By Step\Chapter 1 文件夹。
- 5. 在“名称”字段中，键入 WPFHello。

- 6. 在“解决方案”字段中，确保选中“创建新解决方案”。

此操作将创建用于保存项目的新解决方案。另一种选择“添加到解决方案”会将项目添加到 TextHello 解决方案中。

- 7. 单击“确定”。

- 如果你使用的是 Visual C# 2010 Express，请执行以下任务来创建新的图形应用程序：

  - 1. 在“文件”菜单上，单击“新建项目”。
  - 2. 如果出现“新建项目”消息框，请单击“保存”以保存对 TextHello 项目的更改。在“保存项目”对话框中，验证“位置”字段是否设置为你的“文档”文件夹下的 Microsoft Press\Visual CSharp Step By Step\Chapter 1，然后单击“保存”。
  - 3. 在“新建项目”对话框中，单击 WPF 应用程序图标。
  - 4. 在“名称”字段中，键入 WPFHello。
  - 5. 单击“确定”。

Visual Studio 2010 将关闭当前应用程序并创建新的 WPF 应用程序。它将在“设计视图”窗口中显示一个空的 WPF 窗体，以及另一个包含窗体 XAML 描述的窗口，如下图所示：

![](img/463ad6792591f4a313df4fe3bda5f9d3_48_0.png)

