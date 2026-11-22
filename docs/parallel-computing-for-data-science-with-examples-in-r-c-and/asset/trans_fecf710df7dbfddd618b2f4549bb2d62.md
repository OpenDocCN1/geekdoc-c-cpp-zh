

## 第 2 章

## “我的程序为什么这么慢？”：速度的障碍

Here is an all-too-common scenario: An analyst acquires a brand new multicore machine, capable of wondrous things. With great excitement, he codes up his favorite large problem on the new machine—only to find that the parallel version runs more slowly than the serial one. What a disappointment!

这是一个再常见不过的场景：一位分析师购买了一台全新的多核机器，能够完成惊人的工作。他兴致勃勃地在新机器上编写他最喜欢的大型问题——却发现并行版本比串行版本运行得更慢。多么令人失望！

Though we are no doubt eager to get to some more code, a firm grounding in the infrastructural issues will prove to be quite valuable indeed, hence the need for this chapter. These issues will arise repeatedly in the rest of the book. If you wish, you could skip ahead to the other chapters now, and come back to this one as the need arises, but it’s better if you go through it now. So, let’s see what factors can lead to such a situation in which our hapless analyst above sees his wonderful plans go awry.

尽管我们无疑渴望尽快进入更多代码，但对基础设施问题有扎实的了解确实非常有价值，因此有必要有本章。这些问题在本书余下部分会反复出现。如果你愿意，现在可以跳到其他章节，需要时再回来看这一章，但最好现在就通读一遍。那么，让我们看看哪些因素会导致上述不幸的分析师看到他美好的计划落空。

### 2.1 Obstacles to Speed

### 2.1 速度的障碍

Let’s refer to the computational entities as _processes_, such as the workers in the case of snow. There are two main performance issues in parallel programming:

让我们将计算实体称为 _进程_，例如雪花案例中的工人。并行编程中有两个主要的性能问题：

- Communications overhead: Typically data must be transferred back and forth between processes. This takes time, which can take quite a toll on performance.

- 通信开销：通常数据必须在进程之间来回传输。这需要时间，会对性能造成相当大的影响。

In addition, the processes can get in each other's way if they all try to access the same data at once. They can collide when trying to access the same communications channel, the same memory module, and so on. This is another sap on speed.

此外，如果所有进程都试图同时访问相同的数据，它们可能会互相妨碍。当它们试图访问相同的通信通道、相同的内存模块等时，可能会发生冲突。这也是速度的另一种消耗。

The term granularity is used to refer, roughly, to the ratio of computation to overhead. Large-grained or coarse-grained algorithms involve large enough chunks of computation that the overhead isn't much of a problem. In fine-grained algorithms, we really need to avoid overhead as much as possible.

粒度一词大致用于指计算与开销的比率。大粒度或粗粒度算法涉及足够大的计算块，使得开销不是大问题。在细粒度算法中，我们确实需要尽可能避免开销。

- Load balance: As noted in the last chapter, if we are not careful in the way in which we assign work to processes, we risk assigning much more work to some than to others. This compromises performance, as it leaves some processes unproductive at the end of the run, while there is still work to be done.

- 负载均衡：如前一章所述，如果我们在分配工作给进程时不够小心，就有可能给某些进程分配远多于其他进程的工作。这会影响性能，因为在运行结束时，有些进程无所事事，而仍有工作未完成。

There are a number of issues of this sort that occur generally enough to be collected into this chapter, as an "early warning" of issues that can arise. This is just an overview, with details coming in subsequent chapters, but being forewarned of the problems will make it easier to recognize them as they are encountered.

这类问题足够普遍，足以收集到本章中，作为可能出现的问题的“早期警告”。这只是一个概述，详细内容将在后续章节中介绍，但事先了解这些问题将使在遇到它们时更容易识别。

### 2.2 Performance and Hardware Structures

### 2.2 性能与硬件结构

> Scorecards, scorecards! You can't tell the players without the scorecards!—old chant of scorecard vendors at baseball games

