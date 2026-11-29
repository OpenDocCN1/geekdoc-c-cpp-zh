

### 2.10.4. 内存传输 – 主机代码

OpenCL 提供了多个用于传输数据的函数。第一种方法是在 OpenCL 缓冲区初始化期间复制主机内存中的数组。该方法在示例 2.42 和 2.43 中标记为 (3) 的行上显示。这实际上是一种非常方便的方法，因为它将内存初始化和传输合并为一条命令。此操作是阻塞的，此操作后的源数组可以重复使用。

```c
cl_int clEnqueueReadBuffer ( cl_command_queue command_queue,
cl_mem buffer, cl_bool blocking_read, size_t offset, size_t size,
void *ptr, cl_uint num_events_in_wait_list, const cl_event
*event_wait_list, cl_event *event);
```

将命令入队，以从缓冲区对象读取到主机内存。

```c
cl_int clEnqueueWriteBuffer ( cl_command_queue command_queue,
cl_mem buffer, cl_bool blocking_write, size_t offset, size_t size,
const void *ptr, cl_uint num_events_in_wait_list, const cl_event
*event_wait_list, cl_event *event);
```

将命令入队，以从主机内存写入缓冲区对象。

```c
cl_int clEnqueueCopyBuffer ( cl_command_queue command_queue,
cl_mem src_buffer, cl_mem dst_buffer, size_t src_offset,
size_t dst_offset, size_t cb, cl_uint num_events_in_wait_list,
const cl_event *event_wait_list, cl_event *event );
```

入队一条命令，以从一个缓冲区对象复制到另一个缓冲区对象。

```cpp
cl_int cl::CommandQueue::enqueueReadBuffer ( const Buffer& buffer,
cl_bool blocking_read, ::size_t offset, ::size_t size, const void * ptr,
const vector_class<Event>* events = NULL, Event *event = NULL );
```

此方法入队一条命令，以从缓冲区对象读取到主机内存。

```cpp
cl_int cl::CommandQueue::enqueueWriteBuffer ( const Buffer& buffer,
cl_bool blocking_write, ::size_t offset, ::size_t size, const void * ptr,
const vector_class<Event>* events = NULL, Event *event = NULL );
```

此方法入队一条命令，以从主机内存写入缓冲区对象。

```cpp
cl_int cl::CommandQueue::enqueueCopyBuffer (
    const Buffer & dst, ::size_t src_offset,
    ::size_t dst_offset, ::size_t size,
    const vector_class<Event> * events = NULL,
    Event * event = NULL );
```

此方法入队一条命令，以复制由 src 标识的缓冲区对象到由 dst 标识的另一个缓冲区对象。与 command-queue、src 和 dst 关联的 OpenCL 上下文必须相同。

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

清单 2.44：内存传输。基本操作 – C 代码。

传输数据的另一种方法是使用用于 C 编程语言的函数 clEnqueueWriteBuffer、clEnqueueReadBuffer、clEnqueueCopyBuffer。C++ 包装器提供的方法是 cl::CommandQueue::enqueueReadBuffer 和 cl::CommandQueue::enqueueWriteBuffer，用于在主机内存和设备内存之间复制数据，以及 cl::CommandQueue::enqueueCopyBuffer，用于在不同缓冲区之间复制数据。示例用法显示在清单 2.44 和 2.45 中。这些操作在清单 2.42 和 2.43 的代码分配的内存缓冲区上执行。此片段的执行在图 2.16 中描绘。请注意，操作 (2) 仅复制内存缓冲区的一部分 – 从 in_host_buffer_dev 的开头复制三个 float 值到 new_buffer_dev 的最后 3 个 float 值。

CL_TRUE 参数表示这些函数将阻塞，直到数据传输完成。可以异步使用它们，但对于此示例来说没有必要。同步内存传输也可用作同步点，因此可以省略 flush 或 finish 函数。

## 2.11. 编程和调用内核

OpenCL 编程语言基于 C99 标准（参见 [15]）。它包含原始语言的大部分标准特性，但特定于异构计算环境的元素除外。指针类型的使用受到限制。无法获取函数地址，并且某些类型略有不同；例如，有向量类型，且 double 类型是可选的。OpenCL 特定特性将在必要时在文本中描述。

```
// (1)
queue.enqueueWriteBuffer(in_host_buffer_dev, CL_TRUE, 0,
    sizeof(cl_float) * 4, example_array);
// (2)
queue.enqueueCopyBuffer(in_host_buffer_dev, new_buffer_dev,
    sizeof(cl_float), 0, sizeof(cl_float) * 3);
// (3)
queue.enqueueReadBuffer(new_buffer_dev, CL_TRUE, 0,
    sizeof(cl_float) * 4, example_ret_arr);
```

