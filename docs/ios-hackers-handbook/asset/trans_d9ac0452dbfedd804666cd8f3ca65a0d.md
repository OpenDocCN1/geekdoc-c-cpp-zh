

## 面向返回编程

从 iOS 2.0 版本开始，数据执行防护（DEP）默认对设备上运行的所有应用程序启用。因此，要实现任意代码执行，唯一可行的解决方案是面向返回编程（ROP）。尽管此技术并非 ARM 所独有，但与该架构相关的一些特殊挑战值得探讨。此外，与其他平台通常将 ROP 用作禁用不可执行位的支点不同，在 iOS 上整个有效载荷都需要使用 ROP 编写，因为无法从用户空间禁用 DEP 或代码签名。

因为使用 ROP 意味着你依赖于应用程序地址空间中已存在的代码来编写有效载荷，因此有必要同时理解 ARM 架构基础和 iOS 上使用的调用约定。

本章探讨成功编写 ROP 有效载荷所需的概念。我们首先描述如何手动将现有应用程序片段链接在一起以创建连贯的有效载荷。之后，我们剖析自动化该过程的可能方法，以避免查找代码片段并将其链接这一昂贵且繁琐的任务。我们还展示并分析了一些在实际漏洞利用中使用的 ROP 有效载荷示例，用于链接多个漏洞利用，或执行特定任务，例如使手机振动或外泄 SMS 数据库。

最后，我们讨论哪种测试场景最适合在 iPhone 上进行 ROP 开发，同时考虑沙盒限制和 ASLR。

## ARM 基础

ARM 是一种精简指令集（RISC）架构，意味着它只有很少的指令和许多通用寄存器。总共有 16 个寄存器，标识为 R0–R15。通常，最后三个寄存器具有特殊值和特殊名称。R13 称为 SP（堆栈指针寄存器），R14 称为 LR（链接寄存器），R15 称为 PC（程序计数器）。与 x86 不同，所有这些寄存器都是完全通用的，例如，可以将任意值移动到 PC 并更改程序流程。同样，从 PC 读取以确定当前正在执行的指令也是完全可以接受的。

ARM 有两种不同的执行模式，ARM 和 Thumb。从 ARMv7 开始，引入了一种称为 Thumb-2 的第三种模式。ARM 模式和 Thumb 模式的主要区别在于，Thumb 指令为 16 位（调用操作码除外，仍为 32 位），而在 ARM 模式下所有指令均为 32 位。Thumb-2 指令是 16 位和 32 位的混合。这种设计确保 Thumb 代码可以执行 ARM 代码能执行的所有操作（例如，异常处理和访问协处理器）。

为了让处理器知道它正在执行 ARM 代码还是 Thumb 代码，使用了一个简单的约定。如果正在执行的地址的最低有效位等于 1，处理器期望执行 Thumb 代码；否则，它期望执行 ARM 代码。更正式地说，当 CPSR 中的 T 位为 1 且 CPSR 中的 J 位为 0 时，处理器期望执行 Thumb 代码。

ARM 模式和 Thumb 模式在表达能力上大多等价，但其助记符不同。分析 ARM 处理器上所有可用指令超出了本章的范围，但我们会剖析其中一些指令，因为它们在本章中经常被使用。

## iOS 调用约定

在涉及 ROP 时，最需要理解的是目标操作系统的调用约定。

iOS 使用 ARM 标准调用约定。前四个参数使用通用寄存器 R0–R3 传递，任何额外参数都会被压入堆栈。返回值存储在 R0 寄存器中。

在 ARM 指令集中，有几种调用函数和更改执行流程的方法。除了手动将 PC 设置为所选值之外，最简单的方法是通过 B（分支）指令。该指令只是将 PC 更改为第一个操作数指定的地址。

如果要返回到调用后的下一条指令，则需要 BL（带链接的分支）指令。事实上，它不仅将 PC 设置为第一个操作数指定的地址，还将返回地址存储在 LR 寄存器中。

如果要跳转的地址存储在寄存器中，可以使用 BX 指令。该指令仅更改执行流程，而不在任何地方存储返回地址。

与 BL 类似，BLX 指令执行作为第一个操作数传递的寄存器中存储的地址，并将返回地址存储在 LR 寄存器中。

一般来说，ARM 编译的函数非常常见的结尾是以 BX LR 结尾的尾声以返回到调用函数。或者，函数可能将 LR 的值压入堆栈，然后在返回时将其弹出到 PC 寄存器中。

