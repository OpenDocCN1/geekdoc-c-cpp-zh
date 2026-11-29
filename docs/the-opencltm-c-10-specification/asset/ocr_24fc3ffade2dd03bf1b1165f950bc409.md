`mem_fence::local` - The `sub_group_barrier` function will ensure that all local memory accesses become visible to all work-items in the sub-group. Note that the value of `scope` is ignored as the memory scope is always `memory_scope_work_group`.

`mem_fence::global` - The `sub_group_barrier` function ensure that all global memory accesses become visible to the appropriate scope as given by `scope`.

`mem_fence::image` - The `sub_group_barrier` function will ensure that all image memory accesses become visible to the appropriate scope as given by `scope`. The value of `scope` must be `memory_scope_work_group` or `memory_scope_device`.

`mem_fence::image` cannot be used together with `mem_fence::local` or `mem_fence::global`.

The values of `flags` and `scope` must be the same for all work-items in the sub-group.

# ### 3.16.3. Named barriers

This section describes the optional `cl_khr_sub_group_named_barrier` extension which exposes the ability to perform barrier synchronization on flexible portions of an execution domain.

If the `cl_khr_sub_group_named_barrier` extension is supported by a device, an application that wants to use it will need to define the `cl_khr_sub_group_named_barrier` macro before including the OpenCL C++ standard library headers or using the `-D` compiler option (*Preprocessor options* section).

An implementation shall support at least 8 named barriers per work-group. The exact maximum number can be queried using `clGetDeviceInfo` with `CL_DEVICE_MAX_NAMED_BARRIER_COUNT_KHR` from the OpenCL 2.2 Extension Specification.

Restrictions:

+   - The `work_group_named_barrier` type cannot be used with variables declared inside a class or union field, a pointer type, an array, global variables declared at program scope or the return type of a function.
+   - The `work_group_named_barrier` type cannot be used with the `global`, `priv` and `constant` address space storage classes (see the *Explicit address space storage classes* section).
+   - The value returned by applying the `sizeof` operator to the `work_group_named_barrier` type is implementation-defined.

**`work_group_named_barrier`**

```
```c
work_group_named_barrier(uint sub_group_count);
```
```

Initialize a new named barrier object to synchronize `sub_group_count` sub-groups in the current work-group. Construction of a named-barrier object is a work-group operation and hence must be called uniformly across the work-group. `sub_group_count` must be uniform across the work-group.

Named barrier objects can be reconstructed and assigned to underlying entities by the compiler, or