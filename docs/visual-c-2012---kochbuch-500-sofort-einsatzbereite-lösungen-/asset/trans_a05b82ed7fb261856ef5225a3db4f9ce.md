
```
try
{
    listBox1.Items.Add(file.FullName);
}
catch (Exception ex)
{
    MessageBox.Show(ex.Message);
    listBox1.Items.Add(file.Name);
}
}
```

### 测试

首先在浏览器模式下试试看。你会发现，你只能得到错误消息和纯文件名。同样，当你尝试将文件从桌面拖到应用程序上时，Out-Of-Browser应用程序也是如此：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_395_0.png)

但是，如果你将文件从“我的文档”文件夹拖到窗体上，将显示完整路径。你也可以直接访问该文件：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_395_1.png)

## R134 解析当前页面的查询字符串

如果你之前使用过Web应用程序，那么你肯定知道可以通过QueryString在单个网页之间传输信息。为此，在正常Web地址的末尾附加一个问号，后跟键/值对。键/值对之间用“&”字符分隔。

### 界面

一个带有ListBox的标准页面。

### 源代码

```
Namespace einbinden:
using System.Windows.Browser;
...
private void UserControl_Loaded(object sender, RoutedEventArgs e)
{
}

HtmlPage.Document.QueryString ist ein Dictionary mit allen Key/Value-Paaren, die als Query-String übergeben wurden:
foreach (KeyValuePair<string, string> p in HtmlPage.Document.QueryString)
{
    ListBox1.Items.Add(p.Key + " : " + p.Value);
}
}
```

### 测试

使用一些参数调用页面（例如参见下图），并显示这些值：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_396_0.png)

## R135 在Silverlight中打印文档

长期以来一直被期盼，并在版本4中终于集成，Silverlight除了许多其他有用的功能外，还提供了一种打印功能，至少满足了有意义输出的基本要求。

### 界面

创建一个新的Silverlight应用程序，并在必需的MainPage.xaml之外，向项目中添加Page1.xaml和Page2.xaml。

我们将直接使用这两个页面进行输出，向Page1添加两个Label元素，向Page2添加一些任意控件。

MainPage的大致外观应如下所示：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_397_0.png)

在运行时，我们将复制Page1中的输入，然后打印Page1。

### 源代码

```
Der notwendige Namespace:
using System.Windows.Printing;
...
public partial class MainPage : UserControl
{
}
Für die Druckausgabe nutzen wir eine laufende Nummer, so können wir später die einzelnen Seiten auseinanderhalten:
int pagenumber;
Wir starten die Druckausgabe:
private void button1_Click(object sender, RoutedEventArgs e)
{
}
```

首先创建一个PrintDocument并分配中央输出事件：

```csharp
PrintDocument doc = new PrintDocument();
doc.PrintPage += doc_PrintPage;
```

我们也可以通过一个事件过程来响应打印启动：

```csharp
doc.BeginPrint += doc_BeginPrint;
```

启动打印：

```csharp
doc.Print("Mein erster Test");
}
```

在打印开始时，我们将页码设置为1：

```csharp
void doc_BeginPrint(object sender, BeginPrintEventArgs e)
{
    pagenumber = 1;
}
```

此事件将为每个要打印的页面调用：

```csharp
void doc_PrintPage(object sender, PrintPageEventArgs e)
{
```

我们要打印哪一页：

```csharp
switch (pagenumber)
{
```

创建页面并将其分配给PageVisual属性：

```csharp
case 1:
    Page1 s1 = new Page1();
    s1.label2.Content = this.textBox1.Text + " " + this.textBox2.Text;
    e.PageVisual = s1;
    break;
```

这里是第2页，它在第二次调用事件方法时创建：

```csharp
case 2:
    e.PageVisual = new Page2();
    break;
}
```

递增页码：

```csharp
pagenumber++;
```

只要页码计数器小于3，我们就还有页面：

