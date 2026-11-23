

## INTRO TO XAML

当使用 ASP.NET Core 创建 Web 应用程序时，除了了解 C# 之外，还需要知道 HTML、CSS 和 JavaScript。创建 Windows 应用时，除了 C# 之外还需要知道 XAML。XAML 不仅用于创建 Windows 应用，还用于 Windows Presentation Foundation (WPF)、Windows Workflow Foundation (WF) 以及使用 Xamarin 的跨平台应用。

任何可以用 XAML 完成的事情，也都可以用 C# 完成。每个 XAML 元素都由一个类表示，因此可以从 C# 访问。为什么需要 XAML？XAML 通常用于描述对象及其属性，并且可以在深层次层次结构中实现。例如，一个 Page 包含一个 Grid 控件，Grid 控件包含一个 StackPanel 和其他控件，而 StackPanel 包含 Button 和 TextBox 控件。XAML 使得描述这样的层次结构以及通过 XML 属性或元素为对象分配属性变得容易。

XAML 允许以声明方式编写代码。而 C# 主要是一种命令式编程语言，XAML 允许声明式定义。使用命令式编程语言（如 C#）时，编译器将 C# for 循环编译为带有中间语言 (IL) 代码的 for 循环。使用声明式编程语言时，你声明式地声明应该做什么，而不是如何去做。

> 注意 C# 不是纯粹的命令式编程语言。使用 LINQ 时，你可以以声明方式编写语法。Entity Framework Core (EF Core) 的 LINQ 提供程序将 LINQ 查询转换为 SQL 语句。这在第 26 章“Entity Framework Core”中介绍。

XAML 是一种 XML 语法，但它定义了对 XML 的若干增强。通过这些增强，XAML 仍然是有效的 XML。这些增强只是具有特殊含义和特殊功能。增强的示例是 XML 属性中的花括号。对于 XML，这仍然只是一个字符串，因此是有效的 XML。对于 XAML，这是一个标记扩展。

在能够高效使用 XAML 之前，你需要了解这种编程语言的一些重要功能。让我们在下一节中进入这些功能的介绍：

- 依赖属性——从外部看，依赖属性看起来像普通属性。但是，它们需要更少的存储空间并实现更改通知。
- 路由事件——从外部看，路由事件看起来像普通 .NET 事件。但是，你可以使用带有 add 和 remove 访问器的自定义事件实现来允许冒泡和隧道。事件可以从外部控件向内部控件隧道，并从内部控件向外部控件冒泡。
- 附加属性——使用附加属性，可以将属性添加到其他控件。例如，按钮控件没有属性可以在 Grid 控件的特定行和列中定位它。使用 XAML 时，它看起来好像有这样的属性。
- 标记扩展——与 XML 元素相比，编写 XAML 属性需要更少的代码。但是，XML 属性只能是字符串；你可以使用 XML 元素编写功能更强大的语法。为了减少需要编写的代码量，标记扩展允许在属性中编写功能强大的语法。

> 注意 .NET 属性在第 3 章“对象和类型”中介绍。事件，包括编写带有 add 和 remove 访问器的自定义事件，在第 8 章“委托、Lambda 表达式和事件”中介绍。XML 的强大功能在附录第 2 章“XML 和 JSON”中介绍，你可以在线找到。

## XAML Standard

WPF、UWP 和 Xamarin 使用（部分仍在使用）不同的 XAML 元素语法。例如，使用 WPF 和 UWP 时，Button 具有 Content 属性，而 Xamarin 的 Button 具有 Text 属性。使用 WPF 和 UWP 时，可以使用 StackPanel 来排列多个元素。Xamarin 中类似的控件是 StackLayout。

为了更轻松地在不同 UI 技术栈之间切换，定义了 XAML Standard。有关标准的实际状态，请参见 https://github.com/Microsoft/xaml-standard/。

## Mapping Elements to Classes

每个 XAML 元素背后都有一个带有属性、方法和事件的类。如前所述，你可以使用 C# 代码或使用 XAML 来创建 UI 元素。让我们看一个示例。使用以下代码片段，定义了一个包含 Button 控件的 StackPanel。使用 XML 属性，Button 被分配了 Content 属性和 Click 事件。Content 属性仅包含一个简单字符串，而 Click 事件引用 OnButtonClick 方法的地址。XAML 属性 x:Name 用于为 Button 控件声明一个名称，该名称既可以从 XAML 也可以从 C# 代码隐藏文件（代码文件 XAMLIntro/MainPage.xaml）中使用。

