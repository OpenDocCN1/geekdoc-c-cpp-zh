# Recognizing Memory Problems

```
id pool = [NSAutoreleasePool new];
NSMutableString *str = [NSMutableString
stringWithString: @"example"];
[pool drain];
pool = [NSAutoreleasePool new];
NSSet *set = [NSSet setWithObject: str];
```

> From: prematureDealloc.m

One of the most common problems in Objective-C is premature deallocation. If you omit a -retain message somewhere, then you hang onto a pointer without increasing its reference count. If something else has a reference to it, or it was autoreleased, then this pointer can remain valid for a long time before suddenly becoming invalid.

When the pointer becomes invalid, you will usually get a crash inside objc_msgSend() with the Mac runtime, or objc_msg_lookup() with the GNU runtime. This happens because the runtime tries to look up the method to handle a message, but the class pointer is now pointing to something invalid.

You can find the object that was deallocated quite easily in the debugger by moving up the stack until you find the message receiver. You can also use the NSZombie class. When the NSZombieEnable environment variable is set, objects won't be deallocated. Instead, they will have their class set to NSZombie, which just logs