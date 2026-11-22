```
From: blockMemory.m
```

Memory management in Cocoa traditionally uses reference counting. Blocks work in the same way. There are two functions controlling the reference count of a block. The _Block_copy() function increases its reference count, while the _Block_release() function decreases it.

The first function is not called _Block_retain(), to make explicit that the returned block may not be the block passed as an argument. In some situations, the block might be allocated on the stack, then copied onto the heap when it is copied.

In Objective-C, you can also send blocks messages, just as you can any other object. In fact, you can send blocks any messages that you want, but they only respond to a few. The compiler won't give a warning if you send any messages to blocks, but you will get a run-time exception.

Memory management of variables referenced by blocks can be more difficult to understand. The blockRetain.m example shows two blocks that both refer to objects. The first gets a copy of the object pointer, the second gets a shared reference because of the _Block storage qualifier.

When you retain the block that has a copy of the object pointer, the object is also implicitly retained, automatically. Note that this only happens once. When you retain the block