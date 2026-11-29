

打开的应用程序菜单：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_387_0.png)

组3中的集成菜单：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_387_1.png)

分组列表显示：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_388_0.png)

## 备注

你可能也会注意到，当前的Ribbon库中，开发者的初始热情似乎过早耗尽，因此缺少一些功能，其他功能存在缺陷等。相关维护似乎也不再进行。

可以在以下地址找到一个有意义的（免费）替代方案：

链接：http://fluent.codeplex.com/

## R130 使用WPF图表控件

对于这个必要的控件，微软开发人员似乎也没有花足够的时间，因为在Visual Studio 2012中该组件仍未包含，你可以在以下地址找到它：

链接：http://wpf.codeplex.com/releases/view/40535

或者通过NuGet中的“WPF Toolkit”获取。

### 界面

安装后，将对System.Windows.Controls.DataVisualization.Toolkit的引用绑定到你的项目中（项目|添加引用）。

将以下指令添加到你的窗体中：

```
<Window x:Class="WpfApplication2.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="MainWindow" Height="350" Width="525">
```

引入命名空间：

```
xmlns:tk="clr-namespace:System.Windows.Controls.DataVisualization.Charting;
    assembly=System.Windows.Controls.DataVisualization.ToolKit"
Title="MainWindow" Height="350" Width="525">
<Grid>
```

创建图表：

```
<tk:Chart Name="Chart1" Title="Kuchendiagramm">
    <tk:PieSeries DependentValuePath="Value" IndependentValuePath="Key"
        ItemsSource="{Binding}" IsSelectionEnabled="True" />
</tk:Chart>
</Grid>
</Window>
```

### 源代码

```
...
public MainWindow()
{
    InitializeComponent();
```

我们创建一个简单的Dictionary列表，并用一些数据填充它：

```
Dictionary<string, int> liste = new Dictionary<string, int>();
liste.Add("Dollar", 2733);
liste.Add("Pfund", 687);
liste.Add("Euro", 1344);
liste.Add("Taler", 280);
```

现在可以将这些数据分配给图表：

```
this.DataContext = liste;
}
...
```

### 测试

启动后，所需的饼图即会出现（参见下图）。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_390_0.png)

## 备注

请谅解，我们在此无法详尽介绍所有图表类型及其属性。在互联网上，你可以找到一些多多少少有参考价值的示例，用于使用此库。

## Silverlight

## R131 将焦点设置到Silverlight插件上

对于Silverlight用户来说，在调用网页后不必每次都拿起鼠标才能进行输入，这无疑是一种便利。因此，你应根据需要将焦点预先设置到相关控件上。我们将展示如何操作。

### 界面

仅包含一个带有TextBox的MainPage。

### 源代码

在创建窗体时，我们为Loaded事件指定事件处理程序：

```csharp
public partial class MainPage: UserControl
{
    public MainPage()
    {
        InitializeComponent();
        this.Loaded += new RoutedEventHandler(MainPage_Loaded);
    }
}
```

页面完全加载后，我们首先将浏览器焦点设置到插件上，随后可以为包含的控件分配焦点：

```csharp
void MainPage_Loaded(object sender, RoutedEventArgs e)
{
    HtmlPage.Plugin.Focus();
    textBox1.Focus();
}
```

就这些，无需更多操作。

## R132 实现对剪贴板的访问

自Silverlight 4版本起，也可以通过系统剪贴板进行数据交换。虽然这仅限于纯文本，但仍然比之前完全没有剪贴板的解决方案要好。

### 界面

设计一个带有两个按钮和一个TextBox的简单界面：

```
<StackPanel>
    <StackPanel Orientation="Horizontal">
        <Button Name="button1" Content="Copy" Click="button1_Click"/>
        <Button Name="button2" Content="Paste" Click="button2_Click"/>
    </StackPanel>
    <StackPanel>
        <TextBox Name="textBox1" AcceptsReturn="True" VerticalScrollBarVisibility="Visible"
        TextWrapping="Wrap" Height="177" />
    </StackPanel>
</StackPanel>
```

### 源代码

```
...
public partial class MainPage: UserControl
...
    private void button1_Click(object sender, RoutedEventArgs e)
    {
    }
```

你可以使用两个静态方法Clipboard.SetText和Clipboard.GetText来访问剪贴板：

```
try
{
    Clipboard.SetText(textBox1.Text);
}
catch (Exception ex)
{
    MessageBox.Show(ex.Message);
}

private void button2_Click(object sender, RoutedEventArgs e)
{
    try
    {
        textBox1.SelectedText = Clipboard.GetText();
    }
    catch (Exception ex)
    {
        MessageBox.Show(ex.Message);
    }
}
```

注意：在这里你不幸的是不能省略错误处理，如你在测试中将会发现。

### 测试

启动应用程序后，你应该先输入一些文本，然后尝试访问剪贴板。无论如何，你都会看到一个安全对话框，它会向用户请求必要的许可：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_393_0.png)

如果用户拒绝访问，将发生运行时错误，但我们已有先见之明地提前捕获了该错误。

## R133 实现拖放支持

在Windows Forms或WPF应用程序中轻松实现的功能，长期以来对Silverlight程序员来说是被禁止的——这里指的是从资源管理器评估拖放事件并根据需要访问相应文件的可能性。

自Silverlight 4起，你至少可以部分享受这一功能，但需要注意一些限制。

首先，你必须区分浏览器应用程序和脱机应用程序。前者虽然接收事件并允许确定纯文件名，但访问路径会被拒绝。使用权限提升的脱机应用程序，你可以访问完整路径，从而访问物理文件，前提是你访问个人文档（我的图片、我的文档等）。

下面的小示例展示了操作方法。

### 界面

一个简单的MainPage就足够了，在其Grid中插入一个ListBox用于显示文件名。将Grid的AllowDrop属性设置为True：

```
<Grid x:Name="LayoutRoot" AllowDrop="True" Drop="LayoutRoot_Drop">
    <ListBox Height="100" Name="listBox1" VerticalAlignment="Top" Background="{x:Null}"
    FontSize="14" />
    <sdk:Label Height="44" HorizontalAlignment="Left" Margin="110,133,0,8" Name="label1"
    VerticalAlignment="Top" Width="189" Content="Drag &amp; Drop" FontSize="26" />
</Grid>
<Grid.Background>
    <LinearGradientBrush EndPoint="0.5,1" StartPoint="0.5,0">
    <GradientStop Color="#6c200080" Offset="0" />
    <GradientStop Color="White" Offset="0.897" />
</LinearGradientBrush>
</Grid.Background>
</Grid>
</UserControl>
```

注意：将应用程序配置为脱机应用程序，并在脱机属性中标记提升权限选项。

### 源代码

```csharp
using System.IO;
...
public partial class MainPage: UserControl
{
...
}
```

通过Drop事件，我们响应文件的放置：

```
private void LayoutRoot_Drop(object sender, DragEventArgs e)
{
```

首先获取文件列表：

```
FileInfo[] files = (FileInfo[])e.Data.GetData(System.Windows.DataFormats.FileDrop);
```

显示信息并进行相应的错误处理（访问FullName时权限受限）：

```
foreach (FileInfo file in files)
{
```

