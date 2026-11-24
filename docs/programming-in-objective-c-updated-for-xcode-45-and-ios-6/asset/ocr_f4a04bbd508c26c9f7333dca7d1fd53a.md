```
myRect.origin = endPoint;
...
[startPoint release];
[endPoint release];
[myRect release];
```

The copy of the XYPoint startPoint stored in the origin member of myRect will not be released because it is overwritten by the second origin (endPoint) that is stored there; That origin is released properly when the rectangle itself is released, based on your new release method.

You would have to ensure that, before you set a new origin in your rectangle, the old one was released. You could handle this in the setOrigin: method, as follows:

```
-(void) setOrigin: (XYPoint *) pt
{
 if (origin)
 [origin release];

 origin = [[XYPoint alloc] init];

 [origin setX: pt.x andY: pt.y];
}
```

Luckily, when you synthesize your accessor methods, you can also have the compiler automatically handle this issue for you.

# Extension Through Inheritance: Adding New Instance Variables

Not only can you add new methods to effectively extend the definition of a class, but you can also add new instance variables. In both cases, the effect is cumulative. You can never subtract methods or instance variables through inheritance; you can only add—or, in the case of methods, add or override.

Let's return to our simple ClassA and ClassB classes and make some changes. Add a new instance variable, y, to ClassB, like so:

```
@interface ClassB : ClassA
{
 int y;
}
```

```
-(void) printVar;
@end
```

Even though ClassB might appear to have only one instance variable, called y, based on the preceding declaration, it actually has two: It inherits the variable x from ClassA and adds its own instance variable y.