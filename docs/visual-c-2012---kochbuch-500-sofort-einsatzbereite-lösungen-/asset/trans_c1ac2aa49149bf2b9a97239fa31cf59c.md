
注意：通过拖放将一小张图形添加到项目中（解决方案资源管理器），我们稍后将用它作为按钮。

## 源代码

我们使用窗体构造函数来初始化我们的界面：

```csharp
public partial class Window1 : Window
{
    public Window1()
    {
        InitializeComponent();
    }
}
```

首先插入一个中心 StackPanel：

```csharp
StackPanel sp = new StackPanel();
```

设置边距：

```csharp
sp.Margin = new Thickness(10, 5, 20, 5);
```

设置背景颜色：

```csharp
sp.Background = Brushes.Bisque;
```

为 Window 分配内容：

```csharp
this.Content = sp;
```

插入并配置 ListBox：

```csharp
ListBox lb = new ListBox();
lb.Name = "lb1";
lb.Items.Add("Zeile 1");
lb.Items.Add("Zeile 2");
lb.Items.Add("Zeile 3");
lb.Items.Add("Zeile 4");
lb.Foreground = Brushes.Blue;
lb.Margin = new Thickness(4);
```

分配事件处理程序：

```csharp
lb.SelectionChanged += new SelectionChangedEventHandler(lb_SelectionChanged);
```

将中心 StackPanel 分配为子元素：

```csharp
sp.Children.Add(lb);
```

插入带图形的 Button：

```csharp
Button btn = new Button();
btn.HorizontalAlignment = HorizontalAlignment.Center;
btn.Height = 120;
```

Button 中又包含一个带文本和图形的 StackPanel：

```csharp
StackPanel sp2 = new StackPanel();
```

## 按钮的图形：

```csharp
Image img = new Image();
```

## 从资源加载图形：

```csharp
img.Source = new BitmapImage(new Uri("pack://application:,,,/flash.png"));
img.Stretch = Stretch.None;
sp2.Children.Add(img);
```

## 为按钮分配文本：

```csharp
Label la = new Label();
la.HorizontalContentAlignment = HorizontalAlignment.Center;
la.Content = "Hallo!";
sp2.Children.Add(la);
```

## 分配事件处理程序：

```csharp
btn.Content = sp2;
btn.Click += new RoutedEventHandler(btn_Click);
```

## 将 Button 插入 StackPanel：

```csharp
sp.Children.Add(btn);
```

## 这里我们一次生成多个按钮：

```csharp
StackPanel sp3 = new StackPanel();
sp3.Orientation = Orientation.Horizontal;
for (int i = 0; i < 9; i++)
{
    Button btnx = new Button();
    btnx.Name = "button" + i.ToString();
    btnx.Content = "Button " + i.ToString();
    btnx.Click += new RoutedEventHandler(btnx_Click);
    sp3.Children.Add(btnx);
}
sp.Children.Add(sp3);
```

以下是为上述注册事件的事件处理程序，请注意类型化，以便访问对象属性：

```csharp
void btn_Click(object sender, RoutedEventArgs e)
{
    MessageBox.Show("Klick auf " + (sender as Button).Content);
}
```

```csharp
void btn_Click(object sender, RoutedEventArgs e)
{
    MessageBox.Show("Hallo User");
}
```

这里同样重要的是类型化，以确定 ListBox 中的当前行：

```csharp
void lb_SelectionChanged(object sender, SelectionChangedEventArgs e)
{
    MessageBox.Show("Ausgewählte Zeile : " +
    (sender as ListBox).SelectedIndex.ToString());
}
```

## 测试

运行时的界面视图：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_336_0.png)

## R107 在 WPF 中按比例显示图形

您肯定知道可以使用 Image 元素显示图形。但是，如果图形不适合窗口的现有空间，或者您必须考虑图形的比例，该怎么办？

ViewBox 可以帮助您，它可以对包含的 Image（或任何其他元素）进行缩放，例如按比例缩小以在 ViewBox 的可用空间中显示图形。下表显示了负责此操作的 Stretch 属性对包含图形外观的影响：

