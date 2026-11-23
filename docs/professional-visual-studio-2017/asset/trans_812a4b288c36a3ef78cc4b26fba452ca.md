
输入命令时，此文件会被更新，当你关闭项目时，文件会被保存。这样做，下次打开项目时，你的命令历史记录即可使用。

- projectname.rproj：项目的基本设置文件。可以手动编辑此文件，以更改版本号、保存项目时工作区和命令历史记录的处理方式，以及与编辑器窗口中代码格式化相关的其他一些设置。图 29-3 显示了创建 R 项目时的默认设置。

![](img/4b094f2fedf2a850ca45ab75a3c83389_870_0.png)

### 图 29-3

- script.R：一个空文件，等待你将 R 脚本放入其中。

与 Visual Studio 中的许多开发工作不同，使用 R 的起点不是解决方案资源管理器。相反，它从 R 交互窗口开始（参见图 29-4）。

```
Platform: x86_64-w64-mingw32/x64 (64-bit)

R is free software and comes with ABSOLUTELY NO WARRANTY.
You are free to redistribute it under certain conditions.
Type 'license()' or 'licence()' for distribution details.

R is a collaborative project with many contributors.
Type 'contributors()' for more information and
'citation()' on how to cite R or R packages in publications.

Type 'demo()' for some demos, 'help()' for on-line help, or
'help.start()' for an HTML browser interface to help.
Type 'q()' to quit R.

Microsoft R Open 3.3.2
The enhanced R distribution from Microsoft
Microsoft packages Copyright (C) 2016 Microsoft

Loading Microsoft R Client packages, version 3.3.2.0033.
Microsoft R Client limits some functions to available memory.
See: https://msdn.microsoft.com/en-us/microsoft-r-client-windows for information
about additional features.

Type 'readme()' for release notes, privacy() for privacy policy, or
'RevoLicense()' for licensing information.

Using the Intel MKL for parallel mathematical computing (using 2 cores).
Default CRAN mirror snapshot taken on 2016-11-01.
See: https://mran.microsoft.com/.
>
```

### 图 29-4

使用 Ctrl+2 或通过 R 工具 > 窗口 > 交互 菜单选项激活 R 交互窗口。
此窗口称为 REPL（读取-求值-打印循环）。你在窗口中输入命令，每个命令都会被求值，结果打印到窗口中。命令是累积的，因此如果你使用一个命令创建函数，该函数将可用于后续命令。
对于 C#/VB.NET 开发人员来说，R 的语法可能看起来有点奇怪。

这是因为 R 是一门函数式编程语言。在该语言中，你所做的大多数事情都是通过调用函数来完成的。为了演示，同时展示 Visual Studio 的 R 工具提供的一些功能，我们将创建一个典型的 Hello World 应用程序。

开始之前，在解决方案资源管理器中双击 script.R 文件。这将打开 R 脚本的编辑器。输入以下代码行：

```
say_hello <- function(name, extra) {
    print(paste("Hello ", name, "!", sep = ""))
}
```

此代码创建一个函数并将其分配给 say_hello。在这段简短的代码片段中，有几点需要注意。首先，<- 是赋值运算符。如果你习惯使用 C# 或 Visual Basic，这通常是等号。R 编辑器窗口也足够智能，能识别你的手指可能会不加思考地输入 =。它会自动将你的 = 转换为 <-。

代码片段的其余部分相对简单直接。print 函数用于将输出发送到当前窗口。paste 函数用于连接字符串。你可以看到，不仅允许位置参数，还允许命名参数。sep 参数允许你定义传递给 paste 的每个参数之间出现的字符。

代码编写完成后，需要执行它。这涉及将代码移动到 R 交互窗口。虽然你可以剪切并粘贴代码，但编辑器窗口提供了一种更快的方法。在窗口中选中所有三行，然后使用 Ctrl+Enter。这会将代码复制到交互窗口并执行。

代码执行完成后，say_hello 函数即可供你使用。它可通过脚本编辑器中的 IntelliSense（参见图 29-5）或在交互窗口中使用。

![](img/4b094f2fedf2a850ca45ab75a3c83389_873_0.png)

### 图 29-5

要调用该函数，请在交互窗口中输入以下内容：

```
say_hello("gentle reader")
```

结果如图 29-6 所示。

![](img/4b094f2fedf2a850ca45ab75a3c83389_873_1.png)

### 图 29-6

## 调试 R 脚本

Visual Studio 的 R 工具提供了你期望从 Visual Studio 开发语言中获得的许多功能。通过与编辑器窗口和交互窗口的交互，你已经看到了语法着色和 IntelliSense 支持。你也可以通过 Visual Studio 调试 R 应用程序。首先，转到 script.R 编辑器窗口并选择 `paste` 函数。按 F9 功能键在此位置插入断点。这会在此行上设置断点，但你可以使用 Visual Studio 中可用的任何其他技术设置断点。此外，你可以在断点上设置条件或操作。

配置好断点后，以调试模式启动脚本是一个两步过程。首先，你需要附加调试器。单击交互窗口顶部的“附加调试器”按钮（如图 29-6 所示）。这将初始化脚本的调试过程。

接下来，你需要将脚本标记为调试。在编辑器窗口中右键单击，并从上下文菜单中选择“源 R 脚本”。这会导致在交互窗口中执行 `debug_source` 命令。你将在交互窗口中看到类似以下代码的内容（其中会包含你自己的 `script.R` 文件路径）：

```
rtvs:::debug_source("C:/Users/bruce/Source/Repos/Professional Visual Studio 2017/Chapter 29/R Sample Project/script.R", encoding = "Windows-1252")
```

此命令会标记脚本中找到的每个函数以供调试。对脚本进行源处理后，你可以执行 `say_hello` 命令。函数将像之前一样执行，但断点会被命中，如图 29-7 所示。

![](img/4b094f2fedf2a850ca45ab75a3c83389_875_0.png)

### 图 29-7

Visual Studio 的 R 工具包含许多你期望的调试功能，例如显示当前值的工具提示。你可以在图 29-7 中看到一个示例，其中显示了 name 的当前值。即使传递到方法中的值是一组数据，情况也是如此。在交互窗口中执行以下命令：

```
say_hello("gentle reader", mtcars)
```

mtcars 变量是一个内置数据集。它包含 1974 年《Motor Trend》杂志关于燃油消耗以及 30 多辆汽车的许多其他属性的数据。执行命令时，你会再次命中之前定义的断点。当你将鼠标悬停在 extra 参数上时，结果如图 29-8 所示。

![](img/4b094f2fedf2a850ca45ab75a3c83389_875_1.png)

### 图 29-8

工具提示不是调试 R 脚本时探索变量的唯一方法。你可以使用 Ctrl+8 或 R 工具 > 窗口 > 变量资源管理器 菜单选项打开变量资源管理器。在断点处，你应该会看到图 29-9 所示的窗口。

![](img/4b094f2fedf2a850ca45ab75a3c83389_876_0.png)

### 图 29-9

对于简单变量，你可以查看当前值。对于更复杂的变量（如数据集），你可以展开并查看值和对象的层次结构。但是，数据集还公开了两种查看数据的其他方法。当你单击 `extra` 行最右侧的图标时，它会打开 Excel 并将数据加载到电子表格中。另一个选项是单击放大镜图标，在单独的窗口中显示详细信息，如图 29-10 所示。
