# OpenCL 使用指南：大规模并行计算机编程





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



## 引言

### 1.1. 现有标准并行编程系统

20世纪最后十年和21世纪最初十年可以称为并行计算时代。在此期间，不仅设计和构建了极其强大的超级计算机，而且两种面向科学和工程应用的事实标准并行编程系统在全球成功推出。它们是用于计算机集群的 MPI（消息传递接口）和用于共享内存多处理器的 OpenMP。这两种系统都是本书主题 OpenCL 的前身。它们值得简要的技术描述和讨论。这将有助于了解较旧的 MPI/OpenMP 与最新的 OpenCL 并行编程系统之间的差异。

#### 1.1.1. MPI

MPI 是一种编程系统，但不是编程语言。它是用于 C 语言的函数库和用于 FORTRAN 的子程序，用于 MPI 创建的并行进程之间的消息通信。消息传递计算模型（图 1.1）是一组相互连接的进程，它们独占使用本地内存。每个进程都有一个称为等级（rank）的单独地址识别号。等级用于发送和接收消息以及工作负载分布。消息有两种类型：点对点消息和集体消息。点对点消息的 C 函数包含多个参数：发送者地址、接收者地址、消息大小和类型以及一些附加信息。通常，消息参数描述传输数据的性质和传输信封描述。

能够交换消息的进程集合称为通信域（communicator）。在最简单的情况下，只有一个通信域，每个进程分配给一个处理器。在更一般的设置中，有多个通信域，单个处理器服务于多个进程。处理器等级通常是从 0 到 p-1 的整数，其中 p 是进程总数。也可以以比连续整数更一般的方式对进程进行编号。例如，它们的地址 ID 可以是双数，如笛卡尔空间中的点 (x, y)。这种进程标识方法在处理二维笛卡尔空间中的矩阵运算或偏微分方程（PDEs）时可能非常有用。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_15_0.png)

### 图 1.1: 消息传递模型。

集体消息的一个示例是广播消息，它将数据从单个进程发送到所有其他进程。其他集体消息（如 Gather 和 Scatter）非常有用，并且经常用于计算数学算法中。

为了说明 MPI，请考虑 SAXPY 操作的并行计算。SAXPY 是一个线性代数运算 z = a*x + y，其中 a 是常数标量，x、y、z 是相同大小的向量。SAXPY 这个名称来自“Sum of a*x plus y”。SAXPY 操作的示例在 2.14 节中介绍。

作出以下假设和符号规定：

- 1. 进程数为 p。
- 2. 向量大小 n 可被 p 整除。
- 3. 仅编写并行计算向量 z 的部分代码。
- 4. 代码前部分已完成所有必需的 MPI 初始化指令。
- 5. 向量 x 和 y 已初始化。
- 6. 进程 ID 称为 my_rank，范围从 0 到 p - 1。每个进程必须计算的向量元素对数为：N = n/p。通信域为整个系统。
- 7. N = 10000 且 p = 10，因此 N = 1000。

以下 C 循环将由从 my_rank 等于 0 到 my_rank 等于 p - 1 的所有进程执行。

```
{
int i;
for (i = my_rank*N; i < (my_rank+1)*N; i++)
z[i]=a*x[i]+y[i];
}
```





例如，my_rank=1 的进程将从 i=N=1000 到 2N-1=1999 添加一千个元素 a*x[i] 和 y[i]。my_rank=p-1=9 的进程将从 i=n-N=2000 到 n-1=9999 添加元素。

现在可以体会到为每个进程分配排名 ID 的用处了。这个简单的概念使得发送和接收消息以及共享工作负载成为可能，如上所示。当然，在每个进程执行其用于计算向量 z 一部分的代码之前，必须接收所需的数据。这可以通过一个进程初始化向量 x 和 y 并将适当的数据组发送给所有其余进程来完成。SAXPY 的计算是数据并行性的一个示例。每个进程在不同的数据上执行相同的代码。

要实现功能并行性（多个进程执行不同的程序），可以使用排名。在 SAXPY 示例中，包含循环的代码块将由所有 p 进程无一例外地执行。但是，如果某个进程（例如进程排名 0）需要做与其他所有进程不同的事情，则可以通过以下方式指定任务来实现：

```
if (my_rank == 0)
{execute specified here task}
```

此代码块将仅由 my_rank==0 的进程执行。在没有 'if (my_rank==something)' 指令的情况下，所有进程都将执行代码块 {execute this task}。此技术也可用于进程需要执行任务并行算法中所需的多个不同计算的情况。MPI 是通用的。它可以表达每种算法并行性。

并行计算中一个重要的关注点是效率问题。MPI 通常在计算上是高效的，因为所有进程仅使用本地内存。另一方面，进程需要网络通信来在适当的时间将数据放置在适当的进程内存中。这种移动数据的需求称为算法同步，它会产生通信开销，从而对并行程序性能产生负面影响。如果程序发送许多短消息，可能会显著损害性能。可以通过对通信数据进行分组来减少通信开销。通过对通信数据进行分组，创建了用于较不频繁发送的较大消息的较大用户定义数据类型。其好处是避免延迟时间。

在 MPI 评估记分卡的负面方面，是其无法将串行代码增量式（部分部分地）转换为算法等效的 MPI 并行代码。这个问题归因于 MPI 程序设计的相对较高层次。要设计 MPI 程序，必须修改算法。这项工作在开发并行代码之前的并行计算过程的早期阶段完成。算法级别的修改通常不能分段进行。必须一次性完成。相比之下，在 OpenMP 中，程序员对用 C 或 FORTRAN 编写的顺序代码进行更改。

图 1.2 显示了差异。代码级别的修改使得增量式转换成为可能。在一种常用的转换技术中，串行代码从最计算密集的程序部分到最不计算密集的部分逐步转换，直到并行化代码运行得足够快。为了进一步学习 MPI，强烈推荐书籍 [1]。

- 1. 数学模型。
- 2. 计算模型。
- 3. 数值算法和并行转换：MPI
- 4. 串行代码和并行修改：OpenMP
- 5. 计算机运行。

图 1.2：计算机求解过程。OpenMP 将在下一节中讨论。

#### 1.1.2. OpenMP

OpenMP 是一种共享地址空间计算机应用程序编程接口（API）。它包含许多编译器指令，指示 C/C++ 或 FORTRAN “OpenMP 感知”编译器并行执行某些指令，并在多个并行线程之间分配工作负载。共享地址空间计算机分为两大类：集中式内存多处理器，也称为对称多处理器（SMP），如图 1.3 所示，以及分布式共享内存（DSM）多处理器，其常见代表是缓存一致非一致内存访问架构（ccNUMA），如图 1.4 所示。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_17_0.png)

图 1.3：基于总线的 SMP 多处理器。

SMP 计算机也称为一致内存访问（UMA）。它们是第一款商业上成功的共享内存计算机，并且至今仍然流行。它们的主要优势是统一内存访问。不幸的是，对于大量处理器，总线会过载并且性能下降。出于这个原因，基于总线的 SMP 架构限制在大约 32 或 64 个处理器。超出这些尺寸，单地址内存必须在物理上分布。每个处理器都有单地址空间的一部分。

两种架构都具有单地址空间，并可以使用 OpenMP 进行编程。OpenMP 并行程序由多个独立线程执行

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_18_0.png)

图 1.4：具有缓存一致互连的 ccNUMA。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_18_1.png)

图 1.5：线程对数据的访问。

程序员可以显式定义共享数据和私有数据。私有数据只能由拥有这些数据的线程访问。OpenMP 计算流程如图 1.6 所示。一个线程，即主线程，从程序执行的开始到结束持续运行。工作线程在并行区域的持续时间内创建，然后终止。

当程序员插入适当的编译器指令时，系统会创建一组工作线程并在它们之间分配工作负载。此操作点称为 fork。fork 之后，程序进入并行区域，在其中进行并行处理。所有线程完成工作后，程序工作线程将不再存在或被重新部署，而主线程继续其工作。返回到主线程的事件称为 join。fork 和 join 技术看起来可能是并行化顺序代码的一种简单易行的方法，但

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_19_0.png)

图 1.6：fork 和 join OpenMP 代码流。

读者不应被欺骗。将简要描述和讨论几个困难。首先，如何判断几个任务是否可以并行运行？

为了正确并行执行任何一组计算任务，它们必须是独立的。这意味着计算结果不依赖于任务执行的顺序。正式地说，如果两个程序或程序部分满足 1.1 中所示的 Bernstein 条件，则它们是独立的。

\( I_i \cap O_i = 0 \)
\( I_i \cap O_j = 0 \)
\( O_i \cap O_j = 0 \)
(1.1)

任务独立性的 Bernstein 条件。

字母 _I_ 和 _O_ 表示输入和输出。\(\cap\) 符号表示属于任务 _i_ 或 _j_ 的两个集合的交集。在实践中，确定某组任务是否可以并行执行必须由程序员完成，并且可能不太容易。为了讨论其他共享内存计算问题，请考虑一个非常简单的编程任务。假设计算两个大向量 **x** 和 **y** 的点积，它们的分量数为 _n_。顺序计算将通过一个简单的 C 循环完成：

```
double dp = 0;
for(int i=0; i<n; i++)
    dp += x[i]*y[i];
```

在上述 for 循环前插入用于并行化循环并声明共享和私有变量的 OpenMP 指令，将导致：

```
1   double dp = 0;
2   #pragma omp parallel for shared(x,y,dp) private(i)
3   for(int i=0; i<n; i++)
4       dp += x[i]*y[i];
```

不幸的是，使用此代码计算 dp 时会遇到严重的困难。困难之处在于 dp+=x[i]*y[i] 的计算不是原子的。这意味着不止一个线程可能会尝试同时更新 dp 的值。如果发生这种情况，dp 的值将取决于各个线程操作的时序。这种情况称为数据竞争。可以通过两种方式消除此困难。

一种方法是在语句 dp+=x[i]*y[i]; 前使用 OpenMP critical 构造 #pragma omp critical。critical 指令强制线程一次一个地更新 dp。这样一来，更新关系 dp+=x[i]*y[i] 变为原子操作并正确执行。这意味着每个线程都独立且完全地执行此操作，不受其他线程的干扰。添加此内容后，代码变为：

```
1   double dp = 0;
2   #pragma omp parallel for shared(x,y,dp) private(i)
3   for(int i=0; i<n; i++)
4       #pragma omp critical
5           dp += x[i]*y[i];
```

一般来说，critical 构造后面的代码块一次由一个线程计算。在我们的例子中，critical 块只是一行代码 dp+=x[i]*y[i];。修复此问题的第二种方法是使用 reduction 子句，它确保正确添加点积的所有部分结果。以下是使用 reduction 子句计算 dp 的正确代码片段。

```
1   double dp = 0;
2   #pragma omp parallel for reduction(+:dp) shared(x,y) private(i)
3   for(int i=0; i<n; i++)
4       dp += x[i]*y[i];
```

使用 critical 构造相当于将 critical 区域（critical 构造后面的代码块）的计算串行化。出于这个原因，大的 critical 区域会降低程序性能，应予以避免。使用 reduction 子句更高效且更可取。读者可能已经注意到，循环计数器变量 i 被声明为私有，因此每个线程独立更新其循环计数器，不受干扰。除了适用于 C for 循环的 parallel for 并行化构造外，还有一个更通用的 section 构造，用于并行化独立的代码部分。section 构造使得可以将 OpenMP 应用于任务并行性，其中多个线程可以计算代码的不同部分。对于计算两个并行部分，代码结构是：



```c
#pragma omp parallel
{
#pragma omp sections
{
#pragma omp section
/* some program segment computation */
#pragma omp section
/* another program segment computation */
}
/* end of sections block */
/* end of parallel region */
```

OpenMP 提供了程序员可用于提升性能的工具。其中之一是 nowait 子句。请考虑以下程序片段：

```c
#pragma omp parallel shared(a,b,c,d,e,f) private(i,j)
{
#pragma omp parallel for nowait
for(int i=0; i<n; i++)
c[i] = a[i]+b[i];
#pragma omp for
for(int j=0; j<m; j++)
d[j] = e[j]*f[j];
#pragma omp barrier
#pragma omp single
g = func(d);
/* end of the parallel region; implied barrier */
```

在第一个并行循环中，存在 nowait 子句。由于第二个循环的变量不依赖于第一个循环的结果，因此可以使用 nowait 子句——告诉编译器，只要任何第一个循环的线程完成其工作，就可以开始执行第二个循环的工作，而无需等待其他线程。这通过减少完成时间不同的线程的潜在等待时间来加快计算速度。

另一方面，在第二个循环之后插入了 #pragma omp barrier 构造，以确保在第二个循环之后执行 g 作为 d 函数的计算之前，第二个循环已完全完成。在屏障处，所有计算第二个循环的线程必须等待最后一个线程完成后才能继续。除了程序员使用的显式屏障构造 #pragma omp barrier 之外，OpenMP 还会在每个并行区域结束时自动使用隐式屏障，用于线程同步。总而言之，屏障应谨慎使用，仅在必要时使用。nowait 子句应尽可能频繁地使用，前提是其使用是安全的。

最后，我们必须指出，数值计算中的主要性能问题是缓存内存的使用。例如，在计算矩阵/向量积 c = Ab 时，可以使用两种数学上等价的方法。在第一种方法中，向量 c 的元素是通过将 A 的每一行与向量 b 相乘来计算的，即计算点积。如果 c 计算为 A 的列与 b 的元素相乘的和，则会获得较差的性能。在这种情况下，程序访问 **A** 的列的方式与矩阵数据在主内存中存储并传输到缓存的方式不同。

为了深入研究 OpenMP 及其性能，强烈建议阅读 [2]。对于并行计算从业者尤其有价值的是第 5 章“使用 OpenMP 获得良好性能”和第 6 章“在现实世界中使用 OpenMP”。第 6 章提供了关于使用组合 MPI 和 OpenMP的建议和反对意见。关于组合 MPI 和 OpenMP 的章节也可以在 [3] 中找到。与 MPI 和 OpenMP 一样，OpenCL 系统是标准化的。它被设计为无论处理器类型、操作系统和内存如何都能运行。这使得 OpenCL 程序具有高度可移植性，但开发 OpenCL 代码的方法更为复杂。OpenCL 程序员必须处理多个低级编程问题，包括内存管理。

### 1.2. 两种并行化策略：数据并行性和任务并行性

设计并行算法及相关代码有两种策略：数据并行性和任务并行性。本节将描述这两个概念。

#### 1.2.1. 数据并行性

数据并行性，也称为单指令多数据（SPMD），在计算线性代数中非常常见。在数据并行代码中，矩阵等数据结构被分为块、行集或列集，单个程序对包含不同数据的这些分区执行相同的操作。数据并行性的一个示例是矩阵/向量乘法 **a** = **Ab**，其中 **a** 的每个元素都可以通过执行 **A** 的一行与向量 **b** 的点积来计算。图 1.7 展示了这一数据并行概念。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_22_0.png)

图 1.7：计算矩阵/向量积。

#### 1.2.2. 任务并行性

任务并行方法更为通用。假设存在多个不同的独立任务可以并行计算。这些任务在其自身的数据集上运行。任务并行性可以称为多程序多数据（MPMD）。一个小型任务并行问题示例如图 1.8 所示。有向图指示任务执行优先级。如果两个任务不相互依赖，则可以并行执行。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_23_0.png)

图 1.8：任务依赖图。

在图 1.8 所示的情况下，执行整个任务集有两种选择：
- 选项 1. 并行执行任务 T1、T2 和 T4，接着执行任务 T3，最后执行 T5。
- 选项 2. 并行执行任务 T1 和 T2，然后并行执行 T3 和 T4，最后执行 T5。

在两种情况下，总计算工作量相等，但求解时间可能不同。

#### 1.2.3. 示例

考虑一个可以通过两种方式计算的问题——通过数据并行性和任务并行性。问题是计算 C = A x B – (D + E)，其中 A、B、D 和 E 都是大小为 n x n 的方阵。一个明显的任务并行版本是并行计算两个任务 A x B 和 D + E，然后从乘积中减去和。当然，计算 A x B 的任务和计算和 D + E 的任务可以以数据并行的方式计算。这里存在两个层次的并行性：较高的任务层级和较低的数据并行层级。类似的多级并行性在现实世界应用中很常见。毫不奇怪，对于这个问题，还有一种基于以下观察的直接数据并行方法：C 的每个元素都可以直接且独立地从 A、B、D 和 E 的系数中计算出来。此计算如方程 1.2 所示。

```
c_{ij} = \sum_{k=0}^{n-1} a_{ik} b_{kj} - d_{ij} - e_{ij} \quad (1.2)
```

C 的直接计算。

方程 (1.2) 表示可以使用相同的公式并行计算 C 的所有 n^2 个元素。这对于只能处理一个内核及相关数据并行计算的 OpenCL 设备来说是个好消息。这些设备将在后续章节中讨论。矩阵 C 可以使用三种标准编程系统来计算：MPI、OpenMP 和 OpenCL。

使用 MPI 时，矩阵 C 可以分区为子矩阵组件，并将子组件分配给进程。每个进程将使用表达式 1.2 计算 C 的一组元素。这里的主要关注点不是计算本身，而是在分发数据和组装结果时，组装结果的便捷性以及尽量降低通信成本。合理的分区是将 C 按行块分区，这些行块可以作为用户定义的数据类型进行分发和收集。每个进程将获得 A、D 和 E 的一组行以及整个矩阵 B。如果矩阵 C 的大小为 n，进程数为 p，则每个进程将获得 n/p 行 C 进行计算。如果定义一种新数据类型为 n/p 行，则数据可以轻松地按行条带分发给进程，然后收集结果。建议的算法是一种数据并行方法。数据分区如图 1.9 所示。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_24_0.png)

图 1.9：进程计算 C 最顶行条带所需的数据条带。

每个进程所需的数据包括 A、D 和 E 的一行条带以及整个矩阵 B。每个进程（等级 0 <= rank < p）计算 C 行的一条带。计算完成后，矩阵 C 可以通过集体 MPI 通信函数 Gather 进行组装。另一种方法是将 Gather 分区为块，并分配给每个进程计算 C 的一个块。然而，与行条带分区情况相比，组装结果会更困难。

OpenMP 将利用任务并行方法。首先，子任务 A x B 和 D + E 将被并行化并分别计算，然后计算 C = A x B − (D + E)，如图 1.10 所示。任务并行程序的一个弱点是，如果所有并行任务不代表相等的工作负载，则会导致效率损失。例如，在矩阵 C 计算中，计算 A x B 的任务和计算 D + E 的任务工作负载不相等。不相等的工作负载可能导致某些线程空闲，除非任务由调度器动态选择执行。一般来说，数据并行实现负载均衡良好，且往往更高效。在计算 C 的数据并行选项的 OpenCL 实现中，单个内核函数将根据方程 1.2 计算 C 的元素，其中求和表示 A x B 的点积，其余项表示减去 D 和 E。如果矩阵大小为 n = 1024，计算设备可以并行执行超过一百万个工作项。通过使用分块技术 [4] 可以获得额外的性能提升。





![](img/29e9ab271849ab0a4bf7e849ca8bc15f_25_0.png)

图 1.10: OpenMP 的任务并行方法。

在应用于矩阵-矩阵乘法操作的分块技术中，矩阵被划分为足够小的块，以便点积数据可以放入本地内存（在 NVIDIA 术语中，称为共享内存）。这样，就避免了对全局内存的慢速访问，并使用了更小但更快的本地内存。

分块技术是提升异构计算性能的最有效方法之一。在矩阵-矩阵乘法问题中，NVIDIA GPU Tesla C1060 处理器被用作大规模并行加速设备。

一般来说，实现高效应用程序最重要的异构计算策略是优化内存使用。这包括避免 CPU-GPU 数据传输和使用快速本地内存。最后，必须提及许多当前（2011）一代 GPU 的一个严重限制。其中一些无法并行运行多个内核。它们一次只以数据并行方式运行一个内核。这消除了需要多个内核的任务并行程序结构的可能性。使用此类 GPU，运行多个内核的唯一可能性是拥有多个设备，每个设备执行一个单一内核，但主机将是单处理器。管理两个 OpenCL 设备的上下文如第 2.1 节中的图 2.3 所示。

### 1.3. OpenCL 的历史与目标

#### 1.3.1. 通用计算中使用 GPU 的起源

最初，称为 GPU（图形处理单元）的大规模并行处理器是为图形和游戏应用构建的。

不久，科学和工程界意识到数据并行计算在大多数科学/工程数值算法中非常普遍，因此 GPU 也可用于求解科学和工程问题的大型数值算法中计算密集的部分。这一想法促成了名为通用 GPU 或 GPGPU 的新计算学科的诞生。本章第 1.6 节讨论了几种包含数据并行计算的数值算法。

作为一种并行编程系统，OpenCL 在 MPI、OpenMP 和 CUDA 之后出现。OpenMP 中的并行区域可与 OpenCL 中的并行内核执行相比较。一个关键区别是，由于创建和管理线程的开销大，OpenMP 的可扩展性有限。在异构系统中使用的线程是轻量级的，因此适合大规模并行。与 OpenCL 最相似的是 NVIDIA 的 CUDA（统一计算驱动架构），因为 OpenCL 从 CUDA 大量借鉴了其基本特性。熟悉 CUDA 与 OpenCL 术语映射及微小编程差异的读者，会发现学习和使用 OpenCL 相对容易。

技术术语差异如表 1.1 所示。

表 1.1: CUDA 和 OpenCL 术语对比

| CUDA | OpenCL |
| --- | --- |
| Thread | 工作项 |
| Block | 工作组 |
| Grid | 索引空间 |

CUDA 和 OpenCL API 调用之间也存在类似的一对一映射。

#### 1.3.2. OpenCL 简史

OpenCL（开放计算语言）由 Apple, Inc. 发起，该公司持有其商标权。目前，OpenCL 由 Khronos Group 管理，该组织包括几家主要计算机供应商的代表。技术规范细节于 2008 年 11 月最终确定，并于同年 12 月发布供公众使用。2010 年，IBM 和 Intel 发布了它们的 OpenCL 实现。2010 年 11 月中旬，Wolfram Research 发布了带有 OpenCL 链接的 Mathematica 8。OpenCL 的实现也已由其他公司发布，包括 NVIDIA 和 AMD。OpenCL 1.2 标准稳定版的发布日期为 2011 年 11 月。

OpenCL 设计者和规范作者的主要目标之一是 OpenCL 代码的可移植性。使用 OpenCL 不局限于任何特定供应商的硬件、操作系统或内存类型。这是名为 OpenCL 的新兴标准编程系统最独特的特性。当前（2011）OpenCL 规范管理由国际组织 Khronos 负责，该组织包括 IBM、SONY、Apple、NVIDIA、Texas Instruments、AMD 和 Intel。

Khronos 管理 OpenCL C 语言和 OpenCL 运行时 API 的规范。开发和推广 OpenCL 的领导者之一是 Fixstars Corporation，该公司的主要技术重点是多核系统编程及优化其应用性能。该公司出版了第一本商业上可获得的 OpenCL 图书 [5]。

该书由五位日本软件专家编写，并已翻译成英文。目前（2011）可从 Amazon.com 购买平装本或电子书形式。在后一种形式下，该书可以使用 Kindle 阅读。

### 1.4. 异构计算机内存与数据传输

#### 1.4.1. 异构计算机内存

设备的主内存是 *全局内存*（图 1.11）。所有工作项都可以访问此内存。它是异构设备上最大但也是最慢的内存。全局内存可以由主机程序动态分配，并可由主机和设备读写。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_27_0.png)

图 1.11: 异构计算机内存。主机内存仅可由在主机上运行的进程访问。全局内存是 GPU 内存，可在 GPU 设备上运行的内核中读写。常量内存仅可用于读取操作。

*常量内存* 也可以由主机动态分配。主机可以用它进行读写操作，但设备只能读取。所有工作项都可以从中读取。如果系统有支持缓存，此内存可以很快。

*本地内存* 由工作组内的工作项共享。例如，如果两个工作项属于同一工作组，它们可以使用此内存同步其操作。本地内存不能由主机访问。

私有内存只能由每个单独的工作项访问。它们是寄存器。内核只能使用这四种设备内存。

相比之下，主机系统可以使用主机内存和设备上的全局/常量内存。如果设备是多核 CPU，则所有设备内存都是 RAM 的一部分。

#### 1.4.2. 数据传输

必须指出，特定算法所需的所有数据移动都必须由程序员使用用于不同内存之间数据传输的特殊命令显式编程。为了说明数据传输的不同情况，请考虑两个算法：用于矩阵-矩阵乘法的算法 1 和用于求解带正定矩阵 A 的线性方程组 Ax = b 的算法 2。算法 2 是一种称为共轭梯度法（CGM）的迭代过程。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_28_0.png)

图 1.12: 矩阵-矩阵乘法中的数据传输。

执行矩阵-矩阵乘法算法只需要两次数据传输操作。它们在图 1.12 中以粗箭头显示。第一次传输用于将矩阵 A 和 B 加载到设备全局内存中。第二次传输将结果矩阵 C 移动到主机 RAM，以便主机打印结果。

第二个算法是第 1.6 节讨论的共轭梯度法（CGM）。假设每次完整迭代都在 GPU 设备上计算。图 1.13 显示了算法流程。

CGM 在具有 CPU 主机和 GPU 设备的异构计算机上执行。粗箭头表示从 CPU 内存到设备全局内存的数据传输。除了最初传输矩阵 A 和向量 p 以及每次迭代后的一个位之外，CGM 算法不需要其他数据传输。

#### 1.4.3. 第四代 CUDA

NVIDIA 的 Compute Unified Device Architecture (CUDA) 的最新版本（2011 年 3 月）引入了一种称为统一虚拟寻址（UVA）的新的重要内存技术。UVA 为合并的 CPU 内存提供单一地址空间



![](img/29e9ab271849ab0a4bf7e849ca8bc15f_29_0.png)

图 1.13: CGM 算法的迭代。唯一的数据传输发生在迭代过程的最开始阶段。

和全局 GPU 内存。这一变化将简化结合 CPU 和 GPU 的编程系统，并消除主机与设备之间当前所需的数据传输。

### 1.5. 主机代码

每个 OpenCL 程序包含两个主要组件：主机代码和至少一个内核，如图 1.14 所示。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_29_1.png)

图 1.14: OpenCL 程序组件。

内核使用 OpenCL C 语言编写，并在高度并行的设备上执行。它们能带来性能提升。内核代码示例在第 2.1 节中给出。

本节描述了主机程序的结构和功能。主机代码的主要目的是管理设备。更具体地说，主机代码安排并提交内核以在设备上执行。通常，主机代码分为四个阶段：

- a) 初始化和创建上下文，
- b) 内核创建和内核执行准备，
- c) 创建命令队列和内核执行，
- d) 最终化和资源释放。

第 2 章的第 2.8 节详细介绍了这四个阶段以及主机代码结构的示例。本节是第 2 章第 2.11 节的介绍。对于刚开始学习 OpenCL 的读者来说，这一介绍可能很有用，因为主机代码的概念在其他并行编程系统中未被使用过。

#### 1.5.1. 阶段 a. 初始化和创建上下文

初始化的第一步是获取可用的 OpenCL 平台。随后进行设备选择。程序员可以查询可用设备，并选择那些能帮助当前应用程序达到所需性能水平的设备。

第二步是创建上下文。

在 OpenCL 中，设备通过上下文进行管理。请参见图 2.3，该图说明了用于管理设备的上下文。为了确定系统中设备的类型和数量，使用了一个特殊的 API 函数。所有其他步骤也通过调用运行时 API 函数来执行。因此，主机代码使用常规 C 或 C++ 语言加上 API 库运行时函数调用来编写。

#### 1.5.2. 阶段 b. 内核创建、编译和内核执行准备

此阶段包括内核创建、编译和加载。内核必须加载到全局内存中以便在设备上执行。它可以以二进制形式或源代码形式加载。

#### 1.5.3. 阶段 c. 创建命令队列和内核执行

在此阶段，创建一个命令队列。内核必须放置在命令队列中才能执行。当设备准备就绪时，命令队列头部的内核将被执行。内核执行后，结果可以从设备全局内存传输到主机内存以供显示或打印。内核可以乱序执行或按顺序执行。在乱序情况下，内核是独立的，可以以任何顺序执行。在第二种情况下，内核必须按某个固定顺序执行。

#### 1.5.4. 最终化和释放资源

计算完成后，每个代码都应执行清理操作，包括释放资源以便为下一个应用程序做准备。完整的主机代码结构如图 1.15 所示。原则上，主机代码还可以执行一些不在设备上执行的算法计算——例如，初始数据准备。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_31_0.png)

图 1.15: 主机代码结构和功能。

### 1.6. 异构计算的应用

异构计算已经在许多领域中存在。它是将多核 CPU 上的传统计算与任何其他计算设备上的计算相结合的通用图形处理单元计算的扩展。OpenCL 可用于渲染图像的实时后处理，或用于加速光线追踪引擎。该标准还用于全动态视频的实时增强，例如图像稳定或使用连续的周围帧来提高单帧的图像质量。非线性视频编辑软件可以使用 OpenCL 加速标准操作，例如，大多数视频滤镜是逐像素工作的，因此可以自然地并行化。加速基本线性代数运算的库是 OpenCL 应用程序的另一个示例。OpenCL 可以针对广泛的模拟问题，例如刚体动力学、流体和气体模拟，以及几乎任何可想象的涉及许多对象或复杂矩阵计算的物理模拟。例如，游戏物理引擎可以使用 OpenCL 实时加速刚体和软体动力学，以提高产品的图形和交互性。另一个可以大规模并行算法的领域是股票交易分析。

本节描述了几种可由 OpenCL 加速的工程和科学应用算法。这绝非 OpenCL 可加速的所有算法的详尽列表。

#### 1.6.1. 加速科学/工程应用

计算线性代数在几乎所有科学和工程应用中一直被视为应用数学的主力。超级计算机用户解决大规模问题时大量使用 Linpack 等软件系统。

代数线性方程求解器多年来一直用作测试和排名世界上最快 500 台计算机的性能基准。最新的（2010 年）TOP500 冠军是一台中国计算机，天河一号。

天河超计算机是一台异构机器。它拥有 14336 个 Intel Xeon CPU 和 7168 个 NVIDIA Tesla M2050 GPU。

冠军的 Linpack 基准性能记录约为 2.5 百万亿次浮点运算/秒（2.5×10^15 次浮点运算/秒）。如此惊人的速度在很大程度上是通过使用大规模并行 GPU 加速器实现的。一个重要问题随之产生：常用的科学和工程求解算法是否包含可以被大规模并行设备加速的组件？为了部分回答这个问题，本书本节考虑了科学家和工程师经常使用的几种数值算法。

#### 1.6.2. 共轭梯度法

第一种算法是求解代数线性方程的一种流行方法，称为共轭梯度法（CG 或 CGM）[6]。

```
x^(0) ∈ R^n given
1. x := x^(0)
2. r := b - Ax
3. p := r
4. α := ||r||^2
5. while α > tol^2:
6.   λ := α/(p^TAp)
7.   x := λp
8.   r := r - λAp
9.   p := r + (||r||^2/α)p
10.  α := ||r||^2
11. end
```

CGM 算法求解线性方程组 Ax = b，其中矩阵 A 是正定的。CGM 算法的每次迭代都需要一次矩阵-向量乘法 Ap、两次向量点积：

```
dp = x^T y = \(\sum_{i=0}^{n-1} x_i y_i\) (1.3)
```

以及三次 SAXPY 运算 z = ax + y，其中 x、y 和 z 是 n 分量向量，α 是标量。每次迭代的浮点运算总数（flops）为 \( N = n^2 + 10n \)。占主导地位的第一项由矩阵-向量乘法 \( w = Ap \) 贡献。
对于大规模问题，第一项将比第二个线性项大几个数量级。出于这个原因，我们可能会倾向于仅在设备上并行计算操作 \( w = Ap \)。
矩阵-向量乘法可以通过将 \( w \) 的元素计算为 A 的行与向量 p 的点积来并行执行。并行计算时间现在将与 2n 成正比，而不是 \( 2n^2 \)，其中 n 是向量大小。这将意味着更快的计算和更出色的可扩展性。不幸的是，CPU 和 GPU 之间共享每次迭代的计算需要在 CPU 和设备之间进行数据传输，如图 1.16 所示。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_33_0.png)

图 1.16: 带有 CPU 和 GPU 之间数据传输的 CPU+GPU 共享 CGM 执行。

在 CGM 算法中，p 和 w 的值在每次迭代中都会改变，如果 q 由 GPU 计算且 d 由 CPU 计算，则需要传输它们。矩阵 A 保持不变，无需移动。为了避免会严重降低性能的数据传输，已决定在设备上计算整个迭代。通常将 CGM 视为一种迭代方法，尽管对于大小为 n 的问题，如果使用精确算术，该方法在 n 次迭代中收敛。收敛速度取决于矩阵 A 的条件数。对于正定矩阵，条件数是 A 的最大特征值与最小特征值的比值。随着条件数趋近于 1.0，收敛速度增加。有改进 A 条件数的方法。具有改进 A 条件数的 CGM 方法称为预条件化 CGM，常用于实际应用。对预条件技术和 CGM 的其他数学方面感兴趣的读者可以在 [6] 和 [7] 中找到有用的信息。





#### 1.6.3. 雅可比法

另一种常用于求解由线性偏微分方程离散化而来的方程的线性方程组求解器是静态迭代雅可比法。在此方法中，矩阵 A 分割如下：A = L+D+U，其中 L 和 U 分别是严格下三角和上三角矩阵，D 是对角矩阵。从某个初始近似 x^0 开始，后续近似由以下公式计算得出：

$Dx^{k+1} = b - (L + U)x^k$ (1.4)

此迭代完全可并行。x 的每个元素都可以并行计算。换句话说，雅可比迭代需要一次矩阵-向量乘法，随后进行一次 SAXPY，两者均可并行化。图 1.17 展示了在异构计算机上的雅可比算法计算。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_34_0.png)

图 1.17：在异构机器上的雅可比算法计算。

在异构机器上实现雅可比迭代算法可以相较于顺序执行时间获得显著加速，因为大部分工作由大规模并行 GPU 完成。CPU 处理器必须在迭代开始前初始化计算，并持续检查解是否收敛。与雅可比迭代方法密切相关的是著名的高斯-赛德尔方法，但它不如雅可比算法容易并行化。如果两种方法都收敛，高斯-赛德尔的收敛速度是雅可比的两倍。这里存在一个有趣的两难困境。应该选择哪种算法——收敛较慢的雅可比并行算法，还是收敛更快的高斯-赛德尔方法（后者可能不易并行化并在异构机器上运行）。传统的算法评估标准可能需要一些修改，将并行性作为重要的算法属性加入。

#### 1.6.4. 幂法

此处考虑的第三种算法用于计算大矩阵的主特征值及其对应的特征向量。该算法称为幂法，仅包含两种操作，如下所示。

- 初始化 (x^0)
- 1. for k = 1, 2, ...
- 2. x^k = A x^(k-1)
- 3. x^k = x^k / max^k
- 4. 测试收敛性
- 5. 结束

幂法算法。

幂法包含两种操作：矩阵-向量乘法和向量归一化。在归一化步骤中，向量 x 的所有元素都除以其最大绝对值分量。这两个计算步骤都可以由 GPU 加速器并行执行。GPU 计算仅包括初始化步骤，以及停止和打印收敛计算。与 GPU 执行的并行操作相比，这些计算量较小。除了从 CPU 到 GPU 的一次初始数据传输外，不需要其他显著传输。假设 GPU 计算收敛性测试，如果实现收敛，它可以通过发送一位来通知 CPU。

#### 1.6.5. 蒙特卡洛方法

最后一个示例来自一大类蒙特卡洛方法。蒙特卡洛方法已应用于物理、金融市场、排队系统分析和工程等问题。由于计算密集但不需要大量通信，蒙特卡洛方法在许多高性能计算应用中备受青睐。它们也完全可并行化。出于本章的目的，考虑了用于评估多维欧几里得空间中积分的蒙特卡洛方法。该积分如公式 1.5 所示。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_35_0.png)

多维函数的积分。

问题是求解在 d 维欧几里得空间中定义的函数 f 的积分。对于多维情况，没有类似于用于一元函数的梯形法则或辛普森方法的公式。评估此类积分的蒙特卡洛方法如下：

- a) 将区域 D 包围在体积为 V 的平行六面体中，
- b) 在 d 维平行六面体内生成 n 个随机点，
- c) 计数落在 D 内的点。它们称为命中点。

假设命中点的总数为 H。现在，函数 $f$ 的积分可根据公式 1.5 估计。

$$\Theta = V \frac{H}{n}$$ (1.6)

公式 1.5 中函数 $f$ 积分的随机估计。

所述蒙特卡洛算法完全可并行，因为每个随机点的位置可以对所有点并行独立评估。如果算法使用 $n$ 次试验和 $T$ 个线程（工作项），每个线程测试 $n/T$ 个点。完成所有试验后，线程将各自的命中点数相加。这是 SPMD（单程序多数据）并行程序的经典示例。

蒙特卡洛方法已用于优化问题，例如寻找函数的优化器、模拟退火和遗传算法。这些应用的介绍可在书籍 [8] 中找到。

#### 1.6.6. 结论

一个重要的历史注记：在 20 世纪 70 年代，华盛顿州立大学的 Richard Hanson 与他的同事 C. Lawson、F. Krogh 和 D. Kincaid 一起开发并发布了标准优化的基本线性代数子程序（BLAS）。BLAS 已成为许多用于科学和工程应用的软件系统的构建模块 [7]。BLAS 操作示例列于表 1.2 中。

表 1.2：BLAS 第 1、2 和 3 级示例。

| BLAS 第 1 级 | BLAS 第 2 级 | BLAS 第 3 级 |
| :--- | :--- | :--- |
| dotprod → x^T y | $y = Ax$ | $C = AB$ |
| SAXPY → ax + y | $y = \alpha x + \beta y$ | $C = A^T B$ |
| norm2 → ||x||^2 | $A = \alpha y^T + B$ | $C = \beta T$ |
| | $A = \alpha T^T A$ | $B = \alpha T^T A$ |

BLAS 的完整列表以及线性代数软件包 LAPACK、ScaLAPACK 和基本线性代数通信子程序的描述可在 [7] 中找到。可移植并行线性代数库 LAPACK 在 [9] 中有描述。

总而言之，显而易见，通用 GPU（GPGPU）处理适用于绝大多数科学和工程数值算法。大多数科学和工程问题的数值算法都包含线性代数构建模块，例如 BLAS，其计算高度可并行化。这增强了信心，即异构计算可以并且将在科学和工程计算中获得广泛应用，在其中提高浮点运算速率和缩短求解时间至关重要。另一个显著好处是 CPU+GPU 计算的卓越可扩展性，这对于解决大规模问题必不可少。

### 1.7. 基准测试 CGM

#### 1.7.1. 简介

求解线性代数方程组 Ax = b 是应用数学中非常常见的任务。对于大型一般系统，首选方法通常是经典的高斯 A = LU 分解，但添加了用于存储数据的稀疏矩阵技术和选主元策略，以最大限度地减少矩阵填充。在某些科学/工程应用中，使用稀疏矩阵技术的任务显著减少，因为求解算法使用的是原始矩阵 A。当方程矩阵 A 为正定时会发生这种情况。对于具有正定矩阵 A 的系统，首选的求解方法是克雷洛夫算法的成员，例如共轭梯度法（CGM）。请参见第 1.6 节。CGM 是一种迭代算法，但具有有限的迭代次数 n，其中 n 是方程的数量（如果可以使用精确算术）。在现实中，预期在远少于 n 的迭代次数后即可获得足够的近似解。

#### 1.7.2. CGM 的附加描述

CGM 有两个不同的阶段。初始阶段包括步骤 1-5，迭代阶段包括步骤 6-10。在初始阶段，计算初始残差向量 r、初始搜索方向向量 p，并在步骤 5 中应用收敛性测试。步骤 6 到 9 计算新的解近似 x、新的残差向量 r 和新的搜索方向 p。每次迭代都需要计算矩阵-向量积 w = Ap，其计算复杂度为 O(n^2)。其余所有计算的计算复杂度较低，为 O(n)。它们包括两个点积和三个 SAXPY 操作 a x + y，其中 a 是标量，x 和 y 是向量。CGM 方法的收敛性取决于矩阵 A 的条件数 k_2(A) = lambda_max / lambda_min，其中 lambdas 是 A 的特征值。在 CGM 的众多应用中，有一个用于支持医疗诊断的磁共振成像 [4]。在 MRI 过程的一个版本中，CGM 方法用于求解非常大的稀疏线性代数方程组 [4]。在此应用中，提供所需图像的速度至关重要。使用异构计算可能非常有帮助，甚至是必要的。

#### 1.7.3. 异构机器

用于求解 CGM 的异构计算机包含 CPU 和设备，如表 1.3 所示。

#### 1.7.4. 算法实现与计时结果

整个 CGM 迭代在选定设备上并行计算。这是一种多内核计算，因为 CGM 算法迭代包含多个并行线性代数操作。其中包括矩阵/向量积、点积和 SAXPY。图 1.18 显示了三个执行时间。时间以秒为单位。N 是方程的数量。





### Table 1.3: Heterogeneous computer components.

| CPU |
|---|
| Name | Intel Core i7 920 |
| Number of cores | 4 |
| Number of threads per core | 2 |
| Speed | 2.67 GHz |
| Cache size | 8,192 KB |

| OpenCL view: |
|---|
| Global memory | 3,221 GB |
| Constant buffer size | 65,535 B |
| Local memory size | 32,768 B |

| Devices: |
|---|---|---|
| Device name | Tesla C2070 | Tesla C1060 |
| Device vendor | NVIDIA Corporation | NVIDIA Corporation |
| Device type | GPU | GPU |
| Device system | OpenCL 1.0 CUDA | OpenCL 1.0 CUDA |
| Max compute units | 14 | 30 |
| Max work item dimension | 3 | 3 |
| Max work item sizes | 1024/1024/64 | 512/512/64 |
| Max work group size | 1024 | 512 |
| Device max clock frequency | 1147 MHz | 1296 MHz |
| Device address bits | 32 | 32 |
| Max MemAlloc size | 1343 MB | 1823 MB |
| Global memory size | 5375 MB | 4095 MB |
| Local memory size | 48 kB | 16 kB |
| Max constant buffer size | 64 kB | 64 kB |

- 1. The sequential computation on the CPU is the longest.
- 2. In the second case, the 2-core CPU (4 logical cores) serves as the OpenCL device.
- 3. The fastest run was obtained by using the Tesla C2070 GPU as the OpenCL device.

#### 1.7.5. Conclusions

- 1. The speedup measured by the ratio of sequential to parallel execution times increases with the problem size (the number of equations). Large sets of equations benefit more than smaller ones from the highly parallel heterogeneous computation.
- 2. Computing the entire CGM iteration on the device turns out to be a good strategy. Relatively slow inter-memories data transfers between iterations were avoided. Only initial data transfer was necessary.

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_39_0.png)

Figure 1.18: Timing of three different cases of CGM computation.

- 3. An inferior alternative strategy was to compute on the device only the computationally most complex operation, the matrix/vector multiplication Ap in step 6.

Our observations in this section may apply to other similar numerical algorithms.

## Chapter 2

### OpenCL Fundamentals

### 2.1. OpenCL Overview

#### 2.1.1. What is OpenCL

OpenCL is a software system that lets programmers write a portable program capable of using all resources available in some _heterogeneous_ platform. A heterogeneous platform may include multi-core CPUs, one or more GPUs and other compute devices.

In principle, OpenCL can be used also for programming homogeneous systems such as Intel multi-core processors, where one core can be a host and the others provide improved performance by massive parallel processing.

#### 2.1.2. CPU + Accelerators

The majority of current parallel computing systems can be called hardware homogeneous. In homogeneous systems, similar computers or processors are interconnected into a single computer capable of parallel processing. The types of parallel systems include shared memory multiprocessors and clusters of whole computers. In this book, we consider the idea of parallel computation based on heterogeneity in which the system has two or more distinct types of processors: where the ordinary CPU, called the _host_, is responsible for managing functions of one or more highly parallel processors called the _devices_ (for example GPU devices controlled by a CPU host system). Devices are responsible for highly parallel processing that accelerates computation. These systems are called heterogeneous because they consist of very different types of processors.

The fundamental idea behind OpenCL is its independence from the vendor hardware and operating systems. This universality and portability has a price. The price is more programming effort and longer learning time.

#### 2.1.3. Massive Parallelism Idea

In the platform definition there is one _host_ plus one or more _compute devices_ (Fig. 2.1). Usually the host is a CPU. Every compute device is composed of one or several Compute Units (CU) that in turn are divided into Processing Elements (PE). This definition is represented in Fig. 2.1.

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_41_0.png)

Figure 2.1: The OpenCL platform model as defined by the Khronos Group.

The idea of massive parallelism in OpenCL computing is rooted in the concept of the kernel C function. Two programs, a conventional C program and the equivalent OpenCL kernel program, are presented below for comparison. The kernel program is executed on a device.

A conventional C code:

```
void Add(int n, float *a, float *b, float *c)
{
    int i;
    for(i=0; i<n; i++)
        c[i] = a[i] + b[i];
}
```

An equivalent OpenCL kernel program:

```
__kernel
void Add(
    global const float* a,
    global const float* b,
    global float* c
)
{
    int id = get_global_id(0);
    c[id] = a[id] + b[id];
}
/* execute over n work items. */
```

The name work item, in more traditional terminology, means a thread. This kernel code is executed at each point in a data parallel problem domain. For example, for computing the sum of two matrices of size 1024 by 1024, there will be 1,048,576 kernel executions. In this case the problem domain of work-items is 2 dimensional. Please note that the concept of the C-loop has been replaced by the index space id. For the above vector addition problem, only one-dimensional work items index space is needed.

#### 2.1.4. Work Items and Workgroups

A two-dimensional domain of work items is shown in Fig. 2.2. Each small square is a workgroup that may have, for example, 128x128 work items. The significance of the workgroup is that it executes together. Also, work items within a group can communicate for coordination. On the other hand, work items in different workgroups can't communicate. For example, work items in work group (0,0) and (0,1) cannot communicate.

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_42_0.png)

Figure 2.2: OpenCL 2-D work items domain.

#### 2.1.5. OpenCL Execution Model

An OpenCL program runs on a host CPU that submits parallel work to compute devices. In a data parallel case, all work items execute one kernel (a C function). In more general cases the OpenCL host program is a collection of kernels and other functions from the run time API library. The environment in which work items execute is called the context. It includes devices, memories and command queues. An OpenCL parallel execution model and context for managing compute devices is shown in Fig. 2.3.

#### 2.1.6. OpenCL Memory Structure

OpenCL memories are managed explicitly by the programmer, who has to move data from the host to device global memory, or vice versa.

**Global/Constant memories** are visible to all work-items. They are the largest and slowest memories used by devices. Constant memory is read only for the device but is read/write by the host.

**Local memory** is sharable within a workgroup. It is smaller but faster than global memory.

**Private memory** is available to individual work-items.

In addition, there is host memory on the CPU. It is important to remember that memory management is explicit and totally in the hands of the programmer, who is responsible for all data movements. Some of them, like CPU/device transfers, are very expensive. This problem can’t be overemphasized. The issue of minimizing data transfers is discussed further in sections 1.4 and B.1.4.

#### 2.1.7. OpenCL C Language for Programming Kernels

The OpenCL C language for programming kernels is a subset of ISO C99 but with some exclusions. These exclusions are: standard C99 headers, function pointers, recursion, variable length arrays and bit fields. On the other hand, there are several additions for work items and workgroups, vector types, synchronization and address space qualifiers.

OpenCL C includes also a number of built-in functions for work-item manipulation and specialized mathematical routines. Data types that can be used for programming kernels include scalars: char, short, int, long, float, bool, etc.; vector data types: different lengths and types of components; vector operations; and built-in functions.

#### 2.1.8. Queues, Events and Context

To submit a kernel for execution by a device, the host program has to create a command queue. This is done by calling an appropriate function in the OpenCL API run time library.

Once the command queue is created, the host can insert a kernel into the queue. When the device is available, it removes the kernel from the head of the queue for execution.

Fig. 2.3 shows the context, including two devices and corresponding queues. If the two kernels at the head of their respective queues are independent, they can execute in parallel on two compute devices. But if it is required that kernel A finish before kernel B can start executing, then this synchronization can be accomplished by using events. In this case, the event would be the completion of work by kernel A. The respective algorithm structure would decide if there is a need for the kernels’ execution synchronization.

When a computer contains several compute devices, it may be possible to implement task parallelism with double level parallelism. More than one kernel can execute in parallel, and each kernel executes on multiple work-items.





![](img/29e9ab271849ab0a4bf7e849ca8bc15f_44_0.png)

图 2.3: 管理设备的上下文。

#### 2.1.9. 主机程序和内核

主机使用 C/C++ 和 OpenCL 运行时 API 进行编程。设备运行用 OpenCL C 编写的内核。图 2.4 显示了用于编程符合 OpenCL 平台标准的异构计算机的语言。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_44_1.png)

图 2.4: 主机和设备编程语言。

#### 2.1.10. OpenCL 中的数据并行

在检查了最常用的科学和工程计算算法后，很明显其中许多包含数据并行组件。这一观察为开发 GPU 处理器（GPGPU）的通用应用提供了理由和动力。第 1.6 节介绍了几个示例。

在数据并行计算中，一个内核（一个 C 函数）在多个数据集上运行。在这种情况下，OpenCL 为在计算单元（CU）上运行的每个工作组创建一个 ID，并为在处理单元（PE）上运行的每个工作项创建一个 ID。一个或多个计算设备和主机共同构成 OpenCL 平台架构。异构计算机内存结构在第 1.4 节中有更详细的讨论。

#### 2.1.11. OpenCL 中的任务并行

在算法包含并行任务的情况下，不同的内核在不同的计算单元或处理单元上执行。在这种情况下，工作组的数量和工作项的数量均为一。使用任务并行会由于负载不平衡而产生效率损失的潜在风险。这个问题在数据并行处理中不存在，其中所有任务在计算上是相同的，但使用不同的数据集。任务并行处理可以通过创建多个内核来实现，但程序员必须意识到工作负载平衡问题。

### 2.2. 如何开始使用 OpenCL

需要对术语进行澄清。OpenCL 标准为书中使用的多个术语提供了定义。最重要的是 [10]：

**程序**
OpenCL 程序由一组内核组成。程序还可能包含由 **内核** 函数调用的辅助函数和常量数据。

**应用程序**
在主机和 OpenCL 设备上运行的程序的组合。

**缓冲区对象**
存储字节线性集合的内存对象。缓冲区对象可使用指针在设备上执行的内核中访问。缓冲区对象可以由主机使用 OpenCL API 调用进行操作。

OpenCL 允许在异构环境中进行计算，因此自然地定义了标准的多个级别——平台、运行时和编译器。OpenCL 标准将这三个组件定义为 [10]：

**OpenCL 平台层**
平台层允许主机程序发现 OpenCL 设备及其功能并创建上下文。

**OpenCL 运行时**
运行时允许主机程序在创建上下文后对其进行操作。

**OpenCL 编译器**
OpenCL 编译器创建包含 OpenCL 内核的程序可执行文件。由编译器实现的 OpenCL C 编程语言支持 ISO C99 语言的一个子集，并带有并行扩展。

OpenCL 库通常包含在硬件驱动程序中。OpenCL 应用程序不需要任何特殊编译器。编写 OpenCL 应用程序的首选语言是 C 或 C++，但也可以将此技术与任何支持链接到二进制库的语言一起使用。有许多其他语言的封装库。最重要的有：

- JOCL - 使 Java 应用程序能够使用 OpenCL 的库 [11]。
- PyOpenCL - Python 编程语言的 OpenCL 绑定 [12]。
- Ruby-OpenCL - Ruby 的绑定 [13]。

OpenCL 程序通常由驱动程序中包含的编译器在应用程序运行时编译。也有可能存储已编译的程序，但它只能在编译它的硬件上工作。此功能旨在缓存程序以加快应用程序启动时间，并用于嵌入式解决方案。

#### 2.2.1. 头文件

在大多数情况下，只需包含一个头文件 – cl.h 或 cl.hpp。为方便起见，提供了 opencl.h 头文件；它包含所有 OpenCL 头文件。

包含特定于平台的定义和宏的标准文件称为 cl_platform.h。该文件还包含类型定义。

cl.h 头文件包含所有基本 API 调用定义。它还包含 cl_platform.h，因此也包含特定于平台的定义。还有用于 API 调用的错误代码、类型和常量值的定义。

许多应用程序仅使用此头文件。如果应用程序仅使用不带扩展的核心 OpenCL API，则使用 cl.h 头文件是一个完美的解决方案。

下一个头文件是 cl_ext.h。该文件包含不需要实现的扩展。这些扩展是特定于供应商的。目前有专门针对 AMD、Apple 和 NVIDIA 硬件的函数。

如果应用程序需要 DirectX 连接，则应包含头文件 cl_d3d10.h。该头文件包含标准扩展函数定义。此头文件中最重要的函数专门用于与 DirectX 共享 OpenCL 内存缓冲区，因此应用程序无需通过 PCIe 总线传输内存。

头文件 cl_gl.h 和 cl_gl_ext.h 包含用于 OpenGL 的 OpenCL 扩展。第一个包含标准定义，第二个包含通常仅在某些特定实现上可用的特定于供应商的扩展。这些头文件定义了与 cl_d3d10.h 中的函数类似的函数。其中大多数用于在 OpenCL 和 OpenGL 之间交换纹理数据。

文件 cl.hpp 包含用于 C++ 编写的应用程序的宏、函数和类定义。这个文件实际上是一个封装库。包含调用标准 C OpenCL API 的内联方法的类定义。这个头文件广泛使用 C++ 语言特性，因此几乎每个熟悉这种编程语言的程序员都将节省原本用于编写此类封装库的时间。这对 C++ 程序员非常方便，因为它提供了官方、一致且文档齐全的 API。

包含核心 OpenCL 头文件的常用方式在清单 2.1 中针对 C 语言所示，在清单 2.2 中针对 C++ 语言所示。本书中的大多数示例都使用此头文件。

```
#if defined(__APPLE__) || defined(__MACOSX)
#include <OpenCL/cl.h>
#else
#include <CL/cl.h>
#endif
```

清单 2.1: OpenCL 应用程序的常见包含部分 – C 代码。

```
#if defined(__APPLE__) || defined(__MACOSX)
#include <OpenCL/cl.hpp>
#else
#include <CL/cl.hpp>
#endif
```

清单 2.2: OpenCL 应用程序的常见包含部分 – C++ 代码。

#### 2.2.2. 库

OpenCL 允许在一个系统上存在和使用多个实现。只有一个名为 OpenCL 的动态链接库文件。该库包含允许应用程序获取可用 OpenCL 平台列表并选择一个的函数。不同的 OpenCL 实现可以使用不同的库名，但应用程序需要链接到 libOpenCL 或 OpenCL.dll 或 OpenCL.framework – 或者任何受支持的库格式。

#### 2.2.3. 编译

OpenCL 与平台无关，不需要任何额外编译器。程序员为了成功编译其应用程序必须执行的唯一操作是将其与 OpenCL 库链接。常见的库名是 OpenCL，带有针对给定操作系统的适当前缀和后缀。在不同操作系统上使用免费编译器的示例编译如下：

1. Linux 上的示例编译是：

   gcc SomeExample.c -o SomeExample -lOpenCL

2. Windows MinGW 上的编译将如下所示：

   gcc SomeExample.c -o SomeExample \
   -lOpenCL -static-libstdc++ -static-libgcc

3. Mac 上的编译将是：

   gcc SomeExample.c -o SomeExample -framework OpenCL

### 2.3. 平台和设备

为了描述 OpenCL 上下文和此标准的许多其他元素，必须引入一些术语。OpenCL 标准将平台定义为：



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

#### 2.3.1. OpenCL 平台属性

OpenCL API 允许用户通过 clGetPlatformInfo API 调用获取每个平台的信息。示例可见于清单 2.4。

示例中使用了静态缓冲区，但对于实际应用程序，应动态分配缓冲区。函数 clGetPlatformInfo 将缓冲区（在示例中名为 ret）填充为指定平台参数对应的值。示例中使用了所有可用的 OpenCL 1.2 参数。最常用的常量是 CL_PLATFORM_VERSION 和 CL_PLATFORM_EXTENSIONS。第一个提供标识给定平台的版本字符串。该字符串的格式必须为：OpenCL<space><major_version>.<minor_version><space><platform-specific information>

对于实现 OpenCL 1.2 标准的平台，<major_version>.<minor_version> 必须为 1.2。当应用程序使用之前版本中不可用的某些 OpenCL 标准功能时，此平台版本非常重要。这种方法允许检查给定应用程序的系统要求是否满足。

第二个平台参数 CL_PLATFORM_EXTENSIONS 允许检查可用的扩展。通常情况是检查平台是否支持双精度计算。扩展列表作为以 null 结尾的字符串返回。也可以列出特定于实现的扩展。

CL_PLATFORM_PROFILE 允许检查实现配置文件。配置文件可以是 FULL_PROFILE 或 EMBEDDED_PROFILE。第一个指示给定平台实现完整的 OpenCL 标准。这不提供任何支持扩展的信息，但保证每个标准功能都可用。第二种配置文件类型用于手持设备或嵌入式系统上可用的小型实现。它必须实现 OpenCL 标准的特定子集。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_50_0.png)

图 2.6: FULL_PROFILE 和 EMBEDDED_PROFILE 之间差异的图形说明。

最显著的区别是，嵌入式配置文件不需要包含 OpenCL 编译器。本书专注于完整配置文件，因为它涵盖了最广泛的应用范围。

#### 2.3.2. 平台提供的设备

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




在测试软件时，当需要验证 OpenCL 程序的正确性而非性能时。

该位字段在上下文初始化期间也会使用；此过程的示例和描述在 2.5 节中有说明。不同设备类型还有更详细的描述。

```
cl_int clGetDeviceInfo ( cl_device_id device, cl_device_info param_name,
size_t param_value_size, void *param_value, size_t *param_value_size_ret );
Get information about an OpenCL device.
```

每个设备都附带一组属性。可以使用 clGetDeviceInfo 获取此信息。清单 2.5 中的示例展示了此函数的用法。此信息旨在供 OpenCL 应用程序为其目的选择最佳设备。此信息也可以展示给最终用户，允许他手动选择要用于计算的设备。

查询平台和设备的完整示例在附带的磁盘上。此程序的示例输出可以在清单 2.6 中看到。此示例显示，来自不同公司的两个 OpenCL 平台可以共存。列出的是来自 AMD 的 CPU 和来自 NVIDIA 的 GPU。

```
1 There are 2 platforms.
2
3 Platform 0
4 CL_PLATFORM_VENDOR: Advanced Micro Devices, Inc.
5 CL_PLATFORM_NAME: ATI Stream
6 CL_PLATFORM_VERSION: OpenCL 1.1 ATI-Stream-v2.3 (451)
7 CL_PLATFORM_PROFILE: FULL_PROFILE
8 CL_PLATFORM_EXTENSIONS: cl_khr_icd cl_amd_event_callback cl_amd_offline_devices
9 Platform 0, device 0
10 CL_DEVICE_NAME: AMD Phenom(tm) II X2 550 Processor
11 CL_DEVICE_VENDOR: AuthenticAMD
12 CL_DEVICE_MAX_COMPUTE_UNITS: 2
13 CL_DEVICE_MAX_CLOCK_FREQUENCY: 3100
14 CL_DEVICE_LOCAL_MEM_SIZE: 32768
15 CL_DEVICE_GLOBAL_MEM_SIZE: 1073741824
16
17 Platform 1
18 CL_PLATFORM_VENDOR: NVIDIA Corporation
19 CL_PLATFORM_NAME: NVIDIA CUDA
20 CL_PLATFORM_VERSION: OpenCL 1.0 CUDA 4.0.1
21 CL_PLATFORM_PROFILE: FULL_PROFILE
22 CL_PLATFORM_EXTENSIONS: cl_khr_byte_addressable_store cl_khr_icd cl_khr_gl_sharing cl_nv_compiler_options cl_nv_device_attribute_query cl_nv_pragma_unroll
23 Platform 1, device 0
24 CL_DEVICE_NAME: GeForce GT5 250
25 CL_DEVICE_VENDOR: NVIDIA Corporation
26 CL_DEVICE_MAX_COMPUTE_UNITS: 16
27 CL_DEVICE_MAX_CLOCK_FREQUENCY: 1836
28 CL_DEVICE_LOCAL_MEM_SIZE: 16384
29 CL_DEVICE_GLOBAL_MEM_SIZE: 536150916
```

### 2.4. OpenCL 平台 – C++

本节中的示例与 2.3 节中展示的示例类似。与平台定义和一些常量值相关的细节在 2.3 节中，因此此处不再详细描述。

在 OpenCL C++ API 中，可以使用 cl::Platform::get() 方法获取平台列表。该方法将 cl::Platform 的向量设置为可用平台的列表。清单 2.7 中有一个显示平台数量的主机代码示例。

```
static cl_int cl::Platform::get ( VECTOR_CLASS<Platform>*platforms );
Retrieves the list of available platforms.
```

可以使用 cl::Platform::getInfo 方法检索每个平台的信息。该方法是一个模板，并根据模板类型名称返回信息。清单 2.8 中的代码将平台详细信息打印到标准输出。请注意，与本示例的 C 版本（清单 2.4）相反，C++ 代码不涉及任何辅助变量——使代码更加清晰。

```
cl_int cl::Platform::getInfo ( cl_platform_info name, STRING_CLASS *param );
Gets specific information about the OpenCL platform.
```

可以使用 cl::Platform::getDevices() 方法获取平台的可用设备列表。该方法选择与所选设备类匹配的设备，并将它们放入 cl::Device 值的向量中。向量作为指针提供。清单 2.9 中的示例展示了如何打印平台中可用设备的列表，并附有每个设备的简短描述。变量 p 是 cl::Platform 类的对象。由于 CL_DEVICE_TYPE_ALL，此代码选择任何类型的设备。然后它显示方法返回的信息

```
std::vector < cl::Platform > platforms;
cl::Platform::get(&platforms);
std::cout << "There are " << platforms.size() << " platforms." << std::endl <<
std::endl;
```

清单 2.7: 获取可用平台列表 – C++ 代码。

```
1 std::cout << "CL_PLATFORM_VENDOR: " <<
2 platforms[j].getInfo<CL_PLATFORM_VENDOR>() << std::endl;
3 std::cout << "CL_PLATFORM_NAME: " <<
4 platforms[j].getInfo < CL_PLATFORM_NAME > () << std::endl;
5 std::cout << "CL_PLATFORM_VERSION: " <<
6 platforms[j].getInfo < CL_PLATFORM_VERSION > () << std::endl;
7 std::cout << "CL_PLATFORM_PROFILE: " <<
8 platforms[j].getInfo < CL_PLATFORM_PROFILE > () << std::endl;
9 std::cout << "CL_PLATFORM_EXTENSIONS: " <<
10 platforms[j].getInfo < CL_PLATFORM_EXTENSIONS > () << std::endl;
```

清单 2.8: 获取平台信息 – C++ 示例

**cl::Device::getInfo**。模板类型名称决定获取什么信息。

```
cl_int cl::Platform::getDevices ( cl_device_type type, VECTOR_CLASS<Device>
*devices );
Retrieves the list of available devices on the OpenCL platform.
```

```
template <typename T> cl_int cl::Device::getInfo ( cl_device_info name,
T *param );
Gets specific information about an OpenCL device.
```

### 2.5. 用于管理设备的 OpenCL 上下文

本节重点介绍 OpenCL 上下文的创建和管理。OpenCL 上下文为执行计算提供了一种一致的方式。上下文可以被视为异构环境中计算的抽象。计算所需的每个可想象的对象都可用。OpenCL 标准将上下文定义为：

> **上下文**
> 
> 内核执行的环境以及定义同步和内存管理的域。上下文包含一组设备、这些设备可访问的内存、相应的属性以及一个或多个命令队列，用于调度内核或内存对象操作的执行。[10]

上下文中的每个设备可以通过内存缓冲区与同一上下文中的其他设备通信。缓冲区可以共享。不同上下文之间没有直接的内存传输方法。相同的内核代码可以编译为上下文中任何或所有设备。这种结构允许更好地适配

```
std::vector < cl::Device > devices;
p.getDevices(CL_DEVICE_TYPE_ALL, &devices);
if (devices.size() > 0) {
for (size_t j = 0; j < devices.size(); j++) {
std::cout << "Platform " << index << ", device " << j << std::endl;
std::cout << "CL_DEVICE_NAME: " << devices[j].getInfo<CL_DEVICE_NAME>() << std::endl;
std::endl;
std::cout << "CL_DEVICE_VENDOR: " << devices[j].getInfo<CL_DEVICE_VENDOR>() << std::endl;
std::cout << "CL_DEVICE_MAX_COMPUTE_UNITS: " << devices[j].getInfo<CL_DEVICE_MAX_COMPUTE_UNITS>() << std::endl;
std::cout << "CL_DEVICE_MAX_CLOCK_FREQUENCY: " << devices[j].getInfo<CL_DEVICE_MAX_CLOCK_FREQUENCY>() << std::endl;
std::cout << "CL_DEVICE_LOCAL_MEM_SIZE: " <<
devices[j].getInfo < CL_DEVICE_LOCAL_MEM_SIZE > () << std::endl;
std::cout << "CL_DEVICE_GLOBAL_MEM_SIZE: " <<
devices[j].getInfo < CL_DEVICE_GLOBAL_MEM_SIZE > () << std::endl;
}
}
```

清单 2.9: 获取每个平台的可用设备列表及一些基本描述 – C++ 代码。

现有硬件中的计算——例如，某些算法在 CPU 上执行得更快，而其他算法在 GPU 上执行得更快。图 2.7 显示了上下文中不同 OpenCL 对象的图形说明。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_55_0.png)

图 2.7: 在一个主机上定义的多个上下文。

尽管缓冲区可以在不同类型的设备之间共享，但程序员必须意识到，实际数据可能会通过 PCI-E 总线或系统总线传输以传递到不同设备。OpenCL 标准仅为这种结构提供抽象，不同的实现可以为其提供不同的解决方案。

请注意，在图 2.7 中，一个主机上有多个上下文。这种结构是可能的，因为 OpenCL 标准不限制主机程序创建的上下文数量。当有多个平台可用于不同硬件时，这最有用。

#### 2.5.1. 不同类型的设备

OpenCL 定义了枚举类型 cl_device_type。此类型用于设备分类，包含以下值：CL_DEVICE_TYPE_CPU、CL_DEVICE_TYPE_GPU、CL_DEVICE_TYPE_ACCELERATOR、CL_DEVICE_TYPE_DEFAULT、CL_DEVICE_TYPE_CUSTOM 和 CL_DEVICE_TYPE_ALL。

每种设备都匹配 CL_DEVICE_TYPE_ALL。当需要选择所有设备时，这通常被使用。CL_DEVICE_TYPE_DEFAULT 用于选择系统中的默认设备。它主要用于原型软件。OpenCL 实现决定哪个设备是默认设备，因此不应在高质量软件中使用。

#### 2.5.2. CPU 设备类型

CL_DEVICE_TYPE_CPU 对应于主机中的中央处理器。标准将其定义为：

> 作为主机处理器的 OpenCL 设备：主机处理器运行 OpenCL 实现，可以是单核或多核 CPU。[10]

这是执行主机代码的同一设备。它能够执行与任何其他 OpenCL 设备相同的内核，但它还提供了一种非常方便且高效的共享内存缓冲区的方式。

该设备可以直接访问主机内存。OpenCL 缓冲区可以使用主机内存作为存储，该存储可以直接从主机代码和设备代码访问。

CPU 设备甚至可以用于普通的顺序算法。在某些情况下，通过 OpenCL CPU 设备执行的代码可以比作为主机代码实现的相同算法运行得更快。这是因为 OpenCL 编译器可以针对给定硬件调整 OpenCL 程序。OpenCL 实现可以由提供 CPU 的同一公司创建，因此它可以包含针对优化的其他 CPU 不可用的某些功能的知识。如果主机 C 编译器中未启用任何优化，那么 OpenCL 实现中嵌入的编译器几乎可以肯定会生成更快的代码。




#### 2.5.3. GPU 设备类型

OpenCL 规范将 GPU 定义为：

```
`CL_DEVICE_TYPE_GPU`
```

一个是 GPU 的 OpenCL 设备。这里的意思是，该设备也可用于加速 OpenGL 或 DirectX 等 3D API。[10]

与 `CL_DEVICE_TYPE_GPU` `cl_device_type` 匹配的设备通常是显卡。这些设备在顺序算法执行方面不如 CPU 快，但在大规模并行任务中可以非常高效。GPU 从定义上也可以加速 OpenGL 或 Direct3D 等 3D API。

这种设备允许高度并行的内核执行。在本书撰写时可用的硬件中，GPU 能够并行执行超过 3000 个工作项。这使得标准代数算法的运行速度比在 CPU 上快多倍。例如，对于小于 54x54 的矩阵，矩阵乘法可以在 O(n) 时间内完成，或者对于小于 3000 大小的向量，点积可以在 O(1) 时间内完成。

GPU 设备的另一个特性是，它通常允许 OpenCL 与 OpenGL 和 DirectX 等图形标准之间进行协作。纹理和其他数据可以占据 GPU 内存中的区域，这些区域可以在 OpenCL 程序和图形 API 之间共享。此功能不仅允许通用计算，还允许快速图像处理，结果可以实时查看。

还有一类设备是 `CL_DEVICE_TYPE_GPU` 但不允许向显示器输出视频。这违背直觉，但不违背定义。某些 Tesla 加速卡不向屏幕输出图形，但支持 OpenGL 和 DirectX，因此按定义它们是 GPU。

#### 2.5.4. 加速器

加速器是专用的 OpenCL 处理器。按定义，加速器是：

```
`CL_DEVICE_TYPE_ACCELERATOR`
```

专用 OpenCL 加速器（例如 IBM CELL Blade）。这些设备使用外设互连（如 PCIe）与主机处理器通信。[10]

这些是不支持图形加速且不是主机上的处理器的设备。此设备类型仅用于计算。与其他两种设备类型的这种区别是必要的，因为加速器不使用与主机上 CPU 相同的地址空间，且无法与图形库协作。它仅用于计算，别无他用。

#### 2.5.5. 不同设备类型 – 摘要

程序员在选择特定设备类型之前应考虑算法构建。CPU 最适合在 OpenMP 或线程上运行的传统算法。大规模并行计算（如大型矩阵操作或粒子计算）可以在 GPU 或 ACCELERATOR 上快速运行。如果应用程序在图形生成阶段之一使用 OpenCL，那么 GPU 是最佳选择。

读者应注意，设备类型不提供关于给定设备性能的任何信息。此信息可以通过基准测试等方式获得。有时，让最终用户决定使用哪个可用设备是良好的做法。设备类型应作为应用程序关于硬件功能和架构的信息使用。设备类型重要的最常见情况是 OpenCL 用于图形滤波器时——GPU 是最佳选择，因为它允许与图形 API 协作。

#### 2.5.6. 按设备类型初始化上下文

创建 OpenCL 上下文的最简单方法是使用函数 **clCreateContextFromType**。以这种方式创建上下文的示例函数可见于清单 2.10。当所选类别中的任何设备都能高效执行算法计算或原型设计应用程序时，通常使用此方法。

```
cl_context clCreateContextFromType ( const cl_context_properties *properties, cl_device_type device_type, void (CL_CALLBACK *pfn_notify)(const char *errinfo, const void *private_info, size_t cb, void *user_data), void *user_data, cl_int *errcode_ret);
```

此函数允许选择一类设备并将其包含在新创建的上下文中。设备类型（示例中的 _devtype_）可以是一个或多个通过“OR”运算符连接的设备类型。例如，参数 _devtype_ 可以是 CL_DEVICE_TYPE_GPU | CL_DEVICE_TYPE_ACCELERATOR 或 CL_DEVICE_TYPE_ALL。不同设备类型已在 2.5.1 节中描述。

此函数还需要一个 cl_context_properties 数组用于上下文设置。该数组指定上下文属性名称及其对应值的列表。每个属性名称后紧跟相应的期望值。列表以 0 终止 [10]。如果此参数为 NULL，则此函数的行为取决于具体实现。某些 OpenCL 实现不允许此处为 NULL 值。在示例中，列表仅包含平台标识符。OpenCL 1.2 接受多个其他可能的属性，这些属性允许 OpenCL 与 OpenGL 或 DirectX 等其他库更好地协作。其中一些属性将在 3.4 节中描述。

平台 ID 通过函数 **clGetPlatformIDs** 获得。此函数用于获取可用平台列表。在示例中，它将平台列表写入数组 _platforms_。大小受 _i_+1 限制，因为平台通过其在平台列表中的索引来选择。

请注意，平台为上下文提供环境。不可能在一个上下文中包含来自不同平台的设备。

函数 **clCreateContextFromType** 的最后三个参数负责选择回调函数和错误代码。出于简单性考虑，示例中未检查错误代码。错误处理在 2.7 节中描述。

```
cl_context createContextFromType(cl_device_type devtype, int i) {
    cl_context context;
    cl_platform_id *platforms;
    cl_uint platforms_n;
    cl_context_properties cps [3] = { 0, 0, 0 };
    platforms = (cl_platform_id*)malloc(sizeof(cl_platform_id) * (i + 1));
    clGetPlatformIDs(i + 1, platforms, &platforms_n);
    cps [0] = CL_CONTEXT_PLATFORM;
    cps [1] = (cl_context_properties)platforms [i];
    context = clCreateContextFromType(cps, devtype, NULL, NULL, NULL);
    free(platforms);
    return context;
}
```

清单 2.10: 使用 clCreateContextFromType 初始化 OpenCL 上下文

```
cl_context createContextFromIndex(int pidx, int didx) {
    cl_context context;
    cl_platform_id *platforms;
    cl_device_id *devices;
    cl_context_properties cps [3] = { 0, 0, 0 };
    devices = (cl_device_id *)malloc(sizeof(cl_device_id) * (didx + 1));
    platforms = (cl_platform_id *)malloc(sizeof(cl_platform_id) * (pidx + 1));
    clGetPlatformIDs(pidx + 1, platforms, NULL);
    clGetDeviceIDs(platforms[pidx], CL_DEVICE_TYPE_ALL, didx + 1, devices, NULL);
    cps [0] = CL_CONTEXT_PLATFORM;
    cps [1] = (cl_context_properties)platforms [pidx];
    context = clCreateContext(cps, 1, &devices [didx], NULL, NULL, NULL);
    free(devices);
    free(platforms);
    return context;
}
```

清单 2.11: 使用 clCreateContext 初始化 OpenCL 上下文

#### 2.5.7. 按特定设备初始化上下文

创建 OpenCL 上下文的另一种方法是使用函数 clCreateContext。此函数获取设备列表和选定平台，以生成配置好的 OpenCL 上下文。

```
cl_context clCreateContext ( const cl_context_properties *properties, cl_uint num_devices, const cl_device_id *devices, void (CL_CALLBACK *pfn_notify)(const char *errinfo, const void *private_info, size_t cb, void *user_data), void *user_data, cl_int *errcode_ret );
```

创建 OpenCL 上下文。

创建带有一个设备的上下文的示例辅助函数 createContextFromIndex 可见于清单 2.11。在此示例中，参数 pidx 是平台列表上的平台索引，参数 didx 是平台内的设备索引。OpenCL 标准未指定设备 ID 的顺序在查询之间是否保持不变。在示例中，出于简单性考虑做出了此假设。在大多数 OpenCL 实现中，它是这样工作的。对于生产软件，最佳方法是在配置文件中保存所选设备的名称，并将其与后续调用中的 devname 进行比较：

```
clGetDeviceInfo(dev[i], CL_DEVICE_NAME, 1024, devname, NULL);
```

在清单 2.11中，可用平台 ID 列表通过 clGetPlatformIDs 获得。它将此列表存储在数组 platforms 中，大小为 pidx+1。

数组 devices 使用函数 clGetDeviceIDs 填充所选平台的设备 ID。此列表大小为 didx+1。

因此，所选平台和设备的 ID 分别是 platforms[pidx] 和 devices[didx]。这些值用作 clCreateContext 函数的参数。ID 数组 platforms[pidx] 通过类型为 cl_context_properties 的数组 cps 间接传递。clCreateContext 函数的第一个参数与 clCreateContextFromType 函数中的相同——上下文属性。第二个参数是所选设备 ID。最后三个参数可用于错误处理，但在示例中设置为 NULL。错误处理在 2.7 节中描述。

上下文创建后，上下文中的所选设备保持不变。无法向上下文添加设备，也无法从中删除任何设备。

#### 2.5.8. 获取上下文信息

函数 clGetContextInfo 用于获取 OpenCL 上下文的信息。在给定上下文中显示设备列表的示例可见于清单 2.12。函数 clGetContextInfo 获取枚举常量值以确定要检索哪个参数。在示例中，有两个——CL_CONTEXT_NUM_DEVICES 和 CL_CONTEXT_DEVICES。第一个表示应检索上下文中包含的设备数量，第二个用于查询设备 ID 列表。

```
cl_int clGetContextInfo ( cl_context context, cl_context_info param_name,
size_t param_value_size, void *param_value, size_t *param_value_size_ret);
Query information about a context.
```

上下文中的设备数量用于设置存储设备 ID 列表的数组大小。循环用于使用 clGetDeviceInfo 显示每个设备的一些基本信息。





```c
void listDevicesInContext(cl_context context) {
    int i;
    cl_device_id *devices;
    cl_uint devices_n = 0;
    clGetContextInfo(context, CL_CONTEXT_NUM_DEVICES, sizeof(devices_n), &devices_n,
                     NULL);
    if (devices_n > 0) {
        char ret[1024];
        devices = (cl_device_id *)malloc(sizeof(cl_device_id) * (devices_n + 1));
        clGetContextInfo(context, CL_CONTEXT_DEVICES, devices_n * sizeof(cl_device_id),
                         devices, NULL);
        for (i = 0; i < devices_n; i++) {
            printf("Device %d\n", i);
            clGetDeviceInfo(devices[i], CL_DEVICE_NAME, 1024, ret, NULL);
            printf("\tCL_DEVICE_NAME: %s\n", ret);
            clGetDeviceInfo(devices[i], CL_DEVICE_VENDOR, 1024, ret, NULL);
            printf("\tCL_DEVICE_VENDOR: %s\n", ret);
        }
        free(devices);
    }
}
```

## 清单 2.12: 在 OpenCL 上下文中列出设备

### 2.6. 用于管理设备的 OpenCL 上下文 – C++

本节的示例与第 2.5 节中的示例类似。表示 C++ 中 OpenCL 上下文的类是 cl::Context。

上下文创建的第一个示例可见于清单 2.13。该清单包含一个名为 createContextFromType 的函数，该函数接受两个参数。第一个参数是设备类型，可以是 OpenCL 支持的任何设备类型：

- CL_DEVICE_TYPE_GPU
- CL_DEVICE_TYPE_CPU
- CL_DEVICE_TYPE_ACCELERATOR
- CL_DEVICE_TYPE_ALL
- CL_DEVICE_TYPE_DEFAULT
- CL_DEVICE_TYPE_CUSTOM

第二个参数是 OpenCL 平台的索引。

示例函数使用 cl::Platform::get 将可用平台列表插入到 cl::Platform 值的向量中——在示例中，此向量名为 platforms。然后，使用构造函数 cl::Context 创建上下文。数组 cps 存储与清单 2.10 示例中相同类型的值——以零结尾的 cl_context_properties 值列表。CL_CONTEXT_PLATFORM 表示下一个值是所选平台。

```cpp
cl::Context createContextFromType(cl_device_type devtype, int i) {
  std::vector<cl::Platform> platforms;
  cl::Platform::get(&platforms);
  cl_context_properties cps[3] =
    { CL_CONTEXT_PLATFORM, (cl_context_properties)(platforms[i]()), 0 };
  return cl::Context(devtype, cps);
}
```

## 清单 2.13: 使用 clCreateContextFromType 初始化 OpenCL 上下文

```cpp
cl::Context createContextFromIndex(int pidx, int didx) {
  std::vector<cl::Device> devices;
  std::vector<cl::Device> device;
  std::vector<cl::Platform> platforms;
  cl::Platform::get(&platforms);
  platforms[pidx].getDevices(CL_DEVICE_TYPE_ALL, &devices);
  cl_context_properties cps[3] =
    { CL_CONTEXT_PLATFORM, (cl_context_properties)(platforms[pidx])(), 0 };
  device.push_back(devices[didx]);
  return cl::Context(device, cps, NULL, NULL);
}
```

## 清单 2.14: 使用 clCreateContext 初始化 OpenCL 上下文

上下文创建的第二个示例可见于清单 2.14。它展示了函数 createContextFromIndex，该函数在平台列表中索引为 pidx 的平台上创建一个上下文。该上下文将仅包含一个设备，该设备由给定平台的设备列表中的设备索引 didx 选定。方法 cl::Platform::getDevices 填充 cl::Device 值的向量。它是所考虑平台上存在的所有设备的列表。在下一步中，所选设备被添加到向量 device 中，因此该向量将仅包含一个设备。然后，使用构造函数 cl::Context 创建上下文。请记住，OpenCL 上下文可以包含多个设备。如果本示例中的向量 device 包含更多设备，则上下文将随它们一起创建。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_62_0.png)

考虑一个示例函数，它显示清单 2.15 中上下文中存在的设备列表。获取 OpenCL 上下文中存在的设备列表可以使用带有类型名 CL_CONTEXT_DEVICES 的模板方法 cl::Context::getInfo 来完成。返回的 cl::Device 元素向量与传递给构造函数 cl::Context 的列表相同。每个设备的信息

```cpp
void listDevicesInContext(cl::Context &context){
  std::vector<cl::Device> devices = context.getInfo<CL_CONTEXT_DEVICES>();
  if (devices.size() > 0) {
    for (size_t j = 0; j < devices.size(); j++) {
      std::cout << "Device " << j << std::endl;
      std::cout << "CL_DEVICE_NAME: " <<
        devices[j].getInfo<CL_DEVICE_NAME>() << std::endl;
      std::cout << "CL_DEVICE_VENDOR: " <<
        devices[j].getInfo<CL_DEVICE_VENDOR>() << std::endl;
    }
  }
}
```

## 清单 2.15: 在 OpenCL 上下文中列出设备

在 for 循环中显示。每个设备的基本信息是使用带有适当属性名的模板方法 cl::Device::getInfo 获得的。请注意，cl::Context::getInfo 方法也可用于获取有关 OpenCL 上下文的任何其他信息。

> cl::Context::getInfo
> 
> template <typename T>cl_int cl::Context::getInfo (
>   cl_context_info name,
>   T *param );
> 
> 获取有关 OpenCL 上下文的特定信息。

### 2.7. 错误处理

每个编写良好的应用程序都必须处理错误。OpenCL 提供了接收函数退出状态的方法。OpenCL C++ API 提供了更复杂的错误处理方式，但 C 和 C++ 都为应用程序提供了足够的信息。

#### 2.7.1. 检查错误代码

处理错误最传统且最直接的方法是检查被检查函数返回的值。此方法同时存在于 C 和 C++ OpenCL API 中。OpenCL 中几乎每个函数或方法都可以返回错误代码。清单 2.16 和 2.17 中的代码展示了这种错误处理方法。这段常用代码片段创建 OpenCL 程序对象。错误代码存储在值 err 中。CL_SUCCESS 表示一切正常。示例中还可见其他错误代码 – CL_INVALID_CONTEXT、CL_OUT_OF_RESOURCES 和 CL_OUT_OF_HOST_MEMORY。错误代码具有自解释的名称。例如，CL_OUT_OF_HOST_MEMORY 表示主机没有足够的空闲内存来执行请求的操作。错误代码收集在头文件 cl.h 中。在 C++ API 中，错误

```c
program = clCreateProgramWithSource(context, 1, (const char **)&appsource, &size,
    &err);
if (err != CL_SUCCESS) {
    printf("ERROR: ");
    switch (err) {
    case CL_INVALID_CONTEXT:
        printf("Context is not a valid context.\n");
        break;
    case CL_OUT_OF_RESOURCES:
        printf("There is a failure to allocate resources required by the OpenCL implementation on the device.\n");
        break;
    case CL_OUT_OF_HOST_MEMORY:
        printf("There is a failure to allocate resources required by the OpenCL implementation on the host.\n");
        break;
    }
    return NULL;
}
```

## 清单 2.16: 使用错误代码进行错误处理 – C 版本

处理方式是默认的，但可以关闭此方式并使用异常。

```cpp
program = cl::Program(context, sources, &err);
if (err != CL_SUCCESS) {
  std::cout << "ERROR: "
  switch (err) {
  case CL_INVALID_CONTEXT:
    std::cout << "Context is not a valid context." << std::endl;
    break;
  case CL_OUT_OF_RESOURCES:
    std::cout << "There is a failure to allocate resources required by the OpenCL implementation on the device." << std::endl;
  break;
  case CL_OUT_OF_HOST_MEMORY:
    std::cout << "There is a failure to allocate resources required by the OpenCL implementation on the host." << std::endl;
  }
  exit(EXIT_FAILURE);
}
```

## 清单 2.17: 使用错误代码进行错误处理 – C++ 版本

```cpp
#define __CL_ENABLE_EXCEPTIONS

#include <cstdlib>
#include <iostream>

#if defined(__APPLE__) || defined(__MACOSX)
#include <OpenCL/cl.hpp>
#else
#include <CL/cl.hpp>
#endif

int main(int argc, char **argv) {
    cl::Context context;
    std::vector<cl::Platform> platforms;
    cl::Platform::get(&platforms);
    cl_context_properties cps[3] =
        { CL_CONTEXT_PLATFORM, (cl_context_properties)(platforms[0])(), 0 };
    try {
        context = cl::Context(CL_DEVICE_TYPE_ACCELERATOR, cps);
    } catch (cl::Error &e) {
        std::cout << "Error in function " << e.what() << " : " << e.err() << std::endl;
    }
    return 0;
}
```

## 清单 2.18: 使用 C++ OpenCL API 中可用异常的完整主机程序

## 2.7.2. 使用异常 – 仅限 C++

OpenCL C++ 包装器 API 提供了一种使用异常进行错误处理的方法。此方法在本书中大多数 C++ 示例中使用。这是一种非常方便的错误处理方式。它允许跳过隐式错误检查并在顶层函数中显示错误信息。甚至可以完全省略隐式错误处理，允许默认异常处理程序显示错误。要使用此功能，程序必须定义 __CL_ENABLE_EXCEPTIONS。此预处理器宏必须在包含 cl.hpp 之前定义才能生效。清单 2.18 中展示了一个在上下文创建期间捕获异常的应用程序示例。

在大多数配置中，此代码将生成一个错误，因为它尝试使用加速器设备创建上下文。大多数消费级计算机没有此类设备，因此错误将等于 (-1)，即 CL_DEVICE_NOT_FOUND。

请注意，__CL_ENABLE_EXCEPTIONS 在应用程序代码的最开头定义。请记住这一点，因为在包含 OpenCL 头文件之后定义此宏是一个常见错误。在这种情况下，cl::Error 将未定义且不会启用异常。




## 2.7.3. 使用自定义错误消息

```cpp
#define __CL_ENABLE_EXCEPTIONS
#define __CL_USER_OVERRIDE_ERROR_STRINGS

#define __GET_DEVICE_INFO_ERR "Get device info failed"
#define __CREATE_CONTEXT_FROM_TYPE_ERR "create context from type failed"
// ...
```

清单 2.19: 启用自定义错误字符串的宏

```cpp
// ...
#define __CREATE_SUB_DEVICES "Create subdevices failed"
#define __CREATE_CONTEXT_ERR "Create context failed"

#include <cstdlib>
#include <iostream>

#if defined(__APPLE__) || defined(__MACOSX)
#include <OpenCL/cl.hpp>
#else
#include <CL/cl.hpp>
#endif

#include <CL/cl.hpp>

#endif

int main(int argc, char **argv) {
    cl::Context context;
    std::vector<cl::Platform> platforms;
    cl::Platform::get(&platforms);
    cl::Platform::getPlatforms(&platforms);
    cl_context_properties cps[3] =
        { CL_CONTEXT_PLATFORM, (cl_context_properties)(platforms[0]()), 0 };
    try {
        context = cl::Context(CL_DEVICE_TYPE_ACCELERATOR, cps);
    } catch (cl::Error &e) {
        std::cout << "Error: " << e.what() << ": " << e.err() << std::endl;
    }
    return 0;
}
```

清单 2.20: 自定义错误字符串用法示例的主函数

OpenCL C++ API 的默认行为是将导致错误的函数名存储在 cl::Error 类的异常对象中。API 允许更改此行为。可以通过定义 __CL_USER_OVERRIDE_ERROR_STRINGS 以及所有可能函数的字符串常量来实现。这不是一个常用功能，但它允许更具描述性的异常。在清单 2.19 和 2.20 中，有这种方法的示例。代码分为两部分，因为需要的宏数量较多。

所有示例源代码均可在随书附带的磁盘上找到。

### 2.8. 命令队列

OpenCL 通过命令队列执行命令。可以将多个命令队列附加到一个设备上，但不能将一个命令队列附加到多个设备上。标准定义：

> **命令**
> 提交到命令队列以供执行的 OpenCL 操作。例如，OpenCL 命令会向计算设备发出内核执行指令、操作内存对象等。[10]

> **命令队列**
> 一个保存将在特定设备上执行的命令的对象。命令队列在上下文中的特定设备上创建。发送到命令队列的命令按顺序入队，但可以按顺序或乱序执行。[10]

#### 2.8.1. 顺序命令队列

命令队列为代码执行提供了非常方便的抽象。顺序命令队列最适合执行必须按顺序执行内核的代码。这种队列在实现和理解上也更不复杂。本部分的大多数示例都使用这种队列。

```
Algorithm 1 Calculation example
λ ← a / p^T A p
x ← x + λp
r ← r − λAp
p ← r + x
α ← ||r||^2
```

考虑算法 1。该算法对向量（小写字母）、矩阵（大写字母）和标量（希腊字母）进行操作。每个算法步骤都可以实现为内核。如前所述，内核并行执行工作项。

该算法的顺序执行示意图如图 2.8 所示。队列上的命令从第一个执行到最后一个。执行沿着队列中的箭头进行。最后放入队列的命令最后执行。这些命令的执行顺序与算法 1 中的顺序完全相同。

命令队列初始化示例可在清单 2.21（C 语言）和清单 2.22（C++ 语言）中查看。对于 C 语言，使用的函数是

```cpp
cl_command_queue queue;
cl_device_id devices[1];
clGetContextInfo(context, CL_CONTEXT_DEVICES, sizeof(cl_device_id), devices, NULL);
queue = clCreateCommandQueue(context, devices[0], 0, NULL);
```

清单 2.21: 顺序命令队列初始化 – C 语言

使用 **clCreateCommandQueue**。C++ 代码实际上比 C 版本更简单，因为它甚至不需要用于存储设备标识符的临时变量。此语言中使用构造函数 **cl::CommandQueue** 来创建队列。两段代码都从上下文中获取第一个设备并在其上创建命令队列。设备选择通过 **getInfo** 调用完成。这是获取设备列表的一种方便方式。主机设备不需要记住上下文中的设备列表。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_69_0.png)

图 2.8: 顺序队列执行

```cpp
cl::CommandQueue queue;
queue = cl::CommandQueue(context, context.getInfo<CL_CONTEXT_DEVICES>()[0]);
```

清单 2.22: 顺序命令队列初始化 – C++ 语言

```
cl_command_queue clCreateCommandQueue ( cl_context context, cl_device_id device, cl_command_queue_properties properties, cl_int *errcode_ret );
```

在特定设备上创建命令队列。

```
cl::CommandQueue::CommandQueue ( const Context& context, const Device& device, cl_command_queue_properties properties = 0, cl_int *err = NULL );
```

在给定上下文的指定设备上创建命令队列。

```cpp
clEnqueueTask(queue, kernels[0], 0, NULL, NULL);
clEnqueueTask(queue, kernels[1], 0, NULL, NULL);
// ...
```

清单 2.23: 顺序命令入队 – C 语言

```cpp
queue.enqueueTask(kernels[0]);
queue.enqueueTask(kernels[1]);
// ...
```

清单 2.24: 顺序命令入队 – C++ 语言

以与图 2.8 相同的方式入队命令的简单示例可在清单 2.23（C 语言）和清单 2.24（C++ 语言）中查看。索引从零开始，以符合 C 语言编程惯例。

在 C 示例中，使用命令 clEnqueueTask 来入队任务。该任务是仅在一个实例中执行的内核。

```
cl_int clEnqueueTask ( cl_command_queue command_queue, cl_kernel kernel,
cl_uint num_events_in_wait_list, const cl_event *event_wait_list,
cl_event *event );

Enqueues a command to execute a kernel on a device.
```

入队命令以在设备上执行内核。

在 C++ OpenCL 封装器中，使用 cl::CommandQueue::enqueueTask 方法来入队任务。

```
cl_int cl::CommandQueue::enqueueTask ( const cl_kernel& kernel,
const VECTOR_CLASS<Event> *events = NULL, Event *event = NULL );

Enqueues OpenCL task on command queue.
```

在命令队列上入队 OpenCL 任务。

#### 2.8.2. 乱序命令队列

另一方面，可以并行化命令的执行。OpenCL 通过允许命令队列上的乱序命令执行，提供了更高级别的抽象。程序员可以使用事件和事件等待列表在这样的队列中定义执行顺序。

算法 1 是可以在更高级别并行化的算法示例。请注意，步骤 2 和 3 相互独立，但都使用步骤 1 生成的值，步骤 4 和 5 也是如此。分析此算法会得出流程图。

事件对象标识特定的内核执行实例。它在将命令放入命令队列时创建。事件对象是

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_71_0.png)

图 2.9: 乱序队列执行

唯一的，并可用于标识特定的内核执行实例。事件等待列表包含一系列事件对象。只有当列表中事件标识的命令都完成后，命令才能执行。

在图 2.9 中，有这种队列执行模型的示例。这是同一算法，但定义了事件。命令 1 没有任何依赖项（空事件等待列表），因此可以立即执行。命令 2 和 3 可以在命令 1 之后并发执行。命令 4 必须等待命令 2 和 3 都完成。命令 5 可以在命令 2 之后立即执行。

请注意，命令 3 和 4 可以并发执行，但 OpenCL 实现也可能按顺序运行它们。在此示例中，命令可以以任何顺序放入队列。实现可以并行执行某些命令（例如 2 和 3）。请记住，命令本身通常是高度并行的算法。这种队列构造允许任务并行和数据并行计算的混合。

创建乱序命令队列的示例可在清单 2.25（C 语言）和清单 2.26（C++ 语言）中查看。乱序类型的命令队列由位字段值 CL_QUEUE_OUT_OF_ORDER_EXEC_MODE_ENABLE 驱动。

遵循图 2.9 中示例算法的简单命令队列用法可在清单 2.27（C 语言）和清单 2.28（C++ 语言）中查看。在此代码中，索引从零开始而不是从一，以遵循 C 和 C++ 编程惯例。

函数 clEnqueueTask 入队一个简单任务——仅在一个实例中执行的内核。最后三个参数用于设置事件。第三个参数确定要等待的事件列表的大小。第四个参数指向必须在该内核执行之前完成的事件列表。




```c
1 cl_command_queue queue;
2 cl_device_id devices [1];
3 clGetContextInfo(context, CL_CONTEXT_DEVICES, sizeof(cl_device_id), devices, NULL);
4 queue = clCreateCommandQueue(context, devices [0],
5 CL_QUEUE_OUT_OF_ORDER_EXEC_MODE_ENABLE, NULL);
```

### 列表 2.25：无序命令队列初始化 – C 编程语言

```c
1 cl::CommandQueue queue;
2 queue = cl::CommandQueue(context, context.getInfo<CL_CONTEXT_DEVICES>() [0],
3 CL_QUEUE_OUT_OF_ORDER_EXEC_MODE_ENABLE);
```

### 列表 2.26：无序命令队列初始化 – C++ 编程语言

```c
1 cl_event event [5];
2 cl_event eventsWait [5] [2];
3
4 clEnqueueTask(queue, kernel [0], 0, NULL, &event [0]);
5
6 eventsWait [0] [0] = event [0];
7 clEnqueueTask(queue, kernel [1], 1, eventsWait [0], &event [1]);
8 clEnqueueTask(queue, kernel [2], 1, eventsWait [0], &event [2]);
9
10 eventsWait [1] [0] = event [1];
11 eventsWait [1] [1] = event [2];
12 clEnqueueTask(queue, kernel [3], 2, eventsWait [1], &event [3]);
13
14 eventsWait [2] [0] = event [2];
15 clEnqueueTask(queue, kernel [4], 1, eventsWait [2], &event [4]);
```

### 列表 2.27：无序命令队列用法 – C 编程语言

最后一个参数是指向事件对象的指针，该对象将存储与此内核执行（命令）关联的任何事件。

在 C++ 版本中，队列对象提供用于在其上入队命令的方法。方法 `cl::CommandQueue::enqueueTask` 入队一个任务。第二个参数包含在入队的内核可以开始之前必须完成的事件列表。最后一个参数指向一个事件，该事件将被设置为与此内核命令关联的事件对象。

无序命令队列中没有执行顺序的保证，除非显式使用事件进行设置。请注意，OpenCL 实现也可以按顺序执行这些命令。

执行内核的详细示例在第 2.11 节中。

```cpp
cl::Event event [5];
std::vector<cl::Event> eventsWait [5];

queue.enqueueTask(Kernel [0], NULL, &event [0]);

eventsWait [0].push_back(event [0]);
queue.enqueueTask(Kernel [1], eventsWait [0], &event [1]);
queue.enqueueTask(Kernel [2], eventsWait [0], &event [2]);

eventsWait [1].push_back(event [1]);
eventsWait [1].push_back(event [2]);
queue.enqueueTask(Kernel [3], eventsWait [0], &event [3]);

eventsWait [2].push_back(event [2]);
queue.enqueueTask(Kernel [4], eventsWait [0], &event [4]);
```

### 列表 2.28：无序命令队列用法 – C++ 编程语言

#### 2.8.3. 命令队列控制

入队到命令队列中的命令不需要立即执行。OpenCL 提供了命令队列开始执行的功能。允许此操作的函数是 C 语言中的 clFlush 和 C++ 中的 cl::CommandQueue::flush。flush 操作将命令队列中之前排队的所有 OpenCL 命令发送到与其关联的设备。命令队列中的命令不需要在 flush 调用返回之前完成。

> cl_int clFlush ( cl_command_queue command_queue );
> 将命令队列中之前排队的所有 OpenCL 命令发送到与命令队列关联的设备。

> cl_int cl::CommandQueue::flush ( void );
> 将命令队列中之前排队的所有 OpenCL 命令发送到与命令队列关联的设备。

在命令块之后发出 flush 有时是一种良好的做法。这会强制 OpenCL 实现“现在”开始执行。不使用 flush 也是可能的，但在某些实现中可能会导致性能较差。

C 语言中的 clFinish 和 C++ 中的 cl::CommandQueue::finish 函数允许等待命令队列上所有命令完成。这可以用作同步点。

请注意，使用 clFinish 或 cl::CommandQueue::finish 命令可能会损害性能。推荐的同步方式是使用事件

```
cl_int clFinish ( cl_command_queue command_queue );
```

阻塞，直到命令队列中之前排队的所有 OpenCL 命令都已发送到关联的设备并完成。

```
cl_int cl::CommandQueue::finish ( void );
```

阻塞，直到命令队列中之前排队的所有 OpenCL 命令都已发送到关联的设备并完成。

或缓冲区操作的阻塞版本。使用 finish 命令的一个好地方是在应用程序关闭期间，此时释放资源。

#### 2.8.4. 分析基础

OpenCL 允许测量命令执行阶段的时间。命令执行有四个阶段：

- 1. 将命令放入命令队列。
- 2. 将命令提交到设备进行执行。此阶段由命令队列管理。
- 3. 执行开始。
- 4. 执行完成。

OpenCL 存储每个阶段的开始时间。时间以纳秒存储。时间以设备时间表示。命令执行的每个阶段都有一个类型为 cl_profiling_info 的关联常量。常量如下：

- 1. CL_PROFILING_COMMAND_QUEUED – 将命令放入命令队列的时刻。
- 2. CL_PROFILING_COMMAND_SUBMIT – 提交命令以在设备上执行的时间。
- 3. CL_PROFILING_COMMAND_START – 执行开始。
- 4. CL_PROFILING_COMMAND_END – 执行完成时间。

分析是查找 OpenCL 程序热点的非常强大的工具。这允许在不使用任何额外工具的情况下进行更好的应用程序优化。当然也有外部分析工具，但命令队列中的分析是随 OpenCL 标准“免费”提供的。

#### 2.8.5. 使用事件进行分析 – C 示例

允许分析的命令队列初始化示例可以在列表 2.29 中看到。这也是一个无序命令队列。

列表 2.30 中显示了一个命令分析示例。示例中的命令也是一个任务。这当然可以是任何可用命令，例如普通内核执行或内存传输。

```c
cl_command_queue queue;
cl_device_id devices [1];
clGetContextInfo(context, CL_CONTEXT_DEVICES, sizeof(cl_device_id), devices, NULL);
queue = clCreateCommandQueue(context, devices [0],
CL_QUEUE_OUT_OF_ORDER_EXEC_MODE_ENABLE | CL_QUEUE_PROFILING_ENABLE, NULL);
```

### 列表 2.29：启用分析的命令队列初始化的 C 代码。

```c
cl_event event;
cl_ulong queued;
cl_ulong submit;
cl_ulong start;
cl_ulong end;

clEnqueueTask(queue, kernel, 0, NULL, &event);
clFlush(queue);
clWaitForEvents(1, &event);
// get the moment in time of enqueuing command
clGetEventProfilingInfo(event, CL_PROFILING_COMMAND_QUEUED,
sizeof(cl_ulong), &queued, NULL);
// get the submission time - from queue to execution
clGetEventProfilingInfo(event, CL_PROFILING_COMMAND_SUBMIT,
sizeof(cl_ulong), &submit, NULL);
// get the start time of execution
clGetEventProfilingInfo(event, CL_PROFILING_COMMAND_START,
sizeof(cl_ulong), &start, NULL);
// get the time of execution finish
clGetEventProfilingInfo(event, CL_PROFILING_COMMAND_END,
sizeof(cl_ulong), &end, NULL);

printf("%u dt-q\n", (unsigned)(queued));
printf("%u dt-s\n", (unsigned)(submit - queued));
printf("%u dt-e\n", (unsigned)(end - start));
```

### 列表 2.30：分析示例 – C 代码。

> clGetEventProfilingInfo
> cl_int clGetEventProfilingInfo ( cl_event event, cl_profiling_info param_name,
> size_t param_value_size, void *param_value, size_t *param_value_size_ret );
> 如果启用了分析，则返回与事件关联的命令的分析信息。

要启用分析，必须使用设置了 CL_QUEUE_PROFILING_ENABLE 标志创建命令队列。与命令关联的事件对象对于分析是必要的。可以使用 clGetEventProfilingInfo 检索分析信息。此函数获取 cl_profiling_info 以选择要检索的时间。结果存储在第四个参数指向的值中。对于本节列出的时间，值始终为 cl_ulong 类型。不同时间之间的计算



cl_int clWaitForEvents ( cl_uint num_events, const cl_event *event_list );
在主机线程上等待由事件对象标识的命令完成。

```
cl::CommandQueue queue;
queue = cl::CommandQueue(context, context.getInfo<CL_CONTEXT_DEVICES>()[0],
CL_QUEUE_OUT_OF_ORDER_EXEC_MODE_ENABLE | CL_QUEUE_PROFILING_ENABLE);
```

清单 2.3.1：启用分析的命令队列初始化的 C++ 代码。

各阶段很简单。示例片段将分析信息打印到控制台。

#### 2.8.6. 使用事件进行分析 – C++ 示例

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

### 2.9. 工作项和工作组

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

#### 2.9.1. 来自内核的索引空间信息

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

#### 2.9.2. NDRange 内核执行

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



```
queue.enqueueNDRangeKernel(kernel, cl::NullRange, cl::NDRange(4), cl::NullRange);
```

### 清单 2.34：在大小为 4 的 NDRange 中入队一个内核。工作组大小自动选择。C++ 编程语言

```
kernel void sampleKernel() {
  size_t gid[] = { get_global_id(0), get_global_id(1) };
  size_t lid[] = { get_local_id(0), get_local_id(1) };

  // ... some computation goes here ...
}
```

### 清单 2.35：示例内核。

2 或 3 个参数，具体取决于维度数量。还有一个预定义的常量 `cl::NullRange`，用于标记未指定的值。

假设系统将 2 选作工作组的大小，NDRange 中的工作项将具有如图 2.10 所示的 ID 和大小。将有两个工作组，每个工作组包含两个元素。所有这些值都可从运行内核中获取。每个内核实例将在一个工作项中执行，并可以访问其坐标信息。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_81_0.png)

### 图 2.10：大小为 4 的一维 NDRange，工作组大小为 2。

请参考清单 2.35 中的示例内核代码。这部分代码演示了如何获取本地和全局坐标。函数 `get_global_id` 返回给定维度上的全局 ID。`get_local_id` 返回给定维度上的本地 ID。此处检查的维度是 0 和 1，但当由 2.33 或 2.34 中可见的代码执行时，只有索引为 0 的轴将包含不同于 0 的坐标。这是因为对于高于声明维度的维度，这些值始终为 0。

```
size_t global_work_offset[] = { 0, 0 };
size_t global_work_size[] = { 4, 4 };
size_t local_work_size[] = { 2, 2 };
clEnqueueNDRangeKernel(queue, kernel, 2, global_work_offset, global_work_size,
local_work_size, 0, NULL,
NULL);
```

### 清单 2.36：在大小为 4 x 4 的 NDRange 中入队内核，工作组大小为 2 x 2，因此有 4 个工作组 – C 编程语言

```
queue.enqueueNDRangeKernel(kernel, cl::NullRange,
cl::NDRange(4, 4), cl::NDRange(2, 2));
```

### 清单 2.37：在大小为 4 x 4 的 NDRange 中入队内核，工作组大小为 2 x 2，因此有 4 个工作组 – C++ 编程语言

## 在 2D 索引空间中运行内核

C 和 C++ 的二维 NDRange 内核执行分别可见于清单 2.36 和 2.37。还定义了 `_本地工作大小_`，这意味着内核必须使用大小为 2 x 2 的工作组来执行。以这种方式创建的 NDRange 的图形说明如图 2.11 所示。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_82_0.png)

### 图 2.11：二维索引空间示例。

这种执行模型非常适合处理线性代数算法和模拟，因为 NDRange 中的坐标可以映射到结果矩阵或模拟单元中的坐标。

```
clEnqueueTask(queue, kernel, 0, NULL, NULL);
```

### 清单 2.38：任务并行内核执行示例 – C 编程语言

```
queue.enqueueTask(kernel, 0);
```

### 清单 2.39：任务并行内核执行示例 – C++ 编程语言

### 2.9.3. 任务执行

OpenCL 在任务并行和数据并行方面非常灵活。此标准还允许将内核作为单个任务执行。在这种情况下，索引空间限制为 1，对 `get_global_id` 和 `get_local_id` 的调用始终返回 0。这种方法允许传统的任务并行方法，其中每个线程（工作项）执行不同的算法。OpenCL 以如下方式定义任务并行编程模型：

> **任务并行编程模型**
> 一种编程模型，其中计算以多个并发任务的形式表达，其中任务是在大小为一的单个工作组中执行的内核。并发任务可以运行不同的内核。

任务执行示例可见于清单 2.38 和 2.39。C 实现使用函数 `clEnqueueTask`。在示例中，此函数将内核对象排入命令队列。对于 C++，命令队列对象提供方法 `cl::Queue::enqueueTask`，该方法以内核对象作为参数。

### 2.9.4. 使用工作偏移

有时计算仅对部分数据是必要的。最常见的情况是资源不足以一次性容纳整个计算。某些 OpenCL 平台实现允许内核在有限的时间帧内执行，因此长时间运行的内核会被执行环境终止。

另一个示例是应用程序应向用户提供进度信息的情况。大多数消费者应用程序不应冻结超过一秒钟。在这种情况下，通过将问题分解为更小的部分并在每个步骤后更新 UI 来监控计算过程是很好的。

偏移值将添加到工作项的索引中。在这种情况下，函数 `get_global_id` 返回由偏移值移位的值。

使用此功能的内核入队示例分别在清单 2.40 和 2.41 中，用于 C 和 C++。生成的 NDRange 如图 2.12 所示。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_84_0.png)

### 图 2.12：带偏移的内核执行 NDRange 示例。

```
1 size_t global_work_offset[] = { 7 };
2 size_t global_work_size[] = { 4 };
3 size_t local_work_size[] = { 2 };
4 clEnqueueNDRangeKernel(queue, kernel, 1, global_work_offset, global_work_size,
5                     local_work_size, 0, NULL,
6                     NULL);
```

### 清单 2.40：在带偏移的 NDRange 中入队内核 – C 代码。

```
1 queue.enqueueNDRangeKernel(kernel, cl::NDRange(7), cl::NDRange(4), cl::NDRange(2));
```

### 清单 2.41：在带偏移的 NDRange 中入队内核 – C++ 代码。

### 2.10. OpenCL 内存

OpenCL 提供非常接近硬件的 API。程序员必须学习的技能之一是从内核视角和主机程序视角查看的内存组织。两者略有不同。

主机仅识别位于主机中的内存（由主机程序定义和使用）以及位于上下文中的内存缓冲区或纹理。它在两个区域分配和释放内存。请注意，上下文中的内存也可以位于与主机相同的物理内存中，或位于设备上的内存中。主机程序还可以命令在上下文或主机内存中位于的缓冲区之间传输内存。它还可以命令 OpenCL 分配 OpenCL 程序可访问的本地内存，但主机程序无法访问它。

另一方面，OpenCL 程序看到四个不同的内存池——常量、全局、本地和私有。它们各自具有不同的属性和性能。数据可以在这些内存区域之间显式复制。

#### 2.10.1. 不同的内存区域 – 内核视角

在 OpenCL 中，内存不是统一的。它被分为不同的区域（池）。这是因为它与硬件更好地相关。内存池定义如下：

| 内存区域（或池） | OpenCL 中的一个不同地址空间。内存区域在物理内存中可能重叠，尽管 OpenCL 会将其视为逻辑上不同。内存区域表示为私有、本地、常量和全局。[10] |
|---|---|

这种不同种类内存的区别几乎直接映射到 GPU 上的硬件内存组织。

显卡通常板载大量 RAM（称为设备内存）。这是 GPU 可用的最大内存，但相对较慢，因为它必须依赖 GPU 和显存 RAM 之间的内存总线。

下一级内存称为共享内存或全局数据共享内存。此内存位于图形处理器内部。此内存比全局内存小几个数量级，但可以以更高的速度与处理器通信。

最快的内存位于流处理器旁边，类似于 CPU 中的缓存，是可用的最快内存。此内存称为私有内存。

还有一些常量内存，通常与全局内存在同一区域，但可以缓存，因此也可以非常快速地访问。

另一方面，在 CPU 上使用时，这些内存池会重叠。全局内存和本地内存通常位于系统 RAM 中。在当前实现中，私有内存也位于系统 RAM 中，但理论上可以位于 CPU 缓存中以实现更快访问。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_85_0.png)

### 图 2.13：OpenCL 程序可见的不同内存池概览。

图 2.13 显示了带有工作项和工作组的 OpenCL 内存区域概览。请注意，在某些硬件上内存区域可以重叠，但对于 OpenCL 程序，始终存在不同的内存池。私有内存


仅对 work-item 可用。工作组内每个 work-item 之间共享本地内存，但其他工作组无法访问。全局内存和常量内存在全局范围内可用。每个 work-item 可以读写全局内存，并从常量内存读取。

请记住，有时将全局内存的一部分复制到本地内存，然后在其上执行计算，比直接在全局内存中操作更快。这种操作模式在处理离散 GPU 时通常更快，但对于主板上的 GPU 或 CPU 可能更慢。

内存区域是一种抽象，可以帮助程序员和硬件供应商达成术语上的共识。OpenCL 程序员可以假设，放入本地内存或私有内存的数据访问速度会比全局内存中的数据更快，但全局内存可以存储更多信息。硬件制造商可以优化其驱动程序，以充分发挥硬件的计算能力，并将内存优化的算法问题留给 OpenCL 程序员。

#### 2.10.2. 放宽内存一致性

不同的内存池提供不同的内存一致性模型。私有内存仅可从当前内核实例访问，因此不需要同步，这里不予讨论。本地内存和全局内存池提供放宽的一致性模型。OpenCL 将其定义如下：

> > 放宽一致性
> > 一种内存一致性模型，在该模型中，不同 work-item 或命令可见的内存内容可能不同，除非在屏障或其他显式同步点。

这种模式源于在计算效率与内存共享之间取得平衡的需求。程序员的职责是提供显式同步点。要理解这一模型，请考虑对四个元素数组求和的并行算法。结果写入数组的每个元素。数组位于本地内存中。该数组的正确答案为：

```
array[] = {1, 2, 3, 4}
```

is

```
array[] = {10, 10, 10, 10}
```

可以清楚地看出，使用两个处理器可以在两个步骤中计算此和，并分两步分发结果，因此整个算法耗时 O(4)。第一个内核实例将计算（伪代码）：

```
1 Work-item 0:
2 // summation
3 array[0] = array[0] + array[1]
4 array[0] = array[0] + array[2]
5 // result distribution
6 array[1] = array[0]
```

第二个将计算：

```
1 Work-item 1:
2 // summation
3 array[2] = array[2] + array[3]
4 // result distribution
5 array[3] = array[0]
6 array[1] = array[0]
```

之后，结果看似正确，但事实并非如此。结果不是唯一确定的；可能是 10（正确答案）或 6。此外，数组元素 2 和 3 可能包含 1。原因在于，这里的 work-item 未使用任何同步。图 2.14 中展示了该算法可能的执行示例。非常重要的是要记住，内存可以被缓存，因此不同的 work-item 可能看到不同的内存值，从而执行错误的计算。解决此问题的正确方法是

```
1 Work-item 0:
2 // summation
3 array[0] = array[0] + array[1]
4 barrier
5 array[0] = array[0] + array[2]
6 // result distribution
7 barrier
8 array[1] = array[0]
```

and

```
1 Work-item 1:
2 // summation
3 array[2] = array[2] + array[3]
4 barrier
5 // result distribution
6 barrier
7 array[2] = array[0]
8 array[3] = array[0]
```

请注意，这些点有显式同步点来确保内存一致性。使用 OpenCL C 进行正确内存同步的示例在示例 2.67 中展示。

要修复此问题，需要同步。在修改其他 work-item 可能读取的内存后，必须设置屏障以确保内存一致性。该算法修复版本的执行过程如图 2.15 所示。屏障的用法可见于清单 2.67。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_88_0.png)

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_88_1.png)

重要的是要意识到，同步只能在每个工作组内进行。无法同步不同的工作组。在使用全局内存的情况下，工作组应将其写入不同的区域。对于不同工作组使用同一全局内存区域的情况，一种解决方案是多次执行内核，以便在每次内核退出时同步内存。

#### 2.10.3. 全局和常量内存分配 – 主机代码

OpenCL 在内存分配和管理方面提供了高度控制。这有助于更好地利用硬件资源。

主机程序可分配两种缓冲区：内存缓冲区和纹理缓冲区。前者在大多数情况下使用；后者主要用于与 OpenGL 或 Direct3D 协作，将在 3.4 章中讨论。OpenCL 使用 cl_mem 类型来标识内存缓冲区。C++ 包装器为此目的使用 cl::Buffer。不同内存缓冲区的分配示例在清单 2.42 和 2.43 中。

```
cl_mem clCreateBuffer ( cl_context context, cl_mem_flags flags,
size_t size, void *host_ptr, cl_int *errcode_ret);
Creates a buffer object.
```

函数 clCreateBuffer 创建一个内存缓冲区。它在可由内核访问的上下文中分配内存。C++ 等价物是一个构造函数

```
// (1)
cl_float example_array[] = { 1, 2, 3, 4 };
cl_float example_ret_arr[] = { 0, 0, 0, 0 };
//
cl_mem new_buffer_dev;
cl_mem copied_buffer_dev;
cl_mem in_host_buffer_dev;
//
// (3)
copied_buffer_dev = clCreateBuffer(context,
CL_MEM_READ_ONLY | CL_MEM_COPY_HOST_PTR, sizeof(cl_float) * 4, example_array,
&err);
//
new_buffer_dev = clCreateBuffer(context, 0, sizeof(cl_float) * 4, NULL, &ret);
//
// (5)
in_host_buffer_dev = clCreateBuffer(context,
CL_MEM_READ_WRITE | CL_MEM_USE_HOST_PTR, sizeof(cl_float) * 4, example_array,
&ret);
```

清单 2.42：内存缓冲区分配 – C 代码。

```
// (1)
cl_float example_array[] = { 1, 2, 3, 4 };
cl_float example_ret_arr[] = { 0, 0, 0, 0 };
//
cl::Buffer new_buffer_dev;
cl::Buffer copied_buffer_dev;
cl::Buffer in_host_buffer_dev;
//
// (3)
copied_buffer_dev = cl::Buffer(context, CL_MEM_READ_ONLY | CL_MEM_COPY_HOST_PTR,
sizeof(cl_float) * 4, example_array);
//
new_buffer_dev = cl::Buffer(context, 0, sizeof(float) * 4);
//
// (5)
in_host_buffer_dev = cl::Buffer(context, CL_MEM_READ_WRITE | CL_MEM_USE_HOST_PTR,
sizeof(cl_float) * 4, example_array);
```

清单 2.43：内存缓冲区分配 – C++ 代码。

```
cl::Buffer::Buffer ( const Context& context, cl_mem_flags flags,
size_t size, void * host_ptr = NULL, cl_int * err = NULL );
```

该构造函数创建一个 OpenCL 缓冲区对象。

cl::Buffer。两种方法都分配可由内核访问的内存。这些内存区域在上下文中创建。内核无法访问在不同上下文中分配的内存。以这种方式分配的内存区域的实际位置由名为 cl_mem_flags 的位字段驱动，它是两个函数的第二个参数。如果未设置任何标志，则选择默认值：在设备内存中分配的读写内存。可用的位字段值为：

- CL_MEM_READ_WRITE：这是默认值。这意味着分配的内存缓冲区可由内核读取和写入。
- CL_MEM_WRITE_ONLY：此缓冲区仅对内核可写。主机代码可以读取和写入它。
- CL_MEM_READ_ONLY：内存缓冲区仅可由内核读取。建议使用此类内存缓冲区存储常量值，这些值可以作为常量内存传递给内核。这向 OpenCL 平台提示了其用途。
- CL_MEM_USE_HOST_PTR：此类内存缓冲区将使用给定的主机内存作为存储空间。不过，OpenCL 实现可以缓存此缓冲区中的数据，因此主机内存中的此缓冲区可能与内核可见的数据不一致。为确保此内存的一致性，程序员可以例如使用 clEnqueueReadBuffer 和 clEnqueueWriteBuffer。在处理由 CPU 运行的算法时，此内存非常有用。缓冲区由内核直接使用，因此主机内存和设备内存之间不会发生内存传输。
- CL_MEM_ALLOC_HOST_PTR：此值指示 OpenCL 在主机可访问内存中分配内存缓冲区。这对于与 CPU 协作也非常有用。CL_MEM_ALLOC_HOST_PTR 和 CL_MEM_USE_HOST_PTR 互斥。
- CL_MEM_COPY_HOST_PTR：此值也非常常用。它意味着 OpenCL 必须将第四个值（ptr）指向的数据复制到新创建的内存缓冲区中。此值在示例中很常用，因为它有助于编写更紧凑的代码。
- CL_MEM_COPY_HOST_WRITE_ONLY：此标志指定主机将仅向内存对象写入（使用入队写入或映射写入的 OpenCL API）。这可用于优化来自主机的写入访问（例如，为通过 PCIe 等系统总线与主机通信的设备的内存对象启用写合并分配）。
- CL_MEM_COPY_HOST_READ_ONLY：此标志指定主机将仅读取内存对象（使用入队读取或映射读取的 OpenCL API）。CL_MEM_HOST_WRITE_ONLY 和 CL_MEM_HOST_READ_ONLY 互斥。
- CL_MEM_COPY_HOST_NO_ACCESS：此标志指定主机不会读取或写入内存对象。请注意，此标志与 CL_MEM_HOST_WRITE_ONLY 或 CL_MEM_HOST_READ_ONLY 互斥。

请注意，常量内存和全局内存之间的区别仅适用于内核对它们的看法。从主机程序来看，这些只是可访问的内存缓冲区。另一方面，内核不知道内存缓冲区的物理位置；它不知道是否例如使用了 CL_MEM_USE_HOST_PTR 开关创建。

主机代码为内核分配内存的另一种方式是在设置参数期间。考虑将本地内存指针作为参数的内核。主机代码通过传递缓冲区大小和 NULL 指针来为内核设置该参数。OpenCL 实现会在内核执行之前分配适当数量的本地内存。这在 2.11.2 节中详细描述。





#### 2.10.4. 内存传输 – 主机代码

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

### 2.11. 编程和调用内核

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

#### 2.11.1. OpenCL 程序的加载和编译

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





```c
1 cl_program createProgram(cl_context context, char *fname) {
2     cl_int r;
3     size_t size = 0, partsize = 128;
4     char buffer[4096];
5     cl_program program;
6     char *appsource = (char *)malloc(128);
7
8     FILE *f = fopen(fname, "r");
9     if (f == NULL) {
10         exit(EXIT_FAILURE);
11     } else {
12         while (partsize <= 128) {
13             partsize = fread(appsource + size, 1, 128, f);
14             size += partsize;
15             appsource = (char *)realloc(appsource, 128 + size);
16         }
17         fclose(f);
18     }
19
20     program = clCreateProgramWithSource(context, 1,
21         (const char **)&appsource, &size, &r);
22     r = clBuildProgram(program, 0, NULL, NULL, NULL, NULL);
23     if (r != CL_SUCCESS) {
24         cl_device_id device_id;
25         clGetContextInfo(context, CL_CONTEXT_DEVICES, sizeof(device_id), &device_id, NULL);
26         clGetProgramBuildInfo(program, device_id,
27             CL_PROGRAM_BUILD_LOG, sizeof(buffer) - 1, buffer, &size);
28         printf("Error: Could not build OpenCL program (%d)\n%s\n", r, buffer);
29         exit(EXIT_FAILURE);
30     }
31     free(appsource);
32     return program;
33 }
```

清单 2.46: OpenCL 程序编译 – C 代码

```cpp
1 cl::Program createProgram(cl::Context &context, std::string fname,
2     const std::string params = "") {
3     cl::Program::Sources sources;
4
5     cl::Program program;
6     std::vector<cl::Device> devices = context.getInfo<CL_CONTEXT_DEVICES>();
7
8     std::ifstream source_file(fname.c_str());
9     std::string source_code(
10         std::istreambuf_iterator<char>(source_file),
11         (std::istreambuf_iterator<char>()));
12     sources.insert(sources.end(),
13         std::make_pair(source_code.c_str(), source_code.length()));
14     program = cl::Program(context, sources);
15
16     try {
17         program.build(devices, params.c_str());
18     } catch (cl::Error e) {
19         std::cout << "Compilation build error log:" << std::endl <<
20         program.getBuildInfo<CL_PROGRAM_BUILD_LOG>(devices[0]) << std::endl;
21         throw e;
22     }
23
24     return program;
25 }
```

清单 2.47: OpenCL 程序编译 – C++ 代码

## OpenCL 程序构建

从程序源代码或二进制文件构建（编译和链接）程序可执行文件。

请参阅 C 语言的清单 2.46 或 C++ 的清单 2.47 中的源代码。程序由 C 语言的函数 **clBuildProgram** 和 C++ 的 cl::Program::build 构建。这些函数指示 OpenCL 运行编译器来准备二进制程序表示。错误处理会检查内核是否已成功构建，如果没有，则获取程序的构建日志并显示它。错误日志面向用户；标准未提供有关此日志内容的任何提示。同一程序的错误编译示例构建日志在清单 2.48 和 2.49 中。

```
cl_int clBuildProgram(cl_program program, cl_uint num_devices,
const cl_device_id *device_list, const char *options, void (CL_CALLBACK
*pfn_notify)(cl_program program, void *user_data));
```

此方法从程序源代码或二进制文件构建（编译和链接）程序可执行文件，针对与程序关联的 OpenCL 上下文中的所有设备或（a）特定设备。

```
ptxas application ptx input, line 26;
error : Label expected for argument 0 of instruction 'call'
ptxas application ptx input, line 26; error : call target not recognized
ptxas application ptx input, line 26;
error : Function 'get_local_sizes' not declared in this scope
ptxas application ptx input, line 26; error : call target not recognized
ptxas application ptx input, line 27; error : Unknown symbol 'get_local_sizes'
ptxas application ptx input, line 27;
error : Label expected for forward reference of 'get_local_sizes'
ptxas fatal : Ptx assembly aborted due to errors
```

清单 2.48: NVIDIA 编译器生成的构建日志

```
/tmp/OClOQsHmP.cl(21) : error : function "get_local_sizes" declared implicitly
const size_t local_size = get_local_sizes(0);
^
1 error detected in the compilation of "/tmp/OClOQsHmP.cl".
```

清单 2.49: AMD 编译器生成的构建日志

```c
cl_kernel kernel_x;
kernel_x = clCreateKernel(program, "kernel_x", NULL);
```

清单 2.50: 使用 clCreateKernel 创建内核对象 – C 代码

```cpp
cl::Kernel kernel_x;
kernel_x = cl::Kernel(program, "kernel_x");
```

清单 2.51: 使用 cl::Kernel 创建内核对象 – C++ 代码

```c
int i;
cl_uint num_kernels = 32;
cl_uint num_kernels_ret = 0;
cl_kernel kernels[32];
char value_s[128];
cl_int status;
clCreateKernelsInProgram(program, num_kernels, kernels, &num_kernels_ret);
printf("The program contains %d kernels\n", num_kernels_ret);
for (i = 0; i < num_kernels_ret; i++) {
    clGetKernelInfo(kernels[i], CL_KERNEL_FUNCTION_NAME, 128, value_s, NULL);
    clGetKernelInfo(kernels[i], CL_KERNEL_NUM_ARGS,
        sizeof(cl_uint), &value_i, NULL);
    printf(" - %s, %d args\n", value_s, value_i);
}
```

清单 2.52: 使用 clCreateKernelsInProgram 和 clGetKernelInfo 列出可用内核 – C 代码

## 创建内核对象

清单 2.50 和 2.51 中展示了内核对象创建的示例。这是执行此任务最常见的方式——通过给出程序中位于的内核名称。程序必须已经过编译。

内核对象创建的另一种方法是使用函数 clCreateKernelsInProgram 或 cl::Program::createKernels。这些函数允许一次获取多个内核。内核存储在数组或向量中。这对于需要自动内核创建方式的程序非常有用。可列出给定程序可用内核的示例代码片段可见于清单 2.52 和 2.53。此代码首先一次创建多个内核对象，然后检查内核名称和参数。内核信息分别使用 C 语言的函数 clGetKernelInfo 和 C++ 的 cl::Kernel::getInfo 获取。

```cpp
std::vector<cl::Kernel> kernels;
ret = program.createKernels(&kernels);
std::cout << "The program contains " << kernels.size() << " kernels:" << std::endl;
for (unsigned i = 0; i < kernels.size(); i++) {
    std::cout << " - " <<
    kernels[i].getInfo<CL_KERNEL_FUNCTION_NAME>() <<
    " " << kernels[i].getInfo<CL_KERNEL_NUM_ARGS>() <<
    " args" << std::endl;
}
```

清单 2.53: 使用 cl::Program::createKernels 和 cl::Kernel::getInfo 列出可用内核 – C++ 代码

### cl::Kernel::Kernel

cl::Kernel::Kernel(const Program& program, const char *name,
cl_int *err = NULL);

此构造函数将创建一个内核对象。

### clCreateKernel

cl_kernel clCreateKernel(cl_program program, const char *kernel_name,
cl_int *errcode_ret);

创建一个内核对象。

### cl::Program::createKernels

cl_int cl::Program::createKernels(const VECTOR_CLASS<Kernel>* kernels);

此方法为程序中的所有内核创建内核对象（cl::Kernel 类型的对象）。

### clCreateKernelsInProgram

cl_int clCreateKernelsInProgram(cl_program program, cl_uint num_kernels,
cl_kernel *kernels, cl_uint *num_kernels_ret);

为程序对象中的所有内核函数创建内核对象。

### cl::Kernel::getInfo

template <cl_int name> typename detail::param_traits<detail::cl_kernel_info,
name>::param_type cl::Kernel::getInfo(void);

此方法获取有关 OpenCL 内核的特定信息。

### clGetKernelInfo

cl_int clGetKernelInfo(cl_kernel kernel, cl_kernel_info param_name,
size_t param_value_size, void *param_value, size_t *param_value_size_ret);

返回有关内核对象的信息。





```c
kernel void kernelparams(constant int *c, global float *data, local float *cache,
                         int value) {
  // ...
}
```

清单 2.54：来自不同内存池的带参数内核。

#### 2.11.2. 内核调用与参数

在 OpenCL 中，内核参数必须使用相应的 API 调用传递，C 和 C++ 分别为 `clSetKernelArg` 和 `cl::Kernel::setArg`。设置内核参数后，无论内核被调用多少次，该参数始终存在。主机程序不需要在每次入队内核时都设置参数，只需在某些参数发生更改时设置即可。

参数始终随其大小一起传递，C++ 除外，在 C++ 中，参数大小根据函数 `cl::Kernel::setArg` 的原型隐式传递。内核参数接受的值包括内存缓冲区、简单类型以及带有给定大小的未定义值。后者用于分配可在内核中使用的本地内存数组。

```
cl_int clSetKernelArg ( cl_kernel kernel, cl_uint arg_index,
                         size_t arg_size, const void *arg_value );
Used to set the argument value for a specific argument of a kernel.
```

```
template <typename T> cl_int cl::Kernel::setArg ( cl_uint index,
                                                    T value );
This method is used to set the argument value for a specific argument of a kernel.
```

清单 2.54 中内核参数设置的示例见清单 2.55 和 2.56。每个参数均通过 `clSetKernelArg` 和 `cl::Kernel::setArg` 设置。对于每个参数，必须调用其中一个函数。OpenCL 不允许使用一次调用设置所有参数（例如，与 CUDA 相反）。C++ 包装器 API 提供了辅助类 `cl::KernelFunctor`，允许以类似函数的方式调用内核，但它存在一些局限性，因此将在 3.3.2 节中稍后描述。

第一个内核参数（标记为 (1) 的行）是常量内存缓冲区。该缓冲区必须由主机代码分配。数据可以物理存储在主机内存或设备内存中，但从内核角度来看，它只是常量内存缓冲区。

第二个内核参数（标记为 (2) 的行）是全局内存缓冲区。请注意，它与前一个参数相同。这是正确的，因为 OpenCL 中的内存缓冲区对常量和全局内存缓冲区的分配方式相同。

```
1 cl_int int_value = 4;
2 ret = clSetKernelArg(kernelp, 0, sizeof(buffer_dev), &buffer_dev); // (1)
3 ret = clSetKernelArg(kernelp, 1, sizeof(buffer_dev), &buffer_dev); // (2)
4 ret = clSetKernelArg(kernelp, 2, sizeof(cl_float) * 4, NULL); // (3)
5 ret = clSetKernelArg(kernelp, 3, sizeof(cl_int), &int_value); // (4)
```

清单 2.55：设置内核参数 – C 代码。

```
1 cl_int int_value = 4;
2 ret = kernelp.setArg(0, buffer_dev); // (1)
3 ret = kernelp.setArg(1, buffer_dev); // (2)
4 ret = kernelp.setArg(2, sizeof(cl_float) * 4, NULL); // (3)
5 ret = kernelp.setArg(3, int_value); // (4)
```

清单 2.56：设置内核参数 – C++ 代码。

```
1 size_t global_size[] = { 4 };
2 size_t local_size[] = { 4 };
3 ret = clEnqueueNDRangeKernel(queue, kernelp,
4 1, NULL, global_size, local_size, 0, NULL, NULL); // (5)
```

清单 2.57：调用内核 – C 语言版本

```
1 queue.enqueueNDRangeKernel(kernelp, cl::NullRange, cl::NDRange(4), cl::NDRange(4));
```

清单 2.58：调用内核 – C++ 语言版本

下一个内核参数是位于本地内存池中的数组。该内存不能被主机程序访问，也不能像普通内存缓冲区或纹理那样分配。它通过设置此参数间接分配（清单 2.55 和 2.56 中标记为 (3) 的行）。在这种情况下，参数的大小用于确定本地内存缓冲区的大小。相应的内存将在本地内存中分配并传递给内核。

第三个内核参数（行 (4)）是基本类型变量。在示例中，它是一个整数，并直接作为内核参数复制。此命令退出后，变量 `int_value` 的值可以由主机更改；这不会影响内核可见的值。

设置参数后，即可入队内核。内核入队后参数不会重置，因此可以使用同一组参数再次执行相同的内核，或者仅更改其中一个参数。

```
kernel void vector_sum(global float *v1, global float *v2, int size) {
  // ...
}
__kernel void vector_mul(__global float *v1, __global float *v2, int size) {
  // ...
}
__kernel void vector_algorithm(__global float *v1, __global float *v2, int size) {
  vector_sum(v1, v2, size);
  // ...
}
```

清单 2.59：三个内核声明。

#### 2.11.3. 内核声明

内核函数声明类似于普通 C 函数，前面加上关键字 `__kernel` 或 `kernel`，返回类型为 `void`。这些函数旨在 OpenCL 设备上运行。内核是在多个工作项（核心）上运行的函数。请注意，`kernel` 和 `__kernel` 都是正确的，因此为了更简洁的代码，建议使用 `kernel` 版本。

示例内核在清单 2.59 中声明。一个内核可以调用另一个内核；在这种情况下，被调用的内核被视为普通函数。内核 `vector_algorithm` 以这种方式使用 `vector_sum`。请记住，在由另一个内核调用的内核函数中使用本地内存是由实现定义的；因此，不建议在生产软件中使用此功能。还值得一提的是，标准中不包含递归。

#### 2.11.4. 支持的标量数据类型

OpenCL 程序中使用的大多数数据类型都源自原始 C99 语言。有一些特定于 OpenCL C 的附加类型，并且 C99 定义的一些类型在 OpenCL 中不存在。OpenCL 中可用的标量数据类型列于表 2.1。

大多数类型与 C99 相同。`size_t` 在 API 中没有对应类型，因为其大小是可变的，取决于实现。特殊类型 `ptrdiff_t`、`intptr_t` 和 `uintptr_t` 用于寻址，因此不直接映射到 API 类型。

在 API 中有等效类型的类型可以直接用作内核参数。考虑清单 2.60 中所示的内核：它接受一个 `float` 类型的参数。这是一种 OpenCL C 类型。为该内核设置参数可以按照清单 2.61 所示的方式进行。请注意，没有类型转换。这是数据的一对一复制。

请记住，无法将指针传递给内核。这是因为 OpenCL 程序使用的地址空间与主机程序不同。

| OpenCL C | API 类型 | 大小 | 备注 |
| :--- | :--- | :--- | :--- |
| bool | - | - | |
| char | cl_char | 8 | |
| unsigned char, uchar | cl_uchar | 8 | |
| short | cl_short | 16 | |
| unsigned short, ushort | cl_ushort | 16 | |
| int | cl_int | 32 | |
| unsigned int, uint | cl_uint | 32 | |
| long | cl_long | 64 | |
| unsigned long, ulong | cl_ulong | 64 | |
| float | cl_float | 32 | IEEE 754 |
| half | cl_half | 16 | IEEE 754-2008 |
| double | cl_double | 64 | 可选, IEEE-754 |
| size_t | - | 32/64 | |
| ptrdiff_t | - | 32/64 | |
| intptr_t | - | 32/64 | |
| uintptr_t | - | 32/64 | |
| void | void | 0 | |

表 2.1：OpenCL C 中可用的标量数据类型及其在 C/C++ API 中的对应类型。

```
cl_float num = 123.4;
...
clSetKernelArg(sample_kernel, 0, sizeof(cl_float), &num);
...
clEnqueueTask(queue, sample_kernel, NULL, NULL, NULL);
```

清单 2.60：主机程序为内核设置一个参数。

```
kernel void sample(float number) {
// ...
}
```

清单 2.61：带有一个参数的内核声明。

OpenCL 算术有严格定义，这与普通 C 主机程序不同。在某些情况下，在主机上计算相同算法和使用 OpenCL 时可能会存在一些差异。这些问题将在 3.3 节中讨论。

标准 OpenCL 1.2 默认不支持 `double`。应用程序必须通过查询 `clGetDeviceInfo` 获取 `CL_DEVICE_DOUBLE_FP_CONFIG` 的值来检查此类型的可用性。此属性指示设备是否支持 `double`。在早期版本的 OpenCL 中，`double` 的支持作为扩展 `cl_khr_fp64` 提供。当应用程序想要使用此类型时，应检查其是否可用。`double` 类型的用法将在 3.3 节中描述，并



| OpenCL C | API 类型 |
| --- | --- |
| charn | cl_charn |
| ucharn | cl_ucharn |
| shortn | cl_shortn |
| ushortn | cl_ushortn |
| intn | cl_intn |
| uintn | cl_uintn |
| longn | cl_longn |
| ulongn | cl_ulongn |
| floatn | cl_floatn |

表 2.2: OpenCL C 中可用的矢量数据类型及其在 C/C++ API 中的对应项列表

部分内容在第 3.1 节中。

#### 2.11.5. 矢量数据类型和常用函数

OpenCL 定义了多种矢量数据类型。矢量数据类型允许以自然的方式表示各种计算问题中使用的数据。这些类型的存在还允许硬件供应商创建加速矢量运算的设备。每个在 API 中都有对应项的基本数据类型都有其伴随的矢量类型。

矢量数据类型列于表 2.2。$n$ 可以是 2、3、4、8、16，表示矢量的大小。请注意，矢量按 2 的幂次字节对齐，因此三维矢量实际上是四维矢量，`cl_int3` 等名称实际上指的是 `cl_int4`。为了从内核中正确访问打包的矢量，可以使用函数 `vloadn` 和 `vstore3`。

`vloadn` 和 `vstore3` 的示例用法在示例内核函数 `normalization` 中，可以在清单 2.62 中看到。该内核对给定数组中的每个矢量进行归一化。输入和输出的矢量数组采用打包格式，因此数据未对齐。它只是按 $v_1.x, v_1.y, v_1.z, v_2.x, v_2.y, \dots, v_n.x, v_n.y, v_n.z$ 存储在内存中。函数 `vload3` 将未对齐的矢量转换为对齐的矢量，以便可以将其复制到 `float3`。下一步使用内置函数 `normalize`，它对给定的矢量进行归一化。最后的操作使用 `vstore3` 将结果存储回打包的矢量数组。

```
gentypen vloadn(size_t offset, const mempool gentype *p);
Read vectors from a pointer to memory. The mempool can be `constant`, `local`, `global` or `private`.
```

矢量数据类型允许在 OpenCL 程序中进行非常方便的矢量操作。所有基本矢量操作都已实现。使用矢量数据类型的示例内核可以在清单 2.63 中看到。请注意，该内核实现了许多模拟程序的片段——将速度乘以某个时间差后添加到位置。

```
vstoren
void vstoren(gentypen data, size_t offset, mempool gentype *p);
Write sizeof(gentypen) bytes to memory. The mempool can be constant,
local, global or private.
```

```
kernel void normalization(global float2 *v) {
    const size_t i = get_global_id(0);
    float3 vp = vload3(i, v);
    vp = normalize(vp);
    vstore3(vp, i, v);
}
```

清单 2.62: 使用内置矢量函数 vload 和 vstore 的示例内核

```
normalize
floatn normalize(floatn p);
Normal vector length 1.
```

```
kernel void simulation(global float2 *positions, global float2 *velocities,
                       float dt) {
    const size_t i = get_global_id(0);
    positions[i] = positions[i] + velocities[i] * dt;
}
```

清单 2.63: 使用 float2 的内核

```
cl_float2 positions[4];
cl_float2 velocities[4];
size_t array_size = sizeof(cl_float2) * 4;
cl_float dt = 0.1;
```

清单 2.64: 矢量数组的定义

主机可以按清单 2.64 所示的方式声明矢量数组。这适用于 C 和 C++。矢量元素可以使用坐标名称访问，如清单 2.65 所示，也可以使用坐标索引访问，如清单 2.66 所示。

OpenCL 标准定义了一组内置函数。其中大多数函数与标准数学库中的相同，因此无需在此处描述。用于向内核公开 NDRange 信息的函数已在第 2.9.1 节中介绍。与 C 的一个重大区别是，OpenCL 为矢量函数扩展了标准 C API。矢量方面的重大区别已列于表 2.3 并简要描述。

这些函数中的每一个都有带 _f3_ 前缀的版本。快速函数可能比标准函数更快，但它们不保证相同的精度级别。

```
for (i = 0; i < 4; i++) {
    positions[i].x = 0.5 * i;
    positions[i].y = 0.5 * i;
    velocities[i].x = 0.5 * std::sin(i);
    velocities[i].y = 0.5 * std::cos(i);
}
```

清单 2.65: 按坐标名称使用矢量类型 – 主机代码

```
for (i = 0; i < 4; i++) {
    positions[i].s[0] = 0.5 * i;
    positions[i].s[1] = 0.5 * i;
    velocities[i].s[0] = 0.5 * sin(i);
    velocities[i].s[1] = 0.5 * cos(i);
}
```

清单 2.66: 按元素索引使用矢量类型 – 主机代码

| OpenCL C 函数 | 简要描述 |
| --- | --- |
| cross | 计算两个 3 维或 4 维矢量的叉积。 |
| dot | 计算因子的点积 |
| distance | 返回 n 维空间中两点之间的欧几里得距离 |
| length | 返回矢量的长度 |
| normalize | 返回归一化的矢量，即方向与原始矢量相同但长度为 1 的矢量。 |

表 2.3: 一些 OpenCL C 矢量函数列表。

| OpenCL C 函数 | 简要描述 |
| --- | --- |
| isnan | 检查参数是否为 NaN |
| isinf | 检查参数是否为无穷大（正或负） |
| isfinite | 检查参数是否为有限值 |
| vloadn | 从打包缓冲区加载对齐的 n 分量矢量值 |
| vstore | 将对齐的 n 分量矢量存储到打包缓冲区 |
| degrees | 将弧度转换为角度 |
| radians | 将角度转换为弧度 |

表 2.4: 针对 float 的其他 OpenCL C 函数列表。

其他有用函数列于表 2.4。

#### 2.11.6. 同步函数

OpenCL 允许内核实例（工作项）在工作组内同步。只有一个同步函数：barrier。该函数必须在组内的所有工作项上执行。它会阻塞操作，直到每个工作项都到达它。它还确保全局或本地内存上的内存一致性。该函数将标志作为参数，用于选择必须刷新哪些内存。该参数可以是 CLK_LOCAL_MEM_FENCE、CLK_GLOBAL_MEM_FENCE 中的一个或多个值。

```
barrier

void barrier(cl_mem_fence_flags flags);

All work-items in a work-group executing the kernel on a processor must execute this function before any are allowed to continue execution beyond the barrier.
```

```
mem_fence

void mem_fence(cl_mem_fence_flags flags);

Orders loads and stores of a work-item executing a kernel.
```

```
read_mem_fence

void read_mem_fence(cl_mem_fence_flags flags);

Read memory barrier that orders only loads.
```

```
write_mem_fence

void write_mem_fence(cl_mem_fence_flags flags);

Write memory barrier that orders only stores.
```

"barrier" 函数在其他并行标准中也很常见，因此经验丰富的程序员使用起来很直观。该函数的示例用法在第 2.11.7 节中显示，因此此处不再显示其他示例。

OpenCL 还允许在程序中显式使用内存栅栏函数。这些函数允许在运行时对内存操作进行排序。barrier 和 fence 之间的区别在于，barrier 同步工作组中的每个工作项，而内存栅栏仅同步指定的内存操作。有三个内存栅栏操作可同步本地 (CLK_LOCAL_MEM_FENCE) 或全局 (CLK_GLOBAL_MEM_FENCE) 内存 – mem_fence、read_mem_fence 和 write_mem_fence。

mem_fence 函数等待所有内存操作完成 – 即，读取和写入指定内存池的操作。另外两个函数仅等待写入或读取操作完成。

barrier 和 fence 函数的存在允许高效的工作项同步。barrier 在每种情况下都有效，但在许多情况下，栅栏函数可以提供更好的效率。





#### 2.11.7. 并行求和计数

An example that uses different memory pools can be seen in listing 2.67. It presents a program containing one kernel called parallel_sum. This implements an algorithm called prefix sum.

可以在清单 2.67 中看到一个使用不同内存池的示例。它展示了一个包含名为 parallel_sum 的一个内核的程序。这实现了一个称为前缀和的算法。

### Algorithm Description

### 算法描述

This algorithm allows for summation of the values from an array. The presented version of the algorithm runs in O(log(n)) time for an array of size n and on O(n) processors. This algorithm uses the local memory to speed up computation and to allow cooperation of work-items in work-groups. The visual representation of the prefix sum algorithm is depicted in figure 2.18.

该算法允许对数组中的值求和。所展示的算法版本在大小为 n 的数组和 O(n) 个处理器上以 O(log(n)) 时间运行。该算法使用局部内存来加速计算，并允许工作组中的工作项之间进行协作。前缀和算法的可视化表示如图 2.18 所示。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_109_0.png)

Figure 2.18: Graphical explanation of prefix sum.

图 2.18：前缀和的图形解释。

The prefix sum is calculated by summing pairs of numbers. This allows for parallelization of this algorithm. For big arrays this algorithm is very efficient. Obviously, there would be no performance gain in cases where data would be copied into OpenCL device, only to calculate the sum. This is because of memory transfers – first the device must be copied into memory located in the device, then it would be calculated; eventually, the data would be copied back into the host. It is very likely that copying data would take more time than the time consumed by the sequential algorithm executed on a CPU. This algorithm is most useful as a part of some larger application.

前缀和是通过对数字对求和来计算的。这使得该算法可以并行化。对于大型数组，该算法非常高效。显然，在将数据复制到 OpenCL 设备仅为了计算和的情况下，不会有性能提升。这是因为内存传输——首先数据必须复制到设备内存中，然后进行计算；最终，数据会复制回主机。数据复制所需的时间很可能超过在 CPU 上执行的顺序算法所消耗的时间。该算法作为某个更大应用程序的一部分时最有用。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_109_1.png)

Figure 2.19: Execution of a prefix sum with four work groups and the (standard_results = 0). Note that the result can be directly processed by another prefix sum.

图 2.19：使用四个工作组和 (standard_results = 0) 执行前缀和。请注意，结果可以直接由另一个前缀和处理。

The presented version of this algorithm can behave in two different ways depending on the constant int standard_results. The first way (standard_results = 0) is to save only the result from each work group into consecutive indexes of a results array. The second (standard_results = 1) copies the whole local memory array into a results array.

该算法的展示版本根据常量 int standard_results 可以表现出两种不同的行为。第一种方式 (standard_results = 0) 是仅将每个工作组的结果保存到结果数组的连续索引中。第二种 (standard_results = 1) 将整个局部内存数组复制到结果数组中。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_110_0.png)

Figure 2.20: Execution of a prefix sum with four work groups and the (standard_results = 1). The result is a partial result of the full classical prefix sum.

图 2.20：使用四个工作组和 (standard_results = 1) 执行前缀和。结果是完整经典前缀和的部分结果。

#### 2.11.8. Parallel Sum – Kernel

#### 2.11.8. 并行求和 – 内核

This version of a prefix sum can utilize the OpenCL execution model, so a kernel can be executed in many work-groups. Obviously, if the execution were performed in only one work-group, the global result would be ready to use just after the kernel exit. A kernel for calculating a prefix sum can be seen in listing 2.67. The kernel execution and determination of which parts of an input array would be processed by which work-group is shown in figures 2.19 and 2.20. This kernel includes simple debugging capabilities using **printf**. This function is available starting with the 1.2 OpenCL API version and is very useful in this example; it also justifies usage of the variable **debug**. If debugging is enabled, information about each kernel instance statistics will be displayed.

此版本的前缀和可以利用 OpenCL 执行模型，因此内核可以在多个工作组中执行。显然，如果仅在一个工作组中执行，全局结果将在内核退出后即可使用。计算前缀和的内核可以在清单 2.67 中看到。内核执行以及输入数组的哪些部分将由哪个工作组处理的判定如图 2.19 和 2.20 所示。此内核使用 **printf** 包含简单的调试功能。此函数从 1.2 OpenCL API 版本开始可用，在本示例中非常有用；它也证明了变量 **debug** 的使用。如果启用调试，将显示每个内核实例统计信息的相关信息。

```
// (1)
constant int debug = 0;
// (2)
kernel void parallel_sum(global float *array, global float *results,
    local float *local_array,
    constant int *standard_results) {
// (3)
int i;
const size_t global_id = get_global_id(0), local_id = get_local_id(0);
const size_t local_size = get_local_size(0), group_id = get_group_id(0);
// (3b)
// local int additions [1];
additions [0] = 0;
// (4)
local_array [local_id] = array [global_id];
barrier(CLK_LOCAL_MEM_FENCE);
// (5)
for (i = 1; i < local_size; i = i * 2) {
if ((local_id % (i * 2)) == 0) {
local_array [local_id] = local_array [local_id] + local_array [local_id + i];
if (debug == 1) atomic_inc(additions);
}
barrier(CLK_LOCAL_MEM_FENCE);
}
// (6)
if (standard_results [0] == 1)
results [global_id] = local_array [local_id];
else
if (local_id == 0)
results [group_id] = local_array [local_id];
// (7)
if (debug) {
#ifdef print
printf("%d: %f\n", global_id, local_array [local_id]);
if (local_id == 0) printf("group %d performed %d add operations\n", group_id,
additions [0]);
#endif
}
}
```

Listing 2.67: OpenCL program for counting parallel sum – slightly modified prefix sum or scan.

清单 2.67：用于计算并行求和的 OpenCL 程序 – 稍作修改的前缀和或扫描。

There are four different memory pools that are disjoint with each other: __constant, __global, __local and __private – corresponding to the global, local, constant and private memory regions. Note that these keywords can also be used without leading underscore characters (""). This is shown in the listing in kernel declaration – after the line marked by (2). This example kernel uses all of the available memory regions. Here is a short description of each of them.

有四个互不相交的不同内存池：__constant、__global、__local 和 __private – 分别对应全局、局部、常量和私有内存区域。请注意，这些关键字也可以不带前导下划线字符 ("") 使用。这在清单的内核声明中显示 – 在标记为 (2) 的行之后。此示例内核使用了所有可用的内存区域。以下是对每个内存池的简要描述。

### The Constant Memory Pool

### 常量内存池

The constant qualifier is used in example 2.67 in two places – the parameter in (2) and the constant value marked by (1). These are two ways of using this memory pool. The constant values are intended to be very fast, thanks to the cache mechanism, but this also prevents them from being writable. Note that variables in program scope can be only in the constant memory region. In the example, this construction allows for algorithm parametrization.

常量限定符在示例 2.67 中的两个位置使用 – (2) 中的参数和标记为 (1) 的常量值。这是使用此内存池的两种方式。常量值旨在非常快速，得益于缓存机制，但这也阻止了它们被写入。请注意，程序作用域中的变量只能位于常量内存区域。在示例中，此结构允许算法参数化。

### The Global Memory Pool

### 全局内存池

Global memory is one of the most common ways of passing arguments to a kernel. Consider the code that can be seen in listing 2.67. In the example in (2), there are two arguments using global memory – the array that is the input array for summation, and the results for the result. These are pointers to the global memory region prepared by the host program.

全局内存是向内核传递参数的最常见方式之一。考虑清单 2.67 中可见的代码。在示例 (2) 中，有两个使用全局内存的参数 – 用于求和的输入数组和用于结果的结果数组。这些是主机程序准备的指向全局内存区域的指针。

### The Local Memory Pool

### 局部内存池

This memory pool is the only memory pool that allows for communication between work-items. Remember that local memory is shared only among work-items from the same work-group. There is no means of global synchronization and communication. In the example, this pool is used both – for calculation and for work-items data exchange mechanism. The third argument in a kernel declaration points to the local memory region allocated for a kernel. This construction has another benefit – the algorithm should run more efficiently, because it reads global memory only once (fragment marked by (4)) and then operates on the local memory (fragment (5)) until the result is calculated. Then it writes it to the global memory (in (6)).

此内存池是唯一允许工作项之间通信的内存池。请记住，局部内存仅在同一工作组的工作项之间共享。没有全局同步和通信的手段。在示例中，此内存池既用于计算，也用于工作项数据交换机制。内核声明中的第三个参数指向为内核分配的局部内存区域。此结构还有另一个好处 – 算法应该运行得更高效，因为它只读取一次全局内存（标记为 (4) 的片段），然后在局部内存（片段 (5)）上操作，直到计算出结果。然后将其写入全局内存（在 (6) 中）。

Local memory is also used for algorithm statistics. The variable additions is declared inside a kernel. The construction marked by (3b) is another way of allocating the local memory buffer. This variable is then increased by every work-item, using atomic_inc in (5). This is an atomic operation and allows for calculation of the number of addition operations performed by this work-group.

局部内存也用于算法统计。变量 additions 在内核内部声明。标记为 (3b) 的结构是分配局部内存缓冲区的另一种方式。然后该变量由每个工作项使用 (5) 中的 atomic_inc 递增。这是一个原子操作，允许计算此工作组执行的加法操作次数。

```
int atomic_inc ( volatile __global int *p );
Read the 32-bit value (referred to as old) stored at the location pointed by p. Compute (old + 1) and store result at the location pointed by p. The function returns old.
```

Note that a local memory region passed as a parameter for a kernel allows for dynamic allocation of this memory. Inside the kernel body, the local memory buffer declarations must be static.

请注意，作为内核参数传递的局部内存区域允许动态分配此内存。在内核体内，局部内存缓冲区声明必须是静态的。

### The Private Memory Pool

### 私有内存池

The variables in the local memory pool are declared inside the kernel function. These are located in fragment (3) of the example that can be seen in listing 2.67. In fact, there is one private variable – i. There are also const values, but they are not in constant memory; these are constants that work exactly like their equivalents in C99. These variables are attached to a work-item, and it cannot be used for data exchange.

局部内存池中的变量在内核函数内部声明。这些位于清单 2.67 中可见的示例片段 (3) 中。事实上，有一个私有变量 – i。还有 const 值，但它们不在常量内存中；这些是与 C99 中的等价物完全相同的常量。这些变量附加到工作项，不能用于数据交换。

#### 2.11.9. Parallel Sum – Host Program

#### 2.11.9. 并行求和 – 主机程序

An application that uses OpenCL must contain two elements – the OpenCL program and the host program. The host code function that calculates a parallel sum can be seen in listings 2.68 and 2.69 for C and C++, respectively.

使用 OpenCL 的应用程序必须包含两个元素 – OpenCL 程序和主机程序。计算并行求和的主机代码函数可以分别在清单 2.68 和 2.69 中看到，用于 C 和 C++。

Both codes define the memory buffers located in the OpenCL context in (2). This must be done, because it is not possible to pass memory pointers directly into a kernel. Next, the kernel parameters are set in (3). Note that not all parameters are set here. The parameters set in (3) are only the ones that are constant for every kernel invocation. The main loop of the algorithm is in (4). This part sets the remaining parameters according to the current step of calculation. Remember that each parameter must be set before the kernel can execute. The kernel is enqueued to run in an NDRange of size i with work-groups of size wgs. This loop allows for iterated execution of the algorithm described in the beginning of section 2.11.7. In each step, the result array and the input array are switched. The results of one parallel sum kernel execution go to the other kernel execution as input value. This loop finishes when the resultant array is of size 1 and that is the result gathered and returned in (5). Note that the order of steps in both – C and C++ – versions is the same; only the code conventions differ. This is because it executes the same algorithm.

两段代码都在 (2) 中定义了位于 OpenCL 上下文中的内存缓冲区。必须这样做，因为无法将内存指针直接传递给内核。接下来，在 (3) 中设置内核参数。请注意，并非所有参数都在此处设置。在 (3) 中设置的参数仅是每次内核调用都保持不变的参数。算法的主循环在 (4) 中。此部分根据当前计算步骤设置其余参数。请记住，每个参数必须在内核执行前设置。内核被排队以在大小为 i 的 NDRange 和大小为 wgs 的工作组中运行。此循环允许对 2.11.7 节开头描述的算法进行迭代执行。在每个步骤中，结果数组和输入数组会切换。一次并行求和内核执行的结果作为输入值传递给另一次内核执行。当结果数组的大小为 1 时，此循环结束，结果在 (5) 中收集并返回。请注意，C 和 C++ 两个版本中的步骤顺序相同；只有代码约定不同。这是因为它们执行相同的算法。





```
cl_float parallelSum(cl_context context, cl_command_queue queue,
        cl_program program, int n, cl_float *array) {
    // (1)
    int i;
    cl_float sum = 0;
    int wgs = 4;
    size_t array_size = sizeof(cl_float) * n;
    cl_int ret;
    cl_int options[] = { 0 };
    cl_kernel parallel_sum;
    parallel_sum = clCreateKernel(program, "parallel_sum", NULL);
    // (2)
    cl_mem array_dev = clCreateBuffer(context,
         CL_MEM_READ_WRITE | CL_MEM_COPY_HOST_PTR, array_size, array, &ret);
    cl_mem results_dev = clCreateBuffer(context,
         CL_MEM_READ_WRITE, array_size, NULL, &ret);
    cl_mem options_dev = clCreateBuffer(context,
         CL_MEM_READ_ONLY | CL_MEM_COPY_HOST_PTR, sizeof(cl_int), options, &ret);
    size_t local_size[1], global_size[1];
    // (3)
    ret = clSetKernelArg(parallel_sum, 2, array_size, NULL);
    ret = clSetKernelArg(parallel_sum, 3, sizeof(options_dev), &options_dev);
    // (4)
    i = n;
    while (i > 0) {
    clFinish(queue);
    ret = clSetKernelArg(parallel_sum, 0, sizeof(array_dev), &array_dev);
    ret = clSetKernelArg(parallel_sum, 1, sizeof(results_dev), &results_dev);
    local_size[0] = (i > wgs) ? wgs : i;
    global_size[0] = i;
    ret = clEnqueueNDRangeKernel(queue, parallel_sum, 1,
         NULL, global_size, local_size, 0, NULL, NULL);
    i /= wgs;
    switchValues(results_dev, &array_dev);
    }
    // (5)
    ret = clEnqueueReadBuffer(queue, array_dev, CL_TRUE, 0, sizeof(cl_float), &sum,
         0, NULL, NULL);
    return sum;
}
```

清单 2.68：并行求和算法的主机代码。C 语言。

```
cl_float parallelSum(cl::Context context, cl::CommandQueue queue,
        cl::Program program, int n, cl_float *array) {
    // (1)
    int i;
    cl_float sum = 0;
    int wgs = 4;
    size_t array_size = sizeof(cl_float) * n;
    cl_int options[] = { 0 };
    cl::Kernel parallel_sum;
    parallel_sum = cl::Kernel(program, "parallel_sum");
    // (2)
    cl::Buffer array_dev(context, CL_MEM_READ_WRITE | CL_MEM_COPY_HOST_PTR,
                         array_size, array);
    cl::Buffer results_dev(context, CL_MEM_READ_WRITE, array_size);
    cl::Buffer options_dev(context, CL_MEM_READ_ONLY | CL_MEM_COPY_HOST_PTR,
                           sizeof(cl_int), options);
    // (3)
    parallel_sum.setArg(2, array_size, NULL);
    parallel_sum.setArg(3, options_dev);
    // (4)
    i = n;
    while (i > 0) {
        parallel_sum.setArg(0, array_dev);
        parallel_sum.setArg(1, results_dev);
        queue.enqueueNDRangeKernel(parallel_sum, cl::NullRange, cl::NDRange(i),
                                   cl::NDRange((i > wgs) ? wgs : i));
        i /= wgs;
        switchValues(&results_dev, &array_dev);
    }
    queue.enqueueReadBuffer(array_dev, CL_TRUE, 0, sizeof(cl_float), &sum);
    return sum;
}
```

清单 2.69：并行求和算法的主机代码。C++ 语言。

```
cl_int r; // this variable is for storing error codes.
cl_context context; // computation context
cl_command_queue queue; // command queue
cl_program program; // this variable will hold our program
cl_kernel vectSumKernel; // this represents specified kernel in program
cl_device_id context_devices[1]; // list of devices included in context
```

清单 2.70：向量求和示例中使用的变量。

### 2.12. OpenCL 主机程序结构

OpenCL 应用程序由两种代码组成：一种在主机上执行，另一种在计算设备上执行。主机代码是程序的监督程序。其职责是将 OpenCL 程序加载到内存中，对其进行编译并选择要使用的内核。它还负责检查错误、管理内存缓冲区以及提供用户交互。

本节将讨论适用于多种应用的主机代码。此处的设备代码非常小。OpenCL 标准的制定旨在尽可能赋予程序员控制权。为此需要付出的代价是编写用于使用设备和准备内核执行的额外代码。

大多数 OpenCL 应用程序的执行可以通过其执行的步骤序列来概括。通常的 OpenCL 主机代码包含四个不同的步骤：

- 初始化 - 创建上下文
- 准备 OpenCL 程序 - 创建内核
- 计算 - 创建命令队列、执行内核和管理内存缓冲区
- 释放资源（上下文、队列、内核）

这些步骤并不总是适用，但大多数时候都会使用。OpenCL 程序在应用程序启动时加载和编译。当然，也存在此模型不适用的情况——例如，需要运行动态生成代码的应用程序。

请注意，在实际中，这些步骤应在专用函数或对象中执行。

以下示例程序将执行浮点向量求和。这是一个非常简化的示例，不会从用户处加载动态分配的向量。它也不执行足够的错误检查，而生产环境实现中需要进行错误检查。

这些限制是合理的，因为此处的代码应尽可能清晰。稍后使用的变量在清单 2.70 中定义。这些变量保存了关于最重要 OpenCL 对象的全局信息。名为 `context` 的变量保存 OpenCL 上下文，`queue` 表示将接收并执行命令的命令队列，而 `program` 存储 OpenCL 程序。

```
cl_platform_id platforms[4]; // list of available platforms
cl_uint num_platforms; // number of OpenCL platforms
cl_context_properties context_properties[3];
// First we have to obtain available platforms
r = clGetPlatformIDs((cl_uint)2, platforms,
                     &num_platforms);
// next we have to select one platform, we can choose first one available.
context_properties[0] = (cl_context_properties)CL_CONTEXT_PLATFORM;
context_properties[1] = (cl_context_properties)platforms[0];
context_properties[2] = (cl_context_properties)0;

// now we can initialize our computational context
context = clCreateContextFromType(context_properties,
                                  CL_DEVICE_TYPE_ALL, NULL, NULL, &r);
if (r == CL_SUCCESS)
    printf("err:%d\n", r); exit(-1);
// We have to obtain devices which are included in context
r = clGetContextInfo(context, CL_CONTEXT_DEVICES,
                     1 * sizeof(cl_device_id), context_devices, NULL);
```

清单 2.71：OpenCL 的简单初始化。

#### 2.12.1. 初始化

为了创建计算上下文，OpenCL 要求应用程序选择 OpenCL 实现和设备。通常无法通过选择默认实现和设备来自动完成。在此阶段，应用程序还可以查询不同实现可用的设备。

在清单 2.71 中，有一种初始化 OpenCL 上下文的简单方法。它调用 clGetPlatformIDs 以获取可用平台列表。此处，它只检索一个平台。下一步是创建上下文。OpenCL 提供了 clCreateContextFromType 函数用于创建计算上下文。该函数必须至少设置前两个参数——属性和设备类型。请注意，在 OpenCL 标准 1.2 版本中，属性只能包含一个带有相应 cl_platform_id 的 CL_CONTEXT_PLATFORM。无法创建包含多个平台的上下文。如果属性设置为 NULL，则该函数的行为取决于具体实现，因此不再进一步讨论。设备类型是一个位字段，用于标识新创建的上下文中应包含哪种设备或哪些设备。在此示例中，上下文是使用所有可用设备创建的。

还可以检查设备频率和处理器数量，以便应用程序可以估计性能并选择最快的可用设备。可以使用 API 调用 clGetDeviceInfo 来完成此操作，并将参数 param_name 设置为 MAX_COMPUTE_UNITS 和 MAX_CLOCK_FREQUENCY。

清单 2.72 中可见的初始化代码展示了第二种更复杂的方法。Flops 使用公式 2.1 中所示的简单公式估算，其中 mcu 代表最大计算单元数，mcf 代表最大时钟频率。





```c
int i, j; // counters
cl_platform_id platforms[32]; // list of available platforms
cl_uint num_platforms; // number of OpenCL platforms
cl_context_properties context_properties[3];
cl_platform_id fastestPlatform = 0;
cl_device_id fastestDevice = 0;
cl_uint flopsMax = 0;
// First obtain available platforms
r = clGetPlatformIDs((cl_uint)32, platforms, &num_platforms);
if (r != CL_SUCCESS) // error handling:
    fflush(stdout);
cl_uint devsCount = 0;
cl_uint devices_freq, num_cu;
clGetDeviceIDs(platforms[i], CL_DEVICE_TYPE_ALL, 0, NULL, &devsCount);
printf("There are %d devices on platform %d\n", devsCount, i);
devices = (cl_device_id *)malloc(sizeof(cl_device_id) * devsCount);
clGetDeviceIDs(platforms[i], CL_DEVICE_TYPE_ALL, devsCount, devices, NULL);
for (j = 0; j < devsCount; j++) {
    clGetDeviceInfo(devices[j], CL_DEVICE_MAX_CLOCK_FREQUENCY,
                    sizeof(devices_freq), &devices_freq, NULL);
    clGetDeviceInfo(devices[j], CL_DEVICE_MAX_COMPUTE_UNITS,
                    sizeof(num_cu), &num_cu, NULL);
    printf("Flops (estimated): %d Mflops (%d MHz * %d units)\n",
           devices_freq * num_cu, devices_freq, num_cu);
    if (flopsMax < (devices_freq * num_cu)) {
        fastestPlatform = platforms[i];
        fastestDevice = devices[j];
        flopsMax = devices_freq * num_cu;
    }
}
free(devices); devices = NULL;
}
printf("Selected device with estimated : %d Mflops\n", flopsMax);
// select platform
context_properties[0] = (cl_context_properties)CL_CONTEXT_PLATFORM;
context_properties[1] = (cl_context_properties)fastestPlatform;
context_properties[2] = (cl_context_properties)0;
// Initialize computational context
context = clCreateContext(context_properties, 1, &fastestDevice, NULL, NULL, &r);
if (r != CL_SUCCESS) printf("Error: %d\n", r); exit(-1);
context_devices[0] = fastestDevice;
```

清单 2.72：使用最快（估计）的可用设备初始化 OpenCL 上下文。

flops = mcu x mcf (2.1)

请注意，结果非常不精确。这是因为该公式假设每个浮点运算仅使用一个设备时钟周期完成。所假设的行为并不总是实现。该假设之所以合理，是因为其实现简单，并且在设备间性能差异足够大时，它能选出最快的设备。

应用程序使用 clGetPlatformIDs 获取可用平台列表。此处假设可用平台不超过 32 个。应用程序遍历所有平台。在每次迭代中，它使用 clGetDeviceIDs 获取当前平台上的设备数量。当第四个参数设置为 NULL 时，该函数会将最后一个参数设置为平台中所有设备的数量。接下来，程序为可用设备 ID 列表分配缓冲区，并再次使用 clGetDeviceIDs 读取它们，此时已设置缓冲区及其大小。使用 clGetDeviceInfo 检查每个 OpenCL 设备的信息。它检查设备频率和设备计算单元。通过比较估算的 flops，可以选择性能最高的平台和设备。

最后一步是使用 clCreateContext 函数创建上下文。与 clCreateContextFromType 不同，此函数允许指定要使用的特定设备和平台。最后一条指令保存设备 ID，以供示例应用程序后续阶段使用，尤其是在检查构建日志时。

#### 2.12.2. OpenCL 程序的准备

在示例中，程序代码存储在名为 vectSumSrc 的变量中。执行向量求和的内核在清单 2.73 中显示。关键字 kernel 告诉 OpenCL 编译器该函数可用作内核。该内核名为 vectSum，并接受四个参数：

- v1 – 指向全局内存的指针，用于存储第一个向量作为 float 值数组。
- v2 – 指向全局内存的指针，用于存储第二个向量作为 float 值数组。
- r – 结果向量。这也指向全局内存。
- n – 向量的大小。该参数直接由函数 clSetKernelArg 传递。

每个内核实例计算其自身的向量元素。工作项的唯一 ID 使用 OpenCL C 语言函数 get_global_id 检索。内核编程的更全面描述可在第 2.11 节中找到。

内核的加载和编译通常在创建上下文后立即进行。应用程序需要创建一个已编译的程序对象。程序可以使用 clCreateProgramWithBinary 作为二进制加载，或使用 clCreateProgramWithSource 作为源代码加载。最常见的方法是使用源代码，因为它使应用程序更具可移植性，并允许使用动态生成的代码。从二进制加载程序通常用于加速应用程序初始化。特定于供应商的程序形式可以使用 clGetProgramInfo 获取。然后可以将其存储在缓存中以供下次使用。二进制 OpenCL 程序的示例缓存在第 2.12.3 节中介绍。

下一步是使用 clBuildProgram 构建 OpenCL 程序。此函数为设备上的执行准备程序。它生成可在设备上执行的二进制表示。即使已使用 clCreateProgramWithBinary 函数创建程序，也必须始终执行此函数。

```c
char *vectSumSrc =
    "kernel void vectSum ( "
    "   global float *v1, "
    "   global float *v2, "
    "   global float *r, "
    "   int n) { "
    "   const int i = get_global_id(0); "
    "   r[i] = v1[i] + v2[i]; "
    " } ";
```

清单 2.73：包含一个内核的 OpenCL 程序。该内核计算向量和。

```c
cl_program clCreateProgramWithBinary ( cl_context context, cl_uint num_devices,
    const cl_device_id *device_list, const size_t *lengths, const unsigned char
    **binaries, cl_int *binary_status, cl_int *errcode_ret );
```

为上下文创建程序对象，并将 binary 指定的二进制位加载到程序对象中。

这是因为二进制形式可以是特定于实现的中间表示（例如汇编）或特定于设备的可执行位，甚至两者兼有。如果程序是使用源代码创建的，此函数会将其编译为可执行的二进制形式。可以使用 `clGetProgramBuildInfo` 检查编译日志。

```c
cl_int clGetProgramBuildInfo ( cl_program program, cl_device_id device,
    cl_program_build_info param_name, size_t param_value_size,
    void *param_value, size_t *param_value_size_ret );
```

返回程序对象中每个设备的生成信息。

在清单 2.74 中，有一个将程序加载到内存、构建它并创建内核对象的示例。包含错误检查。OpenCL 允许获取构建日志。编译后始终可用此日志，但在失败时使用最有用。它包含关于编译过程和错误位置的人类可读信息。要检索它，使用函数 `clGetProgramBuildInfo`。所需参数是要查询的程序和设备。构建日志作为以 null 结尾的字符串存储在缓冲区中。输出字符串格式特定于实现，因此在大多数情况下无法自动解析，但在应用程序开发阶段它证明非常有用。

#### 2.12.3. 使用二进制 OpenCL 程序

OpenCL 程序是针对给定硬件品牌和型号编译的。可执行文件不可移植，因此在大多数情况下，程序的源代码表示

```c
// load program into context
program = clCreateProgramWithSource(context,
    1, (const char **)(&vecSumSrc),
    NULL, &r);
// compile program
r = clBuildProgram(program, 0, NULL, NULL, NULL, NULL);
if (r != CL_SUCCESS) {
    char buffer[4096];
    printf("Error building program.\n");
    clGetProgramBuildInfo(program, context_devices[0],
        CL_PROGRAM_BUILD_LOG,
        sizeof(buffer), buffer, NULL);
    printf("Compilation log:\n%s\n", buffer);
    exit(0);
}
// create kernel object
vecSumKernel = clCreateKernel(program, "vecSum", &r);
```

清单 2.74：将 OpenCL 程序加载到上下文中并创建内核对象。

是一个不错的选择。但是，可以获取并重用二进制表示。这对于大型项目非常有用，因为编译可能会消耗大量时间。这种方法也是向用户隐藏算法解决方案的一种方式。读者应注意，不建议使用此方法进行代码混淆，因为二进制程序表示可能在不同版本的硬件上，甚至在同一硬件的不同驱动程序版本上失败。此功能的预期用途是优化应用程序加载时间。

清单 2.75 和 2.76 展示了已编译代码用法的示例。此示例实现了将二进制表示用作 OpenCL 程序缓存的用法。假设程序仅针对一个设备编译。

在此示例中，包含二进制程序表示的文件采用以下格式：

- 首先 sizeof(binary_program_size) 个字节存储二进制数据的大小。
- 接下来是 binary_program_size 字节的二进制设备程序。

生成文件名的第一步在清单 2.75 中显示。这一点很重要，因为应该有某种方法来确定代码是为哪个设备编译的。此代码示例检索此示例中使用的设备的设备名称和供应商名称。使用函数 clGetDeviceInfo 获取设备信息。此处，为简单起见，缓冲区的大小固定。文件名生成为一系列十六进制数字。生成的文件名存储在名为 file_name 的变量中。

清单 2.76 中的代码检查带有已编译二进制文件的文件是否存在。如果存在二进制文件，则此主机代码将已编译程序加载到大小为 binary_program_size 的内存缓冲区 binary_program 中。函数 clCreateProgramWithBinary 使用给定的二进制缓冲区创建 OpenCL 程序对象。请注意，此缓冲区的格式特定于实现。在大多数情况下，它在不同设备之间不可移植。





```c
size_t str_size;
char dev_name [500], vendor_name [500], file_name [1024];
FILE *file;
unsigned char *binary_program;
size_t binary_program_size;
// check the current device name and vendor and generate appropriate file name
r = clGetDeviceInfo(context_devices [0], CL_DEVICE_NAME, 500, dev_name, &str_size);
r = clGetDeviceInfo(context_devices [0], CL_DEVICE_VENDOR, 500, vendor_name,
&str_size);
sprintf(file_name, "%s_%s", vendor_name, dev_name);
strcat(file_name, ".bin");
// the file name will be modified in order to work with any modern operating system
for (i = str_size - 1; i >= 0; i--) {
file_name [i * 2] = (file_name [str_size - 1 - i] & 0xf) + 'a';
file_name [i * 2 + 1] = (file_name [str_size - 1 - i] >> 4) + 'a';
}
file_name [str_size * 2] = 0;
strcat(file_name, ".bin");
```

### 清单 2.75: 为给定架构生成文件名.

即使已加载二进制表示，也必须使用函数 clBuildProgram。此阶段允许 OpenCL 实现以二进制形式处理程序。某些供应商使用此阶段进行链接或处理汇编格式。

如果二进制文件不存在，则需要从源代码进行编译。此部分的操作与清单 2.74 中的方式相同。编译后，可以使用带有开关 CL_PROGRAM_BINARY_SIZES 的 clGetProgramInfo 读取程序大小。之所以使用复数形式，是因为可能存在针对多个设备编译的程序。此大小保存到变量 binary_program_size 中。接下来，分配内存缓冲区以存储编译程序的 binary_program_size 字节。使用带有 CL_PROGRAM_BINARIES 开关的 clGetProgramInfo 函数将编译后的程序数据读入内存缓冲区。此操作后，二进制数据将保存到文件中以供将来使用。

此处的最后一步是创建内核对象。这通常通过使用 clCreateKernel 完成。在两种情况下，都可以提供二进制程序数据。

清单 2.77 展示了获取程序编译针对的每个设备的二进制表示的替代方法。步骤几乎相同，只是使用 program_dev_n 个二进制文件而不是一个。

#### 2.12.4. 计算

在此阶段，将执行实际计算。这里，将分配或释放设备上的缓冲区并执行数据传输。在清单 2.78 中，有一个计算向量和的非常简短的示例。内核已在 2.12.2 节中初始化，是时候在实际计算中使用它了。仅凭此示例相比顺序版本不会显示任何性能改进，

```c
1 file = fopen(file_name, "rb");
2 if (file == NULL) {
3 printf("Loading binary file %s\n", file_name);
4 fread(&binary_program_size, sizeof(binary_program_size), 1, file);
5 binary_program = (unsigned char *)malloc(binary_program_size);
6 fread(binary_program, binary_program_size, 1, file);
7 program = clCreateProgramWithBinary(context, 1, context_devices,
8 &binary_program_size, (const unsigned char **)&binary_program, NULL, &r);
9 if (r != CL_SUCCESS) exit(-1);
10 fclose(file);
11 if (clBuildProgram(program, 0, NULL, NULL, NULL, NULL) != CL_SUCCESS)
12 exit(-1);
13 } else {
14 printf("Saving binary file %s\n", file_name);
15 // load program into context
16 program = clCreateProgramWithSource(context, 1,
17 (const char **)&(vecSumSrc), NULL, &r);
18 if (r != CL_SUCCESS) exit(-1);
19 if (clBuildProgram(program, 0, NULL, NULL, NULL, NULL) != CL_SUCCESS) exit(-1);
20 // save binary data
21 clGetProgramInfo(program, CL_PROGRAM_BINARY_SIZES, sizeof(size_t),
22 &binary_program_size, NULL);
23 binary_program = (unsigned char *)malloc(binary_program_size);
24 clGetProgramInfo(program, CL_PROGRAM_BINARIES, sizeof(unsigned char *),
25 &binary_program, &str_size);
26 file = fopen(file_name, "wb");
27 fwrite(binary_program, 1, sizeof(size_t), file);
28 fwrite(binary_program, 1, binary_program_size, file);
29 fclose(file);
30 }
31 // create kernel object
32 vecSumKernel = clCreateKernel(program, "vecSum", &r);
33 if (r != CL_SUCCESS) exit(-1);
34 free(binary_program);
```

### 清单 2.76: 选择 OpenCL 程序的源代码或二进制形式. 示例展示了缓存问题的解决方法.

因为内存传输会损害计算性能。但作为较大项目的一部分，此方法非常有用。

清单 2.78 的前几行可以准备存储向量的主机缓冲区和结果向量的缓冲区。在实际应用中，这些向量会长得多，并以更复杂的方式初始化，例如从文件中读取。变量 `vectorSize` 用于存储输入向量的大小。接下来，有三个类型为 `cl_mem` 的变量，将稍后初始化。这些是指向 OpenCL 设备中内存缓冲区的指针。这是从主机程序引用内存对象的方式。

API 调用 `clCreateCommandQueue` 创建命令队列对象。每项计算和数据传输都通过将命令放入队列来执行。第三个参数 – `properties` – 设置为 0，表示此队列使用默认选项创建。命令将按顺序执行，且分析功能被禁用。

```c
1  cl_uint program_dev_n;
2  clGetProgramInfo( program, CL_PROGRAM_NUM_DEVICES, sizeof(cl_uint), &program_dev_n,
3                  NULL );
4  size_t binaries_sizes[program_dev_n];
5  clGetProgramInfo(program, CL_PROGRAM_BINARY_SIZES, program_dev_n*sizeof(size_t),
6                  binaries_sizes, NULL );
7  char **binaries = malloc(sizeof(char *) * program_dev_n);
8  for (size_t i = 0; i < program_dev_n; i++)
9      binaries[i] = malloc(sizeof(char *) * binaries_sizes[i] + 1);
10 clGetProgramInfo(program, CL_PROGRAM_BINARIES, program_dev_n*sizeof(size_t),
11                 binaries, NULL);
```

### 清单 2.77: 获取所有设备的二进制表示.

```c
1  cl_float vector1 [3] = { 1, 2, 3.1 }; // sample input data
2  cl_float vector2 [3] = { 1.5, 0.1, -1 };
3  cl_float result [3];
4  cl_int vectorSize = 3; // size of input data
5  cl_mem vector1_dev, vector2_dev, result_dev; // memory on the device
6  printf("vector1 = %.1f,%.1f,%.1f\n", vector1 [0], vector1 [1], vector1 [2]);
7  printf("vector2 = %.1f,%.1f,%.1f\n", vector2 [0], vector2 [1], vector2 [2]);
8  // set up the OpenCL context, command queue, context
9  queue = clCreateCommandQueue(context, context_devices [0], 0, &r);
10 // we have to prepare memory buffer on the device
11 vector1_dev = clCreateBuffer(context, CL_MEM_READ_ONLY | CL_MEM_COPY_HOST_PTR,
12                 vectorSize * sizeof(cl_float), vector1, &er);
13 vector2_dev = clCreateBuffer(context, CL_MEM_READ_ONLY | CL_MEM_COPY_HOST_PTR,
14                 vectorSize * sizeof(cl_float), vector2, &er);
15 result_dev = clCreateBuffer(context, CL_MEM_WRITE_ONLY,
16                 vectorSize * sizeof(cl_float), NULL, &er);
17 // set parameters for kernel
18 clSetKernelArg(vecSumKernel, 0, sizeof(cl_mem), &vector1_dev);
19 clSetKernelArg(vecSumKernel, 1, sizeof(cl_mem), &vector2_dev);
20 clSetKernelArg(vecSumKernel, 2, sizeof(cl_mem), &result_dev);
21 clSetKernelArg(vecSumKernel, 3, sizeof(cl_int), &vectorSize);
22 // add execution of kernel to command queue
23 size_t dev_global_work_size [1] = { vectorSize };
24 size_t dev_local_work_size [1] = { 1 };
25 clEnqueueNDRangeKernel(queue, vecSumKernel, 1, NULL, dev_global_work_size,
26                 dev_local_work_size, 0, NULL, NULL);
27 clEnqueueReadBuffer(queue, result_dev, CL_TRUE, 0,
28                 vectorSize * sizeof(cl_float), result, 0, NULL, NULL);
29 printf("result = %.1f,%.1f,%.1f\n", result [0], result [1], result [2]);
30 // free memory buffer
31 clReleaseMemObject(vector1_dev);
32 clReleaseMemObject(vector2_dev);
33 clReleaseMemObject(result_dev);
```

### 清单 2.78: 计算和内存管理.

现在是时候在设备内存中创建缓冲区了。这是使用 clCreateBuffer 完成的。在示例中，用于保存操作数的设备缓冲区被创建并初始化为从 vector1 和 vector2 复制的值。此行为由标志中的 CL_MEM_COPY_HOST_PTR 设置驱动。标志 CL_MEM_READ_ONLY 将缓冲区标记为内核只读。这可以允许驱动程序更好地优化内存访问并减少易出错的源代码。最后一个仅创建缓冲区而不初始化它。缓冲区由标志 CL_MEM_WRITE_ONLY 标记为只写。

内核参数使用函数 clSetKernelArg 设置。此函数将内核对象、参数编号、参数大小和参数作为参数。内核参数从 0 开始编号。最后一个参数 vectorSize 只是简单类型的一个元素，因此可以直接传递。在生产实现中，应检查错误，但在示例中假设如果上下文和内核已成功创建，则应用程序的其余部分将正常工作。

请注意，参数一旦设置，就会保持其值。传递给内核的值会被复制。例如，在调用 clSetKernelArg 后更改 vectorSize 值不会影响内核中可见的值。

内核执行通过命令队列使用 clEnqueueNDRangeKernel 或 clEnqueueTask 完成。第二个函数将单个内核实例的执行入队，不适用于对向量求和的内核。在示例中，内核将被入队以在大小为 vectorSize 的一维工作空间中执行。这是使用参数 dev_global_work_size 实现的。请注意，清单 2.73 中的内核仅使用一个带 0 作为参数的 get_global_id。这是因为函数 clEnqueueNDRangeKernel 创建的一维计算空间，可以在清单 2.78 的第 24 行看到。

现在应使用 clEnqueueReadBuffer 检索结果。此函数将将设备内存缓冲区内容复制到主机内存缓冲区的命令放入队列。这是一个阻塞函数，因为第三个参数 – blocking_read – 设置为 1。如果设置为 0，则命令将立即返回，而不等待命令完成。

请注意，在调用 clEnqueueReadBuffer 函数时，内核可能仍在执行。队列作为并行任务处理，放入其中的对象并不总是立即执行。清单 2.78 中展示的解决方案展示了使用此函数同步主机和设备程序的方法。同步它们的另一种方法是使用 clFinish。

最后一步是释放内存缓冲区。这是通过使用函数 clReleaseMemObject 完成的。此函数递减内存对象引用计数；当其达到 0 时，内存将被释放。

```
cl_int clReleaseMemObject ( cl_mem memobj );
```

递减内存对象引用计数。在 memobj 引用计数变为零且使用 memobj 的命令队列上排队执行的命令完成后，将删除内存对象。





```cpp
1 // free kernel and program
2 clReleaseKernel(vecSumKernel);
3 clReleaseProgram(program);
4 
5 // free resources
6 clReleaseCommandQueue(queue);
7 r = clReleaseContext(context);
```
清单 2.79: 释放 OpenCL 对象。

#### 2.12.5. 资源释放

clReleaseKernel

cl_int clReleaseKernel ( cl_kernel kernel );

递减内核引用计数。内核对象在保留到内核的实例数变为零且内核对象不再被任何使用该内核的入队命令需要时被删除。

clReleaseCommandQueue

cl_int clReleaseCommandQueue ( cl_command_queue command_queue );

递减命令队列引用计数。在命令队列引用计数变为零且排队到命令队列的所有命令都已完成后，命令队列将被删除。

clReleaseProgram

cl_int clReleaseProgram ( cl_program program );

递减程序引用计数。在与程序关联的所有内核对象都已删除且程序引用计数变为零后，程序对象将被删除。

clReleaseContext

cl_int clReleaseContext ( cl_context context );

递减上下文引用计数。

每个编写良好的应用程序都应执行资源清理。缓冲区在前一阶段（计算）中进行了管理。在当前阶段，应用程序应释放计算上下文、命令队列、内核和程序。执行这些操作的代码如清单 2.79 所示。请注意，根据 OpenCL 1.2 标准规范，仅在不再有对上下文的引用且所有附加到它的对象也都被释放时，才会释放上下文。

```cpp
#include <cstdlib>
#include <vector>
#include <iostream>

#define __CL_ENABLE_EXCEPTIONS
#if defined(__APPLE__) || defined(__MACOSX)
#include <OpenCL/cl.hpp>
#else
#include <CL/cl.hpp>
#endif
```
清单 2.80: 宏定义和必要的头文件

```cpp
cl::Context context; // computation context
cl::CommandQueue queue; // command queue
cl::Program program; // this variable will hold specified kernel in program
cl::Kernel vecSumKernel; // this represents specified kernel in program
std::vector<cl::Device> devices; // list of devices included in context
```
清单 2.81: 向量求和示例的全局变量

### 2.13. C++ 中 OpenCL 主机程序的结构

再次考虑向量求和算法。C++ 主机代码结构基本与 C 相同。步骤也相同：

- 初始化 – 创建上下文和命令队列
- OpenCL 程序准备 – 创建内核
- 计算 – 执行内核并管理内存缓冲区
- 资源释放（上下文、队列、内核）

头文件和宏 `__CL_ENABLE_EXCEPTIONS` 的定义可见于清单 2.80。该定义允许使用异常。对许多人来说，这是处理错误的更便捷方式，也与面向对象编程范式兼容。

请注意，存在一个条件块——一个用于 Apple，一个用于其他平台——因为在 MacOS X 中，头文件存储在特定于该系统的不同位置。在其他系统上，头文件位于 CL 目录中，这对于例如 OpenGL（目录 GL）的用户来说很直观。

整个示例中使用的变量在清单 2.81 中。这些是具有空构造函数的对象。

变量 `context` 存储表示 OpenCL 上下文的对象。每个计算都在上下文中执行，因此它是 OpenCL 应用程序中最重要的对象。

命令队列对象存储在变量 `queue` 中。在示例中，只有一个命令队列。请注意，OpenCL 允许使用多个命令队列。

```cpp
std::vector < cl::Platform > platforms; // list of available platforms
cl::Context_properties context_properties [3];
// First we have to obtain available platforms
cl::Platform::get(&platforms);
// next we have to select one platform, we can choose first one available.
context_properties [0] = (cl_context_properties)CL_CONTEXT_PLATFORM;
context_properties [1] = (cl_context_properties)(platforms [0])();
context_properties [2] = (cl_context_properties)0;
// now we can initialize our contextual context
context = cl::Context(CL_DEVICE_TYPE_ALL, context_properties);
// next we have to prepare command queue
contextDevices = context.getInfo < CL_CONTEXT_DEVICES > ();
// next we have to prepare command queue
queue = cl::CommandQueue(context, contextDevices [0]);
```
清单 2.82: 必要对象的初始化

程序由 `_program_` 变量表示。它将存储编译后的程序——在本示例中，只有一个内核。该内核由变量 `_vectSumKernel_` 表示。

#### 2.13.1. 初始化

许多 OpenCL 应用程序常用的初始化步骤在清单 2.82 中。初始化中使用了几个临时变量 – `_platforms_` 和 `_context_properties_`。第一个用于存储可用平台列表，并由 `cl::Platform::get` 方法设置。第二个变量存储将用于创建新上下文的属性。属性是 `cl_context_properties` 值的列表。列表的末尾由 0 值标记。在示例中，此列表中存储的唯一信息是所选平台。它是第一个可用平台。上下文由构造函数 `cl::Context` 创建。它将包含在上下文中的设备类型和属性列表作为参数。

接下来，创建命令队列。命令队列是实际在设备上执行命令的元素。主机不能直接调用内核；它必须将它们放入队列。也可以定义多个命令队列。

#### 2.13.2. OpenCL 程序的准备

内核与 C 示例中的相同；可见于清单 2.83。内核源代码存储在名为 `_vectSumSrc_` 的变量中。这种方法的好处是非常简单，但对内核代码的任何更改后，整个项目都必须重新编译。

编译过程如清单 2.84 所示。它包含四个步骤：将源代码加载到源代码列表中，创建程序，编译它，并从程序中创建内核对象。`cl::Program::Sources` 实际上是一对（字符串及其长度）的向量。第二步由构造函数 `cl::Program` 完成。它接受上下文——程序将在此上下文中存在——和源代码列表。这个

```cpp
1 cl::Program::Sources sources;
2 std::string source_code(vectSumSrc);
3 sources.push_back(std::make_pair(source_code.c_str(), source_code.length()));
4 program = cl::Program(context, sources);
5 try {
6 program.build(contextDevices);
7 }
8 catch (cl::Error &e) {
9 std::cerr << "Compilation build error log:" << std::endl <<
10 program.getBuildInfo <CL_PROGRAM_BUILD_LOG > (contextDevices [0]) << std::endl;
11 throw e;
12 }
13 vectSumKernel = cl::Kernel(program, "vectSum");
```
清单 2.84: OpenCL 程序的编译

列表在本示例中只包含一个源。最后一步是使用方法 cl::Program::build 构建程序。程序以源代码形式存在，因此构建操作将对其进行编译。使用异常进行错误检查。唯一应拦截的异常是 cl::Error。在出错时，将显示构建日志，并将异常进一步抛到执行栈顶部。

#### 2.13.3. 使用二进制 OpenCL 程序

OpenCL 标准允许获取 OpenCL 程序的编译二进制形式，并使用二进制程序表示而非源代码。这允许缓存程序。这有助于加快应用程序加载时间，还允许应用程序的二进制分发（但会限制可移植性）。本示例中加载二进制程序的部分也可用于使用嵌入式 OpenCL 实现且没有编译器的应用程序。

使用缓存加载 OpenCL 程序的示例分布在清单 2.85、2.86、2.87 和 2.88 中。本示例代码保存的文件采用以下格式：前 4 或 8 字节存储 size_t 数字，用于指示二进制程序数据的大小，随后是数据本身。





### 清单 2.85: 带缓存的 C++ 程序编译

```cpp
cl::Program createProgram(cl::Context &context, std::string source_code,
             const std::string params = "") {
// (1)
cl_int r;
cl::Program::Binaries binaries;
cl::Program::Sources sources;
cl::Program program;
std::vector<cl::Device> devices = context.getInfo<CL_CONTEXT_DEVICES>();
// (2)
try {
    (3)
    binaries = loadBinaries(context, params);
}
// (4)
program = cl::Program(context, devices, binaries);
try {
    program.build(devices, NULL);
} catch (cl::Error e) {
    std::cout << "Compilation build error (" << params << ") log." << std::endl;
    std::cout << program.getBuildInfo<CL_PROGRAM_BUILD_LOG>(devices[0]) << std::endl;
    throw e;
}
// (5)
} catch (cl::Error &e) {
    (6)
    sources.insert(sources.end(),
    std::make_pair(source_code.c_str(), source_code.length()));
}
// (7)
program = cl::Program(context, sources, &r);
try {
    program.build(devices, params.c_str());
} catch (cl::Error e) {
    std::cout << "Compilation build error (" << params << ") log." << std::endl;
    std::cout << program.getBuildInfo<CL_PROGRAM_BUILD_LOG>(devices[0]) << std::endl;
    throw e;
}
// (8)
saveBinaries(context, program, params);
}
return program;
}
```

本示例的主要部分可以在清单 2.85 中看到。该示例使用异常机制，而不是传统的 **如果-那么-否则**。首先，它尝试使用函数 **加载二进制文件** 从磁盘加载二进制程序（由 (3) 标记）。如果成功，类型为 `cl::Program` 的对象 _程序_ 将使用加载的二进制文件创建并构建（由 (4) 标记）。完成这些步骤后，二进制 OpenCL 程序即可使用。

如果出现错误，例如找不到缓存的二进制文件，则会生成异常。该异常在由 (5) 标记的块中被捕获。然后从字符串 source_code 给出的源代码（由 (6) 标记的行）加载程序。然后使用方法 cl::Program::build 进行编译和构建。如果编译成功，则使用函数 saveBinaries（由 (8) 标记的行）将二进制文件写入磁盘。函数 loadBinaries 和 saveBinaries 分别在清单 2.86 和 2.87 中。

请注意，即使可以加载二进制程序，它仍然需要构建。这允许 OpenCL 实现执行一些预处理——例如，动态链接到某些库。

二进制程序的加载可以在清单 2.86 中看到。它被封装在名为 loadBinaries 的函数中。它首先获取上下文中的设备列表。这是使用方法 cl::Context::getInfo 并由 CL_CONTEXT_DEVICES 参数化完成的。这是必要的，因为 OpenCL 允许针对指定设备进行编译。在示例中，编译在所有可用设备上执行，但也可以只针对一个设备编译。接下来，函数 loadBinaries 遍历所有设备，对于每个设备，它尝试打开由函数 generateFileName 生成名称的文件。该函数可以在清单 2.88 中看到，它仅根据设备名称生成文件名。生成文件名后，应用程序检查该文件是否存在。如果存在，则将其加载并放入程序二进制对象中。OpenCL 提供了表示二进制程序的 cl::Program::Binaries 类。如果所有所需数据都可用，它将返回一个准备好的 cl::Program::Binaries 对象。如果文件不存在或发生其他任何问题，它会抛出类型为 cl::Error 的异常。

保存二进制程序表示的函数可以在清单 2.87 中看到。它介绍了函数 saveBinaries，该函数从上下文中获取二进制程序表示并将其保存到文件中——每个程序编译过的设备一个文件。

首先，清单 2.87 中的函数 saveBinaries 获取程序编译所针对的设备列表（由 (2) 标记的行）。这是使用方法 cl::Program::getInfo 并指定 CL_PROGRAM_DEVICES 完成的。它还必须检索二进制数据的大小。这是使用相同的方法但指定 CL_PROGRAM_BINARY_SIZES 完成的。下一步是在由 (3) 标记的循环中为每个二进制程序数据分配内存。二进制文件使用带有参数 CL_PROGRAM_BINARIES 的方法 cl::Program::getInfo 获得。该方法将二进制程序表示填充到 char 数组的向量中。请注意，OpenCL 实现可以以任何格式返回此数据，因此它可以是汇编代码、x86 可执行二进制文件或其他一些数据。OpenCL 提供的唯一信息是数据的大小和数据本身。

数据的实际保存在由 (5) 标记的 for 循环中执行。它为每个设备保存二进制文件。文件名使用清单 2.88 中显示的函数 generateFileName 生成——与 loadBinaries 中使用的相同函数。

本示例的完整源代码可在附带磁盘上找到。请注意，此方法的预期用途是优化程序加载时间，因此将其用作代码混淆手段非常危险。不同版本的硬件，甚至同一硬件上的不同版本驱动程序，可以使用不同的程序表示。

### 清单 2.86: 二进制程序表示的加载

```cpp
cl::Program::Binaries loadBinaries(cl::Context &context, std::string params = "") {
  cl::Program::Binaries binaries;
  std::vector<cl::Device> devices = context.getInfo<CL_CONTEXT_DEVICES>();
  std::string bin_file_name;
  std::vector<cl::Device>::iterator d;
  char *bin_data = NULL;

  for (d = devices.begin(); d != devices.end(); ++d) {
    bin_file_name = generateFileName(*d, params);
    std::ifstream bin_file(bin_file_name.c_str(), std::ios::in | std::ios::binary);
    if (bin_file.is_open()) {
      size_t bin_size;
      char new_line;
      bin_file.read((char *)&bin_size, sizeof(bin_size));
      bin_file.read((char *)&new_line, sizeof(new_line));
      bin_data = new char[bin_size];
      bin_file.read(bin_data, bin_size);
      binaries.insert(binaries.begin(), std::make_pair(bin_data, bin_size));
      bin_file.close();
    } else {
      throw cl::Error(-999, "BinariesNotAvailable");
      break;
    }
  }
  return binaries;
}
```

### 清单 2.87: 保存二进制程序表示

```cpp
void saveBinaries(cl::Context &context, cl::Program &program,
    std::string params = "") {
// (1)
std::string bin_file_name;
std::vector<cl::Device> devices = context.getInfo<CL_CONTEXT_DEVICES>();
std::vector<size_t> bin_sizes;
std::vector<char *> bin_binaries;
std::vector<cl_device_id> bin_devices;
// (2)
bin_devices = program.getInfo<CL_PROGRAM_DEVICES>();
bin_sizes = program.getInfo<CL_PROGRAM_BINARY_SIZES>();
// (3)
for (::size_t i = 0; i < bin_sizes.size(); i++) {
bin_binaries.insert(bin_binaries.end(), new char[bin_sizes[i]]);
}
// (4)
program.getInfo(CL_PROGRAM_BINARIES, &bin_binaries);
// (5)
for (::size_t i = 0; i < devices.size(); i++) {
bin_file_name = generateFileName(devices[i], params);
std::ofstream bin_file(bin_file_name.c_str(), std::ios::out | std::ios::binary);
// (6)
if (bin_file.is_open()) {
char newLine = '\n';
bin_file.write((char *)&bin_sizes[i], sizeof(size_t));
bin_file.write((char *)newLine, sizeof(newLine));
bin_file.write(bin_binaries[i], bin_sizes[i]);
bin_file.close();
} else {
std::cout << "Error writing binary program!" << std::endl;
exit(-2);
}
}
// (7)
for (::size_t i = 0; i < bin_sizes.size(); i++) {
delete bin_binaries[i];
}
}
```

### 清单 2.88: 为二进制程序表示生成文件名的函数

```cpp
std::string generateFileName(cl::Device &device, std::string params) {
  std::string bin_file_name;
  std::string vendor_name, device_name, app_ver = __TIME__ " " __DATE__;
  device_name = device.getInfo<CL_DEVICE_NAME>();
  vendor_name = device.getInfo<CL_DEVICE_VENDOR>();
  bin_file_name = "compiled_" + app_ver + "_" + vendor_name + "_" + device_name + "_" + params + ".bin";
  for (::size_t j = 0; j < bin_file_name.length(); j++) {
    if (((bin_file_name[j] >= 'a') && (bin_file_name[j] <= 'z')) ||
        ((bin_file_name[j] >= 'A') && (bin_file_name[j] <= 'Z')) ||
        ((bin_file_name[j] >= '0') && (bin_file_name[j] <= '9')) ||
        (bin_file_name[j] == '.')) {
      bin_file_name[j] = '-';
    }
  }
  return bin_file_name;
}
```

#### 2.13.4. 计算

计算是程序中完成工作的部分。大多数应用程序遵循：输入、计算、输出的模式。清单 2.89 中的示例也不例外。输入通过使用静态定义的向量来模拟，其值称为 vector1 和 vector2。结果存储在向量（数组）result 中。向量长度非常小，只有 3 个元素，但对于本示例来说已足够。首先，显示输入数据。

输入向量应放入上下文中。上下文中也应该有一个存储结果的位置。构造函数 cl::Buffer 在给定上下文中创建缓冲区。





缓冲区 vector1_dev 和 vector2_dev 使用从主机内存向量 vector1 和 vector2 复制的值进行初始化。缓冲区 result_dev 仅在设备内存中分配。它将存储计算结果。

内核 vectSumKernel 接受四个参数。它们使用方法 cl::Kernel::setArg 进行设置。

下一步是将内核 vectSumKernel 加入队列。它将使用默认的本地大小和设置为向量大小的全局大小来执行，因此每个工作项都会忙碌。请注意，这与在设备上执行函数并不完全相同。命令队列将决定实际内核执行的时间。在几乎所有情况下，它都会在入队后立即执行。可以使用方法 cl::CommandQueue::flush 通知命令队列现在应开始执行。在大多数情况下，这不是必需的。

最后一步是收集和显示结果。方法 cl::CommandQueue::enqueueReadBuffer 命令命令队列从缓冲区（即上下文中的缓冲区）获取数据并将其写入给定的主机数组（缓冲区）。在示例中，这也是一个同步点，因为 CL_TRUE 被设置为 enqueueReadBuffer 的第二个参数。结果使用标准输出显示。

#### 2.13.5. 资源释放

在 C++ 中，资源释放在函数退出时完成。这是因为 OpenCL 对象中的析构方法会调用 API 函数来释放资源。在使用动态分配的内存和指向 OpenCL 对象的指针的情况下，资源释放将是必要的。

```
1 cl_float vector1 [3] = { 1, 2, 3.1 }; // sample input data
2 cl_float vector2 [3] = { 1.5, 0.1, -1 };
3 cl_float result [3];
4 cl_int vectorSize = 3; // size of input data
5 cl::Buffer vector1_dev, vector2_dev, result_dev; // memory on the device
6
7 std::cout << "vector1 = " << vector1 [0] << ", " << vector1 [1] << ", " <<
8 vector1 [2] << "\n" << std::endl;
9 std::cout << "vector2 = " << vector2 [0] << ", " << vector2 [1] << ", " <<
10 vector2 [2] << "\n" << std::endl;
11
12 // we have to prepare memory buffer on the device
13 vector1_dev = cl::Buffer(context, CL_MEM_READ_ONLY | CL_MEM_COPY_HOST_PTR,
14 vectorSize * sizeof(cl_float), vector1);
15 vector2_dev = cl::Buffer(context, CL_MEM_READ_ONLY | CL_MEM_COPY_HOST_PTR,
16 vectorSize * sizeof(cl_float), vector2);
17 result_dev = cl::Buffer(context, CL_MEM_WRITE_ONLY, vectorSize * sizeof(cl_float),
18 NULL);
19
20 // set parameters for kernel
21 vectSumKernel.setArg(0, vector1_dev);
22 vectSumKernel.setArg(1, vector2_dev);
23 vectSumKernel.setArg(2, result_dev);
24 vectSumKernel.setArg(3, vectorSize);
25
26 // add execution of kernel to command queue
27 queue.enqueueNDRangeKernel(vectSumKernel, cl::NullRange,
28 cl::NDRange(vectorSize), cl::NullRange);
29 // we have to read results and copy it to hello.txt
30 queue.enqueueReadBuffer(result_dev, CL_TRUE, 0, vectorSize * sizeof(cl_float),
31 result);
32 std::cout << "result = " << result [0] << ", " << result [1] << ", " <<
33 result [2] << " " << std::endl;
```

清单 2.89: 计算

### 2.14. SAXPY 示例

本节提供了一个完整的 OpenCL 主机程序及其相关内核，用于简单线性代数运算 SAXPY。SAXPY 是数值线性代数算法中非常常见的运算，在 1.1.1 节中有说明。例如，在 1.6 节描述的 CGM 算法的每次迭代中都有三个 SAXPY 运算。本节的主要目的是让读者了解 OpenCL 主机程序和内核，但不提供所有详细说明。关于 OpenCL 主机程序结构和内核编程的相关说明在第 2 章的 2.11、2.12 和 2.13 节中提供。

提供的示例包含最小的错误处理和简化的计算设备选择。主机代码对于 SAXPY 来说可能似乎太大，但每个 OpenCL 兼容应用程序都必须创建必要的对象才能在设备上执行计算。随着应用程序的扩展，这段代码不会增长

```
kernel void saxpy(global float *c, global float *a, constant float *x,
global float *b) {
const size_t i = get_global_id(0);
c[i] = a[i] * x[0] + b[i];
}
```

清单 2.90: 计算 SAXPY 函数的内核

以包含更多内核和功能。这只是需要做一次的事情。它非常类似于 OpenGL – 有许多命令用于设置环境，但一旦完成，其他元素就相当小了。OpenCL 是一个非常灵活和通用的标准。这种方法有许多好处。最重要的是，一旦编写了应用程序，它就可以在任何支持 OpenCL 的系统上执行。在消费市场（例如，A 类计算机游戏或 Web 浏览器）中，这是一个非常大的优势 – 目标受众拥有非常多样化的硬件/软件平台。缺点是初始化相当复杂。

该示例仅包含两个文件：saxpy.cl 和 saxpy.c 或 saxpy.cpp。示例的 C 和 C++ 版本以相同的方式执行，输出也完全相同。此示例源代码也随本书附带的磁盘提供。

#### 2.14.1. 内核

要在 OpenCL 设备（例如 GPU）上执行某些计算，必须有一个可执行的 OpenCL 程序。程序员的任务是准备这样的程序。存储在设备上执行的程序的常用方法是使用单独的文件，其中包含用 OpenCL C 编程语言编写的源代码。OpenCL API 通常提供编译器，因此无需对其进行额外的预处理。示例程序可见于清单 2.90。它只包含一个内核——一种在多个工作项（核心）上执行的特殊函数。该内核名为 saxpy，用于对 float 值向量实现 SAXPY。OpenCL 标准未指定 OpenCL C 源文件的文件扩展名，因此在本书中将使用 .cl。此程序保存在名为 saxpy.cl 的文件中。关于设备代码的详细信息在 2.11 节中描述。

请注意，此内核不包含任何循环。这是因为它的实例数与数组（向量）的大小相同，因此只需知道其坐标。

#### 2.14.2. 示例 SAXPY 应用程序 – C 语言

本节简要介绍并描述主机代码——即管理计算并向 OpenCL 设备提供指令的应用程序部分。

这是普通的 C 代码。可以使用任何流行的编译器进行编译。唯一需要做的是将生成的二进制文件与 OpenCL 库链接。

```c
#include <string.h>
#include <stdio.h>
#include <stdlib.h>

#if defined(__APPLE__) || defined(__MACOSX)
#include <OpenCL/cl.h>
#else
#include <CL/cl.h>
#endif
```

清单 2.91: 最常见的包含和定义

```c
cl_context context;
cl_program program;
cl_command_queue queue;
cl_kernel saxpy_k;
```

清单 2.92: SAXPY 示例中使用的全局变量

主机代码分为清单 2.91、2.92、2.93、2.94、2.95、2.96、2.97、2.98 和 2.99。

第一个元素是包含头文件。这可以在清单 2.91 中看到。请注意，对于 Apple，头文件位于不同的目录中，因此对于完全可移植的代码，必须使用条件编译指令。

下一个重要元素是全局变量的定义。示例应用程序仅支持一个设备、一个上下文、一个命令队列和一个内核对象。此片段可见于清单 2.92。

如前所述——设备程序以源代码形式存储，因此在执行任何计算之前必须对其进行编译。加载和编译过程可见于清单 2.93。此函数将整个文件加载到数组中，并创建一个表示 OpenCL 设备中已编译程序的程序对象。关于此阶段的更多详细信息在 2.11 节中描述。

没有任何输出，计算就毫无意义。示例应用程序使用清单 2.94 中显示的函数将向量打印到标准输出。

示例应用程序必须为计算准备向量。数据准备阶段几乎存在于任何应用程序中。在示例中，它非常简化。这只是为了标记实际数据输入应存在的位置。初始化向量的函数可见于清单 2.95。

使用 OpenCL 的应用程序必须创建上下文、程序、命令队列和内核才能执行任何计算。为了不偏袒任何硬件或软件供应商，OpenCL 实现和设备的选择必须手动执行。上下文对象标识计算环境。每个操作都在上下文中进行。上下文封装了计算所必需的设备、内存对象和命令队列。初始化必要元素的主机代码可见于清单 2.96。这些元素的初始化在第 2 章的 2.8、2.5 和 2.3 节中描述。




### 清单 2.93: OpenCL 程序编译

```c
cl_program createProgram(cl_context context, char *fname) {
    cl_int r;
    size_t size = 0;
    size_t partsize = 128;
    cl_program program;
    char *appsource = ( char * )malloc(128);
    FILE *f = fopen(fname, "r");
    if (f == NULL) {
        exit(EXIT_FAILURE);
    }
    while (partsize <= 128) {
        partsize = fread(appsource + size, 1, 128, f);
        size += partsize;
        appsource = ( char * )realloc(appsource, 128 + size);
    }
    fclose(f);
    program = clCreateProgramWithSource(context, 1, ( const char ** )&appsource,
            &size, &r);
    if (clBuildProgram(program, 0, NULL, NULL, NULL, NULL) != CL_SUCCESS) {
        printf("Error: Could not build OpenCL program (%d)\n", r);
        exit(EXIT_FAILURE);
    }
    free(appsource);
    return program;
}
```

### 清单 2.94: 将向量打印到标准输出的函数

```c
void printVector(cl_float *a, int size) {
    int i;
    printf("[");
    for (i = 0; i < size; i++) printf("%f ", a[i]);
    printf("]\n");
}
```

### 清单 2.95: 向量初始化函数

```c
cl_float *loadVector(int size) {
    int i;
    cl_float *a;
    a = (cl_float *)malloc(sizeof(cl_float) * size);
    for (i = 0; i < size; i++) a[i] = (8 - i) / 4 + 1;
    return a;
}
```

### 清单 2.96: 封装所有初始化步骤的函数

```c
void initialize() {
cl_device_id devices [1];
cl_platform_id platforms [1];
cl_context_properties cps [3] = { 0, 0, 0 };
if (clGetPlatformIDs(1, platforms, NULL) != CL_SUCCESS) {
printf("Error: Could not get platform IDs\n");
exit(EXIT_FAILURE);
}
cps [0] = CL_CONTEXT_PLATFORM;
cps [1] = (cl_context_properties)platforms [0];
context = clCreateContextFromType(cps, CL_DEVICE_TYPE_ALL, NULL, NULL, NULL);
program = createProgram(context, "saxpy.cl");
saxpy_k = clCreateKernel(program, "saxpy", NULL);
clGetContextInfo(context, CL_CONTEXT_DEVICES, sizeof(cl_device_id), devices,
NULL);
queue = clCreateCommandQueue(context, devices [0], 0, NULL);
}
```

### 清单 2.97: 资源释放

```c
void release() {
clReleaseKernel(saxpy_k);
clReleaseProgram(program);
clReleaseCommandQueue(queue);
clReleaseContext(context);
}
```

### 清单 2.98: 入队（运行）内核

```c
void saxpy(cl_mem c, const cl_mem a, const cl_mem x, const cl_mem b, int size) {
size_t global_size[] = { size };
clSetKernelArg(saxpy_k, 0, sizeof(c), &c);
clSetKernelArg(saxpy_k, 1, sizeof(a), &a);
clSetKernelArg(saxpy_k, 2, sizeof(x), &x);
clSetKernelArg(saxpy_k, 3, sizeof(b), &b);
clEnqueueNDRangeKernel(queue, saxpy_k, 1, NULL, global_size, NULL, 0, NULL, NULL);
}
```

使用 C 语言实现的 OpenCL 标准时，资源需要像任何 C 程序一样被释放。资源释放可以在清单 2.97 中看到。

OpenCL 中的内核是通过命令队列运行的。主机程序必须将内核放入队列以供执行。在此示例中，命令队列执行连续的命令（不仅仅是内核）。内核的执行在第 2.8 节和第 2.9 节中有更详细的描述。

SAXPY 示例的主函数可以在清单 2.99 中看到。第一

### 清单 2.99: 主函数

```c
1 int main(int argc, char **argv) {
2 setbuf(stdout, NULL);
3 initialize();
4 
5 size_t size = 32;
6 cl_float *a, *b, *c, *x;
7 
8 c = (cl_float *)malloc(sizeof(cl_float) * size);
9 a = loadVector(size);
10 x = loadVector(1);
11 b = loadVector(size);
12 
13 printVector(a, size); printVector(x, 1); printVector(b, size);
14 
15 cl_mem a_dev, x_dev, b_dev, c_dev;
16 a_dev = clCreateBuffer(context, CL_MEM_READ_ONLY | CL_MEM_COPY_HOST_PTR,
17 sizeof(cl_float) * size, a, NULL);
18 b_dev = clCreateBuffer(context, CL_MEM_READ_ONLY | CL_MEM_COPY_HOST_PTR,
19 sizeof(cl_float) * size, b, NULL);
20 c_dev = clCreateBuffer(context, CL_MEM_WRITE_ONLY | CL_MEM_COPY_HOST_PTR,
21 sizeof(cl_float) * size, c, NULL);
22 x_dev = clCreateBuffer(context, CL_MEM_READ_ONLY | CL_MEM_COPY_HOST_PTR,
23 sizeof(cl_float) * size, NULL);
24 saxpy(c_dev, a_dev, x_dev, b_dev, size);
25 
26 clEnqueueReadBuffer(queue, c_dev, CL_TRUE, 0, sizeof(cl_float) * size,
27 c, 0, NULL, NULL);
28 printVector(c, size);
29 
30 clReleaseMemObject(a_dev); clReleaseMemObject(b_dev);
31 clReleaseMemObject(c_dev); clReleaseMemObject(x_dev);
32 free(a); free(b); free(c); free(x);
33 
34 release();
35 
36 return EXIT_SUCCESS;
37 }
```

步骤准备执行环境（初始化）；之后，设置全局变量。接下来分配并加载向量。然后显示输入。接下来的几行是 OpenCL 应用程序特有的 - 内存缓冲区。cl_mem 类型的变量 x_dev、a_dev、b_dev 和 c_dev 保存了在上下文中分配的内存缓冲区的信息。这些是内核可访问的内存区域。clCreateBuffer 创建这些缓冲区并对其进行初始化，使用存储在数组（向量）a、b、c 和 x 中的值。有关内存的更多信息可以在第 2.10 节中看到。下一步是执行在清单 2.98 中定义的 saxpy - 实际计算在此入队。函数 clEnqueueReadBuffer 用于将计算结果下载到主机地址空间中位于数组（名为 c 的变量）中。结果使用在清单 2.94 中定义的 printVector 打印。清单 2.99 中第 30 ... 34 行显示的最后一步是释放内存并释放资源。

#### 2.14.3. 示例 SAXPY 应用程序 – C++ 语言

### 清单 2.100: 最常见的包含和定义

```cpp
1 #include <iostream>
2 #include <cstdlib>
3 #include <fstream>
4 
5 #define __CL_ENABLE_EXCEPTIONS 1
6 #if defined(__APPLE__) || defined(__MACOSX)
7 #include <OpenCL/cl.hpp>
8 #else
9 #include <CL/cl.hpp>
10 #endif
```

### 清单 2.101: SAXPY 示例中使用的全局变量

```cpp
1 cl::Context context;
2 cl::Program program;
3 cl::CommandQueue queue;
4 cl::Kernel saxpy_k;
```

类似于 C 版本，C++ 代码也需要包含头文件。与 C 版本一样，这些文件的目录名称在 Apple 平台和其他平台上不同。这个问题也通过使用预处理器指令的条件编译来解决。包含语句在清单 2.100 中。在此清单中，还有一个非常有用的声明 – `__CL_ENABLE_EXCEPTIONS`。这使得 OpenCL C++ API 生成一个特定对象，在发生错误时处理异常。得益于此，尽管代码中没有显式的错误处理，如果出现问题，用户也会收到通知。

此示例使用的全局变量类型与 C 版本中发现的不同。这些是 OpenCL 元素（如上下文、命令队列等）的包装器对象。这些包装器提供了操作这些对象的便捷方法。可在清单 2.101 中看到运行设备上示例计算所需的全局对象声明。此片段中关于类的详细信息在第 2.11、2.8、2.6 和 2.5 节。

OpenCL 程序的加载和编译可以在清单 2.102 中看到。OpenCL 设备代码从名为 `saxpy.cl` 的文件中加载，使用非常方便的 C++ API，仅需两行代码即可将整个文件加载到字符串中。接下来，此字符串传递给类型 `cl::Source` 的构造函数，然后源代码传递给变量 `cl::Program` 的构造函数。然后构建程序。返回表示编译后的 OpenCL 程序的结果对象。有关程序创建的更多信息可以在第 2.11 节中看到。

将向量打印到控制台的函数可以在清单 2.103 中看到。它与 C 版本程序中的类似函数执行相同的操作。

### 清单 2.102: OpenCL 程序编译

```cpp
cl::Program createProgram(cl::Context context, std::string fname) {
cl::Program::Sources sources;
cl::Program program;
std::vector <cl::Device> devices = context.getInfo<CL_CONTEXT_DEVICES>();
std::ifstream sourceFile(fname.c_str());
std::string sourceCode(std::istreambuf_iterator <char> (
sourceFile), (std::istreambuf_iterator <char> ()));
sources.push_back(std::make_pair(sourceCode.c_str(), sourceCode.length()));
program = cl::Program(context, sources);
program.build(devices, NULL);
return program;
}
```

### 清单 2.103: 将向量打印到标准输出的函数

```cpp
void printVector(cl_float *a, int size) {
int i;
std::cout << "[ ";
for (i = 0; i < size; i++) std::cout << a[i] << " ";
std::cout << "]" << std::endl;
}
```

### 清单 2.104: 向量初始化函数

```cpp
cl_float *loadVector(int size) {
int i;
cl_float *a;
a = new cl_float[size];
for (i = 0; i < size; i++) a[i] = (8 - i) / 4 + 1;
return a;
}
```

C++ 版本也使用等差数列值初始化向量。初始化函数可以在清单 2.104 中看到。向量也由使用 new 运算符分配的 cl_float 值数组表示。
OpenCL 的初始化可以在清单 2.105 中看到。它获取可用平台列表。选择第一个可用平台，然后在其上创建上下文。上下文使用所有可用设备。这是一种非常简单的初始化方式，不能保证效率（例如，它可以选择 GPU）。上下文创建在第 2.5 节中有更详细的描述。
程序使用清单 2.102 中显示的函数创建。然后从程序中提取内核对象 – 该对象用于执行内核。最后一步是创建命令队列。命令队列对于在 OpenCL 设备上执行任何命令都是必不可少的。每个操作（例如执行内核，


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

### 2.15. 将普通 C 程序逐步转换为 OpenCL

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

#### 2.15.1. 顺序版本

SAXPY 示例的顺序版本可见于清单 2.109。该示例初始化三个大小为 512 的向量和一个标量。它使用某个数据初始化函数，对于示例目的来说并非必需（例如，它可以从文件加载数据）。所有计算都在 saxpy 函数中完成。

有一个循环迭代次数与向量大小相同。每次迭代都与之前的迭代独立；这为并行化这段代码提供了绝佳机会。必须创建适当的内核函数，以及所有初始化代码。

#### 2.15.2. OpenCL 初始化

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





```
1 cl_platform_id platforms [1]; // list of available platforms
2 cl_uint num_platforms; // number of OpenCL platforms
3 cl_context_properties context_properties [3] = { 0, 0, 0 };
4 cl_device_id context_devices [32]; // list of devices included in context
5
6 // First we have to obtain available platforms
7 ret = clGetPlatformIDs(cl_uint(1), platforms, &num_platforms);
8 if (ret != CL_SUCCESS) {
9 printf("Error"); exit(-1);
10 }
11
12 // next we have to select one platform, we can choose first one available.
13 // Note that context_properties is a zero-ended list.
14 context_properties [0] = (cl_context_properties)CL_CONTEXT_PLATFORM;
15 context_properties [1] = (cl_context_properties)platforms [0];
16 context_properties [2] = (cl_context_properties)0;
17
18 // now we can initialize our computational context
19 context = clCreateContextFromType(
20 context_properties, CL_DEVICE_TYPE_ALL,
21 NULL, NULL, &ret);
22
23 // we have to obtain devices which are included in context
24 ret = clGetContextInfo(context,
25 CL_CONTEXT_DEVICES, 32 * sizeof(cl_device_id),
26 context_devices, NULL);
27
28 // next we have to prepare command queue
29 queue = clCreateCommandQueue(context,
30 context_devices [0], 0, &ret);
```

### 清单 2.113：OpenCL 初始化。

函数 clCreateContextFromType 创建计算上下文。示例应用程序让 OpenCL 决定使用哪个特定的 GPU 设备。此行为由 CL_DEVICE_TYPE_GPU 标志引起。平台通过 context_properties 选择。

命令队列与上下文中的设备相关联。要创建队列，必须选择相关设备。函数 clGetContextInfo 获取各种上下文参数。在清单 2.113 中，它被调用以获取计算上下文中的设备列表。完成后，可以使用函数 clCreateCommandQueue 创建命令队列，该函数接受设备列表和上下文。

完成这些步骤后，计算上下文和命令队列应该已准备就绪。这些对象在示例 saxpy 程序的后续阶段将被频繁引用。

#### 2.15.3. 设备上的数据分配

到目前为止，示例应用程序中的所有数据都存储在与 CPU 关联的系统内存中。为了在 OpenCL

```
1 cl_mem x_dev;
2 cl_mem y_dev;
3 cl_mem z_dev;
4 
5 x_dev = clCreateBuffer(context, CL_MEM_READ_ONLY | CL_MEM_COPY_HOST_PTR,
6     n * sizeof(cl_float), x, &ret);
7 if (ret != CL_SUCCESS) {
8     printf("Error allocating OpenCL memory buffer!\n"); exit(-1);
9 }
10 
11 y_dev = clCreateBuffer(context, CL_MEM_READ_ONLY | CL_MEM_COPY_HOST_PTR,
12     n * sizeof(cl_float), y, &ret);
13 // ... error checking
14 z_dev = clCreateBuffer(context, CL_MEM_WRITE_ONLY,
    n * sizeof(cl_float), x, &ret);
```

### 清单 2.114：在设备上创建内存缓冲区。

设备，必须创建可由其访问的内存缓冲区，并在需要时将数据传输到其中。OpenCL 内存在第 2.10 节中描述，因此此处不再详细说明。这里必须提到的一点是，主机代码只能访问全局内存和常量内存。

使用标志 CL_MEM_READ_ONLY 和 CL_MEM_COPY_HOST_PTR 的函数 clCreateBuffer 指示 OpenCL 在设备内存中创建一个对内核只读的内存缓冲区，并将主机内存复制到新创建的缓冲区中。如果省略第二个标志，则需要使用函数 clEnqueueWriteBuffer 将数据复制到设备。请注意，此指令也是主机和设备程序之间的同步点。最后使用标志 CL_MEM_WRITE_ONLY 的 clCreateBuffer 函数调用在设备中创建一个对 OpenCL 只写的内存缓冲区。在大多数情况下，使用 CL_MEM_WRITE_ONLY 和 CL_MEM_READ_ONLY 不会影响应用程序性能，但建议在可能时使用。某些实现可能会适当优化内存访问。

在数据分配和传输期间，检查错误非常重要。一个非常常见的问题是，当程序尝试分配比设备上可用内存更大的内存缓冲区时。这很容易遇到，因为通常系统内存是显卡内存的多倍，而完美适合主机内存的缓冲区对于设备内存来说太大了。

#### 2.15.4. 顺序函数到 OpenCL 内核

将顺序程序转换为内核的常用方法是移除最外层循环或循环。取决于问题维度，这可以是一、二或三层循环¹。程序员必须意识到每次迭代之间的关系。如果它们是独立的（如 saxpy 中），则循环可以被 i = 替换。

¹OpenCL 支持最大尺寸为 3 的计算空间维度。

```
1 kernel void saxpy(global float *z, float a, global float *x, global float *y,
2     int n) {
3   int i = get_global_id(0);
4   z [i] = a * x [i] + y [i];
5 }
```

### 清单 2.115：SAXPY 内核。

```
1 FILE *f = fopen("saxpy/saxpyKernel.cl", "r");
2 if (f == NULL) exit(-1);
3 char kernelSource [1024];
4 size_t sizeofKernelSrc;
5 size_t kernelSrc = fread(kernelSource, 1, 1024, f);
6 kernelSource [sizeofKernelSrc] = 0; // !!!
7 fclose(f);
```

### 清单 2.116：将 OpenCL 程序从文件加载到主机内存。

get_global_id(0)（如果该循环是由 i 迭代的）。以下清单显示了该操作的结果。

前缀 kernel 表示该函数可以用作内核——一种在 OpenCL 设备上并行执行的特殊函数类型。

OpenCL C 变量类型映射到带有 cl_ 前缀的主机变量类型（来自 OpenCL 头文件）。这些类型在内核和主机代码中通常是相同的，但在主机上使用带前缀的类型更安全。

关键字 global 表示以下参数位于 OpenCL 程序的全局内存中。这是将内存缓冲区传递给内核的常用方法。这些缓冲区用于输入和输出。

函数 get_global_id(0) 返回全局工作空间沿第一轴（第一个坐标）的当前工作项 ID。请注意，在 OpenCL 中，工作项一词与传统术语中使用的线程一词非常相似。在内核执行期间，变量 i 存储在内核的私有内存中。默认情况下，内核中的每个局部变量都以这种方式存储。实际计算在第 5 行完成，是顺序程序中公式的精确副本。

请注意，并非所有函数都可以以这种方式转换。在某些函数中，迭代依赖于前一次迭代。这种函数的一个示例是计算第 n 个斐波那契数的函数：在这种情况下，转换是不可能的，或者必须更改整个算法以适应大规模并行范式。

#### 2.15.5. 加载和执行内核

如前所述，OpenCL 程序必须从某个存储设备或内存加载。这里，OpenCL 程序源代码从应用程序目录中存储的文件加载到系统内存中。请注意，加载的字符串是以空字符结尾的。这将在后面描述。

```
char *kernelSource =
""
"kernel void saxpy(__global float *z, float a, __global \\
float *x, __global float *y, int n) {\\
int i = get_global_id(0); \\
z[i] = a*x[i]+y[i];\\
} ";
```

### 清单 2.117：主机变量中的 OpenCL 程序。

对于 SAXPY，将 OpenCL 程序存储在某个变量中也是合理的。具体做法在清单 2.117 中所示。

这两种方法对于小型程序都是正确的，但对于更复杂的情况，建议从文件加载 OpenCL 程序，甚至将其编译并存储在某个应用程序缓存中。二进制程序表示的使用在第 2.13.3 节中描述。

下一步是将程序加载到 OpenCL 内存中。这是使用函数 clCreateProgramWithSource 完成的。这在清单 2.118 中所示。该函数将程序源复制到设备内存中。未设置长度参数，因为以空字符结尾的字符串作为程序源代码传递；在这种情况下，无需通知 OpenCL 其大小。

加载小型 OpenCL 程序的常用方法是在每次启动应用程序时对其进行编译。API 调用 clBuildProgram 将存储在 OpenCL 设备中的程序编译为可执行形式。函数 clCreateKernel 创建一个内核，选择我们程序中可用的内核函数之一，并返回表示计算设备内存中内核的内核对象。请记住，OpenCL 程序可以包含多个内核和辅助函数。

从现在起，内核代码可以在 OpenCL 设备上执行。内核参数必须使用 clSetKernelArg 设置。像 float 和 integer 这样的简单数据类型可以作为参数传递，无需任何额外工作（参见清单 2.119 中的第 3 行和第 6 行）。内存缓冲区必须来自设备可访问的内存，这就是为什么必须在前面的步骤中创建内存缓冲区。

函数 clEnqueueNDRangeKernel 将内核执行添加到命令队列中。此函数需要关于维度数量和沿每个轴的问题大小的信息。对于 SAXPY，只需要一个维度，工作大小等于向量的大小。此函数将排队并行执行 n 个内核实例。请注意，内核实际执行的时刻由 OpenCL 实现选择。当然，可以使用同步机制，但通常最好只在获取最终结果时进行同步。

²请注意，此可执行文件是针对特定硬件的——在这种情况下可能是 GPU——因此它不会在 CPU 或其他供应商的 GPU 上运行。





```
cl_program program;
cl_kernel kernel;

program = clCreateProgramWithSource(context,
    1, (const char **)(&kernelSource),
    NULL, &ret);
if (ret != CL_SUCCESS) {
    printf("Error loading source!\n"); exit(-1);
}

ret = clBuildProgram(program, 0, NULL, NULL, NULL, NULL);
if (ret != CL_SUCCESS) {
    printf("Error: Failed to build program executable\n");
}

kernel = clCreateKernel(program, "saxpy", &ret);
if (ret != CL_SUCCESS) {
    printf("Error creating kernel!\n"); exit(-1);
}
```

清单 2.118：构建 OpenCL 程序。

```
// set parameters for kernel
ret = clSetKernelArg(kernel, 0, sizeof(cl_mem), &d_dev);
ret = clSetKernelArg(kernel, 1, sizeof(cl_float), &a);
ret = clSetKernelArg(kernel, 2, sizeof(cl_mem), &d_dev);
ret = clSetKernelArg(kernel, 3, sizeof(cl_mem), &d_dev);
ret = clSetKernelArg(kernel, 4, sizeof(int), &n);

// here we get the sizes of work groups and other such stuff
size_t global_work_size[1] = { 0 };
global_work_size[0] = n;

ret = clEnqueueNDRangeKernel(queue,
    kernel, 1, NULL,
    global_work_size, NULL, 0, NULL, NULL);
clFinish(queue);
```

清单 2.119：SAXPY 内核执行。

```
ret = clEnqueueReadBuffer(queue,
z_dev, CL_TRUE, 0,
n * sizeof(cl_float), z, 0, NULL, NULL);
clReleaseMemObject(x_dev);
clReleaseMemObject(y_dev);
clReleaseMemObject(z_dev);
clReleaseKernel(kernel);
clReleaseProgram(program);
```

清单 2.120：收集结果和清理。

#### 2.15.6. 收集结果

最后一步是收集结果并释放任何已使用的资源。考虑清单 2.120 中可见的代码。函数 clEnqueueReadBuffer 命令 OpenCL 将缓冲区读取命令添加到队列中。该函数等待队列执行完成，因为参数 blocking_read 设置为 CL_TRUE。请注意，直到此函数调用之前，都不知道哪些命令已完成。函数 clFinish 可用于执行同步，但出于性能原因，建议尽可能少地进行同步。

清单 2.120 中可见代码的第 4–6 行中的函数使用 clReleaseMemObject 函数释放内存对象。接下来，使用 clReleaseKernel 函数释放内核。最后一步是使用 clReleaseProgram 函数释放程序。之后，结果存储在内存缓冲区 z 中。

请注意，此示例过于简单，无法显示与顺序代码相比的任何加速。这是因为将数据传输到 OpenCL 设备所需的时间比在 CPU 上进行计算更长。如果此程序只是某个更大应用程序的一部分，其中几乎所有数据都存储在计算设备上并在其上进行处理，那么加速将是显著的。

SAXPY 函数在 1.6 节讨论的 CGM 示例中使用，性能问题在 3.3 节中讨论。检查内核如何访问内存很重要。有时仅重写函数是不够的。这最常见于在 GPU 上执行的情况，其中内存访问取决于方法，可能比主机 CPU 快多倍或慢多倍。请注意，此处为 C 编程语言介绍的方法对于 C++ 版本也正确。性能考虑集中在本书第 3 章中。

整个并行程序可在随书附带的 CD-ROM 上找到。

### 2.16. 矩阵乘以向量示例

此处介绍的示例执行矩阵 × 向量运算。这是工程师和科学家面临的许多计算问题解决方案中存在的基本代数运算之一。假设向量 $b$ 和方阵 $A$。它们在方程 2.2 和 2.3 中定义。

3 这在任何多线程环境中都有效。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_153_0.png)

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_153_1.png)

结果向量在方程 2.4 中定义。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_153_2.png)

结果向量的每个元素按方程 2.5 所示的方式计算。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_153_3.png)

#### 2.16.1. 计算矩阵 × 向量的程序

计算此方程的顺序算法可以按清单 2.121 所示的方式实现。请注意，矩阵按行存储在一个连续的内存区域中，因此索引为 $(i, j)$ 的矩阵元素在内存中的索引为 $i \cdot n + j$。

此代码可以通过剥离最外层 **for** 循环轻松翻译为内核。每个工作项旨在计算一个结果向量元素。

示例主机代码是本部分中介绍的示例的混合体，因此无需在此显示完整代码。整个实验可在附带磁盘上找到。最重要的部分是内核。为了展示使用不同内存池对性能的影响，有两个内核。使用全局内存的内核可见于清单 2.122，而尽可能使用常量内存池的内核可见于清单 2.123。

一种简单的方法是删除最外层循环并改用 **get_global_id**。这是最直接的实现，可以

```
void referenceMatrixVector(size_t n, cl_float *A, cl_float *b, cl_float *c) {
size_t i, j;
for (i = 0; i < n; i++) { // wiersze macierzy
c[i] = 0;
for (j = 0; j < n; j++) {
c[i] += A[i * n + j] * b[j];
}
}
}
```

清单 2.121：计算矩阵 × 向量乘积的顺序算法

```
kernel void matrix_vector_mul_a(global float *A, global float *b,
global float *c) {
int j, i, n;
n = get_global_size(0);
i = get_global_id(0);
c[i] = 0;
for (j = 0; j < n; j++) {
c[i] += A[i * n + j] * b[j];
}
}
```

清单 2.122：使用全局内存执行矩阵向量乘法的简单内核版本

```
kernel void matrix_vector_mul_c(constant float *A, constant float *b,
global float *c) {
int j;
const int n = get_global_size(0);
const int i = get_global_id(0);
float t = 0;
for (j = 0; j < n; j++) {
t += A[i * n + j] * b[j];
}
c[i] = t;
}
```

清单 2.123：用于矩阵向量乘法输入参数的常量内存池内核代码

几乎可以立即创建。它不利用 OpenCL 中可用的任何其他功能，因此也是最慢的解决方案。

清单 2.123 中的优化在于常量内存应提供缓存功能。存储输入矩阵和向量的内核参数是常量的；这允许 OpenCL 实现正确处理从这些内存区域读取。全局内存池用作结果向量。另一个优化可见于 **for** 循环内的第 9 行。以前（参见清单 2.122）它将中间结果保存在全局结果向量中；现在它使用临时私有变量 t，仅在内核的最后一次将其复制到结果中。

#### 2.16.2. 性能

考虑矩阵 × 向量乘积操作 c = Ab，其中 A 是大小为 n 的方阵。此操作的顺序执行时间与 n 的平方成正比。我们需要计算 c 的 n 个元素，每个元素都是 A 的一行与向量 b 的点积。在异构计算中，c 的元素并行计算。如果在增大矩阵 A 大小 n 的同时增加计算活跃核心的数量，每个核心将负责计算 c 的一个元素。这意味着并行计算时间将是线性的，与点积的计算复杂度（即 n）成正比。在这种情况下，大规模并行不仅减少了计算时间，还改善了顺序计算复杂度。对于需要解决包含多个矩阵 × 向量运算的大型问题（例如第 1 章讨论的 CGM）的用户来说，这是极好的消息。在上述场景中，问题大小（工作量）和机器大小都会扩展。

#### 2.16.3. 实验

分析矩阵 × 向量算法时，可以注意到数据复制可能成为整个方法的瓶颈。矩阵×向量顺序算法在 O(n^2) 时间内计算，而使用 OpenCL 的并行算法在 O(n) 时间内计算，但必须通过非常慢的 PCI-Express 总线输入数据。此外，由于方阵，数据大小为 O(n^2)，因此情况如下：

对于顺序算法：数据传输时间为 0，因为数据在本地可用。计算时间为 O(n^2)。对于在离散 GPU 上运行的并行 OpenCL 算法：数据传输时间为 O(n^2)，因为矩阵，执行时间为 O(n)。

因此，两种算法都将以 O(n^2) 执行，仅有一些乘法常数的差异。这似乎是一个很大的缺点，但即使在这样不幸的场景中，OpenCL 设备上的计算也可以比顺序代码快得多。请注意，数据传输问题不影响将数据和结果存储在 OpenCL 设备上并相对较少读取结果的应用程序。

该实验旨在将不同类型的设备与顺序代码进行比较。它还应证明本节中提出的假设。示例应用程序已在以下设备上执行：

- CPU – AMD Phenom II 3.1GHz
- GPU – Tesla C2070 处理器
- 顺序 CPU – 在 Phenom 上作为参考运行





![](img/29e9ab271849ab0a4bf7e849ca8bc15f_156_0.png)

图 2.21：不同算法和硬件计算矩阵乘向量的性能对比

总体图表如图 2.21 所示。结果与预测完全一致。实验已多次执行，并保存了最短耗时，以最大程度排除操作系统开销。

在 GPU 上运行的算法优化版本比顺序实现快近 10 倍，尽管数据需要传输到设备。OpenCL CPU 版本比顺序版本快约两倍；这是因为 OpenCL 使用了双核 AMD Phenom CPU 的两个核心。

仅考虑常量内存使用对计算性能的影响。图 2.22 显示了相同主机代码使用优化内核和未优化内核之间的计算时间差异。差异显著——性能提升约为两倍。

这些实验使用 OpenCL 分析功能进行，该功能将在 3.3.4 节中详细描述。分析器提供的信息有助于更深入地理解程序执行。这个简单实验有三个阶段——将数据写入设备、执行内核以及从设备获取结果。每个阶段的统计数据均已保存，因此可以显示哪个阶段耗时最多。结果见图 2.23。

为了检查分析器是否提供可靠信息，实验还测量了从系统获得的时间。差异如图 2.24 所示。微小的恒定差异可能是由于调用 API 函数所耗时间造成的。

请注意，大部分时间都耗费在将矩阵发送到设备上。内核执行和获取数据非常快，以至于在图表中，它们看起来像是一条线。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_157_0.png)

图 2.22：GPU 上优化代码与未优化代码的差异

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_157_1.png)

图 2.23：计算的不同阶段——将数据写入缓冲区、执行内核、从缓冲区读取数据

#### 2.16.4. 结论

分析器证明是一种非常高效的工具。它足够可靠，可以找到应用程序中的瓶颈。当前硬件性能强大，足以为代数运算提供显著的性能提升。优秀的程序员应始终记住使用适当的数据类型和内存池，否则，生成代码的性能可能非常差。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_158_0.png)

图 2.24：分析器获得的时间与系统时间的差异

## 第 3 章

## 高级 OpenCL

### 3.1. OpenCL 扩展

纯 OpenCL 非常简约。可以创建非常有用的应用程序，但该标准允许更多功能。扩展机制是释放 OpenCL 标准全部潜力的特性。本章部分内容将使用扩展机制。

#### 3.1.1. 不同类别的扩展

基础 OpenCL 标准旨在在几乎任何计算设备上运行，因此假设程序员如果使用基本功能，其代码可在任何 OpenCL 实现上运行。扩展机制揭示了标准中未包含的一些平台特定功能。这是一个非常强大的机制，允许程序员使用所有硬件特性。这可能使代码运行更快或提供更多调试选项。每个扩展都有其名称。命名约定是每个扩展仅包含字母、数字和下划线字符。扩展名称根据扩展的来源加前缀。扩展前缀有三种类型：

- 1. 由 OpenCL 工作组正式批准的扩展名称以 `cl_khr_` 前缀开头，例如 `cl_khr_fp64` 属于此类扩展。此类扩展可能会被纳入未来的 OpenCL 版本。
- 2. 由多个供应商提供的扩展以 `cl_ext_` 前缀开头。例如，`cl_ext_device_fission`。
- 3. 供应商特定扩展。这些扩展以公司名称缩写为前缀 – `cl_(companyName)_`。此类扩展的示例是 `cl_nv_compiler_options`。

扩展可以为运行时和 OpenCL 程序提供额外的函数和常量。OpenCL 平台可以提供原始标准中未包含的额外 API 函数。某些扩展会影响 OpenCL 程序，并可以在程序源代码中启用。

```
clGetPlatformInfo(platform, CL_PLATFORM_EXTENSIONS, 0, NULL, &extensions_size);
extensions = (char *)malloc(extensions_size);
clGetPlatformInfo(platform, CL_PLATFORM_EXTENSIONS, extensions_size, extensions,
NULL);
printf("CL_PLATFORM_EXTENSIONS: %s\n", extensions);
free(extensions);
```

列表 3.3：获取给定平台可用扩展列表。C 代码。

#### 3.1.2. 从 API 检测可用扩展

OpenCL 平台可以提供一些扩展集。这些扩展在该平台内的每个设备上均可用。

扩展列表可以使用分别针对 C 和 C++ 的 API 函数 `clGetPlatformInfo` 和 `cl::Platform::getInfo` 获取。传递给这些函数的属性名称为 `CL_PLATFORM_EXTENSIONS`。返回的扩展列表是字符串形式，属性名以文本形式书写并用空格分隔。此列表类似于列表 3.1 中所示。应用程序可以解析它以检查某些功能是否可用，并调整其内部过程以适应环境。

```
cl_khr_byte_addressable_store cl_khr_icd cl_khr_gl_sharing
```

列表 3.1：扩展列表示例

不同设备可能提供不同的额外扩展集。例如，平台中的某些设备可能支持双精度算术，而其他设备可能不支持。要检查特定设备支持哪些扩展，可以使用函数 `clGetDeviceInfo` 或 `cl::Device::getInfo`。扩展列表示例可见于列表 3.2。请注意，平台中的每个设备必须至少提供平台层列出的扩展。

```
cl_khr_byte_addressable_store cl_khr_icd cl_khr_gl_sharing cl_khr_fp64
```

列表 3.2：扩展列表示例

获取平台可用扩展列表的示例 C 源代码可见于列表 3.3。带有参数 `CL_PLATFORM_EXTENSIONS` 的函数 `clGetPlatformInfo` 返回包含扩展列表的以空字符结尾的字符串。在示例代码中，内存是动态分配的，因为某些平台上的扩展列表可能非常长。此代码示例将扩展列表打印到控制台，但在大多数情况下，此列表将由应用程序解析。

获取给定平台可用扩展列表的示例 C++ 源代码可见于列表 3.4。方法 `cl::Platform::getInfo` 带有

```
std::cout << "CL_PLATFORM_EXTENSIONS: " <<
platform.getInfo < CL_PLATFORM_EXTENSIONS > () << std::endl;
```

列表 3.4：获取给定平台可用扩展列表。C++ 代码。

```
clGetDeviceInfo(device, CL_DEVICE_EXTENSIONS, 0, NULL, &extensions_size);
extensions = (char*)malloc(extensions_size);
clGetDeviceInfo(device, CL_DEVICE_EXTENSIONS, extensions_size, extensions, NULL);
printf("CL_DEVICE_EXTENSIONS: %s\n", extensions);
```

列表 3.5：获取给定设备可用扩展列表。C 代码。

```
std::cout << "CL_DEVICE_EXTENSIONS: " <<
device.getInfo < CL_DEVICE_EXTENSIONS > () << std::endl;
```

列表 3.6：获取给定设备可用扩展列表。C++ 代码。

CL_PLATFORM_EXTENSIONS 返回存储扩展列表的字符串。请注意，与 C 版本不同，内存由 std::string 静默分配。
获取特定设备可用扩展列表可见于列表 3.5。可用扩展列表由带有 CL_DEVICE_EXTENSIONS 参数的函数 clGetDeviceInfo 返回。输出字符串的内存也动态分配。此字符串至少与平台级别的扩展列表一样长，因为它包含平台中列出的每个扩展，以及可能的一些设备特定扩展。
获取设备可用扩展列表的 C++ 版本可见于列表 3.6。此代码与获取平台扩展列表的代码类似。它使用参数化为 CL_PLATFORM_EXTENSIONS 的方法 cl::Device::getInfo 模板函数。

#### 以向量形式获取扩展列表 – C++

获取可用扩展列表的代码可见于列表 3.7。它展示了一个函数，该函数返回设备 d 的可用扩展向量。第 5 行获取表示可用扩展列表的字符串。在第 3 行声明并在第 6 行设置的变量 iss 用于从字符串 extensions 中提取单个单词。然后，使用 while 循环，将单个扩展名称保存回结果向量 ret。

#### 3.1.3. 使用运行时扩展函数

API 扩展可以提供额外的函数和常量定义。它还可以更改某些函数的行为，但仅通过扩展其操作模式-


```cpp
std::vector<std::string> getExtList(cl::Device d) {
std::string extensions;
std::istringstream iss;
std::vector<std::string> ret;
extensions = d.getInfo< CL_DEVICE_EXTENSIONS > ();
iss.str(extensions);
while (iss) {
std::string extname;
iss >> extname;
ret.push_back(std::string(extname));
}
return ret;
}
```

列表 3.7: 以 std::vector 形式获取扩展列表。

扩展。官方扩展列于 Khronos 网站，并附有详细描述。

使用 API 扩展的常见方式如下：

- 头文件中扩展所包含的函数和常量的声明
- 检查给定平台或设备是否支持该扩展
- 如果扩展提供了一些附加函数，则使用 OpenCL API 函数 clGetExtensionFunctionAddress（适用于 OpenCL 1.1 版本）或 clGetExtensionFunctionAddressForPlatform（适用于更高版本）来获取函数地址。请注意，所提供的示例使用了已弃用的 API，因为目前尚无可用的 1.2 兼容实现（2011 年 11 月）。

```c
clGetExtensionFunctionAddress
void* clGetExtensionFunctionAddress ( const char *funcname );
Returns the address of the extension function named by funcname. This function is deprecated since OpenCL 1.2.
```

```c
clGetExtensionFunctionAddressForPlatform
void* clGetExtensionFunctionAddressForPlatform ( cl_platform_id platform,
const char *funcname );
Returns the address of the extension function named by funcname for a given platform. This function was introduced in the 1.2 API version.
```

某些扩展已包含在官方 OpenCL 头文件中。其中一个扩展是 cl_khr_gl_sharing。该扩展允许 OpenGL 和 OpenCL 之间进行协作。得益于此，OpenGL 可以在相同的内存区域上进行操作

```c
#ifndef cl_khr_gl_sharing
#define cl_khr_gl_sharing 1
typedef cl_uint cl_gl_context_info;
#define CL_INVALID_GL_SHAREGROUP_REFERENCE_KHR -1000
#define CL_CURRENT_DEVICE_FOR_GL_CONTEXT_KHR 0x2006
#define CL_DEVICES_FOR_GL_CONTEXT_KHR 0x2007
#define CL_GL_CONTEXT_KHR 0x2008
#define CL_EGL_DISPLAY_KHR 0x200A
#define CL_GLX_DISPLAY_KHR 0x200A
#define CL_WGL_HDC_KHR 0x200B
#define CL_CGL_SHAREGROUP_KHR 0x200C
typedef CL_API_ENTRY cl_int (CL_API_CALL *clGetGLContextInfoKHR_fn)(
    const cl_context_properties * properties,
    cl_gl_context_info param_name,
    size_t param_value_size,
    void * param_value,
    size_t * param_value_size_ret);
#endif
```

列表 3.8: 从 <cl_gl.h> 中提取的 cl_khr_gl_sharing 声明（另见 [10]）

作为 OpenCL。这允许在 OpenCL 计算结果需要显示时省略内存传输。

该扩展未包含在标准版本中，因为某些设备不支持 OpenGL。例如，某些设备仅提供计算功能，因此不支持 OpenGL。

以下内容作为 API 扩展用法的简短说明。示例尝试获取属于 cl_khr_gl_sharing 扩展的函数 clGetGLContextInfoKHR。

第一步是在头文件中声明函数和常量。由于示例使用的是标准扩展之一（cl_khr 家族的扩展），因此声明已在 <cl_gl.h> 中提供。声明代码可见于列表 3.8。

应用程序中的示例用法可见于列表 3.9 和 3.10。此代码尝试获取 clGetGLContextInfoKHR 函数，以便稍后启用其使用。

C 代码示例可见于列表 3.9。函数变量在此列表中由标记为 (1) 的行定义。必须执行的第一个操作是检查扩展是否可用。为此，应用程序获取表示可用扩展列表的字符串——此操作在标记为 (2) 的行中完成。实际检查 cl_khr_gl_sharing 是否在扩展列表中可见于标记为 (3) 的片段中。如果找到扩展，则可以获取函数地址。此操作在 (5) 中完成。请注意，函数 clGetExtensionFunctionAddress 返回 (void *)，即数据指针。这类似于 POSIX 标准函数 dlsym。这在某些

```c
// (1) using function definition from cl_gl.h
clGetGLContextInfoKHR_fn clGetGLContextInfo = NULL;
// (...)
// (2) check if the extension is available for given device
// get the extensions list
size_t extensions_size = 0;
cl_device_id devices [1];
clGetContextInfo(context, CL_CONTEXT_DEVICES, sizeof(cl_device_id), devices, NULL);
clGetDeviceInfo(devices [0], CL_DEVICE_EXTENSIONS, 0, NULL, &extensions_size);
char *extensions = (char*)malloc(extensions_size);
clGetDeviceInfo(devices [0], CL_DEVICE_EXTENSIONS, extensions_size, extensions,
NULL);
// (3) check if the extension cl_khr_gl_sharing is available
char *cl_khr_gl_sharing_str = "cl_khr_gl_sharing";
int i = 0, j = 0;
do {
if (j > 0) {
if (cl_khr_gl_sharing_str [j] == 0) break; // found
if (cl_khr_gl_sharing_str [j] == extensions [i]) j++;
else j = -1;
}
} while (extensions [i++] != 0);
// (4) if it reached the end of the cl_khr_gl_sharing_str string
if (cl_khr_gl_sharing_str [j] == 0) {
    clGetGLContextInfoKHR_fn clGetGLContextInfoFn =
    (clGetGLContextInfoKHR_fn)clGetExtensionFunctionAddressForPlatform(
    "clGetGLContextInfoKHR");
    printf("Extension cl_khr_gl_sharing loaded successfully\n");
} else {
    printf("Extension cl_khr_gl_sharing is not supported\n");
}
free(extensions);
```

列表 3.9: 获取扩展函数地址 – C 代码

编译器，因为将对象地址强制转换为函数地址未包含在标准中。

列表 3.10 中的 C++ 代码执行相同的操作，即获取 clGetGLContextInfoKHR 函数地址。该代码还在标记为 (1) 的片段中声明了函数指针。得益于 C++ 包装器 API，扩展检查更加紧凑。扩展列表可以在 (3) 中仅用一行代码获取。检查 cl_khr_gl_sharing 是否存在于扩展列表中是使用类 std::istringstream 完成的，该类提供将字符串作为流读取的功能。如果找到扩展，则获取函数地址。此操作可见于标记为 (4) 的行中。

请注意，在两种情况下，编译器都可能因为 ISO C 或 C++ 不兼容而发出警告。从 (void *) 到 (void (*)()) 的转换是由实现定义的。这是正确的，因为在 OpenCL 工作的系统上，数据指针和可执行代码指针是相同的。

```cpp
// (1) using function definition from cl_gl.h
clGetGLContextInfoKHR_fn clGetGLContextInfo = NULL;
// (...)
// (2) check if the extension is available for given device
std::string extensions =
    context.getInfo<CL_CONTEXT_DEVICES>() [0].getInfo < CL_DEVICE_EXTENSIONS > ();
std::istringstream iss;
iss.str(extensions);
while (iss) {
    std::string extname;
    iss >> extname;
    // (3) if there is cl_khr_gl_sharing string in the list of extensions
    if (extname.compare("cl_khr_gl_sharing") == 0) {
        // (4) getting the function address
        clGetGLContextInfo = (clGetGLContextInfoKHR_fn)clGetExtensionFunctionAddress(
            "clGetGLContextInfoKHR");
        std::cout << "Extension cl_khr_gl_sharing loaded successfully" << std::endl;
        break;
    }
}
if (clGetGLContextInfo == NULL) {
    std::cout << "Extension cl_khr_gl_sharing is not supported!" << std::endl;
}
```

列表 3.10: 获取扩展函数地址 – C++ 代码

#### 3.1.4. 从 OpenCL 程序使用扩展

默认情况下，所有 OpenCL 编译器扩展均被禁用。要使用扩展，程序必须通过 #pragma OPENCL EXTENSION <extname> : enable 指令启用它。如果任何扩展可用，则它也在 OpenCL 程序中定义。启用扩展的常见方式是使用条件编译块 #ifdef 或 #ifndef。此技术的示例可见于列表 3.11。此处列出的 OpenCL 程序源代码尝试启用 cl_khr_fp64 扩展。首先它检查 cl_khr_fp64 是否已定义；如果是，则使用 pragma 指令启用此扩展：#pragma OPENCL EXTENSION cl_khr_fp64 : enable。

此代码可用于许多在可能的情况下更倾向于使用高精度浮点类型的程序。请注意，在 OpenCL 1.2 版本中，cl_khr_fp64 仅为了在支持双精度浮点时提供向后兼容性而提供。列表 3.11 中可见的示例仍然使用此已弃用的 API，因为 double 类型是非常重要的功能，且目前尚无可用的 OpenCL 1.2 实现。

半精度和双精度算术以及 OpenCL 中使用的浮点标准的详细描述，在 3.3 节中有说明。





#ifdef cl_khr_fp64
#pragma OPENCL EXTENSION cl_khr_fp64 : enable
#define FLOATTYPE double
#else
#warning "The cl_khr_fp64 extension is not available, using float"
#define FLOATTYPE float
#endif
```

Listing 3.11: 检查 OpenCL 程序源代码中可用的扩展

### 3.2. 调试 OpenCL 代码

调试 OpenCL 程序很复杂，既因为调试软件的不可移植性，也因为 OpenCL 程序执行期间的大规模并行性。有多种可用的解决方案，其中一些将在此介绍。

#### 3.2.1. Printf

```
int printf ( const char * restrict format, ... );
The printf built-in function writes output to an implementation-defined stream such as stdout under control of the string pointed to by format that specifies how subsequent arguments are converted for output.
```

printf 函数随 OpenCL 1.2 版本的引入成为标准 OpenCL C 函数之一。尽管它现在是标准，但仍有许多实现与最新的 OpenCL 版本不兼容。这就是本节将 printf 函数视为扩展的原因。当 OpenCL 1.2 在各种硬件上广泛实现时，本节仍然有效。

OpenCL 1.2 之前某些实现中定义的有用扩展之一是 printf 函数。该扩展允许直接从 OpenCL 内核向控制台打印文本。该扩展在 Intel 和 AMD CPU 上可用为 cl_intel_printf 或 cl_amd_printf。其用法与使用普通 printf C 函数进行调试非常相似。这是解决简单问题的最简单方法。然而，由于内核的执行位置，该扩展目前不可用于 GPU。OpenCL 1.2 标准的引入将鼓励平台供应商以这样的方式实现 printf 函数，即即使该函数不会产生任何输出，也可以编译包含该函数的 OpenCL 程序。很可能甚至可以从未来的 GPU 中检索一些输出。

printf 非常方便，许多程序员偏爱这种调试风格。然而，在 OpenCL 程序中使用 printf 会带来程序员必须注意的一些陷阱。在较旧的 OpenCL 实现中，在使用 printf 函数之前，需要启用相应的扩展。执行此操作的程序代码可见于清单 3.12。此代码还考虑了没有可用 printf 扩展的情况；此时，它只定义一个空宏，允许代码无缝编译，但输出不会在控制台上显示任何内容。

请注意，使用此扩展很容易生成大量输出。想象在大小为 32 x 32 的 NDRange 中执行一个内核。假设内核包含一条 printf 指令。在这种情况下，每个工作项只会产生一行输出，但一次内核运行将产生 1024 行。从如此大量的数据中获取有价值的信息非常复杂。最佳解决方案是使用非常有限的 NDRange 大小执行内核，或使用条件块仅从感兴趣的工作项打印调试信息。

```
#ifdef cl_amd_printf
#pragma OPENCL EXTENSION cl_amd_printf : enable
#endif
#ifdef cl_intel_printf
#pragma OPENCL EXTENSION cl_intel_printf : enable
#endif

#ifndef printf
#define printf(...) {}
#endif
```

Listing 3.12: 为 AMD 和 Intel 平台启用 printf 扩展的 OpenCL 程序片段。

```
kernel void dbg_add_v1(global float *B, global float *A) {
    uint i = get_global_id(0);
    uint j = get_global_id(1);
    uint w = get_global_size(0);
    uint h = get_global_size(1);

    printf("%d, %d\n", i, j);
    printf("%2.1f,%2.1f=", B [i * w + j], A [i * w + j]);
    B [i * w + j] = B [i * w + j] + A [i * w + j];
    printf("%2.1f\n", B [i * w + j]);
}
```

Listing 3.13: 使用 printf 输出其内部操作某些信息的内核。错误的方法。

也可以通过解析输出并以图形方式呈现来使用某种自动方法。

另一个障碍是工作项的并行执行。无法确定 printf 调用的确切顺序。执行模型也是使用许多连续的 printf 调用来产生仅一行输出是无用的原因。考虑清单 3.13 中所示的情况。如果是顺序程序，输出将可读，每个内核实例仅一行且信息充足。然而，在并行机器上执行此代码，对于 4 x 4 的工作大小，将产生清单 3.14 中所示的输出。这是因为不同工作项之间的竞争。

有几种方法可以解决这个问题。一种是每行输出使用一次 printf 调用来打印调试信息。这是最简单的解决方案，在大多数情况下都有效。对于 4 x 4 的工作大小，结果可见于清单 3.16。产生此输出的内核显示于清单 3.15。请注意，printf 命令的执行顺序是不确定的，因此输出顺序可能会变化。

允许输出始终按相同顺序的最后一种方法是使用循环和同步。此方法模拟代码的串行执行。请注意，这仅适用于在一个工作组中运行的内核，因为没有

```
1  (...)
2  [2, 3] adding 2.000000 + -1.000000 = 1.000000
3  [3, 3] adding 4.000000 + -2.000000 = adding -4.000000 + 2.000000 = -2.000000
4  [2, 0] 2.000000
5  [0, 0] adding 4.000000 + -2.000000 = 2.000000
6  adding -2.000000 + 1.000000 = -1.000000
7  [3, 0] adding -0.000000 + 0.000000 = 0.000000
8  (...)

```

Listing 3.14: 清单 3.13 中所示内核的输出片段。

```
1  kernel void dbg_add_v2(global float *B, global float *A) {
2      uint i = get_global_id(0);
3      uint j = get_global_id(1);
4      uint w = get_global_size(0);
5      uint h = get_global_size(1);
6      printf("(%d, %d) %2.1f+%2.1fi=%2.1f+%2.1fi\n", i, j,
7              B[i * w + j], A[i * w + j]
8      );
9      B[i * w + j] += A[i * w + j];
10 }

```

Listing 3.15: 使用 printf 输出其内部操作某些信息的内核。

```
1  (...)
2  [3, 2] 0.0+2.0=2.0
3  [3, 0] 2.0+0.0=2.0
4  [0, 2] 1.0+2.0=3.0
5  (...)

```

Listing 3.16: 清单 3.15 中所示内核的输出片段。

没有官方支持的方法来同步不同的工作组。此内核显示于清单 3.17，示例输出可见于清单 3.18。

#### 3.2.2. 使用 GDB

某些 OpenCL 的 CPU 实现允许使用 GNU 调试器调试程序。此处描述的方法适用于 AMD OpenCL 实现。它适用于 Linux 和 Windows 版本的 GDB，以及由 GCC 或 minGW 生成的代码（截至 2011 年第三季度）。

首先要做的是为 OpenCL 编译器追加调试选项。这些选项必须追加到传递给 clBuildProgram 函数的选项列表中。可以通过编辑应用程序的源代码或通过

```
kernel void dbg_add_v3(global float *B, global float *A) {
    uint i = get_global_id(0);
    uint j = get_global_id(1);
    uint w = get_global_size(0);
    uint h = get_global_size(1);
    uint k, l;
    for (k = 0; k < h; k++) {
        for (l = 0; l < w; l++) {
            barrier(CLK_GLOBAL_MEM_FENCE);
            if (i == j && k == l) {
                printf("(%d)(%d) %d %2.1f+%.2f-2.1f %f ", i, j,
                B[i * w + j], A[i * w + j],
                B[i * w + j] + A[i * w + j]);
            }
            if (k == w - 1) {
                printf("\n", i, j,
                B[i * w + j], A[i * w + j],
                B[i * w + j] + A[i * w + j]
            );
        }
    }
    B[i * w + j] += A[i * w + j];
}
```

Listing 3.17: 使用 printf 输出其内部操作某些信息的内核。

```
[0, 0] 0.0+0.0=0.0 [0, 1] 2.0+1.0=3.0 [0, 2] 1.0+2.0=3.0 [0, 3] 0.0+0.0=0.0
[1, 0] 2.0+1.0=3.0 [1, 1] 2.0+2.0=4.0 [1, 2] 1.0+0.0=1.0 [1, 3] 0.0+1.0=1.0
[2, 0] 2.0+2.0=4.0 [2, 1] 1.0+0.0=1.0 [2, 2] 1.0+1.0=2.0 [2, 3] 0.0+2.0=2.0
[3, 0] 2.0+0.0=2.0 [3, 1] 1.0+1.0=2.0 [3, 2] 0.0+2.0=2.0 [3, 3] 0.0+0.0=0.0
```

Listing 3.18: 清单 3.17 中所示内核的输出。

以清单 3.19 所示的方式设置环境变量 CPU_COMPILER_OPTIONS。"-g" 激活将调试符号包含到二进制程序表示中，"-O0" 禁用代码优化。

```
export AMD_OCL_BUILD_OPTIONS = "-g -O0"
```

Listing 3.19: 设置要追加到命令行编译 OpenCL 程序选项列表中的参数。

下一步是指示 OpenCL 实现仅使用一个线程。这也通过环境变量 CPU_MAX_COMPUTE_UNITS 设置，并将其设为 1。实现此目的的命令显示于清单 3.20。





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

### 3.3. 性能与双精度

OpenCL 标准的开发旨在让程序员使用统一的方法访问高度并行且多样的硬件。这应该使应用程序能够在更短的时间内计算复杂问题。本节介绍了有关 OpenCL 应用程序性能的一些问题。

#### 3.3.1. 浮点运算

OpenCL 标准支持 float，即符合 IEEE 754 标准的 32 位浮点类型，以及 half，即符合 IEEE 754-2008 标准的 16 位浮点类型。double 在标准中不受支持，但作为扩展受支持。如果启用，则该类型符合 IEEE-754 双精度存储格式。有关此标准的更多信息，请参阅 [16] 和 [17]。

请注意，OpenCL 标准始终支持 float 类型。这是单精度浮点类型。早期支持 OpenCL 的硬件无法计算更高精度的浮点数，因此基础标准也不要求更高分辨率的浮点类型。double 类型可以通过启用官方扩展之一 – cl_khr_fp64 来使用。目前大多数可用硬件都支持此扩展。

在 OpenCL 设备上执行的算术操作不会产生异常。主机程序的责任是检查返回的值是否正确并报告错误。例如，整数类型的除以零不会导致异常，但会产生未指定的值；对浮点类型应用相同操作将根据 IEEE-754 标准产生无穷大或 NaN。会引发异常的浮点运算结果必须与 IEEE 标准中定义的结果匹配。OpenCL 中缺乏异常机制是因为当前硬件缺乏实现此功能的有效方法。当然，有些 OpenCL 平台可能通过扩展机制支持算术异常，但它



```
kernel void roundingmode(global char *result, global float *a) {
  int i = get_global_id(0);
  switch ((i % 5)) {
  case 0: result [i] = (char)a [i]; break;
  case 1: result [i] = convert_char_sat(a [i]); break;
  case 2: result [i] = convert_char_rtp(a [i]); break;
  case 3: result [i] = convert_char_rtn(a [i]); break;
  case 4: result [i] = convert_char_rtz(a [i]); break;
  }
}
```

Listing 3.29: 类型转换期间的显式舍入。

必须最初处于禁用状态。如果应用程序希望使用此类扩展，则必须显式打开它。

## 舍入模式

在OpenCL设备上，内部计算可以使用更高精度进行，然后结果可以舍入以适应所需类型，例如float。所有OpenCL平台都必须实现的舍入模式是四舍五入到最近。存在静态更改舍入模式的可能性。共有四种舍入模式：

- _rte 向最近的偶数舍入。
- _rtp 向正无穷方向舍入。
- _rtn 向负无穷方向舍入。
- _rtz 向零舍入。

显式转换可以使用一组函数 convert_destType_sat<_roundingMode> 来完成，其中 destType 是目标类型的名称，sat 表示值应饱和，roundingMode 是应使用的舍入模式的缩写。此功能的示例用法可见于清单 3.29。

给定值的此内核在CPU上的示例运行结果可见于清单 3.30。在相同的内核上但运行于GeForce GTS 250上的示例运行结果可见于清单 3.31。

```
1 = (char)1.7;
127 = convert_char_sat(199.7);
2 = convert_char_sat_rtp(1.7);
1 = convert_char_rtn(1.7);
57 = convert_char_rtz(-199.7);
```

清单 3.30: CPU OpenCL实现上的转换示例运行。

```
1 = (char)1.7;
127 = convert_char_sat(199.7);
2 = convert_char_sat_rtp(1.7);
1 = convert_char_rtn(1.7);
-128 = convert_char_rtz(-199.7);
```

清单 3.31: GeForce GTS 250上的转换示例运行。

请注意它们略有不同。这是正确的，因为OpenCL标准定义，平台上必须实现的只有默认（不饱和且舍入到最近偶数类型）转换。其他方法可以工作，但不是强制性的。

## 计算精度、双精度和单精度

OpenCL标准允许计算中存在一定程度的误差。这些误差足够小，在数值计算中是可以接受的。OpenCL提供的每个算术运算和函数都有其在ULP中的伴随最大误差值。ULP 表示最后一位的单位。OpenCL API文档中的定义如下：

> **ULP**
> 如果 x 是介于两个有限连续浮点数 a 和 b 之间的实数，且不等于其中任何一个，则 ulp(x) = |b – a|，否则 ulp(x) 是最接近 x 的两个不相等的有限浮点数之间的距离。此外，ulp(NaN) 是 NaN。[10]

换句话说，ulp 表示结果值在结果的最后几位上与精确值的差异程度。如果 ulp 为 0，则表示结果完全正确。请注意，任何涉及舍入的操作都必须具有 ulp > 0。OpenCL 1.2 中针对单精度操作定义的最常见函数的可接受最大 ulp 值为：

- 0 不涉及舍入的每个数学函数，copysign, fabs, fmaxf, fmax, frexp, ilogb, logb, fmin, rint, round, trunc
- 0.5 x + y, x – y, x * y, ceil, fdim, floor, fma, fract, ldexp, maxmag, minmag, modf, nan, nextafter, remainder, remquo
- 2 cbrt, log1p, rsqrt
- 2.5 1 / x, x / y
- 3 exp, exp2, exp10, log, log2, log10, sqrt
- 4 acos, asin, acosh, asinh, cos, cosh, cospi, hypot, sin, sincos, sinh, sinpi
- 5 acospi, atanh, asinpi, atan, atanpi, tan, tanh
- 6 atan2, atan2pi, tanpi
- 16 erfc, erf, pow, powr, pown, tgamma, rootn
- 8192 几乎每个 half_function
- inf mad

有关 float 和 double 中每个定义函数的 ulp 值，请参阅 OpenCL API 文档 [10]。

```cpp
void initOpenCL(cl_device_type devtype) {
    std::string buildparams("");
    context = getInfoFrom<CL_DEVICE_DEVTYPE>();
    if (context.getInfo<CL_CONTEXT_DEVICES>()[0]
        .getInfo < CL_DEVICE_DOUBLE_FP_CONFIG>() != 0) {
        available_double = 1;
        buildparams = "-DDOUBLE";
    }
}
program = createProgramBin(context, "cmfloat.cl", buildparams);
queue = cl::CommandQueue(context, context.getInfo<CL_CONTEXT_DEVICES>()[0]);
powerofFunc = cl::KernelFunctor(cl::Kernel(program, "powerof"), queue,
    cl::NullRange, cl::NDRange(EXPERIMENT_SIZE), cl::NullRange);
if (available_double == 1) {
    powerofDblFunc = cl::KernelFunctor(
        cl::Kernel(program, "powerofDbl"), queue,
        cl::NullRange, cl::NDRange(EXPERIMENT_SIZE), cl::NullRange
    );
}
```

清单 3.32: 初始化 OpenCL 并检查是否支持双精度。

```cpp
kernel void powerof(global float *result, global float *a, global float *b) {
    int i = get_global_id(0);
    result [i] = pow(a [i], b [i]);
}
```

清单 3.33: 对两个数组中的每个元素计算 pow 函数的内核。

#### 3.3.2. 算术精度 – 实践方法

本节描述了一个示例实验，展示浮点精度误差在实践中有多大。该实验测试 pow 函数的 float 和 double 版本，并打印在主机 CPU 和 OpenCL 实现上结果不同的百分比。本节面向使用 OpenCL 解决实际问题的人员；在这种情况下，计算精度的信息对结果的可用性至关重要。代码的编写方式允许在较旧的实现上运行，但也包含有关 OpenCL 标准当前状态的信息。

在较旧版本的 OpenCL – 1.0 和 1.1 – 中，double 类型可通过 cl_khr_fp64 扩展使用。大多数现代实现和硬件支持此精度。应用程序必须检查此功能是否可用。以前，是在使用前通过检查扩展名是否存在于扩展列表字符串中来完成的。这仍然有效，因为 OpenCL 导出了包含在标准中的扩展列表。

```cpp
#ifdef DOUBLE
// this pragma is not needed in OpenCL 1.2
#pragma OPENCL EXTENSION cl_khr_fp64 : enable
kernel void powerofdbl(global double *result, global double *a,
                       global double *b) {
  int i = get_global_id(0);
  result[i] = pow(a[i], b[i]);
}
#endif
```

清单 3.34: 对两个数组中的每个元素计算 pow 函数的内核。此内核在双精度变量上操作。

清单 3.32 中展示的函数是设置 OpenCL 上下文和编译的示例，具体取决于 double 类型的可用性。在第 2 行声明的变量 buildparams 保存构建参数，初始设置为空。OpenCL 上下文是使用作为参数传递给函数 initOpenCL 的设备类型创建的。它使用创建给定类型上下文的共享函数。此函数可在随书附带的存储上找到，并使用第 2.5 节中介绍的知识。第 5..9 行检查 double 类型的可用性。如果可用，则 buildparams 设置为定义 "DOUBLE" 宏，并且变量 available_double 设置为 1。在讨论的代码第 5 行中可见的条件从 OpenCL 上下文中获取第一个设备，并使用 cl::Device::getInfo 方法检查 CL_DEVICE_DOUBLE_FP_CONFIG 的值。此字段提供有关双精度算术可用性的配置信息。

第 10 行使用设置为 buildparams 的构建参数从文件 cmpfloat.cl 创建并编译程序。如何编写函数 createProgramBin 在第 2.12.3 节中描述了。上下文中设备的命令队列在第 11 行创建。它创建一个普通的有序命令队列。接下来，在第 12 行创建 cl::KernelFunctor 类的对象。这是为内核提供类似函数接口的类。它基于设置了 cl::NDRange 的 cl::Kernel 构建。仅当 double 类型可用时，才会为内核 powerofdbl 创建函子。在第 14 行执行此条件的检查。

```
cl::KernelFunctor::KernelFunctor ( const Kernel &kernel, const CommandQueue
&queue, const NDRange &offset, const NDRange &global, const NDRange &local
);
```

cl::KernelFunctor 类的构造函数，用于封装 cl::Kernel。cl::KernelFunctor 允许以类似函数的方式排队内核。

初始化代码创建封装 cl::Kernel 并允许以类似函数方式排队的 cl::KernelFunctor 对象。cl::KernelFunctor 用于清单 3.33 中显示的内核 powerof 和清单 3.34 中显示的内核 powerofdbl。请注意，powerofdbl 仅在



```cpp
void experiment() {
	cl_float resultDevice[EXPERIMENT_SIZE], resultHost[EXPERIMENT_SIZE],
		a[EXPERIMENT_SIZE], b[EXPERIMENT_SIZE];
	size_t errors = 0;
	for (size_t i = 0; i < EXPERIMENT_SIZE; i++) {
		a[i] = ((float)rand() - (float)rand()) / (float)rand();
		b[i] = ((float)rand() - (float)rand()) / (float)rand();
	}
	cl::Buffer resultDevice(context, 0, EXPERIMENT_SIZE * sizeof(cl_float));
	cl::Buffer a_dev(context, CL_MEM_COPY_HOST_PTR,
		EXPERIMENT_SIZE * sizeof(cl_float), a);
	cl::Buffer b_dev(context, CL_MEM_COPY_HOST_PTR,
		EXPERIMENT_SIZE * sizeof(cl_float), b);
	poweofHost(EXPERIMENT_SIZE, resultHost, a, b);
	poweofFunc(resultDevice.dev, a_dev, b_dev,
		queue.enqueueReadBuffer(resultDevice.dev, CL_TRUE, 0,
		EXPERIMENT_SIZE * sizeof(cl_float), resultDevice);
	for (size_t i = 0; i < EXPERIMENT_SIZE; i++) {
		if (resultDevice[i] != resultHost[i]) {
			if ((!std::isnan(resultDevice[i])) || (!std::isnan(resultHost[i]))) {
				std::cout << "float: \t";
				std::cout << resultDevice[i] << " != " << resultHost[i];
				std::cout << " <errors=";
				std::cout << errors++;
				log10((fabs(resultDevice[i] - resultHost[i])) / fabs(resultHost[i]));
				std::cout << std::endl;
				errors++;
			}
		}
	}
	std::cout << "float: error percentage is " <<
		(float)((float)errors / (float)EXPERIMENT_SIZE) << std::endl;
}
```

列表 3.35: 在主机和设备上执行多个随机幂函数计算实验的函数。

在支持双精度算术的设备上。还要注意，对于 OpenCL 1.2，无需使用 #pragma 来启用双精度。此片段仅保留用于与旧版 OpenCL 实现的兼容性。

验证代码可见于列表 3.35。还有一个使用双精度版本的示例的比较，但它与 float 类型的版本几乎相同。此代码生成两个随机浮点数数组，并在主机和设备上对它们执行计算。随机数生成可见于第 6...9 行。请注意使用 cl::KernelFunctor 在第 18 行将内核入队的方法。该方法模拟普通函数执行。验证函数 poweofHost 也被调用以计算 CPU 的结果。结果在第 22...34 行进行比较，不同的结果会被显示。该函数还显示主机和设备上不同结果的总体比例。

```
cl_khr_fp64 available
float: 3.7644e-07 = 3.7644e-07 err_order=-7.12205
(...)
float: 0.727084 != 0.727084 err_order=-7.0863
float: error percentage is 0.178467
double: 6.78296 != 6.78296 err_order=-15.8829
(...)
double: 0.00354319 != 0.00354319 err_order=-15.9122
double: error percentage is 0.0837402
```

列表 3.36: Tesla C2070 设备的 0.843750 精度实验输出。

```
cl_khr_fp64 available
float: 5.65044e-10 = 5.65044e+10 err_order=-7.13972
(...)
float: 0.485375 != 0.485375 err_order=-7.21183
float: error percentage is 0.00195312
double: 0.0034507 != 0.0034507 err_order=-15.9007
(...)
double: 1.15412 != 1.15412 err_order=-15.7158
double: error percentage is 0.0012207
```

列表 3.37: 普通 CPU（Core i5）设备的算术精度实验输出。

在 CPU 实现中，结果片段可见于列表 3.37；相同的代码在 Tesla C2070 上运行的结果可见于列表 3.36。为了与一些旧硬件进行比较，相同的应用程序在 GeForce GTS 250 上运行；结果片段可见于列表 3.38。请注意，在每种情况下，错误都比实验的 float 版本结果小约 7 个数量级，而对于 double 则小 14 个数量级以上。然而，旧 GPU 的结果差异最大。程序员必须意识到这些不准确性。关于不同函数和算术运算错误的信息对工程计算很重要。OpenCL 提供了关于可接受错误的精确信息，因此可以估算使用该标准的每个计算的总体误差。在科学和工程计算中，即使是微小的数值错误也可能严重影响结果质量或减慢迭代计算。

```
cl_khr_fp64 unavailable
float: 1.38105 != 1.38105 err_order=-7.0639
(...)
float: 1.55582 != 1.55582 err_order=-7.11565
float: error percentage is 0.171875
```

列表 3.38: 旧 GPU（GTS 250）设备的算术精度实验输出。

## Float 和 Double 的性能

使用双精度浮点类型会影响应用程序的性能。图形硬件执行的任务不需要 double 类型，因为它们操作图像。人眼无法区分某些微妙的错误。然而，在工程中，计算某些阶段的小错误可能导致结果出现较大偏差，甚至导致算法发散。

为了以实际方式展示这一现象，已使用 CGM 算法进行了一些实验。这些实验展示了浮点精度与算法收敛性之间的关系，以及 double 和 float 类型的整体性能。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_182_0.png)

图 3.1: 两代 Tesla GPU 上两种不同数据类型（double 和 float）的性能比较。

CGM 算法在第 1.6 节中介绍，实现该算法的应用程序在随附磁盘上。此应用程序可以编译为

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_183_0.png)

图 3.2: 启用和禁用 OpenCL 分析功能的相同 CGM 应用程序的结果。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_183_1.png)

图 3.3: 台式机上 CGM 的执行时间。

```
1 while ((alpha.get(0, 0) > 0.000001) && (i < (result.h * 10))) {
```

列表 3.39: CGM 算法的终止条件。

使用 double 或 float。算法终止条件显示于列表 3.39。请注意，迭代次数受到限制。如果方法不收敛，则将终止。函数 `alpha.get(0,0)` 返回 CGM 算法中 $\alpha$ 的当前值。它将读取存储 $\alpha$ 值的硬件缓冲区的操作入队。如果仅检查迭代次数，那么在算法运行期间根本不会有同步点。这将导致更快的计算，但会阻止在达到所需精度时终止算法。

理论上，该算法总是收敛的，但仅适用于精确值。不幸的是，计算机本机使用近似值进行浮点运算。OpenCL 也是如此。然而，标准允许使用 float 和 double。关于性能的章节是比较 float 和 double 的 CGM 方法收敛性和执行时间的好地方。

每个实验都在配备 Tesla C2070 和 Tesla C1060 GPU 的计算机上进行。CPU 是 Intel(R) Core(TM) i7 920 @ 2.67GHz。安装的驱动程序是 Linux Ubuntu 11.04 上的 NVIDIA CUDA 4.0.8，且已安装截至 2011-09-26 的所有补丁。

每个实验重复三次。图表中记录了最小的计算时间值。时间来自系统计时器，因为 OpenCL 的分析功能会将 C2070 的计算速度减慢到不可接受的水平——请参见图 3.2 中的图表。

仅为了比较目的，相同的实验在配备 GeForce GTS 250 和 AMD Phenom II 3.1GHz 的普通办公电脑上进行。结果如图 3.3 所示。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_184_0.png)

图 3.4: 为不同数据类型和不同 Tesla 机器获得可接受结果所需的迭代次数。

实验最有趣的部分是展示 double 的使用如何影响计算时间和收敛性。图 3.1 中有一个比较图表，展示了两代高端 GPU 和两种不同浮点计算精度的计算时间。请注意，尽管 double 类型上的每个操作执行速度都比使用 float 执行的相同操作慢，但 double 的整体计算时间更好。得益于更好的计算精度，在 double 类型上执行的算法收敛速度远快于在 float 上执行的相同算法。请注意，float 类型的图表比 double 的图表短。这是因为对于该大小的矩阵，float 版本的算法是发散的。不同问题规模的迭代次数如图 3.4 所示。请注意，double 版本的 CGM 算法的收敛性远优于单精度版本。

有趣的是，尽管 C1060 和 C2070 使用相同的计算起始点，但 C2070 上对更大矩阵的执行是收敛的。这是因为 C2070 上的内部计算使用更高精度执行。





![](img/29e9ab271849ab0a4bf7e849ca8bc15f_185_0.png)

图 3.5：不同矩阵大小下一次迭代的耗时。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_185_1.png)

图 3.6：一次迭代耗时除以矩阵大小。

为检查浮点精度对单步计算时间的影响，准备了图 3.5。很明显，使用单精度计算更快。另一个问题是，步骤执行时间如何取决于矩阵的大小？答案在图 3.6 中有所体现。请注意，对于更大的问题，每个矩阵元素的执行时间会降低。这是异构环境中计算的一个非常重要的问题——问题越大，性能收益越好。

#### 3.3.3. 分析 OpenCL 应用程序

有两种方法可以对 OpenCL 代码进行分析——一种是使用标准中可用的内部分析功能，另一种是使用外部专用分析应用程序，通常可以从给定 OpenCL 平台实现的供应商处获得。

每种选项都有其优缺点。外部分析器在大多数情况下易于使用，并允许快速定位有问题的内核。对于许多涉及查找应用程序热点的问题，它是首选。使用内部分析器更灵活，但也更困难。被测试的应用程序必须包含分析代码。然而，这种方法能提供关于应用程序任何部分的非常精确的信息。更容易跳过对分析不关键的一些执行时间。

#### 3.3.4. 使用内部分析器

OpenCL 标准定义了用于分析给定队列的内存和执行操作的函数和常量。此问题最初在 2.8.4 节中描述。这里描述了如何高效地使用此功能。

使用分析的最简单方法是在命令队列同步后检查执行时间。这已经描述过，不需要任何额外解释。另一种方法是使用回调函数。这种方法起初更困难，但证明非常高效。

让我们考虑一下在 1.6.2 节中已介绍的计算 CGM 的应用程序。该应用程序可在附带的磁盘上获得。算法本身需要许多不同的内核和内存对象。这种情况带来了许多挑战，这里将描述并解决的挑战之一是识别耗时最多的内核。这是优化任何程序的第一步。与优化那些不会带来任何显著整体加速的次要功能相比，合理地减少最低效功能的执行时间。

OpenCL 程序由以下内核组成：

- matrix_mul – 实现简单的矩阵乘法算法。
- matrix_scalar_mul – 矩阵 × 标量乘法算法。
- matrix_add – 两个矩阵的加法。
- matrix_sub – 两个矩阵的减法。
- saxpy_kernel – saxpy 操作。这是 s = ax + y 向量操作的缩写。
- matrix_negate – 此函数对矩阵取负，即将每个矩阵元素乘以 –1。
- matrix_transpose – 执行矩阵转置。
- normal_square – 计算向量长度的平方。
- scalar_div – 这是用于除以表示为矩阵的两个标量。这是为了避免与 OpenCL 设备之间的内存传输。

内核位于单独的文件中。OpenCL 程序以通常方式加载，并使用二进制程序表示的缓存。

任务是找出在 CGM 算法中计算时间最多的内核。CGM 在 1.6.2 节中已描述。首先要做的是在命令队列上启用分析。这是在初始化期间完成的。启用它的代码可以在清单 3.40 中看到，作为提醒。

# 清单 3.40：启用分析的命令队列初始化。

```
queue = cl::CommandQueue(context,
context.getInfo<CL_CONTEXT_DEVICES>() [0], CL_QUEUE_PROFILING_ENABLE);
```

从 OpenCL 版本 1.1 开始，可以将回调函数附加到事件。当事件状态更改为给定状态时，将调用回调。标准的当前 1.2 版本仅支持 CL_COMPLETE 状态。即使对于非常复杂的情况，这也足够了。

这是一个创建灵活事件处理程序的机会，该处理程序将仅在生成事件的函数完成后执行。这不会阻塞执行，因此不应因为许多同步点而减慢计算。其想法是收集多个内核的执行时间，然后计算设备的总体使用统计信息。这将提供关于算法执行的足够全面的信息。

事件处理程序是一个必须符合清单 3.41 中所示类型的函数。

# 清单 3.41：事件处理程序函数类型。

```
void (CL_CALLBACK * pfn_notify)(cl_event, cl_int, void *)
```

此函数接受事件对象（C API）、事件已更改为的状态以及一些用户数据。请注意，尽管当前 OpenCL 标准提供 C++ 绑定，但它不定义此回调函数的 C++ 版本。这带来了一些将很快描述和解决的困难。程序员还应意识到，多个事件可能同时完成，因此回调函数有时很可能并行运行。标准对此非常明确：应用程序有责任确保回调函数是线程安全的。

一个示例类接口，可方便地对事件进行操作并设置回调函数，如清单 3.42 所示。

# 清单 3.42：利用 OpenCL 1.2 分析功能的简单类。

```
class Profiler {
std::deque<ProfilerItem> profilerItems;
int lock;

static void callbackFunction (cl_event event, cl_int event_command_exec_status,
void *user_data);

public:
std::string name;
Profiler(std::string n = "generic");
~Profiler();
void handleEvent (cl::Event event);
double SummaryTime ();
void reset ();
};
```

回调函数定义为 callbackFunction。请注意，这必须是静态的。对于普通实例方法则不起作用。当给定事件的状态更改为 CL_COMPLETE 时，OpenCL 实现将调用此函数。

# 清单 3.43：存储时间间隔的对象。

```
class ProfilerItem {
public:
    static const int QUEUED = 0;
    static const int SUBMIT = 1;
    static const int START = 2;
    static const int END = 3;
    cl_ulong times [4];

    ProfilerItem(cl_event event);
    cl_ulong getInterval (int first, int second);
};
```

对象 std::deque<ProfilerItem> profilerItems 存储事件时间列表。每个 ProfilerItem 对象存储有关事件时间的信息；定义此对象的类可见于清单 3.43。此列表收集许多时间度量。变量 lock 是必需的，因为回调函数可能并行调用。方法 handleEvent 在给定事件完成后设置要调用的回调函数。此类还允许设置对象的名称。这可以设置为分析的内核的名称。

回调函数由清单 3.44 中所示的方法 handleEvent 设置。OpenCL C++ 包装器提供方法 cl::Event::setCallback 用于注册回调函数。当 cl::Event 达到 CL_COMPLETE 状态时，将调用回调函数。方法 cl::Event::setCallback 还可以为 CL_SUBMITTED、CL_RUNNING 或 CL_COMPLETE 状态注册事件回调函数。传递给回调函数的用户数据是当前 Profiler 对象的指针。

```
cl::Event::setCallback

cl_int cl::Event::setCallback ( cl_int type, void (CL_CALLBACK *pfn_notify)
(cl_event event, cl_int command_exec_status, void *user_data),
void *user_data = NULL );

此方法为特定命令执行状态注册用户回调函数。当与事件关联的命令的执行状态更改为由 command_exec_status 指定的执行状态时，将调用已注册的回调函数。
```

方法 callbackFunction 如清单 3.45 所示实现。此函数创建 ProfilerItem，它保存事件阶段的时间。此方法上的锁机制尽可能可移植：它只是在无限循环中等待，直到变量 lock 为 0，然后将其设置为 1；执行操作，然后将其设置回 0。可以使用某些系统特定的临界区实现来完成，但这只会模糊代码。请记住，使用事件回调时，确保回调函数是线程安全的很重要。





```cpp
void Profiler::handleEvent(cl::Event event) {
#ifndef DISABLEPROFILING
    void *objpointer = this;
    clRetainEvent(event()); // this is needed to work on broken implementations.
    event.setCallback(CL_COMPLETE, (void (CL_CALLBACK *)(cl_event, cl_int, void *))
    Profiler::callbackFunction, objpointer);
#endif
}
```

清单 3.44: 设置回调函数的方法。

```cpp
void Profiler::callbackFunction(cl_event event,
cl_int event_command_exec_status,
void *user_data) {
if (event.command_exec_status == CL_COMPLETE) {
Profiler *p = (Profiler*)user_data;
while (p->lock == 0) usleep(1);
p->lock = 1;
p->profilerItems.push_back(ProfilerItem(event));
p->lock = 0;
clReleaseEvent(event);
}
}
```

清单 3.45: 处理事件完成的回调函数。

使用 clRetainEvent 和 clReleaseEvent 函数的原因是，它们可以防止有缺陷的实现在回调函数执行之前释放 cl_event 对象。clRetainEvent 函数会增加 cl_event 对象的引用计数，因此它不会被过早释放。随后，clReleaseEvent 函数会减少引用计数。如果该对象的引用计数为零，则 OpenCL 实现会释放该对象占用的资源。

```cpp
cl_int clRetainEvent ( cl_event event );
Increments the event reference count.
```

```cpp
cl_int clReleaseEvent ( cl_event event );
Decrements the event reference count.
```

清单 3.45 中使用的构造函数在清单 3.46 中给出。该构造函数获取分析信息，并将其存储到 ProfilerItem 对象的字段中。

```cpp
1 ProfilerItem::ProfilerItem(cl_event event) {
2 clGetEventProfilingInfo(event, CL_PROFILING_COMMAND_QUEUED,
3 sizeof(cl_ulong), &times[0], NULL);
4 clGetEventProfilingInfo(event, CL_PROFILING_COMMAND_SUBMIT,
5 sizeof(cl_ulong), &times[1], NULL);
6 clGetEventProfilingInfo(event, CL_PROFILING_COMMAND_START,
7 sizeof(cl_ulong), &times[2], NULL);
8 clGetEventProfilingInfo(event, CL_PROFILING_COMMAND_END,
9 sizeof(cl_ulong), &times[3], NULL);
10 }
```

清单 3.46: ProfilerItem 类的构造函数。

```cpp
1 MatrixOCL & MatrixOCL::operator=(const MatrixOCL &orig) {
2 if (this != &orig) {
3 setSize(orig.h, orig.w);
4 queue.enqueueCopyBuffer(queue, orig.data_dev, data_dev, 0, 0, h * w *
5 sizeof(cl_float), NULL, &event);
6 profilers[copy_prof].handleEvent(event);
7 }
8 return *this;
9 }
```

清单 3.47: CGM 示例中 MatrixOCL 的重载 '=' 运算符。

CGM 示例位于附带磁盘中，因此此处不会展示完整源代码。然而，为了解释其中使用的分析方法，需要了解此应用程序的一些基本信息。CGM 程序使用一个简单的矩阵类进行计算。矩阵有两种实现：一种是 MatrixOCL，它在宿主 CPU 上实现基本矩阵运算；另一种也是名为 MatrixOCL，它实现完全相同的功能，但使用 OpenCL 操作。该示例实际上是一个小型基准测试，同时运行这两种实现并显示执行时间。不过，MatrixOCL 包含一种更复杂的计算执行时间的方法——即 OpenCL API 中包含的分析功能。

在 CGM 示例的 OpenCL 实现中，有多个 Profiler 对象，每个内核对应一个。这种结构允许计算每个内核的执行时间。还有一些用于内存操作，如读取、写入和复制。

清单 3.47 展示了 Profiler 对象的用法。这是重载 '=' 运算符的实现。它将一个 MatrixOCL 对象的内容复制到另一个对象中。它使用缓冲区复制操作在矩阵之间传输数据。请注意，方法 cl::CommandQueue::enqueueCopyBuffer 会生成一个 cl::Event 对象。这就是表示此复制操作的对象。随后，所选分析器会使用清单 3.44 中所示的方法设置事件回调。数组 profilers 在 3.48 中定义。常量值 copy_prof 存储该数组上的一个索引。这样做是为了方便。

```cpp
Profiler MatrixOCL::profilers [MatrixOCL::PROFILER_COUNT];
```

清单 3.48: Profiler 对象数组的声明。

```cpp
void MatrixOCL::profilersPrint() {
queue.finish();
double summaryTime = 0;
for (int i = 0; i < PROFILER_COUNT; i++) {
    profilers[i].print();
    std::cout << "Summary Time [" << i << "] : " << profilers[i].getSummaryTime() << std::endl;
    summaryTime += profilers[i].getSummaryTime();
}
std::cout << "prof: SUMMARY_TIME: " << summaryTime << std::endl;
}
```

清单 3.49: 打印摘要分析报告的方法。

使用数组而不是独立的 Profiler 对象，是为了能够自动显示摘要报告，并一次性对整个对象集合进行操作。实现此功能的方法在清单 3.49 中给出。它只是遍历每个 Profiler 对象并显示摘要计算时间。

## 结果解释

此 CGM 示例分别在 CPU 和 GPU 上执行，以比较内核执行时间的差异。硬件的具体规格并不重要，因为这些类别的硬件结果会相似。Phenom II CPU 的结果可见于清单 3.51，GeForce GTS 250 GPU 的结果可见于清单 3.50。这是同一应用程序，但在不同硬件上运行。结果以秒为单位显示。分析器的结果位于以单词 "prof:" 开头的行中。

```cpp
Time : 44.9375
prof: matrix_mul: 40.7348
prof: matrix_scalar_mul: 0.0286804
prof: matrix_add: 0
prof: matrix_sub: 0.0198583
prof: matrix_transpose: 0.074825
prof: matrix_negate: 0
prof: matrix_transpose: 0.0420781
prof: normal_square: 0.0559362
prof: scalar_div: 0.037704
prof: write: 5.792e-06
prof: read: 0
prof: copy: 2.24947
prof: SUMMARY_TIME: 43.2433
```

清单 3.50: 在 GPU 上运行的 CGM 实验的计算时间。

```cpp
Time : 45.9646
prof: matrix_mul: 15.6315
prof: matrix_scalar_mul: 0.110661
prof: matrix_add: 0
prof: matrix_sub: 0.111795
prof: saxpy_kernel: 0.274134
prof: matrix_negate: 0
prof: matrix_transpose: 0.220076
prof: normal_square: 2.31258
prof: scalar_div: 0.0038257
prof: matrix_dot: 0
prof: read: 0
prof: copy: 26.3449
prof: SUMMARY_TIME: 45.0095
```

清单 3.51: 在 CPU 上运行的 CGM 实验的计算时间。

在使用 GPU 的示例配置中，执行时间最长的内核是 `matrix_mul`，即执行矩阵乘法的内核。这就是开始优化的切入点。不过，如果应用程序在 CPU 设备上执行，典型操作所需时间通常少于复制操作。这是因为 GPU 通常比 CPU 包含更高效的内存总线。

请注意，系统计时器测量的时间与 OpenCL 分析函数返回的时间不同。这是因为 OpenCL 只记录不同 OpenCL 内核和内存操作的执行时间，而不记录宿主代码入队这些操作所消耗的时间。此外，也无法直接通过分析方法测量 OpenCL 内存对象的分配和释放时间。

总结：OpenCL 中包含的分析器可以提供关于应用程序执行的宝贵信息。然后可以使用这些信息来定位需要优化的内核。在示例中，真正需要优化的内核是矩阵乘法操作。事实上，由于 CGM 算法的结构，此内核是针对矩阵 × 向量执行的。在实际案例中，下一步将是修改乘法算法。这在第 3.3.6 节中展示。

请注意，取决于硬件和驱动程序，通过分析函数获得的执行时间之和计算出的汇总执行时间，可能高于宿主测量的时间（即计算开始和结束之间，并在开始和结束时进行同步的时间差）。这是因为编写良好的 OpenCL 应用程序很少使用 OpenCL `finish` 命令，因此 OpenCL 实现可以确定哪些计算部分可以并行执行，并以这种方式执行以充分利用资源。在这种情况下，宿主时间会告诉执行持续了多久。分析器的时间会告诉，如果连续的内核执行和内存传输按顺序执行，计算需要多长时间。





#### 3.3.5. 使用外部分析器

外部分析器是运行 OpenCL 应用程序并分析内核及应用程序所使用的其他 OpenCL 元素执行情况的工具。在大多数情况下，它非常易于使用。在本小节中，将介绍一些随最流行的 OpenCL SDK 附带的分析器。

### AMD APP Profiler

sprofile 是附带于 AMD APP SDK 的应用程序。该应用程序允许对 OpenCL API 调用及其执行时间进行命令行跟踪。该应用程序在自动化构建和检查系统中非常有用，因为它从命令行工作，并将输出生成到可自动处理的文件中。该分析器还允许查找内存泄漏，因为它会打印应用程序所做的每个 API 调用，特别是内存分配和释放。

示例 CGM 算法的默认编译已使用 OpenCL 的分析功能。为了高效地使用外部分析器，最好不带分析功能编译此示例。可以通过以清单 3.52 所示的方式发出 make 命令来完成。

```
$ CPPFLAGS_LOCAL="-DDISABLEPROFILING" make
```

清单 3.52：不带 API 调用分析的 CGM 示例编译。

如果分析命令是从被分析的应用程序内部发出的，那么每次此类调用也会列在外部分析程序的输出中。这会使结果难以阅读，因为它还将包含对内部 OpenCL 分析器的每个 API 调用。对于 CGM 示例，这将使输出大小翻倍。

sprofile 接受多个命令行参数。最实用的参数如下（来自文档）：

- -o arg 输出文件路径（收集性能计数器时默认为 /Session1.csv；执行 API 跟踪时默认为 /cltrace.atp）。
- -s arg 用于在输出文件中分隔字段的字符。执行 API 跟踪时忽略。
- -t 跟踪 OpenCL 应用程序并生成 CPU 和 GPU 时间戳以及详细的 API 调用跟踪。
- -T 从输入的 .atp 文件生成摘要页面。
- -w arg 设置工作目录（默认为应用二进制文件的路径）。

请注意，sprofile 位于 AMD APP SDK 目录的 tools/AMDAPPProfiler 目录中。在本节中，假设已配置 sprofle 的路径。

使用 sprofle 运行 CGM 示例的示例如清单 3.53 所示。

```
$ sprofile -o cgmethod-profiling.csv ./cgmethod
```

清单 3.53：使用外部分析器 sprofle 简单执行 CGM 实验。

这将生成一个逗号分隔值格式的文件，其中将包含内核执行和内存传输的分析信息。这基本上提供了与小节 3.3.4 中呈现的相同信息。此文件旨在用于自动处理。

运行此分析器的另一种方法是跟踪 API 调用。这将生成一个包含已执行 API 调用列表及其参数和返回值的文件。这可以提供关于正在检查的应用程序的大量信息。生成此 API 跟踪的 `sprofile` 运行如清单 3.54 所示。该文件采用可由批处理脚本轻松处理的格式。它不仅提供 API 调用信息，还提供时间戳，因此可以检查 OpenCL 函数的执行时间，而这些时间否则不会被内部分析器检查。

```
$ sprofile -t -o cgmethod-profiling.atp ./cgmethod
```

清单 3.54：使用 sprofle 生成 API 跟踪。

生成的文件稍后可以处理以生成 HTML 格式的报告，或者在测试的应用程序退出后立即生成此报告。为此，可以使用清单 3.55 所示的命令。这将在 .atp 文件所在的同一目录中生成 HTML 文件。报告将包含大量有价值的信息——例如，关于不同内核的时间和 API 调用执行的时间。在自动化构建系统中，这些页面甚至可以自动发布到网页上。

```
$ sprofile -t -T -o cgmethod-profiling.atp ./cgmethod
```

清单 3.55：使用 sprofle 生成带 HTML 报告的 API 跟踪。

显示 API 函数用法的示例报告如图 3.7 所示。此报告针对大小为 512 的矩阵的 CGM 算法执行情况。

### NVIDIA Compute Visual Profiler

此简单工具可在适用于 NVIDIA 显卡的 CUDA Toolkit 中使用。它位于 CUDA 安装目录下的 computeprof 目录中。该工具提供内核和内存操作时间的分析。此工具的典型用途是查找应用程序中的热点。第一步是选择要检查的应用程序。Visual Profiler 会以相应的窗口向用户问好。此窗口如图 3.8 所示。选择“Profile application”按钮以选择要

| API 名称 | 累计时间(ms) | 总时间百分比 | 调用次数 | 平均时间(ms) | 最小时间(ms) | 最大时间(ms) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| clFinish | 2402.86380 | 76.44115 | 6 | 400.47730 | 1362.86820 | 0.00783 |
| clEnqueueReadBuffer | 420.95924 | 13.39177 | 4 | 105.23981 | 401.24540 | 0.01559 |
| clSetKernelArg | 70.82908 | 2.25325 | 45098 | 0.00157 | 15.66298 | 0.00020 |
| clEnqueueCopyBuffer | 62.33087 | 1.98290 | 10264 | 0.00607 | 13.63144 | 0.00117 |
| clEnqueueNDRangeKernel | 53.76527 | 1.71041 | 10248 | 0.00525 | 7.78095 | 0.00142 |
| clCreateBuffer | 31.06851 | 1.01059 | 3114 | 0.01025 | 4.59948 | 0.00076 |
| clReleaseMemObject | 29.60450 | 0.94243 | 30242 | 0.00098 | 2.55196 | 0.00018 |
| clEnqueueTask | 19.66797 | 0.62659 | 2048 | 0.00960 | 2.71515 | 0.00261 |
| clReleaseMemObject | 18.38966 | 0.58502 | 33896 | 0.00054 | 3.63961 | 0.00019 |
| clReleaseEvent | 16.97473 | 0.54001 | 23635 | 0.00072 | 5.65292 | 0.00019 |
| clRetainEvent | 11.39204 | 0.36264 | 20526 | 0.00055 | 4.77996 | 0.00019 |

图 3.7：大小为 512 的矩阵的 CGM 算法运行示例报告。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_195_0.png)

图 3.8：NVIDIA Compute Visual Profiler 的欢迎屏幕。

将被测试的应用程序。如图 3.9 所示的窗口将出现。在那里，可以通过在标记为“Launch”的字段中选择它来选择要启动的应用程序。

“Arguments”字段用于设置应用程序参数。如果选择了 CUDA API 跟踪，则还可以查看 API 执行时间，而不仅仅是设备上执行的函数的时间。单击“确定”按钮后，项目即设置就绪。然后可以通过单击 Visual Profiler 工具栏上的相应按钮来启动被测试的应用程序。

结果以表格或图表形式呈现。表格视图 – 摘要表 – 允许获取有关内核的其他信息。用户只需双击内核名称即可获取其相关信息。图 3.10 显示了分析器的示例输出以及所选内核的详细信息。

图 3.10 中显示的吞吐量信息指示代码距离硬件限制有多近。将有效带宽与分析器

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_196_0.png)

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_196_1.png)

数字能很好地估计由于内存访问非最优合并而浪费了多少带宽。在所示图中，未达到理论带宽，因此可以怀疑内核 `matrix_mul` 编写效率低下。此工具非常简单，但它可以是查找某些效率问题的首选。这就是在此提及它的原因。

#### 3.3.6. 有效使用内存 – 内存访问模式

OpenCL 的可移植性非常方便，但为了实现最大性能，必须分析将执行应用程序的硬件。对于 CPU 设备，这相对简单。在大多数情况下，将在 CPU 上运行的 OpenCL 程序可以通过删除外层循环来编写——所展示的每个内核



在 Fundamentals 章节中以这种方式工作。此处不详细讨论 CPU 的情况，因为对于此类设备，内存访问模式不那么重要。在许多情况下，CPU 不需要内存访问优化。

对于 GPU 设备，情况不再那么简单。OpenCL 内存池与显卡上的内存物理组织非常相似。本地内存速度快但容量小，而全局内存对于某些访问模式可能非常慢。

## GPU 的理论内存带宽

运行在 GPU 上的 OpenCL 程序性能的一个非常重要的限制因素是内存访问。GPU 的理论带宽可以使用公式 3.1 计算。

```
d_0 = C \cdot I \cdot \frac{1}{8} \frac{B}{s} (3.1)
```

其中 d_0 是理论带宽，C 是显存有效频率，I 是内存接口位宽（以比特为单位）。该带宽以 \frac{B}{s} 表示。此公式所需的数据通常可在设备描述中找到。例如，假设有一块显卡，其内存接口位宽为 256 位，内存为以 1100MHz 频率运行的 DDR RAM，则理论带宽的计算方式如公式 3.2 所示。

```
d_0 = 2 \cdot 1100 \cdot 10^6 Hz \cdot 256 \cdot \frac{1}{8} = (3.2)
```

```
70.4 \cdot 10^9 \frac{B}{s} = 70.4 GBps \approx 65.6 GiBps (3.3)
```

请注意，频率乘以 2。这是因为 DDR 内存每个时钟周期进行两次读取，因此有效频率是内存频率的两倍。

## GPU 的有效内存带宽

有效内存带宽通过计时 OpenCL 程序来计算。有效带宽可以说明程序性能与理论性能的接近程度。理想但无法实现的情况是 OpenCL 程序的有效内存带宽与理论内存带宽相同。公式 3.4 显示了计算有效内存带宽的方法。

```
d_1 = \frac{D_r + D_w}{T} \frac{B}{s} (3.4)
```

```
kernel void copy_coalesced(global float *B, global float *A) {
    uint i = get_global_id(0);
    B[i] = A[i];
}
```

清单 3.56：合并内存复制。

## 主机内存和设备内存

重要的是要记住，在大多数情况下，主机内存和设备内存之间的每次内存传输都非常昂贵。PCI 总线的带宽比 GPU 上的内部内存带宽低一个数量级。这意味着最好一次性将数据放入设备，一直进行计算直到结束，然后再检索结果，即使计算中使用的每个内核都不能带来性能提升。

## 合并内存访问

在大多数支持 OpenCL 的 GPU 上，全局内存按段对齐。段大小取决于硬件，但几乎总是 2 的幂，且通常大于 32。每次全局内存读写操作都涉及读取或写入一个段。这意味着即使只有一个工作项请求一个字节，事务也会涉及传输整个段。然而，硬件会尝试按段对读写操作进行分组。当许多工作项请求连续内存地址时，这些请求会被分组为一次内存事务。每个工作项都以这种方式访问内存的情况称为合并内存访问模式。

清单 3.56 中所示的内核执行合并的读写操作。它将数组 A 复制到数组 B。此内核的每个实例将从 A 复制一个内存元素到 B。每个工作项仅在与其全局 ID 相同的索引处访问数据。在这种情况下，硬件将能够将内存读取分组为更大的块。这将导致高效的内存读写。

这是所有硬件上最高效的内存访问模式。实际内存事务数等于 n = 2 * data_size / seg_size，其中 n 是内存事务数，data_size 是每个缓冲区的大小，seg_size 是段的大小。商乘以二是因为有一个读取操作和一个写入操作。在此示例中，有效带宽应接近理论内存带宽。此内存访问模式如图 3.11 所示。小矩形表示访问内存的工作项，显示为正方形网格。每个正方形表示一个数据字，每一行表示硬件在一次事务中读取的内存段。内核沿箭头访问内存。第 i 个工作项访问第 i 个连续内存字。

请注意，即使某些内核在这种情况下没有读取内存，这仍然是一种非常高效的内存访问模式。从历史上看，这是唯一允许获得良好性能的访问模式；任何其他模式都会导致

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_199_0.png)

每个工作项都发出单独的内存事务。例如，16 个工作项可能会发出 16 个事务，尽管它们每个只使用事务中的一个数据字。

大多数实现中能提供良好效率的下一种访问模式是工作项仍然访问一个内存段，但顺序是置换的。这种访问模式也有效，因为硬件会对内存传输命令进行分组。当工作项请求获取位于同一段中的数据时，将在一次事务中检索。展示此访问模式的图像如图 3.12 所示。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_199_1.png)

执行置换内存访问模式的内核如清单 3.57 所示。这次，尽管该内核也会将数组 A 复制到数组 B，且数据和顺序不做任何更改，但访问模式不同。每个工作项在偏移两个位置的索引处读写内存。假设每个内存段长度为 16 个字。第 3 行所示的操作根据全局 ID 获取段。该段已经乘以 16。偏移量计算由所讨论清单的第 4 行执行。该偏移量偏移了两个位置，因此不再是合并内存访问。该内核在现代硬件上将高效工作，但在一些较旧的显卡上，其速度将比清单 3.56 中所示的内核慢约 16 倍，尽管两者执行相同的操作。

接下来解释的访问模式也是顺序且未对齐的，但它会触及两个连续的内存段。此访问模式如图 3.13 所示。它在几乎所有现代 GPU 上涉及两个内存事务，在旧硬件上涉及 16 个事务。

```
1 kernel void copy_permuted(global float *B, global float *A) {
2     const uint id = get_global_id(0);
3     uint i = id & 0xffffff00;
4     uint j = (id + 2) & 0xff;
5     B[i + j] = A[i + j];
6 }
```

清单 3.57：执行针对一个 128 字节段的未对齐顺序内存访问模式的内核。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_200_0.png)

图 3.13：涉及两个内存事务的顺序访问。

虚线矩形标记了两个内存事务。请注意，此操作中有 8 个块被浪费。执行此类操作的内核可见于清单 3.58。该内核也将数组 A 复制到数组 B。复制项的索引的计算方式使得每个工作项复制偏移两个位置的索引上的元素。计算此索引的公式可见于本清单第 3 行。

```
1 kernel void copy_misaligned(global float *B, global float *A) {
2     const uint id = get_global_id(0);
3     uint i = (id + 2) % get_global_size(0);
4     B[i] = A[i];
5 }
```

清单 3.58：执行未对齐内存访问模式的内核。

## 步进内存访问

此处描述的最后一种内存访问类型称为步进内存访问模式。这种访问类型典型于矩阵乘法的情况，其中一个矩阵按行访问，另一个按列访问。这是每个工作项访问彼此之间相隔一定步长的内存单元的情况。生成步进复制情况的内核可见于清单 3.59。它将数组 A 复制到数组 B。该内核计算高度为 256 的网格大小以及填充整个工作大小的适当宽度。此操作可见于第 5...6 行。全局工作大小必须是 256 的倍数，此内核才能正常工作。下一操作是根据全局 ID 计算此网格中的 x 和 y 坐标。此操作可见于第 7...8 行。然后，在第 9 行，



```
kernel void copy_strided(global float *B, global float *A) {
    const uint id = get_global_id(0);
    const uint size = get_global_size(0);
    uint i, x, y;
    int w = size / 256;
    int h = size / w;
    x = id % w;
    y = id / w;
    y = id % w;
    i = y * h + x;
    B[i] = A[i];
}
```

清单 3.59：执行步进内存访问模式的内核。

索引基于交换的 x 和 y 计算得出。最后的操作是复制值。在第 10 行完成。

图 3.14 以图形方式展示了这种访问模式。图片展示了步长为 8 的这种访问。虚线矩形显示内存事务。共有 16 个工作项，每个访问一个内存字。该操作生成 16 个大小为 16 * 8 = 128 字的内存事务，尽管内核实例只使用了 16 个字。这种访问模式非常低效，因为每个工作项都会发出单独的内存事务。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_201_0.png)

图 3.14：步进复制操作。

请注意，这种模式非常常见——有许多算法以这种方式访问内存。克服这一困难的解决方案之一是使用本地内存作为缓存。该解决方案将很快介绍。

对于相对较旧的显卡——GeForce GTS 250——所展示的内核在一次测试运行中复制 16MiB 的时间如下：

- copy_coalesced: 2.4696 ms
- copy_permuted: 20.8035 ms
- copy_misaligned: 20.5666 ms
- copy_strided: 105.7796 ms

这些是由内部 OpenCL 性能分析函数测量的内核执行时间。请注意，合并复制是最快的。相同数据量的步进复制花费了大约 50 倍的时间。第一个复制操作利用了 1024 * 1024 * 16 * 4 * 2 ≈ 54.3GBps，这足够接近理论带宽

```
kernel void matrix_mul(global FLOAT_TYPE *C,
const global FLOAT_TYPE *A, const global FLOAT_TYPE *B,
int2 sizeA, int2 sizeB
) {
const int x = get_global_id(0); // column
const int y = get_global_id(1); // row
int k;
FLOAT_TYPE c = 0;
for (k = 0; k < sizeA.x; k++) {
c += A[y * sizeA.x + k] * B[k * sizeB.x + x];
}
C[y * sizeB.x + x] = c;
}
```

清单 3.60：矩阵乘法内核的初始版本——未优化。

带宽约为 70.4GBps。然而步进复制的性能约为 1.3GBps。这表明内存访问模式优化有多么重要。

## 注释

比较本小节中所展示内核性能的完整应用程序可在附带磁盘上获得。在不同硬件上，此示例获得的结果可能会有显著差异，因为内存访问是一个可以用多种不同方式解决的主题。

#### 3.3.7. 矩阵乘法——优化问题

步进内存访问出现的常见情况之一是矩阵乘法。这种情况是因为每个工作项按行访问一个操作数，按列访问另一个操作数。简单的矩阵乘法 C = A x B 内核在清单 3.60 中显示。此处作为提醒，因为矩阵乘法已经描述过。

在这种简单方法中，工作项按图 3.15 所示的方式读取数据。假设内存访问以 4 个字为块进行。该图显示了大小为 16 x 16 的方阵和工作组大小为 4 的假设内核执行。方程为 AxB。粗体矩形标记了坐标为 get_group_id(0) = 1 和 get_group_id(1) = 2 的工作组的位置。这是将要讨论的工作组。箭头显示了矩阵中工作项访问内存的顺序。箭头附近的小数字是内核中计数器 k 的连续值。两个矩阵都按行保存在内存中。连续的内存范围由虚线矩形标记。第十三个读取操作被标记。由 m 和 n 标记的灰色矩形标记了

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_203_0.png)

图 3.15：未优化矩阵乘法内核执行。

当工作组中的每个工作项达到 k = 13 时，从矩阵请求的数据。请注意，从矩阵 B 访问数据实现了合并内存访问模式。然而，访问矩阵 A 是步进的。

请注意，由灰色矩形标记的内存区域将被工作组中的每个工作项访问。将从这两个区域中取出每种单词组合。例如，局部 id 为 (0, 0) 的工作项将从两个区域中取出第一个元素（即编号为 13 的那些），而局部 id 为 (2, 3) 的工作项将从 m 矩形中取出第四个单词，从 n 矩形中取出第三个单词。点标记了将从 m 和 n 中访问其上标记为数字 13 的单元的工作项。

请注意，以下描述适用于 2011 年可用的硬件。未来，这种操作有可能在硬件级别得到优化。然而，它可能仍然比算法级别优化的版本慢，但不会像今天这样严重。

在第 k 步中，内核将对每个工作项执行一次加法和一次乘法。硬件很可能为每个工作项执行 1 次内存事务以访问 A 矩阵元素，以及每 4 个来自 B 的工作项一行执行 1 次内存事务。因此，总的内存事务数将是 4 · 4 + 4 · 4 = 20 次内存事务，尽管此步骤计算只需要 8 个字。对于标记的工作组，将是 16 · 20 = 320 个字。此步骤实际需要从全局内存获取的单词数只有 8 个。请注意，对于某些硬件，对一个内存块的多次访问将在一次事务中完成，因此只需 5 次事务——即 20 个字——但这仍然大约多 3 倍。

解决此问题的方法是使用过多的内存作为缓存，以保存当前计算阶段使用的矩阵片段。

请注意，最简单的方法是将两个矩阵都复制到本地内存，然后执行计算。然而，这通常是不可能的，因为本地内存太小。这种方法仅在矩阵不大于工作组大小时才有效。

```
cl::size_t<3> wgs =
matrix_mul.getWorkGroupInfo<CL_KERNEL_COMPILE_WORK_GROUP_SIZE>
(queue.getInfo<CL_QUEUE_DEVICE>());
cl::NDRange workgroup;
if (wgs[0] == 0) {
workgroup = cl::NullRange;
} else {
workgroup = cl::NDRange(wgs[0], wgs[1]);
}
}
```

清单 3.61：获取给定内核的工作组大小。C++ 示例。

### 迈向优化矩阵乘法的第一步

首先，请注意本示例中的工作组形成正方形。使用与工作组大小相同的本地内存矩阵会很好。将有 \( N = \frac{G}{W} \) 个阶段，其中 \( N \) 是阶段数，\( G \) 是全局大小——矩阵的大小——而 \( W \) 是本地大小。

以这种方式执行矩阵乘法的内核可以在清单 3.62 中看到。

标记为 (1) 的行负责设置内核属性。__attribute__ ((reqd_work_group_size(BLOCK_SIZE, BLOCK_SIZE, 1))) 表示该内核必须在给定大小的工作组中运行；这里是 BLOCK_SIZE×BLOCK_SIZE。在清单 3.61 中，有允许获取给定内核的本地工作组大小的 C++ 代码。

在 matrix_mul_lx 内核中，内核体内有一个本地内存缓冲区声明。它位于标记为 (2) 的行，并将用于存储从全局 A 矩阵获取的元素的临时本地矩阵。请注意，清单 3.60 中标记为 (4) 的行扩展为 (4)、(5)、(6) 和 (7) 行，并且计数器 \( k \) 现在在清单 3.62 所示的内核中以 BLOCK_SIZE 为步长递增。BLOCK_SIZE 是工作组的大小，也是本地内存矩阵的大小。

再次考虑坐标为 get_group_id(0) = 1 和 get_group_id(1) = 2 的工作组。这种情况在图 3.16 中描绘。它显示了 \( k = 12 \) 时的时刻。

理想情况下，应从全局内存进行 4 次内存读取以填充本地矩阵，然后在本地内存上进行操作。为了实现这一点，工作组中的工作项应相互协作。

灰色三角形标记了计数器 \( k \) 变化的位置（请参见 matrix_mul_lx 内核代码中标记为 (3) 的循环）。请注意，这将矩阵乘法分为多个阶段。变量 \( k \) 现在标记块的开始。

从全局内存到本地内存的复制在标记为 (5) 的行上执行。请注意，工作组中的每个工作项仅执行一次复制操作。索引的选择方式使得数据按行访问——\( l_y \) 和 \( l_x \) 都用于以合并的方式访问内存。





```
__attribute__((reqd_work_group_size(BLOCK_SIZE, BLOCK_SIZE, 1)))
void matrix_mul_llx(
global FLOAT_TYPE *c,
const global FLOAT_TYPE *A,
const global FLOAT_TYPE *B,
int2 a, int2 b
) // (2)
{
// (3)
__local FLOAT_TYPE IA [BLOCK_SIZE] [BLOCK_SIZE];
const int lx = get_local_id(0);
const int gx = get_group_id(0);
const int x = get_global_id(0); // column
const int ly = get_local_id(1);
const int gy = get_group_id(1); // row
const int y = get_global_id(1);
int k, d;
FLOAT_TYPE sum = 0;
// (3)
for (k = 0; k < a.x; k += BLOCK_SIZE) {
// (4)
barrier(CLK_LOCAL_MEM_FENCE); // crucial for correctness
// (5)
IA [lx] [ly] = A [a.x * (gy * BLOCK_SIZE + ly) + k + lx];
// (6)
barrier(CLK_LOCAL_MEM_FENCE); // crucial for correctness
// (7)
for (d = 0; d < BLOCK_SIZE; d++) {
sum += IA [d] [ly] * B [b.x * (k + d) + x]; // using local memory!
}
}
c [b.x * y + x] = sum;
}
```

## 列表 3.62：使用本地内存缓存 A 矩阵元素的矩阵乘法

在图 3.16 中，这一行的这一阶段由 (5) 标记。图中的本地内存缓冲区显示为 A 矩阵下方的一个正方形。

在这个版本的矩阵乘法中出现的一个非常重要的元素是屏障。必须使用内存同步来确保内存一致性。如果省略任何屏障，则乘法结果未定义。第一个屏障确保所有本地内存读取都已完成，因此一个工作项不会覆盖另一个工作项正在读取的内存。第二个屏障保证仅在写入完成后才会从本地内存进行读取。

当 A 矩阵的块片段被复制到本地内存时，则执行普通乘法操作——但这次使用本地内存缓冲区而不是全局内存。此步骤在图 3.16 中也由

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_206_0.png)

图 3.16：优化矩阵乘法内核的第一步示意图。

(7) 标记。在图中，它是针对 k = 12 和 d = 1 的。本地内存对合并访问和随机访问都很高效。

经过此优化后，从全局 A 矩阵传输的字节数将与计算所需的完全相同。剩下的唯一事情是优化从 B 矩阵的读取，因为多次访问全局内存仍可能会减慢计算速度。这与之前介绍的方法非常相似，因此不需要形象化的描述。使用本地内存优化对 A 和 B 矩阵访问的内核显示在列表 3.63 中。

## 矩阵乘法优化结果

源代码和实验可在附带磁盘上获得。为了展示此优化带来的可能性能提升，进行了简单的实验。本小节中介绍的内核在大小为 512 的矩阵上执行，在空闲计算机上使用 GeForce GTS 250 – 桌面显卡 – 运行一次的时间如下：

- matrix_mul: 0.028148 s
- matrix_mul_llx: 0.001601 s
- matrix_mul_ll1: 0.000643 s

相同的内核在主机 CPU 上运行呈现以下结果：

- matrix_mul: 0.023549 s
- matrix_mul_llx: 0.106567 s
- matrix_mul_ll1: 0.108546 s

```
kernel
__attribute__((reqd_work_group_size(BLOCK_SIZE, BLOCK_SIZE, 1)))
void matrix_mul_ll1(
global FLOAT_TYPE *c,
const global FLOAT_TYPE *A,
const global FLOAT_TYPE *B,
int2 a, int2 b
) {
local FLOAT_TYPE lB [BLOCK_SIZE] [BLOCK_SIZE];
local FLOAT_TYPE lA [BLOCK_SIZE] [BLOCK_SIZE];
const int lx = get_local_id(0);
const int gx = get_group_id(0);
const int x = get_global_id(0); // column
const int ly = get_local_id(1);
const int gy = get_group_id(1);
const int y = get_global_id(1); // row
int t, dt;
FLOAT_TYPE sum = 0;
for (t = 0; t < a.x; t += BLOCK_SIZE) {
lB [ly] [lx] = B [b.x * t + (ly + ly) + gx * BLOCK_SIZE + lx];
lA [lx] [ly] = A [a.x * (gy * BLOCK_SIZE + ly) + t + lx];
barrier(CLK_LOCAL_MEM_FENCE); // crucial for correctness
for (dt = 0; dt < BLOCK_SIZE; dt++) {
sum += lA [dt] [ly] * lB [dt] [lx]; // using local memory!
}
}
barrier(CLK_LOCAL_MEM_FENCE); // crucial for correctness
c [b.x * y + x] = sum;
}
```

列表 3.63：使用本地内存缓存 A 和 B 矩阵访问的优化矩阵乘法内核。

时间是使用 OpenCL 分析函数测量的。请记住，对 GPU 有利的内存优化不一定对 CPU 也有利。当然可以在 GPU 和 CPU 上运行相同的代码，但性能可能不同。

### 3.4. OpenCL 和 OpenGL

OpenGL 是生成计算机图形的开放标准。它提供了一个状态机，允许方便的图形操作。有关 OpenGL 的详细信息，请参阅 [18]。该标准的实现可在大多数现代平台上使用。很容易注意到 OpenGL 和 OpenCL 都可以在相同的硬件上运行。想象一下，当 OpenCL 计算结果必须显示在屏幕上时的情况。第一种方法是创建单独的 OpenCL 和 OpenGL 缓冲区，然后通过主机内存复制结果。这显然效率低下，因为使用系统总线复制数据。

OpenCL 通过第 3.1 节描述的扩展机制提供与 OpenGL 的缓冲区共享。位于显卡上的同一内存区域可以由同时使用 OpenCL 和 OpenGL 的应用程序使用。此处展示的示例实时显示一个简单的透镜效果。它需要支持 OpenGL 2.1 和 OpenCL 1.1 的设备。大多数现代显卡都能运行此示例。运行示例的屏幕截图如图 3.17 所示。请注意，要计算此效果，每帧都要处理整个图片。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_208_0.png)

图 3.17：示例程序输出

该示例使用两个缓冲区；通常的 OpenCL 缓冲区用于存储图片数据，OpenGL 像素缓冲区用于目标纹理。第二个缓冲区允许这两种技术进行协作。

该示例不提供完整的错误检查，尤其是在 C 版本中，这是出于简单性要求。读者可以轻松以类似第 2.7 节中描述的方式添加此类功能。

该示例已在 Windows 和 Linux 上进行了测试，但也应该可以通过一些小更改在 MacOS X 上运行。

#### 3.4.1. 使用的扩展

为了使用 OpenCL-OpenGL 内存缓冲区共享，驱动程序应支持以下扩展和函数：

- OpenCL 必须支持 cl_khr_gl_sharing 扩展。这是标准扩展之一，因此无需使用 clGetExtensionFunctionAddress。应用程序的责任是检查给定设备是否可用该扩展。

```
#if defined(__MACOSX__)
#include <OpenGL/gl.h>
#include <OpenGL/glu.h>
#else
#include <GL/gl.h>
#include <GL/glu.h>
#endif
```

列表 3.64：OpenGL 头文件。此代码对 C 和 C++ 示例均有效。

- OpenGL 必须是 2.1 版或更高版本。这是因为使用了 glGenBuffers、glBindBuffer、glBufferData 和 glDeleteBuffers 函数（定义在 OpenGL 标准版本 1.5 中）以及来自版本 2.1 的宏定义。

请注意，几乎每台现代个人计算机都支持以下技术，因此本节介绍的功能可以广泛应用于消费市场——例如，在游戏和人机交互领域。

#### 3.4.2. 库

为了使代码尽可能可移植，该示例使用第三方库——简单直接媒体层。该库可免费用于 Windows、Linux 和 MacOS X 等多种平台。在该领域使用它的动力是简化初始化代码的需求，以便读者可以专注于 OpenCL–OpenGL 协作问题。SDL 库根据 GNU LGPL 许可证提供，并且足够成熟，已在许多商业应用程序 [19] 中使用。

在示例中，SDL 库用于初始化 OpenGL 上下文和获取 OpenGL 1.4 函数地址。请注意，只有核心 OpenGL 1.1 函数在编译期间始终可以链接。

#### 3.4.3. 头文件

应用程序必须包含 SDL、OpenGL 和 OpenCL 头文件。列表 3.64 显示了包含 OpenGL 头文件的常用方法。

下一组重要的头文件是针对 SDL 的。列表 3.65 显示了其中一种方法。请注意，也可以使用系统 API 创建 OpenGL 上下文和窗口，但这会使示例过于复杂。SDL.h 包含核心 SDL API，而 SDL_opengl.h 基本上允许 SDL 使用 OpenGL。SDL 库不是本书的主题，因此不会详细描述。有关更多信息，请参见 [19]。

为了正确创建 OpenGL 上下文，应用程序必须获取一些关于 OpenGL 的系统特定信息。为此，必须包含 glx.h 或 wgl.h。第一个定义了 Linux 特定的 API，第二个用于 Windows API。要在 MacOS X 上使用示例，必须包含 CGLCurrent.h





#include <SDL/SDL.h>
#include <SDL/SDL_opengl.h>

清单 3.65: SDL 头文件

```
#ifndef _MIN32
#include <GL/glx.h>
#else
#include <wingdi.h>
#endif
```

清单 3.66: 允许 OpenGL 上下文管理的特定于系统的头文件

```
#if defined(__APPLE__) || defined(__MACOSX)
#include <OpenCL/opencl.h>
#else
#include <CL/opencl.h>
#endif
```

清单 3.67: C 编程语言的 OpenCL 头文件

```
#define __CL_ENABLE_EXCEPTIONS 1
#if defined(__APPLE__) || defined(__MACOSX)
#include <OpenCL/cl.hpp>
#else
#include <CL/cl.hpp>
#endif
```

清单 3.68: C++ 编程语言的 OpenCL 头文件

和 CGLTypes.h。有关进一步阅读，请参阅 CGL 文档 [20]。此包含块可见于清单 3.66。

最后但同样重要的是，OpenCL 头文件。它在前面的章节中已经描述过，但其重要性足以在此再次介绍。清单 3.67 和 3.68 分别展示了针对 C 和 C++ 的 OpenCL API 定义的包含情况。

C++ 示例使用官方 C++ OpenCL API 封装器。这允许非常方便地使用 OpenCL。请注意预处理器定义 __CL_ENABLE_EXCEPTIONS。该宏定义异常可以被抛出，而不是传统的 C 风格错误处理。

#### 3.4.4. 常见操作

示例应用程序，以及许多使用此处所介绍技术的真实世界示例，将遵循以下步骤：

```
int initSDL(int width, int height) {
SDL_Init(SDL_INIT_VIDEO);
SDL_GL_SetAttribute(SDL_GL_DOUBLEBUFFER, 1);
screen = SDL_SetVideoMode(width, height, 0, SDL_OPENGL);
glGenBuffers = (PFNGLGENBUFFERSPROC)SDL_GL_GetProcAddress("glGenBuffers");
glBindBuffer = (PFNGLBINDBUFFERPROC)SDL_GL_GetProcAddress("glBindBuffer");
glBufferData = (PFNGLBUFFERDATAPROC)SDL_GL_GetProcAddress("glBufferData");
glDeleteBuffers = (PFNGLDELETEBUFFERSPROC)SDL_GL_GetProcAddress("glDeleteBuffers");
return 0;
}
```

清单 3.69: 使用 SDL 初始化 OpenGL 窗口和库函数。适用于 C 和 C++ 编程语言的代码

- 初始化 OpenGL 窗口和上下文。在示例中，这是使用 SDL 完成的。
- 获取 OpenGL 1.1 以上版本的 OpenGL 函数。这可以使用其他库或特定于系统的 API 调用来完成，但在示例中是使用 SDL 完成的。
- 初始化 OpenGL 变量，这些变量驱动屏幕上对象的显示方式。
- 初始化 OpenCL。这必须在创建 OpenGL 上下文后完成。
- 创建 OpenGL 纹理。
- 创建可与 OpenCL 共享的 OpenGL 像素缓冲区对象。
- 计算。
- 清理。

这些步骤的顺序很重要，尤其是 OpenCL 上下文的初始化。必须在创建 OpenGL 上下文后完成。由于 OpenCL 上下文的创建方式，逆序是不可能的。

#### 3.4.5. OpenGL 初始化

### SDL_Init

int SDL_Init ( Uint32 flags );
SDL_Init 函数初始化简单直接媒体层（Simple DirectMedia Library）以及由 Flags 指定的子系统。

### SDL_GL_SetAttribute

int SDL_GL_SetAttribute ( SDL_GLattr attr, int value );
设置特殊的 SDL/OpenGL 属性。

### SDL_SetVideoMode

SDL_Surface* SDL_SetVideoMode ( int width, int height, int bitsperpixel, Uint32 flags );
使用指定的宽度、高度和每像素位数设置视频模式。

### SDL_GL_GetProcAddress

void * SDL_GL_GetProcAddress ( const char* proc );
此 SDL 函数返回 GL 函数 proc 的地址，如果未找到该函数，则返回 NULL。

```
PFNGLGENBUFFERSPROC glGenBuffers;
PFNGLBINDBUFFERPROC glBindBuffer;
PFNGLBUFFERDATAPROC glBufferData;
PFNGLDELETEBUFFERSPROC glDeleteBuffers;
```

清单 3.70: 动态加载的 OpenGL 库函数声明

示例中的窗口是使用 SDL 库创建的。该库允许简单创建包含 OpenGL 上下文的窗口。C 和 C++ 编程语言的代码可见于清单 3.69。第一步是使用函数 SDL_Init 初始化 SDL。然后使用 SDL_GL_SetAttribute 设置库参数 SDL_GL_DOUBLEBUFFER，以指示 SDL OpenGL 将使用双缓冲——这是为了使动画更流畅。实际的窗口创建由函数 SDL_SetVideoMode 完成。该函数创建带有 OpenGL 上下文的窗口并设置其参数。参数 SDL_OPENGL 告诉 SDL，创建的窗口还需要包含 OpenGL。在 SDL_SetVideoMode 之后，OpenGL 即可使用。所有特定于系统的操作都已完成。

下一步是获取在版本 1.1 之后添加到标准中的 OpenGL 库函数的地址。在某些系统（如 Linux）上可以省略此步骤。允许获取 OpenGL 函数地址的 SDL 函数称为 SDL_GL_GetProcAddress，可见于清单 3.69。这些 OpenGL 函数声明可见于清单 3.70。此代码适用于 C 和 C++，应位于应用程序包含块之后的开头。请注意，这些操作在 Windows、Linux 或 MacOS X 上分别可以使用 GDI、GLX 或 CGL 来执行。

### glGenBuffers

void glGenBuffers ( GLsizei n, GLuint *buffers );
生成缓冲区对象名称

### glBindBuffer

void glBindBuffer ( GLenum target, GLuint buffer );
将命名的缓冲区对象绑定到目标。

### glBufferData

void glBufferData ( GLenum target, GLsizeiptr size, const GLvoid *data, GLenum usage );
此函数创建并初始化缓冲区对象的数据存储。

### glDeleteBuffers

void glDeleteBuffers ( GLsizei n, const GLuint *buffers );
此函数删除命名的缓冲区对象。

```
1 int initOpenGL(int width, int height) {
2 glEnable(GL_TEXTURE_2D);
3 glClearColor(0.0f, 0.0f, 0.0f, 0.0f);
4 glViewport(0, 0, width, height);
5 glMatrixMode(GL_PROJECTION);
6 glLoadIdentity();
7 glOrtho(0.0f, width, height, 0.0f, -1.0f, 1.0f);
8 glMatrixMode(GL_MODELVIEW);
9 glLoadIdentity();
10 return 0;
11 }
```

清单 3.71: 配置 OpenGL 窗口比例和透视。此源代码同时存在于示例的 C 和 C++ 版本中

### OpenGL 显示配置

使用 OpenGL 的应用程序中另一个常见阶段是配置 OpenGL 特性——初始状态。示例以清单 3.71 所示的方式初始化 OpenGL。此清单对 C 和 C++ 版本的应用程序是相同的。这是因为 OpenGL 基本上是 C API。

第一条命令启用纹理。OpenGL 的默认行为是跳过纹理阶段，因此在此应用程序中必须将其打开。函数 glEnable 用于启用 OpenGL 的选定特性。下一条命令 – glClearColor – 设置用于清除 OpenGL 窗口的颜色。函数 glViewport 设置 OpenGL 用于绘制的帧的边界。此帧位于窗口内。

OpenGL 支持透视视图和正交视图。对于示例，选择了正交视图。这是通过使用函数 glOrtho 并将投影矩阵和模型视图矩阵设置为单位矩阵来完成的。当前变换矩阵由函数 glMatrixMode 选择，然后函数 glLoadIdentity 将此矩阵设置为单位矩阵。

### glClearColor

void glClearColor ( GLclampf red, GLclampf green, GLclampf blue, GLclampf alpha );
此函数指定颜色缓冲区的清除值。

### glViewport

void glViewport ( GLint x, GLint y, GLsizei width, GLsizei height );
此函数设置视口。

### glOrtho

void glOrtho ( GLdouble left, GLdouble right, GLdouble bottom,
GLdouble top, GLdouble nearVal, GLdouble farVal );
此函数将当前矩阵与正交矩阵相乘。

### glMatrixMode

void glMatrixMode ( GLenum mode );
此函数指定哪个矩阵是当前矩阵。

### glLoadIdentity

void glLoadIdentity ( void );
此函数将当前矩阵替换为单位矩阵。

#### 3.4.6. OpenCL 初始化

大部分 OpenCL 初始化以与前面章节和部分中所介绍的相同方式完成。主要区别在于上下文创建。

### OpenCL 上下文创建

为了启用 OpenCL 和 OpenGL 的协作，OpenCL 上下文必须以特殊方式初始化。这是因为 OpenCL 必须“知道”与哪个 OpenGL 上下文协作。

创建 OpenCL 上下文的函数可见于清单 3.72 和 3.73，分别适用于 C 和 C++。此上下文创建方法与第 2.5 节中介绍的方法之间的主要区别在于 cl_context_properties 的设置方式。通常的方式是仅包含有关平台的信息。这里还包括 OpenGL 上下文和显示的句柄。请注意，这是在条件编译块中完成的。这是因为 OpenGL 上下文以特定于系统的方式管理。在 Linux 上，使用 GLX 设置 OpenGL 上下文，而在 Windows 上则由 GDI 函数完成。

在 C++ 版本中，还会检查设备上 cl_khr_gl_sharing 的存在情况。此函数可见于清单 3.74。

两个函数都搜索参数中给定类型的设备。这些检查会检查每个平台；如果选定类型的设备可用，则将其选中放入上下文。请注意，这仅对支持 OpenGL 的设备才能正常工作，因此可能无法在 CPU 或 ACCELERATOR 设备上工作。在这种情况下，唯一合理的设备类型是 CL_DEVICE_TYPE_GPU。它可能也适用于 CL_DEVICE_TYPE_ALL 和 CL_DEVICE_TYPE_DEFAULT。

### OpenCL 对象初始化

设置上下文、程序、命令队列和内核的示例函数可见于清单 3.75 和 3.76，分别适用于 C 和 C++。





```
cl_context contextFromTypeEGL(cl_device_type devtype) {
  int i;
  cl_context context = NULL;
  cl_platform_id *platforms;
  cl_device_id devices[1];
  cl_context_properties cps[7];
  cl_uint devices_n, nplatforms_n;
  clGetPlatformIDs(0, NULL, &platforms_n);
  platforms = (cl_platform_id *)malloc(sizeof(cl_platform_id) * (platforms_n + 1));
  clGetPlatformIDs(platforms_n, platforms, &platforms_n);
  for (i = 0; i < platforms_n; i++) {
    clGetDeviceIDs(platforms[i], devtype, 0, NULL, &devices_n);
    if (devices_n > 0) {
      clGetDeviceIDs(platforms[i], devtype, 1, devices, NULL);
#ifdef WIN32
      cps[0] = CL_GL_CONTEXT_KHR;
      cps[1] = (cl_context_properties)wglGetCurrentContext();
      cps[2] = CL_WGL_HDC_KHR;
      cps[3] = (cl_context_properties)wglGetCurrentDC();
      cps[4] = CL_CONTEXT_PLATFORM;
      cps[5] = (cl_context_properties)platforms[i];
#else
      cps[0] = CL_GL_CONTEXT_KHR;
      cps[1] = (cl_context_properties)wglGetCurrentContext();
      cps[2] = CL_WGL_HDC_KHR;
      cps[3] = (cl_context_properties)wglGetCurrentDC();
      cps[4] = CL_CONTEXT_PLATFORM;
      cps[5] = (cl_context_properties)platforms[i];
#endif
      cps[6] = 0;
      context = clCreateContext(cps, 1, &devices[0], NULL, NULL, NULL);
      break;
    }
  }
  free(platforms);
  return context;
}
```

清单 3.72: 可与 OpenGL 上下文共享数据的 OpenCL 上下文初始化。C 编程语言示例

两段代码执行相同的操作。首先，调用函数 contextFromTypeEGL。该函数在前一小节中已描述。接下来，使用函数 createProgramBin 初始化 OpenCL 程序。该函数是在前面章节中介绍的。程序加载方法在 2.12.3 节中有所描述。命令队列也以通常方式初始化。它是一个标准的按序命令队列。生成镜头效果的内核存储在名为 lensEffectKernel 的内核对象中。

读者可能会注意到，普通 OpenCL 设置与这里介绍的初始化之间的差异非常小。

```
cl::Context contextFromTypeGL(cl_device_type devtype) {
  std::vector<cl::Device> devices;
  std::vector<cl::Device> device;
  std::vector<cl::Platform> platforms;
  cl::Platform::get(&platforms);

  for (size_t i = 0; i < platforms.size(); i++) {
    try {
      platforms[i].getDevices(devtype, &devices);
      if (devices.size() > 0) {
        for (size_t j = 0; j < devices.size(); j++) {
          if (checkExtension(devices[j], "cl_khr_gl_sharing")) {
#if defined(linux)
            cl_context_properties cps[] = {
              CL_GL_CONTEXT_KHR, (cl_context_properties)glXGetCurrentContext(),
              CL_GL_DISPLAY_KHR, (cl_context_properties)glXGetCurrentDisplay(),
              CL_CONTEXT_PLATFORM, (cl_context_properties)(platforms[i])(),
              0
            };
#else
            cl_context_properties cps[] = {
              CL_GL_CONTEXT_KHR, (cl_context_properties)wglGetCurrentContext(),
              CL_WGL_HDC_KHR, (cl_context_properties)wglGetCurrentDC(),
              CL_CONTEXT_PLATFORM, (cl_context_properties)(platforms[i])(),
              0
            };
#endif

            device.push_back(devices[j]);
            return cl::Context(device, cps, NULL, NULL);
          }
        }
      }
    } catch (cl::Error e) { // this is thrown in case of 0 devices of specified type
      // nothing to be done here
    }
  }
  throw cl::Error(-1, "No such device");
}
```

清单 3.73: 可与 OpenGL 上下文共享数据的 OpenCL 上下文初始化。C++ 编程语言示例

#### 3.4.7. 为 OpenGL 和 OpenCL 创建缓冲区

OpenGL 包含一种称为像素缓冲区对象（PBO）的对象类型。这种对象是 OpenGL 中可用的缓冲区类型之一。它可以存储关于点的信息——例如，图像。这些对象与用于存储顶点信息的顶点缓冲区对象非常相似。

处理 PBO 的函数是在 OpenGL 1.4 中引入的，示例中使用的函数和定义来自 2.1 版本，该版本在大多数现代图形硬件上受支持。PBO 可以轻松用作纹理源。

如果创建的 OpenCL 上下文绑定到 OpenGL 上下文，则

```
int checkExtension(cl::Device d, const char *ext) {
  std::string extensions = d.getInfo<CL_DEVICE_EXTENSIONS>();
  std::istringstream iss(extensions);
  while (iss) {
    std::string extname;
    iss >> extname;
    if (extname.compare(ext) == 0) {
      return 1;
    }
  }
  return 0;
}
```

清单 3.74: 检查给定设备上是否存在扩展的简单方法。C++ 代码

```
int initOpenCL() {
  cl_int r;
  context = contextFromTypeGL(CL_DEVICE_TYPE_GPU);
  if (context == NULL)
    errorCheck(CL_INVALID_ARG_VALUE, "Could not create context");
  listDevicesInContext(context);
  program = createProgramBin(context, "kernel/oclgl.cl", NULL);
  if (program == NULL)
    errorCheck(CL_INVALID_ARG_VALUE, "Could not create program");
  cl_device_id devices[1];
  clGetContextInfo(context, CL_CONTEXT_DEVICES,
                   sizeof(cl_context_info), devices, NULL);
  queue = clCreateCommandQueue(context, devices[0], 0, &r);
  errorCheck(r, "Could not create command queue");
  lensEffectKernel = clCreateKernel(program, "lensEffect", &r);
  errorCheck(r, "Could not create kernel");
  return 0;
}
```

清单 3.75: OpenCL 对象初始化 – C 示例

```
void initOpenCL() {
  context = contextFromTypeGL(CL_DEVICE_TYPE_GPU);
  listDevicesInContext(context);
  program = createProgramBin(context, "kernel/oclgl.cl");
  queue = cl::CommandQueue(context, context.getInfo<CL_CONTEXT_DEVICES>()[0], 0);
  lensEffectKernel = cl::Kernel(program, "lensEffect");
}
```

清单 3.76: OpenCL 对象初始化 – C++ 示例

```
typedef struct TextureBufferShared {
  int width, height;
  GLuint gl_texture_id;
  GLuint gl_buffer_id;
  cl_mem cl_tex_buffer;
} TextureBufferShared;

cl_mem inputPicture;
TextureBufferShared myTexture;
```

清单 3.77: 用于存储纹理和缓冲区的全局变量和类型。C 源代码

```
typedef struct TextureBufferShared {
  int width, height;
  GLuint gl_texture_id;
  GLuint gl_buffer_id;
  cl::Memory cl_tex_buffer;
} TextureBufferShared;

cl::Buffer inputPicture;
TextureBufferShared myTexture;
```

清单 3.78: 用于存储纹理和缓冲区的全局变量和类型。C++ 源代码

PBO 可以与 OpenCL 全局内存共享同一内存区域。这允许 OpenCL 程序使用 PBO。

要将 PBO 显示为纹理，必须创建相同大小的纹理。在显示此类纹理之前，必须指示 OpenGL 将 PBO 绑定为纹理的像素源。

总结：OpenGL 与 OpenCL 完全协作所需的对象如下：

- 像素缓冲区对象 - 对 OpenGL 可见并将存储图像数据的缓冲区。
- OpenGL 纹理 - 该对象由 OpenGL 直接使用，其源可以绑定到 PBO。
- OpenCL 缓冲区 – 以特殊方式创建，以便它将使用与 PBO 相同的内存区域。

出于方便，可以将这三个对象分组，示例中也是如此。这些三个对象的全局变量和分组类型在清单 3.77 和 3.78 中分别为 C 和 C++ 进行了介绍。

这些示例部分定义了 TextureBufferShared 类型，用于分组纹理、PBO 和 OpenCL 内存对象。myTexture 中定义的对象将用作镜头效果滤镜的输出。在这些清单中，还定义了

```
void createPixelBufferObject(GLuint* pbo, int width, int height) {
  glGenBuffers(1, pbo);
  glBindBuffer(GL_ARRAY_BUFFER, *pbo);
  glBufferData(GL_ARRAY_BUFFER, sizeof(GLubyte) * width * height * 4, NULL,
               GL_DYNAMIC_DRAW);
  glBindBuffer(GL_ARRAY_BUFFER, 0);
}
```

清单 3.79: 创建像素缓冲区对象

OpenCL 内存缓冲区 inputPicture。此缓冲区用于存储原始、未更改的图片，该图片将用于镜头效果。

### 像素缓冲区对象的初始化

PBO 初始化在清单 3.79 中介绍。此代码对示例的 C 和 C++ 版本均有效。

PBO 创建类似于 OpenGL 纹理对象的创建。步骤如下：

- 生成一个缓冲区。函数 glGenBuffers 也可以生成多个缓冲区，但对于此演示来说，这不是必需的。
- 选择新创建的缓冲区。这是使用带有参数 GL_ARRAY_BUFFER 的函数 glBindBuffer 完成的，该参数将缓冲区绑定到 OpenGL 数组缓冲区，以便可以使用和配置它。
- 使用函数 glBufferData 创建并初始化所选缓冲区对象的数据存储。
- 解绑缓冲区。这是通过函数 glBindBuffer 完成的，缓冲区编号等于 0。

请注意，这是一系列命令。这是因为 OpenGL 是描述状态机的标准，因此某些操作必须以这种方式完成。

### OpenGL 纹理的初始化

另一个重要元素是 OpenGL 纹理对象，或简称为纹理。这是一个存储图像数据的对象，该数据可以映射到 3D 和 2D 图形。在示例中，此纹理映射到填充整个应用程序窗口的正方形。

效果结果通过此纹理显示。生成纹理的函数可以在清单 3.80 中看到。这对示例的 C 和 C++ 版本均有效。此函数首先为 OpenGL 创建一个纹理对象。这是通过使用 API 函数 glGenTextures 完成的。下一步类似于 PBO 创建中的步骤 – 使用函数 glBindTexture 将纹理绑定到当前 2D 纹理对象。下一步是使用函数 glPixelStorei 设置纹理对齐。这是将应用于行的值。默认值为 4，意味着每行的长度都可被 4 整除。在示例中，对齐设置为 1，因此纹理的大小将始终是



```c
void createTextureObject(GLuint *texture, int w, int h) {
    glGenTextures(1, texture);
    glBindTexture(GL_TEXTURE_2D, *texture);
    glPixelStorei(GL_UNPACK_ALIGNMENT, 1);
    glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER, GL_LINEAR);
    glTexImage2D(GL_TEXTURE_2D, 0, GL_RGBA8, w, h, 0, GL_RGBA, GL_UNSIGNED_BYTE,
        NULL);
}
```

### 清单 3.80：创建 OpenGL 纹理对象及其设置

与像素数量相同。事实上，对于此示例，默认对齐方式也能很好地工作，因为图像大小为 512 x 512，即可被 4 整除。

```c
void glGenTextures ( GLsizei n, GLuint *textures );
```

此函数生成纹理名称。

```c
void glBindTexture(GLenum target, GLuint texture );
```

此函数将命名纹理绑定到纹理目标。

```c
void glPixelStorei ( GLenum pname, GLint param );
```

此函数设置像素存储模式。

```c
void glTexParameteri ( GLenum target, GLenum pname, GLint param );
```

此函数设置纹理参数。

函数 glTexParameteri 配置与数据物理存储无关的纹理选项。必须设置纹理过滤器才能正确显示纹理。这是因为 OpenGL 规范 [21]。此过滤器负责纹理像素的插值。GL_LINEAR 表示过滤器将进行线性插值。另一个选项是 GL_NEAREST，它将仅选择最近的像素值。还有用于 mipmap 纹理的选项，但这不是当前讨论的主题。

最后一步是为纹理创建存储空间。这是使用函数 glTexParameteri 完成的。此函数为纹理分配内存并设置存储方法。GL_RGBA8 表示纹理将作为红色、绿色、

```c
TextureBufferShared prepareSharedTexture(int w, int h) {
    cl_int r;
    TextureBufferShared t;
    t.width = w;
    t.height = h;
    // generate texture
    createPixelBufferObject(&t.gl_buffer_id, w, h);
    // create texture
    createTextureObject(&t.gl_texture_id, w, h);
   // create OpenCL texture object that shares memory with OpenGL PBO
   t.cl_tex_buffer = clCreateFromGLBuffer(context,
              CL_MEM_READ_WRITE, t.gl_buffer_id, &r);
   errorCheck(r, "Could not create memory object from GL object");
   return t;
}
```

### 清单 3.81：PBO、OpenGL 纹理和 OpenCL 缓冲区的准备 – C 代码

```cpp
TextureBufferShared prepareSharedTexture(int w, int h) {
    TextureBufferShared t;
    t.width = w;
    t.height = h;
    // create shared buffer
    createPixelBufferObject(&t.gl_buffer_id, w, h);
    // create texture
    createTextureObject(&t.gl_texture_id, w, h);
   // create OpenCL buffer that shares data with PBO
   t.cl_tex_buffer = cl::BufferGL(context, CL_MEM_READ_WRITE, t.gl_buffer_id);
   return t;
}
```

### 清单 3.82：PBO、OpenGL 纹理和 OpenCL 缓冲区的准备 – C++ 代码

蓝色和 alpha 值。每个颜色值的大小为 8 位，因此一个像素将为 4 字节。GL_UNSIGNED_BYTE 使纹理数据作为无符号字节存储。请注意，纹理的类型和大小与函数 createPixelBufferObject 创建的 PBO 兼容。

## 绑定缓冲区

创建 PBO、纹理和 OpenCL 缓冲区的函数可以在 C 和 C++ 的清单 3.81 和 3.82 中看到。

此函数使用先前描述的函数来创建 PBO 和纹理。

此片段中使用的最重要命令分别为 C 和 C++ 的 clCreateFromGLBuffer 和 cl::BufferGL。cl::BufferGL 实际上是使用 OpenGL PBO 的 OpenCL 缓冲区对象的构造函数。此构造函数获取 OpenCL 上下文和 PBO 对象标识符，以生成使用 OpenGL 内存的 cl::BufferGL 对象。函数 clCreateFromGLBuffer 提供相同的功能。此函数也获取 OpenCL 上下文和 PBO，以生成使用 PBO 内存的 cl_mem 缓冲区。请注意，在创建与 PBO 共享内存的 OpenCL 缓冲区对象后，内存由 OpenGL 系统拥有，因此 OpenCL 暂时无法使用它。解决方案将在以下小节中介绍。

## 主初始化函数

示例中使用的完整初始化函数可以在 C 和 C++ 的清单 3.83 和 3.84 中看到。此函数汇集了先前小节中显示的片段初始化函数，并还将图片从磁盘加载到 OpenCL 缓冲区。请注意初始化顺序：

- 将保存 OpenGL 上下文的 SDL 窗口的初始化以及上下文本身的初始化。
- 接下来 – OpenGL 功能的初始化。这是可能的，因为 OpenGL 窗口和上下文已准备就绪。
- 完成这些步骤后，是时候初始化 OpenCL 了。实际上，这可以在 OpenGL 上下文创建后立即完成。
- OpenGL 和 OpenCL 对象的初始化。这是最后完成的，因为它依赖于所有先前的步骤。

在这些代码中，图像从名为 picture.raw 的文件加载，该文件与示例一起位于附带磁盘上。

#### 3.4.8. 内核

本示例中的内核用于处理图像以产生镜头效果。在每个帧中，整个图像都会被处理。镜头效果的算法非常简单。普通 CPU 可能可以实时计算它，但这只是一个示例。

示例中使用的内核显示在清单 3.87 中。此内核使用清单 3.85 和 3.86 中显示的其他函数。使用辅助函数是为了简化和澄清代码。getpixel 返回给定坐标处的像素值。函数 setpixel 设置给定坐标处的像素值

```c
void init() {
    cl_init;
    // the initialization order is important
    initSDL(WIDTH, HEIGHT);
    initOpenGL(WIDTH, HEIGHT);
    initOpenCL();

    myTexture = prepareSharedTexture(WIDTH, HEIGHT);
    size_t size = WIDTH * HEIGHT * 4;
    cl_uchar *bin_data = (cl_uchar *)malloc(size);
    FILE *f = fopen("picture.raw", "rb");
    if (f == NULL) {
        r = fread(bin_data, 1, size, f);
        inputPicture = clCreateBuffer(context,
            CL_MEM_READ_WRITE | CL_MEM_COPY_HOST_PTR, size, bin_data, &r);
        errorCheck(r, "Could not create OpenCL buffer");
        free(bin_data);
    } else {
        printf("Could not open picture.raw\n");
        exit(-1);
    }
}
```

### 清单 3.83：将整个初始化代码汇集在一处的函数 – C 编程语言

```cpp
void init() {
    // the initialization order is important
    initSDL(WIDTH, HEIGHT);
    initOpenGL(WIDTH, HEIGHT);
    initOpenCL();

    myTexture = prepareSharedTexture(WIDTH, HEIGHT);
    std::ifstream imageFile("picture.raw", std::ios::in | std::ios::binary);
    if (imageFile.is_open()) {
        size_t size = WIDTH * HEIGHT * 4;
        cl_uchar *bin_data = new cl_uchar[size];
        imageFile.read((char *)bin_data, size);
        imageFile.close();
        inputPicture = cl::Buffer(context,
            CL_MEM_READ_WRITE | CL_MEM_COPY_HOST_PTR, size, bin_data);
        delete bin_data;
    } else {
        throw cl::Error(-999, "Raw picture file not available");
    }
}
```

### 清单 3.84：将整个初始化代码汇集在一处的函数 – C++ 编程语言

```c
uchar4 getpixel(global uchar4 *data, int w, int h, int x, int y) {
if (x >= w) x = w - 1;
if (y >= h) y = h - 1;
if (x < 0) x = 0;
if (y < 0) y = 0;
return data [y * w + x];
}
```

### 清单 3.85：OpenCL 程序函数 getpixel

```c
void setpixel(global uchar4 *data, int w, int h, int x, int y, uchar4 color) {
if ((x >= w) || (y >= h) || (x < 0) || (y < 0)) return;
data [y * w + x] = color;
}
```

### 清单 3.86：OpenCL 程序函数 setpixel

给定坐标。两个函数都会检查请求的像素是否在图像大小范围内。如果不是，则 getpixel 返回图像中最接近的像素，而 setpixel 直接返回。

清单 3.87 中显示的内核接受以下参数：

- input_buffer – 镜头效果的图像源。
- buffer – 输出缓冲区。结果将写入此缓冲区。在示例中，这指向将显示在屏幕上的纹理数据。
- width – 图像的宽度。
- height – 图像的高度。
- mouse_x – 效果中心的 x 坐标；它等于鼠标 x 坐标。
- mouse_y – 效果中心的 y 坐标；它等于鼠标 y 坐标。

内核使用 OpenCL C 中可用的向量类型。每个内核实例仅计算输出的一个像素。请注意，内核参数与先前章节中介绍的参数没有不同。从内核的角度来看，全局内存只是全局内存。它不区分视频内存或任何其他类型的内存。这允许无缝调整现有内核以用于图形。

## 算法

镜头效果背后的想法是“推回”更靠近效果中心的像素。离中心越远，推回的程度越大。图 3.18 展示了这一想法。

在图 3.18 中，l 是效果中心（鼠标位置）与当前像素之间的距离。请回顾清单 3.87 中的内核。当前



### 清单 3.87: 生成镜头效果的 OpenCL 内核

```c
kernel void lensEffect(global uchar4 *inputbuffer, global uchar4 *buffer,
               int width, int height, int mouse_x,
               int mouse_y) {
    float l, w;
    float2 delta, src_p, dst_p, mouse_p;
    uchar4 color;
    int2 global_id = { get_global_id(0), get_global_id(1) };
    // conversion int -> float
    dst_p.x = global_id.x;
    dst_p.y = global_id.y;
    mouse_p.x = mouse_x;
    mouse_p.y = mouse_y;
    delta = mouse_p - dst_p;
    l = length(delta);
    if (l < EFFECTSIZE) {
        w = EFFECTSIZE - l;
        src_p = mouse_p - delta * 0.3 * pow(EFFECTSIZE / w, 0.1);
    } else {
        src_p = dst_p;
    }
    // getting the appropriate pixel from input and copy it's value to output
    color = getpixel(inputbuffer, width, height, (int)src_p.x, (int)src_p.y);
    setpixel(buffer, width, height, global_id.x, global_id.y, color);
}
```

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_225_0.png)

### 图 3.18: 内核用于生成镜头效果的方法的图形描述

像素位于等于全局 ID 的坐标处，因此每个内核实例计算其自身坐标处的像素。镜头效果的中心称为 mouse_p，目标像素坐标称为 dst_p。必须计算的值是 src_p。请注意，在距离中心一定距离处，效果不存在。

为了正确计算 src_p，内核必须首先获取效果中心与自身坐标（dst_p）之间的距离。示例中从 mouse_p（中心）指向 dst_p 的向量称为 delta，并使用 OpenCL 向量替换进行计算。长度使用作用于向量的内置 OpenCL C 函数 length 进行计算。delta 的长度存储在 l 中。

方程 3.8 用于计算源像素位置。设 R 等于镜头半径；在内核中它称为 EFFECTSIZE。

C1 = 0.3 (3.5)
C2 = 10 (3.6)
w = R - l (3.7)
src_p = mouse_p - C1 * delta * sqrt(R/w) (3.8)

请注意，此方程仅在效果半径（R）内计算。方程的主要元素通过替换 mouse_p - C1 * delta 实现。这允许放大图像的一部分：放大因子是 C1。此处该因子小于 1，因此它会放大图像；如果大于 1，效果将相反——发散透镜。sqrt(R/w) 控制效果的“平坦度”。如果省略它，透镜将只是以相同的大小放大图像，在每个点上都一样。根的次数（C2）越小，效果越像透过水晶球观察；越大，效果就越“平坦”。

#### 3.4.9. 生成效果

```
cl_int clEnqueueAcquireGLObjects ( cl_command_queue command_queue,
cl_uint num_objects, const cl_mem *mem_objects, cl_uint
num_events_in_wait_list, const cl_event *event_wait_list,
cl_event *event );
```

获取从 OpenGL 对象创建的 OpenCL 内存对象。

```
cl_int cl::CommandQueue::enqueueAcquireGLObjects ( const VECTOR_CLASS< Memory >
*mem_objects=NULL, const VECTOR_CLASS< Event > *events=NULL,
Event *event=NULL );
```

获取从 OpenGL 对象创建的 OpenCL 内存对象。

OpenCL-OpenGL 共享缓冲区以特殊方式操作。如果 OpenGL 需要访问此缓冲区，则 OpenCL 代码不应对其进行操作。反之亦然——要对此类缓冲区执行某些计算，OpenGL 不应使用它。不遵守这些规则可能导致应用程序出现未定义行为；特别是，可能导致应用程序崩溃。

### clEnqueueReleaseGLObjects

```
cl_int clEnqueueReleaseGLObjects ( cl_command_queue command_queue,
cl_uint num_objects, const cl_mem *mem_objects, cl_uint
num_events_in_wait_list, const cl_event *event_wait_list,
cl_event *event );
```

释放从 OpenGL 对象创建的 OpenCL 内存对象。

### cl::CommandQueue::enqueueReleaseGLObjects

```
cl_int cl::CommandQueue::enqueueReleaseGLObjects ( const VECTOR_CLASS< Memory >
*mem_objects=NULL, const VECTOR_CLASS< Event > *events=NULL,
Event *event=NULL );
```

释放从 OpenGL 对象创建的 OpenCL 内存对象。

```
void acquireFromGlToCL(TextureBufferShared t) {
    glFlush();
    clEnqueueAcquireGLObjects(queue, 1, &t.cl_tex_buffer, 0, NULL, NULL);
}
```

### 清单 3.88: 为 OpenCL 获取 OpenGL 对象。C 示例

```
void acquireFromGlToCL(TextureBufferShared tex) {
    std::vector<cl::Memory> textureBuffers;
    textureBuffers.push_back(tex.cl_tex_buffer);
    glFlush();
    queue.enqueueAcquireGLObjects(&textureBuffers);
}
```

### 清单 3.89: 为 OpenCL 获取 OpenGL 对象。C++ 示例

### OpenCL/OpenGL 对象的所有权

更改对象当前所有者系统的操作是使用这些函数完成的：

- C 函数 `clEnqueueAcquireGLObjects` 和 C++ API 方法 `cl::CommandQueue::enqueueAcquireGLObjects` 将对象的所有权从 OpenGL 转移到 OpenCL。
- C API 函数 `clEnqueueReleaseGLObjects` 和 C++ API 方法 `cl::CommandQueue::enqueueReleaseGLObjects` 将对象的所有权转回给 OpenGL。

清单 3.88 和 3.89 中的示例代码展示了如何获取 OpenGL 对象，以便 OpenCL 可以安全地使用它们。请注意，必须有一个隐式同步点来确保每个 OpenGL 操作都已完成。函数 glFlush 负责与 OpenGL 进行同步。这是必要的，因为省略此步骤时程序的行为是未定义的。OpenGL 对象的获取可以在清单 3.88 的第三行和清单 3.89 的第五行中看到。C++ 版本需要使用可以在

```
void acquireFromGLtoGL(TextureBufferShared tex) {
  std::vector<cl::Memory> texture_buffers;
  texture_buffers.push_back(tex.cl_tex_buffer);
  queue.enqueueReleaseGLObjects(&textureBuffers);
  queue.finish();
}
```

### 清单 3.91: 将对象所有权返回给 OpenGL 的示例函数 – C 示例

在第 2 行中传递缓冲区列表。函数 clEnqueueAcquireGLObjects 和 cl::CommandQueue::enqueueAcquireGLObjects 操作对象列表，因此也可以使用一个函数调用获取多个对象。在存在多个此类对象的情况下，建议一次性获取它们全部。不这样做可能导致应用程序性能低下。

```
void acquireFromGLtoGL(TextureBufferShared t) {
  clEnqueueReleaseGLObjects(queue, 1, &t.cl_tex_buffer, 0, NULL, NULL);
  clFinish(queue);
}
```

### 清单 3.90: 将对象所有权返回给 OpenGL 的示例函数 – C 示例

将缓冲区所有权返回给 OpenGL 的函数在清单 3.90 和 3.91 中分别为 C 和 C++ 所示。请注意，也存在隐式同步点。在对象可以返回给 OpenGL 之前，OpenCL 操作必须完成。两个函数都操作缓冲区列表，因此可以使用一个方法/函数调用释放多个缓冲区。

#### 3.4.10. 运行操作共享缓冲区的内核

使用 OpenGL 缓冲区的 OpenCL 内核的执行分别在清单 3.92 和 3.93 中为 C 和 C++ 所示。为 OpenCL 获取 OpenGL 缓冲区并在内核完成操作时释放它们非常重要。

在清单中，标记为 (1) 的步骤负责获取缓冲区。它是对分别在清单 3.88 和 3.88 中为 C 和 C++ 所示的函数的调用。此步骤不能省略，因为不这样做会导致未定义行为。这是一个重要问题，因为应用程序可能在开发者计算机上按预期工作，但在客户的硬件上可能会失败。

标记为 (2) 的行负责运行内核。请注意，这与通常的内核执行无不同。它首先设置参数，然后为 WIDTH × HEIGHT 的 NDRange 和自动选择的工作组大小执行内核。

最后但同样重要的步骤是释放缓冲区，以便 OpenGL 可以使用它。这是在步骤 (3) 中完成的。它使用分别在清单 3.90 和 3.91 中为 C 和 C++ 介绍的函数。





```c
void lens(cl_int x, cl_int y) {
    cl_int w = WIDTH, h = HEIGHT;
// (1)
acquireFromGLtoCL(myTexture);
// (2)
size_t global_size[] = { w, h };
clSetKernelArg(lensEffectKernel, 0, sizeof(cl_mem), &inputPicture);
clSetKernelArg(lensEffectKernel, 1, sizeof(cl_mem), &myTexture.cl_tex_buffer);
clSetKernelArg(lensEffectKernel, 2, sizeof(cl_float), &w);
clSetKernelArg(lensEffectKernel, 3, sizeof(cl_float), &h);
clSetKernelArg(lensEffectKernel, 4, sizeof(cl_float), &x);
clSetKernelArg(lensEffectKernel, 5, sizeof(cl_float), &y);
clEnqueueNDRangeKernel(queue, lensEffectKernel,
    2, NULL, global_size, NULL, 0, NULL, NULL);
// (3)
acquireFromCLtoGL(myTexture);
}
```

### 列表 3.92：镜头效果的执行 – C 示例

```c
void lens(cl_int x, cl_int y) {
// (1)
    acquireFromGLtoCL(myTexture);
// (2)
    lensEffectKernel.setArg(0, inputPicture);
    lensEffectKernel.setArg(1, myTexture.cl_tex_buffer);
    lensEffectKernel.setArg(2, WIDTH);
    lensEffectKernel.setArg(3, HEIGHT);
    lensEffectKernel.setArg(4, x);
    lensEffectKernel.setArg(5, y);
    queue.enqueueNDRangeKernel(lensEffectKernel,
        cl::NullRange, cl::NDRange(WIDTH, HEIGHT), cl::NullRange);
// (3)
    acquireFromCLtoGL(myTexture);
}
```

### 列表 3.93：镜头效果的执行 – C++ 示例

#### 3.4.11. 结果显示

OpenGL 状态元素之一是当前纹理。此纹理随后映射到 3D 或 2D 对象。将纹理绑定为当前纹理的常用方式如列表 3.94 所示。将 PBO 绑定到纹理的函数如列表 3.95 所示。该函数对 C 和 C++ 源代码均有效，因为它仅使用 OpenGL API。该函数取代了绑定纹理的常用方式。

列表 3.95 中函数执行的第一个操作是将像素缓冲区对象绑定为当前缓冲区。第二步是绑定当前纹理对象。这是使用 glBindTexture 完成的。请注意，这两个步骤可以按不同顺序执行。重要的是同时选择两者——像素缓冲区对象和纹理。当两个对象都绑定后，函数 glTexSubImage2D

```c
glBindTexture(GL_TEXTURE_2D, gl_texture_id);
```

### 列表 3.94：将 OpenGL 纹理绑定为当前纹理。

```c
void bindAsCurrentTexture(TextureBufferShared t) {
// Now the texture must be selected
glBindBuffer(GL_PIXEL_UNPACK_BUFFER_ARB, t.gl_buffer_id);
glBindTexture(GL_TEXTURE_2D, t.gl_texture_id);
// Select texture image source
glTexSubImage2D(GL_TEXTURE_2D, 0, 0, 0,
t.width, t.height, GL_RGBA, GL_UNSIGNED_BYTE, 0);
}
```

### 列表 3.95：使用 PBO 作为纹理的像素源。

```c
void draw() {
bindAsCurrentTexture(myTexture);
glBegin(GL_QUADS);
glTexCoord2i(0, 0); glVertex3f(0.f, 0.f, 0.0f);
glTexCoord2i(1, 0); glVertex3f(WIDTH, 0, 0);
glTexCoord2i(1, 1); glVertex3f(WIDTH, HEIGHT, 0);
glTexCoord2i(0, 1); glVertex3f(0, HEIGHT, 0);
glEnd();
}
```

### 列表 3.96：使用 OpenCL 内核生成的纹理绘制正方形的函数。

可以以不同于常规的方式运行。现在 **glTexSubImage2D** 将纹理的像素源选择为来自 PBO。此函数的最后一个参数不再是指用于解包像素的客户端内存指针；现在，它是 PBO 中的偏移量。在示例中，它是 0。

```c
void glTexSubImage2D ( GLenum target, GLint level, GLint xoffset,
GLint yoffset, GLsizei width, GLsizei height, GLenum format,
GLenum type, const GLvoid *data );
```

该函数指定二维纹理子图像。

显示图像的函数如列表 3.96 所示，适用于示例的 C 和 C++ 版本。该函数使用列表 3.95 中的函数来选择当前纹理。

绑定纹理后，此函数开始绘制正方形。OpenGL 按顺序操作，因此状态更改在被更改前保持有效。这里，它首先初始化绘制四边形；然后设置顶点的连续坐标和

```c
void mainLoop() {
 int quit = 0;
 SDL_Event event;
 int x = 0, y = 0;

 while (!quit) {
   while (SDL_PollEvent(&event)) {
     switch (event.type) {
       case SDL_KEYDOWN:
         if (event.key.keysym.sym == 27) quit = 1;
         break;
       case SDL_MOUSEMOTION:
         x = event.motion.x;
         y = event.motion.y;
         break;
       case SDL_QUIT:
         quit = 1;
         break;
     }
   }
   lens(x, y);
   draw();
   SDL_GL_SwapBuffers();
   SDL_Delay(10);
   glFinish();
 }
}
```

### 列表 3.97：主循环。消息处理和结果显示

纹理上的相应坐标。请注意，纹理上的坐标范围从 0 到 1。它是实数值，因此也接受分数。

请注意，使用共享缓冲区只会增加少量额外代码。纹理绑定只需增加两个函数调用，因此这种技术在实现上非常有用且成本低廉。

#### 3.4.12. 消息处理

最后一个元素是主循环。这是处理用户命令并连续调用显示图像的地方。该函数如列表 3.97 所示，适用于 C 和 C++。

x 和 y 变量存储当前鼠标光标坐标。该函数的循环执行以下操作：

首先，它检查用户事件。自上次检查以来可能出现了不止一个事件，因此这是在循环中完成的。事件使用 SDL 函数 SDL_PollEvent 接收。如果鼠标移动，则更新当前鼠标坐标，以便效果可以正确计算。

下一步是执行在等于鼠标坐标的坐标处计算镜头效果的内核。这将调用列表 3.92 中描述的函数。

SDL_PollEvent

```c
int SDL_PollEvent ( SDL_Event *event );
```

轮询当前待处理的事件。

SDL_GL_SwapBuffers

```c
void SDL_GL_SwapBuffers ( void );
```

交换 OpenGL 帧缓冲区/更新显示。

```c
void deletePixelBufferObject(GLuint* pbo) {
  glBindBuffer(GL_ARRAY_BUFFER, *pbo);
  glDeleteBuffers(1, pbo);
  *pbo = 0;
}
```

### 列表 3.98：释放 OpenGL 像素对象缓冲区。

然后绘制正方形，使用计算结果。函数 draw 可见于列表 3.96。命令 SDL_GL_SwapBuffers 导致 OpenGL 交换缓冲区。这意味着后缓冲区（即图像渲染的目标缓冲区）现在变为前缓冲区（即当前显示的缓冲区）。基本上，这意味着绘制结果出现在屏幕上。函数 SDL_Delay 使进程休眠给定的毫秒数，以限制资源使用。可以不带延迟地循环，但差异不可见。最后一条命令 – glFinish – 用于将当前进程与 OpenGL 同步。它确保在此点，所有 OpenGL 操作都已完成。

glFinish

```c
void glFinish ( void );
```

此函数阻塞，直到所有 GL 执行完成

#### 3.4.13. 清理

OpenGL 像素缓冲区对象的清理代码可见于列表 3.98。该代码对应用程序的 C 和 C++ 版本均有效。第一个操作使用 glBindBuffer 选择当前缓冲区。下一个操作 – glDeleteBuffers – 释放变量 pbo 指向的缓冲区。它与当前选定的缓冲区相同，因此结果是释放缓冲区，并恢复为纹理加载的客户端内存使用。

释放共享纹理所使用资源的函数分别在列表 3.99 和 3.100 中显示，适用于 C 和 C++。

第一条指令释放 OpenCL 内存对象。对于 C 版本，这是通过调用 clReleaseMemObject 函数完成的。C++ 版本在对象没有引用时静默调用

```c
void releaseTexture(TextureBufferShared t) {
    clReleaseMemObject(t.cl_tex_buffer);
    deletePixelBufferObject(&t.gl_tex_buffer_id);
    glBindTexture(GL_TEXTURE_2D, 0);
    glDeleteTextures(1, &t.gl_texture_id);
}
```

### 列表 3.99：释放 OpenGL 和 OpenCL 对象 – C 示例

```c
void releaseTexture(TextureBufferShared &t) {
    t.cl_tex_buffer = cl::Memory();
    deletePixelBufferObject(&t.gl_tex_buffer_id);
    glBindTexture(GL_TEXTURE_2D, 0);
    glDeleteTextures(1, &t.gl_texture_id);
}
```

### 列表 3.100：释放 OpenGL 和 OpenCL 对象 – C++ 示例

```c
void releaseSDL() {
    // release SDL
    SDL_FreeSurface(screen);
    SDL_Quit();
}
```

### 列表 3.101：释放 SDL 窗口和库。

当对象没有引用时调用此函数，因此将 CL 缓冲区设置为空会导致释放内存对象。

下一步是使用先前描述的函数删除 PBO。

然后，通过函数 glBindTexture 将当前纹理设置为无。ID 等于零的纹理是默认空纹理。

最后一步是释放纹理名称（ID）。函数 glDeleteTextures 删除纹理并释放它们使用的资源。

```c
void glDeleteTextures ( GLsizei n, const GLuint * textures );
```

此函数删除指定名称的纹理。

OpenCL 的清理代码基本上与本书中介绍的其他每个 OpenCL 应用程序非常相似。它包括释放内存缓冲区、内核、命令队列和上下文。

SDL 的清理代码和 OpenGL 上下文的释放可见于列表 3.101，适用于 C 和 C++。函数 SDL_FreeSurface 销毁窗口和 OpenGL 上下文。下一条命令 – SDL_Quit – 释放 SDL 使用的资源。





void SDL_FreeSurface ( SDL_Surface* surface );
释放之前创建的 SDL_Surface 所使用的资源。

#### 3.4.14. 注意和进一步阅读

Windows 和 Linux 的完整示例可在附带磁盘上找到。请注意，此方法不仅可用于动态生成纹理。还有非常相似的方法可用于生成粒子效果、全屏后处理和许多其他内容。虽然未展示，但逆向数据流也是可能的，例如，纹理可用作 OpenCL 计算的源，结果可存储在 OpenCL 内存缓冲区中。

### 3.5. 案例研究 – 遗传算法

遗传算法是一类广泛使用的搜索启发式算法，允许为优化问题计算近似最优解。遗传算法属于进化算法家族。

此处展示的示例将展示如何为 OpenCL 并行化经典遗传算法。它将求解 One-Max 函数，该函数常被用作优化问题的示例。所展示的遗传算法使用细粒度并行遗传算法式繁殖，类似于书籍 [22] 中展示的方法。

#### 3.5.1. 历史背景

遗传算法由密歇根大学的 J. H. Holland 及其同事和学生开发 [23]。后来 D. E. Goldberg [24] 大量开展了后续研究。遗传算法是用于寻找优化问题次优解的进化算法。遗传算法受自然进化启发。最初它们使用二进制字符串作为染色体的表示；但允许使用染色体表示更接近解的修改技术。Z. Michalewicz 提出了这种更通用的算法方法，并将其解称为进化程序 [25]。

由于其简单性和高效性，这些算法被广泛使用。遗传算法最流行的应用可能是在实时中寻找最短路径。这应用于计算机游戏和机器人技术。还有用于教学神经网络、优化函数以及许多其他方面的应用。

#### 3.5.2. 术语

在遗传算法中，编码候选解的元素称为染色体或基因型。传统上，它始终是二进制字符串。目前，也可以使用更复杂的染色体表示，甚至将基因型与染色体等同。染色体与解不相同。如同生物学中，染色体编码遗传信息但并非实际生物体。解是基于染色体构建的。在经典遗传算法中，候选解通过在染色体上调用解码函数获得。在文献中，候选解通常称为**表现型**。例如，染色体可以是二进制字符串，但基于此染色体的表现型是包含一系列 [x, y] 值的路径。

**种群**是指正在进化的个体或染色体的集合。这也受进化启发。生物进化与遗传算法的区别在于，在现实生活中，种群可以相互作用。在算法中，这是不可能的，但可以通过适当的适应度函数来模拟。

驱动进化方向的机制称为**适应度函数**或**目标函数**。适应度函数决定表现型（基于染色体的个体）的质量。该函数模拟环境。这是将被优化（最大化或最小化，取决于问题）的函数。

**选择**函数是遗传算法中纳入的一种机制，它允许基于适应度以一定概率繁殖更好的个体。请注意，该机制并不总是选择最佳解。以一定概率，它可以选择较弱的个体。这类似于自然进化，如果足够幸运，较弱的个体可以生存并繁衍后代。选择算法是许多研究的主题，但这是一个过于复杂的问题，无法在此描述。该问题在 [23] 或 [25] 等文献中有所描述。

为了实现进化进展，染色体上执行两种操作——**交叉**和**变异**。这些操作模拟动物繁殖期间发生的自然现象，是进化的主要原因。交叉允许将两个染色体合并为一个新染色体，该新染色体包含来自两个亲本的一些特征。变异是通过引入潜在尚未存在的新染色体来防止进化停滞的操作，因此它允许种群保持多样性。

遗传算法中的**个体**或**样本**是一种结构，它收集染色体、其适应度以及关于候选解的可能其他信息。在 Goldberg [24] 展示的经典版本中，个体由染色体、表现型、适应度函数值、两个亲本和交叉点组成。

#### 3.5.3. 遗传算法

遗传算法由多个过程组成。前一小节中引入的每个元素都有其算法表示。

算法的全局变量为：

- oldPop – 当前种群。
- newPop – 当前种群的后代。
- sumfitness – 当前种群所有适应度的总和。
- popsize – 每一代中的样本数量。
- pcross – 两个样本交叉的概率。
- pmutation – 染色体中每个基因变异的概率。

在原始算法中，还有一些统计变量。对算法运行不必要的变量已被省略。

```
struct specimen {
    chromosome chrom;
    phenotype x;
    float fitness;
};
```

### 列表 3.102：保存样本的经典数据结构。

保存样本的结构可以在列表 3.102 中看到。`chromosome` 保存位列表。在原始算法中，还有关于亲本和交叉点的信息，但这对算法运行不是必需的。

算法的主要部分在算法 2 中展示。请注意，遗传算法的基础部分非常简单。第 2 行准备初始种群。它是作为优化起点的样本列表。这可以随机生成，或使用一些预定义染色体集合。该函数还计算种群的初始统计信息。算法迭代直到满足终止条件。在示例中，终止条件可见于第 3 行，为固定迭代次数。请注意，终止条件可以基于其他标准；最流行的标准之一是达到某个适应度值，或平均适应度停止增长的时刻。算法的实际工作在第 5 行和第 6 行完成。`newGeneration` 执行遗传操作——交叉和变异。函数 `countStatistics` 计算所有样本的适应度总和——最小值、最大值和平均值。下一次迭代可以在 `newGeneration` 函数中使用其中一些值。

```
Algorithm 2 Genetic Algorithm
1: i ← 0
2: oldPop ← initialize()
3: while i < maxgen do
4:   i ← i + 1
5:   newPop ← newGeneration(oldPop)
6:   countStatistics(newPop)
7:   oldPop ← newPop
8: end while
```

算法 3 展示了函数 `newGeneration`。`oldPop` 表示当前代，`nextPop` 是下一代。该函数使用交叉和变异方法生成新一代。最初，变异是从交叉函数内部调用的。此处展示的版本执行相同的操作，但交叉和变异被明确分开。此修改之所以存在，是因为它更好地提示了如何将其适应并行计算环境。

该函数遍历整个种群，并在每次迭代中选择两个样本进行繁殖。然后对这些样本进行交叉（参见第 5 行）。存在多种交叉方法，但经典方法是选择交叉点



## 算法 3 新一代

```
i ← 0
while i < popsize do
    parent1 ← select(oldPop, sumfitness)
    parent2 ← select(oldPop, sumfitness)
    crossover(oldPop[mate1], oldPop[mate2], newPop[i], newPop[i + 1])
    newPop[i] ← mutate(newPop[i])
    newPop[i].x ← decode(newPop[i].chrom)
    newPop[i].fitness ← objfunc(newPop[i].x)
    newPop[i + 1] ← mutate(newPop[i + 1])
    newPop[i + 1].x ← decode(newPop[i + 1].chrom)
    newPop[i + 1].fitness ← objfunc(newPop[i + 1].x)
    i ← i + 2
end while
```

染色体将被分割，然后以这样的方式连接，使得两个子代都能从两个父代中获得染色体片段。此方法如图 3.19 所示。这种交叉方法称为单点交叉。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_237_0.png)

经典突变以一定的小概率翻转染色体的每一位。由于概率通常非常小，突变最可能只翻转一位。

非常重要的一个元素是选择函数。优化的收敛高度依赖于此函数。此函数的两种最经典方法是轮盘赌选择和锦标赛选择。

第一种是传统上首先描述的选择类型。它基于轮盘赌的概念，其中口袋的大小与个体的适应度成正比。每个口袋对应一个个体。这使得更好的个体有更高的被选择机会，而较弱的解则概率较低。

第二种选择算法——锦标赛——的工作方式如下。它随机选择两个或多个个体，然后检查其中哪一个具有更高的适应度值。较好的一个获胜。请注意，这种选择类型可以在不了解全局适应度分布的情况下执行。这允许在并行系统上进行直接实现。此选择方法的伪代码在算法 4 中给出。它是锦标赛大小为 2 的锦标赛选择。

## 算法 4 锦标赛选择

```
1: i <- random() mod popsize
2: j <- random() mod popsize
3: if oldPop[i].fitness > oldPop[j].fitness then
4: selected <- oldPop[i]
5: else
6: selected <- oldPop[j]
7: end if
```

#### 3.5.4. 示例问题定义

本示例中优化的函数非常简单。它是 OneMax 函数，用于计算位数组中 1 的数量。此函数是遗传算法原型设计中最常见的示例之一。

正式地，给定长度为 n 的位数组 a，OneMax 函数定义如下。

OneMax(a, n) = \sum_{i=0}^{n} a_i (3.9)

问题是找到使和最大的数组。长度为 n 的个体 a 的适应度（或目标）函数 f 定义如下。

f(a) = \frac{OneMax(a, n)}{n} (3.10)

此函数归一化到范围 < 0, 1> 内，其中 1 是最佳可能值。

在示例应用程序中，染色体按清单 3.103 所示构建。位被实现为包含值 1 或 0 的字符数组。染色体的表示与经典遗传算法中的类似。还有一个元素数组，而不是一个无符号整数。

请注意，此表示不需要解码函数，因为染色体与其表现型相同。

#### 3.5.5. 遗传算法实现概述

从现在起，遗传算法有时将简称为 GA。

示例程序分为多个文件：

```
#define specimenbits 63
typedef struct specimen {
    float fitness;
    char c[specimenbits]; // chromosome
} specimen;
```

清单 3.103：示例中使用的个体定义。

- oclga.cpp – 主程序。此源代码文件负责运行和配置遗传算法。
- GeneticAlgorithm.cpp 和 GeneticAlgorithm.h – 遗传算法主机部分的源代码。这些文件包含类 GeneticAlgorithm。
- ga.cl – 这是包含遗传算法主要部分的 OpenCL 程序文件。这也是使用 `#include` 指令汇集其他三个 OpenCL 程序文件的位置。
- cfg.cl – 遗传算法设备代码的配置文件。此文件声明问题定义的位置 – 这里是 `onemax.cl` – 以及遗传算法的配置 – 突变和交叉的概率。
- declarations.cl – 这是声明全局函数的 OpenCL 程序。例如，它定义了用作伪随机数生成器的函数 `rand_int`。
- onemax.cl – 这是问题定义。它包含适应度函数、存储个体的数据类型声明以及交叉和突变过程。

请注意，设备代码的构建应足够灵活，以便可以轻松实现其他待求解问题。该应用程序还使用包含 OpenCL 基础章节中描述的函数的公共文件。

主机代码和设备代码合计 500 行代码，因此可工作的遗传算法可以非常紧凑。请注意，此代码可以集成到某个更大的项目中。

#### 3.5.6. OpenCL 程序

OpenCL 程序实现了完全功能遗传算法所需的所有元素。GA 在 OpenCL 设备上执行，主机代码仅用于控制内核的执行顺序。

介绍经典遗传算法的小节中描述的遗传算法元素已被并行化。所选的选择算法是锦标赛，因为它不需要任何全局适应度信息。此方法可以轻松并行化。GA 的几乎每个元素都可以并行化，主循环除外，主循环必须按顺序执行。

```
int rand_int(int *seed) {
 unsigned int ret = 0;
 unsigned int xi = (*unsigned int*)seed;
 unsigned int m = 65537 * 67777;

 xi = (xi * xi) % m;
 *seed = (*unsigned int *)&xi;
 return xi % RAND_MAX_GA;
}
```

清单 3.104：生成伪随机数的函数。OpenCL C 代码。

### 伪随机数生成器

程序员必须面对的第一个障碍是 OpenCL C 语言中缺乏伪随机数生成器。很容易理解此事实的原因。传统的随机数生成器需要某种类型的计数器来保存当前随机种子。此计数器几乎总是以单个实例存在并全局可用。随机生成器获取此计数器（随机种子），计算伪随机数，然后以算法适当的方式更新计数器。

请注意，从数千个线程（工作项）访问一个计数器将成为 OpenCL 程序的瓶颈。对随机种子的访问将不得不串行化，因此基本上并行算法会因为随机数生成算法而变成顺序算法。

此问题的解决方案是编写某个随机数生成器，并为不同的工作项使用不同的种子。

示例中使用的随机数生成器是 Blum Blum Shub 伪随机数生成器的简单实现，该生成器由 Lenore Blum、Manuel Blum 和 Michael Shub 于 1986 年提出 [26]。请注意，此应用程序可以使用任何随机数生成器算法。此处使用的生成器还将计算过程中生成的伪随机值用作下一个种子。OpenCL 程序中辅助函数的源代码可见于清单 3.104。

调用内核时，工作项的随机种子和值按以下方式生成：取固定随机种子，将其称为 s0。假设内核已执行。设工作项 ID 为 i。工作项 i 的初始随机种子为 s0i = s0 + i。请注意，工作项 i 的连续随机种子将类似于 s0i+1 = nrs(si)，其中 nrs(x) 是清单 3.104 中函数生成的某个值——即随机数。此值可能与返回的伪随机数不同。下一次内核执行的初始随机种子将按 NDRange 的大小递增。此机制将在使用伪随机数生成器和将其入队的函数的内核中清晰可见。





```c
1 void generateSpecimen(global specimen *s, int *random_seed, size_t index) {
2 int i;
3 for (i = 0; i < specimenbits; i++)
4 s[0].c[i] = (int)rand_int(random_seed) % 2;
5 }
```

清单 3.105：生成单个随机个体的 OpenCL 程序函数。

```c
1 kernel void initPopulation(global specimen* newpop, const int size,
2 const int random_seed) {
3 const int i = get_global_id(0);
4 int seed = random_seed + i;
5 generateSpecimen(&newpop[i], &seed, i);
6 }
```

清单 3.106：生成初始种群的内核。

## 初始种群

遗传算法总是从某个初始种群开始。第一代个体可以以多种方式生成，从完全随机的个体（如本示例所示）到使用某些智能算法。生成随机个体的 OpenCL 程序函数可见于清单 3.105。该函数由清单 3.106 中的内核调用。生成个体的函数以允许轻松扩展以进行智能个体生成的方式构建。这是因为它还接受新生成个体的索引，因此可以使用，例如，某些预定义的常量个体数组。

用新创建的个体填充种群的 initPopulation 内核可见于清单 3.106。请注意 random_seed 的用法。每个内核实例都有自己的独立种子，用于生成伪随机数。

## 选择

示例中使用的选择机制是锦标赛大小为 2 的经典锦标赛选择算法。清单 3.107 显示了内核调用以选择一个个体的程序函数。请注意，锦标赛选择的进化压力小于轮盘赌选择（后者是文献中最广泛使用的）。这是一种美德或缺点，取决于问题类型。在计算 OneMax 函数最佳值的简单示例中，这种选择方法表现良好。返回值是种群中个体的索引。

请注意，这种选择一次性选择最佳个体的可能性非常小。该函数只是在两个随机选择的个体中选择较好的一个。在该函数被频繁调用的算法中，可以使用这种选择方法最终达到最佳解。这种方法对于包含多个局部最优的函数表现非常好。使用这种选择的遗传算法在找到导数为零的位置时不会停止。

```c
int selectSpecimen(global specimen *pop, int size, int *random_seed) {
 int i, j;
 i = rand_int(random_seed) % size;
 j = (rand_int(random_seed) % (size - 1) + i + 1) % size;
 if (pop[i].fitness > pop[j].fitness) return i;
 return j;
}
```

### 清单 3.107：锦标赛选择算法

```c
void crossover(specimen *parent, specimen *offspring, int *random_seed) {
 int i;
 int cpoint = rand_int(random_seed) % specimenbits;
 for (i = 0; i < specimenbits; i++) {
   int part = (i < cpoint) ? 1 : 0;
   offspring[0].c[i] = parent[part].c[i];
   offspring[1].c[i] = parent[1 - part].c[i];
 }
 offspring[0].fitness = 0;
 offspring[1].fitness = 0;
}
```

### 清单 3.108：示例中使用的交叉函数。

## 交叉

交叉操作有多种类型。经典方法是在某个随机选择的位点处将两个亲本分开，然后可互换地连接它们。这在之前的小节中遗传算法介绍里已有描述。本示例使用的就是这种方法。执行此操作的 OpenCL 程序函数可见于清单 3.108。

回顾图 3.19。交叉点是随机选择的，称为 cpoint。请注意，如果交叉点为 0，则新个体只是亲本的副本。

## 变异

变异函数显示于清单 3.109。该算法与原始遗传算法中使用的相同。该函数遍历染色体的所有基因，并以某个固定概率翻转每个基因。此概率应足够小，以确保变异不会破坏解候选。

```c
void mutate(specimen *parent, int *random_seed) {
 int i, j;
 for (i = 0; i < specimenbits; i++) {
 if (rand_float(random_seed) < pmutation) {
 parent->c[i] = 1 - parent->c[i];
 }
 }
}
```

### 清单 3.109：示例中使用的变异算法。

```c
kernel void newGeneration(global specimen* pop, global specimen* newpop,
 const int size,
 const int random_seed) {
 const int i = get_global_id(0) * 2;
 specimen parent[2], offspring[2];
 int seed = random_seed + i;
 parent[0] = pop[selectSpecimen(pop, size, &seed)];
 parent[1] = pop[selectSpecimen(pop, size, &seed)];
 if (rand_float(&seed) < pcross) {
 crossover(parent, offspring, &seed);
 } else {
 offspring[0] = parent[0];
 offspring[1] = parent[1];
 }
 mutate(&offspring[0], &seed);
 mutate(&offspring[1], &seed);
 newpop[i] = offspring[0];
 newpop[i + 1] = offspring[1];
}
```

### 清单 3.110：执行遗传算法新生成阶段的内核函数。

## newGeneration 内核

交叉、变异和选择函数现已描述完毕，是时候将它们结合起来，形成创建新一代的函数了。该函数可见于清单 3.110。内核函数 newGeneration 执行与经典遗传算法相同的算法，只是它不计算适应度值。此功能已从此函数中排除，并放入稍后描述的单独内核中。这样做的原因是它允许以方便的方式计算适应度，即使在遗传算法循环之外——例如，在初始化期间。

newGeneration 内核的构建方式使其仅适用于偶数大小的种群。这是因为每个内核实例为遗传操作选择两个个体，并且也生成两个新个体。这种简化是

```c
float fitness(const specimen *sp) {
    int s = 0, i = 0;
    for (i = 0; i < specimenbits; i++) {
        s += (int)(sp->c[i]);
    }
    float r = ((float)s) / (float)specimenbits;
    return r;
}
```

### 清单 3.111：适应度函数实现

是为了优化内核执行时间。

该内核执行的第一个操作是计算适当的随机种子。这在第 6 行完成。由主机程序通过参数传递的 random_seed 会被工作项的全局 ID 增加。此操作为每个线程创建一个独立的随机种子。每个工作项具有不同的随机种子很重要，因为它允许工作项计算采用不同的启发路径。如果跳过此元素，则每个工作项都将遵循相同的路径，遗传算法的威力将丧失。

下一步几乎与原始遗传算法中的相同，即选择。这在第 8 行和第 9 行通过调用 selectSpecimen 完成。程序选择两个亲本。请注意，它接受 seed 参数，即工作项的独立随机种子。

第 11 行至第 16 行的片段负责第一个遗传操作——交叉。该操作以一定概率执行。辅助函数 rand_float 生成范围 [0,1) 内的伪随机数。如果抽取的值小于交叉概率，则对两个亲本进行交叉以产生两个子代（后代）。否则，后代只是亲本的副本。然后使用 mutate 辅助函数对后代进行变异。这可见于第 18 行和第 19 行。最后一步——第 20 行和第 21 行——是将新个体插入新种群。

原始遗传算法与此处实现的版本之间的区别在于，在 newGeneration 过程中不计算适应度。总体算法在逻辑上执行与原始算法相同的操作，但函数划分略有不同。

请注意，大多数步骤都大量使用随机种子。得益于本地种子，每个工作项可以独立计算，因此工作项之间没有同步。这可以很好地并行化。

## 适应度函数

回顾小节 3.5.4 中的 OneMax 问题描述。适应度函数定义为 f(a) = OneMax(a) / n。该函数的实现显示于清单 3.111。该函数获取染色体（基本上与表现型相同），并计算二进制字符串中所有 1 的总和。然后将该值归一化到 0 到 1 之间。请注意，此函数很简单，并且此处仅



```
kernel void countFitness(global specimen* pop,
    const int size) {
    const int i = get_global_id(0);
    const specimen sp = pop[i]; // kopiujemy do lokalnej!
    pop[i].fitness = fitness(&sp);
}
```

清单 3.112：为给定种群中每个个体计算适应度函数的内核。

出于说明目的。遗传算法的实际用途更复杂，适应度计算可能占用大部分算法时间。

适应度函数由为每个个体计算适应度的内核调用。这很容易并行化，因为一个个体的适应度函数与其他个体的适应度函数独立。为所有个体计算适应度的内核源代码可见于清单 3.112。

## 适应度汇总

在遗传算法结束时，种群由代表次优解甚至最优解的个体组成。应用程序需要从当前种群中获取最佳个体并将其作为结果呈现。关于种群的另一重要信息是个体的适应度汇总。查找最佳个体并计算适应度汇总的内核可见于清单 3.113。

该内核设计为仅在一个工作组中工作。它可以处理任何大小的种群，但对于大小与工作组相同的种群效率最高。

该内核分为两个不同的阶段。在第一阶段（第 10...21 行），每个工作项为 n/g 或 n/g - 1 个元素计算部分结果，其中 n 是种群中的个体数量，g 是工作组的大小。每个工作项合并种群元素在索引 (l, l+1, g, l+2*g, ...) 处的值，其中 l 是工作项的局部 ID。此阶段允许使用单个内核调用对比工作组最大大小更大的种群进行计算。解释此部分的图像见图 3.20。此部分的结果是存储在 bestLocal[rank] 和 sumfitnessLocal[rank] 中的工作项的局部最佳和适应度汇总（参见第 22 和 23 行）。此阶段末尾有一个同步点，使用第 24 行的 barrier 函数实现。同步确保对本地内存的每个操作都已提交。

第二部分基于在第 2.11.7 节中描述的扫描算法。该算法用于从种群中收集统计信息的改编可见于清单 3.113 的第 26...35 行。它并行计算适应度汇总并查找最佳个体。此版本的扫描算法在索引上操作，而不是在个体对象上，因为此解决方案涉及更少的内存操作。第 26 行可见的 for 循环设置连续步骤

```
kernel void countSummaryFitness(global specimen* pop, global specimen* best,
global float *sumfitness,
const int size,
local float *sumfitnesslocal,
int *best_local){
const int wgsize = get_local_size(0);
int j, bestindex = 0, currstep;
float bestfitness, sumFitnessPrv = 0, f;
// gathering values that are located at indexes beyond work-group size
if (rank < size) {
sumFitnessPrv = pop[rank].fitness;
bestindex = rank;
}
for (j = rank + wgsize; j < size; j += wgsize) {
f = pop[j].fitness;
sumFitnessPrv += f;
if (bestfitness < f) {
bestindex = j;
bestfitness = f;
}
}
bestlocal[rank] = bestindex;
sumfitnesslocal[rank] = sumFitnessPrv;
barrier(CLK_LOCAL_MEM_FENCE);
// the scan algorithm
for (currstep = 1; currstep < wgsize; currstep <<= 1) {
if ((currstep & rank) == 0) { // && (rank + currstep) < wgsize) {
sumfitnesslocal[rank] += sumfitnesslocal[rank + currstep];
if (pop[bestlocal[rank]].fitness <
pop[bestlocal[rank + currstep]].fitness) {
bestlocal[rank] = bestlocal[rank + currstep];
}
}
barrier(CLK_LOCAL_MEM_FENCE);
}
if (rank == 0) {
sumfitness[0] = sumfitnesslocal[0];
best[0] = pop[bestlocal[0]];
}
}
```

清单 3.113：并行计算适应度之和的函数。

为求和，这些步骤是 2 的幂。这是因为每个步骤中涉及的工作项始终对两个元素执行求和和比较——索引 rank 处的元素和索引 rank+currstep 处的元素。

注意清单 3.113 中第 25 行和第 34 行的屏障用法。特别是第二个值得一提，因为它在循环内部。OpenCL 程序员在循环内使用屏障时必须非常小心，因为工作组中的每个工作项都必须执行屏障函数。第 26...35 行的循环就是这样一个循环的示例。其迭代次数与工作项 ID 无关，因此每个工作项将执行屏障函数完全相同的次数

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_247_0.png)

图 3.20：计算适应度汇总和查找最佳个体的内核第一部分的图形解释。

次数（第 34 行）。不同工作项不同的操作在 for 循环内部。某些工作项最终将执行空循环，仅为了满足执行屏障的要求，具体取决于第 27 行的条件。

#### 3.5.7. 主机代码中最重要的元素

示例遗传算法显示计算结果和一些基本性能统计信息。此示例计算 OneMax 问题的解。

代码的主要部分按算法 5 所示组织。实际源代码还包含从主机角度计算执行时间的函数。这些函数对于理解代码不是必需的。

```
Algorithm 5 The Main Function
1: parseCommandLine()
2: ga <- new GeneticAlgorithm object
3: ga.initializePopulation()
4: generation <- 0
5: while generation < iterations do
6:   ga.iterate()
7:   generation <- generation + 1
8: end while
9: ga.getResult()
10: printResults
11: printTimes
```

算法 5 第 1 行中的函数检查命令行选项。此函数非常简单，因此可以省略其详细描述。随附磁盘上的示例应用程序在使用 -h 或 -help 调用时将提供有关命令行选项的信息。

重要部分是 GA 对象的初始化。该对象封装了遗传算法初始化过程，并还初始化 OpenCL 对象。

```
GeneticAlgorithm ga = GeneticAlgorithm(config.popSize, config.vendorNum,
config.deviceNum);
ga.setRandomSeed(19881202);
```

清单 3.114：调用遗传算法的构造函数。

```
ga.initializePopulation();
```

清单 3.115：设置初始种群。

```
for (generation = 0; generation < config.iterations; generation++) {
ga.iterate();
}
```

清单 3.116：遗传算法的主循环。

实际初始化按清单 3.114 所示调用。还要注意为某个固定值设置随机种子。随机数生成器的重要问题在 3.5.6 小节中讨论。GeneticAlgorithm 对象的构造函数获取平台索引和平台上设备的索引。它可以在不同平台上运行的事实允许对它们进行比较。popSize 定义在 GA 运行期间将演化的种群大小。有关初始化的详细信息将在后续小节中更详细地描述。

创建初始种群的调用在清单 3.115 中显示。请注意，清单 3.114 和 3.115 中的片段对应于遗传算法的第一步，如 3.5.3 小节中的算法所示。

GA 的主循环在清单 3.116 中显示。终止条件是固定的迭代次数。iterate 方法封装了新种群的创建和统计计数。

剩余元素因其简单性不需要任何额外描述。结果通过调用准备结果的内核获得；然后将其复制到主机内存并在控制台上显示。

## 遗传算法类

示例应用程序使用 C++ 编写。这允许使用类。遗传算法类的声明可见于清单 3.117。此处提供完整的声明清单，因为有必要引入后续小节中将使用的变量。

变量 random_seed 保存随机数生成器的当前种子。请注意，遗传算法需要某种伪随机数生成器，因为它是一种启发式算法，而 OpenCL 不提供任何此类函数。





`context`、`program` 和 `queue` 是读者应该已经熟悉的变量。

`pop_size` 存储每个种群的个体数量。

`pop_buf_size` 和 `specimen_size` 决定缓冲区初始化和使用时的大小。

缓冲区名称可能不言自明。值得更多关注的变量是 `summary_dev`。汇总适应度是计算为每个个体适应度之和的值。它是提供关于整体种群质量提示的重要信息。如果使用轮盘赌选择，此信息在每个算法迭代中也是必需的。

请注意新类 `cl::KernelFunctor` 的引入。这特定于 C++ OpenCL API。这是一个包装器，允许像普通 C 或 C++ 函数一样排队内核。此类允许以几乎与 CUDA 相同的方式进行 OpenCL 操作。此类对象的用法和初始化将在后面描述。私有方法从 `GeneticAlgorithm` 构造函数调用，负责算法初始化的各个阶段。此类接口的大部分反映了 GA 阶段和过程。

## 遗传算法初始化

`GeneticAlgorithm` 构造函数初始化 OpenCL 对象 `context`、`queue` 和 `program`。它还准备内核，配置遗传算法选项和缓冲区。

OpenCL 对象的初始化基本与第 2 章相同。它创建一个初始化命令队列和一个普通上下文。主要区别在于它使用的编译参数不同于 NULL。初始化期间执行的构建命令可以在清单 3.118 中看到。

请注意第三个参数 `-I./ga`。此参数作为编译选项传递给函数 `cl::Program::build`。`-I` 开关选择将加载源文件的目录。这允许从 OpenCL 程序内部使用 `#include` 预处理器指令。在遗传算法实现中，从主机代码直接加载的唯一文件是 `ga/g_a.cl`。其他程序文件由 OpenCL 编译器加载。

OpenCL 允许以类似于 CUDA 的方式运行内核。允许此行为的对象称为 `cl::KernelFunctor`。函子和内核的初始化可以在清单 3.119 中看到。请注意，`cl::KernelFunctor` 构造函数接受内核、命令队列以及关于 `NDRange` 执行空间的完整信息。这允许像 C 或 C++ 函数一样排队内核。OpenCL C++ API 的此功能之前未介绍，因为它仅存在于 C++ 版本中，而不存在于基础 API 中。它也有一些局限性。例如，使用此方法无法正确分配本地内存缓冲区¹。`cl::KernelFunctor` 的用法将在本节后面介绍。

¹OpenCL 版本 1.1 的 `cl::KernelFunctor` 对象不支持本地内存缓冲区。

```
class GeneticAlgorithm {
protected:
    int random_seed;

    cl::Context context;
    cl::Program program;
    cl::CommandQueue queue;

    cl_int pop_size;
    size_t pop_buf_size;
    size_t specimen_size;

    cl::Buffer population_dev;
    cl::Buffer population_new_dev;
    cl::Buffer current_best_dev;
    cl::Buffer sumFitness_dev;

    cl::KernelFunctor initPopulationFunct;
    cl::KernelFunctor countFitnessFunct;
    cl::Kernel countSummaryFitnessP;
    cl::KernelFunctor newGenerationFunct;
    cl::KernelFunctor specimenToStringConvFunct;

    cl_float sumfitness;

    void initializeOpenCL (int platform, int deviceNum);
    void initializeKernels ();
    void initializeOptions ();
    void initializeBuffers ();
    void summaryFitnessCalculation (cl::Buffer &pop);

public:

    GeneticAlgorithm(int populationSize, int platform, int deviceNum);
    virtual ~GeneticAlgorithm();

    void initializePopulation();
    void iterate ();
    void getResult (char *result, int resultSize, float *fitness, int index = -1);
    float getSummaryFitness ();
    void synchronization ();
    void setRandomSeed (int rs);
};
```

清单 3.117：GeneticAlgorithm 类的声明。

```
program.build(context.getInfo<CL_CONTEXT_DEVICES> (), "-I./ga");
```

清单 3.118：为遗传算法构建 OpenCL 程序。

```
void GeneticAlgorithm::initializeKernels() {
    initPopulationFunct = cl::KernelFunctor(cl::Kernel(program,
        "initPopulation"), queue, cl::NullRange, cl::NDRange(
        pop_size), cl::NullRange);
    countFitnessFunct = cl::KernelFunctor(cl::Kernel(program,
        "countFitness"), queue, cl::NullRange, cl::NDRange(pop_size),
        cl::NullRange);
    countSummaryFitnessP = cl::KernelFunctor(cl::Kernel(program,
        "countSummaryFitnessP"), queue, cl::NullRange,
        cl::NDRange(
        "newGeneration"), queue, cl::NullRange, cl::NDRange(
        pop_size / 2), cl::NullRange);
    specimenToStringConvFunct = cl::KernelFunctor(cl::Kernel(program,
        "specimenToStringConv"), queue, cl::NullRange, cl::NDRange(
        1), cl::NullRange);
}
```

清单 3.119：内核函子和内核对象的初始化。

```
kernel void getBufSizes(global int *sizes, int specimens) {
    sizes[0] = getPopulationBufSize(specimens);
}
```

清单 3.120：返回缓冲区大小的内核。它可以轻松扩展以返回其他特定于问题的特性。OpenCL 程序代码。

```
int getPopulationBufSize(int specimensN) {
    return sizeof(specimen) * specimensN;
}
```

清单 3.121：返回种群内存大小的 OpenCL 程序函数。OpenCL 程序代码。

该函数将此结构的大小返回给主机程序。这个简单的技巧提高了应用程序的灵活性。返回内存要求的内核和辅助函数分别在清单 3.121 和 3.120 中，遗传算法的初始化以及从内核获取数据结构大小可以在清单 3.122 中看到。请注意使用 `cl::KernelFunctor` `getBufSizesFunc`。它像普通 C 函数一样使用。这是一个非常有用的功能。

OpenCL 缓冲区以通常方式初始化，使用从 GA 的 OpenCL 实现中获得的数据。负责分配这些缓冲区的函数清单可以在清单 3.123 中看到。

GA 初始化的第二阶段是生成初始种群。这是在单独的方法中完成的，因为可以多次运行同一个遗传算法，从不同的初始种群开始。初始种群使用 `initPopulation` 内核创建，在主机代码中表示为

```
// genetic algorithm initialization and configuration
void GeneticAlgorithm::initializeOptions() {
    cl::KernelFunctor getBufSizesFunc;
    getBufSizesFunc = cl::KernelFunctor(cl::Kernel(program,
    "getBufSizes"), queue, cl::NullRange, cl::NDRange(1), cl::NullRange);
    cl_int buf_sizes[2];
    cl::Buffer buf_sizes_dev(context, CL_MEM_READ_WRITE, sizeof(cl_int));
    getBufSizesFunc(buf_sizes_dev, pop_size);
    queue.enqueueReadBuffer(buf_sizes_dev, CL_TRUE, 0, sizeof(cl_int), buf_sizes);
    pop_buf_size = buf_sizes[0];
    specimen_size = pop_buf_size / pop_size;
}
```

清单 3.122：遗传算法选项的初始化。主机代码。

```
void GeneticAlgorithm::initializeBuffers() {
    population_dev = cl::Buffer(context, CL_MEM_READ_WRITE, pop_buf_size);
    population_new_dev = cl::Buffer(context, CL_MEM_READ_WRITE, pop_buf_size);
    current_best_dev = cl::Buffer(context, CL_MEM_READ_WRITE, specimen_size);
    sumfitness_dev = cl::Buffer(context, CL_MEM_READ_WRITE, sizeof(cl_float));
}
```

清单 3.123：遗传算法使用的 OpenCL 缓冲区的初始化

```
void GeneticAlgorithm::initializePopulation() {
    initPopulationFunct(population_dev, pop_size, random_seed);
    random_seed = pop_size;
    countFitnessFunct(population_dev, pop_size);
    sumfitness = -1;
}
```

清单 3.124：创建初始种群的方法。

`countFitnessFunct` `cl::KernelFunctor`。执行此内核的函数可以在清单 3.124 中看到。

## 新一代函数

执行新一代函数的方法 `GeneticAlgorithm::iterate` 可以在清单 3.125 中看到。此函数首先排队之前描述过的 `newGeneration` 内核。此操作可以在所讨论清单的第 3 行中看到。`cl::KernelFunctor` 重载了“(”和“)”，因此内核可以像普通函数一样排队。函数式内核排队可以在此清单的第 3 行和第 5 行中看到。另请注意第 4 行中 `random_seed` 的更新方式。它在内核排队操作后，按全局工作空间中的工作项总数增加。





```cpp
void GeneticAlgorithm::iterate() {
    cl::Buffer tmp;
    newGenerationFunc(population_dev, population_new_dev, pop_size, random_seed);
    random_seed = random_seed + pop_size;
    countFitnessFunc(population_new_dev, pop_size);
    sumFitness = -1;
    // we reuse buffers, so we do not need any unnecessary memory transfers
    tmp = population_new_dev;
    population_new_dev = population_dev;
    population_dev = tmp;
}
```

清单 3.125：生成新种群并在 GA 循环内执行所有操作的函数。主机代码。

下一步是将 countFitness 内核入队。这也是使用内核函子完成的，因此只需一行代码而不是三行。函子在 C API 中不存在，因此这里将其作为 OpenCL C++ API 特有的内容介绍。请记住，函子必须使用适当的 NDRange 进行初始化。内核 countFitness 计算新种群中每个个体的适应度。请注意，在此阶段，变量 sumFitness 被设置为 -1，这意味着种群中所有个体的联合适应度尚未计算。

最后一步是将旧种群（上一代）与新种群交换。这在标记为 8...10 的行中完成。请注意，不涉及内存传输。这里发生的唯一事情是切换内存对象的句柄。即使对于非常大的种群，这也非常高效。

## 适应度求和

汇总适应度和查找最佳个体的内核是从方法 summaryFitnessCalculation 调用的，该方法可见于清单 3.126。该函数在调用内核之前检查是否有必要重新计算汇总适应度（参见所讨论清单的第 3 行）。只有在必须更新适应度时，才会将 countSummaryFitnessSP 内核入队，该内核计算所有个体的适应度之和并查找最佳个体（第 11 行）。请注意，此内核不是使用函子入队的。它以通常方式入队——通过设置参数并使用 cl::CommandQueue::enqueueNDRangeKernel。这是因为内核使用了本地内存。函子不支持设置确定本地内存缓冲区大小的内核参数。无法传递给内核函子的参数设置可见于本清单的第 9 行和第 10 行。

计算完成后，summaryFitnessCalculation 方法读取结果缓冲区并将其保存到主机内存中；此操作可见于所讨论清单的第 14 行。该方法是阻塞的，因此也是此应用程序中非常少的同步点之一。获取汇总适应度的方法可见于清单 3.126 的第 18...21 行。该方法称为 getSummaryFitness。其余使用 GeneticAlgorithm 类的应用程序将此函数视为获取种群统计数据的接口。

```cpp
void GeneticAlgorithm::summaryFitnessCalculation(cl::Buffer &pop) {
    size_t wgs;
    if (sumfitness < 0) {
        wgs = countSummaryFitnessP.getWorkGroupInfo<CL_KERNEL_WORK_GROUP_SIZE> (
        queue.getInfo<CL_QUEUE_DEVICE> ());
        countSummaryFitnessP.setArg(0, pop);
        countSummaryFitnessP.setArg(1, current_best_dev);
        countSummaryFitnessP.setArg(2, sumfitness_dev);
        countSummaryFitnessP.setArg(3, pop_size);
        countSummaryFitnessP.setArg(4, sizeof(cl_float) * wgs, NULL); // this is the
    }
    countSummaryFitnessP.setArg(5, sizeof(cl_float) * wgs, NULL);
    queue.enqueueNDRangeKernel(countSummaryFitnessP, cl::NullRange,
    cl::NDRange(wgs), cl::NDRange(wgs));
    queue.enqueueReadBuffer(sumfitness_dev, CL_TRUE, 0, sizeof(cl_float),
    &sumfitness);
    }
}
float GeneticAlgorithm::getSummaryFitness() {
    summaryFitnessCalculation(population_dev);
    return sumfitness;
}
```

清单 3.126：查找最佳个体并计算当前种群的汇总适应度。主机代码。

#### 3.5.8. 总结

所呈现的示例展示了 OpenCL C++ API 中一些不存在于规范 C 版本中的功能，尤其是 cl::KernelFunctor，它允许方便地将内核入队。还介绍了 OpenCL 程序构建参数的用法。该示例可以轻松扩展或合并到更大的应用程序中。

请注意，同步函数被完全避免。在这种类型的应用程序中，这被视为良好实践。

并行遗传算法证明与经典的 Goldberg 版本一样紧凑。

此示例的完全功能版本可在随附磁盘上找到。

#### 3.5.9. 实验结果

为了检查在 OpenCL 中实现的并行遗传算法的性能，已进行了一些实验。

第一个实验是检查它是否真的能找到最佳或接近最佳的解。

该算法针对不同的种群大小和固定的迭代次数执行。迭代次数固定为 60。种群大小从 2 增加到 256，步长为 2。结果如图 3.21 所示。该图显示了最佳个体的适应度值随种群大小的变化。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_255_0.png)

图 3.21：不同种群大小下最佳个体的适应度值。

值 1 是适应度函数可以达到的最大值。随着种群大小的增加，适应度值增长迅速，在达到种群大小 70 后，增长放缓，并在种群大小为 200 时达到近乎恒定的最优值。

这表明随着个体数量的增加，解的质量也在提高。请注意，对于 OneMax 问题，使用种群大小 200 和 60 次迭代足以找到最佳可能解。这是一个非常简单的函数，因此可以达到最优。在实际应用中，GA 找到最优解的情况并不总是发生。

下一步是比较不同硬件和软件配置的性能。第一个目标是检查 NDRange 的大小是否线性影响计算时间。该实验针对计算时间显著的大种群进行。这也是一个种群大小在固定迭代次数下增加的实验。种群大小从 8 增加到 4096，步长为 8。该实验在 GeForce GTS 250 GPU 上进行。发现计算时间取决于问题大小而呈现各种值，但并非线性。该实验的有趣部分如图 3.22 所示。

请注意，随着种群大小的增加，计算时间在约 0.04 到 0.18 之间振荡。另一个有趣的事实是，良好性能的峰值出现在固定间隔处。这在

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_256_0.png)

图 3.22：不同问题大小的计算时间异常。

整个结果集中；在仅显示部分实验结果的图中，也可以观察到这一点。种群大小为 3904、3936、3968、4000、... 的峰值性能。可以轻松计算出这始终是 32。这是因为 GPU 的内部结构。工作项被分组在一起，仅使用组的一部分在计算上非常昂贵。

最后一个实验是实际比较不同硬件和平台。该实验考虑到种群大小必须是 32 的倍数。每个种群大小的实验进行了 5 次，最小执行时间如图 3.23 所示。

请注意，OpenCL 扩展性非常好——在每个 CPU 实现中，执行时间都呈线性增长。在 GPU 上，计算时间包含某个常数因子（由于队列延迟）。在 GPU 上运行的算法最终达到并超过了 CPU 的性能。请注意，在 Tesla GPU 上，计算时间会周期性地增加和减少。这是因为该处理器旨在用于计算密集型计算。高性能和低性能是由于不同的处理单元被打开，而其中一些未被工作项完全填充。这种情况与图 3.22 所示类似，但规模更大。

读者可以扩展此实验以使用 OpenCL 的分析器。这里故意使用了系统计时器——它不会向遗传算法实现添加任何代码，因此尽可能简单。系统计时器与分析器之间的差异非常小，因此在此示例中没有必要使用它。有关更多详细信息，请参阅第 2.8.4 节。





## 不同实现的 GA 执行时间。迭代次数设置为 60。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_257_0.png)

图 3.23：不同硬件上遗传算法执行时间的比较。

## 实验配置

实验在两台不同的机器上进行。第一台机器的配置如下：

- AMD Radeon HD 5850
- Intel Core i5 760 x4 2.9GHz – 系列 6，型号 30，步进 5
- Linux Mint 10 32 位，包含截至 2011-09-16 的更新
- AMD APP SDK 2.4

第二台机器的配置如下：

- Intel(R) Core(TM) i7 CPU 920 @ 2.67GHz
- NVIDIA Tesla C2070
- Linux Ubuntu 11.04，包含截至 2011-09-16 的更新
- OpenCL 1.1 CUDA 4.0.1

## 附录 A

### CUDA 与 OpenCL 的比较

### A.1. CUDA 简介

#### A.1.1. CUDA 简要概述

CUDA 是 OpenCL 的竞争对手和前身。它由 NVIDIA（http://nvidia.com，CEO：Jen-Hsun Huang）开发。CUDA 的第一个版本于 2006 年发布，随附新的 GeForce 8800 显卡。第四个稳定版本于 2011 年 5 月发布。CUDA 是一套并行计算架构，设计为一组工具和编程 API。它通过有限的语言扩展集使 GPU 编程成为可能。CPU 和 GPU 被视为独立设备，因此可以独立编程。这允许增量式编程以及对任何旧顺序代码进行逐步并行化。典型的 CUDA 安装包含 NVIDIA GPU Computing SDK、适用于所用 GPU 的驱动程序以及来自第三方的标准编译器和开发工具集。CUDA 在设计时考虑了可移植性，可应用于运行 Windows、Linux、Mac 或某些移动平台的 NVIDIA 设备。学习曲线、文档和开发者支持都非常好。然而，与 OpenCL 相比，CUDA 仅限于一家公司的设备。

#### A.1.2. CUDA 4.0 发布与兼容性

CUDA 4.0 的当前稳定版本自然仅适用于配备 NVIDIA GPU 加速器的机器。最早且第一个支持 CUDA 的设备是 2006 年发布的 GeForce 8800。如今，有许多支持 CUDA 的设备。4.0 版本包含多项激动人心的功能和改进。详情可在随 4.0 版本附带的 NVIDIA 文档中找到。新的可能性包括跨多个线程共享 GPU、系统内存的无复制固定以及统一虚拟寻址。还有改进的开发者工具，例如 C++ 调试的可能性、面向 Mac 用户的全新 cuda-gdb 调试器版本、面向 C/C++ 的 NVIDIA Visual Profiler 以及二进制反汇编器，仅举几例。CUDA 版本内部内容中最重要的文件如下列表所示 [27]。

- nvcc：命令行编译器，根据语言类型和目标平台将编译封装到不同的代理中。在本书中，它将简称为“CUDA 编译器”。有关 nvcc 的更多详细信息可在 CUDA 文档中找到，特别是 NVIDIA 发布的 nvccCompilerInfo.pdf。nvcc 接受一些标准编译器选项，在某些情况下可用作整个构建过程的即插即用替代品，但它仍然需要常规系统工具才能工作。例如，对于 MS Visual Studio 编译器，它可以将其选项转换为“cl”命令。源代码被拆分为主机部分和 GPU 部分并独立编译，使用系统编译器处理主机代码，使用专有编译器/汇编器处理 GPU 代码。整个过程自动完成，但开发者可以使用多个 nvcc 选项自行执行某些阶段。

- include/*：整个 API 和开发者实用程序的基本文件：
  - cuda.h CUDA 驱动程序，主 API 处理程序，
  - cudaGL.h, cudaVDPAU.h，
  - cuda_vdpau_interop.h 面向 Linux 开发者，包含 OpenGL 工具包，以及 VDPAU 的驱动程序和工具包，
  - cuda3D9.h, cuda3D10.h, cuda3D11.h 包含面向 Windows 的 CUDA DirectX 9-11 头文件，
  - cufft.h, cublas.h, cusparse.h, curand.h, curand_kernel.h, thrust/*, npp.h 包含计算库 API 的头文件：CUFFT（快速傅里叶变换）、CUBLAS（线性代数）、CUSPARSE（稀疏代数）、CURAND（随机数生成器，API 和设备）、Thrust（C++ 库）和 NPP（NVIDIA 性能原语），
  - nvcuvid.h, cuviddec.h, NV*, h_IN*.h 面向 Windows 和/或 Linux 的视频解码头文件（用于 DirectDraw 和 DirectShow 的编码器和解码器 C 库）。

- Windows 库文件：cudart.lib, cublas.lib, cusparse.lib, curand.lib, npp.lib, nvcuvenc.lib, nvcuvid.lib，

- Linux 库文件：libcuda.so, libcublas.so, libcufft.so, libcusparse.so, libcurand.so, libpp.so

- Mac OS X 库文件：libcuda, libcudart, libcublas, libcufft, libcusparse, libcurand, libpp，扩展名均为 .dylib。

硬件和软件支持相当好。表 A.1 显示了可用于 CUDA 编程的最重要操作系统和编译器。带有数字 32 和 64 的列表示系统架构类型：32 位或 64 位。

不幸的是，目前（2011 年）不支持 gcc-4.5 编译器，尽管它能够编译几乎所有示例 SDK 程序。要使用 gcc-4.5，必须手动编辑 host_config.h 文件，该文件通常位于 /usr/local/cuda/include 路径。该文件中有一个部分，如果 gcc 的次要版本不低于 5，则强制 gcc 退出：

```
#if __GNUC__ > 4 || (__GNUC__ == 4 && __GNUC_MINOR__ > 4)
```

表 A.1：CUDA 支持的操作系统和编译器。

| 操作系统 | 32 | 64 | 内核 | 编译器 | GLIBC |
|---|---|---|---|---|---|
| Windows 7/Vista/XP | | | | MSVCR (14.00), | |
| Windows Server: | x | x | | MSVCP (15.00), | |
| 2008 R2, 2008, 2003 | | | | MSVC2010 (16.00) | |
| SLES11 sp1 | x | x | 2.6.32.12-0.7-pae | gcc 4.3-62.198 | 2.11.1-0.17.4 |
| RHEL-6.0 | | x | 2.6.32-71.el6 | gcc 4.4.4 | 2.12 |
| Ubuntu-10.10 | x | x | 2.6.35-22-generic | gcc 4.4.5 | 2.12.1 |
| OpenSUSE-11.2 | x | x | 2.6.31-0.1 | gcc 4.4.1 | 2.10.1 |
| Fedora-13 | x | x | 2.6.33.5-124 | gcc 4.4.4 | 2.12 |
| RHEL-4.8 | | x | 2.6.9-89.ELsmp | gcc 3.4.6 | 2.3.4 |
| RHEL-5.5 | x | x | 2.6.18-194.el5 | gcc 4.4.2 | 2.5 |
| Mac OS X 10.6 | x | x | | gcc 4.1.2 | |
| Mac OS X 10.5.2+ | x | x | 10.0.0 | 4.2.1 (build 5646) | |
| Mac OS X 10.5+ | x | x | | | 已停止 |
| Mac OS X 10.5.7 | x | x | 9.7.0 | 4.0.1 (build 5490) | 已停止 |

将此行更改为：

```
#if __GNUC__ > 4 || ( __GNUC__ == 4 && __GNUC_MINOR__ > 5 )
```

即使 gcc 版本恰好为 4.5，也允许 gcc 进行编译。请注意从 4 到 5 的更改。这个简单的解决方案更像是一种 hack，应避免在生产环境中使用。然而，它在典型的 Linux 安装中可用，配合较新的 gcc 和 glibc。很明显，NVIDIA 未来会将其更改为完全可用的版本。

支持的硬件列表相当长，可在 NVIDIA 网页上找到：http://www.nvidia.com/object/cuda_gpus.html。

#### A.1.3. CUDA 版本和设备功能

为了区分在不同图形处理器上运行的不同 CUDA 版本，引入了两个数字。第一个是计算能力，第二个是 CUDA 运行时和 CUDA 驱动程序 API 的版本号。可以通过运行 CUDA SDK 包中的 deviceQuery 程序来检查这些数字。下面给出了该程序针对 NVIDIA GeForce GTX 590 获得的信息示例。这些数字还可以通过调用 cudaGetDeviceProperties 函数并访问其返回结构中的元素来获取更多信息。

```
Device 1: "GeForce GTX 590"
CUDA Driver Version / Runtime Version 4.0 / 4.0
CUDA Capability Major/Minor version number: 2.0
Total amount of global memory: 151015936 bytes (150 Mebibytes)
(1) Multiprocessors x (2) CUDA Cores/MP: 512 CUDA Cores
GPU Clock rate: 1215 MHz (1.22 GHz)
Memory Clock rate: 1700 MHz
Memory Bus Width: 384-bit
L2 Cache Size: 786432 bytes
Max Texture Dimension Size (x,y,z) 1D=(65536), 2D=(65536,65535), 3D=(2048,2048,2048)
Max Layered Texture Size (dim) x layers 1D=(16384) x 2048, 2D=(16384,16384) x 2048
Total amount of constant memory: 65536 bytes
Total amount of shared memory per block: 49152 bytes
Total number of registers available per block: 32768
Warp size: 32
```



| 属性 | 值 |
|----------|-------|
| 每个块的最大线程数 | 1024 |
| 块的每个维度的最大尺寸 | 1024 x 1024 x 64 |
| 网格的每个维度的最大尺寸 | 65535 x 65535 x 65535 |
| 最大内存步距 | 2147483647 字节 |
| 纹理对齐 | 512 字节 |
| 时钟频率 | 1.30 GHz |
| 并发复制和执行 | 支持，配备 1 个复制引擎 |
| 内核运行时限制 | 是 |
| 集成 GPU 共享主机内存 | 否 |
| 支持主机页锁定内存映射 | 是 |
| 表面的对齐要求 | 是 |
| 设备具有 ECC 支持 | 否 |
| 设备支持统一寻址 (UVA) | 是 |
| 设备 PCI 总线 ID / PCI 位置 ID | 4 / 0 |
| 计算模式 | < 默认（多个主机线程可以同时使用 ::cudaSetDevice() 与设备）> |

在此示例中，驱动程序和 CUDA 运行时 API 的版本为 4.0，CUDA 功能能力为 2.0。计算功能和驱动程序版本非常重要，因为程序可使用的硬件可能功能各异。例如，只有计算功能为 1.3 及更高版本的 GPU 才能原生使用双精度（由 C 中的 double 类型定义）。更早的版本会将双精度类型转换为其 float 替代类型，从而降低精度，有时还会影响数值稳定性。有关 CUDA 支持的 GPU 计算功能的更多详细信息和完整概述，可在 CUDA 编程指南 [28] 的附录 A 和 F 中找到。

为 CUDA 环境编译的程序的主机部分正在执行许多与 GPU 上的计算无关的操作。它负责设备、上下文、内存、代码模块和纹理的管理，以及执行控制和与 OpenGL 和 Direct3D（在有限数量的平台上）的互操作性。为 GPU 编译的设备部分仅负责处理执行和计算。

主机部分有两个 CUDA 编程接口：低级 CUDA 驱动程序 API 和构建在其之上的高级 CUDA 运行时 API。两者都可以在同一代码中使用，并且可以互换。使用 CUDA 驱动程序 API 进行编程更为复杂，需要更多代码；使用 CUDA 运行时 API 进行编程更简单，并提供隐式初始化、上下文管理和设备代码模块管理。这两个 API 通过使用特定表示法来区分。CUDA 驱动程序 API 使用“cu”前缀，并由 nvcuda\libcuda 动态库提供；CUDA 运行时 API 的所有函数都带有“cuda”前缀，并由 cudart 动态库提供。这些差异仅对主机代码重要。在 GPU 上，无论使用哪个 API，都没有区别。

CUDA 驱动程序 API 向后兼容但向前不兼容。这意味着可以为 CUDA 应用程序使用最新驱动程序，即使是为计算功能 1.0 编译的程序也能工作。但是，针对计算功能 2.0 编译的程序将无法在旧版驱动程序上运行。架构与驱动程序版本之间的精确依赖关系如图 A.1 所示。

很明显，计算功能越高，可用的可能性和更高级的功能就越多。当目标硬件不确定时，最佳选择是针对计算功能 1.0 进行编译。虽然这提供了一组非常有限的功能，但可以保证它在任何地方都能运行。对于已知硬件且功能可预测的目标平台编译，应使用直接所需的计算功能。用于指定目标计算功能以及 NVIDIA 驱动程序和硬件的选项为 -arch、-code 和 -gencode。仅当计算功能高于或等于 1.3 时，才能进行双精度计算，因此至少应指定选项 -arch=sm_13。详细信息在 nvcc 用户手册 [29] 中描述。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_262_0.png)

图 A.1: CUDA 驱动程序版本和软件兼容性。

### A.2. CUDA 运行时 API 示例

每个面向 CUDA 的程序都必须经过四个通用阶段构建：

- 1. 主机上的数据准备；
- 2. 从主机将数据复制到 GPU 设备；
- 3. 计算；
- 4. 从 GPU 设备将数据复制回主机。

尽管有上述常见步骤，CUDA 源代码在最基本的形式下看起来比 OpenCL 版本更简单，并且需要的输入工作量要少得多。

SAXPY 操作在 2.14 节中介绍，并通过 C/C++ 示例详细说明。SAXPY 的 CUDA 实现可见于清单 A.1。此版本利用了前一节中提到的 CUDA 运行时 API 的简便性。

```
#include <string.h>
#include <stdio.h>
#include <stdlib.h>
#include <cuda.h>

// fill vectors with some usable values
void initializeHostData(float* a, float *x, float *y, int n) {
*a = 1.0f; // for example
for (int i = 0; i < n; i++) x[i] = y[i] = (float)i; // 0.0, 1.0, 2.0, 3.0,...
}

// print results to stdout
void printResults(float *x, int n) {
for (int i = 0; i < n; i++) printf("%8.3f", x[i]);
printf("\n");
}

// cuda kernel
__global__ void saxpy(float *z, float a, float *x, float *y, int n) {
int i = threadIdx.x;
z[i] = a * x[i] + y[i];
}

int main(int argc, char **argv){
float *hostX, *hostY, *hostZ; // host-allocated vectors
float *devX, *devY, *devZ; // vectors allocated on GPU
float a; // Scale variable on host
int n; // vector size
int mem; // memory size in bytes

n = 8; // 8 elements in each vector
mem = sizeof(float) * n; // each could take 32 or 64 bytes
// ...depending on architecture

// allocate memory on host, all data are CPU-visible
hostX = (float*)malloc(mem);
hostY = (float*)malloc(mem);
hostZ = (float*)malloc(mem);
initializeHostData(&a, hostX, hostY, n);

// allocate memory on GPU for vectors,
// only pointers to data are CPU-visible, not data itself
cudaMalloc((void**)&devX, mem);
cudaMalloc((void**)&devY, mem);
cudaMalloc((void**)&devZ, mem);
// copy data from CPU-vectors to GPU memory
cudaMemcpy(devX, hostX, mem, cudaMemcpyHostToDevice);
cudaMemcpy(devY, hostY, mem, cudaMemcpyHostToDevice);
// launch saxpy calculation by invoking CUDA kernel on GPU device
saxpy <<< 1, n >>> (devZ, a, devX, devY, n);
// copy calculated vector devZ back to CPU accessible vector hostZ
cudaMemcpy(hostZ, devZ, mem, cudaMemcpyDeviceToHost);
// print results
printResults(hostZ, n);
// release allocated memory
free(hostX); free(hostY); free(hostZ);
// print results
printResults(hostZ, n);
// release allocated memory
free(hostX); free(hostY); free(hostZ);
62	cudaFree(devX); cudaFree(devY); cudaFree(devZ);
63
64	return cudaSuccess;
65	}
```

## 清单 A.1: 最简单的 SAXPY CUDA 示例。

为清晰和简单起见，它不包含任何错误检查或数据管理。程序完整且可运行。Linux 平台上的编译可以使用以下命令执行：

```
nvcc saxpycudaSimple.cu -o saxpycudaSimple
```

上述程序的结果是下面列出的简单向量：

```
0.0000	2.0000	4.0000	6.0000	8.0000	10.0000	12.0000	14.0000
```

打印的值是向量 devZ 的元素，使用 GPU 上的两个其他向量 devX 和 devY 以及标量值 a 通过公式 devZ = a * devX + devY 使用 SAXPY 计算得出。两个向量都包含递增数字（0.0、1.0、2.0 等等），因此结果应如上所示。在此示例中，向量仅包含 8 个元素。

#### A.2.1. CUDA 程序详解

清单 A.1 中展示的程序非常直接。它基于前一节中提到的步骤构建。现在是时候更仔细地查看源代码的内部结构了。

标题部分很简单，并且必须至少包含一个关键的包含文件：cuda.h：

```
#include <cuda.h>
```

此包含文件对于所有 CUDA 相关函数都是必需的，以便使编译成为可能。在较大的程序中，通常会添加其他头文件和库。在 SDK 的示例中，有一个简单但实用的多平台 cutil.h 库（不受 NVIDIA 支持）；其他库在 A.1.2 节中提及。

用于 SAXPY 计算的所有数据只是简单的一维向量，定义如下：

```
float *hostX, *hostY, *hostZ;
float *devX, *devY, *devZ;
```

有三个向量，但由六个变量表示。此时，应该很明显，一组变量专门用于仅在主机上处理数据，使用 CPU 代码（它们的名称带有 host 前缀），而另一组变量专门用于仅在 GPU 上使用（名称带有 dev 前缀）。只有带有 host 前缀的变量才能从 CPU 访问。带有 dev 前缀的变量集


带前缀的变量如果被CPU代码访问，例如使用`*devX`表示法，可能会导致程序以SIGSEGV信号（段违规）崩溃。CPU只能传递和访问存储在GPU上的数据的*指针*，而不能管理或访问它们所指向的数据。常识认为GPU数据对CPU不可访问，反之亦然。因此，为CPU和GPU定义变量是一种良好且推荐的做法，即使它们可能保存相同的数据也应如此。

变量声明后的下一个重要步骤是为数据分配内存。这有两种实现方式。在主机端，即CPU代码中，分配是通过调用内存分配函数（通常是`malloc`、`calloc`或C++中多次调用`new`）来完成的。这种分配取决于编程语言，可以有多种方式。其次，还必须在GPU设备上为带`dev`前缀的指针分配内存。

```
1 hostX = (float*) malloc(mem);
2 hostY = (float*) malloc(mem);
3 hostZ = (float*) malloc(mem);
```

上述清单展示了使用`malloc`函数（标准C内存分配器）进行分配。它需要一个`size_t`类型的参数（整数值，与`int`兼容），用于指定要分配的字节数。它返回一个指向已分配内存的void指针。该指针必须强制转换为`float*`类型，以保持类型一致性。`mem`变量只是一个整数值，表示应分配的内存量（以字节为单位）。该值必须使用表达式`sizeof(float)*n`来计算，其中n是要分配的浮点数个数。如果分配失败，则返回NULL。GPU设备上的分配不能通过`malloc`完成，但有另一个API函数。

```
1 cudaMalloc((void**) &devX, mem);
2 cudaMalloc((void**) &devY, mem);
3 cudaMalloc((void**) &devZ, mem);
```

在上述清单中，分配的内存量相同，由`mem`变量表示。使用了`cudaMalloc`函数，并通过其地址传递指针。该函数需要两个参数：void类型的远指针和要分配的内存量。地址运算符（`&`）从带dev前缀的指针创建远指针，因此需要双重强制转换（`void**`表示法）。如果内存分配失败，该函数返回`cudaErrorMemoryAllocation`。如果内存分配成功，则返回`cudaSuccess`。

在CPU上分配的数据应进行初始化。这是通过辅助函数`initializeHostData`完成的。在清单A.1所示的SAXPY示例中，向量是从0.0开始的递增浮点数进行初始化的。

已初始化的向量，以及一般而言任何数据，都必须复制到设备中。在进行计算之前，至少需要执行一次此操作。每次调用`cudaMemcpy`函数都会将一个向量从主机复制到GPU内存。由于架构限制，CPU内存和GPU内存之间的数据传输过程可能较慢。如今（2011年），它未超过每秒16千兆比特的限制。

```
cudaMemcpy(devX, hostX, mem, cudaMemcpyHostToDevice);
cudaMemcpy(devY, hostY, mem, cudaMemcpyHostToDevice);
```

**cudaMemcpy**函数将*mem*个字节从由带host前缀的变量指向的内存区域复制到由带dev前缀的指针指向的内存区域。调用的最后一个参数，即**cudaMemcpyHostToDevice**，是表A.2中显示的常量之一，用于指定数据复制的方向。复制的内存范围不能重叠。如果源与目标互换，则复制结果未定义。

## 表A.2：CUDA内存复制方向常量。

| cudaMemcpyHostToHost | 数据从CPU指针复制到CPU指针。 |
| :--- | :--- |
| cudaMemcpyHostToDevice | 数据从CPU复制到设备指针。这非常常用。 |
| cudaMemcpyDeviceToHost | 数据从设备复制到主机。这通常在计算后使用。 |
| cudaMemcpyDeviceToDevice | 数据从设备复制到另一个设备指针。这种复制版本速度极快。 |

数据复制到GPU后，就可以运行计算了。在CUDA术语中，在GPU上运行的函数称为*内核*。内核只是工作项。它们作为线程在GPU设备上一起运行。这样的内核应定义为带有`__global__`前缀的void C函数；这意味着该函数可以在CPU上调用，但在GPU上执行。

内核启动是通过一行带有非标准扩展的C代码完成的。这里使用的特殊字符是<<<和>>>，用于配置运行。

```
saxpy<<< 1, n >>>(devZ, a, devX, devY, n);
```

该行包含内核名称（saxpy）、开括号（<<<）、值1、变量*n*、闭括号（>>>）以及圆括号内的参数列表（...）。这里的1和*n*具有重要意义，将在下文解释。参数列表与普通C中的标准参数列表相同。

三角括号内的配置参数由两个数字组成。第一个数字等于1，第二个是向量大小*n*。两个数字均为整数类型。此配置强制GPU运行*n*个线程，在一个块内线性组织。如果*n*等于8，则会同时运行8个内核。此数字受设备物理限制。例如，Tesla C1060能够在单个块中以线性方式运行512个线程。Tesla C2070最多可运行1024个线程。这取决于GPU性能。

三角括号中的第一个数字是工作组的数量。在CUDA术语中，这意味着块的数量。块是线程组织单元，类似于OpenCL中的工作组。一次可运行的块数量也有一些限制，但远高于单个块中的最大线程数。通常，普通GPU最多可运行65535个块。为运行调度的块集合称为网格。

此处讨论的简单示例远远不足以完全占用整个GPU。它仅使用一个块中线性组织的8个线程。更大的问题需要更复杂的线程和块组织，其配置不一定要用整数表示。块和线程可以通过使用dim3类型（一个具有三个字段x、y和z的C结构体，表示3D空间中的三个维度）组织在多维区域中。网格中的块可以作为线性或二维块区域运行。线程可以作为一维、二维或三维块运行。让我们看一些示例。

```
saxpy <<< 2, n/2 >>>(devZ, a, devX, devY, n);
```

由于有两个块，每个块中的线程数必须除以二。在此配置下，将运行与<<<1,n>>>相同数量的线程，但在两个较小的块中。甚至可以每个块运行一个单线程，共有n个块：

```
saxpy <<< n, 1 >>>(devZ, a, devX, devY, n);
```

此设置允许对65535个元素的向量进行SAXPY计算。二维网格配置需要使用dim3类型的特殊变量。

```
dim3 grid(2,2);
dim3 block(2);
saxpy <<< grid, block >>>(dev_a, devX, devY, n);
```

在此例中，网格被定义为大小为2x2的二维区域，变量grid的字段x等于2，y等于2，z等于1。整个网格包含4个块。块本身由变量block定义，具有相同的结构，因此x维度的值为2，其余字段等于1。由于dim3类型在内部是3D结构，整个网格的形状维度为{2,2,1}，网格中每个块的维度为{2,1,1}。这种启动配置也计算向量的8个元素。在实际应用中，必须计算网格和块的大小。对于向量中的2048个元素，此计算可能如下所示：

```
dim3 grid( n/32, 1, 1);
dim3 block( 32, 1, 1);
```


或者，使用一些常用的常量和变量：

```
dim3 grid(size_x/TILE_DIM, size_y/TILE_DIM);
dim3 block(TILE_DIM, BLOCK_ROWS);
```

内核运行的配置可以通过添加两个额外参数（共享内存大小和流执行编号）来扩展，但这里不予解释。建议阅读材料见 [4] 和 [30]。下面展示了一个使用 1024 字节共享内存（在 CUDA 术语中称为共享内存；在 OpenCL 中称为本地内存）的内核启动示例：

```
dim3 gridsize( n/TILE, 1, 1);
dim3 blocksize( TILE, 1, 1);
saxpy <<< gridsize, blocksize, 1024 >>>(. . .);
```

使用这种调用方法，会分配额外的共享内存，并可作为与每个块关联的独立内存来访问。线程可以使用这块内存相互通信。

相似的架构和不同的名称可能导致混淆。OpenCL 和 CUDA 的术语对比收录在表 A.3 [4] 中。

## 表 A.3：CUDA 和 OpenCL 术语对比。

| CUDA 名称 | OpenCL 名称 |
| :--- | :--- |
| 全局内存 | 全局内存 |
| 常量内存 | 常量内存 |
| 共享内存 | 本地内存 |
| 本地内存 | 私有内存 |
| 内核 | 内核 |
| 主机程序 | 主机程序 |
| 网格 | NDRange（索引空间） |
| 块 | 工作组 |
| 线程 | 工作项 |

CUDA 内核必须正确定义。首先，它不能返回任何类型，因此是 **void** 函数。参数列表只能包含按值传递的数据或指向 GPU 分配内存的指针。内核函数只能调用使用 `__device__` 前缀定义的函数。它不能进行递归或远程函数调用。这使得调试稍微困难一些，因为无法调用标准 C 库中的任何函数。

网格和块的形状对后续计算有显著影响。它们不仅决定了要解决的任务形状，还可能需要额外的计算。例如，如果有一个大向量需要计算且必须以单行方式处理，那么在一个块内可能运行的线程数量将不够。使用多个块将需要特殊的寻址指令，如下一部分的完整示例内核所示。

在清单 A.1 所示的示例中，内核函数很简单（另请参阅清单 A.2 的版本，其中添加了范围控制）：

| 变量 | 描述 |
| :--- | :--- |
| threadIdx | 块内三维线程索引。 |
| blockDim | 块的三维大小 |
| blockIdx | 网格内三维块索引 |
| gridDim | 网格的三维大小 |

```
__global__ void saxpy(float *dev, float *a, float *devx, float *devy){
int i = threadIdx.x;
dev[i] = a * devx[i] + devy[i];
}
```

最显著的 C 扩展是前面在本节中提到的 __global__。另一个是 threadIdx 变量，在此作用域中是预定义的。它包含每个特定线程的索引编号。在向量大小为 8 的情况下，第一个线程 ID 编号为 0，最后一个编号为 7。线程索引可以使用 dim3 类型进行，因此整个索引是三维的，字段为 {x,y,z}。这些字段中的每一个都表示块中一个维度的线程索引。用于计算的块的最大尺寸存储在 blockDim 中（也是 dim3 类型）。

除了 threadIdx 变量外，还有其他一些预定义变量，它们存在于内核函数的作用域中。它们收录在表 A.4 中。尽管网格由三维变量描述，但设备限制导致网格的大小最多为二维。最后一个字段 z 的值仅为 1。

数据索引计算很简单，如清单 A.1 第 20 行所示。每个向量元素在其自己的线程中处理，线程索引编号与相应的向量元素索引相同。对于更大的问题，这不够。不同块内的线程也必须使用其他预定义变量，因为 threadIdx 的编号对每个块都相同且始终从 0 开始。因此，正确的数据索引是根据通用公式计算的：

dataindex = threadIdx + blockIdx * blockDim (A.1)

在一维数据沿 x 轴布置的情况下（这通常是默认值），应使用 x 字段，公式变为：threadIdx.x + blockIdx.x * blockDim.x。这在将长向量拆分为多个块后，为每个元素提供了精确的索引编号。对于其他运行时配置，应使用其他公式；请参见第 A.2.2 节。

用于 SAXPY 计算的内核函数有一个严重缺陷。它过于简单，无法在无错误的情况下运行。这里的简单性是一件坏事，因为没有对数据限制进行控制。在某些情况下，此函数可能会使用过大的索引值写入超出允许范围的数据。因此，有效函数必须检查索引值是否不超过由 n 存储和传入的允许范围：

```
// cuda kernel with index limited to n
__global__ void saxpy(float *z, float a, float *x, float *y, int n) {
    int i = threadIdx.x;
    if(i < n) // check for allowed index range
        z[i] = a * x[i] + y[i];
}
```

### 清单 A.2：带范围检查的修复版 SAXPY 内核

清单 A.2 所示内核中添加的限制检查非常重要，因为如果没有此检查，该内核可能会导致非常难以查找甚至随机运行时错误的数据错误。对于更复杂的情况，可以从定义在其他地方的专用设备函数启动测试。

#### A.2.2. 块和线程索引公式

根据网格和块的不同形状，有许多公式用于计算数据的真实唯一索引。

有一组有限的一维或二维网格与一维、二维或三维线程块的组合。在下面的公式中，引入了其他变量。Bindex 是唯一块索引，Tindex 是真实唯一数据索引。这两个变量与整数兼容。此外，1D、2D 或 3D 符号表示空间形状（1D - 向量，2D - 矩阵，3D - 立方体矩阵）。如果给定的值为 1，则表示使用精确的 1 元素数组。假设在 1D 形状的情况下使用 x 轴。因此，公式如下：

- 1. 网格中只有一个块，且只有一个线程（1:1）。这是最简单的可能情况，完全没有并行性。

```
Bindex = 1;
Tindex = 1;
```

- 2. 网格中只有一个块，线程组织为一维数组（1:1D）。此情况仅在线程数量不超过 GPU 限制时有效。

```
Bindex = 1;
Tindex = threadIdx.x;
```

- 3. 网格中只有一个块，二维线程数组（1:2D）。GPU 限制导致线程被限制在面积不超过最大可能线程数的矩形内。对于方形块，此数为 sqrt(GPU 限制)，通常为 (int)sqrt(512) 或 (int)sqrt(1024)，分别给出 22 和 32 等较小的数字。

```
Bindex = 1;
Tindex = blockDim.x * threadIdx.y + threadIdx.x;
```

- 4. 网格中只有一个块，三维线程集合（1:3D）。此情况更受限于单个块中可能运行的线程总数（对于立方体形状，Tesla C1060 为 8，Tesla C2070 为 10）。

```
Bindex = 1;
Index = blockDim.x * blockDim.y * threadIdx.z + blockDim.x * threadIdx.y + threadIdx.x;
```

- 5. 一维块数组，每个块一个线程（1D:1）。此配置通常允许运行多达 65535 个线程，因此是可处理的最大数据大小。

```
Bindex = blockIdx.x;
Index = Bindex;
```

- 6. 一维块数组，一维线程数组（1D:1D）。此设置非常常用。它能够处理 65535 个块 x 512（或 1024）个线程，即 33553920（或 67107840）个简单数据元素。

```
Bindex = blockIdx.x;
Index = Bindex * blockDim.x + threadIdx.x;
```

- 7. 一维块数组，二维线程数组（1D:2D）。

```
Bindex = blockIdx.x;
Index = Bindex * threadIdx.y + threadIdx.x;
```

- 8. 一维块数组，三维线程数组（1D:3D）。

```
Bindex = blockIdx.x;
Index = blockIdx.x * blockDim.x * blockDim.y * blockDim.z + threadIdx.z * blockDim.y * blockDim.x + threadIdx.y * blockDim.x + threadIdx.x;
```

- 9. 二维块数组，每个块一个线程（2D:1）。

```
Bindex = gridDim.x * blockIdx.y + blockIdx.x;
Index = Bindex;
```

- 10. 二维块数组，一维线程数组（2D:1D）。

```
Bindex = blockIdx.y * gridDim.x + blockIdx.x;
Index = Bindex * blockDim.x + threadIdx.x;
```





## 11. 块的二维数组和线程的二维数组（2D:2D）.

```
Bindex = blockIdx.y * gridDim.x + blockIdx.x;
Tindex = Bindex * blockDim.y * blockDim.x +
         threadIdx.y * blockDim.x + threadIdx.x;
```

## 12. 块的二维数组和线程的三维数组（2D:3D）.

```
Bindex = blockIdx.y * gridDim.x + blockIdx.x;
Tindex = Bindex * blockDim.z * blockDim.y * blockDim.x +
         threadIdx.z * blockDim.y * blockDim.z +
         threadIdx.y * blockDim.x + threadIdx.x;
```

内核在GPU上启动后，主机代码继续在CPU上执行。内核函数的返回是立即的。为了决定哪个函数在哪里工作，引入了一些特殊前缀。在CPU上启动并在CPU上执行的函数带有前缀__host__。这是所有C函数的默认前缀，无需指定。有些特殊函数必须在CPU上调用但仅在GPU上执行。这样的函数是内核，必须使用__global__关键字前缀。内核函数在主机上使用带有尖括号的特殊语法启动。从设备调用并在设备上执行的所有函数都必须带有__device__关键字前缀。没有函数是在GPU上启动并在CPU主机上执行的。有可能制作既可以在GPU上也可以在CPU上执行的函数。它们必须具有双前缀：__host__ __device__。虽然这些函数共享相同的源代码，但nvcc生成两个版本的可执行代码：一个用于CPU主机，另一个用于GPU设备。之所以可能，是因为在编译过程中，这些函数分别为每个目标平台单独编译。关键字收录在表A.5。

表A.5: CUDA前缀。

| __host__ | 允许在CPU主机上运行，这是默认设置 |
| --- | --- |
| __device__ | 仅允许在GPU设备上运行，不能从主机启动 |
| __global__ | 允许启动内核函数 |

不仅函数可以有这样的前缀，变量和常量也可以。默认情况下会附加__host__，但指定任何其他前缀都会更改默认设置。清单A.1中的内核函数内声明并定义了一个额外的变量。这是i变量，用于索引数据。这种变量称为局部变量，因为它在内核（或设备）函数内声明并定义。在简单情况下，编译器将此类变量视为寄存器变量，但在某些情况下，它们会变成局部变量并放置在局部内存中（CUDA术语）。这在NVIDIA文档和[4]中有详细说明。

典型的SAXPY操作只是对向量元素进行迭代。然而，在saxpy内核中没有循环。这可能令人惊讶，但这里的循环功能由并行性承担。请注意清单中的差异：

```
1 for(i=0;i<N;i++)
2 Z[i] = a*X[i] + Y[i];
3 ...
4
5 __device__ void saxpy(float* Z, float a, float* X, float* Y){
6 Z[i] = a*X[i] + Y[i];
7 }
8 saxpy<<<B>>>(Z,a,X,Y);
```

**for**循环通过恰好调用$N$次内核来替换。**for**循环中的循环索引由从$threadIdx$和其他变量计算得出的数据索引替换。由于这种组织，在某些情况下，O(n)复杂度会降低到O(1)。

内核执行的计算通常会产生一些结果。所有必要数据都必须下载回主机设备。为了复制数据，使用与之前相同的函数：**cudaMalloc**，但方向相反。用于复制的常量是cudaMemcpyDeviceToHost。程序的整行如下：

```
cudaMemcpy(hostZ,devZ,cudaMemcpyDeviceToHost);
```

复制后，结果可以由主机上的CPU代码使用。

#### A.2.3. 运行时错误处理

清单A.1中给出的简单SAXPY示例没有错误控制。在出错或某些奇怪情况下，不会跟踪问题也不会有反馈。幸运的是，CUDA有一些函数可以揭示一些意外情况。

所有CUDA函数（内核除外）都返回错误代码，可用于调查。如果发生错误，下一次CUDA函数调用将被阻塞，直到错误状态被清除。请考虑以下示例：

```
1 int variable = 1;
2 cudaError_t error_id = cudaFree(&variable);
3 printf("error code: %i\n",(int)error_id);
```

该代码尝试释放由地址运算符生成的地址中的静态分配数据。这是有故障的代码，返回的错误不等于0。这样，就可以识别并显示它。

仅错误代码本身不太有信息量。有一个cudaGetErrorString函数，它以错误代码作为参数。代码可以通过额外的一行代码来补充：

```
int variable = 1;
cudaError_t error_id = cudaFree(&variable);
printf("error code: %i\n",(int)error_id);
printf("error info: %s\n",cudaGetErrorString(error_id));
```

这样，可以向用户显示有关错误的信息（错误字符串为“无效设备指针”）。不幸的是，使用此方法无法捕获某些错误。这会影响内核调用，因为按设计，它不返回任何内容。还有其他无法屏蔽的错误，例如由致命信号或硬件故障引起的错误。

要检查由内核调用或内核本身引起的错误，必须使用cudaGetLastError函数。该函数返回任何CUDA函数的最后一个错误代码并重置错误状态。检查内核运行时错误的推荐方法如下：

```
cudaError_t error_id = cudaSuccess; # at the start
...
kernel <<< gridsize, blocksize, sharedmem, stream >>> ( arguments );
error_id = cudaGetLastError(); # get and reset
if(error_id != cudaSuccess){
... # handle error
}
```

处理错误的一种简单、易用且方便的方法是使用包装函数封装所有CUDA函数以进行即时错误控制，如下所示：

```
void SafeCall( cudaError_t error_id ) {
if( error_id != cudaSuccess ) {
fprintf(stderr, "Error: %i, %s\n",error_id, cudaGetErrorString(error_id));
# do whatever is needed
}
}
```

该函数测试通过error_id值传递的错误代码，如果错误确实发生，则打印错误并可能执行其他操作——例如，释放GPU内存等。在这里，立即退出程序通常不是个好主意，但有时别无选择。然后可以使用包装方式调用CUDA函数：

```
SafeCall(cudaMalloc((void**)&data, sizeof(data)));
```

这允许基本的运行时错误处理，并且可以轻松扩展。SDK示例使用这种错误处理方式。cutiSafeCall使用非常相似的代码。

在CUDA 4.0版本中，还有一个有用的函数。这是cudaPeekAtLastError函数。它的作用与cudaGetLastError完全相同，但不重置错误状态。因此，所有与CUDA相关的函数调用仍将被阻塞，直到错误标志被重置。

#### A.2.4. CUDA Driver API示例

本节介绍了CUDA编程的另一种方法。它仍然是相同的SAXPY示例，但使用了CUDA Driver API所需的更低级编程。它与OpenCL的相似之处多于CUDA Runtime API，并且与CUDA Runtime API相比也更长。此处呈现的版本采用最简单的形式，因此与OpenCL版本的相似之处清晰可见。在添加错误检查和其他自然增强后，代码会迅速变得更加复杂。它可以由本地C编译器编译，无需nvcc，就像OpenCL代码一样。为简单起见，未提供错误控制，代码仅减少到必要的调用。约定与清单A.1相同。

由于代码较低级，程序必须分成两部分。其中一部分仅是内核。它必须由nvcc或cudacc程序编译。结果文件应为直接加载到GPU的特殊cubin对象文件。程序的其余部分需要使用本地系统编译器编译。在此示例中，使用gcc，编译调用与Linux操作系统兼容。

此SAXPY示例中使用的内核函数与前一个示例完全相同。事实上，它只是带有“.cu”扩展名的单独文件。这允许使用nvcc将其编译为cubin文件。

```
// cuda kernel for cubin compilation
__global__ void saxpy(float *z, float a, float *x, float *y, int n) {
    int i = threadIdx.x;
    if(i < n) // check for allowed index range
        z[i] = a * x[i] + y[i];
}
```

清单A.3: 用于cubin编译的SAXPY内核，文件saxpyKernel.cu。

编译为对象文件是通过nvcc在命令行中使用特殊参数执行的：

```
nvcc -cubin saxpy_kernel.cu -o saxpy.cubin
```

此调用是最简单的可能调用。如果没有-o参数，默认对象名称与源文件相同，并添加.cubin扩展名（因此在此示例中，它将是saxpyKernel.cubin）。根据需要，可以给出许多其他选项：

```
nvcc --machine 64 -arch sm_20 --compiler-options="-Wall" \
saxpyKernel.cu -o saxpy.cubin
```

其中-machine 64强制编译器为64位架构生成二进制代码，-arch sm_20启用CUDA计算能力2.0，而此处最长的选项--compiler-options指定直接传递给gcc（或其他使用的编译器；在此例中，此选项启用编译过程中生成的警告）的其他选项。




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




```
cuMemFree(devX);
free(hostZ);
cuCtxDetach(cuContext);
```

计算完成后，必须释放内存和资源。在上述清单中，已分配的设备内存和主机内存被释放。此外，设备上下文也被释放。

## 附录 B

### 异构计算的理论基础

### B.1. 并行计算机体系结构

确定特定类别并行计算机体系结构的关键因素是其内存布局。

#### B.1.1. 集群和 SMP

目前（2011年）最流行的架构是互连计算机集群，其中每个节点使用自己的地址空间且仅访问本地内存，如图 1.1 所示。

消息传递集群架构效率较高，因为所有节点都使用其本地内存，只是处理并行作业需要在不同节点之间移动数据。这种通信通过 Myrinet、Infiniband 或 10 Gbit Ethernet 等外部高速网络实现。其中最好的网络也比内部计算机通信慢至少一个数量级。集群是解决粗粒度问题的高效并行机器，即并行计算的独立任务较大且不需要太多节点间通信。集群计算的主要吸引力在于其成本低廉，以及通过添加新的或更快的节点轻松增加集群算力。

第二种最常见的计算机架构家族是共享内存多处理器，其中所有处理器都可以访问单一地址空间，该地址空间可以是集中的，也可以是物理分布的。在第一种情况下，该系统称为 SMP（对称多处理器），如图 1.3 所示。

SMP 也称为统一内存访问（UMA）计算机，因为所有处理器访问内存所需的时间相同。互连网络可以是简单的总线，也可以是更复杂的网络，例如交叉开关。无论选择哪种互连网络，UMA 架构都存在共同瓶颈：访问集中式全局内存。

#### B.1.2. DSM 和 ccNUMA

在大型多处理器中，内存是物理分布的。地址空间仍然是单一的，但每个处理器都有一块内存和全局地址空间的一部分。该架构的一个版本如图 1.4 所示。

DSM 的一个常见版本是称为 ccNUMA 的架构。在此名称中，NUMA 代表非统一内存访问，cc 代表缓存一致性。内存访问时间的非统一性源于处理器到物理分布数据的距离不等。对于任何给定的处理器，某些数据可能更近，而其他数据则更远，因此访问时间将是非统一的。在 ccNUMA 架构中，互连网络支持缓存一致性，这是访问最近修改数据所必需的。两种架构，即集群和 SMP，可以结合成强大的 **混合** 机器，其中集群节点是 SMP 机器。在这种情况下，存在两个互连级别。一个是节点之间的互连，另一个是 SMP 节点内部的互连。当今一些最强大的超级计算机是混合集群-SMP 架构，通过结合 MPI 和 OpenMP 进行编程。

#### B.1.3. 并行芯片计算机

最新的并行计算机架构是多核微芯片，其通用结构如图 B.1 所示。在此架构中，一个核心可能负责控制，而其他核心执行并行处理，因此芯片成为 SMP 并行计算机。或者，一些远程主机 CPU 可以执行管理功能，芯片成为 OpenCL 设备，即并行协处理设备。

多核处理器是 SMP 系统。将它们联网可创建 NUMA 高度并行架构机器。多核 CPU 可以作为异构机器的一部分（作为设备），并充当并行加速器。每个核心将处理由 OpenCL 工作项调用的多个线程。可以说 GPU 更加并行。例如，NVIDIA GPU 10 系列可处理多达 30000 个线程 [4]（在 OpenCL 术语中，线程称为工作项）。

#### B.1.4. OpenCL 程序的性能

### 阿姆达尔定律和古斯塔夫森定律

在本节中，考虑了并行多处理器和异构系统的性能。假设多处理器有 $p$ 个处理器，$f$ 是在 $p$ 个处理器上并行执行的程序操作的分数。$f$ 的值称为 *并行分数*。本节使用的关键符号列于公式 B.1 中。

```
$S_p = \frac{T_1}{T_p} - \text{speedup}$
$E_p = \frac{S_p}{p} - \text{efficiency}$
(B.1)
```

并行性能符号，其中 $T_1$ – 串行计算时间，$T_p$ – 并行墙钟时间。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_284_0.png)

图 B.1：通用多核微处理器。

对于常规并行计算，已使用两条定律来预测或估计并行性能。第一条是阿姆达尔定律，第二条是古斯塔夫森定律。阿姆达尔定律用 $f$ 和 $p$ 表示加速比。按定义

```
$$S_p = \frac{T_1}{T_p} = \frac{T_1}{\frac{f}{T_1 p} + T_1(1-f)} \le \frac{1}{1-f}$$ (B.2)
```

加速比的最大值为

```
$$\max S_p = (1-f)^{-1}$$ (B.3)
```

当 \(p \to \infty\) 时。最后一个方程称为阿姆达尔定律。它告诉我们，除非 \(f\) 非常接近 1.0，否则无论使用多少处理器，可实现的加速都不太显著。例如，如果 \(f=0.90\)，最大加速仅为 10。图 B.2 显示了几个 \(f\) 值的加速比。

另一方面，阿姆达尔定律过于理想化，因为它忽略了增加并行墙钟时间并降低加速比的处理器间通信。为了提供更准确的加速公式和古斯塔夫森定律，引入了以下附加符号：\(n\) - 问题规模；\(T_{\text{comm}}\) - 通信时间；\(T_{1s} = T_1(1-f)\)；\(T_{1p} = T_1 f\)

```
$$s = \frac{T_{1s}}{T_{1s} + \frac{T_{1p}}{p}}$$ (B.4)
```

附加符号，其中 s 是古斯塔夫森串行分数。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_285_0.png)

图 B.2：阿姆达尔定律。

现在，包含通信的加速比在公式 B.5 中描述。

```
\( S_p = \frac{T_{1s} + T_{1p}}{T_{1s} + \frac{T_{1p}}{p} + T_{comm}} \) (B.5)
```

带通信项的加速比。

请注意，这些加速公式适用于简单的双模态程序，这些程序要么由 p 个处理器串行处理，要么并行处理。在更一般的情况下，算法和相关程序具有多个并行组件，具有不同级别的并行性。本节的讨论适用于异构计算（HC），它是双模态的：部分串行和部分并行。但是，如果这些公式用于估计 OpenCL 平台加速比，则变量 p 必须替换为 t，它代表 GPU 并行 CPU 速度的比率。两者都以 flops 为单位。

```
\( \text{Speedup}_{\text{HC}} = \left( \frac{f}{t} + (1 - f) \right)^{-1} \) (B.6)
```

异构计算的加速估计。

公式 B.6 与推导阿姆达尔定律的公式类似。使用公式 B.4 中 s 的定义，可以得到公式 B.7 所示的古斯塔夫森定律。

```
\( S_p = p + (1 - p)s \quad \lim_{s \to 0} S_p = p \) (B.7)
```

古斯塔夫森定律告诉我们，大型高性能并行计算的基准测试已证实，并行加速比随着 s 的减小而增加，其中 s 是公式 B.4 中定义的古斯塔夫森串行分数。对于更大的问题规模，分数 s 更小。因此，对于大问题，加速比趋近于 p。迄今为止考虑的是简单的双模态情况，即程序在 p 个处理器上要么串行运行，要么并行运行。[7] 考虑的更一般情况是，当我们处理一个具有多个组件的算法时，这些组件的大小以 flops 衡量不同，并且以可变 flop 速率执行。

假设大小为 Ni Flops 的组件 Pi 以速率 Ri 处理。所有部分按某种顺序连续执行。双模态计算是 i=2 的特例。在一般情况下，平均 flop 速率可以根据公式 B.8 计算。

```
R_{Average} = \frac{N}{\sum_i \frac{N_i}{R_i}} (B.8)
```

其中

```
N = \sum_{i=1}^n N_i (B.9)
```

### 一般性能估算。

阿姆达尔定律和古斯塔夫森定律都没有考虑并行计算中的通信。已做出多次尝试将通信纳入并行计算性能分析。其中之一是 Karp-Flatt [3]，他建立了一种实验方法来检测和分析通信对并行计算性能的影响。Karp-Flatt 方法的概要如下。回顾并行程序执行的总并行时间为：

```
T_{Tot}(n, p) = T_{1s} + \frac{T_{1p}}{p} + T_{comm} (B.10)
```

并且 T1 = T1s + T1p。衡量包括通信在内的总串行时间的串行分数为：

```
e = \frac{(T_{1s} + T_{comm})}{T_1} (B.11)
```

回顾加速比定义为

```
S_p = \frac{T_1}{T_{Tot}} (B.12)
```



\( e \) 的值可以根据最后四个方程计算得出，作为实验确定的加速比和 \( p \) 的函数 [3]。

\( e = \frac{\frac{1}{S_p} - \frac{1}{p}}{1 - \frac{1}{p}} \) (B.13)

现在可以计算串行分数 \( e \) 了，它用于衡量计算的串行部分，包括通信时间。计算 \( e \) 的值有助于理解运行不佳程序中效率低下的原因。例如，假设 \( e \) 在 \( p \) 增加的基准测试中保持不变，但测试显示效率低下。这将表明性能不佳的原因不是通信，而更可能是程序中并行度有限。关于 Karp-Flatt 方法的更多讨论，读者请参阅 [3]。

此时必须强调，GPU 性能最显著的限制之一是全局内存带宽。其后果之一是 CPU 与 GPU 之间以及 GPU 与 CPU 之间的数据传输速度慢。

在异构计算机应用中，CPU 与 GPU 之间的数据传输必须降至最低，以避免严重的性能下降。为了说明数据传输问题，我们从异构计算中数据传输的角度考虑两个流行的数学算法。一个是两个矩阵乘积的计算。内核只计算一次乘积。不需要迭代。算法流程和数据传输如图 B.3 所示。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_287_0.png)

图 B.3：矩阵/矩阵乘积算法流程和数据传输。

数据传输由粗箭头指示。矩阵-矩阵乘法算法由 GPU 一次性执行，无需算法迭代。更复杂的 CGM 算法的数据传输如第 1.6.2 节中的图 1.13 所示。

在该版本的 CGM 中，假设 GPU 执行每次迭代的全部计算。CGM 在第 1.6 节和第 1.7 节中进一步讨论，并给出了测试结果。在这个快速版本中，假设整个迭代由 GPU 并行执行。最初，算法将数据从 CPU 传输到全局或本地设备内存。之后，迭代完成后，GPU 计算的结果会传回 CPU 以供显示、打印或存储。该算法实现要求在每次迭代后仅从全局内存向 RAM 传输一个比特位。该比特位指示迭代是否收敛。在此实现中，除了初始传输外，所有数据传输均已避免。迭代之间一个比特位传输的影响可以忽略不计。为 OpenCL 平台设计高效算法需要将主机与 GPU 之间的数据传输降至最低或消除，并将内核数据放置在设备本地内存中，而不是较慢的全局内存中。这类似于在传统计算机中重用缓存内存而不是 RAM。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_288_0.png)

图 B.4：矩阵/矩阵乘法的性能结果：CPU 和 Tesla 2070 GPU。

图 B.4 所示的结果表明，与直接使用全局内存相比，加速比非常显著。对于大型矩阵，执行时间差异约为两个数量级。

## 将 CPU 与 GPU 进行比较

2010 年，HPCwire [31] 发表了一篇关于 Intel 处理器和 NVIDIA GPU Tesla C2060 峰值性能的有趣比较。Intel 处理器是 Xeon X6660 (Nehalem) 2.68 GHz，48 GB 内存，7K 美元，功耗 0.66 kW。比较包括三个值，如表 B.1 所示。

最近，Stone Ridge Technology 的 Natoll [32] 将拥有 6 个核心且主频高达 3.4 GHz 的 Intel CPU Westmere 与拥有 512 个核心且主频约为 1.3 GHz 的 NVIDIA Fermi M2090 进行了比较。他的最终估计是，GPU 将使计算密集型代码的性能提升 5 到 20 倍。

## 表 B.1：Intel CPU 与 Tesla GPU 的比较

| | 单位 | Intel CPU | Tesla GPU |
|---|---|---|---|
| 峰值性能 | GFlops | 80.1 | 656.1 |
| 每 1000 美元的峰值性能 | GF/美元 | 11 | 60 |
| 每瓦特的峰值性能 | GFlops/瓦特 | 145 | 656 |

对于内存密集型代码，芯片对芯片比较中的预期提升约为 5 倍。我们所见或亲自进行的实验支持这些估计。

### B.2. 将 MPI 与 OpenCL 结合

OpenCL 可以与 MPI 结合，方式类似于 OpenMP 在节点为共享内存 SMP 的计算机集群中与 MPI 结合的方式（图 B.5）。在 MPI 和 OpenMP 的情况下，假设集群节点是异构平台。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_290_0.png)

图 B.5：MPI 和 OpenCL

科学或工程计算问题通常可以分解为包含内部细粒数据并行性的粗粒度并行任务。在这种情况下，主要任务定义和数据准备/通信的工作可以由 MPI 代码完成，而数据并行执行则由集群的异构节点完成。

在他的书 [33] 中，Ian Foster 提出了一种开发并行程序的优雅方法，包括四个步骤：分区、通信、聚集和映射。在结合 MPI 和 OpenCL 的情况下，该方法进行了修改，包括：分区、数据分布、异构平台上的任务执行以及从解决方案部分集成解决方案。

## 附录 C

### 矩阵乘法 – 算法与实现

### C.1. 矩阵乘法

矩阵乘法是最常用的线性代数运算之一。此处提供了详细的符号说明，因为它们将在本节后面重复使用。矩阵 A 和 B 的大小分别为 m×n 和 n×p。这些矩阵将分别称为 A 和 B，其元素分别为 a_ij 和 b_ij。矩阵 A 将如方程 C.1 中的表示所示。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_292_0.png)

名为 C 的矩阵是两个名为 A 和 B 的矩阵（均为 n×n 大小）相乘的结果。C 的每个元素按方程 C.2 所示计算。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_292_1.png)

### C.2. 实现

#### C.2.1. OpenCL 内核

公式 C.2 可以轻松翻译成任何编程语言。在标准 CPU 上，整个算法将涉及三层循环——前两层用于遍历结果矩阵，最内层用于计算 c_ij。这

```
// notation: i - row, j - column
kernel void matrix_mul(global float *A, global float *B, global float *C, int n) {
    int i = get_global_id(0);
    int j = get_global_id(0);
    int k;
    float c = 0;
    if (i > n) return;
    if (j > n) return;
    for (k = 0; k < n; k++) {
        c = c + A[ i * n + k ] * B [ k * n + j];
    }
    C [ i * n + j ] = c;
}
```

#### 列表 C.1：矩阵乘法 - 内核代码。

该操作的计算复杂度为 O(n^3)，适合使用 OpenCL 进行高度并行计算。

为保持示例简单，此代码仅乘以大小为 n×n 的方阵。

函数 get_global_id 检索给定维度的全局工作项 ID。前两行设置局部 ID 的 i 和 j 坐标。这种结构取代了串行版本中看到的两层循环，并允许程序员专注于算法的优点。在这里，它是由方程 C.2 定义的结果项值。

读者可能已经注意到，矩阵存储为一维数组。这是因为 OpenCL 只允许传递简单或复杂数据类型或简单变量值的一维缓冲区。这就是为什么，而不是使用 A[i][j]，必须使用结构 A[i * n + j]。可以使用 OpenCL 程序中的宏或函数来绕过此限制。

#### C.2.2. 初始化与设置

OpenCL 上下文的设置与第 2.12 节中的示例大致相同。命令队列定义为按序执行且仅包含一个设备。区别在于 OpenCL 程序从文件加载并检查错误。

OpenCL 程序编译由列表 C.2 中的 C 函数完成。此代码将选定文件中的整个 OpenCL 程序加载到内存缓冲区中。下一步，它创建一个程序对象。最后一步是将此程序构建为给定计算上下文的可执行形式。

OpenCL API 没有将源文件加载到内存缓冲区的函数。标准 ANSI C 库不包含任何用于检查的函数。

1 也有以 O(2^24) 计算矩阵乘法的算法，但不适合本书。
2 某些 OpenCL 厂商为此任务提供函数，例如 NVidia 硬件上的 oclLoadProgSource，但它不是 OpenCL API 的一部分。





```c
cl_program buildProgramFile(cl_context context, char *filename){
    cl_int clErrnum;
    size_t size;
    cl_program program;
    char *appsource;
    FILE *f = fopen(filename, "r");
    if (f == NULL) {
        printf("Error: Could not open '%s'.", filename);
        exit(EXIT_FAILURE);
    }
    fseek(f, 0L, SEEK_END);
    size = ftell(f);
    fseek(f, 0L, SEEK_SET);
    appsource = (char *)malloc(size);
    size = fread(appsource, 1, size, f);
    fclose(f);
    program =
        clCreateProgramWithSource(context, 1,
        (const char **)&appsource, &size, &clErrnum);
    clErrnum = clBuildProgram(program, 0, NULL, NULL, NULL, NULL);
    if (clErrnum == CL_SUCCESS) {
        size_t len;
        char buffer[4096];
        printf("Error: Could not build OpenCL program (%d)\n", clErrnum);
        clGetProgramBuildInfo(program,
        clGetContextInfo(context,
        CL_CONTEXT_DEVICES, sizeof(device_id), &device_id, NULL);
        clGetProgramBuildInfo(program, device_id[0],
        CL_PROGRAM_BUILD_LOG, sizeof(buffer), buffer, &len);
        printf("%s\n", buffer);
        exit(EXIT_FAILURE);
    }
    free(appsource);
    return program;
}
```

清单 C.2：用于加载和构建 OpenCL 程序的函数。此函数检查语法和文件访问错误。

获取文件大小。这就是为什么使用 fseek 和 ftell 命令³来检查它。此方法的选择是为了尽可能保持代码的可移植性。程序源代码存储在名为 appsource 的内存缓冲区中。

函数 clCreateProgramWithSource 根据源代码创建 OpenCL 程序对象。此函数期望一个指向字符串的指针数组。该数组的长度通过第二个参数传递。在示例中，只使用一个源代码缓冲区，但一次加载多个文件也非常容易。有关此函数的更高级用法，请参见第 2.12.2 节。

³此方法不适用于不允许查找的文件，例如套接字和 FIFO。

最后一步是构建程序。这是通过使用函数 `clBuildProgram` 完成的。与第 2 节中的示例不同，这次执行了错误检查。与每个 OpenCL API 调用一样，错误由不同于 `CL_SUCCESS` 的错误编号表示。

`clGetProgramBuildInfo` 返回程序对象中设备的构建信息。为了获取有关编译过程的信息，`CL_PROGRAM_BUILD_LOG` 作为第三个参数传递。输出为人类可读形式，因此可以在不进行任何额外解析的情况下打印。输出字符串依赖于实现，因此在不同的 OpenCL 库中可能看起来不同。此函数需要知道在计算上下文中查询哪个设备。假设我们的上下文仅使用一个设备。在此示例中，使用函数 `clGetContextInfo` 获取计算上下文中的设备列表。仅将第一个设备传递给 `clGetProgramBuildInfo`。

#### C.2.3. 内核参数

清单 C.3 展示了为内核设置缓冲区和参数。使用类型 `cl_float` 而不是 `float`。这是因为在某些罕见情况下，类型的数据大小可能不同，编写与实现无关的代码是个好习惯。请注意，为示例的简单性，矩阵被静态初始化且其大小设置为 3。在 C 中，二维数组按行在内存中连续存储，因此可以将其视为一维缓冲区。此示例可以轻松扩展到动态矩阵。

函数 `clCreateBuffer` 在 OpenCL 上下文中创建一个内存缓冲区。该缓冲区可以物理上存储在主机内存或设备内存中。在示例中，使用第二种方案。如果缓冲区存储在主机内存中，数据可以被设备缓存，而缓慢的通信通常会对程序性能产生负面影响。此函数还可以从给定的主机缓冲区复制数据。在示例中，所有数据都复制到设备内存。参数 `CL_MEM_COPY_HOST_PTR` 指示 OpenCL 将数据从主机缓冲区 `hostA` 和 `hostB` 分别复制到新创建的缓冲区 `devA` 和 `devB`。

内核只能访问其上下文中的数据。与 CUDA 不同，内核不能通过在括号中设置参数来调用。必须使用 API 调用 `clSetKernelArg` 来设置参数。简单类型的变量可以通过此调用直接传递，但缓冲区必须首先在计算上下文中初始化。内核参数编号从 0 开始索引。最后一行是将单个数字作为内核参数传递的示例。

在此部分，错误被静默忽略，因为已经检查过 OpenCL 程序是否正确编译且内核已加载。潜在错误最可能的原因是内存不足，但此示例不太可能需要超过几千字节的 RAM。

#### C.2.4. 执行内核

问题空间是二维的。因为目标是尽可能获得高性能和代码简洁性，内核必须在二维中执行，因此将执行 `n x n` 个内核实例。

```c
cl_int n = 3; // the size of square matrix
cl_float hosta[3][3], hostb[3][3], hostc[3][3];
cl_mem deva, devb, devc; // pointers to the memory on the device

hosta[0][0] = 1; hosta[0][1] = 0; hosta[0][2] = 3;
hosta[1][0] = 0; hosta[1][1] = 2; hosta[1][2] = 2;
hosta[2][0] = 0; hosta[2][1] = 0; hosta[2][2] = 3;

hostb[0][0] = 1; hostb[0][1] = 0; hostb[0][2] = 0;
hostb[1][0] = 0; hostb[1][1] = 4; hostb[1][2] = 0;
hostb[2][0] = 0; hostb[2][1] = 0; hostb[2][2] = 1;

// we have to prepare memory buffer on the device
deva = clCreateBuffer(context,
CL_MEM_READ_WRITE | CL_MEM_COPY_HOST_PTR,
n * n * sizeof(cl_float), hosta, NULL);
devb = clCreateBuffer(context,
CL_MEM_READ_WRITE | CL_MEM_COPY_HOST_PTR,
n * n * sizeof(cl_float), hostb, NULL);
devc = clCreateBuffer(context, CL_MEM_WRITE_ONLY,
n * n * sizeof(cl_float), NULL, NULL);

clSetKernelArg(kernel, 0, sizeof(cl_float), &deva);
clSetKernelArg(kernel, 1, sizeof(cl_float), &devb);
clSetKernelArg(kernel, 2, sizeof(cl_float), &devc);
clSetKernelArg(kernel, 3, sizeof(cl_int), &n);
```

清单 C.3：用于矩阵乘法的内核参数设置。

```c
// add execution of kernel to command queue
size_t dev_global_work_group_size[2] = { n, n };
ret = clEnqueueNDRangeKernel(queue, kernel,
2, NULL,
dev_global_work_group_size,
NULL, NULL, NULL);

ret = clEnqueueReadBuffer(queue, devc, CL_TRUE,
0, n * n * sizeof(cl_float),
hostc, 0, NULL, NULL);
```

清单 C.4：矩阵乘法内核执行。

函数 clEnqueueNDRangeKernel 用于将内核执行入队。此函数不会等待命令完成。前两个参数定义要执行哪个内核以及在哪个命令队列上执行。第三个参数定义问题维度计数。尽可能始终将此值与问题维度计数匹配非常重要。下一个参数是 NULL，意味着 OpenCL 实现应选择本地工作组大小。此参数及其对执行性能的影响将在第 3.2 节中详细讨论。下一个参数定义全局工作组的大小。此参数是一个包含两个 size_t 元素的数组。
最后三个参数用于缓冲区。这些参数在第 2.8 节中讨论。

函数 clEnqueueReadBuffer 用于将内存缓冲区从 OpenCL 设备读取到主机内存。在此，它被设置为阻塞函数工作，因此不需要使用 clFinish(queue)。队列的优势在于所有所需命令都可以放入其中，且只需在最后有一个同步点。这种同步模型通常对应用程序性能有益。

## 注释和练习

此示例的源代码位于随书附带的 CD-ROM 上。

此程序可以扩展以处理任何给定大小的矩阵。可以通过向内核添加另一个参数来实现这一点。尝试实现此功能。

并未检查所有错误；尝试通过在内存初始化、设置内核参数和内核执行中添加适当的检查来修复它。





## 附录 D

## 使用随书附带的示例

本书包含多个代码清单，这些清单摘录自位于附带存储介质上的完整示例应用程序。这种方法使读者能够专注于代码的重要部分。每个示例均与 OpenCL 1.1 兼容，因为目前尚无 1.2 平台可用（2011 年 11 月）。随书附带的源代码可在按章节名称和编号命名的目录中找到。示例所使用的公共部分存储在名为 common 的目录中。有用 C 和 C++ 编程语言编写的应用程序。两个版本始终位于同一目录中。例如，请参考这些章节：

- 用于管理设备的 OpenCL 上下文
- 用于管理设备的 OpenCL 上下文 – C++

C 和 C++ 两个版本的示例应用程序均位于目录 2.05.OpenCL_Context_to_Manage_Devices 中。

还有名为 00_skeleton.* 的目录，这些目录包含针对不同操作系统、语言和编译器的 OpenCL 应用程序骨架。创建骨架应用程序是为了简化创建项目的初始部分。鼓励希望自行编写 OpenCL 应用程序的读者尝试从骨架开始。还值得一提的是，示例通常使用 common 目录中位于的共享代码。骨架是独立的，可以作为 OpenCL 应用程序的起点使用，无需任何额外修改。

每个示例应用程序均已在 GCC 4.4、4.5 版本和 MinGW GCC 4.6 版本上进行测试。目前（2011 年秋季），仅提供 OpenCL 1.1 实现。提供的代码示例可同时适用于 OpenCL 1.2 和 OpenCL 1.1。

### D.1. 编译与设置

#### D.1.1. Linux

示例应用程序几乎可以在所有现代 Linux 发行版上无需任何额外操作即可编译。但是，需要安装库的头文件，以及编译器和 OpenCL 实现。例如，在类 Debian 发行版上，必须安装的软件包有：

- gcc
- libSDL-dev
- mesa-common-dev

对于 Linux 控制台用户，附带源代码的编译是使用 **make** 工具完成的。每个示例都包含 `Makefile`，这是 **make** 工具所需的。用户必须执行清单 D.1 中所示的命令以编译示例。

```
make
```

清单 D.1: 在 Linux 操作系统下编译源代码示例。

#### D.1.2. Windows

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





[20] http://developer.apple.com/library/mac/#documentation/GraphicsImaging/Reference/CGL_OpenGL/Reference/reference.html#//apple_ref/c/func/CGLGetCurrentContext. 2011.

[21] Pat Brown, Chris Frazier, Jon Leech, 编辑。OpenGL 图形系统：规范（版本 4.2（核心配置文件）– 2011 年 8 月 8 日）。Khronos Group Inc. 2011.

[22] Sean Luke。《元启发式基础》。Lulu，2009。可免费获取 http://cs.gmu.edu/~sean/book/metaheuristics/。

[23] J.H. Holland。《自然与人工系统中的适应》。密歇根大学出版社，1975。

[24] D.E. Goldberg。《搜索、优化与机器学习中的遗传算法》。Addison-Wesley 出版公司，1989。

[25] Z. Michalewicz。《遗传算法 + 数据结构 = 进化程序》（第 3 版）。Springer-Verlag，伦敦，英国，1996。

[26] Lenore Blum, Manuel Blum 和 Mike Shub。一种简单的不可预测伪随机数生成器。SIAM J. Comput., 15(2):364–383, 1986。

[27] NVIDIA 公司。CUDA 4.0 发行说明。NVIDIA 公司，2011 年 5 月。

[28] NVIDIA 公司。CUDA 编程指南，版本：4.0。NVIDIA 公司，2011 年 5 月。

[29] CUDA 用户手册，版本：4.0。NVIDIA 公司，2011 年 5 月。

[30] E. Kandrot, J. Sanders。《CUDA 实例教程：通用 GPU 编程入门》。NVIDIA 公司，2011。

[31] http://hpcwire.com/. 2010 年 5 月。

[32] VNatoll。重新审视 GPU 计算的十大反对意见。HPCwire，2011 年 6 月 9 日。

[33] I. Foster。《并行程序的设计与构建》。Addison-Wesley 出版公司，1994。

## 索引

### 符号

- __FILE__, viii
- __device__, 260
- __global__, 256, 257, 262
- __CL_ENABLE_EXCEPTIONS, 53, 114, 128, 197
- __CL_USER_OVERRIDE_ERROR_STRINGS, 54
- attribute__, 191
- device__, 259
- global__, 253, 256, 259
- host__, 259
- __kernel, viii, 81, 90

### A

- Albert Einstein, vii
- AMD, 39
- application
  - 在 OpenCL 中, 32
  - OpenCL 示例, 106
- atomic_inc, 99

### B

- barrier, 8, 73, 74, 95, 192, 233
  - OpenMP 8
- barrier, 94, 95, 160, 192, 232–234
- Blender, viii
- blockDim, 256
- blockDim, 256
- blockIdx, 256
- blockDim, 256
- broadcast
  - MPI, 2
- Buffer Object, 32
- build log, 107

### C

- calloc, 252
- Cartesian, 2
- CGM, 15, 19, 20, 24–26, 122, 139, 142, 169–171, 173, 177–182, 274
- chromosome, 221

### cl... constants:

- ... __khr_fp64, 153
- ... __khr_gl_sharing, 195, 201

### cl... functions:

- ... BuildProgram, 85, 106, 109, 137, 157, 282
- ... CreateBuffer, 75, 112, 127, 135, 282
- ... CreateCommandQueue, 56, 110, 134
- ... CreateContext, 46, 106
- ... CreateContextFromType, 45, 47, 104, 134
- ... CreateKernel, 87, 137
- ... CreateKernelFromIL, 87, 208, 209
- ... CreateKernelsInProgram, 86, 87
- ... CreateProgramWithBinary, 106–108
- ... CreateProgramWithSource, 82, 106, 137, 281
- ... EnqueueAcquireGLObjects, 213–215
- ... EnqueueCopyBuffer, 78, 79
- ... EnqueueNDRangeKernel, 67, 112, 137, 159, 160, 283
- ... EnqueueReadBuffer, 77–79, 112, 127, 139, 284
- ... EnqueueReleaseGLObjects, 214
- ... EnqueueTask, 57, 80, 70
- ... EnqueueWriteBuffer, 77–79, 135
- ... Finish, 60, 61, 139
- ... FinishAll, 284
- ... flush, 40
- ... GetContextInfo, 47, 134, 282
- ... GetDeviceIds, 37, 106
- ... GetDeviceInfo, 39, 104, 108, 148, 149
- ... GetEventProfilingInfo, 62
- ... GetExtensionFunctionAddress, 150, 151
- ... GetExtensionFunctionAddressForPlatform, 150
- ... GetKernelInfo, 86, 87
- ... GetPlatformIDs, viii, 35, 45, 104, 106, 133
- ... GetPlatformInfo, 35, 36, 148
- ... GetProgramBuildInfo, 107, 282
- ... GetProgramInfo, 106, 109
- ... ReleaseCommandQueue, 113
- ... ReleaseContext, 113
- ... ReleaseEvent, 176
- ... ReleaseKernel, 113, 139
- ... ReleaseMemObject, 112, 139
- ... ReleaseProgram, 113, 139
- ... RetainEvent, 176
- ... SetKernelArg, 88, 106, 112, 137, 282
- ... WaitForEvents, 63

### cl... types:

- ... context properties, 45, 47, 201
- ... device type, 37, 43
- ... int32, 92
- ... int4, 92
- ... mem, 209
- ... profiling info, 61

### cl... constants:

- ... NullRange, 68

### cl... functions:

- ... Buffer, 76
- ... Buffer::Buffer, 76
- ... BufferGL, 208
- ... BufferGL::BufferGL, 209
- ... CommandQueue, 56
- ... CommandQueue::CommandQueue, 56
- ... CommandQueue::enqueueAcquireGLObjects, 213–215
- ... CommandQueue::enqueueCopyBuffer, 79
- ... CommandQueue::enqueueNDRangeKernel, 67
- ... CommandQueue::enqueueReadBuffer, 78, 79
- ... CommandQueue::enqueueReleaseGLObjects, 214
- ... CommandQueue::enqueueTask, 57, 59
- ... CommandQueue::enqueueWriteBuffer, 78, 79
- ... CommandQueue::finish, 60, 61
- ... CommandQueue::flush, 60
- ... Context::Context, 49
- ... Context::getInfo, 49, 50
- ... Device::getInfo, 41, 148, 149, 166
- ... Event::getProfilingInfo, 63
- ... Event::setCallback, 175
- ... Event::wait, 63
- ... Kernel::getInfo, 86, 87
- ... Kernel::setArg, 88
- ... KernelFunctor::KernelFunctor, 166
- ... KernelFunctor::getInfo, 40
- ... Platform::getDevices, 41
- ... Platform::getInfo, viii, 40, 148
- ... Program, 82
- ... Program::build, 85
- ... Program::createKernels, 86, 87
- ... Program::Program, 82
- ... Queue::enqueueTask, 70

### cl... types:

- ... KernelFunctor, 88, 166
- ... Platform, 40
- ... Program, 40
- ... Program::Sources, 82
- ... Source, 128

### cl:... variables:

- ... KernelFunctor, 236

### CL...

- ... CONTEXT_DESTRUCTOR_CALLBACK, 175
- ... DEVICE_DOUBLE_FP_CONFIG, 91, 166
- ... DEVICE_EXTENSIONS, 149
- ... DEVICE_MAX_WORK_ITEM_DIMENSIONS, 65
- ... DEVICE_NOT_FOUND, 53
- ... DEVICE_TYPE_ACCELERATOR, 43–45, 48
- ... DEVICE_TYPE_ALL, 40, 43, 45, 48, 201
- ... DEVICE_TYPE_CPU, 43, 48
- ... DEVICE_TYPE_CUSTOM, 43, 48, 201
- ... DEVICE_TYPE_DEFAULT, 43, 48, 201
- ... DEVICE_TYPE_GPU, 43–45, 134, 201
- ... INVALID_CONTEXT, 50
- ... MEM_ALLOC_HOST_PTR, 77
- ... MEM_COPY_HOST_NO_ACCESS, 77
- ... MEM_COPY_HOST_PTR, 77, 112, 135, 282
- ... MEM_COPY_HOST_READ_ONLY, 77
- ... MEM_COPY_HOST_WRITE_ONLY, 77
- ... MEM_HOST_NO_ACCESS, 77, 112, 135
- ... MEM_HOST_READ_ONLY, 77
- ... MEM_USE_HOST_PTR, 77
- ... MEM_WRITE_ONLY, 112, 135
- ... MEM_WRITE_ONLY, 77
- ... OUT_OF_HOST_MEMORY, 50
- ... OUT_OF_RESOURCES, 50
- ... PLATFORM_EXTENSIONS, 36, 148, 149
- ... PLATFORM_PROFILE, 36
- ... PLATFORM_VERSION, 36
- ... PLATFORM_VENDOR, 109
- ... PROGRAM_BINARY_SIZES, 109
- ... PROGRAM_BUILD_LOG, 282
- ... QUEUE_OUT_OF_ORDER_EXEC_MODE_ENABLE, 58
- ... CL_PROFILING_ENABLE, 62
- ... RUNNING, 175
- ... SUBMITTED, 175
- ... SUCCESS, 50
- ... TRUE, 139

### CL... variables:

- ... DEVICE_TYPE_ACCELERATOR, 38
- ... DEVICE_TYPE_ALL, 37
- ... DEVICE_TYPE_CPU, 37
- ... DEVICE_TYPE_CUSTOM, 38
- ... DEVICE_TYPE_DEFAULT, 38
- ... DEVICE_TYPE_GPU, 38

### CLK...

- ... GLOBAL_MEM_FENCE, 95
- ... LOCAL_MEM_FENCE, 95
- Command_55
- CommandQueue, 55
- command-queue, 41, 55
- communication, 1, 3, 11, 22, 99, 269, 271–274, 277, 282

- compute capability, 247
- consistency, 73, 74, 95
- Context, 41
- context, 41
- CPU, ... constants:
  - ... COMPILER_OPTIONS, 158
  - ... MAX_COMPUTE_UNITS, 158
- crossover, 222
- CU ... LAUNCH_PARAM_BUFFER_POINTER, 266
  - ... LAUNCH_PARAM_BUFFER_SIZE, 266
  - ... LAUNCH_PARAM_END, 266
- cubin, 262
- CUDA, vii, 13, 15, 24, 88, 171, 181, 182, 236, 244–249, 251, 253–256, 259–264, 282
  - blockDim, 256, 258, 259
  - blockIdx, 256
  - compute capability, 247
  - deviceQuery, 247
  - threadIdx, 256
- CUDA, ... constants:
  - ... ERROR_NOT_FOUND, 265
  - ... ERROR_NOT_INITIALIZED, 265
- cudacc, 262
- cudaErrorMemoryAllocation, 252
- cudaGetDeviceProperties, 247
- cudaGetErrorString, 260
- cudaGetLastError, 261
- cudaMalloc, 252, 260
- cudaMemcpy, 252, 253
- cudaMemcpyDeviceToDevice, 253
- cudaMemcpyDeviceToHost, 253, 260
- cudaMemcpyHostToDevice, 253
- cudaMemcpyHostToHost, 253
- cudaSetAllocError, 261
- cudaSuccess, 252
- cutilSafeCall, 261

### D

- Data Parallel Programming Model, 65
- decode, 221
- device memory, 72
- deviceQuery, 247
- dim3, 254, 256
- double, 166, 248

### E

- EMBEDDED_PROFILE, 36
- event, 58
- event wait list, 58

### F

- finish, 179
- fitness function, 222
- float, 248
- FORTRAN, 1, 3, 4
- FPGA, vii
- FULL_PROFILE, 36

### G

- gcc, 262
- get_global_id, 65, 66, 68, 106, 136, 280
- get_global_offset, 66
- get_global_size, 66
- get_group_id, 66
- get_local_id, 65, 66, 68
- get_local_size, 66
- get_num_groups, 66
- get_work_dim, 67
- gl, ... functions:
  - ... BindBuffer, 196, 199, 206, 219
  - ... BindTexture, 206, 207, 216, 220
  - ... BufferData, 196, 200, 206
  - ... ClearColor, 200
  - ... DeleteBuffers, 196, 200, 219
  - ... DeleteTextures, 220
  - ... Enable, 200
  - ... Finish, 219
  - ... Flush, 214
  - ... GenBuffers, 196, 199, 206
  - ... GenTextures, 206, 207
  - ... LoadIdentity, 200, 201
  - ... MatrixMode, 200, 201
  - ... Ortho, 200, 201
  - ... PixelStore, 206, 207
  - ... TexParameteri, 207
  - ... TexSubImage2D, 216, 217
  - ... Viewport, 200, 201
- GL, ... constants:
  - ... ARRAY_BUFFER, 206
  - ... LINEAR, 207
  - ... NEAREST, 207
  - ... RGBA, 207
  - ... UNSIGNED_BYTE, 208
- Global ID, 26
- gridDim, 265

### H

- HPC, vii
- HPCwire, 275

### I

- individual, 222


- 互连
  - 计算机, 27, 269
- 处理器, 1
- 处理器, 27

## K
- 内核, 81
- 内核, 11–14, 16, 17, 24, 28–32, 35, 41, 43, 44, 55, 57–59, 61, 65–71, 73, 75–77, 80–82, 85–94, 96, 97, 99, 100, 103, 106–109, 112–116, 121–124, 126, 127, 129, 130, 132, 135–144, 155–163, 165–167, 175–176, 177–183, 185–191, 193, 195, 207, 208, 209, 211–213, 215, 217, 218, 226, 228–230, 232–233, 234–236, 238–241, 248, 253, 255–257, 259–264, 264–266, 274, 275, 280, 282–284
  - 内核位图, 80, 86, 90, 106
- 内核对象, 81
- Khronos组织, vii, viii, 13, 28, 150

## L
- 长度, 213
- 本地ID, 65
- 循环, 2, 6–8, 29, 47, 50, 100, 120, 123, 132, 135, 140, 142, 156, 175, 183, 191, 218, 219, 226, 230, 233–235, 240, 260, 279, 280

## M
- make, 286
- malloc, 252
- 矩阵乘法, 279
- mem_fence, 95
- 内存池, 72
- 内存区域, 72
- MPI, vi, 1–4, 9, 11, 13, 65, 270, 277
  - 聚集, 2
  - 消息, 1–3
  - 性能, 3
  - 进程, 1
  - 分散, 2
- 突变, 222

## N
- NDRange, 65, 100
- new, 252
- 归一化, 92
- 归一化, 93
- NULL, 252
- nvcc, 249, 262
- NVIDIA, vii, 12, 13, 15, 19, 24, 33, 39, 85, 171, 181–183, 244–247, 249, 251, 260, 270, 275

## O
- OpenCL
  - 应用, 18, 25
  - CGM结果, 24, 25
  - 组件, 16, 17
  - CUDA, 13
  - 目标, 13
  - 历史, 13
  - 初始化, 1, 9, 11, 12
  - 内核, 17
  - 机器, 25
  - 前言, vii
  - SAXPY, 122, 123
  - SAXPY内核, 123
  - 与MPI, 277
- OpenCL编译器, 32
- OpenCL平台层, 32
- OpenCL前言, vii
- OpenCL运行时, 32
- OpenMP, vii, 1, 3–9, 11–13, 44, 277

## P
- 并行性, 3, 7, 9, 10, 13, 22, 28, 30, 32, 70, 142, 155, 260, 272, 274, 277
- PBO, 203, 205, 206, 208, 209, 216, 217, 220
- 表现型, 222
- 平台, 35
- 平台
  - OpenCL术语, 34
- 种群, 222
- 程序, 167
- 打印, 155
- 进程, 14, 16
  - 自动, 180, 181
  - CGM, 24
  - 编译, 107, 109, 115, 124, 259, 262, 282
  - 上下文初始化, 39
  - CUDA SAXPY, 255
  - 分叉与合并, 5
  - HTML, 181
  - 安装, 246
  - 矩阵, 11
  - MPI, 1–3
  - OpenCL内核, 123
  - OpenCL工作项, 65
  - 并行求和, 96, 97
  - 图片, 195, 209, 218, 219
  - 预处理器, 118, 128, 236
  - 队列, 112
  - 解决方案, 4
  - 传输, 252
  - 向量, 256
  - 工作偏移, 70
- 程序, 92, 81
- 程序对象, 82

## R
- 秩
  - MPI, 1–3, 11
  - OpenCL, 65
- read_mem_fence, 95
- 宽松一致性, 73
- reqd_work_group_size, 191

## S
- SAXPY, 3, 19, 21, 23, 24, 122–124, 126, 128, 130–132, 136, 138, 249, 251, 252, 254, 256, 260, 262–266
  - 定义, 2
  - MPI, 2
- SAXPY, 132
- SDL
  - GL_DOUBLEBUFFER, 199
  - OPENGL, 199
- SDL函数:
  - 延迟, 219
  - FreeSurface, 220, 221
  - GL_GetProcAddress, 199
  - GL_SetAttribute, 198, 199
  - GL_SwapBuffers, 219
  - 初始化, 198, 199
  - 锁定, 218, 219
  - 退出, 220
  - 设置视频模式, 199
- 选择, 222
- size_t, 284
- 标本, 222
- 剖析, 180
- 同步, 3, 8, 30, 41, 60, 73–75, 79, 94, 95, 99, 121, 135, 137, 139, 156, 170, 173, 174, 179, 192, 214, 215, 231, 241, 284

## T
- Tesla
  - 2070, 253
  - C1060, 253
  - threadIdx, 256, 260
- 任务并行编程模型, 70

## U
- ULP, 164

## V
- vload3, 92
- vloadn, 92
- void, 90, 255
- vstore3, 92
- vstoren, 93

## W
- write_mem_fence, 95