## 系统调用调用约定

开发 ARM 有效载荷时另一个至关重要的概念是系统调用在 ARM 上（特别是在 iOS 上）是如何调用的。从历史上看，系统调用一直是漏洞利用编写者的好帮手，原因有二。首先，它们允许漏洞利用执行有用且强大的操作，而无需构建库调用通常需要的抽象数据类型。例如，考虑从文件读取数据这一简单操作。你可以使用 fread() 从文件中读取，并执行类似以下的操作：

```
fread(mybuf, sizeof(mybuf) -1, 1, filestream);
```

其中 mybuf 是一个 C 缓冲区，filestream 是指向 FILE 结构的指针，该结构如下所示：

```
typedef struct _stdio {
    unsigned char *_p;    /* current position in (some) buffer */
    int     _r;    /* read space left for getc() */
    int     _w;    /* write space left for putc() */
    short   _flags;    /* flags, below; this FILE is free if 0 */
    short   _file;    /* fileno, if Unix descriptor, else -1 */
    struct  _sbuf _bf;    /* the buffer (at least 1 byte, if !NULL) */
    int     _lbfsize;    /* 0 or -bf._size, for inline putc */

    /* operations */
    void    *_cookie;    /* cookie passed to io functions */
    int     (*_close)(void *);
    int     (*_read) (void *, char *, int);
    fpos_t  (*_seek)(void *, fpos_t, int);
    int     (*_write)(void *, const char *, int);

    /* separate buffer for long sequences of ungetc() */
    struct  _sbuf _ub;    /* ungetc buffer */
    struct  _sFILE *_extra;    /* additions to FILE to not break ABI */
    int     _ur;    /* saved _r when _r is counting ungetc data */

    /* tricks to meet minimum requirements even when malloc() fails */
    unsigned char _ubuf[3];    /* guarantee an ungetc() buffer */
    unsigned char _nbuf[1];    /* guarantee a getc() buffer */

    /* separate buffer for fgetln() when line crosses buffer boundary */
struct __buf_lb;
/* buffer for fgetln() */

/* Unix stdio files get aligned to block boundaries on fseek() */
int _blksize;
/* stat.st_blksize (may be: -_bf_size) */
fpos_t _offset;
/* current lseek offset (see WARNING) */
) FILE;
```

攻击者在编写 shellcode 时需要将这样的结构保留在内存中。这通常很麻烦，而且并非真正需要，因为关于文件所需的唯一信息是文件描述符，一个整数。因此，攻击者从历史上更倾向于使用系统调用：

```
read(filedescription, mybuff, sizeof(mybuff) - 1);
```

其中所需的唯一信息是文件描述符（一个整数）。

系统调用对漏洞利用编写者如此有吸引力的第二个原因是，你可以调用系统调用而无需担心库加载地址和随机化。此外，无论应用程序地址空间中加载了哪些库，它们都可用。事实上，系统调用允许用户空间应用程序通过所谓的陷阱调用驻留在内核空间的代码。每个可用的系统调用都有一个与之关联的编号，内核需要知道该编号才能知道调用哪个函数。对于 iPhone，系统调用编号存储在 SDK 中的相对路径：/usr/include/sys/syscall.h。

熟悉 x86 的人知道，系统调用通常通过将系统调用编号存储在 EAX 中，然后使用汇编指令 int 0x80 来调用，这会触发陷阱 0x80，该陷阱负责处理系统调用的调用。

在 ARM 上，调用约定是像正常调用一样存储参数。之后，系统调用编号存储在 R12 寄存器中，要调用它，使用汇编指令 svc。

在涉及面向返回编程时，有必要拥有库的地址来查找可用的 svc 指令，因为通常只有库函数使用系统调用。

## ROP 简介

尽管如今谈论 ROP 仿佛是某种新事物已经很常见，但其历史可以追溯到 1997 年，当时一位名为 Solar Designer 的安全研究人员首次发布了一个使用一种被称为“返回到 libc”的技术的漏洞利用。

自 1997 年以来，情况发生了巨大变化，如今的 ROP 比过去更加复杂、强大和有用。尽管如此，要充分理解 ROP 是什么以及它如何工作，返回到 libc 是完美的起点。

Solar Designer 技术背后的想法非常简单，尽管在当时具有革命性。如果你的 shellcode 所做的只是生成一个 shell，而为此你已经有一个可用的库函数，为什么还要编写额外的代码？一切都已经在那里了！

