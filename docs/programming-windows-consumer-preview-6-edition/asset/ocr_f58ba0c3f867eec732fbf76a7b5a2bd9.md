case the TextBlock. The second argument provides information about this particular event, including the coordinate point at which the tap occurred, and whether the tap came from a finger, mouse, or stylus. This information will be explored in more detail in future chapters.

# # Routed Event Handling

Because the first argument to the Tapped event handler is the element that generates the event, you don't need to give the TextBlock a name to access it from within the event handler. You can simply cast the sender argument to an object of type TextBlock. This is particularly useful for sharing an event handler among multiple elements, and I've done precisely that in the RoutedEvents0 project.

RoutedEvents0 is the first of several projects that demonstrate the concept of routed event handling, which is an important feature of the Windows Runtime. But this particular program doesn't show any features particular to routed events. Hence the suffix of zero. For this project I created the Tapped handler first with the proper signature and my preferred name:

```
Project: RoutedEvents0 | File: BlankPage.xaml.cs (except)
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
        rand.NextBytes(rgb);
        Color clr = Color.FromArgb(255, rgb[0], rgb[1], rgb[2]);
        txtblk.Foreground = new SolidColorBrush(clr);
    }
}
```

Notice the first line of the event handler casts the sender argument to TextBlock.

Because this event handler already exists in the code-behind file, Visual Studio suggests that name when you type the name of the event in the XAML file. This was handy because I added nine TextBlock elements to the Grid:

```
Project: RoutedEvents0 | File: BlankPage.xaml (excerpt)
<Page x:Class="RoutedEvents0.BlankPage"
...
FontSize="48">
```