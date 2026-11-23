

数据属性，如以下代码片段所示（代码文件 LifecycleSample/DataModel/Page2Data.cs）：

```csharp
public class Page2Data : BindableBase
{
    private string data;
    public string Data
    {
        get { return data; }
        set { SetProperty(ref data, value); }
    }
}
```

该数据绑定到 TextBox 元素（文件 Page2.xaml）：

```xml
<StackPanel Grid.Row="1" DataContext="{Binding Page2Data}">
    <TextBox Text="{Binding Data, Mode=TwoWay}" />
    <Button Content="Goto Page 3" Click="OnGotoPage3" />
</StackPanel>
```

在 Page2 类中，定义了一个 Page2Data 类型的变量以将其绑定到 UI 元素：

```csharp
public sealed partial class Page2 : LayoutAwarePage
{
    private Page2Data data;
}
```

将变量 data 赋值以将其绑定到 UI 可以在 LoadState 方法中完成。LoadState 方法从基类 LayoutAwarePage 重写而来，该基类在 OnNavigatedTo 方法中调用 LoadState 方法。通过该实现，pageState 用于验证字典中是否已包含 Page2 特定数据的键。如果是，则访问该值并将其赋给 data 变量。如果数据尚不存在，则创建一个新的 Page2Data 对象：

```csharp
protected override void LoadState(Object navigationParameter,
    Dictionary<String, Object> pageState)
{
    if (pageState != null && pageState.ContainsKey("Page2"))
        data = pageState["Page2"] as Page2Data;
    else
    {
        data = new Page2Data() { Data = "initial data" };
        this.DefaultViewModel["Page2Data"] = data;
    }
}
```

离开页面时，将调用 SaveState 方法。与之前一样，SaveState 由基类 LayoutAwarePage 调用。这次它仅从 OnNavigatedFrom 方法中调用，该方法在导航离开页面时被调用。该实现只需添加页面状态：

```csharp
protected override void SaveState(Dictionary<String, Object> pageState)
{
    pageState.Add("Page2", data);
}
```

再次运行应用程序以测试挂起和终止。输入字段的状态将设置为上一会话中的值。

## 应用程序设置

Windows 8 应用程序设置不应通过直接向页面添加控件并允许用户更改其值来处理。相反，Windows 8 有一个预定义的应用程序设置区域。这些值可以从 Charms 栏获取。您可以通过触摸从右向左滑动来打开 Charms 栏，或者使用鼠标将其移动到右上角。在 Charms 栏中，选择“设置”命令（参见图 31-6）将打开特定于应用程序的设置。

要让应用程序注册到设置，您只需使用 SettingsPane 类向 CommandsRequested 事件添加命令处理程序，如以下代码片段所示（代码文件 MainPage.xaml.cs）：

```csharp
protected override void LoadState(Object navigationParameter,
    Dictionary<String, Object> pageState)
{
    SettingsPane.GetForCurrentView().CommandsRequested +=
        MainPage_CommandsRequested;
}
```

SettingsPane 类还提供一个静态 Show 方法，用于直接打开由应用程序控制的设置。如果应用程序在用户首次启动时需要进行一些初始配置，打开设置窗格是一个不错的选择。

命令处理程序 MainPage_CommandsRequested 在用户打开设置时立即被调用。该处理程序只需向 SettingsPaneCommandsRequestedEventArgs 参数添加命令。ApplicationCommands 返回一个 SettingsCommand 的 IList，用于添加命令，包括定义 ID、在 UI 中显示的标签以及事件处理程序。当用户单击命令时，将调用事件处理程序。以下代码创建两个命令并将它们添加到设置窗格中：

```csharp
void MainPage_CommandsRequested(SettingsPane sender,
    SettingsPaneCommandsRequestedEventArgs args)
{
    SettingsCommand command1 = new SettingsCommand("command1", "Command 1",
        new UICommandInvokedHandler(Command1));
    args.Request.ApplicationCommands.Add(command1);
    SettingsCommand command2 = new SettingsCommand("command2", "Command 2",
        new UICommandInvokedHandler(Command2));
    args.Request.ApplicationCommands.Add(command2);
}
```

当用户单击“设置”时，将显示图 31-7 中所示的命令。除了这些权限外，所有 Windows 8 应用都可用“权限”命令。该命令显示应用程序针对其功能请求的所有权限。

单击命令将调用应用程序的事件处理程序，使您能够根据需要响应并调整设置。

如果需要从用户处获取更多信息，可以在事件处理程序中显示弹出窗口。以下代码片段显示了在用户控件中定义一些输入控件的 XAML 代码（代码文件 SettingsDemo/SampleSettingsPane.xaml）：

