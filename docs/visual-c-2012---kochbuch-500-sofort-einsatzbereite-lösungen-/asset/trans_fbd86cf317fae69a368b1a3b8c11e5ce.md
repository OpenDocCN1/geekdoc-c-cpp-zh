

## 编程接收器

接收器设置数据通道的名称，通过事件响应传入的消息，并用答复进行确认。

### 界面

仅有一个 ListBox 用于显示传入的消息：

```xaml
<UserControl x:Class="Datenaustausch.MainPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    d:DesignHeight="724" d:DesignWidth="468" Loaded="UserControl_Loaded">
    <Grid x:Name="LayoutRoot" Background="AliceBlue">
        <TextBlock FontSize="28" HorizontalAlignment="Left" Margin="10,10,0,0" Name="textBlock1"
            Text="Client" Width="367" Height="216" VerticalAlignment="Top" />
        <ListBox Height="198" HorizontalAlignment="Left" Margin="10,54,0,0" Name="ListBox1"
            VerticalAlignment="Top" Width="363" />
    </Grid>
</UserControl>
```

### 源代码

引入命名空间：

```csharp
using System.Windows.Messaging;
...
public partial class MainPage : UserControl
{
}
```

创建一个 LocalMessageReceiver 实例并设置数据通道的名称：

```csharp
LocalMessageReceiver receiver = new LocalMessageReceiver("xyz");
```

我们定义传入消息的事件例程，并“监听”第一条消息：

```csharp
private void UserControl_Loaded(object sender, RoutedEventArgs e)
{
    messageReceiver.MessageReceived += messageReceiver_MessageReceived;
    messageReceiver.Listen();
}
```

传入消息的事件例程：

```csharp
void messageReceiver_MessageReceived(object sender, MessageReceivedEventArgs e)
{
```

我们修改消息并将其发送回去：

```csharp
listBox1.Items.Insert(0, "Message: " + e.Message + "\r\n");
e.Response = e.Message.ToLower();
```

```csharp
listBox1.Items.Insert(0, "Antwort: " + e.Response + "\r\n");
```

## 调整和测试 ASP.NET 测试网站

为了能够有意义地测试示例，我们需要在网页中显示两个 Silverlight 应用程序。将生成的两个 .aspx 文件之一重命名为 Index.aspx 并打开它。

复制发送器插件的完整 <object> 标签，并为接收器进行调整：

```html
...
<body>
    <form id="form1" runat="server" style="height:100%">
        <div id="Div1">
            <object data="data:application/x-silverlight-2," type="application/x-silverlight-2"
                width="100%" height="100%">
                <param name="source" value="ClientBin/Silver.xap"/>
                <param name="onError" value="onSilverlightError" />
            </object>
        </div>
        ...
        </object><iframe id="Iframe"
            style="visibility:hidden;height:8px;width:0px;border:0px"></iframe></div>
        <div id="SilverlightControlHost">
            <object data="data:application/x-silverlight-2," type="application/x-silverlight-2"
                width="100%" height="100%">
                <param name="source" value="ClientBin/Datenaustausch.xap"/>
                <param name="onError" value="onSilverlightError" />
            </object>
        </div>
        ...
    </div>
    </form>
</body>
...
```

经过此调整后，两个控件应在 ASP.NET 页面中显示。

> 注意：启动项目时，必须调整显示浏览器的地址栏，我们需要 Index.aspx 页面！

如果调用成功，您可以在发送器（服务器）中输入一些文本，并按 Enter 键发送到接收器（客户端）。

答复应出现在 ListBox 中：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_436_0.png)

## R143 在 Silverlight 中使用计时器

你在工具箱中找不到类似 Windows Forms 的计时器控件，但你不必放弃，如下面的配方所示。

### 界面

一个带有 Loaded 事件和居中放置的 Label 的简单启动页：

```xaml
<UserControl x:Class="Timer_Bsp.MainPage"
    ...
    Loaded="UserControl_Loaded">
<Grid x:Name="LayoutRoot" Background="White">
    <dataInput:Label HorizontalAlignment="Center" Margin="30" Name="label1"
        FontSize="22" />
```

```xaml
</Grid>
</UserControl>
```

### 源代码

首先引入以下命名空间，以稍微缩短写法：

```csharp
using System.Windows.Threading;
```

页面加载后，我们创建并启动计时器：

```csharp
private void UserControl_Loaded(object sender, RoutedEventArgs e)
{
    DispatcherTimer timer1 = new DispatcherTimer();
}
```

