

```cpp
void initialize() {
std::vector < cl::Platform > platforms;
cl::Platform::get(&platforms);
cl_context_properties cps [3] =
{ CL_CONTEXT_PLATFORM, (cl_context_properties) (platforms [0])(), 0 };
context = cl::Context(CL_DEVICE_TYPE_ALL, cps);
program = createProgram(context, "saxpy.cl");
saxpy_k = cl::Kernel(program, "saxpy");
queue = cl::CommandQueue(context, context.getInfo<CL_CONTEXT_DEVICES > () [0]);
}
```

清单 2.105：封装所有初始化步骤的函数

```cpp
void release() {
}
```

清单 2.106：资源释放 – 在 C++ 中为空

```cpp
void saxpy(cl::Buffer c, const cl::Buffer a, const cl::Buffer x,
const cl::Buffer b,
int size) {
saxpy_k.setArg(0, c);
saxpy_k.setArg(1, a);
saxpy_k.setArg(2, x);
saxpy_k.setArg(3, b);
queue.enqueueNDRangeKernel(saxpy_k, cl::NullRange, cl::NDRange(
size), cl::NullRange);
}
```

清单 2.107：入队（运行）内核

内存传输等操作通过命令队列由设备执行。上下文和设备在 2.3 节和 2.4 节中有更详细的描述。

在 C++ 中，OpenCL 对象的释放在最后一个使用它的函数退出时完成，因此清单 2.106 中的函数为空。它仅保留在此以与 SAXPY 应用程序的 C 版本进行比较。

清单 2.107 展示了内核的执行。该函数使用 cl::Kernel::setArg 方法为内核设置参数。内核使用 cl::CommandQueue::enqueueNDRangeKernel 方法入队。内核的执行在 2.8 节、2.9 节和 2.11 节中有描述。

主函数可见于清单 2.108。该函数首先使用清单 2.105 中所示的 initialize 函数初始化 OpenCL 对象。接下来，它使用清单 2.104 中所示的 loadVector 函数分配和初始化向量。缓冲区 -x_dev、a_dev、b_dev 和 c_dev - 使用构造函数 cl::Buffer 分配。类 cl::Buffer 封装了 cl_mem。存储在

```cpp
int main(int argc, char **argv) {
    initialize();
    size_t size = 32;
    cl_float *a, *b, *c, *x;
    c = new cl_float[size];
    a = LoadVector(size);
    x = LoadVector(1);
    b = LoadVector(size);
    printVector(a, size); printVector(x, 1); printVector(b, size);

    cl::Buffer a_dev, x_dev, b_dev, c_dev;
    a_dev = cl::Buffer(context, CL_MEM_READ_ONLY | CL_MEM_COPY_HOST_PTR,
                       sizeof(cl_float) * size, a);
    b_dev = cl::Buffer(context, CL_MEM_READ_ONLY | CL_MEM_COPY_HOST_PTR,
                       sizeof(cl_float) * size, b);
    c_dev = cl::Buffer(context, CL_MEM_WRITE_ONLY | CL_MEM_COPY_HOST_PTR,
                       sizeof(cl_float) * size, c);
    x_dev = cl::Buffer(context, CL_MEM_READ_ONLY | CL_MEM_COPY_HOST_PTR,
                       sizeof(cl_float), x);
    saxpy(c_dev, a_dev, x_dev, b_dev, size);

    queue.enqueueReadBuffer(c_dev, CL_TRUE, 0, sizeof(cl_float) * size, c);
    printVector(c, size);

    delete a; delete b; delete c; delete x;

    release();
    return EXIT_SUCCESS;
}
```

清单 2.108：主函数

OpenCL 缓冲区使用来自数组（向量）a、b、c 和 x 的数据进行初始化。有关 OpenCL 内存的详细信息，请参阅 2.10 节。

实际计算使用清单 2.107 中的 saxpy 函数执行。然后使用命令队列方法 cl::CommandQueue::enqueueReadBuffer 获取数据，该方法将数据从缓冲区下载到主机内存。然后使用 printVector 函数打印结果。最后一步是释放内存并释放资源。

