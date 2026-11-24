
The second reason, as has been previously noted, is that the iOS runtime environment doesn't support garbage collection, so you don't have a choice when developing programs for that platform.

The third reason applies to you if you plan on writing library routines, plugins, or shared code. Since that code might be loaded into a garbage-collected or non garbage-collected process, it has to be written to work in both environments. That means, you need to write your code using the memory management techniques described throughout this book. It also means you have to test your code with garbage-collection disabled and enabled.

If you decide to use garbage collection, you must turn it on when building programs with Xcode. You can do this through the Project, Edit Project Settings menu. Under the “GCC 4.x—Code Generation” settings, you’ll see a setting called Objective-C Garbage Collection. Changing from its default value of Unsupported to Required specifies that your program will be built with automatic garbage collection enabled (see Figure 17.1).

![](img/5fde706c2403471710635b881cbb8ab4_432_0.png)

Figure 17.1 Enabling garbage collection.

When garbage collection is enabled, your program can still make its retain, autorelease, release, and dealloc method calls. However, they’ll all be ignored. In that way, you can develop a program that can run in both memory-managed and garbage-collected environments. However, this also implies that if your code is to run in both environments, that you can’t do any work in a dealloc method that you provide. That’s because, as stated, dealloc calls are ignored when garbage-collection is enabled.

> **Note**
> 
> The memory-management techniques described in this chapter will suffice for most applications. However, in more advanced cases, such as when writing multithreaded applications, you might need to do more.

## Exercises

- 1. Write a program to test the effects of adding and removing entries in a dictionary on the reference count of the objects you add and remove.

- 2. What effect do you think the NSArray's replaceObjectAtIndex:withObject: method will have on the reference count of the object that is replaced in the array? What effect will it have on the object placed into the array? Write a program to test it. Then consult your documentation on this method to verify your results.

- 3. Return to the Fraction class you worked with throughout Part I, “The Objective-C Language.” For your convenience, it is listed in Chapter 21, “Writing iOS Applications.” Modify the various MathOps category methods to add the fractions resulting from each operation to the autorelease pool. When that is done, can you write a statement like this: [fractionA add: fractionB] print; without leaking memory? Explain your answer.

- 4. Choose any two programs in this book and build and run them in Xcode with garbage collection turned on. Verify that when garbage collection is on, method calls such as retain, autorelease, and release are ignored.

*This page intentionally left blank*

## Copying Objects

This chapter discusses some of the subtleties involved in copying objects. We introduce the concept of shallow versus deep copying and discuss how to make copies under the Foundation framework.

Chapter 8, “Inheritance,” discussed what happens when you assign one object to another with a simple assignment statement, such as here:

```
origin = pt;
```

In this example, origin and pt are both XYPoint objects that we defined like this:

```
@interface XYPoint: NSObject
{
    int x;
    int y;
}
...
@end
```

Recall that the effect of the assignment is to simply copy the address of the object pt into origin. At the end of the assignment operation, both variables point to the same location in memory. Making changes to the instance variables with a message such as

```
[origin setX: 100 andY: 200];
```

changes the x, y coordinate of the XYPoint object referenced by both the origin and pt variables because they both reference the same object in memory.

The same applies to Foundation objects: Assigning one variable to another simply creates another reference to the object (but it does not increase the reference count, as discussed in Chapter 17, “Memory Management”). So if dataArray and dataArray2 are both NSMutableArray objects, the following statements remove the first element from the same array that both variables reference:

```
dataArray2 = dataArray;
[dataArray2 removeObjectAtIndex: 0];
```

## The copy and mutableCopy Methods

The Foundation classes implement methods known as copy and mutableCopy that you can use to create a copy of an object. This is done by implementing a method in conformance with the <NSCopying> protocol for making copies. If your class needs to distinguish between making mutable and immutable copies of an object, you must implement a method according to the <NSMutableCopying> protocol as well. You learn how to do that later in this section.

Getting back to the copy methods for the Foundation classes, given the two NSMutableArray objects dataArray2 and dataArray, as described in the previous section, the statement,

