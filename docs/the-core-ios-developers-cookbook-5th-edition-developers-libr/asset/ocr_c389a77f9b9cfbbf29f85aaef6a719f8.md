convertRect:toView: and convertRect:fromView: work with CGRect structures rather than CGPoint ones.

Be aware that the coordinate system for an iOS device may not match the pixel system used to display that system. The discrete 640×960-pixel Retina display on the iPhone 4S, for example, is addressed through a continuous 320×480 coordinate system in the SDK, defined as points. Although you can supply higher-quality art to fill those pixels on Retina display units, any locations you specify in points in your code access the coordinate based on the resolution of the lower pixel-density units. The position (160.0, 240.0) in points remains approximately in the center of the 3.5-inch iPhone or iPod touch screens, regardless of pixel density. That center point moves to (160.0, 284.0) on 4-inch iPhones and iPod touches, which use Retina displays.

> Note
> The UIScreen class provides a property called scale that defines the relationship between a display’s pixel density and its point system. A screen’s scale is used to convert from the logical coordinate space of the view system (measured in points and approximately equal to 1/160 inch) to the physical pixel coordinates. Retina displays use a scale of 2.0, and non-Retina displays use a scale of 1.0.

# Recipe: Working with View Frames

When you change a view’s frame manually (rather than letting Auto Layout do the dirty work), you update its size (that is, its width and height) and its location. For example, you might move a frame as follows:

```
CGRect initialRect = CGRectMake(0.0f, 0.0f, 100.0f, 100.0f);
myView = [[UIView alloc] initWithFrame:initialRect];
[topView addSubview:myView];
myView.frame = CGRectMake(0.0f, 30.0f, 100.0f, 100.0f);
```

This code creates a subview located at (0.0, 0.0) and then moves it down to (0.0, 30.0).

This approach for moving views is fairly uncommon. The iOS SDK does not expect you to move views by changing frames. Instead, it focuses on a view’s position. The preferred way to do this is by setting the view’s center. This is a view property, which you can set directly:

```
myView.center = CGPointMake(160.0f, 55.0f);
```

Although you might expect the SDK to offer a way to move a view by updating its origin, no such option exists. It’s easy enough to build your own view class category. Retrieve the view frame, set the origin to the requested point, and then update the frame with the change. This snippet creates a new origin property that lets you retrieve and change the view’s origin:

+   - (void)setOrigin:(CGPoint)aPoint
+   {
+       CGRect newFrame = self.frame;