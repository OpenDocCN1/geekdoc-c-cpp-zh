

## MAUI 架构模式

使用 MAUI，您可以直接使用项目模板附带的默认编码模式。但一旦您的应用程序变得更加复杂，您可能就需要开始使用经过验证的架构模式。否则，您的代码将难以维护。

MAUI 支持三种主要的架构模式：Model-View-ViewModel (MVVM)、ReactiveUI (RxUI) 和 Model-View-Update (MVU)。MVVM 是 MAUI 原生支持的模式，因此我们将查看其实现示例。其他两种模式通过第三方库在 MAUI 中启用。但我们仍将对每种模式进行概述。

## Model-View-ViewModel

MVVM 设计模式包含三个主要组件：Model、View 和 ViewModel。

- Model 是表示某些后端数据（如数据库记录）的组件。
- View 表示 UI 的单个页面。
- ViewModel 是持有直接绑定到特定视图中控件的数据的对象。

要展示 MVVM 实现示例，我们将通过执行以下命令创建一个新的 MAUI 项目：

```
dotnet new maui -o MvvmMauiApp
```

然后，我们将 MainPageViewModel.cs 文件放入项目文件夹，并用以下内容填充它：

```
namespace MvvmMauiApp
{
    public class MainPageViewModel
    {
        public int IncrementBy { get; set; } = 1;
    }
}
```

基本上，我们正在构建一个与之前类似逻辑的应用程序。但这次，我们的增量值将位于视图模型中，该模型将直接绑定到 UI 中的控件。为了使其工作，我们需要将 ViewModel 插入到 MainPage 类的构造函数中。然后，我们将此 ViewModel 映射到如下所示的 BindingContext 属性：

```
namespace MvvmMauiApp;
public partial class MainPage : ContentPage
{
    int count = 0;
    public MainPage(MainPageViewModel viewModel)
    {
        BindingContext = viewModel;
        InitializeComponent();
    }
    private void OnCounterClicked(object sender, EventArgs e)
    {
        count += ((MainPageViewModel)BindingContext).IncrementBy;
        if (count == 1)
            CounterBtn.Text = $"Clicked {count} time";
        else
            CounterBtn.Text = $"Clicked {count} times";
    }
    SemanticScreenReader.Announce(CounterBtn.Text);
}
```

现在，我们需要修改 MainPage.xaml 文件内的标记。首先，我们将用以下内容替换开头的 ContentPage 元素：

```
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
xmlns:local="clr-namespace:MvvmMauiApp"
x:Class="MvvmMauiApp.MainPage">
```

```
<ContentPage.BindingContext>
<local:MainPageViewModel />
</ContentPage.BindingContext>
```

在这里，我们指定了将用作 BindingContext 的类型。现在，我们将在 Button 元素标记之前添加以下元素：

```
<Entry
x:Name="IncrementInput"
Text="{Binding IncrementBy}"
HorizontalOptions="Center" />
```

此字段中的文本现在直接绑定到 MainPageViewModel 的 IncrementBy 属性。但是，由于此类现在通过其构造函数注入到 MainPage 中，我们需要在依赖注入容器中注册这两个类。为此，我们将打开 MauiProgram.cs 文件，并在 return builder.Build() 之前添加以下行：

```
builder.Services.AddTransient<MainPage>();
builder.Services.AddTransient<MainPageViewModel>();
```

现在，我们的应用程序功能应与我们创建的第一个应用程序相同。但这次，UI 与后端之间的交互是通过 ViewModel 绑定完成的。

现在，我们将简要了解可以通过第三方框架在 MAUI 应用程序中应用的架构模式。

## 通过第三方框架支持的 MAUI 模式

尽管这些模式在 MAUI 中不是原生可用的，但它们可以让 MAUI 开发人员的生活变得轻松得多。因此，它们仍然值得了解。

## ReactiveUI

ReactiveUI 模式将 MVVM 与响应式编程相结合。因此，如果您作为开发人员之前使用过 MVVM，您会看到许多熟悉的概念，例如 ViewModels 和数据绑定。但是，此模式还添加了许多用于快速高效更新 UI 的技术，因此 UI 会感觉比其他情况更加灵敏。

在 MAUI 上，ReactiveUI 模式可通过安装 ReactiveUI.Maui NuGet 包使用。其 API 文档可通过以下 URL 获取。

```
https://www.reactiveui.net/api/reactiveui.maui/
```

## Model-View-Update

MVU 模式由 Web 开发框架和库（如 React）推广开来。与 ReactiveUI 类似，它非常适合构建响应式用户界面。但是，其结构完全不同。

正如其名称所示，该模式包含三个主要组件：View、Model 和 Update。

View 表示用户界面及其所有数据。因此，它类似于 MVVM 中的 View 和 ViewModel。Model 表示应用程序的当前状态。Update 是一个函数，用于创建应用程序状态（即 Model）的新副本。

在 MAUI 上启用 MVU 的最简单方法是使用 Comet 库，该库由 Clancy.Comet NuGet 包表示。该包的代码仓库可通过以下链接找到。

```
https://github.com/dotnet/Comet
```

现在，我们将介绍在特定平台上运行和发布 MAUI 应用程序的过程。我们将从介绍在 Windows 上构建桌面应用程序的过程开始。

## 使用 MAUI 构建桌面应用程序

MAUI 可在两种桌面操作系统上使用：Mac 和 Windows。您也可以为 Linux 构建 MAUI 应用程序。但这只是一个纯社区支持的功能，未得到 Microsoft 官方支持。现在我们将讨论在 Windows PC 上运行和发布 MAUI 应用程序的过程。

## 准备桌面开发环境

在 Windows 上构建和运行 MAUI 应用程序之前，我们需要开启开发者模式。这可以在设置中找到。或者，如果您尝试从 IDE 运行应用程序，系统会提示您开启开发者模式。图 4.7 演示了此提示在 Visual Studio 中的样子：

![](img/265a42bff2d6586a2228a1507e329219_120_0.png)

**图 4.7：** 在 Windows 上启用开发者模式的提示

现在您的环境已准备好运行 MAUI 应用程序。我们将首先介绍以调试模式运行 MAUI 应用程序。

## 以调试模式运行桌面应用程序

与其他类型的应用程序一样，您应该能够调试 MAUI 代码库并在其中设置断点。为 MAUI 应用程序执行此操作的过程与任何其他应用程序类型相同。

如果您在 Windows 上运行 MAUI 应用程序，Windows 配置文件应默认启用。因此，您可以通过执行 .NET CLI 中的相应命令，或单击 IDE 中的 **运行** 按钮来运行应用程序。

如果我们启动之前创建的 SampleMauiApp 或 MvvmMauiApp 应用程序，我们预期会看到如图 4.8 所示的用户界面：

![](img/265a42bff2d6586a2228a1507e329219_121_0.png)

图 4.8：MAUI 用户界面

如果我们启动 BlazorMauiApp 并导航到 Counter 组件，我们应该期望看到图 4.9 所示的 UI：

![](img/265a42bff2d6586a2228a1507e329219_121_1.png)

图 4.9：Blazor MAUI 应用 UI

这结束了在桌面 PC 上启动 MAUI 应用程序过程的概述。现在，我们将了解如何发布它，以便可以在其他设备上部署。

## 发布桌面应用程序

如果您想将任何 Windows 应用程序部署到任何官方应用商店，或以其他方式在专业环境中分发，您的应用程序需要使用证书进行签名。否则，操作系统会抱怨该应用程序

