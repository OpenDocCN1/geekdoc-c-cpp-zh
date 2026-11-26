# # Autoreleasing Variables

The retain message is processed immediately when it is sent. Until you send a release message, you own the object you have retained, and you can rely on it being present.

# TIP

Your ownership might not be unique because there may be other owners. Each one is guaranteed that the object will be there until the owner releases it. It might be there longer if other owners still own it, but once you have released your ownership, you don't care.

As you saw in Listing 16.1, it is common to release a number of objects at the same time when you are finished with them. In many cases, your retain messages are scattered through your code as you encounter the need for them, but you may release them at a known location (such as a dealloc method). The NSAutoreleasePool class lets you add to-be-released objects to a pool from which they are all released at the same time. This is particularly useful in tight loops where the objects are being retained and released in rapid succession.

Before ARC, this was implemented with a class. Your code would look like this:

```
NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];
// code in which you retain objects
[pool release];
```

Once you have a pool, you add objects to it as you create them. NSObject protocol has an autorelease method that adds that object to the current autorelease pool. It’s typically used in this way:

```
[[SomeObject alloc] init] autorelease]
```

You no longer have to deal with autorelease pools directly. You use a compiler directive that is similar to a try block to delimit the pool. The syntax is quite simple: Use the @autoreleasepool directive and place the code for the objects to be autoreleased in brackets. Here is how the previous code is now written:

```
@autoreleasepool {
// code in which you retain objects
}
```

A frequent use of an @autoreleasepool block is to delimit code in which a large number of objects are created. On exit from the block, they are released. ARC would get around to doing so, but this can speed up the process and reduce the memory footprint.