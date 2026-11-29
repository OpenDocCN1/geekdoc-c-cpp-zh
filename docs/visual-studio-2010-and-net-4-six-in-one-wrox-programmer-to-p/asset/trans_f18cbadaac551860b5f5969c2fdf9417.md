

它的第一个版本。当时，使用带有定义良好的 XML 架构的所谓“选项卡定义”文件来描述页面中自定义定义的部分。

Visual Studio 2010 更加注重“开始页”及其自定义。例如，它在页面左下角提供了两个复选框，让你决定是否要显示“开始页”。你可以声明，在加载项目后始终立即关闭该页面。

与其简单地自定义随 Visual Studio 2010 安装的“开始页”，不如定义其他“开始页”并选择要使用的那个。启动“工具 > 选项”对话框，转到“环境”类别下的“启动”选项页，如图 5-25 所示。

![](img/82380937858cf194794c233587bd3c1e_204_0.png)

图 5-25：选择要显示的“开始页”

找到“自定义开始页”组合框，它提供已安装“开始页”的列表，你可以看到，除非添加更多，否则它只包含默认的一个。

新 Visual Studio Shell 的设计者更改了“开始页”的内部实现。现在，“开始页”是一个 WPF Grid 控件；它由 XAML 文件定义。如果要定义自己的“开始页”，只需创建自己的 XAML 文件并为 Visual Studio 2010 部署它即可。

## 创建第一个自定义“开始页”

创建自己的“开始页”需要编写 Visual Studio 扩展并将其与 IDE 集成——这与你在第 4 章中安装 Visual Studio 模板的方式类似。但是，虽然你可以在安装 Visual Studio 后立即创建模板，但“开始页”开发需要 Visual Studio 2010 SDK。

