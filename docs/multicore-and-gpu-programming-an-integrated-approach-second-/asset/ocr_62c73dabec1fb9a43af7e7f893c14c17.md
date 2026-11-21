```
size_t offset, // Start of buffer location that will
// be filled. Must be a multiple of
// "patt_size" (IN)
size_t size, // Buffer bytes that will be filled.
// Must be a "patt_size" multiple (IN)
cl_uint numEvents, // Number of events in "evList"
const cl_event *evList, // Pointer to array of events that
// need to be complete before the
// operation can start (IN)
cl_event *event); // Pointer to event object that can be
// used to query the status of the
// transfer. Can be set to NULL. (IN)
```

This is significantly faster than performing a memory copy, and it comes handy when we just need to initialize the allocated buffer to some predetermined state.

As an example: if we wish to initialize a buffer to zeros before the invocation of a kernel, we can do:

```
cl_mem d_data = 0;
d_data = clCreateBuffer (cont, CL_MEM_READ_WRITE, #sizeof (float), ->
NULL, &errnum);
float pattern = 0;
clEnqueueFillBuffer (q, d_data, (void *)&pattern, sizeof(float), 0, ->
#numEvents (float), 0, NULL, NULL);
```

A peculiarity of how OpenCL launches programs on a device is the argument passing procedure. Assuming we have a kernel defined as:

```
kernel void deviceDoSm(int N, global float *in, global float *out);
```

then each of the parameters must be individually specified before the kernel can be invoked, using the clSetKernelArg function:

```
// Returns an error code for the status of the operation
cl_int clSetKernelArg(
cl_kernel kernel, // Reference to kernel object (IN)
cl_uint argIndex, // Position of the argument in the
// kernel's signature (numbering
// starts from 0) (IN)
size_t argSize, // Number of bytes used to represent
// value (IN)
const void *argValue); // Pointer to argument value (IN)
```

If the argument to be passed is a memory object (e.g., a buffer), then argValue should point to the corresponding OpenCL object (e.g., cl_mem) and the argSize should be set to the number of bytes used for the particular type (e.g., sizeof(cl_mem)). The kernel signature should contain a pointer with a global or constant specifier, as these are the only regions that the host can access.

For our above example kernel, the resulting code would be similar to: