
供参考，清单 15.3 显示了 OSTaskStkInit() 的代码，该代码与第 14 章中显示的代码（清单 14.3）相同。

## 15.04.02 OSFPInit()

### 清单 15.3 OS_CPU_C.C OSTaskStkInit()。

```
OS_STK *OSTaskStkInit (void (*task)(void *pd),
void *pdata,
OS_STK *ptos,
INT16U opt)
{
INT16U *stk;

opt = opt;
stk = (INT16U *)ptos;
*stk-- = (INT16U)FP_SEG(pdata);
*stk-- = (INT16U)FP_OFF(pdata);
*stk-- = (INT16U)FP_SEG(task);
*stk-- = (INT16U)FP_OFF(task);
*stk-- = (INT16U)0x0202;
*stk-- = (INT16U)FP_SEG(task);
*stk-- = (INT16U)FP_OFF(task);
*stk-- = (INT16U)0xAAAA;
*stk-- = (INT16U)0xCCCC;
*stk-- = (INT16U)0xDDDD;
*stk-- = (INT16U)0xBBBB;
*stk-- = (INT16U)0x0000;
*stk-- = (INT16U)0x1111;
*stk-- = (INT16U)0x2222;
*stk-- = (INT16U)0x3333;
*stk-- = (INT16U)0x4444;
*stk = _DS;
return ((OS_STK *)stk);
}
```

当 OSInit() 完成对 µC/OS-II 内部结构的初始化时，OSInitHookEnd() 会调用 OSFPInit()。OSFPInit() 基本上用于初始化本章介绍的浮点上下文切换机制。OSFPInit() 假设您已启用 µC/OS-II 的内存管理函数（即，您必须在 OS_CFG.H 中将 OS_MEM_EN 设置为 1）。OSFPInit() 的代码如清单 15.4 所示。

### 清单 15.4 OS_CPU_C.C OSFPInit()。

```
#define OS_NTASKS_FP      (OS_MAX_TASKS + OS_N_SYS_TASKS - 1)       (1)
#define OS_FP_STORAGE_SIZE 128                                      (2)

static  OS_MEM  *OSFPPartPtr;                                       (3)
static  INT32U    OSFPPart[OS_NTASKS_FP][OS_FP_STORAGE_SIZE / sizeof(INT32U)]; (4)

void  OSFPInit (void)
{
    INT8U   err;

#if OS_TASK_STAT_EN
    OS_TCB  *ptcb;
    void    *pblk;
#endif

    OSFPPartPtr = OSMemCreate(&OSFPPart[0][0],                      (5)
                                  OS_NTASKS_FP,
                                  OS_FP_STORAGE_SIZE,
                                  &err);

#if OS_TASK_STAT_EN && OS_TASK_CREATE_EXT_EN
    ptcb      = OSTCBPrioTbl[OS_STAT_PRIO];                         (6)
    ptcb->OSTCBOpt |= OS_TASK_OPT_SAVE_FP;                          (7)
    pblk      = OSMemGet(OSFPPartPtr, &err);                        (8)
    if (pblk != (void *)0) {                                        (9)
        ptcb->OSTCBExtPtr = pblk;                                   (10)
        OSFPSave(pblk);                                             (11)
    }
#endif
}
```

- L15.4(1) 虽然这常数并非 OSFPInit() 的实际组成部分，但我定义了它，用于确定保存 FPU 寄存器值所需的存储缓冲区数量。在此情况下，我决定缓冲区数量等于任务数量，再加上一个用于统计任务的缓冲区，如下文所述。

- L15.4(2) 80x86 FPU 需要 108 字节的存储空间。我决定分配 128 字节以供未来扩展。如果内存紧张，您可以将此值设置为 108，从而每个任务节省 20 字节。

- L15.4(3) 我们使用 µC/OS-II 内存分区来存储所有 FPU 上下文。OSFPPartPtr 是指为此目的创建的分区的指针。由于 OSFPPartPtr 被声明为 static，您的应用程序不知道它的存在。

- L15.4(4) OSFPPart[][] 是实际分区，用于存储所有任务的所有 FPU 寄存器的存储空间。您可能已经看出，此分区至少需要

(OS_MAX_TASKS + 1) * 128

字节的 RAM（即数据空间）。由于 OSFPPart[][] 被声明为 static，您的应用程序不知道它的存在。

- L15.4(5) OSFPInit() 将此分区告知 µC/OS-II。您可能记得，OSMemCreate() 将分区拆分为内存块（每个 128 字节），并将这些块链接成单链表。如果需要 FPU 存储块，我们只需调用 OSMemGet()（在 OSTaskCreateHook() 中讨论）。

- L15.4(6) 我决定更改 OS_TaskStat() 的属性，以允许其执行浮点数学运算。您可能会好奇我为什么要这样做，因为 OS_TaskStat() 不执行任何浮点运算。我这样做是因为您可能决定通过 OSTaskStatHook() 扩展 OS_TaskStat() 的功能，并可能执行浮点计算。OSFPInit() 查找统计任务的 OS_TCB 指针。

- L15.4(7) .OSTCBOpt 标志被设置，表明 OS_TaskStat() 是一个需要保存和恢复浮点寄存器的任务，因为 µC/OS-II 默认不会设置此选项。

- L15.4(8) 当 OS_TaskStat() 被切换出时，我获取一个存储缓冲区，用于保存 OS_TaskStat() 的浮点寄存器内容。

