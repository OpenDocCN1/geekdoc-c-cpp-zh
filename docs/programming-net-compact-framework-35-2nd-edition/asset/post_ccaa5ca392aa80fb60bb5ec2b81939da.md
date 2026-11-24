
In this discussion of garbage collection, we start with a look at managed data: its allocation, management, and reclamation by the execution engine. We then turn our attention to unmanaged data and the native Win32 functions that allocate and free system objects.

### 1.2.5 Automatic Garbage Collection

One of the more convenient features of managed code is automatic garbage collection of managed data. Garbage collection is a relatively time-consuming process that the system postpones as long as possible. Normal allocation, by contrast, is very fast because the allocator does not use any kind of “best-fit” algorithm. Instead, new objects are always allocated next to the previously allocated object. If you have ever visited a large event where parking attendants direct incoming cars to the next free space, you have a good idea of how managed data is allocated. As each object is allocated, an entry is made into an allocated object map. This map plays a role in the first step of object cleanup, the mark and sweep phase.

Garbage collection is triggered when an allocation request causes the amount of allocated memory to exceed a certain threshold. The garbage collector starts by waiting for all managed-code threads to freeze at safe points. Threads running in native code—sometimes called unmanaged threads—are not frozen when the garbage collector is run, although any threads returning to managed code while the garbage collector is running are frozen.

## Garbage Collection in the .NET Framework and the .NET Compact Framework

The garbage collectors in the desktop version of the .NET Framework and in the .NET Compact Framework share a number of features. Most of the behavior described here applies equally to both.

One description is that the desktop garbage collector makes its decisions about how it operates based on how long an object has been alive. Objects are grouped by generations, and the desktop supports three generations. In the .NET Framework, the static MaxGeneration property in the GC class has a value of 2 (which means three generations are supported: 0, 1, and 2). By contrast, the .NET Compact Framework does not use this method of object aging, as indicated by the value 0 for the MaxGeneration property in the GC class.

Memory reclamation is performed in a stepwise fashion, from least to most painful as far as impact on system performance is concerned. When a step causes memory use to drop below the critical threshold, garbage collection ceases. There are three phases of garbage collection.

- 1. Mark and sweep.
- 2. Compact the heap.
- 3. Flush the JITted code pool.

The following subsections briefly discuss each of these phases in turn.

#### 1.2.5.1 Phase 1: Mark and Sweep

During this first phase of garbage collection, the garbage collector searches for objects that are unreachable. The garbage collector knows how to find all memory allocated in managed code by walking the stack of all threads, looking for references to managed objects. Some objects refer to other objects, and this continues until every stack frame for every thread in a process (or, more accurately, within an application domain) has been taken into account. Objects referenced from static variables are reachable, as are objects referenced from local variables. In addition, object references nested in other objects, in arrays, and in collections are considered reachable.

Each object that can be reached, through either a direct or an indirect reference on the stack, is reachable data. Using the set of objects in the allocated object map as a starting point, the garbage collector identifies the reachable objects and removes them from this set. Any leftover objects are unreachable. They represent memory that is occupied but not used; the memory occupied by such objects is reclaimed by the garbage collector. If enough memory is reclaimed from unreachable objects, garbage collection stops. Otherwise, it continues to the next phase.

#### 1.2.5.2 Phase 2: Compact the Heap

The second phase of garbage collection is to compact the heap. In this phase, reachable objects are moved to consolidate the space that is made available by freeing objects. This step is important because the managed-code allocator allocates only from the very end of the heap. By compacting the heap, the garbage collector can reclaim memory from unreachable objects that were not located at the end of the heap.

#### 1.2.5.3 Phase 3: Flush the JITted Code Pool

When all else fails, the final step taken by the garbage collector is to free memory from the JITted code pool. The manner in which memory is chosen depends on the processor because each CPU has its own JIT engine. In the JIT compiler for the StrongARM processor, the CPU for Pocket PCs, a “least recently used” algorithm helps to select which methods to discard.

### 1.2.6 Special Handling of Managed Data

