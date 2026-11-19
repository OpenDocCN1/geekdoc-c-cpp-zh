

具有实时约束的系统，因为它允许内存分配以恒定执行时间进行。此外，分区内存更节省空间，因为不需要为块存储分配元数据。另一方面，动态内存允许从池中进行可变大小的分配，类似于常规 `malloc()` 实现。（请参阅本章后面的“堆实现”部分，了解堆实现的内部细节。）

可使用信号量进行任务同步和互斥。Nucleus PLUS 实现的信号量是计数信号量。

任务之间存在多种通信方式。邮箱可以动态创建和删除。它们是数据传输最原始的方式。每个邮箱只能容纳一条由恰好四个 32 位字组成的单条消息。更强大的原语是管道和队列：现在可以发送由一个或多个字节（管道）或 32 位字（队列）组成的多条消息。可创建可变长度和固定长度的管道和队列；其类型在创建时定义。消息按值而非引用发送和接收；支持广播消息，所有等待来自队列消息的任务都会唤醒并接收这些消息。

Nucleus PLUS 支持的任务间信号和同步的其他概念包括事件组和信号。然而，所有这些的带宽都极其有限。

## ThreadX

ThreadX 是 Nucleus PLUS 的直接继任者；两个操作系统均由同一位软件工程师 William Lamie 编写。与 Nucleus 类似，ThreadX 以源代码形式分发给被许可方，但由另一家公司——Express Logic 分发。与 Nucleus PLUS 相比，API 的复杂度显著降低，中断架构已被彻底改造。与本章描述的其他操作系统不同，Edwards C. Lamie 提供了 *实时嵌入式多线程：使用 ThreadX 和 ARM*（ISBN 1578201349 CMP, 2005），这是一本关于 ThreadX 的优秀书籍，详细介绍了其实现。由于这一事实及其与 Nucleus PLUS 的密切关系，我们不在本章进一步描述其特性。

## REX/OKL4/Iguana

实时执行系统（REX）是高通为其移动台调制解调器（MSM）产品开发的实时操作系统。它被运行在 MDM6x60 芯片上的高级移动用户软件（AMSS）使用。从 2006 年底开始，高通对其蜂窝协议栈进行了重大设计创新：一个基于 L4 的微内核 OKL4 被置于 REX 之下。幸运的是，某些版本的 OKL4 可免费获取源代码形式，这大大简化了对 AMSS 的分析。

OKL4 仅是系统的微内核。操作系统的实际核心部分，例如虚拟内存管理和进程管理，是在 Iguana（一个 L4 服务器）中实现的，其源代码可免费获取。Iguana 和 L4 中的执行单元称为线程。事实上，Iguana 线程即 L4 线程，可以通过 L4 API 以及 Iguana API 进行操纵。

Iguana 使用单一地址空间以实现高效的数据共享，并采用每进程保护域来强制执行其安全策略。保护域可视作传统操作系统中进程的等价物，并定义进程可以访问哪些资源。

内存段是连续的虚拟页面范围；它们是 Iguana 中虚拟内存分配和保护的基本单元。内存段可以在引导时和运行时使用 memsection_create() 创建。

OKL4/Iguana 与本章讨论的其他操作系统之间的一个显著区别在于，只有操作系统而非实际应用程序（在本例中为蜂窝协议栈）以管理模式运行。AMSS（包括驱动程序）完全在用户模式下运行。

## 堆实现

本节深入探讨操作系统堆内存管理的内部机制。你应当已经对利用堆缓冲区溢出有一定了解，才能运用此处提供的信息。

## Nucleus PLUS 中的动态内存

Nucleus PLUS 使用一种简单的首次适配分配器来管理动态内存。对于使用 NU_Create_Memory_Pool() 创建的每个池，都会创建以下布局的池控制块：

```
struct dynmem_pcb
{
    void    *cs_prev;
    void    *cs_next;
    uint32_t cs_prio;
    void    *tc_tcb_ptr;
    uint32_t tc_wait_bag;
    uint32_t id;        /* magic value ["DNA"] */
    char    name[8];    /* Dynamic Pool name */
    void    *start_addr;/* Starting pool address */
    uint32_t pool_size; /* Size of pool */
    uint32_t min_alloc; /* Minimum allocate size */
    uint32_t available; /* Total available bytes */
    struct dynmem_hdr   *memory_list;   /* Memory list   */
    struct dynmem_hdr   *search_ptr;    /* Search pointer */
    uint32_t            fifo_suspend;   /* Suspension type flag */
    uint32_t            num_waiting;    /* Number of waiting tasks*/
    void                *waiting_list;  /* Suspension list */
};
```

