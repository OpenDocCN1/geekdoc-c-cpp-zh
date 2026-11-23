
XAML 文件以类似于 Web Forms 的方式包含代码隐藏文件。XML 用于声明按钮和图表等图形组件以及名称和类型等重要属性。

检查上一节中创建的 MainPage.xaml 的 XAML 可发现：

```
<UserControl x:Class="SilverlightAppTest.MainPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d"
    d:DesignHeight="640"
    d:DesignWidth="480">
    <Grid x:Name="LayoutRoot">
        <Button Content="Button"
            Height="23"
            HorizontalAlignment="Left"
            Margin="14,14,0,0"
            Name="button1"
            VerticalAlignment="Top"
            Width="75" />
    </Grid>
</UserControl>
```

此用户控件的 XAML 包含几个需要添加的命名空间，以支持其他控件和库。UserControl 元素是根 XAML 文档元素，包含所有其他元素。Grid 元素具有一个值为 LayoutRoot 的 name 属性，该属性在本章后面的示例中用于向 F# 传递 UI 句柄。网格内是上一节中添加的按钮。按钮包含用于描述其大小和位置的属性，但最重要的是有一个 name 属性，该属性在 F# 内用于获取对该组件的句柄以注册 Click 等事件。

在基本 Silverlight 生成环境准备就绪后，可以轻松开始构建 F# Silverlight 库，并立即获取反馈以验证 Silverlight 库在 Silverlight CLR 中是否正常运行。

## F# Silverlight 库

F# Silverlight 库与 F# 库类似，区别在于生成脚本面向 Silverlight CLR，后者比完整的 .NET CLR 有更多限制。由于面向 Silverlight CLR，此项目不能被其他非 Silverlight 项目引用。

库项目可以包含 Silverlight 事件处理代码、应用程序逻辑、对主机服务器的服务调用以及所有 Silverlight 应用程序代码。也可以完全在 F# 中构建整个 Silverlight UI，但由于 Silverlight 利用 XAML 进行演示分离，以启用 Microsoft Expression 等设计器工具（使独立团队能够并行进行图形设计和开发），因此最好尽量通过在 XML 中声明性地实现 UI 来避免编写 UI 代码。

要验证 F# Silverlight 库是否已正确连接并在浏览器中执行，请在项目模板提供的 Module1.fs 中创建一个简单的 HelloWorld 函数，并从 Silverlight 应用程序调用该函数。

```
module Module1

let HelloFromFSharp =
    "hello from F# at " + System.DateTime.Now.ToString()
```

从 Silverlight 应用程序项目引用 Silverlight 库，并向按钮添加事件处理程序。可以通过在 Visual Studio 2010 的设计器曲面上双击添加的按钮，并将以下代码行添加到设计器生成的事件处理程序中来完成此操作：

```
button1.Content = Module1.HelloFromFSharp;
```

对于 Visual Studio 2008，请通过向 Button 元素添加以下属性和值，在 XAML 中使用 XML 连接事件处理程序：

```
Click="button1_Click"
```

然后在 MainPage 的代码隐藏中，添加一个 C# 方法来处理该事件：

```
private void button1_Click(object sender, RoutedEventArgs e)
{
    button1.Content = Module1.HelloFromFSharp;
}
```

要将事件处理程序移至 F#，请传递 XAML 树中的根对象（例如 UserControl）并查找要注册事件的控件，如稍后在 WireUpEvents 函数中所示。有了对控件的引用后，可以使用 F# 如下添加事件处理程序：

```
control.EventName.Add [fun _] ->
    // event handler code here
```

UserControl 以及 Silverlight 中所有继承自 System.Windows.FrameworkElement 的控件都包含一个名为 FindName 的有用方法，用于按名称查找控件。需要向所需的控件类型进行向下转换：

```
let button1 : Button = downcast container.FindName("button1")
```

通过查找控件并添加事件处理程序来连接控件。

```
static member WireUpEvents (container:UserControl) =
    let button1 : Button = downcast container.FindName("button1")
    button1.Click.Add(fun _) ->
        button1.Content <- Module1.HelloFromFSharp
```

