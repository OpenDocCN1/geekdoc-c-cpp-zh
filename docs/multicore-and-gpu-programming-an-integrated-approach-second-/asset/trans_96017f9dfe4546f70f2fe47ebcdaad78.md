

```c
// allocate memory on the target device and copy data from the host to it
int totalWorkItems = (N / 10 + 1);
int numWorkGroups = (totalWorkItems+255)/256;
int pipeSize = numWorkGroups * (end - st + 1);
d_mem = clCreatePipe (cont, 0, 2 * sizeof (int), pipeSize, NULL, &errNum);
if (isError (errNum, "Failed to create pipe"))
{
    cleanup ();
    return 1;
}
// Device input data
d_data = clCreateBuffer (cont, CL_MEM_READ_ONLY | CL_MEM_USE_HOST_PTR, N * sizeof (int), n_data, &errNum);
if (isError (errNum, "Failed to create device input data buffer"))
{
    cleanup ();
    return 1;
}
// Device mode result
d_mode = clCreateBuffer (cont, CL_MEM_READ_WRITE, 2 * sizeof (int), NULL, &errNum);
if (isError (errNum, "Failed to create device mode storage"))
{
    cleanup ();
    return 1;
}
// specify the parameters that will be used for the kernel execution
// set up the work item index space and group size
size_t idSpaceSize[k1] = { totalWorkItems };
size_t LocalWorkSize[k1] = { 256 };
size_t idSpaceSize[k2] = { 256 };
size_t LocalWorkSize[k2][1] = { 256 };
// enqueue kernel execution request
errNum = clSetKernelArg (countKernel, 0, sizeof (cl_mem), (void *) &d_data);
errNum |= clSetKernelArg (countKernel, 1, sizeof (int), (void *) &N);
errNum |= clSetKernelArg (countKernel, 2, sizeof (cl_mem), (void *) &d_countsPipe);
errNum |= clSetKernelArg (countKernel, 3, sizeof (int), (void *) &st);
errNum |= clSetKernelArg (countKernel, 4, sizeof (int), (void *) &end);
errNum |= clSetKernelArg (countKernel, 5, 256 * sizeof (int), NULL);
if (isError (errNum, "Failed to set kernel parameters for freqCount"))
{
    cleanup ();
    return 1;
}
errNum = clSetKernelArg (reduceKernel, 0, sizeof (cl_mem), (void *) &countPipe);
errNum |= clSetKernelArg (reduceKernel, 1, sizeof (cl_mem), (void *) &mode);
errNum |= clSetKernelArg (reduceKernel, 2, sizeof (int), (void *) &k);
errNum |= clSetKernelArg (reduceKernel, 3, sizeof (int), (void *) &kst);
errNum |= clSetKernelArg (reduceKernel, 4, sizeof (int), (void *) &errNum);
errNum |= clSetKernelArg (reduceKernel, 5, 256 * sizeof (int), NULL);
if (isError (errNum, "Failed to set kernel parameters for modeFind"))
{
    cleanup ();
    return 1;
}
errNum = clEnqueueNDRangeKernel (q, countKernel, 1, NULL, idxSpace_k1, localWorkSize_k1, 0, NULL, NULL);
if (isError (errNum, "Failed to launch freqCount"))
{
    cleanup ();
    return 1;
}
errNum = clEnqueueNDRangeKernel (q, reduceKernel, 1, NULL, idxSpace_k2, localWorkSize_k2, 0, NULL, NULL);
if (isError (errNum, "Failed to launch modeFind"))
{
    cleanup ();
    return 1;
}
// collect the results by copying them from the device to the host memory
int h_res[2];
errNum = clEnqueueReadBuffer (q, d_mode, CL_TRUE, 0, 2 * sizeof (int), h_res, 0, NULL, NULL);
if (isError (errNum, "Failed to get the results"))
{
    cleanup ();
    return 1;
}

printf ("Mode %i with %i occur.\n", h_res[0], h_res[1]);
// release resources
cleanup ();
delete [] h_data;
return 0;
}
```

上述清单中的设备设置和错误检查/清理程序遵循第7.4.1节确立的设计方法，并在本章之前的示例中得到应用。

