
```
@autoreleasepool {
    statements
}
```

Xcode generates a template file with this directive at the start of main, even if you create a new project without ARC enabled.

When the end of an autorelease block is reached, the system drains the pool. This has the effect of sending a release message to every object that was sent an autorelease message and therefore added to the pool. And as you know, if any of those objects ends up getting their reference counts decremented to zero, those objects will be sent a dealloc message and their memory released.

Note that the autorelease pool doesn't contain the actual objects themselves, only a reference to the objects that are to be released when the pool is drained.

Not all newly created objects are added to the autorelease pool. In fact, any object created by a method whose name starts with the word alloc, copy, mutableCopy, or new is one that is not autoreleased. In such a case, you are said to own that object. When you own an object, you become responsible for releasing the memory taken up by that object when you're done using it. This is done by sending the object a release message. Or you can add it to the autorelease pool yourself by sending it an autorelease message.

This is what the main routine from Program 3.3 would look like if we used manual reference counting:

Click here to view code image

```
int main (int argc, char * argv[]) {
    @autoreleasepool {
        Fraction *frac1 = [[Fraction alloc] init];
        Fraction *frac2 = [[Fraction alloc] init];
        // Set 1st fraction to 2/3
        [frac1 setNumerator: 2];
        [frac1 setDenominator: 3];
        // Set 2nd fraction to 3/7
        [frac2 setNumerator: 3];
        [frac2 setDenominator: 7];
        // Display the fractions
        NSLog (@"First fraction is: ");
        [frac1 print];
        NSLog (@"Second fraction is: ");
        [frac2 print];
        [frac1 release];
        [frac2 release];
    }
    return 0;
}
```

Note that we release the two alloc'ed fraction objects at the end of main. Even though all your memory gets freed up when your application terminates anyway, the example illustrates the idea of releasing objects you own when you're done using them.

Let's take another look at the Fraction class's add: method used in Program 7.5:

Click here to view code image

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

Click here to view code image

```
Fraction *result = [[Fraction alloc] init] autorelease;
```

or like this:

```
return [result autorelease];
```

## The Event Loop and Memory Allocation

Cocoa and iOS applications run inside what's called a run or event loop. Think of an event as something that typically occurs by your performing some action (for example, you press a button on the iPhone) or by an implicit action (for example, something arrives over the network). To process the new event, the system creates a new autorelease pool and might call some method in your application to process it. When you're done handling the event, you return from your method and the system waits for the next event to occur. Before doing so, however, the system drains the autorelease pool. That means that any autoreleased objects you have created in processing that event will be destroyed, unless you have retained those objects so they will survive the draining of the pool. When using manual reference counting, you need to think about the autorelease pool and your objects surviving the draining of the pool at the end of the event loop.

Take a look at the following interface section that comes from an iOS application. Here we define a class called MyView containing one property named data:

Click here to view code image

```
#import <UIKit/UIKit.h>

@interface MyView : UIView
@property (nonatomic, retain) NSMutableArray *data;
@end
```

The retain attribute for the data property (only recognized for non-ARC compiled code) says the setter method should retain any objects that are assigned to the property, releasing the old value first. Assume we synthesize the accessor methods for our data property in the implementation section. Further assume we have a method called viewDidLoad that gets called by the system whenever our view gets loaded into memory. (You'll learn more about this when you study iOS application programming. For now, such details are not important.)

Let's say that inside your viewDidLoad method you want to allocate your data array. You insert the following line inside that method:

Click here to view code image

```
data = [NSMutableArray array];
```

As we've described how Foundation methods created autoreleased objects by default, the array method creates an autoreleased array, which you directly assign to your instance variable data. The problem is that the array will be destroyed as soon as the processing of the current event is completed. That's because it's created in an autorelease pool that will be drained at the end of the event loop. To ensure the array's survival through event loops, you have a few alternatives. Here are three different lines of code you could use instead that would work:

Click here to view code image

```
data = [[NSMutableArray array] retain]; // survives draining of pool
```

or

Click here to view code image

```
data = [[NSMutableArray alloc] init]; // not autoreleased
```

or

Click here to view code image

```
self.data = [NSMutableArray array]; // uses the setter method
```

In the last case, because the data property has the retain attribute, the autoreleased array will be retained. (Recall that assigning to self.data will cause the setter method to be used.) Note that in all three cases you must override dealloc to release your array when your myView object is to be destroyed:

```
-(void) dealloc {
[data release];
[super dealloc];
}
```

(The call to super allows for any inherited objects to be released. One other annoyance of using manual memory management has been having to remember to do the [super dealloc] last after releasing your own objects.) In many cases, when creating a new object using a framework method, you can choose between either creating an autoreleased object or creating an alloc'ed one. If your application will create many objects before the event loop ends and the pool will get drained, you might want to use the `alloc` approach. In that way, you can release your objects as soon as you're done using them, without having to wait for the end of event processing.

When dealing in a manual reference counting environment, in addition to properties being given attributes of `atomic` (default) or `nonatomic`, they can also be given attributes of `assign` (default), `retain`, or `copy`.

Here's how to think about how the last three mentioned attributes are implemented when using a setter method to set the value of a property, for example:

```
self.property = newValue;
```

The `assign` attribute works like this:

```
property = newValue;
```

The `retain` attribute works like this:

Click here to view code image

```
if (property != newValue) {
    [property release];
    property = [newValue retain];
}
```

And the `copy` attribute works like this:

Click here to view code image

```
if (property != newValue) {
    [property release];
    property = [newValue copy];
}
```

## Summary of Manual Memory Management Rules

Here are some rules to remember when working with a project compiled without ARC or garbage collection:

- If you need to hold on to an object to make sure it doesn't get destroyed by someone else, you should `retain` it. Make sure to `release` the object when you're done with it.
- Sending a `release` message does not necessarily destroy an object. When an object's reference count is decremented to 0, the object is destroyed. The system does this by sending the `dealloc` message to the object to free its memory.
- Release any objects that you have retained or have created using a `copy`, `mutableCopy`, `alloc`, or `new` method. This includes properties that have the `retain` or `copy` attribute. You can override `dealloc` to release your instance variables at the time your object is to be destroyed.
- The autorelease pool provides for the automatic release of objects when the pool itself is drained. The system does this by sending a `release` message to each object in the pool for each time it was autoreleased. Each object in the autorelease pool whose reference count goes down to 0 is sent a `dealloc` message to destroy the object.
- If you no longer need an object from within a method but need to return it, send it an `autorelease` message to mark it for later release. The `autorelease` message does not
