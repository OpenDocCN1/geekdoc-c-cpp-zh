

在设计时，数据上下文在 XAML 页面中定义。你可以使用“转到定义”命令（F12 是调用该命令的默认快捷键），Visual Studio 会自动完成数据上下文的复制工作。IntelliSense 与 XAML 配合使用的匹配选项大多与编程语言相同。换句话说，它们支持基于 Pascal 大小写（即每个单词的首字母大写）或基于单词的子字符串匹配（即输入的字符与某个单词匹配）。不过，XAML 还包含模糊匹配的概念。如图 7-16 所示，即使输入的字符 StakPa 与正确元素仅略有接近，元素 StackPanel 仍会被选中。

![](img/4b094f2fedf2a850ca45ab75a3c83389_272_0.png)

### 图 7-16

## IntelliSense 选项

Visual Studio 2017 为 IntelliSense 体验设置了许多默认选项，但如果这些选项不符合你的操作习惯，可以在“选项”对话框中更改其中许多项。其中一些项特定于单独的语言。

### 常规选项

首先要查看的选项位于“环境”部分下的“键盘”组中。Visual Studio 中提供的每个命令在键盘映射列表中都有特定条目（请参阅图 7-17 所示的“选项”对话框，可通过“工具” > “选项”访问）。

![](img/4b094f2fedf2a850ca45ab75a3c83389_273_0.png)

### 图 7-17

你可以重写预定义的键盘快捷方式或添加更多快捷方式。IntelliSense 功能的命令如表 7-1 所示。

### 表 7-1：IntelliSense 命令

| 命令名称 | 默认快捷方式 | 描述 |
|---|---|---|
| Edit.QuickInfo | Ctrl+K, Ctrl+I | 显示所选项的快速信息 |
| Edit.CompleteWord | Ctrl+Space | 尝试完成当前单词。如果只有一个匹配项，则完成它；如果有多个匹配项，则显示供选择的列表 |
| Edit.ToggleCompletionMode | Ctrl+Alt+Space | 在 IntelliSense 的建议模式和完成模式之间切换 |
| Edit.ParameterInfo | Ctrl+Shift+Space | 显示函数参数的信息 |
| Edit.InsertSnippet | Ctrl+K, Ctrl+X | 调用代码片段，从中选择要自动插入代码的片段 |
| Edit.GenerateMethod | Ctrl+K, Ctrl+M | 从存根生成完整方法 |
| Edit.ImplementAbstractClassStubs | None | 生成抽象定义和存根 |
| Edit.ImplementInterfaceStubsExplicitly | None | 生成接口的显式实现 |
| Edit.ImplementInterfaceStubsImplicitly | None | 为定义生成接口的隐式实现 |
| View.QuickActions | Ctrl+. | 在上下文中显示快速（灯泡）信息 |

使用第 3 章“选项和自定义”中讨论的技术，为这些命令中的任何一个添加其他键盘快捷方式。

### 语句完成

你可以控制 IntelliSense 在全局语言范围（请参见图 7-18）或单个语言级别上的工作方式。在“选项”对话框的语言组“常规”选项卡中，你需要更改“语句完成”选项，以控制成员列表的显示方式（如果需要显示的话）。

![](img/4b094f2fedf2a850ca45ab75a3c83389_276_0.png)

### 图 7-18

## C# 特定选项

除了 IntelliSense 的常规 IDE 和语言选项外，某些语言（例如 C#）在其自身的选项集中提供了额外的 IntelliSense 选项卡。如图 7-19 所示，C# 的 IntelliSense 可以进一步自定义，以精确调整 IntelliSense 功能的调用和使用方式。

![](img/4b094f2fedf2a850ca45ab75a3c83389_277_0.png)

### 图 7-19

首先，你可以关闭完成列表，使其不自动显示。一些开发者更喜欢这样做，因为成员列表不会妨碍他们的代码列表。如果不希望自动显示完成列表，而仅在手动调用时显示，则可以选择除正常条目（包括关键字和代码片段快捷方式）之外还要在列表中包含的内容。

## 扩展 IntelliSense

除了 IntelliSense 的基本方面外，Visual Studio 2017 还实现了属于 IntelliSense 功能集的扩展 IDE 功能。这些功能在在线存档的第 8 章“代码片段和重构”和第 42 章“使用 XML 注释的文档”中有详细讨论，但本节对 IntelliSense 中包含的内容进行了快速摘要。

