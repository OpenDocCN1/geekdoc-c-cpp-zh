
```
size_t idxSpace[] = { (size_t) inImg.x_dim, (size_t) inImg.y_dim };
size_t localWorkSize[] = { 16, 16 };
// enqueue kernel execution request
errNum = clSetKernelArg(kernel, 0, sizeof(cl_mem), (void *) &
d_inImg);
errNum |= clSetKernelArg(kernel, 1, sizeof(int), (void *) &
errNum |= clSetKernelArg(kernel, 2, sizeof(int), (void *) &
errNum |= clSetKernelArg(kernel, 3, sizeof(cl_mem), (void *) &
errNum |= clSetKernelArg(kernel, 4, sizeof(int), (void *) &
errNum |= clSetKernelArg(kernel, 5, sizeof(cl_mem), (void *) &
errNum |= clSetKernelArg(kernel, 6, sizeof(cl_sampler), (void *) &
if (isError(errNum, "Failed to set kernel parameters"))
{
    cleanup();
    return 1;
}
errNum = clEnqueueNDRangeKernel(q, kernel, 2, NULL, idxSpace, 
    localWorkSize, 0, NULL, &kernComplete);
if (isError(errNum, "Failed to launch kernel"))
{
    cleanup();
    return 1;
}
// collect the results by copying them from the device to the host memory
size_t origin[] = { 0, 0, 0 };
size_t region[] = { (size_t) inImg.x_dim, (size_t) inImg.y_dim, 1 };
cl_event waitList[] = { kernComplete };
clEnqueueReadImage(q, d_outImg, CL_TRUE, origin, region, 0, 0, 
inImg.pixels, 1, waitList, NULL);
inImg.write(avg[2]);
// release resources
cleanup();
return 0;
```

A critical part of the above listing is the error handling logic, which is essentially repeated after each and every OpenCL function call the host makes, in order to detect errors as soon as they occur. The same pattern is repeated on lines 105-109, lines 113-117, etc., which is basically a check for the returned error code. If the error code fails to match CL_SUCCESS, the supplied message is printed, followed by the release of all the device resources allocated (by calling the cleanUp function) and the termination of the program.

In order to simplify the cleanUp function and the code needed to call it, all device resources are declared as static global variables (lines 45-49). Being static means that they do not pollute the namespace of other modules, staying only visible to the code of the same file.

The core logic of Listing 7.9 consists of the following steps:

- (1) The OpenCL context and queue are initialized on line 66. The program and kernel objects are set up on line 70. The setupDevice and setupProgramAndKernel helper functions are documented in Appendix F.

- (2) The input PGM-formatted image is read on line 78.

- (3) The image object specifications, e.g., dimensions, channel order, resolution, etc., are set on lines 90-101 prior to creating the actual image objects. Extra caution is required so that the values specified match the input image residing in host memory.

- (4) The memory objects required on the device, namely the input and output images, and the convolution kernel data are allocated on lines 90-125. By setting the flags of the clCreateImage call on line 104 to include the CL_MEM_COPY_HOST_PTR option, we can allocate and copy the image data to the device in one step. This eliminates the need for a separate clEnqueueWriteImage call.

- (5) The sampler that is used to read the input image pixels is initialized on lines 128-134. Only the properties that deviate from the default settings need to be specified (line 128).

- (6) The index space and work group sizes are set on lines 139 and 140. Then the kernel parameters are set prior to enqueuing the kernel invocation on line 156.

- (7) As the kernel is asynchronously executed, we wait for the event of its completion (kernComplete), prior to transferring the output image from the device to the host (line 168). Waiting for the event is actually redundant, because the setupDevice call on line 66 creates a command queue that executes submitted requests in order (the default setting).

Image objects can also be mapped to host memory with the clEnqueueMapImage function. The unmapping is done with the clEnqueueUnmapMemObject function mentioned in the previous section.

## 7.5.4 Pipe objects

Pipe memory objects were added to the OpenCL 2.0 standard, designed to facilitate the implementation of the producer-consumer pattern. A pipe is essentially a FIFO queue holding user-defined items called *packets*. A packet can be any primitive data type, any type provided by OpenCL (e.g., int4), or any user-defined type.