```xml
<UserControl
    x:Class="SettingsDemo.SampleSettingsPane"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:SettingsDemo"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d"
    d:DesignHeight="300"
    d:DesignWidth="400">
    <Grid>
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto" />
            <RowDefinition Height="Auto" />
            <RowDefinition Height="*" />
        </Grid.RowDefinitions>
        <Grid.ColumnDefinitions>
            <ColumnDefinition />
            <ColumnDefinition />
        </Grid.ColumnDefinitions>
        <TextBlock Text="Text1" Grid.Row="0" Grid.Column="0" />
        <TextBlock Text="Text2" Grid.Row="1" Grid.Column="0" />
        <TextBlock Text="Text3" Grid.Row="2" Grid.Column="0" />
        <TextBox Text="{Binding Text1}" Grid.Row="0" Grid.Column="1" />
        <TextBox Text="{Binding Text2}" Grid.Row="1" Grid.Column="1" />
    </Grid>
</UserControl>
```

![](img/9fdff676649c44eb6299d9627f96c2c3_971_0.png)

### FIGURE 31-6

![](img/9fdff676649c44eb6299d9627f96c2c3_972_0.png)

### FIGURE 31-7

弹出窗口从 Command2 事件处理程序打开。Child 属性设置为实例化的用户控件 SampleSettingsPane。设置 IsLightDismissedEnabled 属性可通过单击弹出窗口外部的任何位置来关闭弹出窗口。默认情况下，弹出窗口显示在左上角位置。要将其更改为与 Charms 栏一起的右上角位置，需为弹出窗口设置 Canvas.LeftProperty 和 Canvas.TopProperty（代码文件 SettingsDemo/MainPage.xaml.cs）：

```csharp
void Command2(IUICommand command)
{
    Window.Current.Activated += Window_Activated;
    SampleSettingsPane myPane = new SampleSettingsPane();
    myPane.Width = this.settingsWidth;
    myPane.Height = this.settingsHeight;
    settingsPopup = new Popup();
    settingsPopup.Closed += new EventHandler(settingsPopup_Closed);
    settingsPopup.Child = myPane;
    settingsPopup.IsLightDismissEnabled = true;
    settingsPopup.SetValue(Canvas.LeftProperty, windowBounds.Width - settingsWidth);
    settingsPopup.SetValue(Canvas.TopProperty, 0);
    settingsPopup.IsOpen = true;
}

void SettingsPopup_Closed(object sender, object e)
{
    Window.Current.Activated -= Window_Activated;
}

private void Window_Activated(object sender, WindowActivatedEventArgs e)
{
    if (e.WindowActivationState == CoreWindowActivationState.Deactivated)
    {
        settingsPopup.IsOpen = false;
    }
}

void MainPage_SizeChanged(object sender, SizeChangedEventArgs e)
{
    windowBounds = Window.Current.Bounds;
}
```

## 摄像头功能

需要麦克风或摄像头等传感器或设备的 Windows 8 应用程序需要获得用户许可才能使用这些设备。演示如何实现此功能的示例应用程序在启动时调用摄像头拍摄照片，并在 UI 的 Image 控件中显示该照片。

用于使用摄像头的应用程序是从空白应用 (XAML) 模板创建的。不需要太多更改。在 XAML 代码中，只添加了一个名为 Image1 的 Image 控件。在代码隐藏文件 MainWindow.xaml.cs 中，实现了 OnNavigatedTo 方法以使用 CameraCaptureUI 捕获图像。CameraCaptureUI 定义在命名空间 Windows.Media.Capture 中，并支持捕获图片和视频。您可以使用 PhotoSettings 和 VideoSettings 属性更改照片和视频设置，并通过调用 CaptureFileAsync 方法来捕获照片或视频。示例应用程序通过调用 CaptureFileAsync(StorageFile) 方法来捕获照片。如果用户未单击“取消”并拍摄照片，则将从照片创建一个临时文件。如果用户未单击“取消”并捕获视频，则将创建一个临时文件，该文件由方法返回并由 StorageFile 变量 file 引用。StorageFile 用于创建 BitmapImage，并将 BitmapImage 分配给 UI Image 控件以显示：

```csharp
protected async override void OnNavigatedTo(NavigationEventArgs e)
{
    var cam = new CameraCaptureUI();
    StorageFile file = await cam.CaptureFileAsync(CameraCaptureUIMode.Photo);
    if (file != null)
    {
        var image = new BitmapImage(new Uri(file.Path));
        image1.Source = image;
    }
}
```

默认情况下，应用程序没有使用摄像头的权限。要更改此情况，必须在包清单中启用摄像头功能，如图 31-8 所示。

![](img/9fdff676649c44eb6299d9627f96c2c3_973_0.png)

