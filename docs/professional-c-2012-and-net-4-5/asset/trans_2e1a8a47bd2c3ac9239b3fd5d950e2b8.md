

</EventTrigger>
</DockPanel.Triggers>
<DockPanel x:Name="LayoutRoot">
<Button x:Name="btnBeginMoveEyes" Content="Start Move Eyes" Margin="5" />
<Button x:Name="btnStopMoveEyes" Content="Stop Move Eyes" Margin="5" />
<Button x:Name="btnResize" Content="Resize" Margin="5" />
</StackPanel>
</DockPanel>
<Canvas.LayoutTransform>
<ScaleTransform ScaleX="1" ScaleY="1" />
</Canvas.LayoutTransform>
<Canvas.LayoutTransform>
<Ellipse Canvas.Left="10" Canvas.Top="10" Width="100" Height="100" Fill="Yellow" StrokeThickness="4" />
<Ellipse Canvas.Left="30" Canvas.Top="12" Width="60" Height="30" Fill="Yellow" />
<Ellipse.Fill>
<LinearGradientBrush StartPoint="0.5,0" EndPoint="0.5,1">
<GradientStop Offset="0.1" Color="DarkGreen" />
<GradientStop Offset="0.7" Color="Transparent" />
</LinearGradientBrush>
</Ellipse.Fill>
</Ellipse>
<Ellipse Canvas.Left="30" Canvas.Top="35" Width="25" Height="20" Stroke="Blue" StrokeThickness="3" Fill="White" />
<Ellipse x:Name="eyeLeft" Canvas.Left="40" Canvas.Top="43" Width="6" Height="5" Fill="Black" />
<Ellipse x:Name="eyeRight" Canvas.Left="75" Canvas.Top="43" Width="6" Height="5" Fill="Black" />
<Ellipse Canvas.Left="50" Canvas.Top="55" Width="15" Height="20" Fill="White" StrokeThickness="4" Data="M 40,74 Q 57.95 80,74 /" />
<Path Name="mouth" Stroke="Blue" StrokeThickness="4" />
</Canvas>
</DockPanel>
</Window>

图 35-33 显示了运行应用程序后的输出。

与其直接在 XAML 的事件触发器中启动和停止动画，不如从代码隐藏文件中轻松控制动画。只需为 Storyboard 指定一个名称，并调用 Begin、Stop、Pause 和 Resume 方法。

## 关键帧动画

通过加速和减速比率以及缓动函数，您已了解如何以非线性方式构建动画。如果需要为动画指定多个值，可以使用关键帧动画。与普通动画一样，关键帧动画是各种动画类型，用于为不同类型的属性制作动画。

DoubleAnimationUsingKeyFrames 是 double 类型的关键帧动画。其他关键帧动画类型包括 Int32AnimationUsingKeyFrames、PointAnimationUsingKeyFrames、ColorAnimationUsingKeyFrames、SizeAnimationUsingKeyFrames 和 ObjectAnimationUsingKeyFrames。

![](img/9fdff676649c44eb6299d9627f96c2c3_1153_0.png)

图 35-33

以下示例 XAML 代码（代码文件 AnimationDemo/KeyFrameWindow.xaml）通过为 TranslateTransform 元素的 x 和 y 值制作动画来为椭圆的位置制作动画。当通过为 RoutedEvent Ellipse.Loaded 定义 EventTrigger 并在椭圆加载时启动动画。该事件触发器使用 BeginStoryboard 元素启动 Storyboard。Storyboard 包含两个类型为 DoubleAnimationUsingKeyFrame 的关键帧动画。关键帧动画由帧元素组成。第一个关键帧动画使用 LinearKeyFrame、DiscreteDoubleKeyFrame 和 SplineDoubleKeyFrame；第二个动画是 EasingDoubleKeyFrame。LinearDoubleKeyFrame 对值进行线性更改。KeyTime 属性定义动画中 Value 属性的值应在何时达到。

