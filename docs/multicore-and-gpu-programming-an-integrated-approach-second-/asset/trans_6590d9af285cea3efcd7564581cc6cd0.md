

![](img/3bb2d26f75394d1c5a3c31f11b290faf_424_0.png)

图 6.5 CUDA 编译过程的高层视图。“A”框需要针对每个目标设备架构执行。“B”框（涵盖“A”，但不涵盖“C”）需要针对每个 .cu 文件执行。可选的“C”部分用于项目包含多个 .cu 文件的情况，强制使用专用的链接阶段来处理设备代码。否则，生成的目标文件可以直接与系统库链接以生成可执行文件，跳过框“C”。“+”号表示文件通过 #include 预处理指令组合。

不再提供可下载的 SDK 文档副本。这些文档改为在线提供，网址为 https://docs.nvidia.com/cuda。

编译过程可能会随 Nvidia 的 SDK 发布而更改。感兴趣的读者可以通过调用带有 -dryrun 开关的 nvcc 编译器驱动程序，详细观察命令序列，这将强制仅显示而不执行涉及的程序/工具以及使用的环境参数，如以下示例所示：

```
$ nvcc --dryrun hello.cu
#3_NVVM_BLACK=nnvm
#5 _SPACE_=
#6 _CUDART_=cudart
#9 _HERE_=/opt/cuda/bin
#9 _THERE_=/opt/cuda/bin
#9 _TARGET_SIZE_=
# $_TARGET_DIR=
# $_TARGET_DIR=/targets/x86_64-linux
# TOP=/opt/cuda/bin /..
# NVVM_LIBRARY_DIR=/opt/cuda/bin /.. /nvm/libdevice
# LD_LIBRARY_PATH=/opt/cuda/bin /.. /lib
# INCLUDES=-I/opt/cuda/bin /.. /opt/cuda/bin
# INCLUDES=-I/opt/cuda/bin /.. /targets/x86_64-linux/include "
# LIBRARIES= -L/opt/cuda/bin /.. /targets/x86_64-linux/lib /lib/stubs " ->
# -L/opt/cuda/bin /.. /targets/x86_64-linux/lib"
# CUDAFE_FLAGS=
# PTXAS_FLAGS=
# gcc -D_CUDA_ARCH_=520 . . .
```

图 6.5 传达了该过程的精髓，即在将主机部分和设备部分合并为一个可执行文件之前，对它们进行分别编译。遵循的两条不同路径（针对设备和主机）在多个位置相连，以便方便生成存根主机函数。这些函数在主机调用内核时被调用，以设置并启动相应的设备代码。

CUDA 可以将设备代码的 cubin 和 PTX 版本都嵌入到可生成的可执行文件中。这是默认行为，但设备代码也可以驻留在单独的文件中，并在运行时通过 CUDA 驱动 API 加载。

棘手的地方在于，nvcc 默认生成符合计算能力 5.2 规范（自 SDK 11.0 起）的代码。此默认设置使所有早于计算能力 5.2 的架构都不受支持，而对于较新的 GPU 设计则是次优的。

幸运的是，nvcc 接受许多控制代码生成的参数，使我们能够消除这些问题。其中最重要的是：

- -arch：控制用于生成 PTX 代码的“虚拟”架构，即控制 nvopencc 命令的输出。该参数的可能值显示在表 6.4 的第一列中。
- -code：指定 cubin 二进制文件将针对的实际设备，即控制 ptxas 命令的输出。该参数的可能值显示在表 6.4 的第二列中。
- -gencode：可以通过同时指定 arch 和 code 要求，将上述两个设置合并为一个。

如表 6.4 所示，-arch 和 -code 参数之间存在一对一对应关系。虽然第一个参数在 PTX 生成期间启用特定硬件功能的使用，但第二个参数允许编译过程适应（针对）特定设备的特性，并在 cubin 生成期间将其考虑在内。

-arch 参数可以采用单个值，但 -code 参数可以有一个值列表，在这种情况下，将为指定的每台机器生成一个 cubin 并嵌入到胖二进制文件中。-code 参数的值列表可以包含单个虚拟架构，在这种情况下，相应的 PTX 代码也会添加到胖二进制文件中。显然，-code 所针对的架构绝不应低于指定的虚拟架构的计算能力。否则，编译将失败。

# 表 6.4 nvcc 命令的 -arch 和 -code 参数的可能值。自 SDK 11.0 起，不再支持低于 3.5 的计算能力。

