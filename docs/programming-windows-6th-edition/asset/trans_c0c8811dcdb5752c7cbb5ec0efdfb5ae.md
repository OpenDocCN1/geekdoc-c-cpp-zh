
不仅减少了重复的标记，还允许更轻松的全局更改。

在本次讨论之后，Visual Studio 项目 Common 文件夹中包含的 StandardStyles.xaml 文件的大部分内容都将可以理解，但 ControlTemplate 标签内的大部分内容除外。这将在后面的章节中介绍。

SharedBrushWithStyle 项目与 SharedBrush 项目非常相似，只是它使用 Style 来整合多个属性。以下是带有底部 Style 的新 Resources 部分：

项目：SharedBrushWithStyle | 文件：BlankPage.xaml（摘录）

```xml
<Page.Resources>
<x:String x:Key="appName">Shared Brush with Style</x:String>
<LinearGradientBrush x:Key="rainbowBrush">
<GradientStop Offset="0" Color="Red" />
<GradientStop Offset="0.17" Color="Orange" />
<GradientStop Offset="0.33" Color="Yellow" />
<GradientStop Offset="0.5" Color="Green" />
<GradientStop Offset="0.67" Color="Blue" />
<GradientStop Offset="0.83" Color="Indigo" />
<GradientStop Offset="1" Color="Violet" />
</LinearGradientBrush>
<Style x:Key="rainbowStyle" TargetType="TextBlock">
<Setter Property="FontFamily" Value="Times New Roman" />
<Setter Property="FontSize" Value="96" />
<Setter Property="Foreground" Value="{StaticResource rainbowBrush}" />
</Style>
</Page.Resources>
```

与所有资源一样，Style 的开始标记包含 x:Key 属性。Style 还需要 TargetType 属性，指示 FrameworkElement 或从 FrameworkElement 派生的类。样式只能应用于 FrameworkElement 派生类。

Style 的主体包含一组 Setter 标记，每个标记都指定 Property 和 Value 属性。请注意，最后一个 Setter 的 Value 属性设置为先前定义的 LinearGradientBrush 的 StaticResource。要使此资源正常工作，此特定 Style 必须在 XAML 文件中定义在画笔之后，尽管它可以位于可视化树更深处的不同 Resources 部分中。

与其他资源一样，元素通过在其 Style 属性上使用 StaticResource 标记扩展来引用样式：

项目：SharedBrushWithStyle | 文件：BlankPage.xaml（摘录）

```xml
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
<TextBlock Text="{StaticResource appName}"
FontSize="48"
HorizontalAlignment="Center"
VerticalAlignment="Center" />
<TextBlock Text="Top Text"
Style="{StaticResource rainbowStyle}"
HorizontalAlignment="Center"
VerticalAlignment="Top" />
<TextBlock Text="Left Text"
Style="{StaticResource rainbowStyle}"
HorizontalAlignment="Left"
VerticalAlignment="Center" />
<TextBlock Text="Right Text"
Style="{StaticResource rainbowStyle}"
HorizontalAlignment="Right"
VerticalAlignment="Center" />
<TextBlock Text="Bottom Text"
Style="{StaticResource rainbowStyle}"
HorizontalAlignment="Center"
VerticalAlignment="Bottom" />
</Grid>
```

除了应用程序名称外，视觉效果与 SharedBrush 程序相同。

对于此特定样式，还有一种替代方法来包含 LinearGradientBrush。正如你可以在元素上使用属性元素语法来定义具有复杂标记的对象一样，你可以在 Setter 类的 Value 属性上使用属性元素语法：

```xml
<Style x:Key="rainbowStyle" TargetType="TextBlock">
<Setter Property="FontFamily" Value="Times New Roman" />
<Setter Property="FontSize" Value="96" />
<Setter Property="Foreground">
<Setter.Value>
<LinearGradientBrush>
<GradientStop Offset="0" Color="Red" />
<GradientStop Offset="0.17" Color="Orange" />
<GradientStop Offset="0.33" Color="Yellow" />
<GradientStop Offset="0.5" Color="Green" />
<GradientStop Offset="0.67" Color="Blue" />
<GradientStop Offset="0.83" Color="Indigo" />
<GradientStop Offset="1" Color="Violet" />
</LinearGradientBrush>
</Setter.Value>
</Setter>
</Style>
```

我知道乍一看有点奇怪，但在样式中定义画笔非常常见。请注意，此处的 LinearGradientBrush 没有自己的 x:Key。只有在 Resources 集合的根级别定义的项目才能具有 x:Key 属性。

你可以在代码中定义样式，例如：

```csharp
Style style = new Style(typeof(TextBlock));
style.Setters.Add(new Setter(TextBlock.FontSizeProperty, 96));
style.Setters.Add(new Setter(TextBlock.FontFamilyProperty,
new FontFamily("Times New Roman")));
```

