![](bbox=[0.16, 0.08, 0.83, 0.39])

Conclusion: resources are shared.

It's also easy to verify that even if a resource is not referenced by any element, it is still instantiated.

# A Bit of Vector Graphics

As you've seen, displaying text and bitmaps in a Metro style application involves creating objects of type TextBlock and Image and attaching them to a visual tree. There's no concept of "drawing" or "painting." at least not on the application level. Internal to the Windows Runtime, the TextBlock and Image elements are rendering themselves.

Similarly, if you wish to display some vector graphics—lines, curves, and filled areas—you don't do it by calling methods like DrawLine and DrawBezier. These methods do not exist! Instead, you create elements of type Line, Polyline, Polygon, and Path. These classes derive from the Shape class (which itself derives from FrameworkElement) and can all be found in the Windows.UI.Xaml.Shapes namespace, which is sometimes referred to as the Shapes library.

A deep exploration of vector graphics awaits us in a future chapter. For now, let's just examine two of the most powerful members of the Shapes library: Polyline and Path.

Polyline renders a collection of connected straight lines, but its real purpose is to draw complex curves. All you need to do is keep the individual lines short and supply plenty of them. Don't hesitate to give Polyline thousands of lines. That's what it's there for.

Let's use Polyline to draw an Archimedean spiral. The XAML file for the Spiral program instantiates the Polyline object but doesn't include the points that define the figure: