# A Point Class and Object Allocation

The `Rectangle` class stores only the rectangle's dimensions. In a real-world graphical application, you might need to keep track of all sorts of additional information, such as the rectangle's fill color, line color, location (origin) inside a window, and so on. You can easily extend your class to do this. For now, let's deal with the idea of the rectangle's origin. Assume that the `origin` means the location of the rectangle's lower-left corner within some Cartesian coordinate system (x, y). If you were writing a drawing application, this point might represent the location of the rectangle inside a window, as depicted in Figure 8.4.

![](bbox=[0.33, 0.19, 0.66, 0.36])

Figure 8.4 A rectangle drawn in a window

In Figure 8.4, the rectangle's origin is shown at (x1, y1).

You could extend your `Rectangle` class to store the x, y coordinate of the rectangle's origin as two separate values. Or you might realize that, in the development of your graphics application, you'll have to deal with a lot of coordinates and, therefore, decide to define a class called `XYPoint`. (You might recall this problem from exercise 7 in Chapter 3.)

Click here to view code image

```
#import <Foundation/Foundation.h>

@interface XYPoint: NSObject

@property int x, y;

– (void) setX: (int) xVal andY: (int) yVal;
@end
```

Now let's get back to your `Rectangle` class. You want to be able to store the rectangle's origin, so you add an instance variable, called `origin`, to the definition of your `Rectangle` class:

```
@implementation Rectangle
{
    XYPoint *origin;
}
...
```

It seems reasonable to add a method to set the rectangle's origin and to retrieve it. To illustrate an important point, we won't synthesize the accessor methods for the origin now. Instead, we'll write them themselves.