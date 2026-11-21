

## 14.04.01 OSTaskStkInit()

此函数由 OSTaskCreate() 和 OSTaskCreateExt() 调用，用于初始化任务的栈帧，使其看起来就像刚刚发生过中断，并且所有处理器寄存器都已压入栈中。图 14.3 显示了 OSTaskStkInit() 将放置在正在创建的任务栈上的内容。请注意，该图显示的不是调用 OSTaskStkInit() 的代码的栈帧，而是正在创建的任务的栈帧。

### 图 14.3 通过栈传递 pdata 的栈帧初始化

![](img/48effe1f78ef38c2e815fdb3029fd137_375_0.png)

创建任务时，您将任务的起始地址（task）、一个指针（pdata）、任务的栈顶（ptos）以及任务的优先级（prio）传递给 OSTaskCreate() 或 OSTaskCreateExt()。OSTaskCreateExt() 需要额外的参数，但在讨论 OSTaskStkInit() 时这些参数无关紧要。要正确初始化栈帧，OSTaskStkInit()（清单 14.3）只需要前面提到的前三个参数（即 task、pdata 和 ptos）。

### 清单 14.3 OS_CPU_C.C，OSTaskStkInit()。

```c
OS_STK *OSTaskStkInit (void (*task)(void *pd),
               void *pdata,
               OS_STK *ptos,
               INT16U opt)
{
    INT16U *stk;


    opt = opt;
    stk = (INT16U *)ptos;                                           (1)
    *stk-- = (INT16U)FP_SEG(pdata);                                 (2)
    *stk-- = (INT16U)FP_OFF(pdata);
    *stk-- = (INT16U)FP_SEG(task);                                  (3)
    *stk-- = (INT16U)FP_OFF(task);
    *stk-- = (INT16U)0x0202;                                        (4)
    *stk-- = (INT16U)FP_SEG(task);
    *stk-- = (INT16U)FP_OFF(task);
    *stk-- = (INT16U)0xAAAA;                                        (5)
    *stk-- = (INT16U)0xCCCC;
    *stk-- = (INT16U)0xDDDD;
    *stk-- = (INT16U)0xBBBB;
    *stk-- = (INT16U)0x0000;
    *stk-- = (INT16U)0x1111;
    *stk-- = (INT16U)0x2222;
    *stk-- = (INT16U)0x3333;
    *stk-- = (INT16U)0x4444;
    *stk = _DS;                                                     (6)
    return ((OS_STK *)stk);                                         (7)
}
```

- L14.3(1) OSTaskStkInit() 创建并初始化一个指向 16 位元素的局部指针，因为在 80x86 上栈条目宽度为 16 位。请注意，µC/OS-II 要求指针 ptos 指向一个空栈条目。

- L14.3(2) Borland C 编译器通过栈而不是寄存器传递参数 pdata。因此，pdata 按所示顺序与偏移寄存器和段一起放置在栈帧上。

- L14.3(3) 您的任务地址随后被放置在栈上。理论上，此地址应为任务的返回地址。但是，在 µC/OS-II 中，任务绝不能返回，因此此处放置的内容并不关键。

- L14.3(4) 状态字（SW）和任务地址被放置在栈上，以模拟处理器响应中断时的行为。SW 寄存器初始化为 0x0202，这允许任务在启动时启用中断。事实上，您可以通过将 SW 强制设置为 0x0002 来以中断禁用状态启动所有任务。µC/OS-II 不包含选项来为某些任务在启动时选择性启用中断，而为其他任务在启动时禁用中断。换句话说，要么所有任务在启动时禁用中断，要么所有任务在启动时启用中断。但是，您可以通过为使用 OSTaskCreateExt() 创建的任务传递 pdata 或 opt 参数来指定任务所需的中断启动状态，从而克服这一限制。但是，后者当前未实现。如果您选择禁用中断，则每个任务在执行时都需要启用中断。在这种情况下，您还必须修改 OS_TaskIdle() 和 OS_TaskStat() 的代码，以在这些函数中启用中断。如果不这样做，您的应用程序将崩溃！因此，我建议您保持 SW 初始化为 0x0202，并在任务启动时启用中断。

- L14.3(5) 剩余寄存器被放置在栈上，以模拟 PUSHA、PUSH ES 和 PUSH DS 指令，这些指令被假定位于每个 ISR 的开头。请注意，AX、BX、CX、DX、SP、BP、SI 和 DI 寄存器的放置顺序是为了满足 PUSHA 指令的顺序。如果您将此代码移植到“普通” 8086 处理器上，您可能希望模拟 PUSHA 指令或将寄存器按更整齐的顺序放置。您还应注意，每个寄存器都有一个唯一的值，而不是全零，这对于调试很有用。

