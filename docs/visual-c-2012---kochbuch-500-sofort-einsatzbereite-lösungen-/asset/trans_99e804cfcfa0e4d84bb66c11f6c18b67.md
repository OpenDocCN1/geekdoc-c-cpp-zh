
在以下数组中，我们保存参数列表以供后续评估：

```
public string[] Parameter;
```

重写 OnStartup 方法，以评估命令行参数（App.xaml.cs）并显示：

```
protected override void OnStartup(StartupEventArgs e)
{
    if (e.Args.Count() == 0)
    {
        MessageBox.Show("Das Programm muss mit Parametern gestartet werden!");
        this.Shutdown();
    }
    foreach (string arg in e.Args) MessageBox.Show(arg);
}
```

保存参数：

```
Parameter = e.Args;
```

现在我们也可以在窗体中评估参数（Window1.xaml.cs）：

```
public partial class Window1 : Window
{
    public Window1()
    {
        InitializeComponent();
    }
}
```

App.Current 返回的对象仍需进行类型化：

```
foreach (string arg in (App.Current as App).Parameter)
{
    ListBox1.Items.Add(arg);
}
```

### 测试

启动前，请通过项目选项设置一些参数：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_353_0.png)

程序现在应显示以下参数：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_354_0.png)

## R117 显示和控制视频

在 WPF 中，用于显示视频或播放音频文件的控件是 MediaElement。控制时使用 Play、Pause 和 Stop 方法，可通过 Source 属性分配视频。但请注意：

> 注意：您无法播放作为资源嵌入的视频。请改为将视频复制到输出目录（生成操作=内容，复制到输出目录=保留最新）。

打开视频文件后，以下重要属性才可用：

- NaturalDuration（视频时长）
- NaturalVideoHeight, NaturalVideoWidth（视频的原始尺寸）
- ActualWidth, ActualHeight（窗口中控件实现的尺寸）
- 如果您喜欢安静，可以将 IsMuted 设置为 True，这能保护您的耳朵。

> 注意：如果您要使用上述方法控制控件，必须将 LoadedBehavior 属性设置为 Manual。

### 界面

我们先为按钮创建一个小工具栏：

```
...
<StackPanel>
<StackPanel Orientation="Horizontal">
<Button Click="Button_Click">Start</Button>
<Button Click="Button_Click_1">Pause</Button>
<Button Click="Button_Click_2">Stop</Button>
```

音量控制：

```
<Slider Name="VSlider" VerticalAlignment="Center" ValueChanged="VSlider_ValueChanged"
Minimum="0" Maximum="1" Value="0.5" Width="70"/>
```

速度：

```
<Slider Name="SSlider" VerticalAlignment="Center" ValueChanged="SSlider_ValueChanged"
Value="1" Maximum="5" Minimum="0.1" Width="70" />
</StackPanel>
```

实际的 MediaElement：

```
<MediaElement LoadedBehavior="Manual" UnloadedBehavior="Stop" Width="400" Name="Media1"
Stretch="Uniform" Source="butterfly.wmv" MediaOpened="Media1_MediaOpened"
MediaEnded="Media1_MediaEnded">
</MediaElement>
</StackPanel>
```

### 源代码

控件的使用基本上仅限于调用一些不言自明的方法：

```
private void Button_Click(object sender, RoutedEventArgs e)
{
    Media1.Play();
}
private void Button_Click_1(object sender, RoutedEventArgs e)
{
    Media1.Pause();
}
private void Button_Click_2(object sender, RoutedEventArgs e)
{
    Media1.Stop();
}
```

调节音量：

```
private void VSlider_ValueChanged(object sender,
    RoutedPropertyChangedEventArgs<double> e)
{
    if (Media1 != null) Media1.Volume = (double)VSlider.Value;
}
```

调节速度：

```
private void SSlider_ValueChanged(object sender,
    RoutedPropertyChangedEventArgs<double> e)
{
    if (Media1 != null) Media1.SpeedRatio = (double)SSlider.Value;
}
```

