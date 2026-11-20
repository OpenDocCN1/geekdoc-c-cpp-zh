```
NSUInteger length = [mutableData length];
```

Because the compiler thinks mutableData is no longer needed (it doesn't understand the relationship of mutableBytes to mutableData), it steals mutableData's slot on the stack for another variable (that is, to save space the compiler stores another variable at the address on the stack where mutableData was stored). If the collector wakes up and runs during the while loop, it notices that there is no longer any strong reference to mutableData. The collector collects mutableData leaving mutableBytes pointing to memory that has been relocated and may be reallocated to a different object.

You can fix this by placing a message (any message) to mutableData after the while loop:

```
NSMutableData *mutableData = ...
char *bytes = [mutableData mutableBytes];
NSUInteger length = [mutableData length];
while ( length )
{
    // Do something with mutableBytes.
    length--;
}
[mutableData self];
...
```

[mutableData self] doesn't really do anything—it returns a pointer to mutableData, which is then discarded—but it is enough to keep the compiler from giving away mutableData's spot on the stack until after the while loop completes.

# Falsely Rooted Objects

Another oddity is that, due to the way the stack is implemented, the collector can't always determine exactly where the stack ends. To avoid leaks, the collector errs on the side of caution and looks for objects a bit beyond the nominal end of the stack. If the collector finds a pointer to an object that was left on the stack from a previous function call, the object becomes falsely rooted. The collector considers it a root object and doesn't collect it even though it is not being used. The following function call fixes the problem by zeroing out the unused portions of the stack:

```
objc_clear_stack(OBJ_CLEAR_RESIDENT_STACK);
```

If you are writing a GUI program, you don't have to worry about this. The AppKit arranges to call objc_clear_stack for you periodically. However, if you are writing a Foundation program, you may want to call objc_clear_stack yourself at intervals.

# Garbage Collection Pro and Con

Using garbage collection is an option, not a requirement. The following sections list some of the things that you should consider when deciding whether to use garbage collection in your applications.