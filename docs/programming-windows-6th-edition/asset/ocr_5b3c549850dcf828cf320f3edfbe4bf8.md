Page derives from Control but TextBlock and Image do not. TextBlock and Image instead derive from UIElement and FrameworkElement. For that reason, TextBlock and Image are more correctly referred to as “elements,” the same word often used to describe items that appear in XAML files.

The distinction between an element and a control is not always obvious. Visually, controls are built from elements, and the visual appearance of the control can be customizable through a template. But the distinction is useful nonetheless. A Grid is also an element, but it’s more often referred to as a “panel,” and that (as you’ll see) is a very useful distinction.

Try this: In the original Hello program move the Foreground attribute and all the font-related attributes from the TextBlock element to the Page. The entire BlankPage.xaml file now looks like this:

```
<Page
x:Class="Hello.BlankPage"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:local="using:Hello"
xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
mc:Ignorable="d"
FontFamily="Times New Roman"
FontSize="26"
FontStyle="Italic"
Foreground="Yellow">
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
<TextBlock Text="Hello, Windows 8!"
HorizontalAlignment="Center"
VerticalAlignment="Center" />
</Grid>
</Page>
```

You’ll discover that the result is exactly the same. When these attributes are set on the Page element, they apply to everything on that page.

Now try setting the Foreground property of the TextBlock to red:

```
<TextBlock Text="Hello, Windows 8!"
Foreground="Red"
HorizontalAlignment="Center"
VerticalAlignment="Center" />
```

The local red setting overrides the yellow setting on the Page.

The Page, Grid, and TextBlock form what is called a “visual tree” of elements, except that in the XAML file the tree is upside-down. The Page is the trunk of the tree, and its descendants (Grid and