

在“输出”窗口中，你应该会看到类似下面的消息，指示程序正在如何编译：

```
---- Build started: Project: TextHello, Configuration: Debug x86 ----
CopyFilesToOutputDirectory:
  TextHello -> C:\Users\John\My Documents\Microsoft Press\Visual CSharp Step By Step\
  Chapter 1\TextHello\TextHello\bin\Debug\TextHello.exe
---- Build: 1 succeeded, or up-to-date, 0 failed, 0 skipped ----
```

如果你犯了一些错误，它们将出现在“错误列表”窗口中。下图显示如果你在 WriteLine 语句的文本 Hello World 后忘记输入结束引号时会发生什么。请注意，一个错误有时会导致多个编译器错误。

![](img/d9ef2aad03011fc9c19e1bfdac39751d_42_0.png)

> **提示** 你可以双击“错误列表”窗口中的某个项，光标将被放置在导致错误的行上。你还应该注意，当你输入代码时，Visual Studio 会在任何无法编译的代码行下方显示红色波浪线。

如果你仔细遵循了之前的说明，应该没有错误或警告，并且程序应该能够成功生成。

> **提示** 生成之前无需显式保存文件，因为“生成解决方案”命令会自动保存文件。
>
> 代码和文本编辑器窗口上方选项卡中文件名后的星号表示该文件自上次保存以来已更改。

- 2. 在“调试”菜单上，单击“启动但不调试”。

将打开一个命令窗口，程序将运行。消息“Hello World”将出现，然后程序将等待你按任意键，如下图所示：

![](img/d9ef2aad03011fc9c19e1bfdac39751d_43_0.png)

> **注意** 提示“按任意键继续 . . .”由 Visual Studio 生成：你并未编写任何代码来执行此操作。如果使用“调试”菜单上的“启动调试”命令运行程序，应用程序将运行，但命令窗口会立即关闭，而不会等待你按键。

- 3. 确保显示程序输出的命令窗口拥有焦点，然后按 Enter。

命令窗口关闭，你将返回到 Visual Studio 2010 编程环境。

- 4. 在“解决方案资源管理器”中，单击 TextHello 项目（不是解决方案），然后单击“解决方案资源管理器”工具栏上的“显示所有文件”工具栏按钮——这是“解决方案资源管理器”窗口中工具栏上最左侧的按钮。

显示所有文件

![](img/d9ef2aad03011fc9c19e1bfdac39751d_43_1.png)

名为 bin 和 obj 的条目将出现在 Program.cs 文件上方。这些条目直接对应于项目文件夹（Microsoft Press\Visual CSharp Step by Step\Chapter 1\TextHello\TextHello）中名为 bin 和 obj 的文件夹。当你生成应用程序时，Visual Studio 会创建这些文件夹，它们包含程序的可执行版本以及一些用于生成和调试应用程序的其他文件。

- 5. 在“解决方案资源管理器”中，展开 bin 条目。

将出现另一个名为 Debug 的文件夹。

注意 你可能还会看到名为 Release 的文件夹。

- 6. 在“解决方案资源管理器”中，展开 Debug 文件夹。

将出现四个更多项，名为 TextHello.exe、TextHello.pdb、TextHello.vshost.exe 和 TextHello.vshost.exe.manifest。

文件 TextHello.exe 是编译后的程序，当你在“调试”菜单上单击“启动但不调试”时运行的就是此文件。其他文件包含 Visual Studio 2010 在以调试模式运行程序时（当你在“调试”菜单上单击“启动调试”时）使用的信息。

## 使用命名空间

迄今为止你所看到的示例是一个非常小的程序。然而，小程序很快就可能发展成大得多的程序。随着程序的增长，会出现两个问题。首先，理解和维护大型程序比理解和维护小型程序更困难。其次，更多的代码通常意味着更多的名称、更多的方法和更多的类。随着名称数量的增加，项目生成失败的可能性也随之增加，因为两个或多个名称可能会发生冲突（尤其是当程序还使用由其他开发者编写的第三方库时，这些开发者也使用了各种各样的名称）。

在过去，程序员曾尝试通过在名称前加上某种限定符（或一组限定符）来解决名称冲突问题。这个解决方案并不好，因为它不可扩展；名称会变得更长，你花在编写软件上的时间会减少，而花在输入（这两者有区别）以及阅读和重新阅读难以理解的过长名称上的时间会增加。

