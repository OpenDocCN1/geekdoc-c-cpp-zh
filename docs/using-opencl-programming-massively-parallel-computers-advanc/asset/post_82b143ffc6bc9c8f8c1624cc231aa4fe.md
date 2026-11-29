
```
queue.enqueueNDRangeKernel(kernel, cl::NullRange, cl::NDRange(4), cl::NullRange);
```

### Listing 2.34: Enqueue of a kernel in the NDRange of size 4. The work group size is selected automatically. C++ programming language

```
kernel void sampleKernel() {
  size_t gid[] = { get_global_id(0), get_global_id(1) };
  size_t lid[] = { get_local_id(0), get_local_id(1) };

  // ... some computation goes here ...
}
```

### Listing 2.35: Example kernel.

2 or 3 parameters depending on the number of dimensions. There is also a predefined constant cl::NullRange, which is used to mark unspecified values.

Assuming that the system selects 2 as the size of a work-group, the work-items in the NDRange would have the IDs and sizes as shown in figure 2.10. There will be two work-groups with two elements each. All of these values are available from running a kernel. Each kernel instance will execute in one work-item and will have access to information about its coordinates.

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_81_0.png)

### Figure 2.10: One-dimensional NDRange of size 4 with work-group of size 2.

Consider the example kernel code in listing 2.35. This code part demonstrates how to get local and global coordinates. The function get_global_id returns the global ID on the given dimension. The get_local_id returns the local ID on the given dimension. The dimensions checked here are 0 and 1, but when executed by the code that can be seen in 2.33 or 2.34, only the axis of index 0 will contain coordinates different than 0. This is because for dimensions higher than the declared dimensions, these values are always 0.

```
size_t global_work_offset[] = { 0, 0 };
size_t global_work_size[] = { 4, 4 };
size_t local_work_size[] = { 2, 2 };
clEnqueueNDRangeKernel(queue, kernel, 2, global_work_offset, global_work_size,
local_work_size, 0, NULL,
NULL);
```

### Listing 2.36: Enqueue of kernel in the NDRange of size 4 x 4 with work-groups of size 2 x 2, so there are 4 work groups – C programming language

```
queue.enqueueNDRangeKernel(kernel, cl::NullRange,
cl::NDRange(4, 4), cl::NDRange(2, 2));
```

### Listing 2.37: Enqueue of kernel in the NDRange of size 4 x 4 with work-groups of size 2 x 2, so there are 4 work groups – C++ programming language

## Running kernel in 2D index space

Kernel execution in two-dimensional NDRange for C and C++ can be seen in listings 2.36 and 2.37, respectively. Also defined is _local_work_size_, which means that the kernel must be executed using work-groups of size 2 x 2. The graphical explanation of an NDRange created in this way is depicted in figure 2.11.

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_82_0.png)

### Figure 2.11: Example of two dimensional index space.

This execution model is very convenient for working with linear algebra algorithms and simulations, because coordinates in an NDRange can map to coordinates in resulting matrices or simulation cells.

```
clEnqueueTask(queue, kernel, 0, NULL, NULL);
```

### Listing 2.38: Task-parallel kernel execution example – C programming language

```
queue.enqueueTask(kernel, 0);
```

### Listing 2.39: Task-parallel kernel execution example – C++ programming language

## 2.9.3. Task Execution

OpenCL is very flexible in terms of task and data parallelism. This standard also allows for kernel execution as a single task. In such cases, the index space is limited to 1 and the calls to `get_global_id` and `get_local_id` will always return 0. This method allows for a traditional task-parallel approach, where each thread (work-item) performs different algorithm. OpenCL defines task-parallel programming model in the following way:

> **Task Parallel Programming Model**
> A programming model in which computations are expressed in terms of multiple concurrent tasks, where a task is a kernel executing in a single work-group of size one. The concurrent tasks can be running different kernels.

