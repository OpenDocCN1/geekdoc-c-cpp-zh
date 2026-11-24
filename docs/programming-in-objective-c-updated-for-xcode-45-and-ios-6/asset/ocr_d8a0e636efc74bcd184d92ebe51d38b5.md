```
NSLog (@"origin at (%i, %i)",
       myRect.origin.x, myRect.origin.y);

NSLog (@"area = %i, Perimeter = %i",
       [myRect area], [myRect perimeter]);
[myRect release];
[myPoint release];

[pool drain];
return 0;
}
```

# Program 8.4 Output

Rectangle w = 5, h = 8
Origin at (100, 200)
Area = 40, Perimeter = 26

Inside the main routine, you allocated and initialized a rectangle identified as myRect
and a point called myPoint. Using the setX:andY: method, you set myPoint to (100,
200). After setting the width and the height of the rectangle to 5 and 8, respectively,
you invoked the setOrigin method to set the rectangle's origin to the point indicated by
myPoint. The three printf calls then retrieve and print the values. The expression

myRect.origin.x

takes the XYPoint object returned by the accessor method origin method and applies the
dot operator to get the x-coordinate of the rectangle's origin. In a similar manner, the following
expression retrieves the y-coordinate of the rectangle's origin:

myRect.origin.y

# Classes Owning Their Objects

Can you explain the output from Program 8.5?

# Program 8.5

```
#import "Rectangle.h"
#import "XYPoint.h"

int main (int argc, char *argv[])
{
    NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];

    Rectangle *myRect = [[Rectangle alloc] init];
    XYPoint *myPoint = [[XYPoint alloc] init];
```