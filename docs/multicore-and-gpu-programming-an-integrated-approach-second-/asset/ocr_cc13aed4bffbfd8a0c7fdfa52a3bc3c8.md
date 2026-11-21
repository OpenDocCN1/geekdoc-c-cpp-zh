Compared with the corresponding C++11 list, the above list is missing the memory_order_consume option, which is not supported.

Although it is not mandatory or necessary, memory_order_release and memory_order_acquire are typically used in pairs. Once a work item executes a memory_order_release on an atomic variable X, all changes become visible to any work item that subsequently executes an operation with a memory_order_acquire on X.

The default memory_order_seq_cst ordering is the safest to use for development. The other options can be tested for maximizing performance, once program correctness has been established.

Synchronization can be also focused on a work item basis, instead of a work group basis. OpenCL provides the following fence operation:

```
```
// Imposes a consistent view of memory for a work item, as specified
// by the parameters
void atomic_work_item_fence(
    cl_mem_fence_flags flags, // Bitfield or ORed specifiers , such as
    // CLK_GLOBAL_MEM_FENCE (IN
    memory_order order, // Memory order , e.g.,
    memory_scope scope); // Memory scope , e.g.
    memory_scope_device (IN)
```
```

A typical use of the atomic_work_item_fence function is for synchronizing image writes with reads (suitable only for image objects declared as read_write). The OpenCL standard specifies that the results of a write to an image object without a sampler are not guaranteed to be viewed even by the work item that initiated it. In that case, the following statement is required prior to any read operations:

```
```
atomic_work_item_fence(CLK_IMAGE_MEM_FENCE, memory_order_acquire, memory_scope_device );
```
```

# # 7.8 Work group functions

Work group functions are collective functions that allow the easy and efficient implementation by a work group of a number of essential primitives, such as voting, broadcasting, reduction, and scanning.

Work group functions in OpenCL are similar to the cooperative groups functions in CUDA. The difference is that while CUDA cooperative groups can operate on a subset of a block of threads, work group functions are collective operations that must involve all the work items in a group. OpenCL 2.0 also defines a set of optional subgroup functions, such as sub_group_all(). However, the creation of the subgroups themselves is not part of the standard, and it is left up to the individual vendors for implementation.

The functions provided by OpenCL are shown below, where T represents one of the types: half, int, uint, long, ulong, float or double, and OP can be one of add, min, or max: