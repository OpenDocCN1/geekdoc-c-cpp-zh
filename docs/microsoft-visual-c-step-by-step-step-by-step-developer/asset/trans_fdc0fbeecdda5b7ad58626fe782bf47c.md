

注意 您可以在 Microsoft 网站的“启动、恢复和后台任务”页面上找到有关如何管理 UWP 应用生命周期的更多信息，网址为 https://docs.microsoft.com/windows/uwp/launch-resume/。

当您生成新的 UWP 应用时，可以使用 Visual Studio 2022 提供的工具对其进行打包，并将其上传到 Windows 应用商店。其他用户随后可以连接到应用商店，下载您的应用并安装它。您可以为应用收取费用，也可以免费提供。这种分发和部署机制取决于您的应用是否可信且符合 Microsoft 指定的安全策略。

当您将应用上传到 Windows 应用商店时，它会经过多项检查，以验证其不包含恶意代码且符合 UWP 应用的安全要求。这些安全约束决定了您的应用如何访问其安装所在计算机上的资源。例如，默认情况下，UWP 应用无法直接写入文件系统或监听来自网络的传入请求——这两种行为是病毒和其他恶意软件常见的表现。

如果您的应用需要执行受限操作，可以将其指定为 Package.appxmanifest 文件中应用清单数据的功能。此信息记录在应用的元数据中，并向 Microsoft 发出信号，要求其执行额外测试以验证您的应用是否使用这些功能。Package.appxmanifest 文件是一个 XML 文档，但您可以在 Visual Studio 中使用清单设计器对其进行编辑。以下图片显示了一个示例。在此处，正在使用“功能”选项卡来指定应用程序可以执行的受限操作。

![](img/9e8943a8ec32fe260d556824a524bdf0_669_0.png)

在此示例中，应用程序声明其需要：

- 从 Internet 接收传入数据，但不能充当服务器且无法访问本地网络。
- 访问提供设备位置信息的 GPS 信息。
- 读取和写入用户“图片”文件夹中保存的文件。

用户会了解这些要求，并在所有情况下在安装应用后都可以禁用这些设置。应用程序必须检测到这种情况发生，并准备好回退到替代方案或禁用需要这些功能的功能。

> 注意 您可以在 Microsoft 网站的“应用功能声明”页面上找到有关 UWP 应用支持的功能的更多信息，网址为 https://docs.microsoft.com/windows/uwp/packaging/app-capability-declarations。

理论到此为止；让我们开始构建 UWP 应用吧。

## 使用空白应用模板构建通用 Windows 平台应用

构建 UWP 应用的最简单方法是使用 Windows 11 上 Visual Studio 2022 包含的 UWP 应用模板。前面章节中实现的许多基于 GUI 的应用程序都使用了空白应用模板，这是一个很好的起点。

### 创建 Adventure Works 客户应用

- 1. 如果 Visual Studio 2022 未在运行，请启动它，然后选择“创建新项目”。如果 Visual Studio 2022 已打开，在“文件”菜单上，指向“新建”，然后选择“项目”。

- 2. 在“创建新项目”对话框中，将“语言”下拉列表框设置为 **C#**，将“平台”下拉列表框设置为 **Windows**，将“项目类型”下拉列表框设置为 **UWP**。然后选择 **空白应用(通用 Windows)** 模板，并选择 **下一步**。

![](img/9e8943a8ec32fe260d556824a524bdf0_671_0.png)

- 3. 在“配置新项目”对话框中，在“项目名称”字段中键入 **客户**。在“位置”字段中，在您的“文档”文件夹下键入 **Microsoft Press\\VCSBS\\Chapter 25**。然后选择 **创建**。

- 4. 在“新建通用 Windows 项目”对话框中，接受“目标版本”和“最低版本”下拉列表框中的默认值，然后选择 **确定**。

新应用已创建，并显示“概述”页面。此页面包含可用于开始创建、配置和部署 UWP 应用的信息链接。

![](img/9e8943a8ec32fe260d556824a524bdf0_672_0.png)

- 5. 在“解决方案资源管理器”中，双击 **MainPage.xaml**。