```csharp
e.HasMorePages = (pagenumber < 3);
}
}
}
```

### 测试

启动后，你应该先在文本框中输入一些内容，随后可以触发打印。首先应该出现打印机选择对话框（出于安全原因，此处单击确定，将输出两页。下面的PDF显示了我们示例程序在Acrobat PDF Writer上的输出：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_399_0.png)

## R136 打印Webcam截图

自Silverlight 4以来，对于有抱负的程序员来说，访问用户的Webcam（如果有）也不再是问题。

### 界面

创建一个新的Silverlight应用程序，并为界面添加以下XAML代码：

```xaml
<UserControl x:Class="Webcam.MainPage"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
mc:Ignorable="d"
d:DesignHeight="300" d:DesignWidth="400"
<StackPanel>
<StackPanel Orientation="Horizontal">
<Button Content="START" Name="button1" Width="100" Click="button1_Click" />
<Button Content="STOP" Name="button2" Width="100" Click="button2_Click" />
<Button Content="Screenshot" Name="button3" Width="100" Click="button3_Click" />
<Button Content="Print" Name="button4" Width="100" Click="button4_Click" />
Visibility="Collapsed"/>
</StackPanel>
<Rectangle Name="rectangle1" Fill="LightGray" Width="640" Height="480"/>
</StackPanel>
</UserControl>
```

本质上，我们的应用程序由一系列按钮组成，其含义可以从描述中看出，还有一个Rectangle控件，我们在其中持续显示Webcam的当前图像。

只有在生成截图后，我们才会显示按钮4。

### 源代码

```csharp
using System.Windows.Shapes;
using System.Windows.Printing;
...
public partial class MainPage: UserControl
{
```

创建一些核心对象：

```csharp
CaptureSource webcam = null;
ImageBrush img = new ImageBrush();
PrintDocument pd = new PrintDocument();
```

Webcam是我们最重要的对象，用于控制Webcam。在ImageBrush img中，我们将在打印前暂时存储截图。PrintDocument pd使我们能够访问打印机对象。

Windows Forms程序员在这里不会期待太多新内容，通过PrintPage事件，你可以生成一个或多个页面。与GDI+输出不同，这次不会在打印机上执行绘图操作，而是像WPF窗体一样，将相应的嵌套元素分配给各个页面。

首先还要为PrintPage分配事件处理程序：

```csharp
public MainPage()
{
    InitializeComponent();
    pd.PrintPage += new EventHandler<PrintPageEventArgs>(pd_PrintPage);
}
```

单击启动按钮后，准备工作开始：

```csharp
private void button1_Click(object sender, RoutedEventArgs e)
{
```

如果未分配任何对象：

```csharp
if (webcam == null)
{
```

我们尝试启用对Webcam的访问（用户对话框参见测试）：

```csharp
if (CaptureDeviceConfiguration.AllowedDeviceAccess ||
CaptureDeviceConfiguration.RequestDeviceAccess())
{
```

将分配默认设备（这可以在Silverlight配置中自由选择）：

```csharp
VideoCaptureDevice device =
CaptureDeviceConfiguration.GetDefaultVideoCaptureDevice();
if (device != null)
{
    webcam = new CaptureSource();
    webcam.VideoCaptureDevice = device;
```

图像将异步捕获，成功时将触发以下事件：

```csharp
webcam.CaptureImageCompleted += new
EventHandler<CaptureImageCompletedEventArgs>(
webcam_CaptureImageCompleted);
```

我们启动Webcam或捕获：

```csharp
webcam.Start();
```

通过VideoBrush，将生成的视频显示在我们界面的Rectangle元素中：

```csharp
VideoBrush brush = new VideoBrush();
brush.Stretch = Stretch.Uniform;
brush.SetSource(webcam);
rectangle1.Fill = brush;
}
}
```

如果摄像头已分配但当前未运行，我们将重新启动它：

```csharp
else webcam.Start();
}
```
