

| OpenCL C | API type |
| --- | --- |
| charn | cl_charn |
| ucharn | cl_ucharn |
| shortn | cl_shortn |
| ushortn | cl_ushortn |
| intn | cl_intn |
| uintn | cl_uintn |
| longn | cl_longn |
| ulongn | cl_ulongn |
| floatn | cl_floatn |

Table 2.2: The list of vector data types available in OpenCL C and its counterparts in C/C++ API

partially in section 3.1.

## 2.11.5. Vector Data Types and Common Functions

OpenCL defines multiple vector data types. Vector data type allows for natural representation of data used in various computational problems. The presence of these types also allows hardware vendors to create devices that accelerate operations on vectors. Every basic data type that has a counterpart in API has its accompanying vector type.

Vector data types are listed in table 2.2. The $n$ can be 2, 3, 4, 8, 16 and means the size of the vector. Note that vectors are aligned to the power of two bytes, so the three-dimensional vectors are in fact four-dimensional vectors, and names like `cl_int3` actually refer to `cl_int4`. In order to properly access packed vectors from a kernel, one can use the functions `vloadn` and `vstore3`.

The example usage of `vloadn` and `vstore3` is in the sample kernel function `normalization` that can be seen in listing 2.62. This kernel performs normalization of every vector in a given array. The input and output array of vectors is in a packed format, so the data is not aligned. It is just stored in memory as $v_1.x, v_1.y, v_1.z, v_2.x, v_2.y, \dots, v_n.x, v_n.y, v_n.z$. The function `vload3` converts an unaligned vector into an aligned one, so it can be copied into `float3`. The next step uses the built-in function `normalize`, which normalizes the given vector. The last operation stores the result back into the packed vector array using `vstore3`.

```
gentypen vloadn(size_t offset, const mempool gentype *p);
Read vectors from a pointer to memory. The mempool can be `constant`, `local`, `global` or `private`.
```

Vector data types allow for very convenient vector manipulations inside an OpenCL program. All of the basic vector operations are implemented. The example kernel using vector data type can be seen in listing 2.63. Note that this kernel implements a fragment of many simulation programs – adding velocity multiplied by some time difference to the position.

```
vstoren
void vstoren(gentypen data, size_t offset, mempool gentype *p);
Write sizeof(gentypen) bytes to memory. The mempool can be constant,
local, global or private.
```

```
kernel void normalization(global float2 *v) {
    const size_t i = get_global_id(0);
    float3 vp = vload3(i, v);
    vp = normalize(vp);
    vstore3(vp, i, v);
}
```

Listing 2.62: The example kernel with usage of built in vector function with vload and vstore

```
normalize
floatn normalize(floatn p);
Normal vector length 1.
```

```
kernel void simulation(global float2 *positions, global float2 *velocities,
                       float dt) {
    const size_t i = get_global_id(0);
    positions[i] = positions[i] + velocities[i] * dt;
}
```

Listing 2.63: Kernel using float2

```
cl_float2 positions[4];
cl_float2 velocities[4];
size_t array_size = sizeof(cl_float2) * 4;
cl_float dt = 0.1;
```

Listing 2.64: Definition of array of vectors

The host can declare arrays of vectors in the way shown in listing 2.64. This is both for C and C++. The vector elements can be accessed using the name of the coordinate, like in listing 2.65, or by using the index of the coordinate, like in listing 2.66.

The OpenCL standard defines a set of built-in functions. Most of these functions are the same as in a standard math library, so there is no need for describing them here. The functions that expose information about the NDRange for the kernel has already been introduced in section 2.9.1. One big difference with C is that OpenCL extends standard C API for vector functions. The big difference on vectors are listed and shortly described in table 2.3.

Each of these functions has its _f3_ prefixed version. The fast functions can be faster than the standard ones, but they do not guarantee the same level of precision.

```
for (i = 0; i < 4; i++) {
    positions[i].x = 0.5 * i;
    positions[i].y = 0.5 * i;
    velocities[i].x = 0.5 * std::sin(i);
    velocities[i].y = 0.5 * std::cos(i);
}
```

Listing 2.65: Usage of vector types by coordinate name – the host code

```
for (i = 0; i < 4; i++) {
    positions[i].s[0] = 0.5 * i;
    positions[i].s[1] = 0.5 * i;
    velocities[i].s[0] = 0.5 * sin(i);
    velocities[i].s[1] = 0.5 * cos(i);
}
```

Listing 2.66: Usage of vector types by element index – the host code

| OpenCL C function | Short description |
| --- | --- |
| cross | calculates cross product of two 3 or 4 dimensional vectors. |
| dot | calculates dot product of factors |
| distance | returns the euclidean distance between two points in n-dimensional space |
| length | returns the length of a vector |
| normalize | Returns the normalized vector, that is the vector of the same direction as the original but with the length of 1. |

Table 2.3: List of some OpenCL C functions for vectors.

| OpenCL C function | Short description |
| --- | --- |
| isnan | checks if parameter is NaN |
| isinf | checks if parameter is infinity – positive or negative |
| isfinite | checks if parameter is finite value |
| vloadn | loads aligned n component vector value from packed buffer |
| vstore | stores aligned n component vector into packed buffer |
| degrees | converts radians to degrees |
| radians | converts degrees to radians |

Table 2.4: List of other OpenCL C functions operating on float

Other useful functions are listed in table 2.4.

## 2.11.6. Synchronization Functions

OpenCL allows kernel instances (work-items) to synchronize within a work group. There is only one synchronization function: barrier. This function must be executed on all work-items within a group. It blocks operation until every work-item reaches it. It also ensures memory consistency on the global or local memory. This function takes flags as a parameter for selecting what memory must be flushed. This parameter can be one or many of the values: CLK_LOCAL_MEM_FENCE, CLK_GLOBAL_MEM_FENCE.

```
barrier

void barrier(cl_mem_fence_flags flags);

All work-items in a work-group executing the kernel on a processor must execute this function before any are allowed to continue execution beyond the barrier.
```

```
mem_fence

void mem_fence(cl_mem_fence_flags flags);

Orders loads and stores of a work-item executing a kernel.
```

```
read_mem_fence

void read_mem_fence(cl_mem_fence_flags flags);

Read memory barrier that orders only loads.
```

```
write_mem_fence

void write_mem_fence(cl_mem_fence_flags flags);

Write memory barrier that orders only stores.
```

The "barrier" function is commonly present in other parallel standards, so its usage is intuitive for experienced programmers. The example usage of this function is shown in section 2.11.7, so no further examples will be shown here.

OpenCL also allows to explicit memory fence functions in programs. These functions allow for ordering of memory operations at run time. The difference between the barrier and the fence is that the barrier synchronizes every work-item in a work-group and the memory fence synchronizes only on a specified memory operation. There are three memory fence operations that synchronize on local (CLK_LOCAL_MEM_FENCE) or global (CLK_GLOBAL_MEM_FENCE) memory – mem_fence, read_mem_fence and write_mem_fence.

The function mem_fence waits for all memory operations to finish – that is, read and write operations into a specified memory pool. The other two just wait for the write or read operations to finish.

The presence of barrier and fence functions allows for efficient work-item synchronization. The barrier works in every situation, but in many cases the fence functions can provide better efficiency.

