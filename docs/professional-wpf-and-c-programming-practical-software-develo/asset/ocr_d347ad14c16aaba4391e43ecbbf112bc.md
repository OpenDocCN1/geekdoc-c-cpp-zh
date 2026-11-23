```
{
    this.WindowState = WindowState.Normal;
}
else
{
    this.WindowState = WindowState.Maximized;
}
}
```

If the above steps are followed, run the WpfAppRichMedia project and you will get media player as the below output.

![](bbox=[0.16, 0.39, 0.86, 0.75])

If you want the audio/video that will automatically start playing as soon as it is loaded, you must add Loaded event handler as follows.

| Load handler - XAML Code |
|--------------------------|

```
<Window x:Class="WpfAppVideo.MainWindow"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
```