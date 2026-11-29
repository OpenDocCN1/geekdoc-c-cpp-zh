![](bbox=[0.18, 0.08, 0.83, 0.24])

Figure 2.12: Example of NDRange for kernel execution with offset.

```
1 size_t global_work_offset[] = { 7 };
2 size_t global_work_size[] = { 4 };
3 size_t local_work_size[] = { 2 };
4 clEnqueueNDRangeKernel(queue, kernel, 1, global_work_offset, global_work_size,
5                     local_work_size, 0, NULL,
6                     NULL);
```

Listing 2.40: Enqueue kernel in an NDRange with offset – the C code.

```
1 queue.enqueueNDRangeKernel(kernel, cl::NDRange(7), cl::NDRange(4), cl::NDRange(2));
```

Listing 2.41: Enqueue kernel in an NDRange with offset – the C++ code.

# 2.10. OpenCL Memory

OpenCL provides APIs that are very close to hardware. One of the skills that the programmer has to learn is memory organization viewed from the kernel perspective and from the host program. These are slightly different.
The host recognizes only the memory located in the host, defined and used by the host program and the memory buffers or textures located in contexts. It allocates and frees memory in both regions. Note that memory in context can also be located in the same physical memory as the host or in memory located on the device. The host program can also order memory transfers between buffers located in the context or in the host memory. It can also order OpenCL to allocate local memory accessible by the OpenCL program, but the host program cannot access it.
On the other hand, the OpenCL program sees four different memory pools – constant, global, local and private. Each of them has different properties and performance. Data can be explicitly copied between these memory regions.

# 2.10.1. Different Memory Regions – the Kernel Perspective

In OpenCL, memory is not uniform. It is divided into different regions (pools). This is because it is better related to the hardware. The memory pools are defined in the