“设计视图”窗口将出现并显示一个空白页。您可以从“工具箱”拖动控件以添加应用所需的各种控件，如第 1 章所示。但是，对于此练习，更有教益的是专注于定义窗体布局的 XAML 标记。如果您检查此标记，它应该如下所示：

```
<Page
    x:Class="Customers.MainPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:Customers"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d"
    Background="{ThemeResource ApplicationPageBackgroundThemeBrush}">

    <Grid>

    </Grid>
</Page>
```

窗体以 XAML <Page> 标记开始，以关闭的 </Page> 标记结束。这些标记之间的所有内容都定义了页面的内容。

<Page> 标记的属性包含多个形式为 xmlns:id="..." 的声明。这些是 XAML 命名空间声明，其操作方式类似于 C# using 指令，因为它们将项带入作用域。您可以添加到页面中的许多控件和其他项都定义在这些 XAML 命名空间中，您可以忽略其中的大部分声明。但是，有一个看起来相当奇怪的声明您应该注意：

```
xmlns:local="using:Customers"
```

此声明将 C# 客户命名空间中的项带入作用域。您可以在 XAML 代码中通过将 local 作为前缀来引用此命名空间中的类和其他类型。客户命名空间是为应用中的代码生成的命名空间。

- 6. 在“解决方案资源管理器”中，展开 MainPage.xaml，然后双击 MainPage.xaml.cs 以在“代码和文本编辑器”窗口中显示它。

回想本书前面练习中提到的，这是包含窗体应用逻辑和事件处理程序的 C# 文件。它如下所示（为了节省空间，已省略文件顶部的 using 指令）：

```
// The Blank Page item template is documented at http://go.microsoft.com/fwlink/?LinkId=402352&clcid=0x409
namespace Customers
{
    /// <summary>
    /// An empty page that can be used on its own or navigated to within a Frame.
    /// </summary>
    public sealed partial class MainPage : Page
    {
        public MainPage()
        {
            this.InitializeComponent();
        }
    }
}
```

此文件定义了客户命名空间中的类型。该页面由名为 MainPage 的类实现，并继承自 Page 类。Page 类实现了 UWP 应用中 XAML 页面的默认功能，因此您只需在 MainPage 类中编写定义应用特定逻辑的代码即可。

- 7. 返回“设计视图”窗口中的 MainPage.xaml 文件。如果您查看页面的 XAML 标记，应注意 <Page> 标记包含以下属性：

```
x:Class="Customers.MainPage"
```

此属性将定义页面布局的 XAML 标记与提供页面背后逻辑的 MainPage 类相连接。

这就是简单 UWP 应用的基本管道。当然，使图形应用有价值的在于它向您呈现信息的方式。这并不总是听起来那么简单。设计一个吸引人且易于使用的 GUI 需要并非所有开发人员都具备的专业技能。（我知道，因为我自己就缺乏这些技能。）但是，许多具备这些技能的平面设计师并不是程序员，因此，尽管他们可能能够设计出精彩的用户界面，但可能无法实现使其有用所需的逻辑。幸运的是，Visual Studio 2022 使您能够将用户界面设计与业务逻辑分离，以便平面设计师和开发人员可以合作构建一个外观非常酷且运行良好的应用。开发人员只需专注于应用的基本布局，并让平面设计师提供样式即可。

## 实现可缩放的用户界面

构建 UWP 应用用户界面布局的关键是了解如何使其缩放并适应用户可能运行应用的设备上可用的不同外形规格。在以下练习中，您将探讨如何实现此缩放。

### 为客户应用布局页面

- 1. 打开“设计视图”窗口顶部工具栏左侧的下拉列表框。

下拉列表框使您能够选择设计图面的分辨率和外形规格。还有一对按钮，可用于为支持旋转的设备选择方向（纵向或横向）。（许多平板电脑和其他手持设备支持旋转，但台式机、Xbox、Surface Hub、IoT 设备和 HoloLens 设备不支持。）其目的是使您能够选择不同选项，以快速查看用户界面在不同设备上的显示效果。

![](img/9e8943a8ec32fe260d556824a524bdf0_674_0.png)

