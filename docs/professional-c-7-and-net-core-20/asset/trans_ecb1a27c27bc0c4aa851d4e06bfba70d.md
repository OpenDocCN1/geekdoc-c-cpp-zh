

Publish 触发事件。此聚合器实现为单例，以便无需创建实例即可轻松访问（代码文件 Framework/EventAggregator.cs）：

```csharp
public class EventAggregator<TEvent>
    where TEvent : EventArgs
{
    private static EventAggregator<TEvent> s_eventAggregator;

    public static EventAggregator<TEvent> Instance =>
        s_eventAggregator ?? (s_eventAggregator = new EventAggregator<TEvent>());

    private EventAggregator()
    {
    }

    public event Action<object, TEvent> Event;

    public void Publish(object source, TEvent ev) =>
        Event?.Invoke(source, ev);
}
```

NOTE 使用泛型单例类时，创建的不止一个实例；而是为每个使用的泛型参数类型创建一个实例。这对 EventAggregator 没问题，因为不同的事件类型不需要共享某些数据，并且它允许更好的可扩展性。

为了将关于从主窗口到视图模型的导航信息进行传递，需要 NavigationInfoEvent。此事件信息类使用布尔属性来定义是否应使用导航（代码文件 BooksLib/Events/NavigationInfoEvent.cs）：

```csharp
public class NavigationInfoEvent : EventArgs
{
    public bool UseNavigation { get; set; }
}
```

BooksViewModel 现在可以订阅该事件。通过 BooksViewModel 的构造函数，访问静态成员 Instance 以获取 NavigationInfoEvent 类型的单例对象，并将 UseNavigation 属性方法分配给事件信息 e.UseNavigation（代码文件 BooksLib/ViewModels/BooksViewModel.cs）：

```csharp
public BooksViewModel(IItemsService<Book> booksService,
    INavigationService navigationService)
{
    _booksService = booksService ??
        throw new ArgumentNullException(nameof(booksService));
    _navigationService = navigationService ??
        throw new ArgumentNullException(nameof(navigationService));
}

EventAggregator<NavigationInfoEvent>.Instance.Event += (sender, e) =>
{
    UseNavigation = e.UseNavigation;
};//...
```

当主页面大小更改时，会发布该事件。使用 `MainPage` 类，将 `OnSizeChanged` 事件处理程序注册到页面的 `SizeChanged` 事件。在事件处理程序中，可以通过静态 `Instance` 属性以类似于订阅的方式访问 `EventAggregator`，通过调用 `Publish` 方法，该方法传递一个 `NavigationInfoEvent` 对象。`NavigationInfoEvent` 对象根据窗口大小进行初始化（代码文件 `ViewModels/BooksViewModel.cs`）：

```csharp
public sealed partial class MainPage : Page
{
    // ...
    private void OnSizeChanged(object sender, SizeChangedEventArgs e)
    {
        EventAggregator<NavigationInfoEvent>.Instance.Publish(this,
            new NavigationInfoEvent { UseNavigation = e.NewSize.Width < 1024 });
    }
}
```

## 使用框架

通过示例应用程序，您已看到在 Framework 项目中定义的类，例如 `BindableBase`、`DelegateCommand` 和 `EventAggregator`。所有基于 MVVM 的应用程序都需要这些类，您无需自行实现。实现它们并非什么大不了的事，但您可以改用现有的 MVVM 框架。

MVVM Light（由 Laurent Bugnion 开发）是一个小型框架，完全符合 MVVM 应用程序的目的，并且可用于许多不同的平台。

另一个最初由 Microsoft Patterns and Practices 团队创建并现已移交给社区的框架是 Prism.Core。虽然 Prism 框架是一个功能齐全的框架，支持加载项以及用于定位控件的区域，但 Prism.Core 非常轻量，仅包含少数几种类型，例如 `BindableBase`、`DelegateCommand` 和 `ErrorsContainer`。

## 摘要

本章为围绕 MVVM 模式创建基于 XAML 的应用程序提供了架构指南。您已了解模型、视图和视图模型之间的关注点分离。除此之外，您还了解了使用接口 `INotifyPropertyChanged` 实现更改通知、使用存储库模式分离数据访问代码、通过事件在视图模型之间进行消息传递（也可用于与视图通信）以及使用 IoC 容器进行依赖注入。

