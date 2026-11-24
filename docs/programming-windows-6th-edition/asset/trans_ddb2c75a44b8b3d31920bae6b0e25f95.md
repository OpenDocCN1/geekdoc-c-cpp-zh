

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

我最初编写的 Orientation 属性更改处理程序假设 Orientation 属性确实在更改，这应该是在每次调用属性更改处理程序时都会发生的情况。然而，我发现有时当属性设置为其现有值时，也会调用属性更改处理程序。

剩下的就是查看 Thumb 的事件处理程序。这里的思路是，Grid 的两列（或两行）根据星号规范分配大小，以便在 Grid 的大小或宽高比发生变化时，列（或行）的相对大小保持不变。然而，为了使 Thumb 拖动逻辑保持相对简单，如果与星号规范关联的数值比例是实际像素尺寸，会有所帮助。这些值在 OnThumbDragStarted 方法中初始化，并在 OnDragThumbDelta 中更改。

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

XamlCruncher 早期屏幕截图中的最后一张显示了显示区域中的尺子和网格线。尺子以英寸为单位，基于每英寸 96 像素，因此网格线间距为 24 像素。如果您正在交互式设计矢量图形或其他精确布局，尺子和网格线非常有用。

尺子和网格线是独立可选的。显示它们的 UserControl 派生类称为 RulerContainer。如您在构建 XamlCruncher 页面时将看到，RulerContainer 的实例被设置为 SplitContainer 对象的 Child2 属性。以下是 RulerContainer 的 XAML 文件：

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

此 RulerContainer 控件具有一个 Child 属性，该控件的子元素被设置为 Border 的 Child 属性。在该 Border 的视觉背后是水平和垂直线条的网格，它们是名为 "gridLinesGrid" 的 Grid 的子元素。如果尺子也存在，则名为 "innerGrid" 的 Grid 在左侧和顶部被赋予非零边距，以容纳此尺子。构成尺子的刻度和数字是名为 "rulerCanvas" 的 Canvas 的子元素。

项目：XamarinCruncher | 文件：RulerContainer.xaml.cs (摘录)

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

此处还显示了属性更改处理程序（这些处理程序足够简单，可以在静态版本中使用）以及 Grid 的 SizeChanged 处理程序。两个重绘方法处理所有绘图工作，这涉及创建 Line 元素和 TextBlock 元素，并将它们组织在两个面板中：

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

