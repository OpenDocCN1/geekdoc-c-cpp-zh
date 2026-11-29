

## 附录 D

## 使用随书附带的示例

本书包含多个代码清单，这些清单摘录自位于附带存储介质上的完整示例应用程序。这种方法使读者能够专注于代码的重要部分。每个示例均与 OpenCL 1.1 兼容，因为目前尚无 1.2 平台可用（2011 年 11 月）。随书附带的源代码可在按章节名称和编号命名的目录中找到。示例所使用的公共部分存储在名为 common 的目录中。有用 C 和 C++ 编程语言编写的应用程序。两个版本始终位于同一目录中。例如，请参考这些章节：

- 用于管理设备的 OpenCL 上下文
- 用于管理设备的 OpenCL 上下文 – C++

C 和 C++ 两个版本的示例应用程序均位于目录 2.05.OpenCL_Context_to_Manage_Devices 中。

还有名为 00_skeleton.* 的目录，这些目录包含针对不同操作系统、语言和编译器的 OpenCL 应用程序骨架。创建骨架应用程序是为了简化创建项目的初始部分。鼓励希望自行编写 OpenCL 应用程序的读者尝试从骨架开始。还值得一提的是，示例通常使用 common 目录中位于的共享代码。骨架是独立的，可以作为 OpenCL 应用程序的起点使用，无需任何额外修改。

每个示例应用程序均已在 GCC 4.4、4.5 版本和 MinGW GCC 4.6 版本上进行测试。目前（2011 年秋季），仅提供 OpenCL 1.1 实现。提供的代码示例可同时适用于 OpenCL 1.2 和 OpenCL 1.1。

### D.1. 编译与设置

### D.1.1. Linux

示例应用程序几乎可以在所有现代 Linux 发行版上无需任何额外操作即可编译。但是，需要安装库的头文件，以及编译器和 OpenCL 实现。例如，在类 Debian 发行版上，必须安装的软件包有：

- gcc
- libSDL-dev
- mesa-common-dev

对于 Linux 控制台用户，附带源代码的编译是使用 **make** 工具完成的。每个示例都包含 `Makefile`，这是 **make** 工具所需的。用户必须执行清单 D.1 中所示的命令以编译示例。

```
make
```

清单 D.1: 在 Linux 操作系统下编译源代码示例。

### D.1.2. Windows

示例应用程序已在 Windows 7 和带 SP3 的 Windows XP 下进行测试。可用的 OpenCL 软件开发工具包（SDK）为开发 OpenCL 应用程序提供库文件和头文件。请注意，某些 OpenCL 平台 SDK 提供旧版本的头文件。在这种情况下，建议读者从 Khronos OpenCL 标准网页下载 OpenCL 头文件。由于 Windows 操作系统不提供用于存储头文件的标准目录，因此必须手动将其复制到编译器的包含目录中。OpenCL-OpenGL 示例使用 SDL 库。该库必须以下载开发版本。它作为开源软件免费提供。该库还提供其头文件和库，必须将其复制到编译器的头文件和库目录中。

以下小节中有关如何配置编译示例环境的说明。请注意，某些 OpenCL 软件开发工具包不提供最新版本的 OpenCL 链接器库。这可能会在编译的链接阶段产生错误。要解决此问题，用户可以尝试使用已弃用的 1.0 或 1.1 API，或使用不同的、更新的 SDK。本书示例使用 1.1 和 1.2 API 版本。还有某些 SDK 不提供 cl.hpp，但请记住，头文件可在 Khronos OpenCL 网页上找到。

### MinGW

在编译之前，MinGW 必须了解 OpenCL。OpenCL 的头文件必须位于 MinGW 包含目录中。用户必须将 Khronos OpenCL 标准网页上列出的 opencl.h、cl_platform.h、cl.h、cl_gl.h、cl_d3d.h、cl_gl_ext.h、cl_ext.h 及其他头文件复制到 include\CL 目录中。对于默认的 MinGW 安装，该目录应为 C:\MinGW\include\CL。OpenCL-OpenGL 示例还需要 SDL 库。头文件也必须复制到 MinGW 编译器的包含目录中。请记住，SDL 头文件必须位于名为 SDL 的子目录中。

