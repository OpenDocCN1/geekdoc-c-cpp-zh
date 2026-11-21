

![](img/463ad6792591f4a313df4fe3bda5f9d3_35_0.png)

> **注意** 如果这是您第一次运行 Visual C# 2010 Express，可能会看到一个对话框，提示您选择默认的开发环境设置。从列表中选择“专家设置”，然后单击“启动 Visual Studio”按钮。稍等片刻，Visual C# 2010 IDE 将出现。

> **注意** 为避免重复，在本书中，当您需要打开 Visual Studio 2010 Standard、Visual Studio 2010 Professional 或 Visual C# 2010 Express 时，我只需说明“启动 Visual Studio”。此外，除非明确说明，所有对 Visual Studio 2010 的引用均适用于 Visual Studio 2010 Standard、Visual Studio 2010 Professional 和 Visual C# 2010 Express。

- 如果您使用的是 Visual Studio 2010 Standard 或 Visual Studio 2010 Professional，请执行以下任务以创建新的控制台应用程序：

- 1. 在“文件”菜单上，指向“新建”，然后单击“项目”。

  “新建项目”对话框将打开。此对话框列出了可用作构建应用程序起点的模板。该对话框根据您使用的编程语言和应用程序类型对模板进行分类。

- 2. 在左侧窗格中，在“已安装的模板”下单击 Visual C#。在中间窗格中，验证窗格顶部的组合框是否显示文本 .NET Framework 4.0，然后单击“控制台应用程序”图标。您可能需要滚动中间窗格才能看到“控制台应用程序”图标。

![](img/463ad6792591f4a313df4fe3bda5f9d3_36_0.png)

- 3. 在“位置”字段中，如果您使用的是 Windows Vista，请键入 C:\Users\YourName\Documents\Microsoft Press\Visual C# Step by Step\Chapter 1。如果您使用的是 Windows 7，请键入 C:\Users\YourName\My Documents\Microsoft Press\Visual C# Step by Step\Chapter 1。将这些路径中的文本 YourName 替换为您的 Windows 用户名。

> 注意 为节省本书余下部分的篇幅，我将简单地将路径 "C:\Users\YourName\Documents" 或 "C:\Users\YourName\My Documents" 称为您的“文档”文件夹。

> 提示 如果您指定的文件夹不存在，Visual Studio 2010 将为您创建它。

- 4. 在“名称”字段中，键入 TextHello。

- 5. 确保已选中“为解决方案创建目录”复选框，然后单击“确定”。

- 如果您使用的是 Visual C# 2010 Express，请执行以下任务以创建新的控制台应用程序：

- 1. 在“文件”菜单上，单击“新建项目”。

- 2. 在“新建项目”对话框中，在中间窗格中单击“控制台应用程序”图标。

- 3. 在“名称”字段中，键入 TextHello。

- 4. 单击“确定”。

Visual C# 2010 Express 默认将解决方案保存到 C:\Users\YourName\AppData\Local\Temporary Projects 文件夹。您可以在保存解决方案时指定备用位置。

- 5. 在“文件”菜单上，单击“另存 TextHello 为”。

- 6. 在“保存项目”对话框中，在“位置”字段中指定您的“文档”文件夹下的 **Microsoft Press\Visual C# Step by Step\Chapter 1** 文件夹。

- 7. 单击“保存”。

Visual Studio 将使用“控制台应用程序”模板创建项目，并显示项目的起始代码，如下所示：

![](img/463ad6792591f4a313df4fe3bda5f9d3_37_0.png)

屏幕顶部的菜单栏提供对编程环境中您将使用的功能的访问。您可以使用键盘或鼠标访问菜单和命令，就像在所有基于 Windows 的程序中一样。工具栏位于菜单栏下方，提供运行最常用命令的按钮快捷方式。

占据 IDE 主要部分的“代码和文本编辑器”窗格显示源文件的内容。在多文件项目中，当您编辑多个文件时，每个源文件都有自己的选项卡，选项卡上标记有源文件的名称。您可以单击选项卡，将命名的源文件带到“代码和文本编辑器”窗口的前台。“解决方案资源管理器”窗格（位于对话框右侧）显示与项目关联的文件名称等其他项目。您也可以双击“解决方案资源管理器”窗格中的文件名，将该源文件带到“代码和文本编辑器”窗口的前台。

在编写代码之前，请查看 Visual Studio 2010 作为项目的一部分创建并在“解决方案资源管理器”中列出的文件：

