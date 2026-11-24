understand that test and the use of the logical negation operator ! that’s used.) Recall that all instance variables are initially set to zero. So when a new Rectangle object is allocated, its instance variables, which include origin, will be set to zero.

If the origin is zero, the setOrigin: method will allocate and initialize a new XYPoint object and store the reference to it in the origin.

The method then sets the newly allocated XYPoint object to the x, y coordinates of the argument to the method. Study this method until you fully understand how it works.

The change to the setOrigin: method means that each Rectangle instance now owns its XYPoint instance. Even though it is now responsible for allocating the memory for that XYPoint, it should also now become responsible for releasing that memory. In general, when a class contains other objects, at times you will want to have it own some or all of those objects. In the case of a rectangle, it makes sense for the Rectangle class to own its origin because that is a basic attribute of a rectangle. Only the class’s accessor methods should be able to set or retrieve that origin. That’s consistent with the notion of data encapsulation.

With your modified method, recompiling and rerunning Program 8.5 produces the error messages shown as Figure 8.8.

```
```
[origin setX: pt.x andY: pt.y];

error: request for member 'x' in something not a structure or union
error: request for member 'y' in something not a structure or union
warning: no '-setXandY:' method found
(Messages without a matching method signature will be assumed to return 'id' and accept '...' as arguments.)
```
```

# Figure 8.8 Compiler error messages

Oops! The problem here is that you’ve referenced some instance variables from the XYPoint class in your modified method, so now the compiler needs more information about it than the @class directive provides. In this case, you must go back to your Rectangle.h header file and replace that directive with an import instead, like so:

```
```
#import "XYPoint.h"
```
```

# Program 8.5B Output

```
```
Origin at (100, 200)
Origin at (100, 200)
```
```

That’s better. This time, changing the value of myPoint to (50, 50) inside main had no effect on the rectangle’s origin because a copy of the point was created inside the Rectangle’s setOrigin: method.

Incidentally, we didn’t synthesize the origin methods here because the synthesized setter setOrigin: method would have behaved just like the one you originally wrote. That is, by default, the action of a synthesized setter is to simply copy the object pointer, not the object itself.

You can synthesize a different type of setter method that instead does make a copy of the object.