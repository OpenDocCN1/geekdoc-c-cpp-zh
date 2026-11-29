

cl_int clWaitForEvents ( cl_uint num_events, const cl_event *event_list );
在主机线程上等待由事件对象标识的命令完成。

```
cl::CommandQueue queue;
queue = cl::CommandQueue(context, context.getInfo<CL_CONTEXT_DEVICES>()[0],
CL_QUEUE_OUT_OF_ORDER_EXEC_MODE_ENABLE | CL_QUEUE_PROFILING_ENABLE);
```

清单 2.3.1：启用分析的命令队列初始化的 C++ 代码。

各阶段很简单。示例片段将分析信息打印到控制台。

### 2.8.6. 使用事件进行分析 – C++ 示例

C++ 中的分析与 C 的方式非常相似。首先，必须创建启用分析的命令队列。创建适当命令队列的示例可见清单 2.3.1。

方法 cl::Event::getProfilingInfo 提供获取分析信息的方式。该方法采用与 C 函数 clGetEventProfilingInfo 相同的常量值。最后一个参数提供指向 cl_ulong 值的指针用于存储时间。在 C++ 中使用 OpenCL 分析功能的示例代码可见清单 2.3.2。该示例将分析信息连同计算的执行阶段时间一起打印到屏幕上。

```
template <cl_int name> typename detail::param_traits
<detail::cl_profiling_info, name>::param_type cl::Event::getProfilingInfo(void);
Returns profiling information for the command associated with event.
```

```
cl_int cl::Event::wait(void);
Waits on the host thread for the command associated with the particular event to complete.
```

```
1 cl::Event event;
2 cl_ulong queued;
3 cl_ulong submit;
4 cl_ulong start;
5 cl_ulong end;
6 queue.enqueueTask(kernel, NULL, &event);
7 queue.flush();
8 event.wait();
9
10 // get the moment in time of enqueuing command
11 event.getProfilingInfo<cl_ulong>(CL_PROFILING_COMMAND_QUEUED, &queued);
12 // get the submission time - from queue to execution
13 event.getProfilingInfo<cl_ulong>(CL_PROFILING_COMMAND_SUBMIT, &submit);
14 // get the start time of execution
15 event.getProfilingInfo<cl_ulong>(CL_PROFILING_COMMAND_START, &start);
16 // get the time of execution finish
17 event.getProfilingInfo<cl_ulong>(CL_PROFILING_COMMAND_END, &end);
18 std::cout << queued << " df=" << std::endl;
19 std::cout << submit << " df=" << submit - queued << std::endl;
20 std::cout << start << " df=" << start - submit << std::endl;
```

清单 2.3.2：分析示例 – C++ 代码。

## 2.9. 工作项和工作组

OpenCL 为并行计算使用非传统术语。执行计算的逻辑元素称为 **工作项** 而不是线程。工作项是执行一个内核实例的单个处理单元。

内核是在工作项中并行化并执行的函数。相同的函数在不同工作项上执行，实例之间的唯一区别是其 ID。此 ID 允许每个工作项具有不同的执行路径。

**全局 ID**
全局 ID 用于唯一标识工作项，并由执行内核时指定的全局工作项数量推导而来。全局 ID 是一个从 (0, 0, ... 0) 开始的 N 维值。

**局部 ID**
局部 ID 指定在执行内核的给定工作组内的唯一工作项 ID。局部 ID 是一个从 (0, 0, ... 0) 开始的 N 维值。

OpenCL 为内核执行定义索引空间。索引空间中的坐标允许内核实例执行不同的计算。ID 可以类比于 MPI 中的秩。OpenCL 将其索引空间定义为 NDRange：

**NDRange**
OpenCL 支持的索引空间。NDRange 是一个 N 维索引空间，N 可以是 1、2 或 3。NDRange 由一个长度为 N 的整数数组定义，指定从偏移索引 F（默认为零）开始的每个维度中索引空间的范围。每个工作项的全局 ID 和局部 ID 都是 N 维元组。全局 ID 的组件是从 Fi 到 F + i 该维度中元素数量减一的范围内的值。

