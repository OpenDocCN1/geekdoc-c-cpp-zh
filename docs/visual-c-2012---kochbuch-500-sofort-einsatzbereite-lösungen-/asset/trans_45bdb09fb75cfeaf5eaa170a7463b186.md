

将“按钮 2”与 Esc 键关联：
```csharp
msgdlg.CancelCommandIndex = 1;
```

显示对话框：
```csharp
var res = await msgdlg.ShowAsync();
```

按 CommandID 进行评估：
```csharp
ListBox1.Items.Insert(0, "Gewählt: " + res.Id);
```
...
单击其中一个按钮后，将返回 "1" 或 "2"。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_541_0.png)

并非所有人都会对前面示例中显示的解决方案感到满意，愿意的话，也可以使用 Lambda 表达式或方法来评估按钮。下面两个示例展示了具体做法：

```csharp
async private void Button_Click_4(object sender, RoutedEventArgs e)
{
    MessageDialog msgdlg = new MessageDialog("Wählen Sie eine der Tasten",
        "Die Qual der Wahl");
}
```

借助 Command 参数，可以在 Lambda 表达式中确定标签和可选的 CommandID：

```csharp
msgdlg.Commands.Add(new UICommand("Taste 1", (c) =>
{
    ListBox1.Items.Insert(0, "Taste [" + c.Label + "] wurde gedrückt!");
}));
msgdlg.Commands.Add(new UICommand("Taste 2", (c) =>
{
    ListBox1.Items.Insert(0, "Taste [" + c.Label + "] wurde gedrückt!");
}));
msgdlg.DefaultCommandIndex = 0;
msgdlg.CancelCommandIndex = 1;
var res = await msgdlg.ShowAsync();
ListBox1.Items.Insert(0, "Gewählt: " + res.Id);
```

注意：在上述示例中不会返回任何 CommandId，我们也未定义任何 CommandId。

```csharp
async private void Button_Click_5(object sender, RoutedEventArgs e)
{
    MessageDialog msgDlg = new MessageDialog("Wählen Sie eine der Tasten",
    "Die Qual der Wahl");
}
```

我们分配一个方法调用（带 CommandId）：

```csharp
msgDlg.Commands.Add(new UICommand("Taste 1",
new UICommandInvokedHandler(this, "CommandInvokedHandler"), "MeineID"));
```

此处不带 CommandId：

```csharp
msgDlg.Commands.Add(new UICommand("Taste 2",
new UICommandInvokedHandler(this, "CommandInvokedHandler")));
msgDlg.DefaultCommandIndex = 0;
msgDlg.CancelCommandIndex = 1;
var res = await msgDlg.ShowAsync();
ListBox.Items.Insert(0, "Gewählt: " + res.Id);
}
```

用于评估按钮的方法：

```csharp
private void CommandInvokedHandler(IUICommand command)
{
    ListBox.Items.Insert(0, "Taste [" + command.Label + "] wurde gedrückt!");
    ListBox.Items.Insert(0, "ID ist [" + command.Id + "]");
}
...
```

## 备注

- 基本上应当注意，当对话框出现时，您的应用很可能位于前台（否则应用处于挂起模式）。因此，您无法从“后台”发出提示消息。
- 仅对需要直接且立即的用户干预的重要决策使用对话框。
- 仅显示对后续程序执行有意义的重要消息/错误消息。
- 对于一般状态消息等，最好使用所谓的弹出通知，而不是 MessageDialog。
- 若要在对话框中进行输入等操作，也可以使用弹出控件。

## R168 从线程访问界面

在处理各种系统事件时，您经常需要从当前后台线程访问用户界面。如果直接尝试，将会收到运行时错误作为“奖励”。使用页面调度器可以解决此问题，如下面的小代码示例所示：

```csharp
await this.Dispatcher.RunAsync(CoreDispatcherPriority.Normal, () =>
{
    EinstellungenAnzeigen();
});
```

Lambda 表达式内的所有调用都可以直接与页面的界面元素进行交互。

若想了解完整上下文，应仔细查看以下配方：

- R171 使用 Google 地图的位置坐标

## R169 在运行时分配样式

通常，您会在设计时设计界面，并在此过程中为控件分配样式。结果可能是如下的 XAML 代码：

```xaml
<TextBlock Name="TextBlock" Style="{StaticResource BasicTextStyle}">Beispieltext</TextBlock>
```

在此例中，相关样式来自文件 /Common/StandardStyle.xaml：