> 记分卡，记分卡！没有记分卡你就分不清球员！——棒球比赛中记分卡小贩的古老吆喝

> The foot bone connected to the ankle bone, The ankle bone connected to the shin bone.—from the children's song, "Dem Bones"

> 脚骨连着脚踝骨，脚踝骨连着胫骨。——出自儿童歌曲《Dem Bones》

The reason our unfortunate analyst in the preceding section was surprised that his code ran more slowly on the parallel machine was almost certainly due to a lack of understanding of the underlying hardware and systems software. While one certainly need not understand the hardware on an electronics level, a basic knowledge of "what is connected to what" is essential.

前一节中我们不幸的分析师惊讶于他的代码在并行机器上运行得更慢，这几乎肯定是由于缺乏对底层硬件和系统软件的理解。当然，无需在电子学层面理解硬件，但了解“什么连接到什么”的基本知识是必不可少的。

In this section, we'll present overviews of the major hardware issues, and of the two parallel hardware technologies the reader is most likely to encounter, multiprocessors and clusters¹。

本节将介绍主要硬件问题的概述，以及读者最可能遇到的两种并行硬件技术：多处理器和集群¹。

- A multiprocessor system has, as the name implies, two or more processors, i.e., two or more CPUs, so that two or more programs (or parts of the same program) can be doing computation at the same time. A *multicore* system, common in the home, is essentially a low-end multiprocessor, as we will see later. Multiprocessors are also known as *shared-memory* systems, since they indeed share the same physical RAM.

顾名思义，多处理器系统有两个或多个处理器，即两个或多个 CPU，因此两个或多个程序（或同一程序的部分）可以同时进行计算。*多核*系统在家庭中很常见，本质上是一种低端多处理器，我们将在后面看到。多处理器也称为*共享内存*系统，因为它们确实共享相同的物理 RAM。

These days, almost any home PC or laptop is at least dual core. If you own such a machine, congratulations, you own a multiprocessor system!

如今，几乎任何家用 PC 或笔记本电脑至少都是双核的。如果你拥有这样的机器，恭喜你，你拥有一个多处理器系统！

You are also to be congratulated for owning a multiprocessor system if you have a fairly sophisticated video card in your computer, one that can serve as a *graphics processing unit*. GPUs are specialized shared-memory systems.

如果你的电脑里有一块相当高级的显卡，可以充当*图形处理单元*，那么拥有多处理器系统也值得恭喜。GPU 是专用的共享内存系统。

- A cluster consists of multiple computers, each capable of running independently, that are networked together, enabling their engaging in a concerted effort to solve a big numerical problem.

集群由多台计算机组成，每台都能独立运行，通过网络连接在一起，使它们能够共同努力解决大型数值问题。

If you have a network at home, say with a wireless or wired router, then congratulations, you own a cluster²

如果你在家里有一个网络，比如带有无线或有线路由器，那么恭喜你，你拥有一个集群²

I emphasize the “household item” aspect above, to stress that these are not esoteric architectures, though of course scale can vary widely from what you have at home to far more sophisticated and expensive systems, with quite a bit in between.

我上面强调“家用物品”方面，是为了强调这些并非晦涩难懂的架构，尽管规模当然可以从你家里的设备到更复杂、更昂贵的系统有很大差异，中间还有很多。

The terms *shared-memory* and *networked* above give clues as to the obstacles to computational speed that arise, which are key. So, we will first discuss the high-level workings of these two hardware structures, in Sections 2.3 and 2.4.

上面的*共享内存*和*联网*术语为计算速度出现的障碍提供了线索，这至关重要。因此，我们将首先在 2.3 节和 2.4 节中讨论这两种硬件结构的高级工作原理。

We’ll then explain how they apply to the overhead issue with our two basic platform types, multicore (Section 2.5.1.1) and cluster (Section 2.5.1.2). We’ll cover just enough details to illustrate the performance issues discussed later in this chapter, and return for further details in later chapters.