在这里，LinearDoubleKeyFrame 有三秒钟的时间将属性 x 移动到值 30。DiscreteDoubleKeyFrame 在四秒后立即更改为新值。SplineDoubleKeyFrame 使用贝塞尔曲线，其中两个控制点由 KeySpline 属性指定。EasingDoubleKeyFrame 是一个帧类，支持设置缓动函数（如 BounceBase）来控制动画值。

```
<Canvas>
<Ellipse Fill="Red" Canvas.Left="20" Canvas.Top="20" Width="25" Height="25">
<Ellipse.RenderTransform>
<TranslateTransform X="50" Y="50" x:Name="ellipseMove" />
</Ellipse.RenderTransform>
<Ellipse.Triggers>
<EventTrigger RoutedEvent="Ellipse.Loaded">
<BeginStoryboard>
<Storyboard>
<DoubleAnimationUsingKeyFrames Storyboard.TargetProperty="X"
Storyboard.TargetName="ellipseMove">
<LinearDoubleKeyFrame KeyTime="0:0:2" Value="30" />
<DiscreteDoubleKeyFrame KeyTime="0:0:4" Value="80" />
<SplineDoubleKeyFrame KeySpline="0.1,0.9 0.9,0.0" KeyTime="0:0:10" Value="300" />
<LinearDoubleKeyFrame KeyTime="0:0:20" Value="150" />
</DoubleAnimationUsingKeyFrames>
<DoubleAnimationUsingKeyFrames Storyboard.TargetProperty="Y"
Storyboard.TargetName="ellipseMove">
<SplineDoubleKeyFrame KeySpline="0.5,0.0 0.9,0.0" KeyTime="0:0:2" Value="50" />
<EasingDoubleKeyFrame KeyTime="0:0:20" Value="300">
<EasingDoubleKeyFrame.EasingFunction>
<BounceEase />
</EasingDoubleKeyFrame.EasingFunction>
</EasingDoubleKeyFrame>
</DoubleAnimationUsingKeyFrames>
</Storyboard>
</BeginStoryboard>
</EventTrigger>
</Ellipse.Triggers>
</Ellipse>
</Canvas>
```

## 可视状态管理器

从 .NET 4 开始，可视状态管理器提供了一种控制动画的替代方法。控件可以具有特定状态。状态定义了在达到状态时应用于控件的外观。状态转换定义了当一个状态更改为另一个状态时会发生什么。

使用数据网格时，可以使用 Read、Selected 和 Edit 状态来根据用户选择为行定义不同的外观。MouseOver 和 IsPressed 是替代先前讨论过的触发器的状态。

以下示例（代码文件 VisualStateDemo/Style.xaml）为 Button 类型创建了一个自定义模板，其中使用可视状态代替了先前使用的触发器。此片段中的 XAML 代码为 Button 类型定义了一个模板，该模板由带有渐变画笔的 Ellipse 元素组成。就目前的代码而言，当用户将鼠标移到按钮上或单击按钮时，不会发生任何事情。这将通过使用可视状态来更改。

```
<Style TargetType="Button">
<Setter Property="Width" Value="100" />
<Setter Property="Height" Value="100" />
<Setter Property="Foreground" Value="White" />
<Setter Property="Template">
<ControlTemplate TargetType="{x:Type Button}">
<Grid>
<Ellipse Name="gelBackground" StrokeThickness="0.5" >
<Ellipse.Fill>
<LinearGradientBrush StartPoint="0,0" EndPoint="0,1">
<GradientStop Offset="0" Color="Black" />
<GradientStop Offset="1" Color="Black" />
</LinearGradientBrush>
</Ellipse.Fill>
</Ellipse>
<Ellipse Stroke="Transparent">
<Ellipse.Stroke>
<LinearGradientBrush StartPoint="0,0" EndPoint="0,1">
<GradientStop Offset="0" Color="#FF7e7e" />
<GradientStop Offset="1" Color="Black" />
</LinearGradientBrush>
</Ellipse.Stroke>
</Ellipse>
<Ellipse Margin="15,15,50,50">
<Ellipse.Fill>
<LinearGradientBrush StartPoint="0,0" EndPoint="0,1">
<GradientStop Offset="0" Color="#ffffff" />
<GradientStop Offset="1" Color="Transparent" />
</LinearGradientBrush>
</Ellipse.Fill>
</Ellipse>
<ContentPresenter Name="gelButtonContent" VerticalAlignment="Center"
HorizontalAlignment="Center"
Content="{TemplateBinding Content}" />
</Grid>
</ControlTemplate>
</Setter>
</Style>
```

