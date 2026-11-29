

## 使用 OpenCL

## 并行计算的进展

本书系列出版关于并行计算各个方面的研究与开发成果。主题可包括以下一项或多项：高速计算架构（Grids、clusters、Service Oriented Architectures 等）、网络技术；性能测量、系统软件、中间件、算法设计、开发工具、软件工程、服务和应用。

系列编辑：
Gerhard R. Joubert 教授博士

### 第 21 卷

*本系列近期出版*

- 第 20 卷。I. Foster, W. Gentzsch, L. Grandinetti 和 G.R. Joubert（编），高性能计算：从 Grids 和 Clouds 到 Exascale
- 第 19 卷。B. Chapman, F. Desprez, G.R. Joubert, A. Lichnewsky, F. Peters 和 T. Priol（编），并行计算：从多核和 GPU 到 Petascale
- 第 18 卷。W. Gentzsch, L. Grandinetti 和 G. Joubert（编），高速与大规模科学计算
- 第 17 卷。F. Xhafa（编），Grid 和 P2P 系统中的并行编程、模型与应用
- 第 16 卷。L. Grandinetti（编），高性能计算和 Grids 实战
- 第 15 卷。C. Bischof, M. Bücker, P. Gibbon, G.R. Joubert, T. Lippert, B. Mohr 和 F. Peters（编），并行计算：架构、算法与应用

## 使用 OpenCL

### 编程大规模并行计算机

### Janusz Kowalik

16477-107th PL NE, Bothell, WA 98011, USA

和

### Tadeusz Puźniakowski

UG, MFI, Wit Stwosz Street 57, 80-952 Gdańsk, Poland

### IOS Press

Amsterdam • Berlin • Tokyo • Washington, DC

© 2012 作者和 IOS Press。

版权所有。未经出版商事先书面许可，本书任何部分不得以任何形式或之任何方式复制、存储在检索系统中或传播。

ISBN 978-1-61499-029-1（印刷版）
ISBN 978-1-61499-030-7（在线版）
国会图书馆控制号：2012932792
doi:10.3233/978-1-61499-030-7

出版商
IOS Press BV
Nieuwe Hemweg 6B
1013 BG 阿姆斯特丹
荷兰
传真：+31 20 687 0019
电子邮件：order@iospress.nl

美国和加拿大代理商
IOS Press, Inc.
4502 Rachael Manor Drive
Fairfax, VA 22032
美国
传真：+1 703 223 3668
电子邮件：iosbooks@iospress.com

## 法律声明

出版商对以下信息的使用不承担责任。

在荷兰印刷

本书献给 Alex、Bogdan 和 Gabriela
致以爱与敬意。

## 前言

本书包含设计正确且高效的 OpenCL 程序所需的最重要和最基本的信息。某些细节已被省略，但可在提供的参考文献中找到。作者假设读者熟悉并行计算的基本概念，具有 C 或 C++ 编程经验，并对计算机架构有基本了解。在本书中，所有术语、定义和函数签名均已从 OpenCL 标准制定者页面上提供的官方 API 文档中复制。

本书于 2011 年撰写，当时 OpenCL 正从初创阶段向作为科学与工程中解决实际问题的实用编程工具的成熟阶段过渡。此前，Khronos Group 成功定义了 OpenCL 规范，多家公司开发了可用于学习和测试的稳定 OpenCL 实现。NVIDIA 对异构计算机编程做出了重大贡献，它创建了用于编程大规模并行计算机的首批可用系统之一——CUDA。OpenCL 从 CUDA 借鉴了几个关键概念。在此时（2011 年秋季），可以在异构计算机上安装 OpenCL 并进行有意义的计算实验。由于 OpenCL 相对较新，经验丰富的用户或实用信息来源不多。可以在网上找到一些关于 OpenCL 的有用出版物，但仍缺乏适合科学和工程应用社区的学生和潜在用户的完整系统描述。

第 1 章提供了使用 MPI 和 OpenMP 的简短但现实的代码示例，以便读者将这两个成熟且非常成功的系统与初出茅庐的 OpenCL 进行比较。MPI 用于编程集群，OpenMP 用于共享内存计算机，出于多种原因取得了举世瞩目的成功。两者均由并行计算专家团队设计，他们完美理解科学和工程应用以及软件开发工具。MPI 和 OpenMP 都非常紧凑且易于学习。我们的经验表明，可以在几个小时内教会非计算机科学专业的科学家或学生如何使用 MPI 和 OpenMP。我们希望 OpenCL 能够从中受益，并在不久的将来取得类似的成功。

借用阿尔伯特·爱因斯坦的智慧，我们需要尽可能简化 OpenCL，但不能过度简化。读者应牢记，OpenCL 将在不断发展，先驱用户在获得经验之前，始终需要在初始程序开发时间更长和性能次优方面支付额外代价。实现 OpenCL 编程简洁性的目标需要额外说明。支持异构计算的 OpenCL 为我们提供了机会，可以选择不同厂商制造的各种并行处理设备，以实现近乎最优或最优性能。我们可以选择多核 CPU、GPU、FPGA 和其他并行处理设备，以适应我们想要解决的问题。这种灵活性受到许多 HPC 技术用户的欢迎，但它是有代价的。

编程异构计算机比编写传统 MPI 和 OpenMP 程序要复杂一些。我们希望随着 OpenCL 的成熟并被普遍用于解决大型科学和工程问题，这一差距将消失。

## 致谢

我们很高兴感谢在撰写和出版本书过程中为我们提供帮助和贡献的几位人士。

首先，我们向 Gerhard Joubert 教授表示深深的感谢，他接受本书作为他编辑的书籍系列《并行计算的进展》中的一卷。我们很荣幸能将本书收录在他这个非常有声望的书籍系列中。

Khronos 组织的两名成员 Elizabeth Riegel 和 Neil Trevett 帮助我们评估了第 2 章《基础》的初稿，并提供了宝贵的反馈。我们感谢他们的反馈，以及他们提出的在 Khronos Group 成员公司中推广本书的提议。

我们感谢 NVIDIA 提供的两项硬件资助，使我们能够开展与本书相关的计算工作。

我们感谢 Piotr Artukowicz，他为本书撰写了两个章节，并协助我们解决了与使用 LATEX 和 Blender3D 建模开源程序相关的编辑问题。

我们感谢两位帮助我们改进本书结构和语言的人士。他们是来自德国 FIAS 的 Dominic Eschweiler 和来自美国 Redmond 的 Roberta Scholz。

我们还感谢几位朋友和家人，他们以各种方式支持我们的书籍撰写工作，从而间接提供了帮助。

Janusz Kowalik
Tadeusz Puźniakowski

## 如何阅读本书

本书中呈现的文本和源代码使用了不同的文本字体。以下是收集的不同排版风格示例。

```
variable – for example:
... the variable platform represents an object of class ...
```

```
type or class name – for example:
... the value is always of type cl_ulong...
... is an object of class cl::Platform...
```

```
constant or macro – for example:
... the value CL_PLATFORM_EXTENSIONS means that . .
```

```
function, method or constructor – for example:
... the host program has to execute clGetPlatformIDs...
... can be retrieved using cl::Platform::getInfo method...
... the context is created by cl::Context constructor...
```

```
file name – for example:
... the cl.h header file contains...
```

```
keyword – for example:
... identified by the __kernel qualifier...
```

