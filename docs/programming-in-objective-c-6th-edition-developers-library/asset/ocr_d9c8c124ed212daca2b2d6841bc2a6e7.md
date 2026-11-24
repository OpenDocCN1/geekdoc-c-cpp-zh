text.
Program 9.3 asks some questions about the `Square` and `Rectangle` classes defined in Chapter 8, “Inheritance.” Try to predict the results from this program before looking at the actual output (no peeking!).

# Program 9.3

Click here to view code image

```
#import "Square.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Square *mySquare = [[Square alloc] init];

        // isMemberOf:

        if ( [mySquare isMemberOfClass: [Square class]] == YES )
            NSLog (@"mySquare is a member of Square class");

        if ( [mySquare isMemberOfClass: [Rectangle class]] == YES )
            NSLog (@"mySquare is a member of Rectangle class");

        if ( [mySquare isMemberOfClass: [NSObject class]] == YES )
            NSLog (@"mySquare is a member of NSObject class");

        // isKindOf:

        if ( [mySquare isKindOfClass: [Square class]] == YES )
            NSLog (@"mySquare is a kind of Square");

        if ( [mySquare isKindOfClass: [Rectangle class]] == YES )
            NSLog (@"mySquare is a kind of Rectangle");

        if ( [mySquare isKindOfClass: [NSObject class]] == YES )
            NSLog (@"mySquare is a kind of NSObject");

        // respondsTo:

        if ( [mySquare respondsToSelector: @selector (setSide:)] == YES )
            NSLog (@"mySquare responds to setSide: method");

        if ( [mySquare respondsToSelector: @selector (setWidth:andHeight:)] == YES )
            NSLog (@"mySquare responds to setWidth:andHeight: method");

        if ( [Square respondsToSelector: @selector (alloc)] == YES )
            NSLog (@"Square responds to alloc method");

        // instancesRespondTo:

        if ([Rectangle instancesRespondToSelector: @selector (setSide:)] == YES)
            NSLog (@"Instances of Rectangle respond to setSide: method");

        if ([Square instancesRespondToSelector: @selector (setSide:)] == YES)
            NSLog (@"Instances of Square respond to setSide: method");

        if ([Square isSubclassOfClass: [Rectangle class]] == YES)
```