使用 `NU_Allocate_Memory()` 分配的每个内存块都带有以下结构的头部（16 字节）：

```
struct dynmem_hdr
{
    struct dynmem_hdr   *next_blk;    /* Next memory block   */
    struct dynmem_hdr   *prev_blk;    /* Previous memory block */
    bool                is_free;      /* Memory block free flag */
    struct dynmem_pcb   *pool_pcb;    /* Dynamic pool pointer */
};
```

最初，在分配动态内存之前，至少需要使用 `NU_Create_Memory_Pool(pcb, name, start_addr, size, min_alloc, suspend_t)` 创建一个池：

- pcb — 指向池控制块的指针
- name — 池的名称，采用 ASCII 编码
- start_addr — 可用于从此池分配的内存中的第一个地址
- pool_size — 池的大小，以字节为单位
- min_alloc — 最小分配大小，以字节为单位（较小的分配将向上舍入至 min_alloc）
- suspend_t — 挂起类型（FIFO 或非 FIFO）

此池会导致 pcb 被初始化，大小为 `(pool_size - 2 * dynmem_hdr)` 的单个内存块最终位于由 `pcb->memory_list` 指向的循环列表中。

使用 `NU_Allocate_Memory(pcb, &ptr_to_allocation, size, NU_NO_SUSPEND)` 分配内存块时，将执行以下算法：

1. 使用名为 `mem_ptr` 的变量遍历由 `pcb->search_ptr` 指向的内存列表：对于每个内存块，检查 `is_free` 标志是否已设置。如果是，则令 `memblk_size = (mem_ptr->next_blk - mem_ptr - 16)`。现在检查 `memblk_size >= size`。如果满足此条件，算法已找到合适的块。
2. 如果找不到任何块，则返回错误条件或挂起任务（取决于是否允许挂起）。
3. 如果 `(memblk_size - size) > (min_alloc + 16)`，则将内存块拆分为两个块，并将空闲块重新插入列表。

使用 NU_DeallocateMemory(blk) 释放内存块时，释放函数假设 blk 前面有一个 dynmem_hdr。

dynmem_hdr 结构本身不执行任何检查，但会检查池指针是否不为 NULL，以及池控制块中的魔数是否匹配。在将块再次标记为空闲并调整池中可用字节数后，函数首先检查释放的块是否可以与其前一个块合并，然后通过查看这些块头部的 is_free 标志来检查是否可以与下一个块合并。此过程通常称为合并。这是攻击者获得所谓的无限制 write4 原语的操作，这是一种将堆缓冲区溢出转化为在内存中任意位置写入任意 32 位值的强大方式。

## ThreadX 中的字节池

ThreadX 也使用一种首次适配分配器，其工作方式与 Nucleus PLUS 中描述的非常相似；但它仍然足够独特，值得单独进行详细描述。字节池的控制块具有以下结构（摘自 tx_api.h）：

```
typedef struct TX_BYTE_POOL_STRUCT
{
    /* Define the byte pool ID used for error checking. */
    ULONG tx_byte_pool_id;
    /* Define the byte pool's name. */
    CHAR * tx_byte_pool_name;
    CHAR_PTR tx_byte_pool_name;
    /* Define the number of available bytes in the pool. */
    ULONG tx_byte_pool_available;
    /* Define the number of fragments in the pool. */
    ULONG tx_byte_pool_fragments;
    /* Define the head pointer of byte pool. */
    CHAR * tx_byte_pool_search;
    CHAR_PTR tx_byte_pool_list;
    /* Define the search pointer used for initial searching for memory
       In a byte pool */
    CHAR * tx_byte_pool_search;
    /* Save the start address of the byte pool's memory area. */
    CHAR_PTR tx_byte_pool_start;
    /* Save the byte pool's size in bytes. */
    ULONG tx_byte_pool_size;
    /* This is used to mark the owner of the byte pool during
       a search. If this value changes during the search, the local search
       pointer must be reset. */
    struct TX_THREAD_STRUCT *tx_byte_pool_owner;
    /* Define the byte pool suspension list head along with a count of
```

