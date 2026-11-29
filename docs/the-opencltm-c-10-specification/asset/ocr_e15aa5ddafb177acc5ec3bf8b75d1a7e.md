```
```cpp
#include <opencl_memory>
#include <opencl_array>
#include <opencl_work_item>
using namespace cl;

kernel void foo() {
    local<array<int, 2>> localArray;
    if(get_local_id(0) == 0) {
        for(auto it = localArray.begin(); it != localArray.end(); ++it)
            *it = 0;
    }
    work_group_barrier(mem_fence::local);
    localArray[0] += 1;
}
```
```

# **Example 5**

Example of using a fundamental type with an explicit address space storage class.

```
```cpp
#include <opencl_memory>
#include <opencl_work_item>
using namespace cl;

kernel void foo() {
    local<int> a;
    if(get_local_id(0) == 0)
        a = 1;

    work_group_barrier(mem_fence::local);
    if(get_local_id(0) == 1)
        a += 1;
}
```
```

# ## 3.5. Specialization Constants Library

The specialization constants are objects that will not have known constant values until after initial generation of a module in an intermediate representation format (e.g. SPIR-V). Such objects are called specialization constants. Application might provide values for the specialization constants that will be used when program is built from an intermediate format.

# ### 3.5.1. Header <opencl_spec_constant> Synopsis