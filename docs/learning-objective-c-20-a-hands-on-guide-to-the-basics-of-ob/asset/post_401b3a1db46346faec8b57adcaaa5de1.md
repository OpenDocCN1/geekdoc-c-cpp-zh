
> Be careful of spelling. If you mistype and accidentally name your dealloc method dealloc or some other misspelling, it is the superclass dealloc that will be called. Any objects that your implementation of dealloc should release will be leaked. The compiler doesn't warn you about this. It thinks dealloc is just another method that you have declared for your subclass.

When you write a dealloc method, the [super dealloc] message should be the last line of the method. After [super dealloc] returns, the object has been destroyed; any references to self are invalid.

For example, consider adding a final logging statement to the NamedAccumulator class dealloc method (refer to Listing 6.4).

If you code the dealloc method like this:

```
- (void) dealloc
{
    // WRONG
    // super dealloc];
    NSLog(@"The final total of %@ is %d", [self name], [self total ]);
    [name release];
}
```

the program crashes when the dealloc method is executed:

```
*** -[NamedAccumulator name]:
 message sent to deallocated instance 0x10010d6b0
```

The correct way to code this method is as follows:

```
- (void) dealloc
{
    // Correct
    NSLog(@"The final total of %@ is %d", [self name], [self total ]);
    [name release];

    [super dealloc];
}
```

In the preceding code, note also that the [self name] message precedes the [name release] message. Releasing an instance variable may cause it to be deallocated.

## Copying Objects

Copying objects is more difficult than it might seem at first glance, thanks to a bit of what could be termed deceptive advertising. NSObject implements a method named copy. Seeing this, you might be tempted to go ahead and use the inherited copy method to copy one of your objects:

```
SomeClass *anObject = [[SomeClass alloc] init];
SomeClass *anObjectCopy = [anObject copy];
```

This compiles without a warning, but unless SomeClass has been coded properly, it results in an immediate crash.

NSObject’s implementation of copy invokes a method named copyWithZone: with a nil argument. The problem is that NSObject does not implement copyWithZone:. NSObject can’t implement copyWithZone: because it has no way of knowing what type of copy a particular subclass should implement or if that subclass should even allow copying at all.

> copyWithZone: allows you to specify which malloc zone to use when obtaining the bytes for the copy. The relationship of copy to copyWithZone: is the same as the relationship of alloc to allocWithZone:. Apple now discourages the use of any zone other than the default zone (the zone that is used when you invoke copyWithZone: with a nil argument).

Classes that permit copying adopt the NSCopying protocol. Protocols are covered in Chapter 13, “Protocols,” but for now it’s sufficient to note that all this means is that the class is required to implement copyWithZone:. When attempting to copy a Cocoa framework object, make sure the object’s class does adopt NSCopying (this is noted in the documentation for the class). There are many framework classes that cannot be copied.

If you want to copy objects of a class that you define, you must implement copyWithZone: yourself. Before proceeding, you need to make some decisions about what sort of copy your class should provide. The next two sections look at some of the things that you should take into account when designing a copyWithZone: for your class.

## Shallow and Deep Copies

If any of the instance variables in the object you are copying hold pointers (to other objects or to malloc’d memory), you must decide whether to fill in the corresponding instance variables of your newly created copy with the same pointers that are held in the original object. If you give your new copy the original pointers, you are making a shallow copy. The alternative is to copy any sub-objects in turn, and give the sub-object copies to your new object. This type of copy is called a deep copy.

Which should you do? This question can’t be answered in the abstract. It is something you must decide, based on the requirements of your program, when you design your classes. Here are the issues:

- A shallow copy leaves the copy and the original object entangled. If you make a change to one object by altering the state of a commonly held sub-object, the change is reflected in both the original object and the copy.
- A deep copy leaves two completely independent objects (as long as any copied sub-objects themselves implement a deep copy), but making a deep copy is a much more expensive operation (in both execution time and memory) than a shallow copy.
- A copy need not be exclusively a deep copy or a shallow copy. You can implement copying to deep copy some instance variables and shallow copy others.
- If a class's instance variables are all primitive C types, there is no difference between a deep copy and a shallow copy.

Most Cocoa framework classes that implement copying implement a shallow copy.

## Mutable and Immutable Copies

As you will see in Chapter 9, some Cocoa framework classes create immutable instances. An immutable object's instance variables cannot be changed after the object has been created. For example, instances of NSNumber and NSColor are immutable. If you want an NSNumber with a different value or an NSColor with different color components, you must create new objects. How is this enforced? The classes simply do not provide any methods for modifying their internal state.

Other framework classes such as NSString and the collection classes (NSArray, NSDictionary, and NSSet) create immutable instances, but have subclasses that can create mutable instances. For classes like these, NSObject provides the mutableCopy method.

> Note In a similar fashion to copy, NSObject's mutableCopy method just invokes mutableCopyWithZone: with a nil argument. As you've probably guessed, NSObject does not implement mutableCopyWithZone:. Implementing mutableCopyWithZone: is left to any immutable class that provides a mutable subclass. A class that implements mutableCopyWithZone: is said to adopt the NSMutableCopying protocol.

For example, NSArray allows copying and mutable copying. To get a mutable copy of an NSArray (one that has the same contents as the original array but permits you to add or delete objects to the array), you can code this:

```
NSArray *anArray = ...
NSMutableArray *aMutableCopyOfAnArray = [anArray mutableCopy];
```

Of course, you should check the documentation to make sure the class of the object you are copying supports mutable copying before attempting to make a mutable copy.

> Note The Foundation documentation is located at: http://developer.apple.com/mac/library/documentation/Cocoa/Reference/Foundation/ObjC_classic/ and the AppKit documentation is located at: http://developer.apple.com/mac/library/documentation/Cocoa/Reference/ApplicationKit/ObjC_classic/.

## Implementing Copying in Your Own Classes

If instances of your class are supposed to be immutable, you can implement copyWithZone: by sending the object you are copying an additional retain message:

```
- (id) copyWithZone:(NSZone*) zone
{
    return [self retain]; // self is an instance an immutable class
}
```

Because an immutable object cannot be modified, there will never be any difference between the original and a copy. You can use the original as the copy as long as you add a retain, as shown in this example, so that the object will not disappear on you until you are ready to release it.

In the more typical case, where the object you are copying is mutable, you must allocate storage for a new object and then initialize the new object with values derived from the original object.

The usual recommendation for implementing copyWithZone: is to call the superclass implementation of copyWithZone: to create the new copy and fill in any instance variables defined in the superclass. The rest of the subclass implementation of copyWithZone: then fills in any instance variables defined in the subclass and returns the copy.

Unfortunately, you can’t do this if your class is a direct subclass of NSObject or any other class that doesn’t implement copyWithZone:. In that case, you must call allocate and initialize the copy yourself. Using the TeeShirt class example, a first attempt at a copyWithZone: method might look like Listing 6.5.

### Listing 6.5 TeeShirt copyWithZone: (Version 1)

```
- (id) copyWithZone:(NSZone*) zone
{
    id copiedTeeShirt =
        [TeeShirt allocWithZone: zone]; // Bug in waiting!
        initWithShirtSize: [self shirtSize] color: [self color]];
    return copiedTeeShirt;
}
```

This works for copying TeeShirt instances, but it is a bug in waiting if you ever decide to subclass TeeShirt. To see why, define a SloganTeeShirt class that extends TeeShirt by adding a string to print on the front of the shirt, as shown in the following code:

```
#import "TeeShirt.h"
@interface SloganTeeShirt : TeeShirt
{
    NSString* slogan;
}
```
