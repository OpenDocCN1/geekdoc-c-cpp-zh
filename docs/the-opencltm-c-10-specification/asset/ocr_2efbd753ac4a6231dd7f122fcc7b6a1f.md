```
```cpp
#include <opencl_work_item>
#include <opencl_work_group>
using namespace cl;

kernel void foo(int *p) {
    //...
    int broadcasted_value =
        work_group_broadcast(p[get_local_id(0)], get_local_id(0));
            //invalid: second argument has different value
            // for different work-items in work-group
}
```
```

# ### 3.15.4. Numeric operations

# #### work_group_reduce

```
```cpp
template <work_group_op op>
gentype work_group_reduce(gentype x);
```
```

Return result of reduction operation specified by `op` for all values of `x` specified by work-items in a work-group.

# #### work_group_scan_exclusive

```
```cpp
template <work_group_op op>
gentype work_group_scan_exclusive(gentype x);
```
```

Do an exclusive scan operation specified by `op` of all values specified by work-items in the work-group. The scan results are returned for each work-item.

The scan order is defined by increasing 1D linear global ID within the work-group.

# #### work_group_scan_inclusive

```
```cpp
template <work_group_op op>
gentype work_group_scan_inclusive(gentype x);
```
```

Do an inclusive scan operation specified by `op` of all values specified by work-items in the work-group. The scan results are returned for each work-item.

The scan order is defined by increasing 1D linear global ID within the work-group.

# #### sub_group_reduce