清单 2.45：内存传输。基本操作 – C++ 代码。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_93_0.png)

图 2.16：清单 2.44 和 2.45 中执行的内存传输的图形描述。

OpenCL 程序由多个内核和辅助函数组成。内核可以从主机代码调用。辅助函数只能从内核中运行。辅助函数允许更好的代码管理，并且使 OpenCL 编程几乎与 C 编程语言相同。

内核一词是指在不同工作项（处理元素）上并行执行的特殊类型函数。每个内核实例在 NDRange 中都有自己的坐标。可以将其想象为同一程序的多个副本并行执行。概述在图 2.17 中描绘。内核在四个工作项中运行。get_global_id 的调用被替换为实际的全局 ID。示例函数只是用 0 到 3 的值填充数组 a[4]。

OpenCL 中的内核扩展了经典的数据并行执行模型。传统的数据并行执行允许在数据的不同部分上执行相同的指令，但不支持分支。每个程序实例都必须遵循相同的执行路径。在 OpenCL 中，情况不再如此。每个内核实例可以通过使用 if 和其他条件语句以不同的方式执行。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_94_0.png)

图 2.17：内核执行概述。

内核和内核对象定义如下：

**内核**

内核是在程序中声明并在 OpenCL 设备上执行的函数。内核由应用于程序中定义的任何函数的 **\_\_kernel** 或 **kernel** 限定符标识。[10]

**内核对象**

内核对象封装了程序中声明的特定内核函数以及执行该内核函数时要使用的参数值。[10]

### 2.11.1. OpenCL 程序的加载和编译

完整配置文件的 OpenCL 库必须包含一个编译器。此编译器由主机程序调用。在内核可以执行之前，必须执行三个操作：

- 1. 将程序二进制文件或源代码加载到内存中
- 2. 构建程序
- 3. 创建内核对象

应用程序可以决定为哪些设备构建程序。源代码格式是作为参数传递给 OpenCL API 的文本字符串。二进制表示取决于实现。一些供应商使用可执行程序表示，其他一些供应商使用汇编语言表示二进制程序。在使用任何内核之前，必须先编译程序。OpenCL 标准将程序和程序对象定义如下：

**程序**

OpenCL 程序由一组内核组成。程序还可以包含内核函数调用的辅助函数和常量数据 [10]。

### 程序对象

程序对象封装了以下信息：
- 对关联上下文的引用。
- 程序源代码或二进制文件。
- 最近成功构建的程序可执行文件、构建该程序可执行文件的设备列表、使用的构建选项和构建日志。
- 当前附加的内核对象数量 [10]。

### 将程序加载到内存中

从源代码加载 OpenCL 程序的示例可以在清单 2.46 和 2.47 中看到。在两个版本中，源代码都从名为 *fname* 的文件加载。整个文件被加载到内存中。此代码甚至允许处理非常大的文件，因为它动态分配内存。由于语言特性，C++ 版本更加紧凑。

```c
cl_program clCreateProgramWithSource ( cl_context context, cl_uint count,
const char **strings, const size_t *lengths, cl_int *errcode_ret );
```

为上下文创建程序对象，并将 strings 数组中指定的文本字符串的源代码加载到程序对象中。

```cpp
cl::Program::Program ( const Context& context, const Sources& sources,
cl_int *err = NULL );
```

此构造函数为上下文创建 OpenCL 程序对象，并将向量 sources 中每个元素指定的文本字符串的源代码加载到程序对象中。

在清单 2.46 中可见的 C 版本示例中，程序对象是使用函数 clCreateProgramWithSource 创建的。程序在给定的上下文中创建。OpenCL 程序源代码可以位于多个内存区域中。这是由第三个参数（这里是 appsource）允许的，即指向字符串缓冲区的指针数组。第二个参数（这里是 1）传递程序片段的数量。在示例中，只有一个指向字符数组的指针，因为此代码仅加载一个字符串数组。第四个参数是 size_t 值的数组，用于确定相应字符串缓冲区的大小。最后一个参数是错误代码。

C++ 实现（清单 2.47）也将整个文件读入内存缓冲区，但这次大小和字符串被存储到向量中并插入到 sources 对象中；sources 的 OpenCL 数据类型是 cl::Program::Sources。程序由接受上下文和 sources 的构造函数 cl::Program 创建。它还生成程序对象，该对象尚不包含任何可执行的内核。有关加载二进制程序表示，请参阅第 2.12.3 节。

