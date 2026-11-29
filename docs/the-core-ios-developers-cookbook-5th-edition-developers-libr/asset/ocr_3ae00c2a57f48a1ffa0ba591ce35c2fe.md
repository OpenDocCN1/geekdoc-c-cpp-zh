# CGRects and Centers

As you've seen, UIView instances use a CGRect structure, composed of an origin and a size, to define their frame. A CGRect structure contains no references to a center point. At the same time, UIView instances depend on their center property to update a view's position when you move a view to a new view. Unfortunately, Core Graphics doesn't use centers as a primary rectangle concept. As far as centers are concerned, the built-in utilities in Core Graphics are limited to recovering a rectangle's midpoint along the x- or y-axis.

You can bridge this gap by constructing functions that coordinate between the origin-based CGRect struct and center-based UIView objects. Such a function retrieves the center from a rectangle by building a point from the x and y midpoints. It takes one argument, a rectangle, and returns its center point:

```
CGPoint CGRectGetCenter(CGRect rect)
{
    CGPoint pt;

    pt.x = CGRectGetMidX(rect);
    pt.y = CGRectGetMidY(rect);

    return pt;
}
```

Moving a rectangle by its center point is another function that may prove helpful, and one that mimics the way UIView's work. Suppose, for example, that you need to move a view to a new position but need to keep it inside its parent's frame. To test before you move, you could use a function like this to offset the view frame to a new center:

```
CGRect CGRectMoveToCenter(CGRect rect, CGPoint center)
{
    CGRect newrect = CGRectZero;

    newrect.origin.x = center.x-(rect.size.width/2.0);
    newrect.origin.y = center.y-(rect.size.height/2.0);
    newrect.size = rect.size;

    return newrect;
}
```

You could then test that offset frame against the parent (use CGRectContainsRect() ) and ensure that the view won't stray outside its container.

Often you need to center one view in another. You can retrieve a rectangle that corresponds to a centered subrectangle by passing the outer view's bounds when adding a subview (the subview coordinate system needs to start with 0, 0) or its frame when adding a view to the outer view's parent:

```
CGRect CGRectCenteredInRect(CGRect subRect, CGRect mainRect)
{
    CGPoint xOffset = CGRectGetMidX(mainRect)-CGRectGetMidX(subRect);
    CGPoint yOffset = CGRectGetMidY(mainRect)-CGRectGetMidY(subRect);

    return CGRectOffset(rect, xOffset, yOffset);
}
```