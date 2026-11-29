```
Breakpoint 2, __OpenCL_dbg_add_kernel (B=0x8477000, A=0x8277a000) at 0ClpuYQII.cl:4
4 uint i = get_global_id(0);
(gdb) step
5 uint j = get_global_id(1);
(gdb)
6 uint w = get_global_size(0);
(gdb)
7 uint h = get_global_size(1);
(gdb)
8 B[i*w+j] = B[i*w+j] + A[i*w+j];
(gdb) printf "[%d,%d] %f != %f != %f\n", i, j, B[i*w+j], B[i*w+j], A[i*w+j]
[3,2] 0.000000 = 0.000000 + 2.000000
```

Listing 3.28: Using a break on a particular kernel instance and displaying the private items and data from the global memory.

# ## 3.3. Performance and Double Precision

The OpenCL standard was developed in order to allow programmers to use a unified method of accessing highly parallel and diverse hardware. This should allow applications to compute complex problems in shorter time. This section presents some issues concerning performance of OpenCL applications.

# ### 3.3.1. Floating Point Arithmetics

The OpenCL standard supports float, a 32-bit floating point type compliant with the IEEE 754 standard, and half, a 16-bit floating point type that conforms to the IEEE 754-2008 standard. double is not supported in a standard, but as an extension. If it is enabled, then this type conforms to the IEEE-754 double precision storage format. For more information on this standard please refer to [16] and [17].

Note that OpenCL standard always supports a float type. This is a single precision floating point. The early generations of hardware that supported OpenCL were not capable of computing floating point numbers of higher precision, so the base standard also does not demand floating point types of higher resolution. The type double can be used by enabling one of the official extensions – cl_khr_fp64. Most currently available hardware supports this extension.

The arithmetic operations performed on the OpenCL device do not produce exceptions. The host program's responsibility is to check if the returned values are correct and inform about errors. For example, a divide by zero with integer types does not cause an exception but will result in an unspecified value, the same operation applied for floating-point types will result in infinity of NaN as prescribed by the IEEE-754 standard. The results of floating point operations that would raise exceptions must match the results defined in the IEEE standard. The absence of the exceptions mechanism in OpenCL is due to the lack of an efficient way for current hardware to implement this functionality. There is, of course, the possibility that some OpenCL platforms can support arithmetic exceptions using an extensions mechanism, but it