- “TextHello”解决方案 这是顶级解决方案文件，每个应用程序只有一个。如果您使用 Windows 资源管理器查看 Documents\Microsoft Press\Visual C# Step by Step\Chapter 1\TextHello 文件夹，您会发现此文件的实际名称是 TextHello.sln。每个解决方案文件包含对一个或多个项目文件的引用。

- TextHello 这是 C# 项目文件。每个项目文件引用一个或多个包含项目源代码和其他项的文件。单个项目中的所有源代码必须使用相同的编程语言编写。在 Windows 资源管理器中，此文件实际上称为 TextHello.csproj，并且存储在您的“文档”文件夹下的 \Microsoft Press\Visual C# Step by Step\Chapter 1\TextHello\TextHello 文件夹中。

- Properties 这是 TextHello 项目中的一个文件夹。如果您展开它，将看到它包含一个名为 AssemblyInfo.cs 的文件。AssemblyInfo.cs 是一个特殊文件，您可以使用它向程序添加属性，例如作者名称、程序编写日期等。您可以指定其他属性以修改程序的运行方式。学习如何使用这些属性超出了本书的范围。

- References 这是一个包含应用程序可使用的已编译代码引用的文件夹。当代码被编译时，它会被转换为一个程序集并赋予唯一名称。开发人员组装实用程序以打包他们编写的有用代码片段，以便分发给可能希望在其应用程序中使用该代码的其他开发人员。您在使用本书编写应用程序时将使用的许多功能都使用了 Microsoft 与 Visual Studio 2010 一起提供的程序集。

- App.config 这是应用程序配置文件。您可以指定应用程序在运行时可用于修改其行为的设置，例如用于运行应用程序的 .NET Framework 版本。您将在本书后面的章节中了解有关此文件的更多信息。

- Program.cs 这是一个 C# 源文件，是在首次创建项目时当前显示在“代码和文本编辑器”窗口中的文件。您将在此文件中编写控制台应用程序的代码。它还包含 Visual Studio 2010 自动提供的一些代码，您将稍后对其进行检查。

## 编写您的第一个程序

Program.cs 文件定义了一个名为 Program 的类，该类包含一个名为 Main 的方法。所有方法都必须定义在类内部。您将在第 7 章“创建和管理类和对象”中了解有关类的更多信息。Main 方法很特殊——它指定程序的入口点。它必须是一个静态方法。（您将在第 3 章“编写方法和应用作用域”中详细了解方法，第 7 章描述了静态方法。）

> **重要** C# 是区分大小写的语言。您必须将 Main 拼写为大写 M。

在以下练习中，您将编写代码以在控制台中显示消息“Hello World”；构建并运行您的 Hello World 控制台应用程序；并了解如何使用命名空间对代码元素进行分区。

## 使用 Microsoft IntelliSense 编写代码

- 1. 在显示 Program.cs 文件的“代码和文本编辑器”窗口中，将光标放在 Main 方法的左大括号 { 后面，然后按 Enter 键创建新行。在新行上，键入单词 **Console**，这是内置类的名称。当您键入单词 **Console** 的开头字母 C 时，将出现一个 IntelliSense 列表。此列表包含在此上下文中有效的所有 C# 关键字和数据类型。您可以继续键入，也可以滚动列表并用鼠标双击 **Console** 项。或者，在键入 Con 后，IntelliSense 列表会自动定位到 **Console** 项，您可以按 Tab 或 Enter 键选择它。

Main 应如下所示：

```
static void Main(string[] args)
{
    Console
}
```

> **注意** Console 是一个内置类，包含用于在屏幕上显示消息和从键盘获取输入的方法。

- 2. 在 Console 后立即键入一个句号。将出现另一个 IntelliSense 列表，显示 Console 类的方法、属性和字段。

- 3. 在列表中向下滚动，选择 WriteLine，然后按 Enter 键。或者，您可以继续键入字符 W、r、i、t、e、L，直到选中 WriteLine，然后按 Enter 键。

IntelliSense 列表将关闭，单词 WriteLine 将添加到源文件中。Main 现在应如下所示：

```
static void Main(string[] args)
{
    Console.WriteLine
}
```

- 4. 键入左括号。 ( 将出现另一个 IntelliSense 提示。此提示显示 WriteLine 方法可以接受的参数。事实上，WriteLine 是一个重载方法，这意味着 Console 类包含不止一个方法

