

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_347_0.png)

可以清楚地看到，只有包含在 UniformGrid 中的元素受到大小调整的影响，而包含在 Canvas 中的 Button 仍然位于其他元素上方的同一位置。

## R113 在内容中实现文本格式化

过去，表单中的标签始终只能以标准字体显示的时代已经一去不复返了。通过少量控制字符，您现在可以实现最重要的字体格式（粗体、下划线、斜体）。

### 示例：TextBlock 中的特殊文本格式化

```
<TextBlock FontSize="24" TextWrapping="Wrap">
    Hallo <Bold>User</Bold>, hier steht <Underline>jede Menge</Underline>
    <Italic>Text</Italic>! ABCDEFGHIJKLMNOPQRSTUVW
</TextBlock>
```

格式化后的文本：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_347_1.png)

### 空格/换行符的特殊性

我们已在配方 R110 第 345 页中讨论过输出空格的特殊性。其中，通过使用 `xml:space="preserve"` 可以控制空格和换行符的可见性。

如果只是为了一个单独的换行符，也可以使用 `<LineBreak/>` 元素。

### 示例：使用 `<LineBreak/>` 元素

```
<TextBlock FontSize="24" TextWrapping="Wrap">
Hallo <Bold>Welt</Bold>, hier steht <Underline>jede Menge</Underline>
<Italic>Text</Italic>! ABCDEFGHIJKLMNOPQRSTUVWXYZ<LineBreak/>ßÄÖÇDEFG
</TextBlock>
```

### 文本对齐

除了文本格式外，通常还需要对文本进行特殊对齐。TextBlock 为此使用 `TextAlignment` 属性，这大概也不出所料。

可能的值：`Left`、`Right`、`Center`（居中）、`Justify`（两端对齐）。

## R114 生成不规则窗口形状

WPF 应用程序的主要目标之一是取代已经过时、单调的 Windows Forms 界面。与这些界面相比，例如创建一个圆形窗口并用鼠标在 Windows 桌面上自由移动，并不是什么大问题。

一个示例展示了实现有多么简单。

### 界面

### 窗口定义：

```xml
<Window x:Class="WpfApplication3.Window1"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="Window1" Height="100" Width="100"
```

这一点很重要，这样我们的 WPF 应用程序中最后的 Windows Forms 残余就消失了：

### 应用：

```xml
AllowsTransparency="True" WindowStyle="None" Background="{x:Null}">
<Stretch="Uniform">
```

### 新的“窗口”即新内容：

```xml
<Ellipse Fill="AliceBlue" Stroke="Red" StrokeThickness="4" Width="100" Height="100"
    MouseLeftButtonDown="Ellipse_MouseLeftButtonDown"/>
```

```xml
<Viewbox>
</Window>
```

### 源代码

庞大的事件处理（移动窗口）：

```csharp
public partial class Window : Window
{
    ...
    private void Ellipse_MouseLeftButtonDown(object sender, MouseButtonEventArgs e)
    {
        DragMove();
    }
}
```

曾经用 GDI 应用程序实现过相同功能的人，将会体会到 WPF 的优势。

### 测试

运行时视图：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_349_1.png)

注意：不妨将鼠标从圆圈外移开，观察下方元素的行为。这些元素在离开圆圈后会立即接收鼠标事件。

## R115 在运行时输出简单绘图

本配方旨在通过一个相当简单的示例向您展示一些图形输出的可能性。任务是在 0 ... π 范围内显示一条正弦曲线，图形应根据窗口大小进行缩放。

### 界面

```xml
<Window x:Class="Einfache_Zeichnung.Window1"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="Window1" Height="300" Width="300">
    <StackPanel>
    </StackPanel>
</Window>
```

首先是一个“微型工具栏”：

```xml
<StackPanel Orientation="Horizontal">
    <Button Click="Button_Click">Test</Button>
</StackPanel>
<UniformGrid />
```

我们首先在一个纯 Canvas 中输出图形：

```xml
<Canvas Width="100" Height="100" Name="canvas1" Background="AntiqueWhite"/>
```

接下来将 Canvas 插入 ViewBox 中：

```xml
<Viewbox Stretch="Fill" Name="view1">
    <Canvas Width="100" Height="100" Name="canvas2" Background="Cornsilk">
    </Canvas>
</Viewbox>
<UniformGrid>
</StackPanel>
</Window>
```

### 源代码

```csharp
public partial class Window1 : Window
{
```

点击按钮后，困难就开始了，需要调用旧的数学课本知识：

```csharp
private void Button_Click(object sender, RoutedEventArgs e)
{
```

首先绘制 X 轴：

```csharp
Line l1 = new Line();
l1.X1 = 0; l1.Y1 = 50;
l1.X2 = 100; l1.Y2 = 50;
l1.Stroke = Brushes.Black;
canvas1.Children.Add(l1);
```

如您所见，与使用 GDI+ 进行图形输出不同，这里涉及的是需要相应参数化，然后添加到 canvas1 Children 集合中的自定义绘图对象。

曲线本身我们不会由单独的线条创建，而是使用一个 Polyline 对象，并为其分配相应的坐标对（Points）：

```csharp
Polyline polyline1 = new Polyline();
polyline1.Stroke = Brushes.Black;
polyline1.Points.Add(new Point(0, 50));
for (int i = 0; i < 100; i++)
{
  polyline1.Points.Add(new Point(i, 50 + Math.Sin(i + 2 * Math.PI / 100)));
  canvas1.Children.Add(polyline1);
}
```

对于那些对上述循环中晦涩的计算感到困惑的人：我们使用 100 个支撑点绘制曲线（Canvas 宽度为 100），通过 50+50+... 将正弦曲线在 WPF 坐标系中向下移动 50 个单位，设定振幅为 50，并使坐标系在垂直方向翻转。

变体 2 最初遵循相同的模式（绘制 X 轴）：

```csharp
Line l1 = new Line();
l1.X1 = 0; l1.Y1 = 50; l1.X2 = 100; l1.Y2 = 50;
l1.Stroke = Brushes.Black;
canvas2.Children.Add(l1);
```

现在我们不再通过单独计算来移动曲线，而是利用坐标变换的可能性（向下移动 50 个单位）：

```csharp
Polyline l = new Polyline();
l.RenderTransform = new TranslateTransform(0, 50);
l.Stroke = Brushes.Black;
l.Points.Add(new Point(0, 0));
for (int i = 0; i < 100; i++)
{
  l.Points.Add(new Point(i, -50 * Math.Sin(i * 2 * Math.PI / 100)));
  canvas2.Children.Add(l);
}
```

### 测试

启动后单击测试按钮。通过缩放窗体，您可以识别两种变体之间的差异：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_352_0.png)

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_352_1.png)

注意：在第二种情况（ViewBox）中，线条粗细也会随之缩放！

## R116 评估命令行参数

许多程序提供通过命令行向应用程序传递参数的可能性，无论是文件名还是用于显示或以后行为的选项。

在 WPF 应用程序中，您可以在 OnStartUp 方法或 Startup 事件中评估 StartupEventArgs 参数。Args 属性包含传递参数的列表。

### 界面

```xml
<Window x:Class="Programmparameter.Window1"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="Programmparameter auswerten" Height="179" Width="486">
    <StackPanel>
        <Label>Die übergebenen Parameter:</Label>
```

一个用于稍后显示的 ListBox：

```xml
<ListBox Name="ListBox1" />
</StackPanel>
</Window>
```

### 源代码

```
...
public partial class App : Application
```