> 第 6 章详细介绍了 Visual Studio SDK，并展示了其应用的几个示例，包括 Visual Studio 包和编辑器扩展。你可以通过 Visual Studio 开发中心 (http://msdn.com/vsx) 下载 Visual Studio 2010 SDK。它大约 12 MB。安装过程简单直接，大约需要两分钟。

Microsoft 创建了一个用于开发“开始页”的 Visual Studio 项目模板。该模板可在在线模板中找到。第一次使用此模板创建项目时，选择“文件 > 新建 > 项目”命令以显示“新建项目”对话框。单击“在线模板”选项卡并选择“Visual Studio 扩展”类别。在此类别中，你可以找到“自定义开始页项目模板”，如图 5-26 所示。

![](img/82380937858cf194794c233587bd3c1e_205_0.png)

图 5-26：查找“自定义开始页项目模板”

将项目命名为 SimpleStartPage。单击“确定”后，Visual Studio 会下载项目模板并开始安装它，要求你确认。确认安装后，项目即创建完成。下次要创建“开始页”时，你会在“已安装模板”选项卡下找到该模板，因此无需再次下载。

按 Ctrl+F5 生成并运行项目（不调试）。启动时，会启动一个新的 Visual Studio 实例（实验实例），它使用默认的“开始页”。转到“工具 > 选项”并选择“环境”类别下的“启动”选项页，如图 5-25 所示。现在，展开“自定义开始页”组合框并选择“已安装扩展 SimpleStartPage”项。单击“确定”后，页面将更改为由 SimpleStartPage 项目实现的新页面，如图 5-27 所示。

![](img/82380937858cf194794c233587bd3c1e_206_0.png)

图 5-27：新的“开始页”

新的“开始页”是默认页面的副本，并在现有选项卡上添加了一个新的信息选项卡 (MyControl)。关闭实验实例，返回项目源代码以查看其结构。

## “开始页”解决方案的结构

开发新的“开始页”时，你可以从头开始创建并使用与默认页面完全不同的内容，或者（这是推荐的方法）将自己的选项卡添加到现有选项卡中。“自定义开始页项目模板”采用第二种方法。

它创建的解决方案包含两个项目。第一个项目 (SimpleStartPage) 包含带有其 XAML 定义的“开始页”以及允许其作为 Visual Studio 扩展部署的所有附件。第二个项目 (SimpleStartPageControl) 定义了一个在“开始页”的 MyControl 选项卡上使用的 WPF 用户控件。图 5-28 显示了整个解决方案结构。

![](img/82380937858cf194794c233587bd3c1e_206_1.png)

图 5-28：“开始页”解决方案结构

表 5-3 总结了解决方案中最重要文件的作用。

### 表 5-3：“开始页”解决方案结构文件

| 文件 | 说明 |
| --- | --- |
| Readme.txt | 此文件包含运行和部署解决方案的简要说明和描述。 |
| source.extension.vsixmanifest | 此文件定义安装扩展期间使用的部署清单信息。 |
| StartPage.bmp | 此文件包含在扩展管理器和 Visual Studio 库中表示扩展的图标。 |
| StartPage.pkgdef | 此文件描述部署期间要合并到注册表中的信息。 |
| StartPage.xaml | 此 XAML 文件定义“开始页”的视觉外观。它是默认“开始页”的副本，添加了一个可自定义的新 MyControl 信息选项卡。 |
| StartPagePreview.png | 此文件包含在扩展管理器和 Visual Studio 库中表示扩展的预览图像。 |
| MyControl.xaml MyControl.xaml.cs | 这些文件位于 `SimpleStartPageControl` 项目中。它们定义表示 MyControl 选项卡的 WPF 用户控件。 |

除这些源文件外，解决方案的两个项目还引用了一些程序集。

表 5-4 总结了它们的角色和描述。

### 表 5-4：“开始页”解决方案结构程序集

| 程序集 | 说明 |
| --- | --- |
| Microsoft.VisualStudio.Shell.10.0 | 此程序集随 Visual Studio 2010 SDK 一起提供。它包含与新 Visual Studio 2010 外壳相关的类型和资源。两个项目都引用此程序集，并使用它来访问与外壳相关的资源（例如，用于绘制 IDE UI 的预定义笔和画笔）。 |
| Microsoft.VisualStudio.Shell.StartPage | 此程序集随 Visual Studio 2010 SDK 一起提供。此处定义的类型和资源用于“开始页”。例如，此程序集包含 `MruListBox` 的定义，用于显示最近使用的项目，或“开始页”中使用的图像资源。 |
| UIAutomationProvider, UIAutomationTypes | 这两个程序集用于创建 UI 自动化提供程序，以便 UI 控件不仅可以通过人机交互访问，还可以通过自动化对象访问。在“自定义开始页”模板生成的默认源代码中，未使用这些程序集。 |

## “开始页”的定义

SimpleStartPage 项目中的 StartPage.xaml 文件定义了“开始页”的核心内容。你可以看到，StartPage.xaml 没有代码隐藏文件，其“生成操作”属性设置为“内容”。原因是 Visual Studio 会在启动时即时加载和解析 XAML 文件，而不是从 SimpleStartPage 程序集加载其二进制表示形式。

当然，这并不意味着你不能为 StartPage.xaml 分配代码，但你必须这样做，使页面使用在外部程序集中实现的一些用户定义控件。你打算使用的代码应放置在这些外部程序集中。该模板遵循此模式；你可以将代码添加到位于 SimpleStartPageControl 程序集中的 MyControl WPF 用户控件类。

在解决方案资源管理器中双击 StartPage.xaml 文件以打开它。如果尚未编译解决方案，XAML 编辑器可能会警告你，它无法在 WPF 设计器中显示页面的预览。生成解决方案后，可以重新加载页面。

首先你可以观察到，页面的样式与你在实时“开始页”中看到的样式不同。造成这种现象的原因是，XAML 文件中的样式引用了 Visual Studio 定义的资源。“开始页”必须在运行中的 Visual Studio 实例上下文中加载，以便可以访问这些样式。

XAML 定义的结构很简单，如清单 5-2 中的摘录所示。

```
LISTING 5-2: StartPage.xaml (Extract)

<Grid
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:spr="clr-namespace:Microsoft.VisualStudio.PlatformUI;
    assembly=Microsoft.VisualStudio.Shell.StartPage"
    xmlns:vs="clr-namespace:Microsoft.VisualStudio.PlatformUI;
    assembly=Microsoft.VisualStudio.Shell.10.0"
    xmlns:vw="clr-namespace:Microsoft.VisualStudio.Shell;
    assembly=Microsoft.VisualStudio.Shell.11.0"
    xmlns:my="clr-namespace:SimpleStartPageControl;
    assembly=SimpleStartPageControl"
    mc:Ignorable="d"
```

