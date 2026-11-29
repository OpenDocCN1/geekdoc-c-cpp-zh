```
1 kernel void saxpy(global float *z, float a, global float *x, global float *y,
2     int n) {
3   int i = get_global_id(0);
4   z [i] = a * x [i] + y [i];
5 }
```

# Listing 2.115: SAXPY kernel.

```
1 FILE *f = fopen("saxpy/saxpyKernel.cl", "r");
2 if (f == NULL) exit(-1);
3 char kernelSource [1024];
4 size_t sizeofKernelSrc;
5 size_t kernelSrc = fread(kernelSource, 1, 1024, f);
6 kernelSource [sizeofKernelSrc] = 0; // !!!
7 fclose(f);
```

# Listing 2.116: Loading OpenCL program form file to host memory.

get_global_id(0) (if it was iterated by i). The following listing shows the result of that operation.

The prefix kernel denotes that this function can be used as a kernel – the special type of function that is executed in parallel on the OpenCL device.

The OpenCL C variable types map to the host variable types with cl_ prefix (from OpenCL header files). These types are usually the same in the kernel and in the host code, but it is safer to use prefixed ones on the host.

The keyword global means that the following parameter is located in the OpenCL program’s global memory. This is the usual way of passing the memory buffer to the kernel. These buffers are used for input and output.

The function get_global_id(0) returns the current work-item ID in the global work space along the first axis (first coordinate). Note that in OpenCL, the work-item term is very similar to the word thread used in traditional terminology. During kernel execution, the variable i is stored in the kernel’s private memory. By default, every local variable in the kernel is stored that way. The actual computation is done in line 5 and is an exact copy of the formula from the sequential program.

Note that not all functions can be converted that way. In some functions, the iteration is dependent on previous iterations. One of the examples of this kind of function is the function calculating an n-th Fibonacci number: In this case, conversion is impossible, or the whole algorithm must be changed in order to fit into a massively parallel paradigm.

# 2.15.5. Loading and Executing a Kernel

As stated before, OpenCL programs have to be loaded from some storage device or memory. Here, OpenCL program source code is loaded from a file stored in the application directory into the system memory. Note that the loaded string is null-terminated. It will be described later.