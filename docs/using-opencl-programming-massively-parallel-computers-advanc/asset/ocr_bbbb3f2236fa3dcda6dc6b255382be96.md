```
cl_int cl::CommandQueue::enqueueCopyBuffer (
    const Buffer & dst, ::size_t src_offset,
    ::size_t dst_offset, ::size_t size,
    const Vector_CLASS<Event> * events = NULL,
    Event * event = NULL );
```

This method enqueues a command to copy a buffer object identified by src to another buffer object identified by dst. The OpenCL context associated with command-queue, src and dst must be the same.

```
1 // (1)
2 clEnqueueWriteBuffer(queue, in_host_buffer_dev, CL_TRUE, 0,
3         sizeof(cl_float) * 4, example_array, 0, NULL, NULL);
4
5 // (2)
6 clEnqueueCopyBuffer(queue, in_host_buffer_dev, new_buffer_dev,
7         sizeof(cl_float), 0, sizeof(cl_float) * 3, 0, NULL, NULL);
8
9 clEnqueueReadBuffer(queue, new_buffer_dev, CL_TRUE, 0,
```

Listing 2.44: Memory transfer. Basic operations – C code.

Another way of transferring data is by using the functions clEnqueueWriteBuffer, clEnqueueReadBuffer, clEnqueueCopyBuffer for the C programming language. The methods provided by the C++ wrapper are cl::CommandQueue::enqueueReadBuffer and cl::CommandQueue::enqueueWriteBuffer for copying data between the host and the device memory, and cl::CommandQueue::enqueueCopyBuffer for copying data between different buffers. Example usage is shown in listings 2.44 and 2.45. The operations are performed on the memory buffers allocated by the code from listings 2.42 and 2.43. The execution of this fragment is depicted in figure 2.16. Note that operation (2) copies only part of the memory buffer – three float values from the beginning of in_host_buffer_dev to the last 3 float values of new_buffer_dev.

The CL_TRUE parameter means that these functions will block until the data is transferred. It is possible to use them asynchronously, but for this example it is not necessary. Synchronous memory transfers can also be used as synchronization points, so the flush or finish functions can be omitted.

# 2.11. Programming and Calling Kernel

The OpenCL programming language is based on the C99 standard (see [15]). It contains most of the standard features of the original language, except for the elements that are specific to heterogeneous computational environments. The usage of pointer types is limited. The function address cannot be obtained, and some types are slightly different; for example, there are vector types, and the double type is optional. OpenCL-specific features will be described in the text when necessary.