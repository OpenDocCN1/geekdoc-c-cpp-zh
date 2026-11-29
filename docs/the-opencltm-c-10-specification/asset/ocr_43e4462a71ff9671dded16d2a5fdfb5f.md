the device or all SVM devices.

The `work_group_barrier` function can also be used to specify which memory operations i.e. to global memory, local memory or images become visible to the appropriate memory scope identified by `scope`. The `flags` argument specifies the memory address spaces. This is a bitfield and can be set to 0 or a combination of the following values ORed together. When these flags are ORed together the `work_group_barrier` acts as a combined barrier for all address spaces specified by the flags ordering memory accesses both within and across the specified address spaces.

+   * `mem_fence::local` - The `work_group_barrier` function will ensure that all local memory accesses become visible to all work-items in the work-group. Note that the value of `scope` is ignored as the memory scope is always `memory_scope_work_group`.
+   * `mem_fence::global` - The `work_group_barrier` function ensure that all global memory accesses become visible to the appropriate scope as given by `scope`.
+   * `mem_fence::image` - The `work_group_barrier` function will ensure that all image memory accesses become visible to the appropriate scope as given by `scope`. The value of `scope` must be `memory_scope_work_group` or `memory_scope_device`.

`mem_fence::image` cannot be used together with `mem_fence::local` or `mem_fence::global`.

The values of `flags` and `scope` must be the same for all work-items in the work-group.

# sub_group_barrier

```
void sub_group_barrier(mem_fence flags,
memory_scope scope = memory_scope_work_group);
```

All work-items in a sub-group executing the kernel on a processor must execute this function before any are allowed to continue execution beyond the sub-group barrier. This function must be encountered by all work-items in a sub-group executing the kernel. These rules apply to ND-ranges implemented with uniform and non-uniform work-groups.

If `sub_group_barrier` is inside a conditional statement, then all work-items within the sub-group must enter the conditional if any work-item in the sub-group enters the conditional statement and executes the `sub_group_barrier`.

If `sub_group_barrier` is inside a loop, all work-items within the sub-group must execute the `sub_group_barrier` for each iteration of the loop before any are allowed to continue execution beyond the `sub_group_barrier`.

The `sub_group_barrier` function also queues a memory fence (reads and writes) to ensure correct ordering of memory operations to local or global memory.

The `flags` argument specifies the memory address spaces. This is a bitfield and can be set to 0 or a combination of the following values ORed together. When these flags are ORed together the `sub_group_barrier` acts as a combined barrier for all address spaces specified by the flags ordering memory accesses both within and across the specified address spaces.