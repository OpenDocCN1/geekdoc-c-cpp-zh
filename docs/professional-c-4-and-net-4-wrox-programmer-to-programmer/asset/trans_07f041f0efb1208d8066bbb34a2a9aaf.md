

```xml
<Button Width="200" Height="50" Foreground="White" Margin="5"
Background="{StaticResource MyGradientBrush}" Content="Click Me!" />
</StackPanel>
```

这里，资源已在 StackPanel 中定义。在前一个示例中，资源是用 Window 元素定义的。基类 FrameworkElement 定义了类型为 ResourceDictionary 的资源属性。这就是为什么可以使用从 FrameworkElement 派生的每个类（即任何 WPF 元素）来定义资源。

![](img/70ec1e507fa16a933b9a183760a019c9_1066_0.png)

资源按层次结构搜索。如果在 Window 中定义资源，则它适用于 Window 的每个子元素。如果 Window 包含 Grid，而 Grid 包含 StackPanel，并且在 StackPanel 中定义资源，则该资源适用于 StackPanel 中的每个控件。如果 StackPanel 包含 Button，并且仅在按钮上定义资源，则该样式仅对该按钮有效。

> 关于层次结构，如果在没有键的情况下对样式使用 TargetType，则需要注意。如果在 Canvas 元素中定义资源，并将样式的 TargetType 设置为应用于 TextBox 元素，则该样式适用于 Canvas 中的所有 TextBox 元素。即使 ListBox 在 Canvas 中，该样式也适用于 ListBox 中包含的 TextBox 元素。

如果需要为多个窗口使用相同的样式，则可以在应用程序级别定义样式。在 Visual Studio WPF 项目中，会创建文件 App.xaml 以定义应用程序的全局资源。应用程序样式对应用程序的每个窗口都有效。每个元素都可以访问在应用程序级别定义的资源。如果在父窗口中找不到资源，则资源搜索将继续在应用程序级别进行：

```xml
<Application x:Class="StylesAndResources.App"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
StartupUri="MainWindow.xaml">
<Application.Resources>
</Application.Resources>
</Application>
```

## 系统资源

还有一些面向所有应用程序的系统级颜色和字体资源。这些资源由 SystemColors、SystemFonts 和 SystemParameters 类定义：

- 使用 SystemColors 可获取边框、控件、桌面和窗口的颜色设置，例如 ActiveBorderColor、ControlBrush、DesktopColor、WindowColor、WindowBrush 等等。
- SystemFonts 类返回菜单、状态栏和消息框的字体设置。这些包括 CaptionFont、DialogFont、MenuFont、MessageBoxFont、StatusFont 等等。
- SystemParameters 类提供菜单按钮、光标、图标、边框、标题、计时信息和键盘设置的大小设置，例如 BorderWidth、CaptionHeight、CaptionWidth、MenuButtonWidth、MenuPopupAnimation、MenuShowDelay、SmallIconHeight、SmallIconWidth 等等。

## 从代码访问资源

要从代码隐藏访问资源，基类 FrameworkElement 实现了 FindResource() 方法，因此可以对每个 WPF 对象调用 FindResource() 方法。

为此，button1 没有指定背景，但 Click 事件已分配给 button1_Click 方法：

```xml
<Button Name="button1" Width="220" Height="50" Margin="5" Click="button1_Click">
  Apply Resource Programmatically
</Button>
```

通过 button1_Click() 的实现，在被单击的 Button 上使用 FindResource() 方法。然后按层次结构搜索资源 MyGradientBrush，并将画笔应用到控件的 Background 属性。资源 MyGradientBrush 之前已在 StackPanel 的资源中创建：

```csharp
public void button1_Click(object sender, RoutedEventArgs e)
{
    Control ctrl = sender as Control;
    ctrl.Background = ctrl.FindResource("MyGradientBrush") as Brush;
}
```

> 如果 FindResource() 未找到资源键，则会引发异常。如果不确定资源是否可用，则可以改用 TryFindResource() 方法。如果未找到资源，TryFindResource() 将返回 null。

## 动态资源

使用 StaticResource 标记扩展时，资源在加载时搜索。如果程序运行时资源发生更改，则应改用 DynamicResource 标记扩展。

下一个示例使用之前定义的相同资源。先前的示例使用了 StaticResource。此按钮使用 DynamicResource 标记扩展。此按钮的事件处理程序以编程方式更改资源。处理程序方法 button2_Click 已分配给单击事件处理程序：

```xml
<Button Name="button2" Width="200" Height="50" Foreground="White" Margin="5"
    Background="{DynamicResource ResourceBackground}" Content="Change Color"
    Click="button2_Click" />
```

button2_Click() 的实现会清除 StackPanel 的资源，并添加同名的新资源 MyGradientBrush。此新资源与在 XAML 代码中定义的资源非常相似；它只是定义了不同的颜色：

```csharp
private void button2_Click(object sender, RoutedEventArgs e)
{
    myContainer.Resources.Clear();
    var brush = new LinearGradientBrush
    {
        StartPoint = new Point(0, 0),
        EndPoint = new Point(0, 1)
    };
    brush.GradientStops = new GradientStopCollection()
    {
        new GradientStop(Colors.White, 0.0),
        new GradientStop(Colors.Yellow, 0.14),
        new GradientStop(Colors.YellowGreen, 0.7)
    };
    myContainer.Resources.Add("MyGradientBrush", brush);
}
```

运行应用程序时，单击“更改资源”按钮会动态更改资源。使用动态资源的按钮会获取动态创建的资源；使用静态资源的按钮看起来与之前相同。

> DynamicResource 比 StaticResource 需要更多性能，因为资源始终在需要时加载。仅在预期运行时会更改的资源上使用 DynamicResource。

## 资源字典

如果相同资源在不同应用程序中使用，将资源放入资源字典很有用。使用资源字典，文件可以在多个应用程序之间共享，或者资源字典可以放入程序集并由应用程序共享。

要在程序集中共享资源字典，请创建库。可以将资源字典文件（此处为 Dictionary1.xaml）添加到程序集。此文件的生成操作必须设置为 Resource，以便将其作为资源添加到程序集。

Dictionary1.xaml 定义了两个资源：具有 CyanGradientBrush 键的 LinearGradientBrush，以及可由 PinkButtonStyle 键引用的 Button 样式：

```xml
<ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
                    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
    <LinearGradientBrush x:Key="CyanGradientBrush" StartPoint="0,0" EndPoint="0.3,1">
        <GradientStop Offset="0.0" Color="LightSkyBlue" />
        <GradientStop Offset="0.14" Color="Cyan" />
        <GradientStop Offset="0.7" Color="DarkCyan" />
    </LinearGradientBrush>
    <Style x:Key="PinkButtonStyle" TargetType="Button">
        <Setter Property="FontSize" Value="22" />
        <Setter Property="Foreground" Value="White" />
        <Setter Property="Background">
            <Setter.Value>
                <LinearGradientBrush StartPoint="0,0" EndPoint="0,1">
                    <GradientStop Offset="0.0" Color="Pink" />
                    <GradientStop Offset="0.3" Color="DeepPink" />
                    <GradientStop Offset="0.9" Color="DarkOrchid" />
                </LinearGradientBrush>
            </Setter.Value>
        </Setter>
    </Style>
</ResourceDictionary>
```

对于目标项目，需要引用库，并将资源字典添加到字典中。可以使用多个资源字典文件，这些文件可以通过 ResourceDictionary 的 MergedDictionaries 属性添加。可将资源字典列表添加到合并字典中。通过 ResourceDictionary 的 Source 属性，可以引用字典。对于引用，pack URI 语法是

