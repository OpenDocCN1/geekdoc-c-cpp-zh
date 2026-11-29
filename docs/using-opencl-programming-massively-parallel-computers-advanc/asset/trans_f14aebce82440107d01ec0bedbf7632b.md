

## 平台

由 OpenCL 框架管理的主机加上一组设备，允许应用程序共享资源并在平台上的设备上执行内核 [10]。

实际上，平台是某个供应商对 OpenCL 标准的实现。OpenCL 允许单个主机上共存多个平台。单个主机上多个平台的概览示意图如图 2.5 所示。

要获取可用平台列表，主机程序必须执行 clGetPlatformIDs。示例可见于清单 2.3。该示例获取可用平台列表并显示其数量。请注意，函数 clGetPlatformIDs 被执行了两次。这是因为第一次获取平台数量，第二次获取实际的平台 ID 列表。在某些情况下，更简单的做法是假设平台数量不超过 X 个，并为列表使用静态分配的内存。

`clGetPlatformIDs`

```c
cl_int clGetPlatformIDs ( cl_uint num_entries, cl_platform_id *platforms,
cl_uint *num_platforms);
```

获取可用平台列表。

`clGetPlatformInfo`

```c
cl_int clGetPlatformInfo ( cl_platform_id platform, cl_platform_info
param_name, size_t param_value_size, void *param_value, size_t
*param_value_size_ret);
```

获取 OpenCL 平台的特定信息。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_48_0.png)

图 2.5: 单个主机上的不同平台。

```c
cl_platform_id *platforms;
cl_uint platforms_n;
clGetPlatformIDs(0, NULL, &platforms_n);
platforms = (cl_platform_id *)malloc(sizeof(cl_platform_id) * platforms_n);
clGetPlatformIDs(platforms_n, platforms, &platforms_n);
printf("There are %d platforms.\n\n", platforms_n);
```

清单 2.3: 获取可用平台列表 – C 代码。

```c
char ret[1024];
clGetPlatformInfo(platforms[i], CL_PLATFORM_VENDOR, 1024, ret, NULL);
printf("CL_PLATFORM_VENDOR: %s\n", ret);
clGetPlatformInfo(platforms[i], CL_PLATFORM_NAME, 1024, ret, NULL);
printf("CL_PLATFORM_NAME: %s\n", ret);
clGetPlatformInfo(platforms[i], CL_PLATFORM_VERSION, 1024, ret, NULL);
printf("CL_PLATFORM_VERSION: %s\n", ret);
clGetPlatformInfo(platforms[i], CL_PLATFORM_PROFILE, 1024, ret, NULL);
printf("CL_PLATFORM_PROFILE: %s\n", ret);
clGetPlatformInfo(platforms[i], CL_PLATFORM_EXTENSIONS, 1024, ret, NULL);
printf("CL_PLATFORM_EXTENSIONS: %s\n", ret);
```

清单 2.4: 获取特定 OpenCL 平台的信息。

### 2.3.1. OpenCL 平台属性

OpenCL API 允许用户通过 clGetPlatformInfo API 调用获取每个平台的信息。示例可见于清单 2.4。

示例中使用了静态缓冲区，但对于实际应用程序，应动态分配缓冲区。函数 clGetPlatformInfo 将缓冲区（在示例中名为 ret）填充为指定平台参数对应的值。示例中使用了所有可用的 OpenCL 1.2 参数。最常用的常量是 CL_PLATFORM_VERSION 和 CL_PLATFORM_EXTENSIONS。第一个提供标识给定平台的版本字符串。该字符串的格式必须为：OpenCL<space><major_version>.<minor_version><space><platform-specific information>

对于实现 OpenCL 1.2 标准的平台，<major_version>.<minor_version> 必须为 1.2。当应用程序使用之前版本中不可用的某些 OpenCL 标准功能时，此平台版本非常重要。这种方法允许检查给定应用程序的系统要求是否满足。

第二个平台参数 CL_PLATFORM_EXTENSIONS 允许检查可用的扩展。通常情况是检查平台是否支持双精度计算。扩展列表作为以 null 结尾的字符串返回。也可以列出特定于实现的扩展。

CL_PLATFORM_PROFILE 允许检查实现配置文件。配置文件可以是 FULL_PROFILE 或 EMBEDDED_PROFILE。第一个指示给定平台实现完整的 OpenCL 标准。这不提供任何支持扩展的信息，但保证每个标准功能都可用。第二种配置文件类型用于手持设备或嵌入式系统上可用的小型实现。它必须实现 OpenCL 标准的特定子集。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_50_0.png)