命名空间通过为其他标识符（例如类）创建一个命名容器来帮助解决此问题。如果两个同名类位于不同的命名空间中，它们不会相互混淆。你可以在名为 TextHello 的命名空间内创建一个名为 Greeting 的类，如下所示：

```
namespace TextHello
{
    class Greeting
    {
        ...
    }
}
```

然后你可以在程序中将 Greeting 类称为 TextHello.Greeting。如果另一位开发者在不同的命名空间（例如 NewNamespace）中也创建了一个 Greeting 类，并将其安装在你的计算机上，你的程序仍将按预期工作，因为它们使用的是 TextHello.Greeting 类。如果你想引用另一位开发者的 Greeting 类，则必须将其指定为 NewNamespace.Greeting。

将所有类定义在命名空间中是一种良好的做法，Visual Studio 2010 环境遵循此建议，使用项目名称作为顶级命名空间。.NET Framework 类库也遵循此建议；.NET Framework 中的每个类都位于一个命名空间内。例如，Console 类位于 System 命名空间内。这意味着它的全名实际上是 System.Console。

当然，如果你每次使用类时都必须写出其全名，情况与加上限定符或干脆给类命名为某个全局唯一名称（例如 SystemConsole）而不使用命名空间相比并无改善。幸运的是，你可以在程序中使用 using 指令来解决此问题。如果你回到 Visual Studio 2010 中的 TextHello 程序，并在“代码和文本编辑器”窗口中查看文件 Program.cs，你会注意到文件顶部有以下语句：

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
```

using 语句将命名空间引入作用域。在同一文件中的后续代码中，你不再需要显式地使用对象所属的命名空间来限定对象。所示的四个命名空间包含使用频率非常高的类，因此 Visual Studio 2010 在每次创建新项目时都会自动添加这些 using 语句。你可以在源文件顶部添加更多 using 指令。

以下练习将更深入地演示命名空间的概念。

## 尝试使用全名

- 1. 在显示 Program.cs 文件的“代码和文本编辑器”窗口中，将文件顶部的第一个 using 指令注释掉，如下所示：

```
//using System;
```

- 2. 在“生成”菜单上，单击“生成解决方案”。

生成失败，“错误列表”窗口显示以下错误消息：

The name 'Console' does not exist in the current context.

- 3. 在“错误列表”窗口中，双击错误消息。

导致错误的标识符在 Program.cs 源文件中被突出显示。

- 4. 在“代码和文本编辑器”窗口中，编辑 Main 方法以使用完全限定名称 System.Console。

Main 应如下所示：

```
static void Main(string[] args)
{
    System.Console.WriteLine("Hello World");
}
```

> **注意** 当你键入 System 时，IntelliSense 将显示 System 命名空间中所有项的名称。

- 5. 在“生成”菜单上，单击“生成解决方案”。

这次生成应该会成功。如果不成功，请确保 Main 与前面代码中显示的完全一致，然后再次尝试生成。

- 6. 通过在“调试”菜单上单击“启动但不调试”来运行应用程序，以确保它仍然可以正常工作。

## 命名空间和程序集

using 语句只是将命名空间中的项引入作用域，并使你无需在代码中完全限定类的名称。类被编译到程序集中。程序集是通常具有 .dll 文件扩展名的文件，尽管严格来说，具有 .exe 文件扩展名的可执行程序也是程序集。

一个程序集可以包含许多类。.NET Framework 类库包含的类（例如 System.Console）提供在与 Visual Studio 一起安装在你的计算机上的程序集中。你会发现 .NET Framework 类库包含成千上万个类。如果它们都放在同一个程序集中，该程序集将非常庞大且难以维护。（如果 Microsoft 更新了单个类中的单个方法，则必须将整个类库分发给所有开发者！）

出于此原因，.NET Framework 类库被拆分为若干程序集，按其包含的类所属的功能区域进行划分。例如，有一个“核心”程序集包含所有常用类（例如 System.Console），还有其他程序集包含用于操作数据库、访问 Web 服务、构建图形用户界面等的类。如果你想使用程序集中的某个类，必须向项目添加对该程序集的引用。然后你可以在代码中添加 using 语句，将该程序集中命名空间的项引入作用域。

你应该注意，程序集和命名空间之间不一定存在 1:1 对应关系；单个程序集可以包含多个命名空间的类，单个命名空间可以跨越多个程序集。这一切起初听起来非常令人困惑，但你很快就会习惯。

当你使用 Visual Studio 创建应用程序时，所选模板会自动包含对相应程序集的引用。例如，在 Solution
