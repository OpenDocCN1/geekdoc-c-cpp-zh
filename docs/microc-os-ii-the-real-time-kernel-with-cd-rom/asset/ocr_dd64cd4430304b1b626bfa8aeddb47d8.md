# Memory Management

(Chapter 12)

# Function Prototypes

```
OS_MEM *OSMemCreate(void *addr,
    INT32U nblks,
    INT32U blksize,
    INT8U *err);

void *OSMemGet(OS_MEM *pmem, INT8U *err);

INT8U OSMemPut(OS_MEM *pmem, void *pblk);

INT8U OSMemQuery(OS_MEM *pmem, OS_MEM_DATA *pdata);
```

# OSMemQuery() Data Structure

```
typedef struct {
    void *OSAddr; // Ptr to start of memory partition
    void *OSFreeList; // Ptr to start free list of memory blocks
    INT32U OSBlkSize; // Size (in bytes) of each memory block
    INT32U OSNBlks; // # blocks in the Partition
    INT32U OSNFree; // # free blocks
    INT32U OSNUsed; // # blocks used
} OS_MEM_DATA;
```