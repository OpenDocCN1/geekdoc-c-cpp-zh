# .Flags

This variable contains the current value of the event flags in an event flag group.

# .TS

This variable contains the timestamp of when the event flag group was last posted.

# MEMORY PARTITIONS

# .NamePtr

This is a pointer to an ASCII string that is used to provide a name to the memory partition. The ASCII string can have any length as long as it is NUL terminated.

# .BlkSize

This variable contains the block size (in bytes) for the memory partition.

# .NbrMax

This variable contains the maximum number of memory blocks belonging to the memory partition.

# .NbrFree

This variable contains the number of memory blocks that are available from memory partition. The number of memory blocks in use is given by:

```
.NbrMax - .NbrFree
```