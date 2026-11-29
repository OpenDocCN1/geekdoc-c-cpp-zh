

```export CPU_MAX_COMPUTE_UNITS = 1
```

## 清单 3.20：设置 AMD OpenCL 实现使用的线程数

在这些准备工作完成后，使用 OpenCL 的应用程序可以像其他任何应用程序一样在 GDB 中启动。一个重要的区别是，内核在被编译之前对 GDB 不可见。这个问题很容易解决，只需为在内核编译后执行的某条指令设置断点即可。一个不错的选择是函数 **clEnqueueNDRangeKernel**。要在此函数上设置断点，可以使用 GDB 的命令 `b` 或 `break`。然后，当应用程序启动时，GDB 将在 `clEnqueueNDRangeKernel` 函数处中断执行，从而可以进行真正的 OpenCL 代码调试。

内核函数名称的构造方式如下：如果内核的名称是 `dbg_add`，则该内核的函数名为 `__OpenCL_dbg_add`。然后，在内核函数内部设置断点是通过命令 `b` 完成的。该命令接受函数名并在其上设置断点。可在清单 3.21 中看到从 GDB 调用的以这种方式设置断点的示例命令。

```
b __OpenCL_dbg_add
```

## 清单 3.21：在内核 dbg_add 上设置断点的命令

有一个有用的 GDB 命令可显示与某个正则表达式匹配的函数列表。它是 **info functions**。要显示可用内核的列表，可以使用清单 3.22 中所示的 GDB 命令。

```
info functions __OpenCL
```

## 清单 3.22：获取与给定正则表达式匹配的函数列表

掌握这些知识后，就可以使用 GDB 来调试 OpenCL 应用程序。示例会话显示在清单 3.23、3.24、3.25 和 3.26 中。前两行用于设置 OpenCL 实现与 GDB 正常协作所需的环境变量。

```
$ export CPU_MAX_COMPUTE_UNITS=1
$ export AMD_OCL_BUILD_OPTIONS_APPEND="-g -O0"
$ gdb ./dbg-std
GNU gdb (Ubuntu 7.2-1ubuntu11) 7.2
Copyright (C) 2010 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
...
```

## 清单 3.23：GDB 与 OpenCL 应用程序的示例会话 – 设置环境并加载应用程序

调试器示例会话的第二部分显示在清单 3.24 中。它展示了如何为入队内核执行的函数设置断点。

```
Reading symbols from (...)/gdb/dbg-std...done.
(gdb) info functions __OpenCL
All functions matching regular expression "__OpenCL":
(gdb) b clEnqueueNDRangeKernel
Breakpoint 1 at 0x8049c69
```

## 清单 3.24：GDB 与 OpenCL 应用程序的示例会话 – 设置第一个断点

清单 3.25 展示了如何在调试器环境中运行应用程序以及如何获取内核名称。请注意，显示内核的调试器命令有两次调用——第一次未能找到任何符号，而第二次成功。这是因为第二个命令是在 clEnqueueNDRangeKernel 上的断点之后发出的。请注意，在入队时，内核必须已经编译并可供调试器使用。

```
(gdb) run
Starting program: (...)/gdb/dbg-std
[Thread debugging using libthread_db enabled]
Device 0
CL_DEVICE_NAME: AMD Phenom(tm) II X2 550 Processor
CL_DEVICE_VENDOR: AuthenticAMD
[New Thread 0xb41ab70 (LWP 15563)]
[New Thread 0xb416b70 (LWP 15564)]
Breakpoint 1, 0xb7fc59c0 in clEnqueueNDRangeKernel () from (...)/libOpenCL.so.1
(gdb) info functions __OpenCL
All functions matching regular expression "__OpenCL":
File OCLoSRoBo.cl:
void __OpenCL_dbg_add_kernel(float *, float *);
Non-debugging symbols:
0xb7d11350 __OpenCL_dbg_add_kernel_plt
0xb7d11430 __OpenCL_dbg_add_stub
(gdb) b __OpenCL_dbg_add_kernel
Breakpoint 2 at 0x407d13d3: file OCLoSRoBo.cl, line 4.
```

## 清单 3.25：GDB 与 OpenCL 应用程序的示例会话 – 运行应用程序并列出内核

示例会话的最后一部分可见于清单 3.26，它展示了在内核上的中断。第一个中断发生在索引为 (0,0) 的内核实例上。下一个中断发生在索引为 (0, 1) 的工作项上。检查当前分析的工作项的坐标是个好习惯，尤其是在屏障之后。