主机分配三个设备内存对象，一个用于输入数据的缓冲区（d_data，第188行），一个用于模式项及其频率的缓冲区（d_mode，第196行），以及一个int2数据包的管道（countsPipe，第180行）。

主机在第177行为每个工作项分配大约10个输入数字，并为内核freqCount使用1D索引空间。两个内核也都有256大小的工作组。唯一的区别是modeFind只被分配一个工作组（第209行）。两个内核都放在同一个设备队列中（第237行和第244行），这意味着它们将按顺序运行。也可以使用不同的队列，以及不同设备的队列，例如，在GPU上运行freqCount，在CPU上运行modeFind。然而，上下文必须相同，因为管道（与所有内存对象一样）与特定的上下文相关联。

第254行的内存传输完成了主机的结果收集。请注意，d_mode缓冲区对象的类型为int2，可以使用两个元素的int数组（第253行）或cl_int2变量来检索。

## 7.6 共享虚拟内存

共享虚拟内存（SVM）是对标准的补充，因为OpenCL 2.0使主机和设备的虚拟内存空间得以统一。因此，如果由主机或设备中的任何一方使用，指向内存的指针将是有效的。SVM的后果非常显著：不仅主机到设备及反之的传输变得无关紧要，而且诸如链表等复杂的基于指针的结构也可以在系统范围内轻松使用，包括主机和任何设备。当然，SVM工作的前提之一是主机和设备具有相同的字节序，即数据类型在内存中的布局方式相同。

这是理想场景，但它需要在硬件和系统软件层面都提供支持。因此，OpenCL提供三种不同级别的SVM支持：

![](img/3bb2d26f75394d1c5a3c31f11b290faf_661_0.png)

图7.9 示例说明了清单7.10的内核如何处理范围[10,99]中的10,000个整数。生成了总共五个工作组，每个工作组包含256个工作项（有关原因请参见清单7.11中的第178行），以运行freqCount内核。分配了一个工作组来运行modeFind内核。由于数字范围小于该工作组的大小，bestCount和bestIdx数组的部分内容未被利用。

- 粗粒度共享：内存以缓冲区级别共享。共享内存必须使用clSVMAlloc分配，并使用clSVMFree释放：

```c
void* clSVMAlloc(
    cl_context context, // Valid context to associate
    cl_svm_mem_flags flags, // Allocated memory with (IN)
    size_t size, // Size of block in bytes (IN)
    cl_uint alignment); // Allocation alignment in bytes. If
// set to 0 it will default to the
// size of the largest built-in
// OpenCL type (IN)
//______________________________
// Releases a SVM memory block
void clSVMFree(
    cl_context context, // Valid context (IN)
    void* svm_pointer); // Pointer to allocated memory (IN)
```

flags参数可以是`CL_MEM_READ_ONLY`、`CL_MEM_WRITE_ONLY`或`CL_MEM_READ_WRITE`之一，这些是在第7.5.1节中考察的相同符号常量。

使用`clSVMAlloc`获取的指针可以作为参数发送到内核。为此必须使用不同的函数：

```c
// Sets the "arg_index" kernel parameter to the provided pointer.
// Returns an error code or CL_SUCCESS
cl_int clSetKernelArgSVMPointer(
cl_kernel kernel, // Kernel reference (IN)
cl_uint arg_index, // Kernel position (IN)
const void* ptr); // SVM pointer (IN)
```

主机和设备将在同步点对共享内存具有一致的视图。⁴

在粗粒度SVM的情况下，导致更新可见的同步点是内存的映射和取消映射以及内核启动和完成事件。通过`clEnqueueSVMMap`和`clEnqueueSVMUnmap`函数实现SVM内存映射，这些函数与第7.5.1节中介绍的缓冲区对象对应函数类似。

4 同步点是一个命令，它强制主机或设备等待某个操作完成。此类命令可能是内核中的work_group_barrier函数，或是主机执行的具有必须在其启动前触发的事件列表的clEnqueue函数。

### 清单7.12：清单7.10内核的主机驱动程序。

```c
1 // File : svm_coarse.cl
2 kernel void initKernel (global int *data, int n)
3 {
4 int id = get_global_id (0);
5 if (id < N) data[id] = id;
6 }
```

