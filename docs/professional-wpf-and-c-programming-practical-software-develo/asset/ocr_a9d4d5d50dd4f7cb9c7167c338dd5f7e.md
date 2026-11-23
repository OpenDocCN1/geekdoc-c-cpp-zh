When distributing media with your application, you cannot use a media file as a project resource. In your project file, you must instead set the media type to Content and set CopyToOutputDirectory to PreserveNewest or Always.

Note: You can see full description of MediaElement class in project name is WpfAppVideo and reference at https://docs.microsoft.com/en-us/dotnet/api/system.windows.controls.mediaelement?view=netframework-4.8

There are two different modes can be used for MediaElement, it dependent on what is driving the control: independent mode or clock mode.

+   - Independent mode: When used in the independent mode, the MediaElement is analogous to an image, and Source URI can be directly specified.
+   - Clock mode: The MediaElement can be thought of as a target for an animation, and thus it will have corresponding Timeline and Clock entries in the timing tree.

The MediaElement class is simple to use, and here is example illustrates how to use this class for playing the Video files.

# MediaElement - XAML Code

```
<Grid>
    <MediaElement
    x:Name="xMediaPlayer"
    LoadedBehavior="Manual"
    HorizontalAlignment="Stretch"
    Height="299" Width="497"
    Margin="10,10,0,0"
    VerticalAlignment="Top" />
</Grid>
```

You might want to write code in Loaded event handler of window like this snippet.

# Loaded event handler - C# Code