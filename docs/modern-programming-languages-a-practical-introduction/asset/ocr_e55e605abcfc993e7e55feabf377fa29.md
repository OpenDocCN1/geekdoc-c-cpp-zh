alescing of quick-list blocks. If it cannot find a sufficiently large free block, it should remove everything from the quick lists, freeing to the general free list and coalescing as usual, and should then attempt the allocation again. The allocation should fail only if this second attempt fails. Your class should work on this test sequence:

```
QuickHeapManager m = new QuickHeapManager(new int[20]);
int p1 = m.allocate(4);
int p2 = m.allocate(4);
int p3 = m.allocate(4);
int p4 = m.allocate(4);
m.deallocate(p1);
m.deallocate(p2);
m.deallocate(p3);
m.deallocate(p4);
int p5 = m.allocate(5);
```

This test allocates and then frees all memory to the quick lists. When the final allocation is made, all the memory is on the quick lists (of the wrong size), but it should succeed anyway because of the (delayed) coalescing.

# Exercise 3

Older language systems often managed one heap and one stack together in the same big block of memory. Embedded systems are sometimes still implemented this way. The heap lives at the low end of the block and the stack at the high end. The memory manager prevents them from running into each other, but does not use a fixed partition. A program can use a lot of stack space and a little heap, or a lot of heap space and a little stack, as it chooses.

Implement a MemoryManager class that combines the features of the StackManager and the HeapManager classes from this chapter. (The code for StackManager and HeapManager is available on this book’s Web site.) Like them, it should have a constructor that takes as a parameter the memory array to be managed:

```
public MemoryManager(int[] initialMemory) ...
```

Like StackManager it should have methods to push and pop stack blocks:

```
public int push(int requestSize) ...
public void pop() ...
```

Like HeapManager it should have methods to allocate and deallocate heap blocks:

```
public int allocate(int requestSize) ...
public void deallocate(int address) ...
```