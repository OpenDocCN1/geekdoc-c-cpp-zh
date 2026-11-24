
accomplished with objects of type RowDefinition and ColumnDefinition added to two collections defined by Grid called RowDefinitions and ColumnDefinitions.

The size of each row and column can be defined in one of three ways:

- An explicit row height or column width in pixels
- Auto, meaning based on the size of the children
- Asterisk (or star), which allocates remaining space proportionally

In XAML, property element syntax is used to fill the RowDefinitions and ColumnDefinitions collections, so a typical Grid looks like this:

```xml
<Grid>
    <Grid.RowDefinitions>
        <RowDefinition Height="Auto" />
        <RowDefinition Height="55" />
        <RowDefinition Height="*" />
    </Grid.RowDefinitions>

    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="Auto" />
        <ColumnDefinition Width="100" />
        <ColumnDefinition Width="2*" />
        <ColumnDefinition Width="Auto" />
    </Grid.ColumnDefinitions>

    <!-- Children go here -->
</Grid>
```

Notice that the Grid collection properties are named RowDefinitions and ColumnDefinitions (plural) but contain objects of type RowDefinition and ColumnDefinition (singular). You can omit the RowDefinitions or ColumnDefinitions for a Grid with only one row or one column.

This particular Grid has three rows and four columns, and it shows the various ways that the size of the rows and columns can be defined. A number by itself indicates a width (or height) in pixels. Explicit row heights and column widths are not generally used as much as the other two options.

The word Auto means to let the child decide. The calculated height of that row (or width of the column) is based on the maximum height (or width) of the children in that row (or column).

As in HTML, the asterisk (pronounced "star") directs the Grid to allocate the available space. In this Grid, the height of the third row is calculated by subtracting the height of the first and second rows from the total height of the Grid. For the columns, the second and third columns are allocated the remaining space calculated by subtracting the widths of the first and fourth columns from the total width of the Grid. The numbers before the asterisks indicates proportions, and here they mean that the third column gets twice the width of the second column.

The star values are applicable only when the size of the Grid is parent-driven! For example, suppose that this Grid is a child of a StackPanel with a vertical orientation. The StackPanel offers to the Grid an unconstrained infinite height. How can the Grid allocate that infinite height to its middle row? It cannot. The asterisk specification degenerates to Auto.

Similarly, if a Grid is a child of a Canvas and the Grid is not given an explicit Height and Width, all the star specifications degenerate to Auto. The same thing happens to a Grid that does not have default Stretch values of HorizontalAlignment and VerticalAlignment. In the Grid example shown above, the second column may actually become wider than the third if that's what the sizes of the children in those columns dictate.

However, if you have no RowDefinition objects with a star specification, the height of the Grid is child-driven. The Grid can go in a vertical StackPanel or Canvas or be given a nondefault VerticalAlignment without weirdness happening.

The Height property of RowDefinition and the Width property of ColumnDefinition are both of type GridLength, a structure defined in Windows.UI.Xaml that lets you specify Auto or star sizes from code. RowDefinition also defines MinHeight and MaxHeight properties, and ColumnDefinition defines MinWidth and MaxWidth. These are all of type double and indicate minimum and maximum sizes in pixels. You can obtain the actual sizes with the ActualHeight property of RowDefinition and the ActualWidth property of ColumnDefinition.

Grid also defines four attached properties that you set on the children of a Grid: Grid.Row and Grid.Column have default values of 0, and Grid.RowSpan and Grid.ColumnSpan have default values of 1. This is how you indicate the cell in which a particular child resides and how many rows and columns it spans. A cell can contain more than one element.

You can nest a Grid within a Grid or put other panels in Grid cells, but the nesting of panels could degrade layout performance, so watch out if a deeply nested element is changing size based on an animation or if children are frequently added to or removed from Children collections. You don't want the layout of your page being recalculated at the video frame rate!

In Chapter 3, “Basic Event Handling,” I presented a Windows 8 version of WHATSIZE, the first program to appear in a magazine article about Windows programming. The third article about Windows Programming was in the May 1987 issue of Microsoft Systems Journal and featured a program called COLORSCR (“color scroll”). Here it is as it appeared in that article running under a beta version of Windows 2:

![](img/9d61d99743d35bdf4f16b955a5508be2_158_0.png)

Manipulate the scrollbars to mix red, green, and blue values, and you’d see the result at the right. (In those days, most graphics displays didn’t have full ranges of color, so dithering was used to approximate colors not renderable by the device.) The value of each scrollbar is also displayed beneath the scrollbar. The program performed a rather crude (and heavily arithmetic) attempt at dynamic layout, even changing the width of the scrollbars when the window size changed.

This seems like an ideal program to demonstrate a simple Grid. Considering the six instances of TextBlock and three instances of Slider required, the XAML file in the SimpleColorScroll project starts off with two implicit styles:

```
Project: SimpleColorScroll | File: BlankPage.xaml (excerpt)
<Page.Resources>
<Style TargetType="TextBlock">
<Setter Property="Text" Value="00" />
<Setter Property="FontSize" Value="24" />
<Setter Property="HorizontalAlignment" Value="Center" />
<Setter Property="Margin" Value="0 12" />
</Style>

<Style TargetType="Slider">
<Setter Property="Orientation" Value="Vertical" />
<Setter Property="IsDirectionReversed" Value="True" />
<Setter Property="Maximum" Value="255" />
<Setter Property="HorizontalAlignment" Value="Center" />
</Style>
</Page.Resources>
```

I’ve decided to display the current value of each Slider in hexadecimal, so the Style for the TextBlock initializations sets the Text property to "00", which is the hexadecimal value corresponding to the minimum Slider position.

The Grid begins by defining three rows (for each Slider and two accompanying TextBlock labels) and four columns. Notice that the first three columns are all the same width but the fourth column is three times as wide:

### Project: SimpleColorScroll | File: BlankPage.xaml (excerpt)

```xml
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="*" />
        <ColumnDefinition Width="*" />
        <ColumnDefinition Width="*" />
        <ColumnDefinition Width="3*" />
    </Grid.ColumnDefinitions>

    <Grid.RowDefinitions>
        <RowDefinition Height="Auto" />
        <RowDefinition Height="*" />
        <RowDefinition Height="Auto" />
    </Grid.RowDefinitions>
...
</Grid>
```

The remainder of the XAML file instantiates 10 children of the Grid. Each one has both Grid.Row and Grid.Column attached properties set, although these aren't necessary for values of 0. I tend to put these attached properties early among the attributes but after at least one attribute (such as a Name or Text) that provides a quick visual identification of the element:

### Project: SimpleColorScroll | File: BlankPage.xaml (excerpt)

```xml
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
...
<!-- Red -->
<TextBlock Text="Red"
    Grid.Column="0"
    Grid.Row="0"
    Foreground="Red" />
<Slider Name="redSlider"
    Grid.Column="0"
    Grid.Row="1"
    Orientation="Vertical"
    Foreground="Red"
    ValueChanged="OnSliderValueChanged" />
<TextBlock Name="redValue"
    Grid.Column="0"
    Grid.Row="2"
    Foreground="Red" />
<!-- Green -->
<TextBlock Text="Green"
    Grid.Column="1"
    Grid.Row="0"
    Foreground="Green" />
```
