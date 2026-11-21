# OSMemGet()

```
void *OSMemGet(OS_MEM *pmem, INT8U *err);
```

| Chapter | File | Called from | Code enabled by |
|---|---|---|---|
| 12 | OS_MEM.C | Task or ISR | OS_MEM_EN |

OSMemGet obtains a memory block from a memory partition. It is assumed that your application knows the size of each memory block obtained. Also, your application must return the memory block [using OSMemPut()] when it no longer needs it. You can call OSMemGet() more than once until all memory blocks are allocated.

# Arguments

pmem is a pointer to the memory-partition control block that is returned to your application from the OSMemCreate() call.

err is a pointer to a variable that holds an error code. OSMemGet() sets *err to one of the following:

+   - OS_NO_ERR
+     if a memory block is available and returned to your application.
+   - OS_MEM_NO_FREE_BLKS
+     if the memory partition doesn't contain any more memory blocks to allocate.
+   - OS_MEM_INVALID_PMEM
+     if pmem is a NULL pointer.

# Returned Value

OSMemGet() returns a pointer to the allocated memory block if one is available. If no memory block is available from the memory partition, OSMemGet() returns a NULL pointer.

# Notes/Warnings

+   1. Memory partitions must be created before they are used.