现在，Silverlight 应用程序中的 C# 代码可以在 InitializeComponent 之后，向 MainPage 部分类构造函数添加一行代码：

```
public MainPage()
{
    InitializeComponent();
    SilverlightEvents.WireUpEvents(this.LayoutRoot);
}
```

SilverlightEvents.fs 文件的完整源代码包含一个命名空间和一个 open 语句，用于限定 Silverlight 控件：

```
namespace FSharpPro

open System.Windows.Controls

type SilverlightEvents() =
    static member WireUpEvents (container:UserControl) =
        let button1 : Button =
            downcast container.FindName("button1")

        button1.Click.Add(fun() ->
            button1.Content <- Module1.HelloFromFSharp
        )
```

## 对 F# Silverlight 库进行单元测试

上一节介绍了如何使用 C# 模板构建 Silverlight 应用程序，以测试 Silverlight 库。良好的单元测试应排除依赖项，仅关注单个功能单元。不幸的是，由于 Silverlight 库编译为仅可由 Silverlight 应用程序引用的 DLL（.NET 程序集），因此仅从测试项目引用此项目无法生成。在不使用 Silverlight 应用程序的情况下测试 F# Silverlight 库的一种技术是创建常规 F# 库，并在项目中为 Silverlight 库中的每个 F# 源文件放置一个文件链接。此新项目包含所有源代码，但设置为针对常规 CLR 进行编译。可以引用新库来生成和运行其他测试项目，并使用任何 .NET 测试库（包括 NUnit 或 Visual Studio Team Test）。

Silverlight 工具包包含用于 Silverlight 项目的 C# 和 VB 单元测试模板。这些模板也可用于测试 F# Silverlight 库。

## Silverlight 工具包

要使用下文描述的图表控件，请从位于 http://www.codeplex.com/Silverlight 的 CodePlex 下载并安装 Silverlight 工具包。

工具包有两个版本：一个适用于 Silverlight 3，一个适用于 Silverlight 4。如有需要，请下载适当的一个或两个并安装。

Silverlight 工具包提供一整套丰富的控件，包括 DatePicker、TabControl 和 TreeView 等成熟组件。它还包括数据可视化控件，用于创建散点图、饼图、气泡图、柱状图和折线图。

如前所述，该工具包还包含用于 C# 和 VB 的 Silverlight 单元测试应用程序项目模板。

## 折线图和区域图

折线图非常易于使用。只需在 XAML 画布上放置一个图表，然后向其添加 LineSeries。要创建区域图，只需使用 AreaSeries 代替 LineSeries。LineSeries 可以使用 XAML 声明，在设计时从静态资源加载，或在运行时以编程方式创建。有关折线图的示例，请参见图 22-3。

![](img/1a8325e3442402ea66a50047eacf6e46_356_0.png)

图 22-3

要将图表添加到用户控件，请向 UserControl 元素添加 XML 命名空间。

```
xmlns:chartingToolkit="clr-namespace:System.Windows.Controls.DataVisualization.Charting;assembly=System.Windows.Controls.DataVisualization.Toolkit"
```

然后将 Chart 元素添加到 Grid 元素的内容中。

```
<chartingToolkit:Chart
    Title="Chart Title"
    Name="chart1"
    Margin="12, 41,12, 0"
    Height="274">
    </chartingToolkit:Chart>
```

XAML 用于通过将点集合放置在 Chart 元素内来声明性地添加折线系列。Visual Studio 2010 会在设计器中自动显示图表（请参见图 22-4）。

```
<chartingToolkit:LineSeries
    DependentValuePath="Y"
    IndependentValuePath="X"
    <chartingToolkit:LineSeries.ItemsSource>
    <PointCollection>
    <Point>0,15</Point>
    <Point>35, 5</Point>
    <Point>60, 3</Point>
    <Point>85, 15</Point>
    <Point>100,50</Point>
    </PointCollection>
    </chartingToolkit:LineSeries.ItemsSource>
    </chartingToolkit:LineSeries>
```

## 设计器工具

Visual Studio 2010 包含一个内置设计器，用于启用 Silverlight XAML 的 WYSIWYG（所见即所得）设计。（请参见图 22-5。）这允许调整背景
