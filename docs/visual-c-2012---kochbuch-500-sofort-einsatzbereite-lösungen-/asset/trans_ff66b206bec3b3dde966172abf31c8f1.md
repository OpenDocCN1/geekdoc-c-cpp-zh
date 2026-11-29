

此 TextBox 向我们显示标准输出：

```xml
<TextBox Height="23" HorizontalAlignment="Left" Margin="12,55,0,0" Name="textBox1"
    VerticalAlignment="Top" Width="249" Text="{Binding ElementName=calendar1,
    Path=SelectedDate, Mode=OneWay}" />
```

在这种情况下，我们利用通过 Language 属性预设语言设置的可能性：

```xml
<TextBox Height="23" HorizontalAlignment="Left" Margin="12,12,0,0" Name="textBox2"
    Text="{Binding ElementName=calendar1, Path=SelectedDate, Mode=OneWay}"
    VerticalAlignment="Top" Width="249" Language="de-DE" />
```

**注意：** 此变体在更高级别（即窗体）上可用。因此，该设置将被所有子元素继承。

我们的第三种变体利用通过 StringFormat 将输出精确调整为我们所需格式的可能性：

```xml
<TextBox Height="23" HorizontalAlignment="Left" Margin="12,97,0,0" Name="textBox3"
    Text="{Binding ElementName=calendar1, Path=SelectedDate, Mode=OneWay,
    StringFormat=dd. MMM yyyy}" VerticalAlignment="Top" Width="249" />
```

最后但同样重要的是，我们最后采用的变体是将德国语言设置与 StringFormat 格式化相结合：

```xml
<TextBox Height="23" HorizontalAlignment="Left" Language="de-DE" Margin="10,134,0,0"
    Name="textBox4" Text="{Binding ElementName=calendar1, Path=SelectedDate,
    Mode=OneWay, StringFormat=dd. MMM yyyy}" VerticalAlignment="Top" Width="249" />
</Grid>
</Window>

## 测试

启动并选择一个日期后，您应该在文本框中看到不同格式化的值：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_366_0.png)

注意：只有最后一种带有德语语言设置和 StringFormat 格式化的变体才能对输出拥有完全控制！

## R125 在 WPF 中使用计时器

你不会在工具箱中找到类似 Windows Forms 的 Timer 控件，但你仍然不必放弃使用它，如下面的配方所示。

### 界面

一个带有 Loaded 事件和居中放置的 Label 的简单启动页：

```xml
<Window x:Class="Timer_Bsp.MainWindow"
    ...
    Loaded="Window_Loaded" >
    ...
    <Grid>
        <Label HorizontalAlignment="Center" Margin="30" Name="label1"
            FontSize="22" />
    </Grid>
