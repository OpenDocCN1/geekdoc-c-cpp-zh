# Listing 12.9 Waiting for memory blocks from a partition. (Continued)

```
INT8U *pblock;

for (;;) {
    OSSemPend(SemaphorePtr, 0, &err);                 (7)
    pblock = OSMemGet(PartitionPtr, &err);            (8)
    .
    .   /* Use the memory block */
    .
    OSMemPut(PartitionPtr, pblock);                   (9)
    OSSemPost(SemaphorePtr);                          (10)
}
}
```

L12.9(1) First, declare your system objects. Note that I used hard-coded constants for clarity. You would certainly create #define constants in a real application.

L12.9(2)

L12.9(3) Initialize μC/OS-II by calling OSInit() and then create a semaphore with an initial count corresponding to the number of blocks in the partition.

L12.9(4) Next, create the partition and one of the tasks that will be accessing the partition.

L12.9(5) By now, you should be able to figure out what you need to do to add the other tasks. It obviously does not make much sense to use a semaphore if only one task is using memory blocks — there is no need to ensure mutual exclusion! In fact, it doesn't even make sense to use partitions unless you intend to share memory blocks with other tasks.

L12.9(6) Multitasking is then started by calling OSSStart().

L12.9(7)

L12.9(8) When the task executes, it obtains a memory block only if a semaphore is available. After the semaphore is available, the memory block is obtained. There is no need to check for an error code from OSSemPend() because the only way μC/OS-II can return to this task is if a memory block is released because a timeout of 0 is specified. Also, you don't need the error code from OSMemGet() for the same reason — you must have at least one block in the partition in order for the task to resume.

L12.9(9)

L12.9(10) When the task is finished with a memory block, the task simply returns the memory block to the partition and signals the semaphore.