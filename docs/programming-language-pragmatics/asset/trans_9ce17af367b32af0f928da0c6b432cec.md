

```
procedure parse.page(address : url)
  contact server, request page contents
  parse.html.header()
  while current.token in { "<p>" "<h1>" "<ul>" ...,
    "<background" "" "<table>" "<frameset" ... }
    case current.token of
      "<p>" : break.paragraph()
      "<h1>" : format.heading(); match( "<h1>" )
      "<ul>" : format.list(); match( "<ul>" )
      ...
      "<background" :
        a : attributes := parse.attributes()
        fork render.background(a)
      "<image" :
        a : attributes := parse.attributes()
        fork render.image(a)
      "<table" :
        a : attributes := parse.attributes()
        scan forward for "<table>" token
        token.stream s := ... -- table contents
        fork format.table(s, a)
      "<frameset" :
        a : attributes := parse.attributes()
        parse.frame.list(a)
        match( "</frameset>" )
      ...
```

```
procedure parse.frame.list
  while current.token in { "<frame" "<frameset" "<noframes>" }
    case current.token of
      "<frame" : a2 : attributes := parse.attributes()
        fork format.frame(a2)
      ...
```

图 13.13 假想 Web 浏览器中的基于线程的代码。初步而言，parse.page 子程序是 HTML 递归下降解析器的根。然而，在多种情况下，与识别结构（背景、图像、表格、帧集）相关的操作会与页面本身的持续解析并行进行。在此示例中，并发线程通过 fork 操作创建。还有一个线程可能会响应键盘和鼠标事件而执行。

调度循环的主要问题——除了任务细分和状态保存的复杂性之外——在于它隐藏了程序的算法结构。每个不同的任务（检索页面、渲染图像、遍历嵌套菜单）本可以用标准控制流机制优雅地描述，但事实是，我们必须在每个引起延迟的操作后返回到调度循环的顶部。实际上，调度循环将程序“颠倒过来”，使任务管理显式化，而任务内部的控制流隐式化。由此产生的复杂性与我们在

```
type task_descriptor = record
    -- fields in lieu of thread-local variables, plus control-flow information
    ...
ready_tasks : queue of task_descriptor
...
procedure dispatch()
    loop
        -- try to do something input-driven
        if a new event E (message, keystroke, etc.) is available
            if an existing task T is waiting for E
                continue.task(T, E)
            else if E can be handled quickly, do so
            else
                allocate and initialize new task T
                continue.task(T, E)
        -- now do something compute bound
        if ready_tasks is nonempty
            continue.task(dequeue(ready_tasks), 'ok')

procedure continue(T : task; E : event)
    if T is rendering an image
        and E is a message containing the next block of data
            continue_image_render(T, E)
        else if T is formatting a page
            and E is a message containing the next block of data
                continue.page_parse(T, E)
        else if T is formatting a page
            and E is 'ok' -- we're compute bound
                continue.page_parse(T, E)
        else if T is reading the bookmarks file
            and E is an I/O completion event
                continue.goto_page(T, E)
        else if T is formatting a frame
            and E is a push of the "stop" button
                deallocate T and all tasks dependent upon it
        else if E is the "edit preferences" menu item
            edit.preferences(T, E)
        else if T is already editing preferences
            and E is a newly typed keystroke
                edit.preferences(T, E)
    ...
```

图 13.2 假想非线程 Web 浏览器中的调度循环。continue 中的子句必须涵盖任务状态与触发事件的所有可能组合。每个子句中的代码为其任务执行下一个连贯的工作单元，并在以下情况时返回：(1) 必须等待事件，(2) 已消耗大量计算时间，或 (3) 任务完成。在返回之前，分别：代码 (1) 将任务放入一个由 dispatch 使用的字典中（该字典将等待的事件映射到正在等待它们的任务），(2) 将任务入队到 ready_tasks，或 (3) 释放任务。

尝试使用第 6.5.3 节中的迭代器对象枚举递归集合，只是更糟糕。与真正的迭代器一样，线程包将程序“正过来”，使任务（线程）的管理隐式化，而线程内部的控制流显式化。

## 13.1.2 多处理器架构

