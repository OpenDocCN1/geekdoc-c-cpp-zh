

```
</Storyboard>
<VisualState x:Name="Disabled">
<Storyboard x:Name="Disabled">
<ColorAnimation Duration="0" To="#FF606066" Storyboard.TargetProperty="(Shape.Fill).(SolidColorBrush.Color)" Storyboard.TargetName="GelBackground" />
</Storyboard>
</VisualState>
<VisualState x:Name="PointerOver">
<Storyboard x:Name="PointerOver">
<ColorAnimation Duration="0" To="#FF9FD3DA" Storyboard.TargetProperty="(Shape.Fill).(SolidColorBrush.Color)" Storyboard.TargetName="GelBackground" />
</Storyboard>
</VisualState>
</VisualStateGroup>
<VisualStateManager.VisualStateGroups>
<VisualStateGroup x:Name="GelButtonStateGroups">
<Ellipse x:Name="GelBackground" StrokeThickness="0.5" Fill="Black" Opacity="0.75">
<Ellipse.OpacityMask>
<LinearGradientBrush StartPoint="0,0" EndPoint="0,1">
<GradientStop Offset="0" Color="#ffff7e7e" />
<GradientStop Offset="1" Color="Black" />
</LinearGradientBrush>
</Ellipse.OpacityMask>
</Ellipse>
<Ellipse Stroke="15,15,50">
<Ellipse.Fill>
<RadialGradientBrush GradientOrigin="0,0" EndPoint="0,1">
<GradientStop Offset="0" Color="#aaffffff" />
<GradientStop Offset="1" Color="Transparent" />
</RadialGradientBrush>
</Ellipse.Fill>
</Ellipse>
<Grid>
<ContentPresenter x:Name="GelButtonContent" VerticalAlignment="Center" HorizontalAlignment="Center">
<ContentPresenter.ContentTemplateBinding Content="" />
</Grid>
</ControlTemplate>
<Setter Property="Value">
</Setter>
</Style>
</Style>
```

现在当你运行应用程序时，可以根据鼠标的移动和点击看到颜色变化。

### 定义自定义状态

你可以使用 VisualStateManager 定义自定义状态，使用 VisualStateGroup 定义自定义状态组，并使用 VisualState 定义状态。以下代码片段在 CustomStates 组中创建 Enabled 和 Disabled 状态。可视状态在主窗口的 Grid 中定义。更改状态时，Button 元素的 IsEnabled 属性会使用 DiscreteObjectKeyFrame 动画立即更改（代码文件 VisualStates/MainPage.xaml）：

```
<VisualStateGroup x:Name="CustomStates">
<VisualState x:Name="Enabled"/>
<VisualState x:Name="Disabled"/>
<ObjectAnimationUsingKeyFrames>
    Storyboard.TargetProperty="(Control.IsEnabled)"
    Storyboard.TargetName="button1">
    <DiscreteObjectKeyFrame KeyTime="0">
        <DiscreteObjectKeyFrame.Value>
            <x:Boolean>False</x:Boolean>
        </DiscreteObjectKeyFrame.Value>
    </DiscreteObjectKeyFrame>
</ObjectAnimationUsingKeyFrames>
<ObjectAnimationUsingKeyFrames>
    Storyboard.TargetProperty="(Control.IsEnabled)"
    Storyboard.TargetName="button2">
    <DiscreteObjectKeyFrame KeyTime="0">
        <DiscreteObjectKeyFrame.Value>
            <x:Boolean>False</x:Boolean>
        </DiscreteObjectKeyFrame.Value>
    </DiscreteObjectKeyFrame>
</ObjectAnimationUsingKeyFrames>
</VisualStateGroup>
</VisualStateManager.VisualStateGroups>
```

### 设置自定义状态

现在需要设置这些状态。你可以通过调用 VisualStateManager 类的 GoToState 方法轻松完成此操作。在代码隐藏文件中，OnEnable 和 OnDisable 方法是页面中两个按钮的 Click 事件处理程序（代码文件 VisualStates/MainPage.xaml.cs）：

```
private void OnEnable(object sender, RoutedEventArgs e)
{
    VisualStateManager.GoToState(this, "Enabled", useTransitions: true);
}

private void OnDisable(object sender, RoutedEventArgs e)
{
    VisualStateManager.GoToState(this, "Disabled", useTransitions: true);
}
```

在实际应用程序中，你可以以类似的方式更改状态——例如，当调用网络调用时，用户不应对页面中的某些控件进行操作。用户仍应允许点击取消按钮。通过更改状态，你还可以显示进度信息。

### 摘要