| Stretch | 示例 | 说明 |
| :--- | :--- | :--- |
| None | [图：带地球仪的窗口] | 图形以原始大小显示。如果空间不足，图形会被截断。如果图形小于 ViewBox，默认情况下图形居中。 |
| Fill | [图：带扭曲地球仪的窗口] | 图形不考虑比例缩放到 ViewBox 中。 |
| Uniform | [图：带地球仪的窗口] | 图形按比例缩放，以便完全显示在客户区中。 |
| UniformToFill | [图：带裁剪地球仪的窗口] | 图形按比例缩放，但 ViewBox 会被完全填充。在此过程中，图形的大部分通常会被截断。 |

一个小测试程序将向您演示操作方法。

## 界面 (XAML)

一个用于选择 Stretch 模式的小“工具栏”：

```xml
<Window x:Class="Skalieren.Window1"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="Skalieren" Height="300" Width="300">
<DockPanel>
```

```xml
<StackPanel DockPanel.Dock="Top" Orientation="Horizontal">
<Label Stretch="<Label>
<ComboBox Name="combo1" SelectionChanged="ComboBox_SelectionChanged">
<ComboBoxItem Name="None">ComboBoxItem>
<ComboBoxItem Name="Fill">ComboBoxItem>
<ComboBoxItem Name="Uniform">ComboBoxItem>
<ComboBoxItem Name="UniformToFill">ComboBoxItem>
</ComboBox>
</StackPanel>
```

这里是 ViewBox：

```xml
<Viewbox Stretch="Fill" Name="view1">
```

图形从资源加载（如有需要请调整名称）：

```xml
<Image Name="Image1" Source="Turtle.jpg" />
<Viewbox>
<DockPanel>
</Window>
```

**注意：** 通过拖放将图形（例如 Turtle.jpg）添加到项目中，以便将其作为资源嵌入并在程序中使用。

## 源代码

对 ComboBox_SelectionChanged 事件的求值：

```csharp
private void ComboBox_SelectionChanged(object sender, SelectionChangedEventArgs e)
{
    switch (combo1.SelectedIndex)
    {
        case 0: view1.Stretch = Stretch.None;
            break;
        case 1: view1.Stretch = Stretch.Fill;
            break;
        case 2: view1.Stretch = Stretch.Uniform;
            break;
        case 3: view1.Stretch = Stretch.UniformToFill;
            break;
    }
}
```

## 备注

- 启动后，图形最初以原始大小显示，通过 ComboBox 为 Stretch 属性选择新值并观察影响。
- 还请参阅以下配方 R108，了解如何在 Scroll-Viewer 中显示图形！

## R108 在运行时从文件加载图形

并非在所有情况下，您都能将所有图形作为资源集成到 WPF 应用程序中。例如，当您想要实现一个图形查看器，用户应使用 OpenFile 对话框打开任意图形文件时。一个示例演示了操作方法。

## 界面 (XAML)

一个“工具栏”：

```xml
<Window x:Class="GrafikViewer.Window1"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="Window1" Height="380" Width="380">
<DockPanel>
</DockPanel>
</Window>
```

```xml
<StackPanel DockPanel.Dock="Top" Orientation="Horizontal">
<Button Click="Button_Click" Laden/Button>
</StackPanel>
```

我们将 Image 放入 ScrollViewer，这样也可以方便地查看大图形：

```xml
<ScrollViewer HorizontalScrollBarVisibility="Auto" Name="sv1">
<Image Stretch="None" Name="img1"></Image>
</ScrollViewer>
</DockPanel>
</Window>
```

注意：我们通过代码集成文件对话框。

## 源代码

不幸的是，WPF 尚未拥有自己的对话框，因此我们只能使用“老派的”文件对话框：

```csharp
using Microsoft.Win32;
...
private void Button_Click(object sender, RoutedEventArgs e)
{
    OpenFileDialog dlg = new OpenFileDialog();
    if (dlg.ShowDialog() == true) img1.Source = new BitmapImage(new Uri(dlg.FileName));
}
```

## 测试

启动应用程序后，您可以通过“加载”按钮调用文件对话框并选择一张图片：
