
(check third parameter), by line 91 we are certain that the queue is empty and barring an error, the results can be reported.

A device buffer can be 'mapped' to host memory, i.e., become visible to the host, by using a clEnqueueMapBuffer function:

```
// Returns a host memory pointer, through which the device memory ->
// object is accessible
void* clEnqueueMapBuffer(
    cl_command_queue queue, // Queue associated with operation (IN)
    cl_mem buffer, // Reference to device memory obj. (IN)
    cl_bool blocking, // Either CL_TRUE or CL_FALSE. If set
    // to CL_TRUE the function will return
    // when the operation is complete (IN)
    cl_map_flags flags, // Bitfield for how the mapping will be
    // (IN)
    size_t offset, // Starting position in buffer, to map
    // from (IN)
    size_t size, // Number of bytes to map (IN)
    cl_uint num_events, // Number of events in the 'evList'
    // array (IN)
    const cl_event *evList, // Pointer to array of events that need
    // to complete before the operation
    // can start (IN)
    cl_event *event, // Pointer to the event object that can
    // be used to query the status of the
    // map. Can be set to NULL. (IN)
    cl_int* errcode); // Placeholder for error code (IN/OUT)
```

The mapping may or may not entail the actual copy of the data, based on the architecture of the memory subsystem. For example, APUs with their integrated GPU have a common CPU-GPU address space. As a result, using clEnqueueMapBuffer can be faster than using clEnqueueReadBuffer to get access to the results of a kernel computation.

The mapping, based on the setting of the flags parameter, can be one of:

- CL_MAP_READ: The mapped region will be read by the host.
- CL_MAP_WRITE: The mapped region will be modified by the host.
- CL_MAP_WRITE_INVALIDATE_REGION: The mapped region will be modified by the host and the device memory contents are to be discarded. This setting is incompatible with the two previous ones. The reason is this different from a simple CL_MAP_WRITE is that the original buffer contents do not need to be retrieved.

A mapped memory region can be released back to the device by the clEnqueueUnmapMemObject function:

```
// Unmaps a buffer object from the host's memory space
// Returns an error code or CL_SUCCESS
cl_int clEnqueueUnmapMemObject(
    cl_command_queue queue, // Queue associated with operation (IN)
    cl_mem memobj, // Reference to device memory obj. (IN)
    void* mapped_ptr, // Host pointer returned by clEnqueueMapBuffer (IN)
    cl_uint numEvents, // Number of events in the 'evList'
    // array (IN)
    const cl_event *evList, // Pointer to array of events that need
    // to be complete before the operation
    // can start (IN)
    cl_event *event) // Event object that identifies
    // the particular command object that can
    // be used to query the status of the
    // unmap. Can be set to NULL. (IN)
```

A typical sequence involves calling clEnqueueMapBuffer with clEnqueueUnmapMemObject. Fig. 7.8 shows a possible allocation and initialization sequence for a device memory object using mapping. The actual operations taking place are system-specific.

![](img/3bb2d26f75394d1c5a3c31f11b290faf_637_0.png)

FIGURE 7.8 Mapping a buffer object in the case of a discrete memory device. (a) Creation of an uninitialized device buffer. (b) Mapping device memory to host memory. (c) Initializing mapped buffer. (d) Update of device buffer and release of mapped region.

## 7.5.2 Local memory

Local memory is a fast addressable memory that can be shared between the work items of a work group. It is equivalent to CUDA’s shared memory, but because OpenCL targets a much wider gamut of accelerators, it is a feature that is conditionally available. Also the size of the local memory is device-specific. One can get the size of the available local memory by utilizing the clGetDeviceInfo function.

For example:

```
cl_ulong size;
clGetDeviceInfo(deviceID, CL_DEVICE_LOCAL_MEM_SIZE, sizeof(cl_ulong), &size, 0);
```

Nevertheless, it is a feature that can speed up access to frequently used data and intra-work group communications significantly.

Local memory can be statically or dynamically allocated. Static allocation requires the declaration (but not initialization) of kernel-scoped automatic variables, qualified with the __local/local reserved name. The initialization of local memory variables has to be done explicitly by the work items. For example:

```
const int N=...;
kernel void foo(...)
{
    local int counters[N];
    for(int i=get_local_id(0); i<N; i+= get_local_size(0))
        counters[i] = 0;
    work_group_barrier(CLK_LOCAL_MEM_FENCE);
    ...
}
```

The barrier call that follows the for loop ensures that initialization is complete in all work items before execution can continue beyond that point. More details on the work_group_barrier function are covered in Section 7.7.7.

Dynamic allocation requires the use of a kernel pointer parameter, again qualified using __local/local:

```
kernel void foo(local int *c, int N...)
{
    ...
}
```

Initialization is pretty much identical with the static allocation case. The only difference is that we have to pass the size of the array as a parameter, or the kernel must be able to determine that from other parameters.

The size of the allocated local memory has to be specified by the host, by setting the size of the corresponding kernel parameter:

```
clSetKernelArg(kernel, 0, N*sizeof(int), NULL);
clSetKernelArg(kernel, 1, sizeof(int), &N);
```

Note that the argument value parameter (the fourth one) in the first of the above calls is set to NULL, as is mandated for local memory objects.

An example on the use of local memory is provided in Section 7.5.4.

## 7.5.3 Image objects

OpenCL provides special facilities for working with images, simplifying pixel sub-sampling and image boundary access. OpenCL images are opaque objects in the sense that one can access the data only via the built-in functions. The upside to this encapsulation is that OpenCL can utilize the hardware facilities provided by devices to speed up access to image data.

Since version 2.0, OpenCL supports 1D, 2D, and 3D “images,” which are represented by the following symbolic constants:

- CL_MEM_OBJECT_IMAGE1D: one-dimensional data,
- CL_MEM_OBJECT_IMAGE1D_ARRAY: a linear sequence of 1D “images,”
- CL_MEM_OBJECT_IMAGE1D_BUFFER: one-dimensional data, but without the capability of using a sampler,
- CL_MEM_OBJECT_IMAGE2D: data stored as a linear sequence of adjacent scan lines,
- CL_MEM_OBJECT_IMAGE2D_ARRAY: a sequence of 2D images,
- CL_MEM_OBJECT_IMAGE3D: a sequence of 2D images.

In order to allocate and possibly initialize an image object, the following function can be utilized:

```
// Returns a reference to a memory object containing an image
cl_mem clCreateImage(
    cl_context context, // Reference to a valid context (IN)
    cl_mem_flags flags, // Bitfield specifying the access mode (read/write) (IN)
    const cl_image_format *image_format, // Pointer to a structure describing the image format (see below) (IN)
    const cl_image_desc *image_desc, // Pointer to structure describing the image dimensions (IN)
    void *host_ptr, // Pointer to host data that can be used to initialize the image (IN)
    cl_int *errcode_ret) // Additional code for the returned error code (IN/OUT)
```

In terms of representation, an image object is still referenced by a cl_mem instance on the host side.

The first two parameters are identical to the ones used in clCreateBuffer.

The data provided by the host for the initialization of the image object should be a linear sequence of scan lines in the case of a 2D image and a linear sequence of 2D images in the case of a 2D array or 3D image types.

How each pixel of a scan line is structured depends on the cl_image_format parameter, which is a structure defined as having two fields:

```
typedef struct cl_image_format {
    cl_channel_order image_channel_order; // Specifies which color components are available for each pixel
    cl_channel_type image_channel_data_type; // Specifies the size of
```