</Window>
```

### 源代码

首先引入以下命名空间，以稍微缩短写法：

```csharp
using System.Windows.Threading;
```

页面加载后，我们创建并启动计时器：

```csharp
private void Window_Loaded(object sender, RoutedEventArgs e)
{
    DispatcherTimer timer1 = new DispatcherTimer();
```

对于间隔，你可以使用不同的 TimeSpan 构造函数，下面这个允许你以毫秒传递值，这应该是你习惯的方式：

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

下面是周期性调用的实际事件：

```csharp
public void OnTimerTick(object o, EventArgs sender)
{
    label1.Content = DateTime.Now.ToString();
}
```

## 测试

启动后应已显示时间：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_368_0.png)

## R126 在任务结束时更新用户界面

一项常见的任务是响应任务结束。通常是将结果显示在屏幕上，或以其他方式处理任务结果。

在这种情况下，Task 的 ContinueWith 扩展方法非常合适，你可以向其传递一个委托/lambda 表达式，以及一个 TaskScheduler 对象。其妙处在于：你可以通过 FromCurrentSynchronizationContext 方法获取并使用当前 UI 线程的 TaskScheduler 对象。这样，所有来自 ContinueWith 的输出都将在用户界面上下文中执行，繁琐的 Invoke 调用完全可以省略。

### 界面

一个带有按钮和 ListBox 的简单窗口：

```xml
<Window x:Class="Task_Ende.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="MainWindow" Height="356" Width="525">
    <DockPanel>
        <Button DockPanel.Dock="Top" Content="Start" Name="button1" Click="button1_Click" />
        <ListBox Name="listBox1" />
    </DockPanel>
</Window>
```

### 源代码

在后台任务中检索目录¹ "C:\Windows\System32" 中的所有文件，并在所有文件检索完成后在 ListBox 中显示。

```csharp
...
using System.IO;
using System.Threading;
using System.Threading.Tasks;
...
...
private void button1_Click(object sender, EventArgs e)
{
```

我们获取 UI 线程的任务调度器：

```csharp
var uiSched = TaskScheduler.FromCurrentSynchronizationContext();
```

定义并启动新任务：

```csharp
Task.Factory.StartNew(() =>
{
    DirectoryInfo di = new DirectoryInfo(@"c:\windows\system32");
    Thread.Sleep(3000); // etwas Aktivität simulieren
})
```

返回值是文件名列表：

```csharp
return di.GetFiles();
```

任务结束时将执行以下操作（参数对应任务的返回值）：

```csharp
}).ContinueWith(t =>
{
    listBox1.Items.Clear();
})
```

计算任务返回值：

```csharp
foreach (FileInfo f in t.Result)
{
    listBox1.Items.Add(f.FullName);
}
```

注意：我们还必须指定合适的任务调度器：

```csharp
}), uiSched);
```

> 注意：程序执行最初将独立于任务结束继续进行，ContinueWith 中的操作将稍后异步调用。

## 测试

程序启动后，需要几秒钟才能在 ListBox 中显示所需文件。整个过程中界面均可操作，因为搜索在后台线程中执行。

## R127 从任务中更新用户界面

除了前一个配方中展示的在任务结束时更新用户界面的解决方案外，通常还需要从任务中持续显示数据。在这种情况下的解决方案是：创建另一个在 WPF 界面上下文中运行的任务。

### 界面

一个带有按钮和 ListBox 的简单窗口：

```xml
<Window x:Class="Task_Ende.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="MainWindow" Height="350" Width="525">
    <DockPanel>
        <Button DockPanel.Dock="Top" Content="Start" Height="23" Name="button1"
            Click="button1_Click" />
        <ListBox Name="listBox1" />
    </DockPanel>
</Window>
```

### 源代码

引入命名空间：

```csharp
using System.Threading;
using System.Threading.Tasks;
...
private void button1_Click(object sender, EventArgs e)
{
}
```

首先，我们获取界面的 TaskScheduler 对象：

```csharp
var uiSched = TaskScheduler.FromCurrentSynchronizationContext();
```

顺便提一下，我们还需要一个 CancellationToken（实际上我们并不需要它，但创建带有预设 TaskScheduler 的任务的参数列表要求此参数）：

```csharp
var token = Task.Factory.CancellationToken;
```

这里我们启动工作任务：

```csharp
Task.Factory.StartNew(() =>
{
 for (int i = 0; i < 10; ++i)
 {
```

我们希望在每次循环迭代时更新界面，为此创建一个在界面上下文中运行的新显示任务：

```csharp
Task.Factory.StartNew(() =>
 {
 listBox1.Items.Insert(0, "Wert von i = " + i.ToString());
 }, token, TaskCreationOptions.None, uiSched);
```

我们在工作任务中插入一个暂停：

```csharp
Thread.Sleep(1000); // etwas Aktivität simulieren
 }
```

工作任务结束后，我们还会显示一条完成消息：

```csharp
).ContinueWith(t =>
 {
 listBox1.Items.Insert(0, "Fertig");
 }, uiSched);
```

...

## 测试

启动程序后，您将在 ListBox 中周期性地看到中间结果，在此期间界面不会被阻塞：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_371_0.png)

你可以尝试将 Thread.Sleep 语句移到创建显示任务之前。你可能也会在 ListBox 中得到类似的结果（参见下图）。

