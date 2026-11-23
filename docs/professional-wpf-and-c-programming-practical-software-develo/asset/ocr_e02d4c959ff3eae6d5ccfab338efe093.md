```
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

Final step, add an Image control to the eighth column, here is an example represents the full screen action to maximize or minimize window as follows.

# FullScreen - XAML Code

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

Follow simple example shows how to maximize or minimize window.

# FullScreen – C# Code

```
void FullScreen_PreviewMouseLeftButtonDown (object sender,
MouseButtonEventArgs c)
{
if (this.WindowState == WindowState.Maximized)
```