```
(gdb) c
Continuing.
[Switching to Thread 0xb416db70 (LWP 15564)]

Breakpoint 2, __OpenCL_dbg_add_kernel (B=0x80b5b000, A=0x80558000) at OClEeRoDo.cl:4
4 uint i = get_global_id(0);
(gdb) p get_global_id(0)
$1 = 0
(gdb) p get_global_id(1)
$2 = 0
(gdb) c
Continuing.

Breakpoint 2, __OpenCL_dbg_add_kernel (B=0x80b5b000, A=0x80558000) at OClEeRoDo.cl:4
4 uint i = get_global_id(0);
(gdb) p get_global_id(0)
$1 = 1
(gdb) p get_global_id(1)
$2 = 0
(gdb)
```

## 清单 3.26：GDB 与 OpenCL 应用程序的示例会话 – 在第一个和第二个内核实例上中断

如果需要在某个特定工作项上设置断点，可以使用清单 3.27 中所示的命令，其中第一个参数可以是行号，或包括内核函数在内的函数名，N 是维度号，可以是 0、1 或 2。请注意，也可以在所示位置放置更复杂的条件表达式。

```
b function if (get_global_id(N) == ID)
```

## 清单 3.27：在特定工作项 ID 上设置断点

该方法的示例用法显示在清单 3.28 中。请注意，从二维 NDRange 中只选择了一个特定内核。然后显示矩阵中的数据。

```
(gdb) run
Starting program: /(...)/gdb/dbg-std
[Thread debugging using libthread_db enabled]
Device 0
CL_DEVICE_NAME: AMD Phenom(tm) II X2 550 Processor
CL_DEVICE_VENDOR: AuthenticAMD
[New Thread 0xb41aeb70 (LWP 5542)]
[New Thread 0xb41b6db70 (LWP 5543)]

Breakpoint 1, 0xb76c59e0 in clEnqueueNDRangeKernel () from /(...)/libOpenCL.so.1
(gdb) b __OpenCL_dbg_add_kernel if ((get_global_id(0)==3) && (get_global_id(1)==2))
Breakpoint 2 at 0xb7d113ab: file OClEeRoDo.cl, line 4.
(gdb) c
Continuing.
Breakpoint 2, __OpenCL_dbg_add_kernel (B=0x8477000, A=0x8277a000) at 0ClpuYQII.cl:4
4 uint i = get_global_id(0);
(gdb) step
5 uint j = get_global_id(1);
(gdb)
6 uint w = get_global_size(0);
(gdb)
7 uint h = get_global_size(1);
(gdb)
8 B[i*w+j] = B[i*w+j] + A[i*w+j];
(gdb) printf "[%d,%d] %f != %f != %f\n", i, j, B[i*w+j], B[i*w+j], A[i*w+j]
[3,2] 0.000000 = 0.000000 + 2.000000
```

## 清单 3.28：在特定内核实例上使用中断并显示私有项和全局内存中的数据

## 3.3. 性能与双精度

OpenCL 标准的开发旨在让程序员使用统一的方法访问高度并行且多样的硬件。这应该使应用程序能够在更短的时间内计算复杂问题。本节介绍了有关 OpenCL 应用程序性能的一些问题。

### 3.3.1. 浮点运算

OpenCL 标准支持 float，即符合 IEEE 754 标准的 32 位浮点类型，以及 half，即符合 IEEE 754-2008 标准的 16 位浮点类型。double 在标准中不受支持，但作为扩展受支持。如果启用，则该类型符合 IEEE-754 双精度存储格式。有关此标准的更多信息，请参阅 [16] 和 [17]。

请注意，OpenCL 标准始终支持 float 类型。这是单精度浮点类型。早期支持 OpenCL 的硬件无法计算更高精度的浮点数，因此基础标准也不要求更高分辨率的浮点类型。double 类型可以通过启用官方扩展之一 – cl_khr_fp64 来使用。目前大多数可用硬件都支持此扩展。

在 OpenCL 设备上执行的算术操作不会产生异常。主机程序的责任是检查返回的值是否正确并报告错误。例如，整数类型的除以零不会导致异常，但会产生未指定的值；对浮点类型应用相同操作将根据 IEEE-754 标准产生无穷大或 NaN。会引发异常的浮点运算结果必须与 IEEE 标准中定义的结果匹配。OpenCL 中缺乏异常机制是因为当前硬件缺乏实现此功能的有效方法。当然，有些 OpenCL 平台可能通过扩展机制支持算术异常，但它