## 2.15. 将普通 C 程序逐步转换为 OpenCL

本节将讨论如何将简单的顺序程序转换为使用 OpenCL 技术。该示例基于标准 SAXPY，因为这是最广泛使用的操作之一，并且足够复杂以供演示。在本节中，将仅使用 C 编程语言。

```cpp
1 #include <stdio.h>
2 #include <stdlib.h>
3 
4 void saxpy(float *a, float *x, float *y, int n) {
5     int i;
6     for (i = 0; i < n; i++)
7         y[i] = a * x[i] + y[i];
8 }
9 
10 void initializeData(float *a, float *x, float *y, int n) {
11     // some initialization code goes here
12 }
13 
14 // printResults(float *x, int n) {
15 //     output results
16 // }
17 
18 int main() {
19     float *x, *y;     // vectors
20     float a;          // scalar
21     int n;
22     n = 512;
23     x = (float*)malloc(sizeof(float) * n);
24     y = (float*)malloc(sizeof(float) * n);
25     z = (float*)malloc(sizeof(float) * n);
26     initializeData(a, x, y, n);
27 
28     saxpy(z, a, x, y, n);
29     printResults(z, n);
30     return EXIT_SUCCESS;
31 }
```

清单 2.109：简单的顺序 SAXPY 程序。

### 2.15.1. 顺序版本

SAXPY 示例的顺序版本可见于清单 2.109。该示例初始化三个大小为 512 的向量和一个标量。它使用某个数据初始化函数，对于示例目的来说并非必需（例如，它可以从文件加载数据）。所有计算都在 saxpy 函数中完成。

有一个循环迭代次数与向量大小相同。每次迭代都与之前的迭代独立；这为并行化这段代码提供了绝佳机会。必须创建适当的内核函数，以及所有初始化代码。

### 2.15.2. OpenCL 初始化

首先，必须包含 OpenCL 头文件。主机代码的这部分可见于清单 2.110。

变量类型也应更改为 OpenCL 类型。这样做是因为在某些系统上，主机内存中存储的数据格式可能与 OpenCL 使用的格式不同。在 x86 机器上，OpenCL 类型

```cpp
#if defined(__APPLE__) || defined(__MACOSX)
#include <OpenCL/cl.h>
#else
#include <CL/cl.h>
#endif
```

清单 2.110：OpenCL 头文件。

```cpp
cl_float x, y, z; // vectors
cl_float a; // scalar
cl_int n; // vector size
```

清单 2.111：变量类型。

通常与主机 CPU 上的相同。此操作的结果可见于清单 2.111。

下一件重要的事情是创建保存最重要 OpenCL 对象的全局变量。执行此操作的代码可见于清单 2.112。

```cpp
cl_int ret; // this variable is for storing error codes
cl_context context; // computation context
cl_command_queue queue; // command queue
```

清单 2.112：全局变量。

第一个，`ret`，通常被低估。它将用于检查调用的 API 调用的状态码。始终检查它是一种良好做法——或者至少在可能发生意外情况时每次都要检查。这将允许在开发的每个阶段发现错误，并排除由硬件触发且没有足够资源完成某些任务的情况。在示例中，退出码有时会被省略，但这是为了保持清晰易懂。

变量 `context` 用于保存计算上下文。OpenCL 的此元素在 2.5 节中有更详细的描述。

下一个，`queue`，保存命令队列。在此计算上下文中只会创建一个命令队列。此对象也在 2.8 节中有详细描述。清单 2.113 中的代码显示了上下文和命令队列的初始化。

在 OpenCL 标准的开发版本中，这些步骤可以省略；但最终版本不允许实现猜测要选择哪个平台。在当前版本中，有必要获取可用 OpenCL 平台的列表。函数 `clGetPlatformIDs` 获取它们的列表。此示例只需要一个。

下一步是准备 `context_properties`。此数组指定上下文属性名称及其对应所需值的列表。每个属性名称后立即跟随相应的所需值，列表以 0 结尾。这是选择平台所必需的。