然后我们将解释它们如何应用于我们两种基本平台类型（多核（第 2.5.1.1 节）和集群（第 2.5.1.2 节））的开销问题。我们将涵盖足够的细节来说明本章后面讨论的性能问题，并在后续章节中返回以获取更多细节。

### 2.3 Memory Basics

### 2.3 内存基础

Slowness of memory access is one of the most common issues arising in high-performance computing. Thus a basic understanding of memory is vital.

内存访问缓慢是高性能计算中最常见的问题之一。因此，基本了解内存至关重要。

Consider an ordinary assignment statement, copying one variable (a single integer, say) to another:

考虑一个普通的赋值语句，将一个变量（例如一个整数）复制到另一个变量：

```
y = x
```

Typically, both x and y will be stored somewhere in memory, i.e., RAM (Random Access Memory). Memory is broken down into bytes, designed to hold one character, and words, usually designed to contain one number. A byte consists of eight bits, i.e., eight 0s and 1s. On typical computers today, the word size is 64 bits, or eight bytes.

通常，x 和 y 都将存储在内存中的某个位置，即 RAM（随机存取存储器）。内存被分解为字节，设计用于容纳一个字符，以及字，通常设计用于包含一个数字。一个字节由八位组成，即八个 0 和 1。在当今典型的计算机上，字长为 64 位，即八个字节。

Each word has an ID number, called an address. (Individual bytes have addresses too, but this will not concern us here.) So the compiler (in the case of C/C++/FORTRAN) or the interpreter (in the case of a language like R), will assign specific addresses in memory at which x and y are to be stored. The above assignment will be executed by the machine's copying one word to the other.

每个字都有一个 ID 号，称为地址。（单个字节也有地址，但这里不涉及。）因此，编译器（在 C/C++/FORTRAN 的情况下）或解释器（在 R 等语言的情况下）将在内存中分配特定地址来存储 x 和 y。上述赋值将由机器执行，将一个字复制到另一个字。

A vector will typically be stored in a set of consecutive words. This will be the case for matrices too, but there is a question as to whether this storage will be row-by-row or column-by-column. C/C++ uses row-major order: First all of the first row (called row 0) is stored, then all of the second row, and so on. R and FORTRAN use column-major order, storing all of the first column (named column 1) etc. So, for instance, if z is a 5 x 8 matrix in R, then z[2,3] will be in the 12th word (5+5+2) in the portion of memory occupied by z. These considerations will affect performance, as we will see later.

向量通常存储在一组连续的字中。矩阵也是如此，但问题是这种存储是按行还是按列进行。C/C++ 使用行优先顺序：首先存储第一行（称为第 0 行）的所有内容，然后存储第二行的所有内容，依此类推。R 和 FORTRAN 使用列优先顺序，存储第一列（称为第 1 列）的所有内容等。例如，如果 z 是 R 中的 5 x 8 矩阵，那么 z[2,3] 将位于 z 所占内存部分的第 12 个字（5+5+2）。这些考虑因素将影响性能，我们将在后面看到。

Memory access time, even though measured in tens of nanoseconds—billionths of a second—is slow relative to CPU speeds. This is due not only to electronic delays within the memory chips themselves, but also due to the fact that the pathway to memory is often a bottleneck. More on this below.

内存访问时间，即使以几十纳秒（十亿分之一秒）来衡量，相对于 CPU 速度也很慢。这不仅是由于内存芯片内部的电子延迟，还因为通往内存的通道往往是瓶颈。关于这一点将在下面详细说明。

### 2.3.1 Caches

### 2.3.1 缓存

A device commonly used to deal with slow memory access is a cache. This is a small but fast chunk of memory that is located on or near the processor chip. For this purpose, memory is divided into blocks, say of 64 bytes each. Memory address 1200, for instance, would be in block 18, since 1200/64 is equal to 18 plus a fraction. (The first block is called Block 0.)

一种常用于处理内存访问缓慢的设备是缓存。这是一小块位于处理器芯片上或附近的快速内存。为此，内存被分成块，例如每块 64 字节。例如，内存地址 1200 将位于块 18，因为 1200/64 等于 18 加一个分数。（第一个块称为块 0。）

