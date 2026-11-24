![](bbox=[0.156, 0.053, 0.686, 0.378])

FIGURE 10-2 You can simulate a click by keeping the pointer on top of a control during a given duration.

The XAML of the user control is defined with the following code:

```
<UserControl x:Class="Kinect.Toolbox.MouseEmulator"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d"
    Width="100" Height="100"
    d:DesignWidth="300" d:DesignHeight="300">
    <Grid>
        <Image Source="pack://application:,,,/Kinect.Toolbox;component/Resources/Arrow.png"
            Margin="-10"/>
        <ProgressBar x:Name="progressBar" Height="15" VerticalAlignment="Bottom" Margin="2"
            Minimum="0" Maximum="100" Visibility="Collapsed"/>
    </Grid>
</UserControl>
```

This control is simple: it consists of an image (which you must add to the assembly in a folder called Resources and define as Embedded Resource) and a progress bar.

> **Note** If your project is not named Kinect.Toolbox, you will have to change the pack reference for the image. You can find a sample image in the companion content.