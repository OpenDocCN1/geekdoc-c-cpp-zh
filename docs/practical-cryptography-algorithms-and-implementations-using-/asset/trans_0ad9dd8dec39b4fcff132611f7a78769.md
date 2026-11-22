

### 13.3.2 OpenCL 内存模型

OpenCL 提供了一个显式的内存层次结构模型。如图 13.1 所示，该内存模型分布在主机和计算设备之间，允许我们访问不同的地址空间。设备的全局内存在所有工作项之间共享，无论其所属的工作组如何，而主机只能使用 OpenCL API 读取和写入设备内存空间。每个工作组都关联一个局部内存，OpenCL 运行时尽可能将其映射到片上内存，从而实现比全局内存更好的访问延迟。同一工作组内的工作项之间的通信可以使用与该工作组关联的局部内存来执行共享内存数据传输。属于不同工作组的工作项必须通过全局内存进行通信。

同一工作组内的工作项对局部内存的并发访问可以通过显式屏障同步原语进行同步。除了局部内存和全局内存之外，OpenCL 编程模型允许每个工作项共享一个常量内存（无论其所属的工作组如何），并使用私有内存进行其独占的数据操作。

![](img/648975ece79a6ebc960543c56941acb9_279_0.png)

图 13.1 OpenCL 内存层次结构模型概览。

| | GLOBAL | CONSTANT | LOCAL | PRIVATE |
|---|---|---|---|---|
| 主机分配 | 动态 | 动态 | 动态 | 无 |
| 设备分配 | 无 | 静态 | 静态 | 静态 |
| 主机访问 | 读/写 | 读/写 | 无 | 无 |
| 设备访问 | 读/写 | 只读 | 读/写 | 读/写 |

关键字 __global、__local、__constant 和 __private 用作限定符，以指定指针或变量引用的地址空间。

表 13.1 汇总了主机和计算设备对四个 OpenCL 内存地址空间的分配和访问能力。值得注意的是，设备上不支持动态内存分配和递归。内核只能声明和使用自动变量，而主机代码部分负责管理所有动态分配的数据。

### 13.3.3 第一个 OpenCL 示例

为初步介绍 OpenCL 编程，我们将使用一个简单的程序，该程序计算前 n 个自然数的平方（其中 n 是程序的一个参数）。此计算将是并行的，在不同的工作项中计算每个平方，并将工作项收集为每组八个的工作组。为此，主机使用一个 OpenCL-C 内核来计算整数数组中每个元素的平方。

此简单示例的代码以以下包含指令和定义开始：

```
#define __CL_ENABLE_EXCEPTIONS 1
#include <vector>
#include <iostream>
#include <sstream>
#include <string>
#include <CL/cl.hpp>
using namespace cl;
```

我们包含了 C++ 标准库中的多个头文件，这些头文件将在主机代码中使用。__CL_ENABLE_EXCEPTIONS 的定义选择使用 C++ 异常而非 C 风格状态变量进行错误处理。头文件 CL/cl.hpp 提供了 OpenCL API 的 C++ 绑定，这些绑定收集在命名空间 cl 中。

示例程序的 OpenCL 内核作为常量字符串包含在主机程序中：

```
static const std::string source = "\
kernel void square(global int *output, \
global int *input) \
unsigned int i = get_global_id(0); \
output[i] = input[i] * input[i]; \
)";
```

这是一个极其简单的内核，但它展示了任何 OpenCL-C 内核的三个基本元素：kernel 关键字、地址空间以及工作项标识内置函数 get_global_id。kernel（或 __kernel）关键字引入 OpenCL-C 程序中的所有入口点，即可以从主机调用的函数。

可以在 OpenCL-C 代码中定义非内核函数，用作辅助函数。内核函数 square 的参数是两个分配在全局内存中的数组。get_global_id 内置函数将每个工作项映射到工作项空间中的一个索引。由于工作空间是多维的，get_global_id 接受一个参数，即要获取的工作项索引的维度索引。在此示例中，内核代码期望工作项空间是一维的；因此，读取的索引的唯一元素是第一个维度（由 0 参数指示）。主机代码是一个标准的 C++ 程序，它解析第一个命令行参数以获取要计算的整数数量 n，随后将其存储在变量 size 中。

```
int main(int argc, char *argv[]) {
unsigned int size;
try {
std::istringstream arg(argv[1]);
arg >> size;
} catch (...) {
std::cout << "Missing or incorrect argument";
std::cout << std::endl;
return 1;
}
```

在 size 初始化之后，它反过来可用于初始化用于保存计算输入和输出值的向量：

```
std::vector<cl_int> array_in(size);
std::vector<cl_int> array_out(size);
for(int i = 0; i<size; i++) array_in[i] = i;
for(auto &n : array_in) std::cout << n << " ";
std::cout << std::endl;
```

现在，我们需要设置 OpenCL 计算平台。以下样板代码使用 OpenCL 运行时的内省功能执行所有必要操作：

```
try {
std::vector<Platform> platforms;
std::vector<Device> devices;
Platform::get(platforms);
platforms[0].getDevices(CL_DEVICE_TYPE_CPU, &devices);
Context ctx(devices);
CommandQueue cmdQ(ctx, devices[0], 0);
```

具体来说，调用 Platform::get 方法会产生所有可用的 OpenCL 平台，即来自不同供应商的不同运行时。对于此简单示例，我们将仅使用第一个可用平台，并获取设备列表（即实际的 OpenCL 启用硬件设备）。

然后我们为其创建一个 Context 和一个 CommandQueue。Context 提供构建 OpenCL-C 内核所需的所有必要信息，而 CommandQueue 将用于实际与设备交互。首先，我们需要分配用于内核执行的内存缓冲区，以及用于在主机和设备之间双向通信数据的缓冲区：

```
const int in_flags = CL_MEM_READ_ONLY |
CL_MEM_COPY_HOST_PTR;
const int out_flags = CL_MEM_WRITE_ONLY |
CL_MEM_USE_HOST_PTR;
Buffer in(ctx, in_flags, size*sizeof(cl_int), &array_in.at(0));
Buffer out(ctx, out_flags, size*sizeof(cl_int), &array_out.at(0));
```

`in` 缓冲区将用 array_in 中的数据副本进行初始化，并在设备端只读。`out` 缓冲区将映射到主机内存，因为内核生成的数据需要复制回主机。现在，我们需要构建 OpenCL-C 程序并选择主机入口点：

```
Program program(ctx, source, true);
Kernel kernel(program, "square");
```

Program 构造函数的最后一个参数指定必须编译和链接程序。Kernel 构造函数按名称选择入口点。然后我们需要设置内核参数之间的匹配：

```
kernel.setArg<Buffer>(0, out);
kernel.setArg<Buffer>(1, in);
```

在主机端，内核参数是按位置而非按其自身名称来标识的。最后，我们调用内核，向 OpenCL 运行时提供所需工作项空间的几何形状：

```
NDRange global_range(size);
NDRange local_range(8);
cmdQ.enqueueNDRangeKernel(kernel, NullRange,
global_range, local_range);
```

两个 NDRange 变量分别指示工作项空间（可能具有多个维度，尽管此处仅使用一个）和工作组大小。enqueueNDRangeKernel 调用的第二个参数指定工作项空间的原点设置为 0（即，第一个工作项的 get_global_id(0) 值为 0）。OpenCL 内核的执行本质上是异步的。由于此处我们不需要在主机端执行其他任务，可以显式等待完成：

```
cmdQ.finish();
} catch (Error error) {
```

