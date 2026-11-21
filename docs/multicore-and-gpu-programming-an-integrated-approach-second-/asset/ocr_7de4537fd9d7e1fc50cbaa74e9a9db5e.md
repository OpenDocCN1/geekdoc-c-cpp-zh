![](bbox=[0.26, 0.12, 0.8, 0.47])

FIGURE 7.4 OpenCL platforms, devices, contexts, queues, and their association. The shown context relates to platform A only. Platform B would need a separate context.

anything directly to the host which invoked it, so it must be declared as returning void.

Kernels are typically compiled on-line i.e., after the host program begins execution. For this reason, they have to be declared as strings. As such they can either be statically defined character arrays, or they can reside in separate text files that are loaded prior to their compilation.

Once a kernel function is compiled, the device executable is generated, which in OpenCL jargon is called the program object (represented by the cl_program data type). The program object, combined with the associated arguments, forms a kernel object that can be placed in the appropriate command-queue.

The compilation of the OpenCL source code is a two-step process:

+   1. Create a program object using the kernel source(s). Multiple kernel sources in separate strings can be provided:

```
// Creates a program object and returns an index/reference to it
cl_program clCreateProgramWithSource(
    cl_context context, // (IN)
    cl_uint count, // Number of supplied strings in
    following argument (IN)
    const char **strings // Points to array of source code
```