An example of task execution can be seen in listings 2.38 and 2.39. C implementation uses the function `clEnqueueTask`. In the example, this function enqueues a kernel object into a command queue. For C++, the command queue object provides the method `cl::Queue::enqueueTask` that takes a kernel object as a parameter.

## 2.9.4. Using Work Offset

Sometimes the computation is necessary only for some part of the data. The most common case is when there are not enough resources to fit the whole computation at once. Some OpenCL platform implementations allow kernels to execute in a limited time frame, so the long-running kernels are terminated by the execution environment.

Another example is the case when the application should provide the user with progress information. Most consumer applications are not supposed to freeze for more than one second. In this case, it is good to monitor the computation process by dividing the problem into smaller parts, updating the UI after each step.

The offset value is added to the index of the work-item. In this case, the function `get_global_id` returns the value shifted by the offset value.
An example kernel enqueue using this feature is in listings 2.40 and 2.41 for C and C++, respectively. The resulting NDRange is depicted in figure 2.12.

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_84_0.png)

### Figure 2.12: Example of NDRange for kernel execution with offset.

```
1 size_t global_work_offset[] = { 7 };
2 size_t global_work_size[] = { 4 };
3 size_t local_work_size[] = { 2 };
4 clEnqueueNDRangeKernel(queue, kernel, 1, global_work_offset, global_work_size,
5                     local_work_size, 0, NULL,
6                     NULL);
```

### Listing 2.40: Enqueue kernel in an NDRange with offset – the C code.

```
1 queue.enqueueNDRangeKernel(kernel, cl::NDRange(7), cl::NDRange(4), cl::NDRange(2));
```

### Listing 2.41: Enqueue kernel in an NDRange with offset – the C++ code.

## 2.10. OpenCL Memory

OpenCL provides APIs that are very close to hardware. One of the skills that the programmer has to learn is memory organization viewed from the kernel perspective and from the host program. These are slightly different.

The host recognizes only the memory located in the host, defined and used by the host program and the memory buffers or textures located in contexts. It allocates and frees memory in both regions. Note that memory in context can also be located in the same physical memory as the host or in memory located on the device. The host program can also order memory transfers between buffers located in the context or in the host memory. It can also order OpenCL to allocate local memory accessible by the OpenCL program, but the host program cannot access it.

On the other hand, the OpenCL program sees four different memory pools – constant, global, local and private. Each of them has different properties and performance. Data can be explicitly copied between these memory regions.

## 2.10.1. Different Memory Regions – the Kernel Perspective

In OpenCL, memory is not uniform. It is divided into different regions (pools). This is because it is better related to the hardware. The memory pools are defined in the following way:

| Memory Region (or Pool) | A distinct address space in OpenCL. Memory regions may overlap in physical memory, though OpenCL will treat them as logically distinct. Memory regions are denoted as private, local, constant, and global.[10] |
|---|---|

This distinction of different kinds of memory maps almost directly into the hardware memory organization on the GPU.

A graphics card usually has a big amount of RAM that is soldered into the board (called device memory). This is the biggest memory available to the GPU, but it is relatively slow because it must depend on a memory bus between the GPU and the graphics RAM.

The next level of memory is called shared memory or global data share memory. This memory is located inside the graphics processor. This memory is several orders of magnitude smaller than global memory, but it can communicate with the processor at a much higher speed.

The fastest memory is located directly beside the stream processors, similar to a cache in the CPU, and is the fastest memory available. This memory is called private memory.

There is also some amount of constant memory that is usually in the same region as global memory, but it can be cached and therefore also be accessed very fast.

On the other hand, these memory pools overlap when used on a CPU. Global and local memory are usually located in the system RAM. In the current implementations, private memory is also located in the system RAM, but theoretically it can be located in the CPU cache for faster access.

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_85_0.png)

### Figure 2.13: Overview of different memory pools visible from OpenCL program.

Figure 2.13 shows the overview of OpenCL memory regions with work-items and work-groups. Note that on some hardware the memory regions can overlap, but for OpenCL program there are always distinct memory pools. Private memory
