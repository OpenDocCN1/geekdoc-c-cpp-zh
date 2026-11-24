# 200 Chapter 9 Polymorphism, Dynamic Typing, and Dynamic Binding

the inheritance hierarchy. Thus, mySquare is a member of the Square class—but it’s also “kind of” a Square, Rectangle, and NSObject because it exists in that class hierarchy (obviously, all objects should return YES for the isKindOf: test on the NSObject class, unless you’ve defined a new root object).

The test

```
if ( [Square respondsTo: @selector (alloc)] == YES )
```

tests whether the class Square responds to the class method alloc, which it does because it’s inherited from the root object NSObject. Realize that you can always use the class name directly as the receiver in a message expression, and you don’t have to write this in the previous expression (although you could if you wanted):

```
[Square class]
```

That’s the only place you can get away with that. In other places, you need to apply the class method to obtain the class object.

# Exception Handling Using @try

Good programming practice dictates that you try to anticipate problems that can occur in your program. You can do this by testing for conditions that could cause a program to terminate abnormally and handling these situations, perhaps by logging a message and gracefully terminating the program or taking some other corrective action. For example, you saw earlier in this chapter how you can test to see if an object responds to a particular message. In the case of error avoidance, performing this test while the program is executing is enable you to avoid sending an unrecognized message to an object. When an attempt is made to send such an unrecognized message, your program will typically terminate immediately by throwing what’s known as an exception.

Take a look at Program 9.4. We have no method called noSuchMethod defined in the Fraction class. When you compile the program, you will get warning messages to that effect.

# Program 9.4

```
#import "Fraction.h"

int main (int argc, char * argv []) {
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    Fraction *f = [[Fraction alloc] init];
    [f noSuchMethod];
    NSLog (@"Execution continues!");
    [f release];
    [pool drain];
    return 0;
}
```