在本章中，你了解了 Windows 应用程序样式设置的许多功能。使用 XAML 可以轻松分开开发人员和设计师的工作。所有 UI 功能都可以使用 XAML 创建，功能可以通过代码隐藏创建。

你已经看到了许多形状和几何元素，它们是下一章中你将看到的所有其他控件的基础。基于矢量的图形使 XAML 元素可以缩放、剪切和旋转。

有多种画笔可用于绘制元素的背景和前景。你不仅可以使用纯色画笔和线性或径向渐变画笔，还可以使用可视画笔来包含反射或显示视频。

样式和模板使你能够自定义控件的外观；使用可视状态管理器，你可以动态更改 XAML 元素的属性。你可以通过为 XAML 控件中的属性值创建动画来轻松创建动画。下一章继续介绍 Windows 应用程序，并深入探讨通用 Windows 平台的高级功能。

## 高级 Windows 应用程序

### 本章内容

- 共享数据
- 使用应用服务
- 编译绑定功能
- 富文本显示
- 使用墨迹
- AutoSuggest

本章的 Wrox.com 代码下载位于 http://www.wrox.com 的 Download Code 选项卡中。源代码也可在 https://github.com/ProfessionalCSharp/ProfessionalCSharp7 的 AdvancedWindows 目录中找到。

本章的代码分为以下主要示例：

- AppLifetime
- 共享示例
- AppServices
- CompiledBindingLifetime
- CompiledBindingMethods
- PhasedBinding
- TextSample
- 文本溢出
- InkSample
- AutoSuggestSample

### 概述

前几章介绍了 Windows 应用程序的用户界面（UI）元素、共享代码的模式以及使用 XAML 设置应用程序样式。本章在此基础上，向你展示几个特定于 Windows 应用程序的方面。你将了解 Windows 应用程序的生命周期管理与传统桌面应用程序有何不同。你将使用共享协定创建共享源应用和共享目标应用，以在应用之间共享数据。你将使用编译绑定的高级绑定功能，创建文本流，并使用 AutoSuggestBox 自动完成用户输入。

让我们从应用程序生命周期开始，它与传统桌面应用程序的生命周期大不相同。

### 应用程序生命周期

Windows 8 为应用程序引入了与传统桌面应用程序生命周期完全不同的新生命周期。Windows 8.1 对此进行了一些更改，Windows 10 又进行了更改。如果你使用 Windows 10 和平板模式，应用程序的生命周期与桌面模式不同。在平板模式下，应用程序通常是全屏的。你可以通过从平板设备（例如 Microsoft Surface）上分离键盘自动切换到平板模式，也可以使用操作中心中的平板模式按钮进行切换。当你在平板模式下运行应用程序时，如果应用程序移到后台（用户切换到另一个应用），它将被挂起，并且不再获得任何 CPU 利用率。这样，应用程序就不会消耗任何电池电量。应用程序在后台仅占用内存，并在用户切换回该应用时立即重新激活。

如果内存资源不足，Windows 可以终止挂起的应用程序。要终止应用程序，进程会被终止。不会向应用程序发送任何信息，因此它无法响应此事件。这就是为什么应用程序应该响应挂起事件并在那里保存其状态。在终止时保存状态已经太晚了。

在接收到挂起事件时，应用程序应将其状态存储在磁盘上。如果应用程序再次启动，它可以向用户展示自己，仿佛从未被终止过。你只需要存储关于页面堆栈的信息，以便将用户导航到他或她离开的页面，允许用户通过恢复页面后退堆栈来返回，并将字段初始化为用户输入的数据。

本节的示例应用程序——ApplicationLifetime——正是如此。使用此应用程序，多个页面允许在页面之间导航，并且可以输入状态。当应用程序挂起时，会存储页面堆栈和状态，并且在应用程序启动时两者都会恢复。

### 应用程序执行状态

应用程序的状态由 ApplicationExecutionState 枚举定义。此枚举定义了 NotRunning、Running、Suspended、Terminated 和 ClosedByUser 状态。应用程序需要感知并存储其状态，因为返回应用程序的用户希望继续他们之前中断的地方。

使用 App 类中的 OnLaunched 方法，你可以通过 LaunchActivatedEventArgs 参数的 PreviousExecutionState 属性获取应用程序的先前执行状态。如果应用程序在安装后、重启后或用户从任务管理器停止进程时第一次启动，则先前执行状态为 NotRunning。如果应用程序在用户从第二个磁贴激活它或通过某个激活协定激活它时已经在运行，则应用程序处于 Running 状态。如果应用程序之前已挂起，PreviousExecutionState 属性将返回 Suspended。通常在这种情况下不需要做任何特殊操作，因为状态仍然可用于内存中。在挂起状态下，应用程序不使用任何 CPU 周期，也没有磁盘访问。

