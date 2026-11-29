```
```cpp
template <work_group_op op>
gentype sub_group_reduce(gentype x);
```
```

Return result of reduction operation specified by `op` for all values of `x` specified by work-items in a sub-group.

# ### sub_group_scan_exclusive

```
```cpp
template <work_group_op op>
gentype sub_group_scan_exclusive(gentype x);
```
```

Do an exclusive scan operation specified by `op` of all values specified by work-items in a sub-group. The scan results are returned for each work-item.

The scan order is defined by increasing 1D linear global ID within the sub-group.

# ### sub_group_scan_inclusive

```
```cpp
template <work_group_op op>
gentype sub_group_scan_inclusive(gentype x);
```
```

Do an inclusive scan operation specified by `op` of all values specified by work-items in a sub-group. The scan results are returned for each work-item.

The scan order is defined by increasing 1D linear global ID within the sub-group.

The inclusive scan operation takes a binary operator `op` with an identity `I` and `n` (where `n` is the size of the work-group) elements [a₀, a₁, ... aₙ₋₁] and returns [a₀, (a₀ `op` a₁), ... (a₀ `op` a₁ `op` ... `op` aₙ₋₁)]. If `op` is `work_group_op::add`, the identity `I` is 0. If `op` is `work_group_op::min`, the identity `I` is `INT_MAX`, `UINT_MAX`, `LONG_MAX`, `ULONG_MAX`, for `int`, `uint`, `long`, `ulong` types and is `+INF` for floating-point types. Similarly if `op` is `work_group_op::max`, the identity `I` is `INT_MIN`, 0, `LONG_MIN`, 0 and `-INF`.

Consider the following example:

```
```cpp
#include <opencl_work_item>
#include <opencl_work_group>
using namespace cl;

void foo(int *p)
{
    ...
    int prefix_sum_val =
        work_group_scan_inclusive<work_group_op::add>(
            p[get_local_id(0)]);
}
```
```