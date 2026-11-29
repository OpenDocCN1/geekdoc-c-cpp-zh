
主程序可见清单 A.4。它设计得与清单 A.1 中展示的带有 SAXPY 示例的 CUDA Runtime API 程序相似。相应的章节易于对比。

```
1 #include <stdio.h>
2 #include <string.h>
3 #include <cuda.h>
4
5 // fill vectors with some usable values
6 void initializeHostData(float* a, float *x, float *y, int n) {
7   *a = 1.0f; // for example:
8   for (int i = 0; i < n; i++) x[i] = y[i] = (float)i; // 0.0, 1.0, 2.0, 3.0,...
9   }
10
11 // print results to stdout
12 void printResults(float *x, int n){
13   for (int i = 0; i < n; i++) printf("%8.3f", x[i]);
14   printf("\n");
15   }
16
17 // Host code
18 int main(int argc, char** argv){
19   float *hostX, *hostY, *hostZ; // host-allocated vectors
20   float a; // scalar variable on host
21   int n; // vector size
22
23   int mem; // memory size in bytes
24
25   CUdevice cuDevice; // device to use
26   CUcontext cuContext; // context for run
27   CUmodule cuModule; // module to load
28   CUfunction saxpy; // our kernel function
29
30   CUdeviceptr devX; // vectors allocated on GPU
31   CUdeviceptr devY; // in simpler RuntimeAPI
32   CUdeviceptr devZ; // they were just floats
33
34   n = 8; // 8 elements in each vector
35   mem = sizeof(float) * n; // each could take 32 or 64 bytes
36   // ...depending of architecture
37   cuInit(0);
38
39   // pick up device (default 0)
40   cuDeviceGet(&cuDevice, 0);
41
42   // Create context
43   cuCtxCreate(&cuContext, 0, cuDevice);
44   cuModuleLoad(&cuModule, "saxpy.cubin");
45
46   // Get function handle from module
47   cuModuleGetFunction(&saxpy, cuModule, "saxpy");
48
49   // Allocate input vectors hostX and hostY in host memory
50   hostX = (float*)malloc(mem);
51   hostY = (float*)malloc(mem);
52   hostZ = (float*)malloc(mem);
53   initializeHostData(&a, hostX, hostY, n);
54
55   // Allocate vectors in device memory
56   cuMemAlloc(&devX, mem);
57   cuMemAlloc(&devY, mem);
58   cuMemAlloc(&devZ, mem);
59
60   // Copy vectors from host memory to device memory
61   cuMemcpyHtoD(devX, hostX, mem);
62   cuMemcpyHtoD(devY, hostY, mem);
63
64   // Launch the CUDA kernel
65   void *args[] = { &devZ, &a, &devX, &devY, &n };
66   cuLaunchKernel(saxpy, 2, 1, 1, 8, 1, 1, 1, 0, NULL, args, NULL);
67
68   // copy results back to host from device and print
69   cuMemcpyDtoH(hostZ, devZ, mem);
70   printResults(hostZ, n);
71
72   //release allocated memory
73   cuMemFree(devX); cuMemFree(devY); cuMemFree(devZ);
74   free(hostX); free(hostY); free(hostZ);
75
76   // release device context
77   cuCtxDetach(cuContext);
78
79   return 0;
80 }
```

清单 A.4：SAXPY CUDA 驱动 API 示例。

CUDA 驱动 API 总体上与相应的 OpenCL API 非常相似，只有函数、变量和常量名称略有不同。尽管如此，这种相似性源于底层硬件，这正是这两个 API 展示其紧密关系的地方。清单 A.4 中给出的程序只是 CUDA 驱动 API 最精简、最基本的版本，它与第 2.14.2 节中展示的 OpenCL 程序几乎一样。本程序的一些重要部分将在下面进行说明。

```
1 CUdevice cuDevice;
2 CUcontext cuContext;
3 CUmodule cuModule;
4 CUfunction saxpy;
5 CUdeviceptr devX;
```

设备编号 cuDevice 与 int 类型兼容。默认值设置为 0。第 2 行和第 3 行中的后续变量 cuContext 和 cuModule 用于存储设备上下文以及从 CUBIN 对象加载的模块。第 4 行中的 SAXPY 函数（saxpy）是内核。存储在设备上的数据可通过 CUdeviceptr 类型访问。

```
1 cuInit(0);
2 cuDeviceGet(&cuDevice, 0);
3 cuCtxCreate(&cuContext, 0, cuDevice);
4 cuModuleLoad(&cuModule, "saxpy.cubin");
5 cuModuleGetFunction(&saxpy, cuModule, "saxpy");
```

