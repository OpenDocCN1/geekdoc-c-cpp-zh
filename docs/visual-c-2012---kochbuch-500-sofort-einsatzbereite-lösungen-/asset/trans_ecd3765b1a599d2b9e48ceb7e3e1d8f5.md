

```xaml
<Button Style="{StaticResource OpenFileAppBarButtonStyle}" Name="btnOpen"
    AutomationProperties.Name="Öffnen" Click="btnOpen_Click" />
<Button Style="{StaticResource PlayAppBarButtonStyle}" Name="btnPlay"
    AutomationProperties.Name="Abspielen" Click="btnPlay_Click" />
<Button Style="{StaticResource StopAppBarButtonStyle}" Name="btnStop"
    AutomationProperties.Name="Stop" Click="btnStop_Click" />
<Button Style="{StaticResource PauseAppBarButtonStyle}" Name="btnPause"
    AutomationProperties.Name="Pause" Click="btnPause_Click" />
</StackPanel>
<StackPanel Orientation="Horizontal" Grid.Column="1" >
```

在这里，您可以为右下角插入按钮：

```xaml
<StackPanel>
    <Grid>
    </Grid>
</AppBar>
</Page.BottomAppBar>
```

现在来了“诀窍”——该页面同时包含一个 Frame 和我们用于声音播放的 MediaElement：

```xaml
<Grid>
```

这个 Frame（不是中央的 App-Frame）占据整个页面，并包含面向用户的页面：

```xaml
<Frame Name="Frame" />
    <MediaElement Name="MediaElement1" AutoPlay="False"
        AudioCategory="BackgroundCapableMedia"
        CurrentStateChanged="MediaElement1_CurrentStateChanged" />
</Grid>
```

```xaml
</Page>
```

**注意：** 如您所见，我们在此处已将 MediaElement 配置为音乐的后台播放。这是更改默认行为（挂起）的必备前提条件。

通过 CurrentStateChanged 事件，我们在运行时评估当前播放状态，并据此控制 Windows 8 界面的中央控制按钮。

在解决方案资源管理器中继续创建一个名为 Musik 的子文件夹，并将一个或多个 MP3 文件复制到其中。我们将在运行时播放这些文件。

此外，您还必须定义一个“后台任务”，以强制 WinRT 在应用之间切换时改变行为。为此，请打开 Package.appxmanifest 文件，并在“声明”类别下创建一个支持任务类型“音频”的新“后台任务”：

## 可用声明

## 支持的声明

### 描述

应用发出的事件，这些事件是 InProc 服务器 DLL 的一部分，用于在响应外部触发器的后台注册时执行应用代码。在 InProc 服务器 DLL 中托管的类会针对后台注册启用，并调用 Run 方法。有关此声明更多实例的信息，请参见...

### 属性

- 支持的任务类型
  - [x] 音频
  - [ ] 流通道
  - [ ] 系统事件
  - [ ] 定时器
  - [ ] 推送通知
  - [ ] 应用设置
- 可触发的文件
- 入口点
- 开始页
- 开始页: MediaElement_Beispiel.xaml

接下来，我们将探讨程序逻辑。

## 源代码

除了相对于“正常”声音输出所做的更改之外，您的程序还必须“接入”媒体播放处理。为此，您的应用应支持以下中央事件：

```csharp
using Windows.Media;
...
public sealed partial class MainPage : Page
{
    public MainPage()
    {
        this.InitializeComponent();
    }
}
```

我们导航到实际的第一个用户页面：
this.Frame.Navigate(typeof(BasicPage1));

绑定事件：

```csharp
MediaControl.ArtistName = "Programmbeispiel von Dobe...&gewinnus";
MediaControl.TrackName = "Grausiges Gebimmel ...";
MediaControl.PlayPressed += MediaControl_PlayPressed;
MediaControl.PausePressed += MediaControl_PausePressed;
MediaControl.PlayPauseTogglePressed += MediaControl_PlayPauseTogglePressed;
MediaControl.StopPressed += MediaControl_StopPressed;
```

我们响应硬件媒体按键，但必须注意，这些按键是从另一个上下文中调用的：

```csharp
async void MediaControl_StopPressed(object sender, object e)
{
    await Dispatcher.RunAsync(Windows.UI.Core.CoreDispatcherPriority.Normal, () =>
    {
        MediaElement1.Stop();
    });
}
```

在暂停和播放之间切换时，我们会评估相应媒体按键的状态（我们在 CurrentStateChanged 事件中设置该状态）：

