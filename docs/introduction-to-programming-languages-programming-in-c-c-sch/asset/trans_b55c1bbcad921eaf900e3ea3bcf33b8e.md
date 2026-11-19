

![](img/2d62ff58ee858b9744f03ead2bbceaf2_419_0.png)

### 图 A.6. 游戏设施的组织。

```
// This program implements the organization in figure A.5. The teams (data)
// are preloaded in the memory locations 21, 22, 23, 24, 25, 26, 27, 28.
// round 1, four matches
load R1, mem[21] // load the content in memory location 21 into R1
load R2, mem[22] // load the content in memory location 22 into R2
match R1, R1, R2 // call procedure match. The winner is put back into
R1
load R3, mem[23] // load the content in memory location 23 into R3
load R4, mem[24] // load the content in memory location 24 into R4
match R3, R3, R4 // call procedure match. The winner is put back into
R3
load R5, mem[25] // load the content in memory location 25 into R5
load R6, mem[26] // load the content in memory location 26 into R6
match R5, R5, R6 // call procedure match. The winner is put back into
R5
load R7, mem[27] // load the content in memory location 27 into R7
load R8, mem[28] // load the content in memory location 28 into R8
match R7, R7, R8 // call procedure match. The winner is put back into
R7
// round 2, two matches
match R1, R1, R3 // two winners in round 1 play and put winner in R1
match R5, R5, R7 // other two winners in round 1 play and put winner in
R5
// round 3, one match, and store the final result
match R1, R1, R5 // two winners in round 2 play and put winner in R1
store R1, mem[20] // store the champion in memory location 20
// the "match" instruction is implemented as a procedure
```

```
match(Z, X, Y): // match procedure needs 3 parameters
if X > Y branch G // if X > Y, then jump to label G below
move Z Y // Y is greater than X, put Y in Z
branch L // unconditionally jump to L
G: move Z X // X is greater than Y, put X in Z
L: return Z // The larger value is put in Z
```

## A.3 子程序与栈上的局部变量

当今大多数操作系统都支持多任务处理。子程序（过程或函数）在完成前可能会被中断，并由第二个调用者调用（可重入）。子程序也可能调用自身（递归）。在这两种情况（可重入）和（递归）中，子程序都需要为每次执行提供独立的工作区（局部变量）。换句话说，每次调用子程序时，都必须创建一个新的工作区。事实上，在汇编语言层面，调用是可重入还是递归调用并没有区别。

在汇编语言层面，局部变量通过栈中的 **堆栈帧** 实现，并通过 **帧指针** 访问。栈通常是一块内存。如图 A.7 所示，栈通过栈指针 sp 访问。栈指针通常存储在寄存器中。当调用子程序时，返回地址（即子程序调用处的下一条指令的地址）会被存入栈中，并递增 sp。然后会创建一个堆栈帧（一块内存），并使用一个寄存器作为帧指针 fp 来访问帧中的内存位置。下面的代码说明了子程序调用的过程：

```
stack[sp] = PC; // store return address onto stack. PC: program counter.
sp++; // increment stack pointer
fp = sp; // set frame pointer
sp = frame_size; // create frame of frame_size
```

然后，如图 A.7 所示，我们在 stack[fp] 和 stack[fp+frame_size] 之间拥有用于局部变量的内存空间。当子程序完成并返回到调用程序时，将执行以下操作以将栈恢复到子程序调用前的状态：

```
sp = fp; // deallocate the stack frame
PC = stack[--sp] // restore the PC and thus
// the control will return to the caller
```

为了支持可重入和递归子程序调用，上述的帧创建和删除操作可以重复执行，从而在栈上创建嵌套帧，如图 A.8 所示。

事实上，与每次重入（递归）关联的帧指针值将存储在其堆栈帧中，因此无论子程序被调用多少次，我们只需要一个寄存器来存放帧指针。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_421_0.png)

### 图 A.7. 为子程序中的局部变量创建堆栈帧。

总结一下，本附录讨论了以下问题：

- 计算机系统的主要组件和基本计算机体系结构。
- 如何在不同体系结构上编写汇编语言程序以及如何编写命令式程序：将数据存储在内存中，将数据移入寄存器，在 ALU 中操作数据，将结果放回寄存器，最后将数据存回内存。
- 基于加载-存储体系结构的汇编语言程序示例。
- 子程序调用的过程，以及如何在子程序的可重入和递归场景中为局部变量创建堆栈帧。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_421_1.png)

