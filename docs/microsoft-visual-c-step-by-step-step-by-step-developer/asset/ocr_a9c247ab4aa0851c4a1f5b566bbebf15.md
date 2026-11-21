These guarantees are tremendously useful, and they free you, the programmer, from tedious housekeeping chores that are easy to get wrong. They afford you the luxury to concentrate on the logic of the program itself and be more productive.

When does garbage collection occur? This might seem like a strange question. After all, surely garbage collection occurs when an object is no longer needed. Well, it does—but not necessarily immediately. Garbage collection can be an expensive process, so the .NET runtime collects garbage only when it needs to—for example, when available memory is running low or the size of the heap has exceeded the system-defined threshold—and then it collects as much as it can. Performing a few large sweeps of memory is more efficient than performing lots of little dustings.

> Note You can invoke the garbage collector in a program by using the GC static class in the System namespace. This class implements several static methods with which you can control some of the actions the garbage collector performs.
> 
> You can trigger garbage collection by calling the static method Collect of the GC class. However, except in a few cases, this is not recommended. The GC.Collect method starts the garbage collector, but the process runs asynchronously—that is, the GC.Collect method does not wait for garbage collection to be complete before it returns, so you still don’t know whether your objects have been destroyed.
> 
> You can also force an app to wait for all objects’ finalizers to be run using the GC.WaitForPendingFinalizers method. Again, this is not recommended as it encourages developers to introduce dependencies in the finalization process. In general, let the .NET runtime decide when it’s best to collect garbage.

One feature of the garbage collector is that you don’t know—and should not rely on—the order in which objects will be destroyed. The final point to understand is arguably the most important: finalizers do not run until objects are garbage-collected and, as stated, might not run at all. Consequently, you should never write code that depends on finalizers running in a particular sequence or at a specific point in your application.

# How does the garbage collector work?

The garbage collector runs in its own thread and can execute only at certain times—typically when your application reaches the end of a method. While it runs, other threads running in your application will temporarily halt because the garbage collector might need to move objects around and update object references, and it cannot do this while objects are in use.

> Note A thread is a separate path of execution in an application. Windows uses threads to enable an application to perform multiple operations concurrently.