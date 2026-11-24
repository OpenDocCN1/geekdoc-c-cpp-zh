```
DependencyProperty.Register("Child1",
    typeof(UIElement), typeof(SplitContainer),
    new PropertyMetadata(null, OnChildChanged));

Child2Property =
    DependencyProperty.Register("Child2",
    typeof(UIElement), typeof(SplitContainer),
    new PropertyMetadata(null, OnChildChanged));

OrientationProperty =
    DependencyProperty.Register("Orientation",
    typeof(Orientation), typeof(SplitContainer),
    new PropertyMetadata(Orientation.Horizontal, OnOrientationChanged));

SwapChildrenProperty =
    DependencyProperty.Register("SwapChildren",
    typeof(bool), typeof(SplitContainer),
    new PropertyMetadata(false, OnSwapChildrenChanged));

MinimumSizeProperty =
    DependencyProperty.Register("MinimumSize",
    typeof(double), typeof(SplitContainer),
    new PropertyMetadata(100.0, OnMinSizeChanged));
}
```

```
public static DependencyProperty Child1Property { private set; get; }
public static DependencyProperty Child2Property { private set; get; }
public static DependencyProperty OrientationProperty { private set; get; }
public static DependencyProperty SwapChildrenProperty { private set; get; }
public static DependencyProperty MinimumSizeProperty { private set; get; }
```

```
// Instance constructor and properties
public SplitContainer()
{
    this.InitializeComponent();
}

public UIElement Child1
{
    set { SetValue(Child1Property, value); }
    get { return (UIElement)GetValue(Child1Property); }
}

public UIElement Child2
{
    set { SetValue(Child2Property, value); }
    get { return (UIElement)GetValue(Child2Property); }
}

public Orientation Orientation
{
    set { SetValue(OrientationProperty, value); }
    get { return (Orientation)GetValue(OrientationProperty); }
}
```