```xaml
...
<Style x:Key="BasicTextStyle" TargetType="TextBlock">
    <Setter Property="Foreground" Value="{StaticResource ApplicationForegroundThemeBrush}"/>
    <Setter Property="FontSize" Value="{StaticResource ControlContentThemeFontSize}"/>
    <Setter Property="FontFamily" Value="{StaticResource ContentControlThemeFontFamily}"/>
    <Setter Property="TextTrimming" Value="WordEllipsis"/>
    <Setter Property="TextWrapping" Value="Wrap"/>
</Style>
...
```

如您所见，此样式会影响一系列属性，否则您需要在控件内单独设置这些属性。

在运行时，可以按如下方式分配属性：

```csharp
private void Button_Click(object sender, RoutedEventArgs e)
{
    TextBlock1.Style = App.Current.Resources["HeaderTextStyle"] as Style;
}
```

## R170 通过代码结束应用

根据 Microsoft 针对商店应用的指南，这在原则上并非预期行为，但在设计阶段，人们希望尽快正确结束应用，因为使用 Alt+F4 或滑动手势无法立即结束应用。

因此，在几乎所有应用配方中，您都会在右下角找到一个用于立即结束应用的按钮。此时将执行以下代码：

```csharp
private void Button_Click_1(object sender, RoutedEventArgs e)
{
    Application.Current.Exit();
}
```

## R171 使用 Google 地图的位置坐标

随着平板电脑的普及，您作为程序员将获得一项新信息：可能存在的 GPS 传感器¹的当前位置信息。如果没有此类传感器，Windows 会或多或少准确地通过 WiFi 接入点确定当前位置，如果这些也不存在，则通过 IP 地址解析（精度 50 公里）确定。

如果用户在控制面板中授权了对这些位置信息的访问（参见图示），应用即可利用此信息。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_544_0.png)

例如，可以根据当前位置确定天气或其他基于位置的信息。

¹ 全球定位系统

我们的应用将仅限于在地图上显示当前位置。如果您拥有移动设备，也可以随身携带，程序会检测当前位置的变化。

## 界面

在您的应用访问此类敏感信息之前，必须先在应用清单中启用此功能（*位置*），随后用户在首次启动应用时还需同意相应的安全提示。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_545_0.png)

界面本身已通过启动页中的一行 XAML 代码创建完成：

```xaml
...
<WebView Grid.Row="1" Name="NameWebView1" Margin="1120,20,20,20" /></WebView>
...
```

作为地图，我们将使用 Google 地图，在此情况下，上述 WebView 控件足以用于显示。

## 源代码

必须引入的相关命名空间：

```csharp
using Windows.Devices.Geolocation;
using Windows.UI.Core;
using System.Diagnostics;
using Windows.Storage;
...
```

```csharp
public sealed partial class BasicPage : Positionsanzeige.Common.LayoutAwarePage
{
}
```

在页面中，我们管理一个 Geolocator 类的实例以及用于 Google 网页显示的 HTML 源代码：

```csharp
private Geolocator _geolocator = null;
private string website;
```

加载页面时，我们实例化 Geolocator：

```csharp
private async void pageRoot_Loaded(object sender, RoutedEventArgs e)
{
    _geolocator = new Geolocator();
}
```

为了避免通过 C# 代码创建显示 Google 地图页面所需的完整 HTML 源代码，我们已将其放置在项目中。在运行时可以调用它：

```csharp
StorageFolder folder = Windows.ApplicationModel.Package.Current.InstalledLocation;
StorageFile file = await folder.GetFileAsync(@"Google.html");
```

将文件内容读入字符串：

```csharp
website = await FileIO.ReadTextAsync(file);
```

文件中包含占位符（例如 %Width%），我们将用当前所需的值填充它们。首先，我们将 Google iFrame 的大小调整为与 WebView 相匹配：

```csharp
website = website.Replace("%Width%", ((int)(WebView1.ActualWidth - 10)).ToString());
website = website.Replace("%Height%", ((int)(WebView1.ActualHeight - 10)).ToString());
```

最后，我们挂钩到 Geolocator 的 PositionChanged 事件：

```csharp
_geolocator.PositionChanged += _geolocator_PositionChanged;
}
```

事件例程的实现（该事件在应用首次启动时也会触发）：

```csharp
async void _geolocator_PositionChanged(Geolocator sender, PositionChangedEventArgs args)
{
```

切换到前台线程：

```csharp
await Dispatcher.RunAsync(CoreDispatcherPriority.Normal, () =>
{
```

查询当前位置（从参数中）：

```csharp
Geoposition pos = args.Position;
```

加载默认 HTML 代码

```csharp
string websitelocal = website;
```