程序的开头是一些初始化例程。首先，初始化 Driver API（第 1 行）。在调用任何其他 API 函数之前，必须调用 **cuInit** 函数，否则将返回错误 CUDA_ERROR_NOT_INITIALIZED。在 4.0 版本中，flags 必须设置为 0。然后，通过 **cuDeviceGet** 函数选择合适的设备（第 2 行）。可以通过调用 **cuDeviceGetCount** 函数（此处未显示）获取设备总数，列表中的第一个设备索引为 0。还有其他函数可用——例如，获取设备名称（**cuDeviceGetName**）或获取其属性（**cuDeviceGetProperties**）。在第 3 行，为设备创建上下文（**cuCtxCreate**）。此函数不仅创建上下文，还将其绑定到当前调用线程。**cuCtxCreate** 函数的第二个参数是 flags，此处设置为默认值 0。最后一个参数就是前一行中选择的设备。第 4 行是 **cuModuleLoad** 函数。它将编译后的模块加载到当前上下文中。第一个参数是持有已加载模块的结构，第二个参数是包含文件名的字符串。此函数加载的文件必须是 PTX、_cubin_ 或 _fatbin_ 文件（所有这些都可以从最新版本的 nvcc 编译器获得）。在第 5 行，获取 SAXPY 函数句柄并将其放入 _saxpy_ 指针中。如果模块中不存在这样的函数，则返回 CUDA_ERROR_NOT_FOUND。

```
1 hostX = (float*)malloc(mem);
2 initializeHostData(&a, hostX, hostY, n);
3 cuMemAlloc(&devX, mem);
4 cuMemcpyHtoD(devX, hostX, mem);
```

程序的下一步是准备计算数据。这通常是这样完成的：首先分配数据；然后，用一些合理的值对其进行初始化。此过程通常由经典内存分配函数和手动初始化实现。设备上的内存分配由 **cuMemAlloc(ptr, mem)** 函数执行，它分配 **mem** 字节并将 **ptr** 指针设置到分配的区域。**cuMemcpyHtoD** 函数将由 **devX** 指针指向的位于主机内存中的数据复制到由 **devX** 指针指向的位于设备上的内存中。复制过程是同步的。

```
void *args[] = { &devZ, &a, &devX, &devY, &n };
cuLaunchKernel(saxpy, 2, 1, 1, 8, 1, 1, 0, NULL, args, NULL);
```

启动分两步完成。首先，必须传递给内核函数的启动参数存储在一个线性数组中。其中一些是远程指针，因为它们作为地址放入数组。其次，通过 **cuLaunchKernel** 函数间接启动内核。这种内核启动方式不需要任何特殊语法，可以由常规 gcc 编译器编译。启动配置直接作为参数传递给函数，同时还包括内核函数的指针和内核参数数组。cuLaunchKernel 的完整参数列表定义如下：

```cpp
CUresult cuLaunchKernel(
CUfunction f,
unsigned int gridDimX, unsigned int gridDimY, unsigned int gridDimZ,
unsigned int blockDimX, unsigned int blockDimY, unsigned int blockDimZ,
unsigned int sharedMemBytes,
CUstream hStream,
void **kernelParams,
void **extra
);
```

这里，f 就是 SAXPY 函数，名为 saxpy，从 cubin 文件加载。第 3 行的参数表示计算的网格大小。第 4 行包含 XYZ 方向的块维度。网格和块大小分别由块数和线程数表示。下一个参数是 sharedMemBytes 变量，它表示网格中每个块可用的动态共享内存大小。hStream 是流标识符。传递给内核的所有参数都收集在 kernelParams 中。这些参数的数量不必指定，因为它从内核定义中已知。传递参数给内核的另一种方法是使用 extra 参数。这只是一个缓冲区，其中所有参数由常量定义并通过指针给出，如下示例所示：

```cpp
size_t argBufferSize;
char argBuffer[256];
// populate argBuffer and argBufferSize
void *config[] = {
CU_LAUNCH_PARAM_BUFFER_POINTER, argBuffer,
CU_LAUNCH_PARAM_BUFFER_SIZE, &argBufferSize,
CU_LAUNCH_PARAM_END
};
status = cuLaunchKernel(f, gx, gy, gz, bx, by, bz, sh, s, NULL, config);
```

在此示例中，config 数组包含一系列键及其后跟的值。键是预定义常量，将在下面说明。值只是整数变量或数据指针。列表必须以 CU_LAUNCH_PARAM_END 结束。前面的常量定义数据大小（CU_LAUNCH_PARAM_BUFFER_POINTER）或数据指针（CU_LAUNCH_PARAM_BUFFER_SIZE）。最后，当计算完成后，数据必须复制回主机内存：

```cpp
cuMemcpyDtoH(hostZ, devZ, mem);
```

向量 devZ 在设备上分配并包含新计算的数据。数据被复制到主机上 hostZ 指向的内存中。
