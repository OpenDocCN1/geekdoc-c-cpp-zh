# A Point Class and Memory Allocation

The Rectangle class stores only the rectangle's dimensions. In a real-world graphical application, you might need to keep track of all sorts of additional information, such as the rectangle's fill color, line color, location (origin) inside a window, and so on. You can easily extend your class to do this. For now, let's deal with the idea of the rectangle's origin. Assume that the "origin" means the location of the rectangle's lower-left corner within some Cartesian coordinate system (x, y). If you were writing a drawing application, this point might represent the location of the rectangle inside a window, as depicted in Figure 8.4.

![](bbox=[0.39, 0.326, 0.59, 0.426])

Figure 8.4 A rectangle drawn in a window

In Figure 8.4, the rectangle's origin is shown at (x1, y1).
You could extend your Rectangle class to store the x, y coordinate of the rectangle's origin as two separate values. Or you might realize that, in the development of your graphics application, you'll have to deal with a lot of coordinates, and, therefore, decide to define a class called XYPoint (you might recall this problem from exercise 7 in Chapter 3):

```
#import <Foundation/Foundation.h>

@interface XYPoint: NSObject
{
    int x;
    int y;
}
@property int x, y;

-(void) setX: (int) xVal and: (int) yVal;
@end
```

Now let's get back to your Rectangle class. You want to be able to store the rectangle's origin, so you'll add another instance variable, called origin, to the definition of your Rectangle class:

```
@interface Rectangle: NSObject
{

```