

![](img/060e94bd0995d0022741c9074160fafb_302_0.png)

## FIGURE 8.2

在单个GPU上执行任务以及在两个GPU上并发执行的示意时序。在后一种情况下，通过将内核执行时间减半，我们可以节省总执行时间的六分之一。请注意，内存传输所需时间相同，因为它们共享PCIe总线的相同带宽。

![](img/060e94bd0995d0022741c9074160fafb_302_1.png)

## FIGURE 8.3

在单个GPU上执行任务以及在两个GPU上并发执行的示意时序。在后一种情况下，通过合并内存传输和内核启动的for循环，我们可以节省三分之一。

```
cudaSetDevice(gpu);
cudaFree(Data[gpu]);
}
}
```

## Listing 8.9: 使用多个GPU的牛顿迭代主函数。

当使用两个基于Pascal架构的Titan X设备时，程序中与GPU相关的部分（第28行至第53行），包括内存传输和内核启动，在1400 ms后终止。这略多于单GPU变体2000 ms总执行时间的一半。尽管如此，我们可以如下解释400 ms的差异：两个GPU都会阻塞顺序指令流，直到各自的内存传输完成，因此我们只能将单GPU内核执行时间1300 ms减半，从而导致大约650 ms用于计算，750 ms用于内存传输（参见图8.2）。因此，我们预期当使用三个或更多设备时，这种方法的扩展性会更差。请注意，通过合并到设备的内存传输（第30行）和内核启动（第39行）的for循环，我们可以将多GPU方法的总执行时间略微降低到1200 ms。图8.3描绘了相应的时序。

![](img/060e94bd0995d0022741c9074160fafb_303_0.png)

## FIGURE 8.4

在默认零流（Stream 0）中执行任务以及使用两个流（Stream A和B）交错执行内存传输（H2D: device to host, D2H: to device）和内核启动的示意时序。在后一种情况下，通过将通信隐藏在计算之后，我们可以节省总执行时间的三分之一。

## 交错通信与计算

本小节讨论了一种使用CUDA流显著降低单个GPU上square_root_kernel执行时间的替代方法。流的主要思想基于这样一个事实：我们可以交错缓慢的PCIe传输和快速的内核执行。因此，在将一部分数据传输到设备后，我们可以开始计算，而另一部分数据仍在被复制。在理想情况下，我们可以将可感知的内存传输减少到将第一个块复制到设备以及将最后一个块复制到主机。剩余的内存传输在计算期间执行，因此不影响总执行时间。不幸的是，只有当内核执行时间与内存传输处于同一数量级时，这种方法才有益。请注意，出于教育目的，我们从一开始就选择了一个计算密集型内核。图8.4描绘了使用两个CUDA流的示例。

在讨论用户定义流的使用之前，让我们简要回顾一下CUDA的默认行为。如果我们不显式指定用户定义流，内存传输和内核启动将在默认零流中执行。零流的行为符合预期：多个排队的内核按顺序执行，不重叠，并与显式全局屏障（cudaDeviceSynchronize()）或隐式定义的屏障（例如cudaMallocHost()、cudaMemset()和cudaMemcpy()）同步。这种顺序行为的唯一例外是主机代码的执行，它不会被异步内核调用阻塞。总之，零流以严格的串行方式组织我们程序的工作流。因此，传统的内核调用等同于在零流中的内核调用（由三个尖括号中的第四个参数指定）：

```
kernel <<<num_blocks, num_threads, sh_mem>>> (args);
kernel <<<num_blocks, num_threads, sh_mem, 0>>> (args);
```

相比之下，在不同用户定义流中启动的内核独立运行，因此它们彼此不同步，也不与零流中的内核同步。结果，我们可以异步生成多个内核，每个使用自己的流，它们在GPU上并行执行。用户定义流可以按如下方式声明：假设我们想要创建num_streams个流，则可以简单定义一个cudaStream_t类型的数组，并随后通过以下方式初始化它：

```
cudaStream_t streams[num_streams];
for (int streamID = 0; streamID < num_streams; streamID++)
cudaStreamCreate(&streams[streamID]);
```

应在程序结束时使用cudaStreamDestroy销毁流：