Pipes are meant to be used as a communication medium between kernels running concurrently, and as such they reside by default in global memory. The host can create a pipe by calling:

```
cl_mem clCreatePipe(
    cl_context context, // Valid context associated with pipe (IN)
    cl_mem_flags flags, // Flags used for the pipe creation (IN)
    cl_uint packet_size, // Size in bytes of pipe packet (IN)
    cl_uint max_packets, // Maximum number of resident packets (IN)
    const cl_pipe_properties *prop, // Must be NULL in OpenCL 2.2.(IN)
    cl_int *errcode_ret) // Placeholder for returned error code
    // (IN/OUT)
)
```

The flags parameter is a bitfield where the following bits can be set: CL_MEM_READ_WRITE and CL_MEM_HOST_NO_ACCESS. If flags is set to 0, it defaults to: CL_MEM_READ_WRITE | CL_MEM_HOST_NO_ACCESS.

As a cl_mem type is used for referencing pipe objects, their release is similarly accomplished to buffers and images, via a call to clReleaseMemObject.

Once the host creates a pipe, it can be passed to a kernel as a pipe-type parameter. Each kernel can have either read or write access to a pipe, by qualifying the corresponding parameter as __read_only/read_only or __write_only/write_only. The read_write qualifier, which is allowed for image objects, is prohibited in this context. This does not prevent a kernel from having read access to one pipe and write access to another one.

The final component in the declaration of a pipe parameter is the type of the packet. For example:

```
void fooMonteCarlo( read_only pipe int2 coordPipe,
    write_only pipe bool inCircle,
    {...
```

Pipes, as images, are opaque objects. The only way their contents can be accessed is via the OpenCL-provided functions:

```
// Reads a packet of type "gentype" from "p". Returns 0 on success ,
// or a negative number on failure (e.g., the pipe is empty)
int read_pipe(
    read_only pipe gentype p, // Pipe to read from (IN)
    gentype *ptr); // Address for placing the dequeued
    // packet (IN/OUT)
//
// Enqueues a packet of type "gentype" to "p". Returns 0 on success ,
// or a negative number on failure (e.g., the pipe is full)
int write_pipe(
    write_only pipe gentype p, // Pipe to write to (IN)
    const gentype *ptr); // Address of packet to enqueue (IN)
```

A work item can ensure that the pipe has enough packets to read or enough space to write by reserving space ahead of time. The reservation is performed via the functions:

```
// Reserves packets for reading. Returns reservation identifier
reserve_id_t reserve_read_pipe(
    read_only pipe gentype p, // Pipe to read from (IN)
    uint num_packets); // Packets that are reserved for
// reading (IN)

// Reserves packet space for writing. Returns reservation identifier
reserve_id_t reserve_write_pipe(
    write_only pipe gentype p, // Pipe to write to (IN)
    uint num_packets); // Reserved packet space (IN)
```

The above functions return a reservation identifier that can be used to read/write from/to the reserved packets. Once the reservation is done, the reserved packets/space can be consumed by using these modified versions of the read_pipe and write_pipe functions:

```
// Reads one of the "num-packets" reserved packets, as identified by
// "index". Returns 0 on success.
int
read_only pipe gentype p, // Pipe to read from (IN)
reserve_id_t reserve_id, // Reservation ID (IN)
uint index, // Number of reserved packet to read
// (IN). It should be in the range
// [0,num_packets)
gentype *ptr); // Address for storing read packet
// (IN/OUT)

// Enqueues a packet of type "gentype" to "p" at reserved position
// "index". Returns 0 on success.
int
write_pipe(
    write_only pipe gentype p, // Pipe to write to (IN)
    reserve_id_t reserve_id, // Reservation ID (IN)
    uint index, // Number of reserved packet space
    // to use (IN). It should be in the
    // range [0,num_packets)
const gentype *ptr); // Address of packet to enqueue (IN)
```

Finally, the reservation should be canceled when the corresponding reads/ writes are complete (so that the corresponding pipe space can be reused) by calling:

```
void commit_read_pipe(
    read_only pipe gentype p, // Pipe that was read from (IN)
    reserve_id_t reserve_id); // Reservation ID (IN)

void commit_write_pipe(
```
