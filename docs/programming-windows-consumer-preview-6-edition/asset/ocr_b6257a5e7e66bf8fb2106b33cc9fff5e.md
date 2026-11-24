```
// Background
byte gray = (byte)(255 * t);
Color clr = Color.FromArgb(255, gray, gray, gray);
contentGrid.Background = new SolidColorBrush(clr);

// Foreground
gray = (byte)(255 - gray);
clr = Color.FromArgb(255, gray, gray, gray);
txtblk.Foreground = new SolidColorBrush(clr);
}
}
```

As the background color of the Grid goes from black to white and back, the foreground color of the TextBlock goes from white to black and back, meeting halfway through.

The effect is nice, but notice that two SolidColorBrush objects are being created at the frame rate of the video display (which is probably about 60 times a second) and these objects are just as quickly discarded. This is not necessary. A much better approach is to create two SolidColorBrush objects initially in the XAML file:

```
Project: ManualColorAnimation | File: BlankPage.xaml (excerpt)
<Grid:
    <Grid.Background>
        <SolidColorBrush x:Name="gridBrush" />
    </Grid.Background>
    <TextBlock Text="Hello, Windows 8!"
        FontFamily="Times New Roman"
        FontSize="96"
        FontWeight="Bold"
        HorizontalAlignment="Center"
        VerticalAlignment="Center">
        <TextBlock.Foreground>
            <SolidColorBrush x:Name="txtblkBrush" />
        </TextBlock.Foreground>
    </TextBlock>
</Grid>
```

These SolidColorBrush objects exist for the entire duration of the program, and they are given names for easy access from the CompositionTarget.Rendering handler:

```
Project: ManualColorAnimation | File: BlankPage.xaml.cs (excerpt)
void OnCompositionTargetRendering(object sender, object args)
{
    RenderingEventArgs renderingArgs = args as RenderingEventArgs;
    double t = (0.25 * renderingArgs.RenderingTime.TotalSeconds) % 1;
    t = t < 0.5 ? t * 2 : t * 2 - 2 * t;

    // Background
    byte gray = (byte)(255 * t);
    gridBrush.Color = Color.FromArgb(255, gray, gray, gray);
```