```
for (int streamID = 0; streamID < num_streams; streamID++)
cudaStreamDestroy(streams[streamID]);
```

在不同流中异步调用多个内核非常简单：

```
for (int streamID = 0; streamID < num_streams; streamID++)
kernel <<<num_blocks, num_threads,
sh_mem, streams[streamID]>>> (args);
```

在同一流中堆叠的多个内核启动行为与往常一样：它们按顺序执行，不重叠。此外，我们可以使用cudaStreamSynchronize(stream[streamID])与主机代码同步某个流，或者通过调用cudaDeviceSynchronize()来强制执行影响所有用户定义流和零流的全局屏障。此外，CUDA具有一个复杂的事件系统，可用于建模流之间的复杂依赖关系[4]。最后，我们需要讨论内存传输，这些传输现在在其他内核执行计算时进行。不幸的是，我们不能使用传统的cudaMemcpy()调用，因为它会在整个设备上强制执行一个全局屏障。因此，我们必须使用cudaMemcpyAsync()，它接受与cudaMemcpy()完全相同的参数，唯一的区别是一个额外的参数指定使用的流：

```
cudaMemcpyAsync(target_ptr, source_ptr, size_in_bytes,
transfer_mode, streams[streamID]);
```

如预期，同一流中的异步副本按顺序堆叠并与内核调用同步。只有一个重要限制：主机内存应使用cudaMallocHost分配为固定内存，以避免交换到磁盘。撰写本文时，不建议将与new或malloc分配的主机内存与流结合使用。请注意，CUDA还提供异步MemsetAsync()命令。不幸的是，不存在可从主机调用的设备内存分配异步例程。因此，我们必须在程序一开始就分配设备内存。

让我们开始编码。Listing 8.10中我们程序的工作流很简单。我们将主机数组value_t * data分割为大小为length/num_streams的块，随后将每个批次异步传输到设备（第34行）。之后，我们启动在各自对应的块上运行的num_streams个内核（第40行）。最后，我们再次使用流分块将结果复制回主机（第44行）。为求简单，代码假设数组Data的长度是流数量的倍数。

```
1 #include "../include/hpc_helpers.hpp"
2
3 int main (int argc, char * argv[]) {
4
5   typedef float value_t;
6   typedef uint64_t index_t;
7
8  const index_t length = 1UL << 30;
9
10 // get number of streams as command line argument
11 const index_t num_streams = atoi(argv[1]);
12 const index_t batch_size = length/num_streams;
13
14 // create streams
15 cudaStream_t streams[num_streams];
16 for (index_t streamID = 0; streamID < num_streams; streamID++)
17 cudaStreamCreate(streams+streamID); CUERR
18
19 value_t * data = nullptr, * Data = nullptr;
20
21 cudaMallocHost(data, sizeof(value_t)*length); CUERR
22 cudaMalloc (&Data, sizeof(value_t)*length); CUERR
23
24 for (index_t index = 0; index < length; index++)
25 data[index] = index;
26
27 TIMERSTART(overall)
28 for (index_t streamID = 0; streamID < num_streams; streamID++){
29 // compute global offset to local chunk
30 const index_t offset = streamID*batch_size;
31
32 // copy the data to the device using streams
33 cudaMemcpyAsync(Data+offset, data+offset,
34 sizeof(value_t)*batch_size,
35 cudaMemcpyHostToDevice,
36 streams[streamID]); CUERR
37
38 // launch the kernel on each chunk
39 square_root_kernel<<<1024, 1024, 0, streams[streamID]>>>
40 (Data+offset, batch_size); CUERR
41
42 // copy the data back in chunks
43 cudaMemcpyAsync(data+offset, Data+offset,
44 sizeof(value_t)*batch_size,
45 cudaMemcpyDeviceToHost,
46 streams[streamID]); CUERR
47 }
48
49 // synchronize all streams at once
50 cudaDeviceSynchronize();
51 TIMERSTOP(overall)
52
53 // some output of the result
54
55 // destroy the streams
56 for (index_t streamID = 0; streamID < num_streams; streamID++)
57 cudaStreamDestroy(streams[streamID]); CUERR
58


```

