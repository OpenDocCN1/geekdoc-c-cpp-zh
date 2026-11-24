# Extension Through Inheritance: Adding New Instance Variables

Not only can you add new methods to effectively extend the definition of a class, but you can also add new instance variables. In both cases, the effect is cumulative. You can never subtract methods or instance variables through inheritance; you can only add--or, in the case of methods, add or override.

Let's return to our simple ClassA and ClassB classes and make some changes. Add a new instance variable, y, to ClassB, like so:

```
@interface ClassB: ClassA
{
    int y;
}

-(void) printVar;
@end
```

Even though ClassB might appear to have only one instance variable, called y, based on the previous declaration, it actually has two: It inherits the variable x from ClassA and adds its own instance variable y.

**Note**
Of course, it also has instance variables that it inherits from the NSObject class, but we choose to ignore this detail for now.

Let's put this together in a simple example to illustrate this concept (see Program 8.8).

# Program 8.8

```
// Extension of instance variables

#import <Foundation/Foundation.h>

// Class A declaration and definition
@interface ClassA: NSObject
{
    int x;
}

-(void) initVar;
@end

@implementation ClassA
-(void) initVar
{
    x = 100;
}
@end
```