然后，你可以在 InitializeComponent 调用之前将此添加到 Page 的 Resources 集合中，以便 XAML 文件中定义的 TextBlock 元素可以使用它。或者，你可以将此 Style 对象直接分配给 TextBlock 的 Style 属性。然而，这并不常见，因为代码提供了其他解决方案来在多个不同元素上定义相同的属性，即 for 或 foreach 循环。

请仔细注意 Setter 构造函数的第一个参数。它定义为 DependencyProperty，你指定的是样式目标类定义的（或继承的）静态依赖属性。这是依赖属性如何允许类的属性独立于该类的特定实例进行指定的绝佳示例。

代码还清楚地说明，样式所针对的属性只能是依赖属性。我之前提到过，依赖属性对属性设置方式施加了层次结构。例如，假设你在本程序中有以下标记：

```xml
<TextBlock Text="Top Text"
           Style="{StaticResource rainbowStyle}"
           FontSize="24"
           HorizontalAlignment="Center"
           VerticalAlignment="Top" />
```

样式定义了 FontSize 值，但 FontSize 属性也在 TextBlock 上本地设置。正如你所希望和期望的那样，本地设置优先于样式设置，两者都优先于通过可视化树传播的 FontSize 值。

一旦 Style 对象设置到元素的 Style 属性，该样式就无法再更改。你可以稍后将不同的 Style 对象设置到元素，并可以更改样式引用的对象（例如画笔）的属性，但不能设置或移除 Setter 对象或更改其 Value 属性。

样式可以通过名为 BasedOn 的样式属性从其他样式继承属性设置，该属性通常设置为引用先前定义的样式定义的 StaticResource 标记扩展：

```xml
<Style x:Key="baseTextBlockStyle" TargetType="TextBlock">
    <Setter Property="FontFamily" Value="Times New Roman" />
    <Setter Property="FontSize" Value="24" />
</Style>

<Style x:Key="gradientStyle" TargetType="TextBlock"
       BasedOn="{StaticResource baseTextBlockStyle}">
    <Setter Property="FontSize" Value="96" />
    <Setter Property="Foreground">
        <Setter.Value>
            <LinearGradientBrush>
                <GradientStop Offset="0" Color="Red" />
                <GradientStop Offset="1" Color="Blue" />
            </LinearGradientBrush>
        </Setter.Value>
    </Setter>
</Style>
```

键为 "gradientStyle" 的样式基于先前的键为 "baseTextBlockStyle" 的样式，这意味着它继承 FontFamily 设置，重写 FontSize 设置，并定义新的 Foreground 设置。

以下是另一个示例：

```xml
<Style x:Key="centeredStyle" TargetType="FrameworkElement">
    <Setter Property="HorizontalAlignment" Value="Center" />
    <Setter Property="VerticalAlignment" Value="Center" />
</Style>

<Style x:Key="rainbowStyle" TargetType="TextBlock"
      BasedOn="{StaticResource centeredStyle}">
    <Setter Property="FontSize" Value="96" />
    <Setter Property="Foreground">
        <Setter.Value>
            <LinearGradientBrush>
                <GradientStop Offset="0.0" Color="Red" />
                <GradientStop Offset="1" Color="Blue" />
            </LinearGradientBrush>
        </Setter.Value>
    </Setter>
</Style>
```

在这种情况下，第一个样式的 TargetType 为 FrameworkElement，这意味着它只能包含 FrameworkElement 定义或由 FrameworkElement 继承的属性。你仍然可以将此属性用于 TextBlock，因为 TextBlock 派生自 FrameworkElement。第二个样式基于 "centeredStyle"，但 TargetType 为 TextBlock，这意味着它还可以包含特定于 TextBlock 的属性设置。TargetType 必须与 BasedOn 类型相同或从 BasedOn 类型派生。

尽管我之前说过资源需要键，但样式实际上是这条规则的唯一例外。没有 x:Key 的样式是一种非常特殊的情况，称为隐式样式。ImplicitStyle 项目的 Resources 部分有一个示例：

项目：ImplicitStyle 文件：BlankPage.xaml（摘录）

```xml
<Page.Resources>
    <x:String x:Key="appName">Implicit Style App</x:String>

    <Style TargetType="TextBlock">
        <Setter Property="FontFamily" Value="Times New Roman" />
        <Setter Property="FontSize" Value="96" />
        <Setter Property="Foreground">
            <Setter.Value>
                <LinearGradientBrush>
                    <GradientStop Offset="0" Color="Red" />
                    <GradientStop Offset="0.17" Color="Orange" />
                    <GradientStop Offset="0.33" Color="Yellow" />
                    <GradientStop Offset="0.5" Color="Green" />
                    <GradientStop Offset="0.67" Color="Blue" />
                </LinearGradientBrush>
            </Setter.Value>
        </Setter>
    </Style>
```
