
(检查第三个参数)，到第91行时，我们可以确定队列为空，且除非出错，否则可以报告结果。

设备缓冲区可以通过使用clEnqueueMapBuffer函数将其“映射”到主机内存，即对主机可见：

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

映射是否涉及实际的数据拷贝，取决于内存子系统的架构。例如，带有集成GPU的APU具有共享的CPU-GPU地址空间。因此，使用clEnqueueMapBuffer比使用clEnqueueReadBuffer获取内核计算结果的速度可能更快。

根据flags参数的设置，映射可以是以下之一：

- CL_MAP_READ：映射区域将由主机读取。
- CL_MAP_WRITE：映射区域将由主机修改。
- CL_MAP_WRITE_INVALIDATE_REGION：映射区域将由主机修改，且设备内存内容将被丢弃。此设置与前两个不兼容。之所以不同于简单的CL_MAP_WRITE，是因为不需要检索原始缓冲区内容。

映射的内存区域可以通过clEnqueueUnmapMemObject函数释放回设备：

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

典型的序列涉及调用clEnqueueMapBuffer配合clEnqueueUnmapMemObject。图7.8展示了使用映射对设备内存对象进行分配和初始化的可能序列。实际执行的操作是特定于系统的。

![](img/3bb2d26f75394d1c5a3c31f11b290faf_637_0.png)

图7.8 在离散内存设备的情况下映射缓冲区对象。(a) 创建未初始化的设备缓冲区。(b) 将设备内存映射到主机内存。(c) 初始化映射的缓冲区。(d) 更新设备缓冲区并释放映射区域。

## 7.5.2 本地内存

本地内存是一种快速可寻址内存，可在工作组的工作项之间共享。它相当于CUDA的共享内存，但由于OpenCL面向更广泛的加速器范围，因此它是一种有条件可用的特性。此外，本地内存的大小是特定于设备的。可以通过使用clGetDeviceInfo函数获取可用本地内存的大小。

例如：

```
cl_ulong size;
clGetDeviceInfo(deviceID, CL_DEVICE_LOCAL_MEM_SIZE, sizeof(cl_ulong), &size, 0);
```

尽管如此，它是一种可以显著加速频繁使用数据的访问以及工作组内部通信的特性。

本地内存可以静态或动态分配。静态分配需要声明（但不初始化）带有__local/local保留名称的内核作用域自动变量。本地内存变量的初始化必须由工作项显式完成。例如：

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

for循环后的屏障调用确保在执行继续超过该点之前，所有工作项的初始化已完成。有关work_group_barrier函数的更多详细信息将在第7.7.7节中介绍。

动态分配需要使用内核指针参数，同样使用__local/local修饰：

```
kernel void foo(local int *c, int N...)
{
    ...
}
```

初始化与静态分配情况几乎相同。唯一的区别是我们必须将数组大小作为参数传递，或者内核必须能够从其他参数中确定它。

分配的本地内存大小必须由主机指定，即通过设置相应内核参数的大小：

```
clSetKernelArg(kernel, 0, N*sizeof(int), NULL);
clSetKernelArg(kernel, 1, sizeof(int), &N);
```

请注意，上述第一个调用中的参数值参数（第四个参数）设置为NULL，这是本地内存对象所要求的。

本地内存使用示例在第7.5.4节中提供。

## 7.5.3 图像对象

OpenCL提供了用于处理图像的特殊设施，简化了像素子采样和图像边界访问。OpenCL图像是不透明对象，这意味着只能通过内置函数访问数据。这种封装的好处是，OpenCL可以利用设备提供的硬件设施来加速对图像数据的访问。

自2.0版本起，OpenCL支持1D、2D和3D“图像”，它们由以下符号常量表示：

- CL_MEM_OBJECT_IMAGE1D：一维数据，
- CL_MEM_OBJECT_IMAGE1D_ARRAY：1D“图像”的线性序列，
- CL_MEM_OBJECT_IMAGE1D_BUFFER：一维数据，但不支持使用采样器，
- CL_MEM_OBJECT_IMAGE2D：存储为相邻扫描线线性序列的数据，
- CL_MEM_OBJECT_IMAGE2D_ARRAY：2D图像序列，
- CL_MEM_OBJECT_IMAGE3D：2D图像序列。

为了分配并可能初始化图像对象，可以使用以下函数：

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

在表示方面，图像对象在主机端仍由cl_mem实例引用。

前两个参数与clCreateBuffer中使用的相同。

主机为图像对象初始化提供的数据，在2D图像的情况下应为扫描线的线性序列，在2D数组或3D图像类型的情况下应为2D图像的线性序列。

扫描线中每个像素的结构取决于cl_image_format参数，该参数是定义为具有两个字段的结构：

```
typedef struct cl_image_format {
    cl_channel_order image_channel_order; // Specifies which color components are available for each pixel
    cl_channel_type image_channel_data_type; // Specifies the size of
```