这种索引方法（局部和全局 ID）起源于 GPU 构造。GPU 除其他元素外，包含多个流式多处理器。它们中的每一个并行计算多个线程。例如，一些现代 GPU（2011 年）可以包含 16 个流式多处理器，每个拥有 32 个核心 [14]。OpenCL 1.2 允许 CL_DEVICE_MAX_WORK_ITEM_DIMENSIONS 个维度。可以通过使用 clGetDeviceInfo 获取此属性的值。该值必须大于或等于 3。

执行内核的每个实例都可以获取其在 NDRange 中的坐标信息。函数 get_global_id 和 get_local_id 实现此功能。然后使用此信息对不同数据或以不同方式执行计算。OpenCL C 的更详细描述见第 2.11 节。

NDRange 允许数据并行编程模型。OpenCL 修改了经典定义：

**数据并行编程模型**
传统上，此术语指的是一种编程模型，其中并发性表现为来自单个程序的指令应用于一组数据结构中的多个元素。在 OpenCL 中，该术语已被泛化为指一种模型，其中来自单个程序的一组指令并发地应用于抽象索引域中的每个点。

### 2.9.1. 来自内核的索引空间信息

OpenCL 编程语言提供允许内核在索引空间中描述自身的函数。`get_global_id` 和 `get_local_id` 将在示例中更详细地描述。供参考，以下是引用 NDRange 的内核可用的函数：

```
size_t get_global_id(uint dimindx);
Returns the unique global work-item ID value for a dimension identified by dimindx.
```

```
size_t get_global_size(uint dimindx);
Returns the number of global work-items specified for dimension identified by dimindx.
```

```
size_t get_global_offset(uint dimindx);
Returns the offset values specified by clEnqueueNDRangeKernel.
```

```
size_t get_group_id(uint dimindx);
Returns the work-group ID for given dimension.
```

```
size_t get_local_id(uint dimindx);
Returns the unique local work-item ID.
```

```
size_t get_local_size(uint dimindx);
Returns the number of local work-items.
```

```
size_t get_num_groups(uint dimindx);
Returns the number of work-groups that will execute a kernel.
```

有关每个函数的更多详细信息，请参阅 OpenCL API 文档 [10] 和本书第 2.11 节。

```
uint get_work_dim();

Returns the number of dimensions in use.
```

```
size_t global_work_size[] = { 4 };
clEnqueueNDRangeKernel(queue, kernel, 1, NULL, global_work_size, NULL, 0, NULL, NULL);
```

清单 2.33：在大小为 4 的 NDRange 中入队内核。工作组大小自动选择。– C 编程语言

### 2.9.2. NDRange 内核执行

最常用的允许内核执行的函数是 clEnqueueNDRangeKernel（C 编程语言）或 cl::CommandQueue::enqueueNDRangeKernel（用于 C++）。这些函数入队给定的内核，以便最终在设备上执行。无法直接执行内核（不使用命令队列）。

```
cl_int clEnqueueNDRangeKernel(cl_command_queue command_queue,
 cl_kernel kernel, cl_uint work_dim, const size_t *global_work_offset,
 const size_t *global_work_size, const size_t *local_work_size,
 cl_uint num_events_in_wait_list, const cl_event *event_wait_list,
 cl_event *event );
```

入队命令以在设备上执行内核。

```
cl_int cl::CommandQueue::enqueueNDRangeKernel(const Kernel& kernel,
 const NDRange& offset, const NDRange& global, const NDRange& local,
 const VECTOR_CLASS<Event>* events = NULL, Event *event = NULL );
```

此方法入队命令以在设备上执行内核。

#### 在 1D 索引空间中运行内核

在大小为 4 的 1D NDRange 中运行内核的示例可见清单 2.33 和 2.34。两个示例都将 NULL 值用作 global_work_offset 和 local_work_size – 这意味着没有偏移，并且工作组将使用默认大小创建。

考虑清单 2.33 中可见的代码。使用 C 编程语言时，必须定义适当的数组来存储 NDRange 的大小。只需设置 global_work_size。其他值可以为 NULL；如果是，实现将为局部工作大小选择最佳值。

在 C++ OpenCL 实现中，定义了类 cl::NDRange。这是一个用于存储 NDRange 信息的包装类。构造函数可以接受 1，

