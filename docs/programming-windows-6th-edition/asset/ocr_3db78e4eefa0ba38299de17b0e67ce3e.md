```
Project: RoutedEvents4 | File: BlankPage.xaml.cs (excerpt)
public sealed partial class BlankPage : Page
{
    Random rand = new Random();
    byte[] rgb = new byte[3];

    public BlankPage()
    {
        this.InitializeComponent();
    }

    void OnTextBlockTapped(object sender, TappedRoutedEventArgs args)
    {
        TextBlock txtblk = sender as TextBlock;
        txtblk.Foreground = GetRandomBrush();
    }

    protected override void OnTapped(TappedRoutedEventArgs args)
    {
        contentGrid.Background = GetRandomBrush();
        base.OnTapped(args);
    }

    Brush GetRandomBrush()
    {
        rand.NextBytes(rgb);
        Color clr = Color.FromArgb(255, rgb[0], rgb[1], rgb[2]);
        return new SolidColorBrush(clr);
    }
}
```

However, the code might not exactly what you want. When you tap a TextBlock, not only does the TextBlock change color, but the event continues to go up the visual tree where it's processed by the OnTextBlockTapped override, and the Grid changes color as well! If that's what you want, you're in luck. If not, then I'm sure you'll be interested to know that the TappedRoutedEventArgs has a property specifically to prevent this. If the OnTextBlockTapped handler sets the Handled property of the event arguments to true, the event is effectively inhibited from further processing higher in the visual tree.

This is demonstrated in the RoutedEvents5 project, which is the same as RoutedEvents4 except for a single statement in the OnTextBlockTapped method:

```
Project: RoutedEvents5 | File: BlankPage.xaml.cs (excerpt)
void onTextBlockTapped(object sender, TappedRoutedEventArgs args)
{
    TextBlock txtblk = sender as TextBlock;
    txtblk.Foreground = GetRandomBrush();
    args.Handled = true;
}
```