图 2.6: FULL_PROFILE 和 EMBEDDED_PROFILE 之间差异的图形说明。

最显著的区别是，嵌入式配置文件不需要包含 OpenCL 编译器。本书专注于完整配置文件，因为它涵盖了最广泛的应用范围。

### 2.3.2. 平台提供的设备

```c
cl_int clGetDeviceIDs ( cl_platform_id platform, cl_device_type device_type,
cl_uint num_entries, cl_device_id *devices, cl_uint *num_devices );
```

获取平台上可用设备列表。

每个平台包含设备。设备是计算机中实际存在的硬件的表示。获取可用设备列表及其相关信息，如清单 2.5 所示。函数 clGetDeviceIDs 用于获取平台中的设备列表。平台 ID 通过参数 p 传递。值 CL_DEVICE_TYPE_ALL 指示该函数列出所有可用设备。该参数是 cl_device_type 类型的位字段。它还接受以下值之一或其组合：

- CL_DEVICE_TYPE_CPU - 仅列出位于主机中的处理器。对于此类设备，每个内存缓冲区都位于主机内存中。此类设备最适合使用少量工作项且主机与设备之间需要传输大量数据的算法。

```c
int i;
cl_device_id *devices;
cl_uint devices_n;
clGetDeviceIDs(p1, CL_DEVICE_TYPE_ALL, 0, NULL, &devices_n);
cl_uint ret_st;
devices = (cl_device_id *)malloc(sizeof(cl_device_id) * devices_n);
clGetDeviceIDs(p1, CL_DEVICE_TYPE_ALL, devices_n, devices, &devices_n);
for (i = 0; i < devices_n; i++) {
    char ret[1024];
    printf("Platform %d \n", i);
    clGetDeviceInfo(devices[i], CL_DEVICE_NAME, 1024, ret, NULL);
    printf("CL_DEVICE_NAME: %s\n", ret);
    clGetDeviceInfo(devices[i], CL_DEVICE_VENDOR, 1024, ret, NULL);
    printf("CL_DEVICE_VENDOR: %s\n", ret);
    clGetDeviceInfo(devices[i], CL_DEVICE_MAX_COMPUTE_UNITS, sizeof(ret_st), &ret_st, NULL);
    printf("CL_DEVICE_MAX_COMPUTE_UNITS: %d\n", ret_st);
    clGetDeviceInfo(devices[i], CL_DEVICE_MAX_CLOCK_FREQUENCY, sizeof(ret_st), &ret_st, NULL);
    printf("CL_DEVICE_MAX_CLOCK_FREQUENCY: %d\n", ret_st);
    clGetDeviceInfo(devices[i], CL_DEVICE_LOCAL_MEM_SIZE, sizeof(ret_ul), &ret_ul,
    NULL);
    printf("CL_DEVICE_LOCAL_MEM_SIZE: %lu\n", (unsigned long int)ret_ul);
    clGetDeviceInfo(devices[i], CL_DEVICE_GLOBAL_MEM_SIZE, sizeof(ret_ul), &ret_ul,
    NULL);
    printf("CL_DEVICE_GLOBAL_MEM_SIZE: %lu\n", (unsigned long int)ret_ul);
}
free(devices);
```

清单 2.5: 获取给定平台的可用设备列表及其相关信息 – C 代码。

- `CL_DEVICE_TYPE_GPU` – 仅列出图形卡。此设备最常用于 OpenCL 计算。这些设备非常适合大规模并行任务。它们还可能加速 OpenGL 或 DirectX 等 3D API。GPU 可用于图形滤镜和生成某些特效，因为 OpenGL 或 DirectX 可以与 OpenCL 共享缓冲区。
- `CL_DEVICE_TYPE_ACCELERATOR` – 列出可用的加速器。加速器是专用于 OpenCL 计算的设备。它可能比 GPU 强大得多，并且最适合大规模并行任务。加速器不提供显示器输出，无法与图形库协作。
- `CL_DEVICE_TYPE_CUSTOM` – 不支持用 OpenCL C 编写的程序的专用加速器。此类设备在 OpenCL 1.2 版本中引入。
- `CL_DEVICE_TYPE_DEFAULT` – 这允许 OpenCL 平台选择默认设备。它可以是任何类型。这是原型设计的良好起点。