| 虚拟架构 (-arch) | 流式多处理器代码 (-code) | 启用的功能 |
| :--- | :--- | :--- |
| compute_35 | sm_35 | 动态并行 |
| compute_50 | sm_50 | |
| compute_52 | sm_52 | Maxwell 支持 |
| compute_53 | sm_53 | |
| compute_60 | sm_60 | Pascal 支持 |
| compute_61 | sm_61 | |
| compute_62 | sm_62 | |
| compute_70 | sm_70 | Volta 支持 |
| compute_72 | sm_72 | |
| compute_75 | sm_75 | Turing 支持 |
| compute_80 | sm_80 | Ampere 支持 |

例如：

- 针对计算能力 5.0 的 PTX 生成代码。胖二进制文件包含两个 cubin，一个用于 sm_70，一个用于 sm_50（但不包含 PTX）：

```
$ nvcc hello.cu -arch=compute_50 -code=sm_50,sm_70
```

- 与上述示例相同，并添加了胖二进制文件中的 PTX 代码：

```
$ nvcc hello.cu -arch=compute_50 -code=compute_50,sm_50,sm_70
```

或（注意代码值使用引号）：

```
$ nvcc hello.cu -gencode arch=compute_50,code="compute_50,sm_50,sm_70"
```

- 一个编译失败的示例（无法将计算能力 7.0 的 PTX 代码转换为计算能力 5.0 的 cubin）：

```
$ nvcc hello.cu -arch=compute_70 -code=sm_50,sm_70
```

- 默认编译设置：

```
$ nvcc hello.cu
```

等效于：

```
$ nvcc hello.cu -arch=compute_52 -code=compute_52,sm_52
```

或：

```
$ nvcc hello.cu --gencode arch=compute_52,code="compute_52,sm_52"
```

- 针对 Turing 设备：

```
$ nvcc hello.cu --arch=sm_75
```

这是以下命令的简写：

```
$ nvcc hello.cu --arch=compute_75 --code=compute_75,sm_75
```

- 与前一个示例相同，但不生成 cubin（仅 PTX）：

```
nvcc hello.cu --arch=compute_75 --code=compute_75
```

在 Linux 平台上，nvcc 默认使用 GNU C/C++ 编译器（gcc 或 g++）。在 Windows 上，它默认使用 Visual Studio C/C++ 编译器的命令行版本（cl）。编译器程序应位于可执行路径中。可以使用 -compiler-bindir 选项测试替代编译器。

## 6.5 构建 CUDA 项目

CUDA SDK 提供了大量示例项目，供人学习 CUDA 及其在众多领域中的应用。在 Linux 下启动新的 CUDA 项目可以简单到在 Eclipse IDE 中调用 CUDA C/C++ 项目向导。从 SDK 11 开始，可以使用 SDK 捆绑的插件在 Eclipse 中安装 CUDA 支持，而不是之前提供的 Night IDE（Eclipse 的衍生品）。该过程记录在 ${CUDA}/doc/pdf/Nsight Eclipse Plugins Installation Guide.pdf 文件中，或在 https://docs.nvidia.com/cuda/nsighttee-plugins-install-guide/index.html。Windows 用户也可以使用 Microsoft Visual Studio 处理 CUDA。

使用最新的 CUDA 插件，Eclipse 可以将现有的 CUDA 示例项目导入到新创建的项目中，从而方便地进行实验。此过程如图 6.6 所示。

对于更喜欢动手实践的程序员，还可以使用 makefile 进行工作，这种安排使得无需 IDE 的显式支持即可更轻松地集成多种工具（例如 MPI、线程等）。在本节中，我们将探讨此选项，因为它还能更深入地了解构建 CUDA 应用程序的过程。

![](img/3bb2d26f75394d1c5a3c31f11b290faf_428_0.png)

图 6.6
基于 NVIDIA 提供的示例创建项目的 Eclipse 对话框序列。

SDK 提供了一个模板项目，可作为使用 makefile 进行工作的起点。这可在 samples 的 _0_Simple_template 位置找到。不幸的是，手动修改模板可能会导致错误和沮丧。

出于此原因，我们将讨论如何从头轻松设置一个用于使用 CUDA Toolkit 的 makefile。

CUDA 支持将设备源代码分割为多个文件。这显然有利于项目的结构和可维护性，尽管存在某些限制：

- 无法将代码的 PTX 版本嵌入到胖二进制文件中。
- 分别编译的设备代码模块必须使用相同的参数（-code）进行编译，并通过指定 nvcc 的选项 -rdc=true 生成可重定位的设备代码。-c（仅编译）和 -rdc=true 开关的组合可以缩短为 -dc。

单独编译过程需要使用图 6.5 中标记为“C”的框，该框将所有设备代码合并/链接到单个胖二进制文件中。此增强过程的示例如图 6.7 所示。

幸运的是，nvcc 使用适当的参数处理了大部分细节，有效地将从一堆 .cu 文件到可执行文件的过程变成了一个黑盒。幸运的是，NVIDIA 已确保 nvcc 的许多

