```
<Rectangle Name="rectangle"
           Width="72"
           Height="72"
           Margin="6" />
<StackPanel VerticalAlignments="Center">
    <TextBlock Name="txtblkName"
               FontSize="24" />
    <TextBlock Name="txtblkRgb"
               FontSize="18" />
</StackPanel>
</Grid>
</UserControl>
```

It's the same element hierarchy as defined in code in ColorList1, but now it's actually easily readable. The Rectangle and the two TextBlock elements all have names, so they can be referenced in the code-behind file:

Project: ColorList1 | File: ColorItem.xaml.cs (excerpt)

```
public sealed partial class ColorItem : UserControl
{
    public ColorItem(string name, Color clr)
    {
        this.InitializeComponent();

        rectangle.Fill = new SolidColorBrush(clr);
        txtblkName.Text = name;
        txtblkRgb.Text = String.Format("{0:X2}-{1:X2}-{2:X2}-{3:X2}",
                                        clr.A, clr.R, clr.G, clr.B);
    }
}
```

The code-behind file defines a constructor that accepts a color name and a Color value as arguments. It uses those arguments to set the appropriate properties of the Rectangle and two TextBlock elements.

Let me warn you that defining a parameterized constructor in a UserControl derivative is extremely unorthodox. A much better approach is to defined properties instead, but I don't want to do that right now because these properties should really be dependency properties, and that's too involved at the moment.

Without a parameterless constructor, this ColorItem class cannot be instantiated in XAML. But that's OK for this program because I'm not going to try instantiating it in XAML. The BlankPage.xaml file for the ColorList2 project looks the same as the one for ColorList1. What's different is the simplicity of the code-behind file:

Project: ColorList2 | File: BlankPage.xaml.cs (excerpt)

```
public sealed partial class BlankPage : Page
{

```