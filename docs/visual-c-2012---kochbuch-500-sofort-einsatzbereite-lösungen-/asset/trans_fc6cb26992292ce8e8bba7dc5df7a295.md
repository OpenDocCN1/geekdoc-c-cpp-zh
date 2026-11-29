

和位置数据一起更新：
websitelocal = websitelocal.Replace("Latitude",
pos.Coordinate.Latitude.ToString()).Replace(",", ".");
websitelocal = websitelocal.Replace("Longitude",
pos.Coordinate.Longitude.ToString()).Replace(",", ".");

我们显示 HTML 页面：
WebView1.NavigateToString(websitelocal);
});
}

> 注意：HTML 页面中包含一个 IFrame，在使用 Google 地图数据加载时会被填充。

## 源代码 (Google.html)

用于显示 Google 地图的 HTML 页面：

```
<!DOCTYPE html>
<html lang="en" xmlns="http://www.w3.org/1999/xhtml">
<head><meta charset="utf-8" /></head><title></title>
<body>
<iframe width="Width" height="Height" frameborder="0" scrolling="no" marginheight="0"
marginwidth="0" src="https://maps.google.de/maps?q=LatLong">
frameborder="0" scrolling="no" marginheight="0" marginwidth="0" src="https://maps.google.de/maps?q=LatLong&output=embed"></iframe>
</body>
</html>
```

您可以随时调整 IFrame 代码，并通过许多参数控制例如 Google 提供哪种地图视图、是否显示提示等。

> 注意：有关更多信息，请参阅 Google Maps API。

## 测试

最好直接在模拟器中启动应用。如果系统询问是否允许访问位置信息，请回答“是”。您也可以随时通过设置面板（权限/隐私/位置）进行此设置。

随后，在模拟器中点击设置当前位置的按钮。对于柏林市中心，您可以使用以下数据：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_548_0.png)

点击 `Standort festlegen` 后，地图应已在模拟器中出现：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_548_1.png)

### 备注

或者，您也可以使用 Bing 地图或 OpenStreetMap，但就我们的目的而言，Google 的 IFrame 解决方案最为合适。Google 还通过其 API 提供其他解决方案，因此您可以直接通过 HTTP 为特定区域检索图像（PNG、GIF、JPEG）：

http://maps.googleapis.com/maps/api/staticmap?center=52.520804,13.404947&zoom=18&size=640x640&sensor=false&format=png&maptype=satellite

上述调用的结果：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_549_0.png)

但是，如果您不使用 _Google 地图商业版_，则会受到大小限制（640x640），此时无法像在我们的示例程序中那样缩放或移动地图区域。

更多信息请见：

LINK: https://developers.google.com/maps/documentation/staticmaps/#URL_Parameters

## R172 实现暂停

这肯定是您多次遇到的任务：要向用户短暂显示某些内容，或延迟执行某个操作。以前有专门的暂停命令，但那已经是很久很久以前的事了，因此您需要寻找其他解决方案。

WinRT 在这里并没有让事情变得容易，界面应始终保持可操作（快速流畅...）。但同样，可以使用 _任务延迟_ 来实现。

### 界面

创建一个应用，并在起始页添加一个 _按钮_ 和一个 _进度环_：

```
<StackPanel Margin="120,50,50,0" Name="MainStack">
<Button Click="Button_Click_2">10 Sekunden Anzeige</Button>
<ProgressRing Name="ProgressRing1" Height="150" Width="150" />
...</StackPanel>
```

### 源代码

我们利用 async 和 await 的新可能性，结合 Task.Delay 方法：

```
private async System.Threading.Tasks.Task Pause(int zeit)
{
    await System.Threading.Tasks.Task.Delay(zeit);
}

private async void Button_Click_2(object sender, RoutedEventArgs e)
{
    ProgressRing1.IsActive = true;
    await Pause(10000);
    ProgressRing1.IsActive = false;
}
```

### 测试

启动应用并点击按钮。进度指示器应该可见，同时表单仍然可操作。

### 实现暂停

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_550_0.png)

## R173 全局响应按键输入