The cache is divided into lines, each the size of a memory block. At any given time, the cache contains local copies of some blocks of memory, with the specific choice of blocks being dynamic—at some times the cache will contain copies of some memory blocks, while a bit later it may contain copies of some other blocks.³

缓存被分成行，每行的大小与内存块相同。在任何给定时间，缓存都包含一些内存块的本地副本，具体选择的块是动态的——有时缓存会包含某些内存块的副本，而稍后可能包含其他一些块的副本。³

If we are lucky, in most cases, the memory word that the processor wishes to access (i.e., the variable in the programmer’s code she wishes to access) already has a copy in its cache—a cache hit. If this is a read access (of x in our little example above), then it’s great—we avoid the slow memory access.

如果我们幸运的话，在大多数情况下，处理器希望访问的内存字（即程序员代码中她希望访问的变量）在其缓存中已经有一个副本——缓存命中。如果这是读取访问（如上例中的 x），那就太好了——我们避免了缓慢的内存访问。

On the other hand, in the case of a write access (to y above), if the requested word is currently in the cache, that’s nice too, as it saves us the long trip to memory (if we do not “write through” and update memory right away, as we are assuming here). But it does produce a discrepancy between the given word in memory and its copy in the cache. In the cache architecture we are discussing here, that discrepancy is tolerated, and eventually resolved when the block in question is “evicted,” as we will see below. (With a multicore machine, cache operation becomes more complicated, as typically each core will have its own cache, thus potentially causing severe discrepancies. This will be discussed in Section 2.5.1.1.)

另一方面，在写入访问（如上例中的 y）的情况下，如果请求的字当前在缓存中，那也很好，因为它省去了去内存的长途跋涉（如果我们不“直写”并立即更新内存，如我们在此假设的那样）。但这确实会在内存中的给定字及其在缓存中的副本之间产生差异。在我们讨论的缓存架构中，这种差异是被容忍的，并且最终在相关块被“逐出”时得到解决，我们将在下面看到。（在多核机器上，缓存操作变得更加复杂，因为通常每个核心都有自己的缓存，从而可能导致严重的差异。这将在第 2.5.1.1 节中讨论。）

If in a read or write access the desired memory word is not currently in the cache, this is termed a cache miss. This is fairly expensive. When it occurs, the entire block containing the requested word must be brought into the cache. In other words, we must access many words of memory, not just one. Moreover, usually a block currently in the cache must be evicted to make room for the new one being brought in. If the old block had been written to at all, we must now write that entire block back to memory, to update the latter.⁴

如果在读取或写入访问中，所需的内存字当前不在缓存中，这被称为缓存未命中。这代价相当高。当发生这种情况时，包含所请求字的整个块必须被加载到缓存中。换句话说，我们必须访问许多内存字，而不仅仅是一个。此外，通常必须逐出缓存中当前的一个块，为即将加载的新块腾出空间。如果旧块曾经被写入过，我们现在必须将整个块写回内存，以更新后者。⁴

So, though we save memory access time when we have a cache hit, we incur a substantial penalty at a miss. Good cache design can make it so that the penalty is incurred only rarely. When a read miss occurs, the hardware makes “educated guesses” as to which blocks are least likely to be needed again in the near future, and evicts one of these. It usually guesses well, so

因此，尽管在缓存命中时我们节省了内存访问时间，但在未命中时会承受相当大的惩罚。良好的缓存设计可以使这种惩罚只很少发生。当发生读取未命中时，硬件会做出“明智的猜测”，判断哪些块在不久的将来最不可能再次被需要，并逐出其中一个。它通常猜得很准，所以

³What follows below is a description of a common cache design. There are many variations, not discussed here.
⁴There is a dirty bit that records whether we’ve written to the block, but not which particular words were affected. Thus the entire block must be written.

³下面是对常见缓存设计的描述。有许多变体，此处不予讨论。
⁴有一个脏位记录我们是否写入了该块，但不记录受影响的具体字。因此必须写入整个块。

