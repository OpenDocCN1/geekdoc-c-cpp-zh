
## Chapter 17 Memory Management

- When you develop more sophisticated applications (such as Cocoa applications), autorelease pools can be created and destroyed during execution of the program (for Cocoa applications, that happens each time an event occurs). In such cases, if you want to ensure that your object survives automatic deallocation when the autorelease pool itself is released, you need to explicitly retain it. All objects that have a reference count greater than the number of autorelease messages they have been sent will survive the release of the pool.

- If you directly create an object using an alloc or copy method (or with an allocWithZone:, copyWithZone:, or mutableCopy method), you are responsible for releasing it. For each time you retain an object, you should release or autorelease that object.

- You don't have to worry about releasing objects that are returned by methods other than those noted in the previous rule. It's not your responsibility; those methods should have autoreleased those objects. That's why you needed to create the autorelease pool in your program in the first place. Methods such as stringWithString: automatically add newly created string objects to the pool by sending them autorelease messages. If you don't have a pool set up, you get a message that you tried to autorelease an object without having a pool in place.

### Garbage Collection

Up to this point in this book, you have been creating your programs to run in a memory-managed runtime environment. The memory-management rules summarized in the previous sections apply to such an environment, in which you deal with autorelease pools, issues related to retaining and releasing objects, and object ownership.

As of Objective-C 2.0, an alternate form of memory management, known as garbage collection, became available. With garbage collection, you don't have to worry about retaining and releasing objects, autorelease pools, or retain counts. The system automatically keeps track of what objects own what other objects, automatically freeing (or garbage-collecting) objects that are no longer referenced as space is needed during the program's execution.

If things can be that simple, why didn't we just take advantage of garbage collection throughout this book and skip all the discussions about memory management? There are three reasons: First, even in an environment that supports garbage collection, it's best to know who owns your objects and to keep track of when you don't need them anymore: This will make you more meticulous about writing your code because you will understand the relationships of your objects to each other and their life span in your program.

The second reason, as we've seen previously noted, is that the iPhone runtime environment doesn't support garbage collection, so you don't have a choice when developing programs for that platform.

The third reason applies to if you plan on writing library routines, plugins, or shared code. Since that code might be loaded into a garbage-collected or non-garbage-collected process, it has to be written to work in both environments. That means, you need to write your code using the memory management techniques described throughout this book. It also means you have to test your code with garbage-collection disabled and enabled.

If you decide to use garbage collection, you must turn it on when building programs with Xcode. You can do this through the Project > Edit Project Settings menu. Under the “GCC 4.0 – Code Generation” settings, you’ll see a setting called Objective-C Garbage Collection. Changing that from its default value of Unsupported to Required specifies that your program will be built with automatic garbage collection enabled (see Figure 17.1).

![](img/baa6a987bf81f56f303131b940ee64a8_431_0.png)

### Figure 17.1 Enabling garbage collection.

When garbage collection is enabled, your program can still make its retain, autorelease, release, and dealloc method calls. However, they’ll all be ignored. In that way, you can develop a program that can run in both memory-managed and garbage-collected environments. However, this also implies that if your code is to run in both environments, that you can’t do any work in a dealloc method that you provide. That’s because, as stated, dealloc calls are ignored when garbage-collection is enabled.

> **Note**
> 
> The memory management techniques described in this chapter will suffice for most applications. However, in more advanced cases, such as when writing multithreaded applications, you might need to do more. To learn more about these issues and others related to garbage collection, see Appendix D, “Resources.”

## Exercises

- 1. Write a program to test the effects of adding and removing entries in a dictionary on the reference count of the objects you add and remove.

- 2. What effect do you think the NSArray’s replaceObjectAtIndex:withObject: method will have on the reference count of the object that is replaced in the array? What effect will it have on the object placed into the array? Write a program to test it. Then consult your documentation on this method to verify your results.

- 3. Return to the Fraction class you worked with throughout Part I, “The Objective-C Language.” For your convenience, it is listed in Appendix D, “Resources.” Modify that class to work under the Foundation framework. Then add messages as appropriate to the various MathOps category methods to add the fractions resulting from each operation to the autorelease pool. When that is done, can you write a statement like this:
  `[[fraction add: fraction] print];`
  without leaking memory? Explain your answer.

- 4. Return to your AddressBook and AddressCard examples from Chapter 15. Modify each dealloc method to print a message when the method is invoked. Then run some of the sample programs that use these classes, to ensure that a dealloc message is sent to every AddressBook and AddressCard object you use in the program before reaching the end of main.

- 5. Choose any two programs in this book and build and run them in Xcode with garbage collection turned on. Verify that when garbage collection is on, method calls such as retain, autorelease, and release are ignored.

## 18 Copying Objects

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

changes the x,y coordinate of the XYPoint object referenced by both the origin and pt variables because they both reference the same object in memory.

The same applies to Foundation objects. Assigning one variable to another simply creates another reference to the object (but it does not increase the reference count, as discussed in Chapter 17, “Memory Management”). So if dataArray1 and dataArray2 are both NSMutableArray objects, the following statements remove the first element from the same array that both variables reference:

```
dataArray2 = dataArray1;
[dataArray2 removeObjectAtIndex: 0];
```

### The copy and mutableCopy Methods

The Foundation classes implement methods known as copy and mutableCopy that you can use to create a copy of an object. This is done by implementing a method in conformance with the <NSCopying> protocol for making copies. If your class needs to distinguish between making mutable and immutable copies of an object, you must implement a method according to the <NSMutableCopying> protocol as well. You learn how to do that later in this section.

Getting back to the copy methods for the Foundation classes, given the two NSMutableArray objects dataArray2 and dataArray, as described in the previous section, the statement

```
dataArray2 = [dataArray mutableCopy];
```

creates a new copy of dataArray in memory, duplicating all its elements. Subsequently, executing the statement

```
[dataArray2 removeObjectAtIndex: 0];
```

removes the first element from dataArray2 but not from dataArray. Program 18.1 illustrates this.

### Program 18.1

```
#import <Foundation/NSObject.h>
#import <Foundation/NSArray.h>
#import <Foundation/NSString.h>
#import <Foundation/NSAutoreleasePool.h>

int main (int argc, char *argv[]) {
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSMutableArray *dataArray = [NSMutableArray arrayWithObjects:
                             @"one", @"two", @"three", @"four", nil];
    NSMutableArray *dataArray2;

    // simple assignment
    dataArray2 = dataArray;
    [dataArray2 removeObjectAtIndex: 0];

    NSLog (@"dataArray: ");
    for (NSString *elem in dataArray)
        NSLog (@" %@", elem);
    NSLog (@"dataArray2: ");
    for (NSString *elem in dataArray2)
        NSLog (@" %@", elem);

    // try a Copy, then remove the first element from the copy
```
