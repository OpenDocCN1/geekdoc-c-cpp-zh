
- Sending an object a `retain` message increases its retain count by one.
- Sending an object a `release` message reduces its retain count by one.
- An `autorelease` message has no immediate effect, but it arranges to send a release message to its receiver at some future time.
- When an object's retain count reaches zero, the object is deallocated.

Reference counting is an effective way to manage memory, but you have to follow the rules.

### The rules:

- You own any object that you have created with a method that begins with "alloc", "new", or has "copy" in the method name.
- You do not own an object returned to you by any other method. The returned object might be autoreleased; it might not be. You don't care. The only thing that counts is that you do not own the object.
- You can take ownership of an object by sending it a `retain` message.
- When you are finished using an object that you own, you must relinquish ownership by sending the object a `release` message or an `autorelease` message. If you don't own an object, you must not send it a `release` message or an `autorelease` message.

### Some auxiliary rules:

- If you receive an object from a method that is not one of the creation methods, and you want to store it in an instance variable for future use, you must take ownership of the received object. (This rule has an exception for weak references.)
- If you have an object that has taken ownership of any of the objects stored in its instance variables, your object must implement a `dealloc` method to release those objects when it is being deallocated.

### Exercises

- 1. Write a small program that creates an object, and then sends the object a `retain` message followed by two `release` messages, one to balance the creation and one to balance the `retain`.
  - Add statements that log the object's retain count (using the method `retainCount`) after the creation, the `retain` message, and the first `release` message. Verify that the retain counts are what you expect.
  - Why would it be a bad idea to try and verify that the object's retain count is zero after the second `release` message?

The `retainCount` method works for illustrative purposes in this simple exercise, but, as noted in the chapter, it isn't of much help when you are debugging a real program.

- 2. This exercise looks at the autorelease sequence:
  - Define a class that overrides `release` and `dealloc` with implementations that log when the method is being executed. In both cases, the `NSLog` statement goes at the beginning of the override implementation, and a call to the superclass implementation goes at the bottom of the implementation.
  - Write a small program that allocates and then autoreleases an instance of your class. Place `NSLog` statements just before and after the autorelease message, and just before and after the message that releases the autorelease pool. These log statements should just tell you that you have reached a particular point in the program. For example:
    `NSLog (@" just before the autorelease. " );`
  - Run the program. Make sure that you understand and can explain the output.

- 3. Make a retain cycle:
  - Implement skeleton versions of the `RockStar` class and the `Band` class, as shown in Listings 14.3, 14.4, 14.5, and 14.6.
  - Add log statements to both classes’ `dealloc` method.
  - Write a program that allocates a `RockStar` object and a `Band` object. Set the `Band`’s `leadSinger` instance variable to the `RockStar`, and the `RockStar`’s `band` instance variable to the `Band` object.
  - Send release messages that balance the allocation to both objects. Verify that neither object is deallocated.
  - Change your code so that `RockStar` now makes a weak reference to its `band`. Run the program again and verify that both objects now deallocate.

- 4. The following two lines of code both create an empty mutable array. What is the difference between them?

```
NSMutableArray *ar1 = [[NSMutableArray alloc] init];
```

```
NSMutableArray *ar2 = [NSMutableArray array];
```

What are the memory management implications? (Hint: Neither of your answers should contain the word “autorelease.”)

## Garbage Collection

A typical running Objective-C program continually allocates new objects. Most of these objects are needed only temporarily; there is no need for them to remain valid until the program terminates. If the program doesn’t return the bytes used for the unneeded objects, the program’s memory footprint continues to grow and its performance suffers. The previous chapter covered reference counted memory, a manual system for managing memory. This chapter covers garbage collection, an automatic system for managing memory, which was added to Objective-C in Mac OS X Leopard (v 10.5). Garbage collection is not available on iOS.

When you use garbage collection for your memory management, a separate thread, called the *garbage collector*, runs periodically. The garbage collector examines your program’s memory, determines which objects are in use, and deallocates any objects that are not being used.

This chapter explains the theory of garbage collection, how the Objective-C garbage collector works, how to use garbage collection in an Objective-C program, and covers some of the problems with the current implementation of Objective-C’s garbage collector.

### Garbage Collection: The Theory

The task of a garbage collector is to find objects that are no longer being used by a running program and deallocate them—return their bytes to the heap so that the bytes can be reused.

Garbage collection is simple in principle. Any object that is known to be in use or can be reached by following a chain of references (pointers) from an object known to be in use is considered to be “live.” All other objects are considered to be “garbage” and are collected. The memory used by the garbage objects is returned to the heap.

The garbage collector starts with an initial set of objects called the *root set*. The objects in the root set are objects that are known to be in use because they are held in variables on the stack or in external variables. The collector then does a knee-bone-connected-to-the-thigh-bone kind of analysis. It marks the root set as live, then marks any objects that the root set references as live. It continues following references and marking until it has

marked all objects that can be reached by a chain of references from the root set. Finally, it sweeps through memory deallocating any objects that haven't been marked as live.

Figure 15.1 shows a set of objects in a hypothetical program's memory as a collection cycle begins. An arrow going from one object to another indicates that the first object holds a reference (pointer) to the second object. Objects A and B are held in variables on the stack and object C is held in an external variable. They form the root set for this example. Objects D, E, F, I and J are live because each one of them can be reached by following a chain of pointers from one of the objects in the root set. Objects G, H, K, and L are garbage and will be collected. Notice that Object K is garbage even though Object H holds a pointer to it. Both are unreachable from the root set.

![](img/1c473c34992e5b9d1843b4f55f4a9a5d_326_0.png)

Figure 15.1 Objects reachable from the root set

Garbage collection solves the problem of retain cycles. As you saw in Chapter 14, “Reference Counting,” under reference counted memory management, it is possible for two or more objects to retain each other in such a way their reference counts can never fall to zero, even if no object outside the cycle retains them. As shown in Figure 15.2, cycles are not a problem under garbage collection.

![](img/1c473c34992e5b9d1843b4f55f4a9a5d_326_1.png)

Figure 15.2 Retain cycles

Objects G and J mutually reference each other. Objects I, K, and L reference each other in a three-object cycle. However, all five objects will be marked as garbage and collected because none of them is reachable from an object in the root set.
