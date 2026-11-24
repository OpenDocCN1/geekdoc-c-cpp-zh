```
```csharp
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
```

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
```

My original version of the property-changed handler for Orientation assumed that the Orientation property was actually changing, as should be the case whenever a property-changed handler is called. However, I discovered that sometimes the property-changed handler was called when the property was set to its existing value.

All that's left is looking at the event handlers for the Thumb. The idea here is that the two columns (or rows) of the Grid are allocated size based on the star specification so that the relative size of the columns (or rows) remains the same when the size or aspect ratio of the Grid changes. However, to keep the Thumb dragging logic reasonably simple, it helps if the numeric proportions associated with the star specifications are actual pixel dimensions. These are initialized in the OnThumbDragStarted method and changed in OnDragThumbDelta.