对于间隔，您可以使用各种 TimeSpan 构造函数，下面这个提供了以毫秒传递值的可能性，如您所习惯的那样：

```csharp
timer1.Interval = new TimeSpan(0, 0, 0, 0, 1000);
```

分配事件方法：

```csharp
timer1.Tick += new EventHandler(OnTimerTick);
```

启动计时器：

```csharp
timer1.Start();
}
```

这里是周期性调用的实际事件：

```csharp
public void OnTimerTick(object o, EventArgs sender)
{
    label1.Content = DateTime.Now.ToString();
}
```

### 测试

启动后应已显示时间：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_437_0.png)

## R144 打开更多对话框窗口

你是否厌倦了在项目实现中总是只能使用一个活动窗口？如果是，自 Silverlight 5 起，你可以找到以可实例化的 Windows 类形式的这个问题的可行解决方案。

> 注意：此示例的前提是作为 Out-of-Browser 应用程序运行的全信任应用程序。

### 界面 (MainPage)

仅有一个用于显示额外窗口的按钮和一个用于显示当前窗口列表的按钮。

### 源代码 (MainPage.xaml.cs)

```csharp
...
public partial class MainPage : UserControl
{
```

我们显示一个新窗口：

```csharp
private void Button_Click(object sender, RoutedEventArgs e)
{
```

我们在此测试必不可少的前提条件：

```csharp
if (Application.Current.IsRunningOutOfBrowser &&
Application.Current.HasElevatedPermissions)
{
```

创建 Window 实例（通过 XAML 编辑器无法创建此类窗口）：

```csharp
Window win = new Window();
```

配置 Window：

```csharp
win.Width = 450;
win.Height = 320;
win.Title = "Ein frei schwebendes Fenster";
win.WindowState = WindowState.Normal;
win.TopMost = true;
```

我们用 UserControl 填充 Window：

```csharp
SilverlightControl cl = new SilverlightControl();
```

> 注意：警告：我们已将以下属性 ParentWindow 添加到 UserControl 本身，我们绝对需要它：

```csharp
cl.ParentWindow = win;
win.Content = cl;
```

显示 Window：

```csharp
win.Show();
}
```

否则

或者显示一条错误消息：

```csharp
MessageBox.Show(
    "Funktioniert nur als Out-of-Browser-Anwendung mit höherer Vertrauensstellung");
}
```

显示打开的窗口列表：

```csharp
private void Button_Click_2(object sender, RoutedEventArgs e)
{
    ListBox.Items.Clear();
    foreach (var w in Application.Current.Windows)
    {
        ListBox.Items.Add((w as Window).Title);
    }
}
```

### 界面 (SilverlightControl1)

任意内容和一个用于关闭窗口的按钮。

### 源代码 (SilverlightControl1.xaml.cs)

```csharp
public partial class SilverlightControl1 : UserControl
{

}
```

我们自定义的属性 ParentWindow：

```csharp
private Window _parent;
public Window ParentWindow
{
    get { return _parent; }
    set { _parent = value; }
}
```

只有借助此属性，我们才能访问 UserControl 的周围窗口，并因此关闭窗口：

```csharp
private void Button_Click_1(object sender, RoutedEventArgs e)
{
```

```csharp
_parent.Close();

... 
} 
```

### 测试

不要忘记通过项目选项设置目标类型“Out-of-Browser 应用程序”并为其请求更高的信任级别。然后启动应用程序并创建额外窗口或显示窗口列表。

### 备注

您已经注意到，从 UserControl 访问父窗口只能通过一个技巧，即一个名为 ParentWindow 的自定义属性来实现。这当然不是圆满的解决方案。多显示器支持也令人不满意。创建模态窗口也是如此。

## R145 在客户端保存文件

除了可以将数据存储在客户端的隔离存储中之外，还有一种选项，但需要用户的明确干预，即，您显示一个“保存文件”对话框，如果用户确认它，您可以在所选目录中创建一个文件。

### 界面

仅有一个用于触发操作的按钮。

### 源代码

```csharp
using System.IO;
```

向按钮添加以下事件处理程序：

```csharp
private void button2_Click(object sender, RoutedEventArgs e)
{
}
```

实例化对话框：

```csharp
SaveFileDialog dlg = new SaveFileDialog();
```

显示对话框并评估返回值：

```csharp
if (dlg.ShowDialog() == true)
{