MinGW 需要的库文件名为 libOpenCL.a。此文件必须复制到名为 lib 的 MinGW 库目录中。在默认安装中，该目录为 C:\MinGW\lib。OpenCL-OpenGL 示例需要 SDL 提供的库文件。该库的开发版本提供适当的文件——即 .a 和 .h 文件。SDL.dll 必须复制到 windows\system 目录中。OpenCL 示例的编译是通过在示例目录中从 MinGW shell 执行 make 命令完成的。

### Visual C++ 10

Visual C++ 需要 OpenCL 和 SDL 的头文件和库文件。两个库的头文件必须放入 Visual C++ 安装目录下名为 include 的子目录中。默认情况下，该目录位于 C:\Program Files\Microsoft Visual Studio 10.0\VC\include。OpenCL 的头文件必须放入名为 CL 的子目录中，SDL 文件放入 include 目录下的 SDL 中。

Visual C++ 在其安装目录下名为 lib 的子目录中搜索库文件。在默认安装中，该目录名为 C:\Program Files\Microsoft Visual Studio 10.0\VC\lib

OpenCL 的必需文件名为 opencl.lib，SDL 的库文件名为 SDL.lib 和 SDLmain.lib。

用 Visual C++ 编写的 OpenCL 应用程序必须与 opencl.lib 链接。执行此操作的选项位于项目设置的 Linker/General 部分下。该选项名为 Additional dependencies。

大多数示例都附带 Visual C++ 项目文件，因此在大多数情况下，用户可以无需任何额外操作即可打开示例应用程序。Visual C++ 的骨架应用程序也已包含，并位于 0.00.skeleton\windows\visualcpp.cpp。

请注意，某些 OpenCL 软件开发工具包在安装过程中会与 Visual C++ 集成，因此在这种情况下，无需为 VC++ 复制头文件和库文件。

## 参考文献与引用

- [1] E. Lusk, W. Gropp 和 A. Skjellum. Using MPI, Portable Parallel Programming with the Message-Passing Interface. MIT 出版社, 1994.
- [2] G. Jost, B. Chapman 和 R. van der Pas. Using OpenMP, Portable Shared Memory Parallel Programming. MIT 出版社, 2008.
- [3] M. J. Quinn. Parallel Programming in C with MPI and OpenMP. McGraw Hill, 2004.
- [4] D. B. Kirk 和 Wen mei W. Hwu. Programming Massively Parallel Processors, A hands-on Approach. NVIDIA Morgan Kaufmann, 2010.
- [5] R. Tsuchiyama 等. The OpenCL Programming Book, Parallel Programming for Multicore CPU and GPU. Fixstars Corporation 和 Impress Japan Corporation, 2009.
- [6] G. H. Golub 和 C. F. Van Loan. Matrix Computations, 第二版. Johns Hopkins University Press, 1990.
- [7] D. C. Sorenson, J. J. Dongarra, I. S. Duff 和 H. A. van der Vorst. Numerical Linear Algebra for High-performance Computers. Software Environments Tools SIAM, 1999.
- [8] R. W. Shonkwiler 和 L. Lefton. An Introduction to Parallel and Vector Scientific Computing. Cambridge Texts in Applied Mathematics, Cambridge University Press, 2006.
- [9] R. A. van de Geijn 等人贡献. Using LAPACK. MIT 出版社, 1997.
- [10] Aaftab Manush, 编辑. OpenCL Specification version 1.2. Khronos OpenCL Working Group, 2011.
- [11] http://www.jocl.org/, 2011.
- [12] http://mathema.tician.de/software/pyopencl, 2011.
- [13] http://ruby-opencl.rubyforge.org/, 2011.
- [14] http://www.nvidia.com/content/PDF/fermi_white_papers/NVIDIA_Fermi_Compute_Architecture_Whitepaper.pdf, 2011.
- [15] ISO. ISO C 标准 1999. 技术报告, 1999. ISO/IEC 9899:1999 草案.
- [16] IEEE 754-1985 二进制浮点运算标准. 技术报告, IEEE, 1985.
- [17] IEEE 754-2008 浮点运算标准. 技术报告, IEEE, 2008.
- [18] http://www.opengl.org/registry/, 2011.
- [19] http://www.libsdl.org/, 2011.