## 可视状态

Button 类型定义了多个状态组和状态。状态组 CommonStates 定义了 Normal、MouseOver 和 Pressed 状态。状态组 FocusedStates 定义了 Focused 和 Unfocused 状态。如以下示例（代码文件 VisualStateDemo/Style.xaml）所示，Button 类的实现使用 VisualStateManager 更改状态——您只需为这些状态定义外观。

为了使用可视状态为控件定义不同的外观，附加属性 VisualStateManager.VisualStateGroups 在模板中定义。首先定义的组是 CommonStates。在此组中，定义了 MouseOver 和 Pressed 状态的外观。在 MouseOver 状态中，关键帧颜色动画将椭圆的填充颜色更改为从 lime 到 dark green 的渐变颜色。Pressed 状态具有类似的实现：填充颜色更改为从 #ffcc34 到 #cc9900 的新范围。

```
<ContentPresenter Name="GelButtonContent" VerticalAlignment="Center"
HorizontalAlignment="Center" Grid.Row="1">
<VisualStateManager.VisualStateGroups>
<VisualStateGroup Name="CommonStates">
<VisualState Name="Normal" />
<VisualState Name="MouseOver">
<Storyboard>
<ColorAnimationUsingKeyFrames
Storyboard.TargetProperty="(Shape.Fill).(GradientBrush.GradientStops)[0].(GradientStop.Color)"
<ColorAnimationUsingKeyFrames>
<Storyboard.TargetName="GelBackground" />
<EasingColorKeyFrame KeyTime="0" Value="Lime" />
</ColorAnimationUsingKeyFrames>
<ColorAnimationUsingKeyFrames
Storyboard.TargetProperty="(Shape.Fill).(GradientBrush.GradientStops)[1].(GradientStop.Color)"
<EasingColorKeyFrame KeyTime="0" Value="DarkGreen" />
</ColorAnimationUsingKeyFrames>
</Storyboard>
</VisualState>
<VisualState Name="Pressed">
<Storyboard>
<ColorAnimationUsingKeyFrames
Storyboard.TargetProperty="(Shape.Fill).(GradientBrush.GradientStops)[0].(GradientStop.Color)"
<ColorAnimationUsingKeyFrames>
<Storyboard.TargetName="GelBackground" />
<EasingColorKeyFrame KeyTime="0" Value="#ffcc34" />
</ColorAnimationUsingKeyFrames>
<ColorAnimationUsingKeyFrames
Storyboard.TargetProperty="(Shape.Fill).(GradientBrush.GradientStops)[1].(GradientStop.Color)"
<EasingColorKeyFrame KeyTime="0" Value="#cc9900" />
</ColorAnimationUsingKeyFrames>
</Storyboard>
</VisualState>
</VisualStateGroup>
<VisualStateGroup Name="FocusedStates">
<VisualState Name="Focused" />
<VisualState Name="Unfocused" />
</VisualStateGroup>
</VisualStateManager.VisualStateGroups>
```

状态变化已经很明显。将鼠标移到 Button 上或单击 Button 会更改其用户界面。接下来，在状态转换之间添加了动画。

## 转换

使用状态转换，您可以定义进入状态时应该发生什么。转换通过使用 VisualStateGroup.Transitions 添加。在以下示例（代码文件 VisualStateDemo/Style.xaml）中，第一个转换是全局转换，指定状态更改应耗时 0.2 秒，并且动画应使用 quadraticEase 函数。第二个定义的转换适用于状态更改为 MouseOver 状态的情况。通过实现此状态转换，

