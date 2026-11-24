![](bbox=[0.24, 0.105, 0.75, 0.335])

Figure 8.7 Setting the rectangle's origin

Because myPoint and the origin variable stored in myRect reference the same area in memory (as does the local variable pt), when you subsequently change the value of myPoint to (50, 50), the rectangle's origin is changed as well.

You can avoid this problem by modifying the setOrigin method so that it allocates its own point and sets the origin to that point. This is shown here:

```
-(void) setOrigin: (XYPoint *) pt
{
    if ( ! origin )
        origin = [[XYPoint alloc] init];

    origin.x = pt.x;
    origin.y = pt.y;
}
```

The method first tests to see if the instance variable origin is nonzero (make sure you understand that test and the use of the logical negation operator ! that's used). Recall that all instance variables are initially set to zero. So when a new Rectangle object is allocated, its instance variables, which includes origin, will be set to zero.

If the origin is zero, the setOrigin method will allocate and initialize a new XYPoint object and store the reference to it in the origin.

The method then sets the newly allocated XYPoint object to the x, y coordinates of the argument to the method. Study this method until you fully understand how it works.

The change to the setOrigin method means that each Rectangle instance now owns its XYPoint instance. Even though it is now responsible for allocating the memory for that XYPoint, it should also now become responsible for releasing that memory. In general, when a class contains other objects, at times you will want to have it own some or all of those objects. In the case of a rectangle, it makes sense for the Rectangle class to own its origin