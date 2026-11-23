

```
//Enable or Disable the Auto replay option
bool hasReplay = false;
void ReplayVideo_PreviewMouseLeftButtonDown (object sender,
MouseButtonEventArgs e)
{
    //Negative the status of Auto replay option
    hasReplay = !hasReplay;
    //Image for represent the Enable the Auto replay option
    string imagePath = "Resources/autoreplay.png";
    // if Auto replay option is the Enabled
    if (hasReplay)
    {
        //Image for represent the Disable the Auto replay option
        imagePath = "Resources/notautoreplay.png";
    }
    //Call GetBitmapImage method and assign Image for Source property
    imagePlay.Source = GetBitmapImage (imagePath);
}
```

上述示例已成功编译；您必须按如下方式添加 GetBitmapImage 方法。

## GetBitmapImage 方法 – C# 代码

```
BitmapImage GetBitmapImage (string imagePath)
{
    return new BitmapImage (new Uri
    (imagePath, UriKind.Relative));
}
```

步骤 5.3，向第三列添加一个 Image 控件以控制扬声器状态，开启/关闭操作示例如下。

## 扬声器 - XAML 代码

```
<Image
    x:Name="loudSpeaker"
    HorizontalAlignment="Center"
    VerticalAlignment="Top"
    Grid.Row="0" Grid.Column="2"
    Height="28" Width="28"
    Source="Resources//loudspeaker-on.png"
    ToolTip="On"
    PreviewMouseLeftButtonDown=
    "loudSpeaker_PreviewMouseLeftButtonDown"
/>
```

要开启/关闭扬声器，以下示例展示了如何使用 C# 代码根据 loudspeaker_PreviewMouseLeftButtonDown 事件处理扬声器行为。

## 扬声器 - C# 代码

```
// Turn on or off the speaker option
bool hasSpeaker = true;
void loudSpeaker_PreviewMouseLeftButtonDown (object sender,
    MouseButtonEventArgs e)
{
    // Image for representing the turn-on status
    string imagePath = "Resources//loudspeaker-on.png";
    // Negative status of the speaker option
    hasSpeaker = !hasSpeaker;
    if (hasSpeaker)
    {
        // If status is turned-on, turn-off the speaker option and change image
        xMediaPlayer.IsMuted=false;
        imagePath = "Resources//loudspeaker-on.png";
        loudSpeaker.ToolTip = "On";
    }
    // If status is turned off, volume will be 0
    VolumeSlider.Value = 0;
}
else
{
    // If status is turned off, turn on the speaker option and change image
    xMediaPlayer.IsMuted = true;
    imagePath = "Resources/loudspeaker-off.png";
    loudSpeaker.ToolTip = "Off";
    // If status is turned on, default volume is 0.5
    VolumeSlider.Value = 0.5;
}
// change image for speaker based on status on or off
loudSpeaker.Source = GetBitmapImage(imagePath);
}
```

步骤 5.4，作为一名长期的媒体用户，我对音响条最感兴趣的变化之一是其友好体验的设计。

对于此外壳项目，向第四列添加一个 Image 控件，音量条示例如下。

## 音量条 - XAML 代码

```
<Slider
    x:Name="VolumeSlider"
    Value="0.5" Maximum="1"
    HorizontalContentAlignment="Stretch"
    HorizontalAlignment="Left"
    VerticalAlignment="Top"
    Width="150" MinWidth="100"
    MinHeight="25" Height="25"
    Grid.Row="0" Grid.Column="3"
    ValueChanged="VolumeSlider_ValueChanged"
/>
```

要通过 C# 代码调整音量，以下示例展示了如何根据 VolumeSlider_ValueChanged 事件处理程序处理音量行为。

## ValueChanged 事件 – C# 代码

```
void VolumeSlider_ValueChanged(object sender,
RoutedPropertyChangedEventArgs<double> e)
{
    // Adjust media player volume based on slider value
    xMediaPlayer.Volume = VolumeSlider.Value;
    // default image for speaker is turn on for the speaker option
    string imagePath = "Resources/loudspeaker-on.png";
    // If volume is minimum value, turned-off the speaker option
    if (VolumeSlider.Value == 0)
    {
        // change image for the speaker option is turn-off
        imagePath = "Resources/loudspeaker-off.png";
        hasSpeaker = false;
        loudSpeaker.ToolTip = "Off";
    }
    else
    {
        hasSpeaker = true;
        loudSpeaker.ToolTip = "On";
    }
    // change image for speaker based on status on or off
    loudSpeaker.Source = GetBitmapImage(imagePath);
}
```

