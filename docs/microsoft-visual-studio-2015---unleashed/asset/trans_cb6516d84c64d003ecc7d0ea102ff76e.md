

## 对象模型版本

自动化对象模型实际上定义在四个不同的、互补的主互操作程序集（PIA）中：EnvDTE、EnvDTE80、EnvDTE90 和 EnvDTE100。EnvDTE 是随 Visual Studio .NET 2003 分发的原始自动化程序集。EnvDTE80 是随 Visual Studio 2005 分发的库。EnvDTE90 随 Visual Studio 2008 分发。（还有另一个程序集，EnvDTE90a 随 Visual Studio 2008 Service Pack 1 安装。）最后，EnvDTE100 首次出现于 Visual Studio 2010。每个版本的 Visual Studio 都随附累积的库集。从 Visual Studio 2012 开始，未引入新版本的互操作程序集。Visual Studio 2012 及更高版本随附所有四个 PIA。

多个程序集的原因很简单：它们有助于在新功能需求与保持向后兼容性的需求之间取得平衡。例如，在 Visual Studio 2008 中，微软面临一个常见的设计决策：是替换或升级随 Visual Studio 2005 分发的先前程序集（EnvDTE80），并冒引入与当前宏和加载项不兼容的风险；还是分发一个新程序集，以便在需要新功能时使用。（现有代码仍会面向先前的、未更改的库。）

选择了后一种路径；因此，EnvDTE100（100 表示版本 10.0）包含新于 Visual Studio 2010 的自动化类型和成员，而 EnvDTE90（适用于 Visual Studio 2008）和 EnvDTE80（适用于 Visual Studio 2005）提供基础级别的功能和向后兼容性。

在 EnvDTE100 程序集中，你会发现取代其 EnvDTE90 程序集中前身的类型。EnvDTE90 中取代在 EnvDTE80 中实现的类型的情况也是如此，一直追溯到原始 EnvDTE 程序集。在这些情况下，类型名称后面追加了一个数字以表示修订版本。因此，我们有 `DTE` 和 `DTE2`；`Solution`、`Solution2` 和 `Solution3`；等等。

表 14.1 并列列出了 EnvDTE 库中实现的一些最重要的类型。此类型列表不完整，仅供参考。然而，此表对于识别新自动化程序集中的一些新类型很有用；在下一节中，我们将看到这些类型如何组织成广泛的 Visual Studio 自动化类别，以及它们如何映射到物理 IDE 构造。

| 类型 | 说明 |
| :--- | :--- |
| AddIn | 表示 Visual Studio 加载项。 |
| Breakpoint, Breakpoint2 | 表示调试器断点。 |
| BuildDependencies | 对于所选项目，表示 `BuildDependency` 对象的集合。 |
| BuildDependency | 对于所选项目，表示其为成功生成所依赖的项目。 |
| BuildEvents | 公开与解决方案生成相关的事件列表。 |
| Command | 表示 IDE 中的命令操作。 |
| Commands, Commands2 | 表示 IDE 中支持的所有命令的集合。 |
| CommandWindow | 表示命令窗口。 |
| Configuration | 表示项目的配置属性。 |
| Debugger, Debugger2, Debugger3, Debugger4, Debugger5 | 表示 Visual Studio 调试器。 |
| DebuggerEvents | 公开来自调试器的事件。 |
| Document | 表示 IDE 中打开的文档。 |
| Documents | 表示 IDE 中所有打开文档的集合。 |
| DTE | 表示 IDE；这是自动化对象模型的顶级根对象。 |
| EditPoint | 表示文档内的文本操作点。 |
| Events | 公开所有自动化事件。 |
| ExceptionGroups | 表示 Visual Studio 支持的异常分组类别。 |
| Find | 表示 IDE 中文本搜索的查找功能。 |
| HTMLWindow, HTMLWindow3 | 表示 HTML 文档窗口。 |
| OutputWindow | 表示“输出”窗口。 |
| Program, (Process2) | 表示在 IDE 中运行的程序；用于检查程序内的进程和线程。EnvDTE80 功能由 Process2 对象提供。 |
| Project | 表示在 IDE 中加载的项目。 |
| ProjectItem | 表示给定项目中包含的项。 |
| ProjectItems | 表示项目中包含的所有项的集合。 |
| Property | 表示对象的通用属性。（这可以在自动化库中的各种对象上使用。） |
| SelectedItem | 表示当前在 IDE 中选定的项目或项目项。 |
| Solution, Solution2, Solution3, Solution4 | 表示当前在 Visual Studio 中加载的解决方案。 |
| SourceControl, SourceControl2 | 表示 Visual Studio 中的源代码控制系统。 |
| TaskItem | 表示“任务列表”窗口中的一项。 |
| TaskItems, TaskItems2 | 表示“任务列表”窗口中所有项的集合。 |
| TaskList | 表示“任务列表”窗口。 |
| Template | 表示 Visual Studio 模板。 |
| TextDocument | 表示在 IDE 中打开的文本文件。 |
| TextPane, TextPane2 | 表示打开的文本编辑器窗口中的窗格。 |
| TextWindow | 表示文本窗口。 |
| ToolBox | 表示“工具箱”窗口。 |
| ToolBoxItem, ToolBoxItem2 | 表示“工具箱”窗口中的一项。 |
| ToolBoxTab, ToolboxTab2, ToolboxTab3 | 表示“工具箱”窗口上的项选项卡。 |
| Window, Window2 | 表示 IDE 中的任何窗口。 |
| Windows, Windows2 | 表示 IDE 中所有窗口的集合。 |