打开视频后或视频结束时：

```
private void Media1_MediaOpened(object sender, RoutedEventArgs e)
{ }
private void Media1_MediaEnded(object sender, RoutedEventArgs e)
{ }
```

### 测试

运行时视图请参见下图。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_356_0.png)

## R118 为控件实现阴影效果

尽管 WPF 提供了各种可能性，但如果您觉得自己的程序界面仍然过于单调，也可以在普通控件上应用各种位图效果，例如创建阴影。

示例展示了如何操作。

### 界面

```xml
<Window x:Class="Schatten.Window1"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="Window1" Height="300" Width="300">
```

首先，我们为按钮定义一个类型资源，这样就不需要为每个控件单独设置属性了：

```xml
<Window.Resources>
    <Style TargetType="{x:Type Button}">
        <Setter Property="Margin" Value="12" />
        <Setter Property="Background" Value="Yellow" />
        <Setter Property="FontWeight" Value="UltraBold" />
        <Setter Property="Foreground" Value="Red" />
        <Setter Property="FontSize" Value="18" />
    </Style>
</Window.Resources>
```

在 UniformGrid 中显示一组按钮矩阵，为整个网格或其内容定义阴影效果：

```xml
<UniformGrid>
    <UniformGrid.BitmapEffect>
        <DropShadowBitmapEffect Softness="5" ShadowDepth="7" Opacity="50" />
    </UniformGrid.BitmapEffect>
    <Button>
    ...
    <Button ... />
</UniformGrid>
</Window>
```

### 测试

在设计时您就可以看到效果。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_357_0.png)

### 备注

或者，您也可以实现其他位图效果。

### 示例：OuterGlowBitmapEffect

```
...
<OuterGlowBitmapEffect GlowColor="Red" GlowSize="8" Noise="5" />
...
```

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_358_0.png)

### 示例：BevelBitmapEffect

```
...
<BevelBitmapEffect BevelWidth="5" LightAngle="15" Relief="8" Smoothness="15" />
...
```

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_358_1.png)

### 示例：BlurBitmapEffect

```
...
<BlurBitmapEffect Radius="2" KernelType="Gaussian"/>
...
```

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_358_2.png)

### 示例：EmbossBitmapEffect

```
...
<EmbossBitmapEffect LightAngle="45" Relief="5" />
...
```

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_358_3.png)

## R119 获得焦点时在文本框上做视觉标记

您肯定知道一些程序过度使用各种视觉花哨效果。例如，当鼠标指针悬停在控件上时，其边框或背景颜色会发生变化。同样适用于获得焦点的输入字段。在所有这些情况下，属性（IsMouseOver、IsFocused）会发生变化，您可以在常规编程中通过事件方法对其做出反应。使用属性触发器，您可以将 C# 源代码从这种负担中解放出来，并直接通过 XAML 代码对控件进行更改。

### 界面

文本框应对 IsMouseOver 和 IsFocused 的变化做出颜色变化反应。

```
<Window x:Class="Konzepte.Trigger_Bsp"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="Trigger_Bsp" Height="300" Width="300">
```

为文本框创建一个样式：

```
<Window.Resources>
    <Style x:Key="myStyle" TargetType="{x:Type TextBox}">
```

外边距应始终为 2：

```
<Setter Property="Margin" Value="2" />
```

此处定义触发器：

```
<Style.Triggers>
```

在以下条件下...

```
<Trigger Property="IsMouseOver" Value="True">
```

...将设置以下属性：

```
<Setter Property="Background" Value="Yellow" />
</Trigger>
```

在以下条件下...

```
<Trigger Property="IsFocused" Value="True">
```

...将设置以下属性：

```
<Setter Property="Background" Value="Blue" />
<Setter Property="Foreground" Value="White" />
</Trigger>
</Style.Triggers>
</Style>
</Window.Resources>
<Grid>
</Grid>
