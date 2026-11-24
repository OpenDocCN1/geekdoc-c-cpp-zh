![](bbox=[0.125, 0.085, 0.795, 0.385])

Here's how the position of the dot is specified in code before it's added to the Children collection of the Canvas:

```
Canvas.SetLeft(ellipse, pt.X);
Canvas.SetTop(ellipse, pt.Y);
canvas.Children.Add(ellipse);
```

The order doesn't matter: you could add the element to the Canvas first, and then set its position. The Canvas.SetLeft and Canvas.SetTop static methods play the same role here as the Canvas.Left and Canvas.Top attributes in XAML. They let you specify a coordinate point where a particular element is to be positioned.

If you make the Ellipse a little larger, you'll see a little flaw in the approach I've used. The Canvas.SetLeft and Canvas.SetTop methods position the upper-left corner of the Ellipse at the specified point rather than its center. If you want the center of the Ellipse at the point pt, you'll want to subtract half its width from pt.X and half its height from pt.Y.

I mentioned that Canvas doesn't define Left and Top properties specifically. Instead, Canvas defines static SetLeft and SetTop methods as well as static properties of type DependencyProperty:

```
public static DependencyProperty LeftProperty { get; }
public static DependencyProperty TopProperty { get; }
```

As you'll see in a later chapter, these are special types of dependency properties in that they can be set on elements other than Canvas.

Instead of setting the position of an element by calling Canvas.SetLeft and Canvas.SetTop, you can instead set the position by calling SetValue on the child element and referencing the static DependencyProperty objects:

```
ellipse.SetValue(Canvas.LeftProperty, pt.X);
```