```csharp
async void MediaControl_PlayPauseTogglePressed(object sender, object e)
{
    if (MediaControl.IsPlaying)
    {
        await Dispatcher.RunAsync(Windows.UI.Core.CoreDispatcherPriority.Normal, () =>
        {
            MediaElement1.Pause();
        });
    }
    else
    {
        await Dispatcher.RunAsync(Windows.UI.Core.CoreDispatcherPriority.Normal, () =>
        {
            MediaElement1.Play();
        });
    }
}
```

对单个按键的响应：

```csharp
async void MediaControl_PausePressed(object sender, object e)
{
    await Dispatcher.RunAsync(Windows.UI.Core.CoreDispatcherPriority.Normal, () =>
    {
        MediaElement1.Pause();
    });
}
```

```csharp
async void MediaControl_PlayPressed(object sender, object e)
{
    await Dispatcher.RunAsync(Windows.UI.Core.CoreDispatcherPriority.Normal, () =>
    {
        MediaElement1.Play();
    });
}
```

当我们的 MediaElement 更改状态时，我们会相应地设置中央媒体播放按钮：

```csharp
private void MediaElement1_CurrentStateChanged(object sender, RoutedEventArgs e)
{
    if (MediaElement1.CurrentState == MediaElementState.Playing)
    {
        MediaControl.IsPlaying = true;
    }
    else
    {
        MediaControl.IsPlaying = false;
    }
}
```

哎呀，在忙于各种“次要任务”时，我们差点忘了实际加载 MP3 文件：

```csharp
private async void Button_Click_5(object sender, RoutedEventArgs e)
{
    StorageFolder folder = await
    Package.Current.InstalledLocation.GetFolderAsync("musik");
    StorageFile file = await folder.GetFileAsync("sound.mp3");
    var stream = await file.OpenAsync(FileAccessMode.Read);
    MediaElement1.SetSource(stream, file.ContentType);
    MediaElement1.IsLooping = true;
}
```

**注意：** 我们将声音播放设置为“循环”，以便日后有足够时间进行测试。

我们应用中的播放按键：

```csharp
private void Button_Click_1(object sender, RoutedEventArgs e)
{
    MediaElement1.Play();
}

private void Button_Click_3(object sender, RoutedEventArgs e)
{
    MediaElement1.Stop();
}

private void Button_Click_2(object sender, RoutedEventArgs e)
{
    MediaElement1.Pause();
}
```

## 测试

启动应用。现在应该能看到 _BasicPage1_，但它位于 _MainPage_ 的 _Frame_ 中，因此两者都处于活动状态。您可以通过调用 AppBar（轻触手势或右键单击）很快验证这一点。加载 MP3 文件，然后单击应用的 Play 按钮。如果音乐正在播放，请切换到另一个应用。音乐应继续播放。当您从 _BasicPage1_ 切换到 _BasicPage2_ 时，情况亦然，_MainPage_ 仍然保持打开。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_571_0.png)

现在，请单击键盘上可能存在的媒体按键，以显示以下弹出窗口：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_571_1.png)

此处显示的暂停按键对应我们应用的 _PlayPauseTogglePressed_ 事件。作为回报，我们的应用通过 _CurrentStateChanged_ 事件设置该按键的状态。

## R183 录制和播放音频数据

如果有人在此处回想起 Windows Forms 等方式的操作流程而感到不安，请放心，WinRT 已经自带所有必要的类，可以“相对”轻松地以各种格式录制和播放音频数据。

我们的程序允许将 MP3 文件录制到用户的音乐库中，并进行播放。

### 界面

扩展应用的开始页，添加一个 ListBox 以显示已录制的文件，以及两个用于启动和停止录制的按钮：

```xaml
<StackPanel Margin="120,50,50,0" Name="MainStack" VerticalAlignment="Top">
    <StackPanel Orientation="Horizontal">
        <Button Click="Button_Click_2" Width="100">Record</Button>
        <Button Click="Button_Click_3" Width="100">Stop</Button>
        <TextBlock Name="TextBlock1" FontSize="24" FontWeight="Bold"
            Margin="50,0,0,0" VerticalAlignment="Center"
            Visibility="Collapsed">ACHTUNG: Aufnahme</TextBlock>
    </StackPanel>
    <ListBox Name="ListBox1" Height="300" DoubleTapped="ListBox1_DoubleTapped"/>
    <MediaElement Name="MediaElement1" />
</StackPanel>
```

TextBlock 仅用于显示正在进行的录制。借助 MediaElement，我们可以在录制后播放数据。

您的应用必须具备以下功能，请在 Package.appxmanifest 文件中启用这些功能：

### 功能

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_572_0.png)

