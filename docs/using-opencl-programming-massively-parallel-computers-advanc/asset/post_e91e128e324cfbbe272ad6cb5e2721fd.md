
## 2.11.7. Counting Parallel Sum

An example that uses different memory pools can be seen in listing 2.67. It presents a program containing one kernel called parallel_sum. This implements an algorithm called prefix sum.

### Algorithm Description

This algorithm allows for summation of the values from an array. The presented version of the algorithm runs in O(log(n)) time for an array of size n and on O(n) processors. This algorithm uses the local memory to speed up computation and to allow cooperation of work-items in work-groups. The visual representation of the prefix sum algorithm is depicted in figure 2.18.

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_109_0.png)

Figure 2.18: Graphical explanation of prefix sum.

The prefix sum is calculated by summing pairs of numbers. This allows for parallelization of this algorithm. For big arrays this algorithm is very efficient. Obviously, there would be no performance gain in cases where data would be copied into OpenCL device, only to calculate the sum. This is because of memory transfers – first the device must be copied into memory located in the device, then it would be calculated; eventually, the data would be copied back into the host. It is very likely that copying data would take more time than the time consumed by the sequential algorithm executed on a CPU. This algorithm is most useful as a part of some larger application.

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_109_1.png)

Figure 2.19: Execution of a prefix sum with four work groups and the (standard_results = 0). Note that the result can be directly processed by another prefix sum.

The presented version of this algorithm can behave in two different ways depending on the constant int standard_results. The first way (standard_results = 0) is to save only the result from each work group into consecutive indexes of a results array. The second (standard_results = 1) copies the whole local memory array into a results array.

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_110_0.png)

Figure 2.20: Execution of a prefix sum with four work groups and the (standard_results = 1). The result is a partial result of the full classical prefix sum.

## 2.11.8. Parallel Sum – Kernel

This version of a prefix sum can utilize the OpenCL execution model, so a kernel can be executed in many work-groups. Obviously, if the execution were performed in only one work-group, the global result would be ready to use just after the kernel exit. A kernel for calculating a prefix sum can be seen in listing 2.67. The kernel execution and determination of which parts of an input array would be processed by which work-group is shown in figures 2.19 and 2.20. This kernel includes simple debugging capabilities using **printf**. This function is available starting with the 1.2 OpenCL API version and is very useful in this example; it also justifies usage of the variable **debug**. If debugging is enabled, information about each kernel instance statistics will be displayed.

```
// (1)
constant int debug = 0;
// (2)
kernel void parallel_sum(global float *array, global float *results,
    local float *local_array,
    constant int *standard_results) {
// (3)
int i;
const size_t global_id = get_global_id(0), local_id = get_local_id(0);
const size_t local_size = get_local_size(0), group_id = get_group_id(0);
// (3b)
// local int additions [1];
additions [0] = 0;
// (4)
local_array [local_id] = array [global_id];
barrier(CLK_LOCAL_MEM_FENCE);
// (5)
for (i = 1; i < local_size; i = i * 2) {
if ((local_id % (i * 2)) == 0) {
local_array [local_id] = local_array [local_id] + local_array [local_id + i];
if (debug == 1) atomic_inc(additions);
}
barrier(CLK_LOCAL_MEM_FENCE);
}
// (6)
if (standard_results [0] == 1)
results [global_id] = local_array [local_id];
else
if (local_id == 0)
results [group_id] = local_array [local_id];
// (7)
if (debug) {
#ifdef print
printf("%d: %f\n", global_id, local_array [local_id]);
if (local_id == 0) printf("group %d performed %d add operations\n", group_id,
additions [0]);
#endif
}
}
```

Listing 2.67: OpenCL program for counting parallel sum – slightly modified prefix sum or scan.

There are four different memory pools that are disjoint with each other: __constant, __global, __local and __private – corresponding to the global, local, constant and private memory regions. Note that these keywords can also be used without leading underscore characters (""). This is shown in the listing in kernel declaration – after the line marked by (2). This example kernel uses all of the available memory regions. Here is a short description of each of them.

### The Constant Memory Pool

The constant qualifier is used in example 2.67 in two places – the parameter in (2) and the constant value marked by (1). These are two ways of using this memory pool. The constant values are intended to be very fast, thanks to the cache mechanism, but this also prevents them from being writable. Note that variables in program scope can be only in the constant memory region. In the example, this construction allows for algorithm parametrization.

### The Global Memory Pool

Global memory is one of the most common ways of passing arguments to a kernel. Consider the code that can be seen in listing 2.67. In the example in (2), there are two arguments using global memory – the array that is the input array for summation, and the results for the result. These are pointers to the global memory region prepared by the host program.

### The Local Memory Pool

This memory pool is the only memory pool that allows for communication between work-items. Remember that local memory is shared only among work-items from the same work-group. There is no means of global synchronization and communication. In the example, this pool is used both – for calculation and for work-items data exchange mechanism. The third argument in a kernel declaration points to the local memory region allocated for a kernel. This construction has another benefit – the algorithm should run more efficiently, because it reads global memory only once (fragment marked by (4)) and then operates on the local memory (fragment (5)) until the result is calculated. Then it writes it to the global memory (in (6)).

Local memory is also used for algorithm statistics. The variable additions is declared inside a kernel. The construction marked by (3b) is another way of allocating the local memory buffer. This variable is then increased by every work-item, using atomic_inc in (5). This is an atomic operation and allows for calculation of the number of addition operations performed by this work-group.

```
int atomic_inc ( volatile __global int *p );
Read the 32-bit value (referred to as old) stored at the location pointed by p. Compute (old + 1) and store result at the location pointed by p. The function returns old.
```

Note that a local memory region passed as a parameter for a kernel allows for dynamic allocation of this memory. Inside the kernel body, the local memory buffer declarations must be static.

### The Private Memory Pool

The variables in the local memory pool are declared inside the kernel function. These are located in fragment (3) of the example that can be seen in listing 2.67. In fact, there is one private variable – i. There are also const values, but they are not in constant memory; these are constants that work exactly like their equivalents in C99. These variables are attached to a work-item, and it cannot be used for data exchange.

## 2.11.9. Parallel Sum – Host Program

An application that uses OpenCL must contain two elements – the OpenCL program and the host program. The host code function that calculates a parallel sum can be seen in listings 2.68 and 2.69 for C and C++, respectively.

Both codes define the memory buffers located in the OpenCL context in (2). This must be done, because it is not possible to pass memory pointers directly into a kernel. Next, the kernel parameters are set in (3). Note that not all parameters are set here. The parameters set in (3) are only the ones that are constant for every kernel invocation. The main loop of the algorithm is in (4). This part sets the remaining parameters according to the current step of calculation. Remember that each parameter must be set before the kernel can execute. The kernel is enqueued to run in an NDRange of size i with work-groups of size wgs. This loop allows for iterated execution of the algorithm described in the beginning of section 2.11.7. In each step, the result array and the input array are switched. The results of one parallel sum kernel execution go to the other kernel execution as input value. This loop finishes when the resultant array is of size 1 and that is the result gathered and returned in (5). Note that the order of steps in both – C and C++ – versions is the same; only the code conventions differ. This is because it executes the same algorithm.