### 代码片段

代码片段是可以自动生成并粘贴到你自己的代码中的代码段，包括关联的引用和 `using` 语句，并标记了可轻松替换的变量短语。要调用“代码片段”对话框，请按 Ctrl+K、Ctrl+X。浏览代码片段文件夹层次结构（如图 7-20 所示），直到找到所需的文件夹。如果你知道代码片段的快捷方式，可以直接输入它并按 Tab，Visual Studio 会调用该代码片段而不显示对话框。在第 8 章“代码片段和重构”中，你将看到代码片段有多么强大。

![](img/4b094f2fedf2a850ca45ab75a3c83389_278_0.png)

### 图 7-20

### XML 注释

XML 注释在在线存档的第 42 章“使用 XML 注释的文档”中有描述，作为为项目和解决方案提供自动化文档的一种方式。不过，在程序代码中使用 XML 注释的另一个优势是，Visual Studio 可以在其 IntelliSense 引擎中使用它，以显示超出普通用户定义类中所见的简单变量类型信息的工具提示和参数信息。

### 添加自定义 IntelliSense

Visual Studio 2017 为多种语言提供不同级别的 IntelliSense 支持。支持范围从语法着色（即语言中的关键字和运算符以不同颜色显示）到足以理解语法和上下文以支持“转到”功能。就本文撰写时而言，以下语言（“主流” .NET 语言除外）仅支持语法着色和自动完成功能：Bat、Clojure、CoffeeScript、CSS、Docker、INI、Jade、Javadoc、JSON、LESS、LUA、Make、Markdown、++、Objective-C、PowerShell、Python、Rust、ShaderLab、SQL 和 YAML。如果你不认识所有这些语言，请欣慰，你并非一个人。

下一级 IntelliSense 支持包括创建代码片段的功能（如第 8 章“代码片段和重构”中所述）。就本文撰写时而言，受支持的语言有：CMake、Go、Groovy、HTML、Java、Javadoc、JavaScript、Lua、Perl、PHP、R、Ruby、Shellscript、Swift 和 XML。请记住，代码片段支持还包括语法着色和自动完成功能。

支持“转到”功能的语言列表要小得多：C++、C#、Go、Java、JavaScript、PHP、TypeScript 和 Visual Basic。

你还可以通过创建格式正确的 XML 文件并将其安装到 Visual Studio 安装目录内的 `Common7\Packages\schemas\xml` 子文件夹中，添加自己的 IntelliSense 架构（通常用于 XML 和 HTML 编辑）。（默认位置为 `C:\Program Files\Microsoft Visual Studio 15.0`。）示例是扩展 XML 编辑器的 IntelliSense 支持，以包含你自己的架构定义。创建此类架构文件超出了本书的范围，但你可以通过在 Visual Studio 中搜索 IntelliSense Schema 在 Internet 上找到架构文件。

## 书签和书签窗口

Visual Studio 2017 中的书签使你可以在代码模块中标记位置，以便日后轻松返回。它们由代码左边距中的指示器表示，如图 7-21 所示。

![](img/4b094f2fedf2a850ca45ab75a3c83389_280_0.png)

### 图 7-21

要在行之间切换书签和非书签状态，请使用快捷方式 Ctrl+K、Ctrl+K。或者，你可以使用“编辑” > “书签” > “切换书签”菜单命令执行相同操作。

> 注意
>
> 请记住，切换的意思就是如此。如果在已设置书签的行上使用此命令，则会删除书签。

图 7-21 显示了设置了两个书签的代码编辑器窗口部分。顶部书签处于正常状态，由深色矩形表示。较低的书签已被禁用，由斜线灰色矩形表示。禁用书签使你可以保留它以供日后使用，同时将其从正常的书签导航功能中排除。

要启用或禁用书签，请使用“编辑” > “书签” > “启用书签”切换菜单命令。使用相同命令重新启用书签。这似乎违反直觉，因为你实际上想要禁用活动书签，但出于某种原因，菜单项不会根据光标上下文进行更新。

除了添加和删除书签的功能外，Visual Studio 还提供了一个书签工具窗口，如图 7-22 所示。你可以按 Ctrl+K、Ctrl+W 或通过“视图” > “书签窗口”菜单项显示此工具窗口。默认情况下，此窗口停靠在 IDE 底部，并与其他工具窗口（例如

