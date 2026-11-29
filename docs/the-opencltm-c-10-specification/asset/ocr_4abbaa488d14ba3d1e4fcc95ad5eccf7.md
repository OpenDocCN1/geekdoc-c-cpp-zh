```
```cpp
size_t get_enqueued_num_sub_groups()
```
```

Returns the same value as that returned by `get_num_sub_groups()` if the kernel is executed with a uniform work-group size.

If the kernel is executed with a non-uniform work-group size, returns the number of sub groups in each of the work groups that make up the uniform region of the global range.

# ### get_sub_group_id

```
```cpp
size_t get_sub_group_id()
```
```

`get_sub_group_id()` returns the sub-group ID which is a number from 0 ⋯ `get_num_sub_groups()`-1.

For `clEnqueueTask`, this returns 0.

# ### get_sub_group_local_id

```
```cpp
size_t get_sub_group_local_id()
```
```

Returns the unique work-item ID within the current sub-group. The mapping from `get_local_id(dimindx)` to `get_sub_group_local_id()` will be invariant for the lifetime of the work-group.

# ## 3.15. Work-group Functions

The OpenCL C++ library implements the following functions that operate on a work-group level. These built-in functions must be encountered by all work-items in a work-group executing the kernel.

Here gentype matches: `int`, `uint`, `long`, `ulong`, `float`, `half` [4] or `double` [18].

# ### 3.15.1. Header `<opencl_work_group>` Synopsis

```
```cpp
namespace cl
{
enum class work_group_op { add, min, max };

//logical operations
bool work_group_all(bool predicate);
bool work_group_any(bool predicate);
bool sub_group_all(bool predicate);
bool sub_group_any(bool predicate);

//broadcast functions
int work_group_broadcast(int a, size_t local_id);
}
```
```