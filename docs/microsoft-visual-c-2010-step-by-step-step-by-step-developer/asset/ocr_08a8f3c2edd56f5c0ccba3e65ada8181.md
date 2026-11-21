+   - Every object will be destroyed exactly once.
+   - Every object will be destroyed only when it becomes unreachable—that is, when there are no references to the object in the process running your application.

These guarantees are tremendously useful and free you, the programmer, from tedious housekeeping chores that are easy to get wrong. They allow you to concentrate on the logic of the program itself and be more productive.

When does garbage collection occur? This might seem like a strange question. After all, surely garbage collection occurs when an object is no longer needed. Well, it does, but not necessarily immediately. Garbage collection can be an expensive process, so the runtime collects garbage only when it needs to (when it thinks available memory is starting to run low), and then it collects as much as it can. Performing a few large sweeps of memory is more efficient than performing lots of little dustings!

**Note** You can invoke the garbage collector in a program by calling the static method `Collect` of the GC class located in the `System` namespace However, except in a few cases, this is not recommended. The `System.GC.Collect` method starts the garbage collector, but the process runs asynchronously; the `System.GC.Collect` method does not wait for garbage collection to complete before it returns, so you still don’t know whether your objects have been destroyed. Let the runtime decide when it is best to collect garbage!

One feature of the garbage collector is that you don’t know, and should not rely upon, the order in which objects will be destroyed. The final point to understand is arguably the most important: destructors do not run until objects are garbage collected. If you write a destructor, you know it will be executed, but you just don’t know when. Consequently, you should never write code that depends on destructors running in a particular sequence or at a specific point in your application.

# How Does the Garbage Collector Work?

The garbage collector runs in its own thread and can execute only at certain times—typically, when your application reaches the end of a method. While it runs, other threads running in your application will temporarily halt. This is because the garbage collector might need to move objects around and update object references; it cannot do this while objects are in use.

**Note** A thread is a separate path of execution in an application. Windows uses threads to enable an application to perform multiple operations concurrently.