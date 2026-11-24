memory gets freed up when your application terminates anyway, the example illustrates the idea of releasing objects you own when you're done using them.

Let's take another look at the Fraction class's add: method used in Program 7.5:

+   Click here to view code image

```
-(Fraction *) add: (Fraction *) f
{
    // To add two fractions:
    // a/b + c/d = ((a*d) + (b*c)) / (b * d)
    // result will store the result of the addition

    Fraction *result = [[Fraction alloc] init];

    result.numerator = numerator * f.denominator + denominator *
        f.numerator;
    result.denominator = denominator * f.denominator;

    [result reduce];

    return result;
}
```

When using manual memory management, this method presents a problem. The result object is alloc'ed and returned from the method after the calculations have been performed. Because the method has to return that object, it can't release it—that would cause it to be destroyed right then and there. Probably the best way to resolve this issue is to autorelease the object so that its value can be returned, with its release delayed until the autorelease pool is drained. You can take advantage of the fact that the autorelease method returns its receiver and embeds it in expressions like this:

+   Click here to view code image

```
Fraction *result = [[Fraction alloc] init] autorelease];
```

or like this:

```
return [result autorelease];
```

# The Event Loop and Memory Allocation

Cocoa and iOS applications run inside what's called a run or event loop. Think of an event as something that typically occurs by your performing some action (for example, you press a button on the iPhone) or by an implicit action (for example, something arrives over the network). To process the new event, the system creates a new autorelease pool and might call some method in your application to process it. When you're done handling the event, you return from your method and the system waits for the next event to occur. Before doing so, however, the system drains the autorelease pool. That means that any autoreleased objects you have created in processing that event will be destroyed, unless you have retained those objects so they will survive the draining of the pool. When using manual reference counting, you need to think about the autorelease pool and your objects surviving the draining of the pool at the end of the event loop.

Take a look at the following interface section that comes from an iOS application. Here we define a class called MyView containing one property named data:

+   Click here to view code image

```
#import <UIKit/UIKit.h>
```