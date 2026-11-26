

```
<SharePoint:DelegateControl ControlId="GlobalSiteLink2" Id="GlobalDelegate2"
    Scope="Farm" runat="server" />
<spn>
    <span class="q4-dev-dashboard">
        <SharePoint:DeveloperDashboardLauncher
            Id="DeveloperDashboardLauncher"
            NavigateUrl="javascript:ToggleDeveloperDashboard() "
            runat="server"
            ImageUrl="_layouts/images/fgimg.png"
            Text="<%$Resources:wss,multipages_launchdevdasht_text%>"
            OffsetX="0"
            OffsetY="222"
            Height="16"
            Width="16" />
    </span>
</spn>
</SharePoint:SPRibbonPeripheralContent>
</SharePoint:SPRibbon>
</div>
```

你可以对功能区进行多种更改，为用户启用更多功能。你可能希望对功能区进行的主要更改是其在页面上的位置。在开箱即用的母版页中，功能区固定在浏览器窗口顶部，滚动内容时不会移动。你可以通过拆分功能区代码中的各个控件，并确定希望它们如何显示和运行来进行更改。

## 用于处理 SharePoint 母版页的工具

你可以用多种方式处理 SharePoint Server 2010 母版页，并应使用你最熟悉的工具。用于使用 SharePoint 自定义母版页的首选软件程序是 SharePoint Designer 或 Visual Studio。选择哪一个由你决定。本节将探讨在 SharePoint 2010 母版页上使用这两种工具的主要区别，以及如何同时使用这两种工具来部署你的解决方案。

### SharePoint Designer

SharePoint Designer 2010 是许多人用于处理母版页以进行自定义的程序。使用此软件，你将获得用于处理 SharePoint Server 2010 的附加功能。这些功能允许你选择最适合你知识水平和舒适度的工作方法。

在此软件中，你可以使用即所见即所得 (WYSIWYG) 方法来处理 SharePoint 母版页。对 SharePoint 母版页进行可视化编辑，使不熟悉 .NET 母版页代码构造的人也能成功编辑其网站。

与许多 Web 编辑软件程序一样，使用 SharePoint Designer 2010 时，你也可以从三种不同的视图选项中进行选择：代码、设计或拆分视图。这些选项允许你自定义 SharePoint 2010 编辑体验。在图 4-10 中，你可以看到母版页在 SharePoint Designer 2010 中以拆分视图编辑模式打开。

![](img/39df14430831d855c0b5afca90612649_115_0.png)

### 图 4-10

使用 SharePoint Designer 2010 编辑 SharePoint Server 2010 母版页时，界面中提供其他内置增强功能。你可以更轻松地处理 SharePoint Server 2010 原生的内容占位符。SharePoint Designer 2010 中的工具栏和对话框旨在为你提供一个易于自定义母版页的环境。在图 4-11 中，你可以看到 SharePoint Designer 2010 中用于处理母版页的母版页编辑功能区。

![](img/39df14430831d855c0b5afca90612649_115_1.png)

### 图 4-11

SharePoint Designer 2010 添加了用于处理 SharePoint 2010 文件的增强信息面板。图 4-12 显示了其中一些面板，包括页面的版本历史记录和页面权限；两者都将使管理更改更加容易。

![](img/39df14430831d855c0b5afca90612649_115_2.png)

### 图 4-12

从此窗口，你可以快速查看文件属性以及任何母版页文件的版本。从此页面/面板，你可以编辑文件、返回到以前的版本，甚至查看拥有文件权限的人员。

![](img/39df14430831d855c0b5afca90612649_116_0.png)

### 图 4-13

SharePoint Designer 2010 体验的另一项修改是文件结构窗口的变化。过去，你只能看到 _layouts 目录中的文件结构；现在，你有一个按类别划分的列表，尽管你仍可以使用习惯的传统文件结构。这种新的类别结构使你能够轻松找到所需的文件类型。它还引入了新的“网站资产”文件类型类别。该类别提供了一个易于使用的库结构，用于存储和管理为网站创建的图像文件以及自定义 CSS 文件。

母版页也已明确标识，并现在与 SharePoint 2007 以前视图中的其他 .aspx 文件分开。这使你能够快速轻松地查看 SharePoint 2010 网站上发生了哪些修改和自定义。你可以在图 4-13 中看到 SharePoint Designer 2010 中的新文件结构布局。

### Visual Studio

处理母版页的第二个选项是 Visual Studio 2010。这不是大多数人用于处理母版页的首选工具；它在处理 SharePoint 特定控件方面存在一些挑战。Visual Studio 在处理 SharePoint 母版页文件时的工作方式是仅代码视图。为了使用 Visual Studio 编辑母版页文件，你需要在代码视图中工作，并在“母版页编辑器(默认)”模式下打开文件，以便能够将代码展开和折叠为各个部分。

尽管为编写和修改 SharePoint 2010 母版页的代码添加了 IntelliSense，但你无法在设计视图或拆分视图中查看母版页。这使得在进行更改时查看更改变得更加困难。

尽管对于非开发人员来说，Visual Studio 在处理 SharePoint 2010 母版页方面存在缺点，但它仍然是创建适当解决方案包以将品牌部署到网站的首选工具。

### 解决方案包

将自定义内容部署到 SharePoint 网站时，应使用解决方案包作为实现和部署方法。解决方案包是一组作为功能部署到 SharePoint 服务器的文件。

使用解决方案包的优势主要体现在自定义内容的管理和管理上。将自定义内容作为功能部署，可使此代码被视为托管代码。在过去使用其他版本的 SharePoint 时，你必须将 Visual Studio 与 CodePlex 项目结合使用来构建解决方案包。作为设计师，你通常需要将代码从 SharePoint Designer 移动到 Visual Studio，或将其交给开发人员在 Visual Studio 中打包。

使用 SharePoint Designer 2010 和 Visual Studio 2010，现在已内置轻松创建解决方案包的功能。你也可以在 SharePoint Designer 2010 中构建解决方案包，并将其移动到 Visual Studio 2010 以添加其他功能。

在 SharePoint Designer 中创建解决方案始于在开发环境中使用 SharePoint Designer 2010 创建自定义品牌元素。选择网站，然后使用“另存为模板”选项，如图 4-14 中突出显示所示。

![](img/39df14430831d855c0b5afca90612649_117_0.png)

### 图 4-14

执行此操作后，系统将提示你创建模板名称和描述。通过将网站另存为模板，你将创建一个解决方案包。此解决方案包或 .wsp 文件将保存到网站的“解决方案库”中。一旦解决方案如图 4-15 所示放入库中，你就需要停用该解决方案，并将 .wsp 文件保存到可以从 Visual Studio 2010 访问的位置。

![](img/39df14430831d855c0b5afca90612649_118_0.png)

### 图 4-15

通过从网站的 SharePoint 2010“解决方案库”中保存 .wsp 文件，你可以将此品牌功能移植到 Visual Studio 2010，并在将解决方案部署到 SharePoint Server 2010 实现之前对解决方案进行任何其他更改。要执行这些操作，你首先需要将 SharePoint Designer 2010 创建的解决方案导入 Visual Studio 2010。启动 Visual Studio 2010，并通过选择“新建项目”创建新项目，如图 4-16 所示。

![](img/39df14430831d855c0b5afca90612649_118_1.png)

### 图 4-16