```xml
<StackPanel x:Name="stackPanel1">
    <Button Content="Click Me!" x:Name="button1" Click="OnButtonClick" />
    <!-- ... -->
</StackPanel>
```

在页面顶部，你可以看到带有 XML 属性 x:Class 的 Page 元素。这定义了 XAML 编译器生成部分代码的类的名称。使用 Visual Studio 中的代码隐藏文件，你可以看到可以修改的这部分类（代码文件 XAMLIntro/MainPage.xaml）：

```xml
<Page
    x:Class="XAMLIntro.MainPage"
    ... >
```

代码隐藏文件包含 MainPage 类的一部分（XAML 编译器未生成的部分）。在构造函数中，调用 InitializeComponent 方法。InitializeComponent 的实现由 XAML 编译器创建。此方法加载 XAML 文件并将其转换为由 XAML 文件中的根元素指定的对象。OnButtonClick 方法是之前在 XAML 代码中创建的 Button 的 Click 事件的处理程序。该实现只是打开一个 MessageDialog（代码文件 XAMLIntro/MainPage.xaml.cs）：

```csharp
public sealed partial class MainPage : Page
{
    public MainPage()
    {
        this.InitializeComponent();
    }

    private async void OnButtonClick(object sender, RoutedEventArgs e)
    {
        await new MessageDialog("button 1 clicked").ShowAsync();
    }
}
```

现在让我们从 C# 代码创建 Button 类的新对象，并将其添加到现有 StackPanel 中。在以下代码片段中，mainPage 的构造函数已修改为创建一个新 Button，设置 Content 属性，并将 Lambda 表达式分配给 Click 事件。最后，新创建的按钮被添加到 StackPanel 的 Children 中（代码文件 XAMLIntro/MainPage.xaml.cs）：

```csharp
public MainPage()
{
    this.InitializeComponent();
}
```

```csharp
var button2 = new Button
{
    Content = "created dynamically"
};
button2.Click += async (sender, e) =>
{
    await new MessageDialog("button 2 clicked").ShowAsync();
    stackPanel1.Children.Add(button2);
};
```

如你所见，XAML 只是处理对象、属性和事件的另一种方式。下一节将展示 XAML 在用户界面方面的优势。

## Using Custom .NET Classes with XAML

要在 XAML 代码中使用自定义 .NET 类，可以使用简单的 POCO 类，对类定义没有特殊要求。你只需将 .NET 命名空间添加到 XAML 声明中。为了演示此功能，此处定义了一个带有 FirstName 和 LastName 属性的简单 Person 类（代码文件 DataLib/Person.cs）：

```csharp
public class Person
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public override string ToString() => $"{FirstName} {LastName}";
}
```

在 XAML 中，定义了一个名为 datalib 的 XML 命名空间别名，它映射到程序集 DataLib 中的 .NET 命名空间 DataLib。有了这个别名，现在可以通过将别名用作元素前缀来使用此命名空间中的所有类。

在 XAML 代码中，你添加一个包含 Person 类型项的 ListBox。使用 XAML 属性，你设置 FirstName 和 LastName 属性的值。当你运行应用程序时，ToString 方法的输出将显示在 ListBox 中（代码文件 XAMLIntro/MainPage.xaml）：

```xml
<Page x:Class="XAMLIntro.MainPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:XAMLIntro"
    xmlns:datalib="using:DataLib"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d">
    <StackPanel x:Name="stackPanel1">
        <Button Content="Click Me!" x:Name="button1" Click="OnButtonClick" />
        <ListBox>
            <datalib:Person FirstName="Stephanie" LastName="Nagel" />
            <datalib:Person FirstName="Mathias" LastName="Nagel" />
            <datalib:Person FirstName="Katharina" LastName="Nagel" />
        </ListBox>
    </StackPanel>
</Page>
```

> 注意 WPF 和 Xamarin 在别名声明中使用 clr-namespace 而不是 using。原因是 UWP 的 XAML 既不是基于 .NET 也不受 .NET 限制。你也可以将原生 C++ 与 XAML 一起使用，因此 clr（公共语言运行时）可能不是一个合适的选择。

