Memory reclamation is performed in a stepwise fashion, from least to most painful as far as impact on system performance is concerned. When a step causes memory use to drop below the critical threshold, garbage collection ceases. There are three phases of garbage collection.

+   1. Mark and sweep.
+   2. Compact the heap.
+   3. Flush the JITted code pool.

The following subsections briefly discuss each of these phases in turn.

# 1.2.5.1 Phase 1: Mark and Sweep

During this first phase of garbage collection, the garbage collector searches for objects that are unreachable. The garbage collector knows how to find all memory allocated in managed code by walking the stack of all threads, looking for references to managed objects. Some objects refer to other objects, and this continues until every stack frame for every thread in a process (or, more accurately, within an application domain) has been taken into account. Objects referenced from static variables are reachable, as are objects referenced from local variables. In addition, object references nested in other objects, in arrays, and in collections are considered reachable.

Each object that can be reached, through either a direct or an indirect reference on the stack, is reachable data. Using the set of objects in the allocated object map as a starting point, the garbage collector identifies the reachable objects and removes them from this set. Any leftover objects are unreachable. They represent memory that is occupied but not used; the memory occupied by such objects is reclaimed by the garbage collector. If enough memory is reclaimed from unreachable objects, garbage collection stops. Otherwise, it continues to the next phase.

# 1.2.5.2 Phase 2: Compact the Heap

The second phase of garbage collection is to compact the heap. In this phase, reachable objects are moved to consolidate the space that is made available by freeing objects. This step is important because the managed-code allocator allocates only from the very end of the heap. By compacting the heap, the garbage collector can reclaim memory from unreachable objects that were not located at the end of the heap.