A few special cases deserve discussion. Each causes a change to the garbage collector or to how the garbage collector deals with specific objects.

#### 1.2.6.1 Calling the Garbage Collector

Portions of the garbage collector are exposed through the GC class. By calling the Collect static method, for example, a program can request the garbage collector to run through its first phase of operation to reclaim memory associated with unreachable objects. While it is not a good programming practice for programs to call the garbage collector, such calls can be used for testing and development purposes. For example, by forcing garbage collection, a program could get a truer sense of the memory required when another GC class method, GetTotalMemory, is called.

Calling the garbage collector is considered a poor practice because the garbage collector is part of the runtime’s automatic memory management, and it has been tuned to operate when needed. In general, you want the garbage collector to run as infrequently as possible because all managed-code threads must be frozen prior to running the garbage collector, and this uses up precious CPU cycles (which on a mobile device also drains the battery). Making frequent manual calls to the garbage collector can cause performance problems for programs.

![](img/bf92d391bea708e23aaa0fb3cdafba5b_66_0.png)

In spite of the name, this message has nothing to do with sleep (of either the operating system or applications), nor does it relate to power management. Instead, it has a single meaning: System memory is low. The requested response is to free whatever memory a program can afford to release. If available memory subsequently falls below 160K, the Pocket PC shell starts to send WM_CLOSE messages to top-level windows, asking them to close. To detect this message, a .NET Compact Framework program needs to have a way to listen to the message traffic of a visible, top-level window.

What do you do when you detect this message? To free managed memory, you can call the GC.Collect method. This reasonable choice might ease some of the operating system's memory pressure, but there is no guarantee. Instead, the garbage collector will likely free unused objects—that is, perform garbage collection—but to make more memory available to the system, something else is required. That something else involves shrinking the size of the heap itself.

The best thing a .NET Compact Framework program can do is to free any native data that it has allocated. This has a more direct impact on making more system resources available to Windows CE than calls to the managed runtime's garbage collector.

![](img/bf92d391bea708e23aaa0fb3cdafba5b_67_0.png)

FIGURE 1.1: The GCInfo Sample Calls Methods in the GC Class

Figure 1.1 shows the output from one of this book's sample programs, GCInfo. This program calls various GC class members and also allocates and frees arrays of objects to demonstrate the effect of allocation on the memory used by a program. (This figure shows the maximum generations supported by the garbage collector—the public property MaxGeneration—as zero, meaning that all objects are treated as the same age.)

#### 1.2.6.2 Manual Cleanup Using the Dispose and Finalize Methods

As a general rule, automatic garbage collection works well, and programmers do not need to worry about the timing or manner by which objects are cleaned up. In a few cases, however, objects are wrappers for a resource that requires either immediate cleanup or custom cleanup. This might be a file, opened in exclusive mode, that needs to be closed, or an unmanaged library that needs to free some scarce resource or free some unmanaged memory. The garbage collector is neither timely, for it normally runs only when there is a shortage of managed memory, nor aware of native (a.k.a. “unmanaged”) objects, so it cannot reclaim the memory occupied by native objects.

Two methods are available for implementation by your class to help with the timely disposal of exclusive and unmanaged resources: Dispose and Finalize. The former is intended primarily for disposing the exclusive resources, such as a file that has been opened with a nonsharable setting; while the latter is intended for the disposal of native resources, specifically the freeing of native objects and the memory they hold. The two can even be used together. The Finalize method, if it exists, is always called by the garbage collector before it removes the object from memory; it cannot be called by the application. Dispose, if it exists, can be called from any code within the application that has a reference to the object; it is never called by the garbage collector.

Microsoft's definition of the IDisposable interface, and the subsequent implementation of the Dispose method by the class, enables an object to say “Application, when you are done with me, check to see whether I have implemented the IDisposable interface. If I have, it probably means I hold an unsharable resource that would best be released right now, rather than my continuing to hold it for the unpredictable length of time that will pass before garbage collection occurs. Call my Dispose method and I will release this resource, thus making it available for reuse by this application
