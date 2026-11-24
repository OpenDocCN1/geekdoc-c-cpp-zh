
```
}
```

```csharp
void OnOrientationChanged(Orientation oldOrientation, Orientation newOrientation)
{
    // Shouldn't be necessary, but...
    if (newOrientation == oldOrientation)
    {
        return;
    }

    if (newOrientation == Orientation.Horizontal)
    {
        coldef1.Width = rowdef1.Height;
        coldef2.Width = rowdef2.Height;

        coldef1.MinWidth = this.MinimumSize;
        coldef2.MinWidth = this.MinimumSize;

        coldef1.Width = new GridLength(1, GridUnitType.Star);
        rowdef2.Height = new GridLength(0);

        rowdef1.MinHeight = 0;
        rowdef2.MinHeight = 0;

        thumb.Height = 12;
        thumb.Width = Double.NaN;

        Grid.SetRow(thumb, 0);
        Grid.SetColumn(thumb, 1);

        Grid.SetRow(grid2, 0);
        Grid.SetColumn(grid2, 2);
    }
    else
    {
        rowdef1.Height = coldef1.Width;
        rowdef2.Height = coldef2.Width;

        rowdef1.MinHeight = this.MinimumSize;
        rowdef2.MinHeight = this.MinimumSize;

        coldef1.Width = new GridLength(1, GridUnitType.Star);
        coldef2.Width = new GridLength(0);

        coldef1.MinWidth = 0;
        coldef2.MinWidth = 0;

        thumb.Height = 12;
        thumb.Width = Double.NaN;

        Grid.SetRow(thumb, 1);
        Grid.SetColumn(thumb, 0);

        Grid.SetRow(grid2, 2);
        Grid.SetColumn(grid2, 0);
    }
}
```

```csharp
}
static void OnSwapChildrenChanged(DependencyObject obj,
    DependencyPropertyChangedEventArgs args)
{
    (obj as SplitContainer).OnSwapChildrenChanged((bool)args.OldValue,
        (bool)args.NewValue);
}

void OnSwapChildrenChanged(bool oldOrientation, bool newOrientation)
{
    grid1.Children.Clear();
    grid2.Children.Clear();

    grid1.Children.Add(newOrientation ? this.Child2 : this.Child1);
    grid2.Children.Add(newOrientation ? this.Child1 : this.Child2);
}
```

```csharp
static void OnMinSizeChanged(DependencyObject obj,
    DependencyPropertyChangedEventArgs args)
{
    (obj as SplitContainer).OnMinSizeChanged((double)args.OldValue,
        (double)args.NewValue);
}

void OnMinSizeChanged(double oldValue, double newValue)
{
    if (this.Orientation == Orientation.Horizontal)
    {
        coldef1.MinWidth = newValue;
        coldef2.MinWidth = newValue;
    }
    else
    {
        rowdef1.MinHeight = newValue;
        rowdef2.MinHeight = newValue;
    }
}
```

My original version of the property-changed handler for Orientation assumed that the Orientation property was actually changing, as should be the case whenever a property-changed handler is called. However, I discovered that sometimes the property-changed handler was called when the property was set to its existing value.

All that's left is looking at the event handlers for the Thumb. The idea here is that the two columns (or rows) of the Grid are allocated size based on the star specification so that the relative size of the columns (or rows) remains the same when the size or aspect ratio of the Grid changes. However, to keep the Thumb dragging logic reasonably simple, it helps if the numeric proportions associated with the star specifications are actual pixel dimensions. These are initialized in the OnThumbDragStarted method and changed in OnDragThumbDelta

```csharp
public sealed partial class SplitContainer : UserControl
{
    // Thumb event handlers
    void OnThumbDragStarted(object sender, DragStartedEventArgs args)
    {
        if (this.Orientation == Orientation.Horizontal)
        {
            coldef1.Width = new GridLength(coldef1.ActualWidth, GridUnitType.Star);
            coldef2.Width = new GridLength(coldef2.ActualWidth, GridUnitType.Star);
        }
        else
        {
            rowdef1.Height = new GridLength(rowdef1.ActualHeight, GridUnitType.Star);
            rowdef2.Height = new GridLength(rowdef2.ActualHeight, GridUnitType.Star);
        }
    }

    void OnThumbDragDelta(object sender, DragDeltaEventArgs args)
    {
        if (this.Orientation == Orientation.Horizontal)
        {
            double newWidth1 = Math.Max(0, coldef1.Width.Value + args.HorizontalChange);
            double newWidth2 = Math.Max(0, coldef2.Width.Value - args.HorizontalChange);

            coldef1.Width = new GridLength(newWidth1, GridUnitType.Star);
            coldef2.Width = new GridLength(newWidth2, GridUnitType.Star);
        }
        else
        {
            double newHeight1 = Math.Max(0, rowdef1.Height.Value + args.VerticalChange);
            double newHeight2 = Math.Max(0, rowdef2.Height.Value - args.VerticalChange);

            rowdef1.Height = new GridLength(newHeight1, GridUnitType.Star);
            rowdef2.Height = new GridLength(newHeight2, GridUnitType.Star);
        }
    }
}
```