- L15.4(9) 检查无效指针始终是谨慎的做法。

- L15.4(10) FPU 存储区域的指针保存在 OS_TCB 扩展指针 .OSTCBExtPtr 中。此过程使上下文切换代码知道浮点寄存器保存在哪里。

- L15.4(11) 调用函数 OSFPSave()（参见 OS_CPU_A.ASM）以将 FPU 寄存器的当前内容存储到 pblk 指向的位置。这样做时，FPU 寄存器包含什么并不重要。重要的是要意识到，FPU 寄存器包含有效值，无论它们是什么。OSFPSave() 在第 15.05.05 节“OSFPSave()”中讨论。

您应小心，不要让代码产生任何浮点异常（例如，除以零），因为 µC/OS-II 不会对此采取任何措施。不过，可以通过在应用程序中添加范围测试代码来避免运行时异常。事实上，您应养成检查可能的除以零等情况的习惯。

## 15.04.03 OSTaskCreateHook()

清单 15.5 显示了 OSTaskCreateHook() 的代码。请回顾，OSTaskCreateHook() 由 OS_TCBInit() 调用（而 OS_TCBInit() 又由 OSTaskCreate() 或 OSTaskCreateExt() 调用）。

### 清单 15.5 OS_CPU_C.C，OSTaskCreateHook()。

```
void OSTaskCreateHook (OS_TCB *ptcb)
{
    INT8U err;
    void *pblk;

    if (ptcb->OSTCBOpt & OS_TASK_OPT_SAVE_FP) {
        pblk = OSMemGet(OSFPPartPtr, &err);
        if (pblk != (void *)0) {
            ptcb->OSTCBExtPtr = pblk;
            OSFPSave(pblk);
        }
    }
}
```

- L15.5(1) 如果您创建执行浮点计算的任务，则必须在 OSTaskCreateExt() 的 opt 参数中设置 OS_TASK_OPT_SAVE_FP 位。此选项告诉 OSTaskCreateHook() 该任务使用 FPU，因此在切换到或切出此任务期间，需要保存和恢复这些寄存器的值。

- L15.5(2) 因为我们正在创建使用 FPU 的任务，所以需要为 FPU 寄存器分配存储空间。

- L15.5(3) 同样，验证指针是个好主意。

- L15.5(4) 存储区域的指针保存在正在创建的任务的 OS_TCB 中。

- L15.5(5) 同样，调用函数 OSFPSave()（参见 OS_CPU_A.ASM）以将 FPU 寄存器的当前内容存储到 pblk 指向的位置。这样做时，FPU 寄存器包含什么并不重要。重要的是要意识到，FPU 寄存器包含有效值，无论它们是什么。OSFPSave() 在第 15.05.05 节 "OSFPSave()" 中讨论。

图 15.3 显示了 OSTaskCreateHook() 执行后某些数据结构之间的关系。

### 图 15.3 已初始化的堆栈和 FPU 寄存器存储。

OS_TCB
.OSTCBStkPtr
.OSTCBExtPtr

低内存
DS = 当前 DS
ES = 0x4444
DI = 0x3333
SI = 0x2222
BP = 0x1111
SP = 0x0000
BX = 0xBBBB
DX = 0xDDDD
CX = 0xCCCC
AX = 0xAAAA
任务偏移
任务段
PSW = 0x0202
任务偏移
任务段
pdata 偏移
pdata 段
高内存

整数寄存器
任务堆栈

来自
OSFPPart[][]
的内存块
128 字节
FPU 寄存器

## 15.04.04 OSTaskDelHook()

您可能记得，OSTaskDelHook() 由 OSTaskDel() 调用，以扩展 OSTaskDel() 的功能。因为我们在创建任务时分配了一个内存块来保存浮点寄存器的内容，所以在删除任务时需要释放该块。清单 15.6 显示了 OSTaskDelHook() 如何完成此操作。

### 清单 15.6 OS_CPU_C.C，OSTaskDelHook()。

```
void OSTaskDelHook (OS_TCB *ptcb)
{
    if (ptcb->OSTCBOpt & OS_TASK_OPT_SAVE_FP) {
        if (ptcb->OSTCBExtPtr != (void *)0) {
            OSMemPut(OSFPPartPtr, ptcb->OSTCBExtPtr);
        }
    }
}
```

- L15.6(1)
- L15.6(2) 首先，我们需要确认已分配用于浮点上下文存储的内存块。
- L15.6(3) 内存块被返回到其相应的内存分区。

## 15.04.05 OSTaskSwHook()

OSTaskSwHook() 用于扩展上下文切换代码的功能。您可能记得，OSTaskSwHook() 由 OSStartHighRdy()、任务级上下文切换函数 OSCtxSw() 和 ISR 上下文切换函数 OSIntCtxSw() 调用。清单 15.7 显示了 OSTaskSwHook() 的实现方式。

### 清单 15.7 OS_CPU_C.C，OSTaskSwHook()。

```
void OSTaskSwHook (void)
{
    INT8U err;
    void *pblk;

    if (OSRunning == TRUE) {
        if (OSTCBCur->OSTCBOpt & OS_TASK_OPT_SAVE_FP) {
            pblk = OSTCBCur->OSTCBExtPtr;
            if (pblk != (void *)0) {
                OSFPSave(pblk);
            }
        }
    }
}
```