如果您的应用需要独立于当前显示的页面来响应特定按键，可以安装一个中央处理程序来承担此任务。以下示例展示了如何使用中央窗口实现此功能。

### 界面

创建一个至少包含两个页面的应用，并在页面之间添加基本导航：

```
...
<ScrollViewer VerticalScrollBarVisibility="Auto" HorizontalScrollBarVisibility="Auto"
	Grid.Row="1" ZoomMode="Disabled">
	<StackPanel Margin="120,50,0,0" Name="MainStack">
	<Button Click="Button_Click_2">Geh zur Seite 2</Button>
	</StackPanel>
</ScrollViewer>
...
```

注意：通过使用两个页面，您可以清楚地看到键盘评估是与页面无关的。

### 源代码 (BasicPage1.xaml.cs)

我们导航到第二个页面：

```
private void Button_Click_2(object sender, RoutedEventArgs e)
{
	this.Frame.Navigate(typeof(BasicPage2));
}
```

### 源代码 (App.xaml.cs)

引入用于显示 MessageDialog 的命名空间：

```
using Windows.UI.Popups;
...
	sealed partial class App : Application
	{
	...
	protected override void OnLaunched(LaunchActivatedEventArgs args)
	{
	...
		Window.Current.Activate();
		...
	}
	}
```

在显示应用时，我们也安装键盘处理程序：

```
Window.Current.CoreWindow.KeyUp += CoreWindow_KeyUp;
	}
```

如您所见，此处理程序由中央应用窗口提供，无论中央框架中显示哪个页面。

```
async void CoreWindow_KeyUp(Windows.UI.Core.CoreWindow sender,
	Windows.UI.Core.KeyEventArgs args)
```

按键评估您可能也从 WinRT 之前的时代所熟悉：

```
{
switch (args.VirtualKey)
{
    case Windows.System.VirtualKey.F1:
```

按下 F1 时，我们显示一条简短消息：

```
MessageDialog msgDlg = new MessageDialog("F1 wurde gedrückt!",
    "Wichtige Meldung");
var res = await msgDlg.ShowAsync();
break;
case Windows.System.VirtualKey.F2:
    // ...
    break;
} } ...
```

### 测试

启动应用后，您可以在页面之间导航。无论打开哪个页面，都可以随时评估功能键 F1。

### 备注

如果您想知道当前哪个页面处于活动状态，请按以下步骤操作：

```
...
MessageDialog msgDlg = new MessageDialog("F1 wurde auf der Seite " +
    (Window.Current.Content as Frame).CurrentSourcePageType.Name + " gedrückt!",
    "Wichtige Meldung");
var res = await msgDlg.ShowAsync();
...
```

运行时的结果：

### 重要消息

F1 已在页面 BasicPage1 上按下！

## R174 编程定时器

WPF 程序员已经熟悉它，这个 “新” 定时器名为 DispatcherTimer，需要通过几行 C# 代码来启动¹。

我们想显示一个每秒更新的进度条。当达到 60 秒的最大值时，应用程序将结束。

### 界面

一个简单的应用就足够了，将以下代码添加到起始页，以显示进度条和两个按钮：

```
...
<StackPanel Margin="120,50,50,80" Name="MainStack">
<ProgressBar Name="ProgressBar1" Maximum="60" Height="40"/>
<StackPanel Orientation="Horizontal" Margin="50" HorizontalAlignment="Center">
<Button Click="Button_Click_1">Start</Button>
<Button Click="Button_Click_3">Stop</Button>
</StackPanel>
</StackPanel>
...
```

### 源代码

在起始页中进行以下扩展：

```
public sealed partial class BasicPage1 : Timer_Bsp.Common.LayoutAwarePage
{
}
```

我们的中央 DispatcherTimer 实例：

```
DispatcherTimer tim = new DispatcherTimer();
```

```
public BasicPage1()
{
this.InitializeComponent();
}
```

我们为 Tick 事件分配一个事件处理程序：

```
tim.Tick += tim_Tick;
```

此外，还必须设置定时器间隔，最简单的方法如下（示例中为一秒）：

```
tim.Interval = new TimeSpan(0, 0, 1);
}
```