步骤 5.5，向第五列添加一个 Image 控件，以下示例表示“移至首”操作以从头开始。

## 移至首 - XAML 代码

```
<Image
    x:Name="MoveFirst"
    HorizontalAlignment="Center"
    Grid.Row="0" Grid.Column="4"
    Height="28" Width="28"
    VerticalAlignment="Top"
    Source="Resources/first.png"
    PreviewMouseLeftButtonDown=
        "MoveFirst_PreviewMouseLeftButtonDown"
/>

```

您将通过添加以下示例来处理 MoveFirst 按钮的 PreviewMouseLeftButtonDown 事件，以初始化 MediaElement 控件的 TimeSpan 对象。

## MoveFirst 处理程序 – C# 代码

```
void MoveFirst_PreviewMouseLeftButtonDown (object sender,
    MouseButtonEventArgs e)
{
    // Initializes the new instance of TimeSpan with 0 value of time
    TimeSpan timeSpan = new TimeSpan(0, 0, 0);
    // Set initialized TimeSpan object to Position property
    xMediaPlayer.Position = timeSpan;
}

```

在“移至首”之后，向第七列添加一个 Image 控件，以下示例表示“移至末”按钮以跳转到结尾。

## 移至末 - XAML 代码

```
<Image
x:Name="MoveLast"
HorizontalAlignment="Center"
Grid.Row="0" Grid.Column="4"
Height="28" Width="28"
VerticalAlignment="Top"
Source="Resources/last.png"
PreviewMouseLeftButtonDown=
"MoveLast_PreviewMouseLeftButtonDown"
/>
```

您还将通过添加以下示例来处理 MoveLast 按钮的 PreviewMouseLeftButtonDown 事件，以设置 MediaElement 控件的视频总时长。

## MoveLast 处理程序 - C# 代码

```
void MoveLast_PreviewMouseLeftButtonDown (object sender,
MouseButtonEventArgs e)
{
    // Set total Duration of video to Position property
    xMediaPlayer.Position =
    xMediaPlayer.NaturalDuration.TimeSpan;
}
```

步骤 5.6，向第六列添加一个 Image 控件，以下示例表示“播放/暂停”操作以播放或停止媒体。

## 播放按钮 - XAML 代码

```
<Image
x:Name="imagePlay"
Height="28" Width="28"
Grid.Row="0" Grid.Column="5"
VerticalAlignment="Top" HorizontalAlignment="Center"
PreviewMouseLeftButtonDown=
"imagePlay_PreviewMouseLeftButtonDown"
ToolTip="Start" Source="Resources/pause.png"
/>
```

这是一个重要操作，因此您必须通过添加以下示例来处理播放或停止操作的 PreviewMouseLeftButtonDown 事件。

## 播放/停止处理程序 – C# 代码

```
void imagePlay_PreviewMouseLeftButtonDown (object sender,
MouseButtonEventArgs e)
{
    // If media is stopping at the end, reset position to zero
    if (xMediaPlayer.Position ==
        xMediaPlayer.NaturalDuration.TimeSpan)
    {
        TimeSpan timeSpan = new TimeSpan(0, 0, 0);
        xMediaPlayer.Position = timeSpan;
    }
    // Identify current action by using ToolTip property
    string imageName = Convert.ToString (imagePlay.ToolTip);
    string imagePath = "";
    // If media is pause and stop status, change ToolTip property
    // Call play method and change image name
    if (imageName == "Play")
    {
        imagePath = "Resources/pause.png";
        imagePlay.ToolTip = "Stop";
        xMediaPlayer.Play();
    }
    else
    {
    // If media is playing status, change ToolTip property
    // call Pause method and change image name
    imagePath = "Resources/play.png";
    imagePlay.ToolTip = "Play";
    xMediaPlayer.Pause();
    }
imagePlay.Source = GetBitmapImage(imagePath);
}
```

最后一步，向第八列添加一个 Image 控件，以下示例表示“全屏”操作以最大化或最小化窗口。

## 全屏 - XAML 代码

```
<Image
x:Name="FullScreen"
Grid.Row="0" Grid.Column="7"
VerticalAlignment="Top"
HorizontalAlignment="Left"
Width="28" Height="28"
Source="Resources/fullscreen.png"
PreviewMouseLeftButtonDown=
"FullScreen_PreviewMouseLeftButtonDown"
/>
```

按照简单示例了解如何最大化或最小化窗口。

## 全屏 – C# 代码

```
void FullScreen_PreviewMouseLeftButtonDown (object sender,
MouseButtonEventArgs e)
{
if (this.WindowState == WindowState.Maximized)
```