The last of the earlier screen shots of XamlCruncher showed a ruler and grid lines in the display area. The ruler is in units of inches, based on 96 pixels to the inch, so the grid lines are 24 pixels apart. The ruler and grid lines are useful if you're interactively designing some vector graphics or other precise layout.

The ruler and grid lines are independently optional. The UserControl derivative that displays them is called RulerContainer. As you'll see when the XamlCruncher page is constructed, an instance of RulerContainer is set to the Child2 property of the SplitContainer object. Here's the XAML file for RulerContainer:

```xml
<Grid SizeChanged="OnGridSizeChanged">
    <Canvas Name="rulerCanvas" />
    <Grid Name="innerGrid">
        <Grid Name="gridLinesGrid" />
        <Border Name="border" />
    </Grid>
</Grid>
</UserControl>
```

This RulerContainer control has a Child property, and the child of this control is set to the Child property of the Border. Visually behind this Border is the grid of horizontal and vertical lines, which are children of the Grid labeled "gridLinesGrid." If the ruler is also present, the Grid labeled "innerGrid" is given a nonzero Margin on the left and top to accommodate this ruler. The tick marks and numbers that comprise the ruler are children of the Canvas named "rulerCanvas."

Here's all the overhead for the dependency property definitions in the code-behind file:

Project: XamarinCruncher | File: RulerContainer.xaml.cs (excerpt)

```csharp
public sealed partial class RulerContainer : UserControl
{
    ...
    static RulerContainer()
    {
        ChildProperty =
            DependencyProperty.Register("Child",
                typeof(UIElement), typeof(RulerContainer),
                new PropertyMetadata(null, OnChildChanged));

        ShowRulerProperty =
            DependencyProperty.Register("ShowRuler",
                typeof(bool), typeof(RulerContainer),
                new PropertyMetadata(false, OnShowRulerChanged));

        ShowGridLinesProperty =
            DependencyProperty.Register("ShowGridLines",
                typeof(bool), typeof(RulerContainer),
                new PropertyMetadata(false, OnShowGridLinesChanged));
    }

    public static DependencyProperty ChildProperty { private set; get; }
    public static DependencyProperty ShowRulerProperty { private set; get; }
    public static DependencyProperty ShowGridLinesProperty { private set; get; }

    public RulerContainer()
    {
        this.InitializeComponent();
    }

    public UIElement Child
    {
        set { SetValue(ChildProperty, value); }
        get { return (UIElement)GetValue(ChildProperty); }
    }
}
```

```csharp
public bool ShowRuler
{
    set { SetValue(ShowRulerProperty, value); }
    get { return (bool)GetValue(ShowRulerProperty); }
}

public bool ShowGridLines
{
    set { SetValue(ShowGridLinesProperty, value); }
    get { return (bool)GetValue(ShowGridLinesProperty); }
}
```

```csharp
// Property changed handlers
static void OnChildChanged(DependencyObject obj,
    DependencyPropertyChangedEventArgs args)
{
    (obj as RulerContainer).border.Child = (UIElement)args.NewValue;
}

static void OnShowRulerChanged(DependencyObject obj,
    DependencyPropertyChangedEventArgs args)
{
    (obj as RulerContainer).RedrawRuler();
}

static void OnShowGridLinesChanged(DependencyObject obj,
    DependencyPropertyChangedEventArgs args)
{
    (obj as RulerContainer).RedrawGridLines();
}

void OnGridSizeChanged(object sender, SizeChangedEventArgs args)
{
    RedrawRuler();
    RedrawGridLines();
}
```

Also shown here are the property-changed handlers (which are simple enough to use in the static versions) as well as the SizeChanged handler for the Grid. Two redraw methods handle all the drawing, which involves creating Line elements and TextBlock elements and organizing them in the two panels:

```csharp
public sealed partial class RulerContainer : UserControl
{
    const double RULER_WIDTH = 12;
    ...
    void RedrawGridLines()
    {
        gridLinesGrid.Children.Clear();
    }
}