- L14.3(6) 此外，Borland 编译器支持伪寄存器（即，_DS 关键字通知编译器获取 DS 寄存器的值），在此情况下用于将 DS 寄存器的当前值复制到模拟栈帧中。

- L14.3(7) 任务完成后，OSTaskStkInit() 返回新栈顶的地址。OSTaskCreate() 或 OSTaskCreateExt() 获取此地址并将其保存在任务的 OS_TCB 中。

## 14.04.02 OSTaskStkInit_FPE_x86()

启用浮点仿真时（请参阅 Borland 文档），由 Borland 编译的程序的栈组织如图 14.3 所示。编译器假设应用程序在单线程（即任务）环境中运行。

### 图 14.4 Borland 浮点仿真栈。

![](img/48effe1f78ef38c2e815fdb3029fd137_378_0.png)

Borland C 浮点仿真（FPE）库假设从 SS:0x0000 开始的约 300 字节被保留用于存储浮点仿真变量。据我所知，此信息仅适用于大内存模型。为了适应此功能，必须在调用 OSTaskCreate() 或 OSTaskCreateExt() 之前调用特殊函数 [OSTaskStkInit_FPE_x86()]，以便正确初始化每个需要执行浮点操作的任务的栈帧。此函数适用于 Borland v3.x 和 v4.5x 编译器，因此 OSTaskStkInit_FPE_x86() 很可能未包含在使用其他编译器的移植中。

浮点仿真库将其数据存储在与当前 SS 寄存器值相关的保留空间中，假设从 SS 开始向上（从 SS:0x0000 向上）的某些空间被保留用于浮点操作。

µC/OS-II 的任务栈通常按所示方式静态分配：

```c
OS_STK Task1Stk[TASK_STK_SIZE]; /* stack table for task 1 */
OS_STK Task2Stk[TASK_STK_SIZE]; /* stack table for task 2 */
```

当 µC/OS-II 创建任务时，栈的最高表地址按所示方式传递给 OSTaskCreate()（或 OSTaskCreateExt()）：

```c
OSTaskCreate(Task1, (void*)0, &Task1Stk[TASK_STK_SIZE-1], prio1);
OSTaskCreate(Task2, (void*)0, &Task2Stk[TASK_STK_SIZE-1], prio2);
```

Task1() 的栈起始于 DS:&Task1Stk[TASK_STK_SIZE-1]，而 Task2() 的栈起始于 DS:&Task2Stk[TASK_STK_SIZE-1]。µC/OS-II 执行初始化后，任务的栈顶（TOS）被保存在任务的 OS_TCB 中。

前面代码创建的两个任务的栈如图 14.5 所示。可以看出，两个任务属于同一段，更重要的是，它们共享相同的段基址，因为两个栈都从同一数据段分配。当 µC/OS-II 在上下文切换期间加载任务时，它将 SS 寄存器设置为栈的 DS 寄存器的值。这会导致一个问题，因为两个任务必须共享相同的浮点仿真变量！

### 图 14.5 Borland 浮点仿真栈。

![](img/48effe1f78ef38c2e815fdb3029fd137_379_0.png)

即使我们使用信号量来保护对该区域的访问，数据段的开头也会被浮点仿真库覆盖。使用信号量保护此资源允许独占访问浮点变量，但无法防止数据段被覆盖。即使是单个使用浮点变量的 µC/OS-II 任务也会覆盖数据段！后续系统行为取决于被覆盖的数据，通常数据段覆盖会导致系统崩溃。

当栈从堆分配时，也会出现类似情况，因为我们不知道内存的哪部分正在被覆盖。通常，堆会被损坏，因为浮点仿真库覆盖了堆分配块的头部。

为了修复此问题，需要在创建任务之前调用清单 14.4 中所示的函数 OSTaskStkInit_FPE_x86()。该函数基本上对栈进行归一化，使每个栈都从 SS:0x0000 开始，并且该函数为正在创建的任务保留并正确初始化浮点仿真变量。

### 清单 14.4 OS_CPU_C.c，OSTaskStkInit_FPE_x86()。

```c
void OSTaskStkInit_FPE_x86 (OS_STK **pptos,
                            OS_STK **ppbos,
                            INT32U *psize)
{
    INT32U lin_tos;
    INT32U lin_bos;
}
```

