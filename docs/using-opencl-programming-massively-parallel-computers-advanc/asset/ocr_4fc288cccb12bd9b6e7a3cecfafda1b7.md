![](bbox=[0.15, 0.05, 0.85, 0.22])

![](bbox=[0.15, 0.24, 0.85, 0.4])

It is important to be aware that synchronization is possible only per work-group. It is impossible to synchronize different work-groups. In the case of global memory usage, the work-groups should write to different regions of it. One solution for the situation in which different work-groups use the same global memory region is to execute a kernel multiple times, so memory would be synchronized every time on kernel exit.

# 2.10.3. Global and Constant Memory Allocation – Host Code

OpenCL allows for a high level of control in terms of memory allocation and management. This allows for better utilization of hardware resources.

There are two types of buffers allocatable from the host program: The memory buffer and the texture buffer. The first one is used in most cases; the other is used mostly for cooperation with OpenGL or Direct3D and will be discussed in chapter 3.4. OpenCL uses cl_mem type for identifying memory buffers. The C++ wrapper uses cl1::Buffer for this purpose. The examples of allocation of different memory buffers are in listings 2.42 and 2.43.

```
cl_mem clCreateBuffer ( cl_context context, cl_mem_flags flags,
size_t size, void *host_ptr, cl_int *errcode_ret);
Creates a buffer object.
```

The function clCreateBuffer creates a memory buffer. It allocates memory within a context that can be accessed by kernels. The C++ equivalent is a constructor