表 14.1 自动化类型部分列表

## 自动化类别

由于任何使用 Visual Studio 的自动化工作都始于对象模型，你应首先了解它如何映射到 IDE 构造，并确定其公开的确切功能。通常，你可以将对象模型类视为组织成直接涉及这些 IDE 概念的类别：

- 解决方案和项目
- 窗口和命令栏（工具栏和菜单栏）
- 文档
- 命令
- 调试器
- 事件

这些类别中的每个对象都涉及 IDE 的不同部分，访问每个对象通常通过根级别 DTE2 对象进行。

## DTE/DTE2 根对象

DTE/DTE2 对象代表 API 树的顶端。你可以将其视为代表 Visual Studio 本身，其下的对象映射到 IDE 的各个组成部分。

如前所述，DTE2 是此对象的最新版本，而 DTE 提供与早期版本的兼容性。在本章中，除非我们需要特别区分它们的功能，否则我们将 DTE 和 DTE2 对象统称为 DTE。

DTE 属性用于获取对特定 IDE 对象（或对象集合）的引用。对象上的方法用于在 IDE 中执行命令、启动向导或关闭 IDE。

表 14.2 显示了在 DTE2 对象上定义的主要属性和方法；它们已按前一节列出的六个对象类别进行组织。

| 类别 | 属性 | 说明 |
|---|---|---|
| 命令 | Commands | 返回 `Command` 对象的集合；通常，命令是可以在 IDE 中执行的操作，例如打开或保存文件。 |
| 调试器 | Debugger | 返回 `Debugger` 对象。 |
| 文档 | ActiveDocument | 返回表示当前活动文档的 `Document` 对象。 |
| 文档 | Documents | 返回表示所有打开文档的 `Document` 对象集合。 |
| 事件通知 | Events | 返回用于处理事件通知的 `Events` 对象。 |
| 解决方案和项目 | ActiveSolutionProjects | 返回表示在解决方案资源管理器中当前选定的项目的 `Project` 对象集合。 |
| 解决方案和项目 | Solution | 返回当前加载解决方案的 `Solution` 对象。 |
| 窗口和命令栏 | ActiveWindow | 返回表示 IDE 中当前具有焦点的窗口的 `Window` 对象。 |
| 窗口和命令栏 | CommandBars | 返回表示所有工具栏和菜单栏的 `CommandBar` 对象集合。 |
| 窗口和命令栏 | MainWindow | 返回表示 IDE 窗口本身的 `Window` 对象。 |
| 窗口和命令栏 | StatusBar | 返回表示 Visual Studio 状态栏的 `StatusBar` 对象。 |
| 窗口和命令栏 | ToolWindows | 返回一个 `ToolWindows` 实例，该实例反过来提供对几个最突出的工具窗口的访问：命令窗口、错误列表、输出窗口、解决方案资源管理器、任务列表和工具箱。 |
| 窗口和命令栏 | WindowConfigurations | 返回 `WindowConfiguration` 对象的集合；这些对象表示 Visual Studio 使用的各种窗口布局。 |
| 类别 | 方法 | 说明 |
| 命令 | ExecuteCommand | 执行环境命令。 |
| — | LaunchWizard | 使用给定参数启动标识的向导。 |
| — | Quit | 关闭 Visual Studio。 |

表 14.2 用于 IDE 访问的 DTE2 属性和方法

总之，DTE 对象是一个用于直接与某些 IDE 组件交互并通过其属性集合提供对 API 更深层访问的工具。如果在 API 中向下移动一级，你会发现构成自动化基石的主要对象。

## 解决方案和项目对象

`Solution` 对象表示当前加载的解决方案。解决方案中的各个项目可通过 `Solution.Projects` 集合中返回的 `Project` 对象获取。项目中的项可通过 `Project.ProjectItems` 集合以类似方式访问。