### 图 A.8. 子程序的多次重入。

## 附录 B

## 支持 C、C++、Scheme 和 Prolog 的编程环境

操作系统是人与计算机之间的接口。它监督计算机的操作，包括存储和检索文件（文件管理系统）、调度程序执行以及协调程序执行。它还通过运行不同的编译器、链接器和运行时来支持计算机程序的开发环境。在本附录中，我们将讨论 Unix/Linux 和 Windows 操作系统，以及本书中讨论的 C、C++、C#、Scheme 和 Prolog 的编程环境。

## B.1 操作系统简介

没有软件的计算机系统是无用的。软件大致可分为两类：控制计算机本身运行的系统程序，以及为用户解决问题的应用程序。

最基本的系统程序是操作系统，它管理所有系统资源，并为应用程序的编写和执行提供基础。操作系统的目标是提供一个环境，使用户能够以方便且高效的方式执行程序。

最初，操作系统被定义为 **单体资源管理器**。根据这一定义，计算机被视为一组资源（如处理器、内存、设备和文件），这些资源需要在竞争任务或作业之间进行复用。在此背景下，操作系统解决的主要问题是资源的有序共享和保护：提供计算任务共享公共机器资源，同时保证任务之间必要的相互保护。共享和保护的控制基于对资源使用情况的详细状态信息的维护。操作系统必须不断更新状态信息，并在一个大型单体程序中跟踪所有资源。

随着计算机容量和应用领域的增长，计算机资源需要更复杂的管理，资源使用情况和状态信息的维护与同步变得越来越复杂。设计为单体资源管理器的操作系统变得越来越难以处理、难以理解、难以维护和难以测试。

较新的操作系统被视为对硬件的 **扩展**，为用户提供 **虚拟机**。计算机系统被视为结构化的资源类，每类资源由一组独立的程序管理。

将操作系统视为一组将真实资源转换为虚拟资源的软件模块的概念推广开来，可以将整个操作系统视为一段软件，它将真实计算机（包括所有资源）转换为由虚拟资源组成的虚拟机，如图 B.1.(a) 所示。从这个角度看，操作系统只不过是计算机硬件的软件扩展，使硬件更易于用户编程。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_423_0.png)

图 B.1. 计算机系统和操作系统。

在图 B.1.(b) 中，详细阐述了操作系统的层次。操作系统的核心是其内核。不同的设备管理器和驱动程序构建在内核之上。可以在管理器和驱动程序之上构建不同的中间件，以促进不同类型应用程序的通信和执行。操作系统 shell 便于人机交互界面。

- **内核**：执行基本所需功能，包括磁盘文件管理、内存管理以及用于任务调度和分发的处理器管理。操作系统的内核不可替换。
  - **文件管理器**：它管理二级存储（通常是磁盘）中的目录（或文件夹）。它允许用户创建、删除、更改目录并访问目录中的文件。文件通过目录路径访问：目录中目录的序列。例如，DOS（磁盘操作系统）基本上是一个文件管理器，因为 shell 和其他内核管理器非常简单。DOS 一次运行一个程序，因此内存管理器很简单。
  - **内存管理器**：它为主内存中的每个程序分配空间。它可以通过虚拟内存创造计算机比实际拥有更多内存的错觉。它在主内存和二级存储（磁盘）之间来回移动数据块（页）。在多任务和多处理器系统中，内存管理器很复杂。为了提高内存访问速度，计算机系统还使用缓存来缓冲频繁访问的数据。
  - **任务调度器和分发器**：图 B.2 显示了操作系统中任务状态和状态转换的示例。任务调度器将新任务添加到任务队列并从队列中删除已完成的任务。分发器控制任务表（就绪状态的任务）中任务的时间片分配。其他状态转换可以在任务程序中控制。

- **设备管理器和驱动程序**负责连接到计算机系统的外围设备，例如打印机、显示器、鼠标、键盘等。用户可以安装和卸载外围设备及其驱动程序。

- **中间件**：是安装的软件包，用于将通用操作系统映射到更特定用途的系统。嵌入式系统通常通过安装中间件来实现，以将嵌入式应用程序映射到其传感器和执行器。例如，VIPLE 中间件安装在 Linux 操作系统上，以促进通信和数据解释之间

