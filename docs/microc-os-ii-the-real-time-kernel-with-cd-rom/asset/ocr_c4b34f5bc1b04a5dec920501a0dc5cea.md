# # OSMemQuery()

INT8U OSMemQuery(OS_MEM *pmem, OS_MEM_DATA *pdata);

| Chapter | File | Called from | Code enabled by |
| :--- | :--- | :--- | :--- |
| 12 | OS_MEM.C | Task or ISR | OS_MEM_EN && OS_MEM_QUERY_EN |

OSMemQuery() obtains information about a memory partition. Basically, this function returns the same information found in the OS_MEM data structure but in a new data structure called OS_MEM_DATA. OS_MEM_DATA also contains an additional field that indicates the number of memory blocks in use.

# ## Arguments

pmem is a pointer to the memory-partition control block that is returned to your application from the OSMemCreate() call.

pdata is a pointer to a data structure of type OS_MEM_DATA, which contains the following fields

```
void *OSAddr; /* Points to beginning address of the memory partition */
void *OSFreeList; /* Points to beginning of the free list of memory blocks */
INT32U OSBlkSize; /* Size (in bytes) of each memory block */
INT32U OSNBlks; /* Total number of blocks in the partition */
INT32U OSNFree; /* Number of memory blocks free */
INT32U OSNUsed; /* Number of memory blocks used */
```

# ## Returned Value

OSMemQuery() returns one of the following error codes:

+   - OS_NO_ERR: if a memory block is available and returned to your application.
+   - OS_MEM_INVALID_PMEM: if pmem is a NULL pointer.
+   - OS_MEM_INVALID_PDATA: if pdata is a NULL pointer.

# ## Notes/Warnings

+   1. Memory partitions must be created before they are used.