并行计算机硬件极其多样。分布式系统——我们将其视为在不同机器上运行的独立程序之间的交互——可能大如互联网，也可能小如手机组件。并行非分布式系统——我们将其视为在单台机器上运行的单个程序——仍可能非常大。例如，中国的天河二号超级计算机拥有超过 300 万个核心，消耗超过 17 兆瓦的电力，并占据 720 平方米的地板面积（约五分之一英亩）。

历史上，大多数并行但非分布式机器都是同构的——它们的处理器全部相同。近年来，许多机器添加了可编程 GPU，最初作为独立处理器，最近则作为单个处理器芯片的独立部分。虽然 GPU 的核心在内部是同构的，但它们与典型 CPU 的核心非常不同，从而导致全局异构系统。未来系统可能还有多种其他类型的核心，每种都针对特定类型的程序或程序组件进行专门化。

在理想世界中，编程语言和运行时会在合适的时间将程序片段映射到合适的核心上，但这种自动化仍然很大程度上是一个研究目标。截至 2015 年，想要使用 GPU 的程序员会使用 OpenCL 或 CUDA 等特殊用途语言编写代码的适当部分，这些语言强调对向量进行重复操作。然后，运行在 CPU 上的主程序将生成的“内核”明确地发送到 GPU。

在本章余下部分，我们将专注于同构机器的线程级并行性。对于这些机器，许多最重要的架构问题都涉及内存系统。在某些机器中，所有物理内存都可被每个核心访问，硬件保证每次写入都能快速在各处可见。在另一极端，一些机器在处理器之间划分主内存，迫使核心通过某种独立的消息传递机制进行交互。在中间设计中，一些机器以非一致方式共享内存，使得一个核心上的写入只有在两者都显式刷新缓存时才对另一个核心可见。

从语言或库实现的角度来看，共享内存和消息传递硬件之间的主要区别在于，消息通常需要连接两端核心的主动参与：一端发送，另一端接收。在共享内存机器上，一个核心可以在无需任何其他核心协助的情况下读取和写入远程内存。

在较大的机器上（甚至在某些非常小的机器上），内存可能是非统一的——每个内存库可能物理上靠近特定处理器或一小组处理器。然后，任何处理器中的核心都可以访问任何其他处理器的内存，但本地内存更快。当然，假设所有内存都被缓存，差异仅在缓存未命中时出现，此时本地内存的惩罚较低。

### 内存一致性

正如非一致内存概念所暗示的，缓存为共享内存机器引入了一个严重问题：除非我们采取特殊措施，否则缓存了特定内存位置的核心可能会运行任意长时间而看不到其他核心对该位置所做的更改。这个问题——如何保持内存位置的缓存副本与

EXAMPLE 13.5
缓存一致性问题

### 设计与实现

## 13.1 处理器究竟是什么？

从大约 1975 年到 2005 年，处理器通常一次只运行一个线程，并占据一整片芯片。今天，大多数供应商仍使用“处理器”一词来指代“执行计算”的物理设备，其引脚将其连接到计算机的其余部分，但内部结构要复杂得多：物理封装内部可能有多个芯片，每个芯片可能有多个核心（在以前的硬件世代中，每个核心都会被称为“处理器”），并且每个核心可能有多个硬件线程（独立的寄存器组，允许核心的流水线运行来自多个软件线程的指令混合）。现代处理器还可能包含多兆字片上缓存，组织成多个级别，并在核心之间以复杂的方式物理分布和共享。越来越多地，处理器可能会包含片上内存控制器、网络接口、图形处理单元或其他以前“外围”组件，使得继续使用“处理器”这一术语变得有问题但同样普遍。

从软件角度来看，好消息是操作系统和编程语言通常将每个并发活动建模为线程，无论它是否与其他线程共享核心、芯片或封装。在本章余下的大部分内容中，我们将遵循这一惯例，忽略底层硬件的复杂性。当我们需要引用线程运行的硬件时，通常会将其称为“核心。”坏消息是，“一切皆为线程”的计算模型隐藏了理解和改进性能至关重要的细节。未来的芯片可能会包含越来越多的异构核心和复杂的片上网络。为了有效地使用这些芯片，语言实现需要在将线程调度到底层硬件方面变得更加复杂。任务中有多少部分需要对应用程序员可见仍有待确定。