```
dataArray2 = [ dataArray mutableCopy ];
```

creates a new copy of dataArray in memory, duplicating all its elements. Subsequently, executing the statement,

```
[dataArray2 removeObjectAtIndex: 0];
```

removes the first element from dataArray2 but not from dataArray. Program 18.1 illustrates this.

## Program 18.1

```
#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSMutableArray *dataArray = [[NSMutableArray arrayWithObjects:
    @"one", @"two", @"three", @"four", nil];
    NSMutableArray *dataArray2;

    // simple assignment
    dataArray2 = dataArray;
    [dataArray2 removeObjectAtIndex: 0];

    NSLog (@"dataArray: ");
    for (NSString *elem in dataArray )
    NSLog (@" %@", elem);

    NSLog (@"dataArray2: ");
    for (NSString *elem in dataArray2 )
    NSLog (@" %@", elem);

    // try a copy, then remove the first element from the copy
    dataArray2 = [dataArray mutableCopy];
    [dataArray2 removeObjectAtIndex: 0];

    NSLog (@"dataArray: ");
for ( NSString *elem in dataArray )
    NSLog( @" %@ ", elem );
NSLog(@"dataArray2: ");
for ( NSString *elem in dataArray2 )
    NSLog( @" %@ ", elem );
[dataArray2 release];
[pool drain];
return 0;
}
```

## Program 18.1 Output

```
dataArray:
two
three
four
dataArray2:
two
three
four
dataArray:
two
three
four
dataArray2:
three
four
```

The program defines the mutable array object dataArray and sets its elements to the string objects @"one", @"two", @"three", and @"four". As we've discussed, the assignment dataArray2 = dataArray;

simply creates another reference to the same array object in memory.When you remove the first object from dataArray2 and subsequently print the elements from both array objects, it's no surprise that the first element (the string @"one") is gone from both array object references.

Next, you create a mutable copy of dataArray and assign the resulting copy to dataArray2. This creates two distinct mutable arrays in memory, both containing three elements. Now when you remove the first element from dataArray2, it has no effect on the contents of dataArray, as verified by the last output for dataArray2.

Note that making a mutable copy of an object does not require that the object being copied be mutable. The same applies to immutable copies. You can make an immutable copy of a mutable object.

Also note when making a copy of an array that the copy operation automatically increments the retain count for each element in the array. Therefore, if you make a copy of an array and subsequently release the original array, the copy still contains valid elements.

Because a copy of dataArray was made in the program using the mutableCopy method, you are responsible for releasing its memory. The last chapter covered the rule stating that you are responsible for releasing objects you create with one of the copy methods. This explains the inclusion of this line toward the end of Program 18.1:

```
[dataArray2 release];
```

## Shallow Versus Deep Copying

Program 18.1 fills the elements of dataArray with immutable strings (recall that constant string objects are immutable). In Program 18.2, you’ll fill it with mutable strings instead so that you can change one of the strings in the array. Take a look at Program 18.2 and see whether you understand its output.

## Program 18.2

```
#import <Foundation/NSObject.h>
#import <Foundation/NSArray.h>
#import <Foundation/NSString.h>
#import "Foundation/NSAutoreleasePool.h"

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSMutableArray *dataArray = [NSMutableArray arrayWithObjects:
    [NSString stringWithString: @"one"],
    [NSString stringWithString: @"two"],
    [NSString stringWithString: @"three"],
    nil];
    NSMutableArray *dataArray2;
    NSMutableString *mStr;
    NSLog (@"dataArray:  ");
    for ( NSString *elem in dataArray )
    NSLog (@" %@", elem);

    // make a copy, then change one of the strings
    dataArray2 = [dataArray mutableCopy];

    mStr = [dataArray objectAtIndex: 0];
    [mStr appendString: @" ONE"];

    NSLog (@"dataArray:  ");
    for ( NSString *elem in dataArray )
    NSLog (@" %@", elem);
    NSLog (@"dataArray2:  ");
    for ( NSString *elem in dataArray2 )
    NSLog (@" %@", elem);

    [dataArray2 release];
    [pool drain];
    return 0;
}
```