本章还向您展示了一个可跨应用程序使用的视图模型库。这允许代码共享，同时仍可使用特定平台的功能。您可以将特定于平台的功能与存储库和服务实现一起使用，并且所有平台均可使用相应的契约。第 37 章使用同一库来创建 Xamarin 应用程序。

下一章继续讨论 XAML，内容是关于样式和资源。

## 设置 Windows 应用的样式

### 本章内容

- 设置 Windows 应用的样式
- 使用形状和几何图形创建基础绘图
- 使用变换进行缩放、旋转和倾斜
- 使用画笔填充背景
- 使用样式、模板和资源
- 创建动画
- 可视化状态管理器

### WROX.COM 代码下载

本章的 Wrox.com 代码下载位于 www.wrox.com 的“下载代码”选项卡中。源代码也可在 https://github.com/ProfessionalCSharp/ProfessionalCSharp7 的 Styles 目录中找到。

本章的代码分为以下主要示例：

- 形状
- 几何图形
- 变换
- 画笔
- 样式和资源
- 模板
- 动画
- 过渡
- 可视化状态

## 样式

近年来，开发人员越来越关注拥有外观良好的应用程序。当 Windows Forms 是创建桌面应用程序的技术时，用户界面并未为应用程序样式提供许多选项。控件具有标准外观，其外观会根据应用程序运行的操作系统版本略有不同，但不容易定义完全自定义的外观。

Windows Presentation Foundation (WPF) 的出现改变了这一状况。WPF 基于 DirectX，因此提供矢量图形，可轻松调整 Windows 和控件的大小。控件完全可自定义，可以具有不同的外观。应用程序样式已变得极其重要。应用程序可以具有外观。通过良好的设计，用户无需了解如何使用 Windows 应用程序即可使用该应用程序。相反，用户只需了解其领域知识即可。例如，苏黎世机场为 Windows Presentation Foundation 创建了一个应用程序，帮助乘客找到方向。颜色可以获取飞机位置的信息（完整的飞机看起来像机场）。按钮上的颜色可以根据配置具有不同的含义：它们可以显示航空公司，或者显示飞机的时间/延误信息。这样，应用程序的用户可以轻松查看机场中当前有小延误还是大延误的飞机。

对于现代 Windows 应用程序，应用程序具有不同外观更为重要。使用这些应用程序，设备可以由从未使用过 Windows 应用程序的用户使用。对于熟悉 Windows 应用程序的用户，您应该考虑通过让用户工作的典型流程易于访问，来帮助这些用户提高生产力。

Microsoft 未为设置 WPF 应用程序样式提供太多指导。应用程序的外观主要取决于您（或设计师）的想象力。对于 UWP 应用程序，Microsoft 提供了更多指导和预定义样式，但您仍然可以更改任何喜欢的内容。

本章从 XAML 的核心元素——形状开始，形状使您能够绘制线条、椭圆和路径元素。之后，您将了解形状的基础——几何元素。您可以使用几何元素创建快速的基于矢量的绘图。

使用变换，您可以缩放和旋转任何 XAML 元素。使用画笔，您可以创建纯色、渐变或更高级的背景。您将了解如何在样式中使用画笔，并将样式放置在 XAML 资源中。

最后，使用模板，您可以完全自定义控件的外观，您还将在本章中学习如何创建动画。

### 形状

形状是 XAML 的核心元素。使用形状，您可以使用矩形、线条、椭圆、路径、多边形和多段线绘制二维图形，这些图形由派生自抽象基类 Shape 的类表示。形状定义在命名空间 Windows.UI.Xaml.Shapes 中。

以下 XAML 示例绘制一个黄色的脸，包括用于脸部的椭圆、用于眼睛的两个椭圆、用于眼睛瞳孔的两个椭圆，以及用于嘴巴的路径（代码文件 Shapes/MainPage.xaml）：

```xml
<Canvas>
    <Ellipse Canvas.Left="10" Canvas.Top="10" Width="100" Height="100"
             Stroke="Blue" StrokeThickness="4" Fill="Yellow">
    <Ellipse Canvas.Left="30" Canvas.Top="12" Width="60" Height="30">
    <Ellipse.Fill>
        <LinearGradientBrush StartPoint="0.5, 0" EndPoint="0.5, 1">
            <GradientStop Offset="0.1" Color="DarkGreen" />
            <GradientStop Offset="0.7" Color="Transparent" />
        </LinearGradientBrush>
    </Ellipse.Fill>
    </Ellipse>
</Ellipse>
</Canvas>
```

