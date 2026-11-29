

LA-9(1) OSTaskStkInit() 由 OSTaskCreate() 调用，并传递五个参数：

任务的入口点（即任务的地址）。

指向任务启动时将传递给任务的参数的指针（即 p_arg）。

RAM 中堆栈存储区的基地址。通常，堆栈声明为 CPU_STK 数组，如下所示。

```
CPU_STK MyTaskStk[stk_size];
```

在此情况下，基地址即 &MyTaskStk[0]。

指示堆栈限制的地址。RX600 不提供硬件堆栈检查，因此忽略此参数。

堆栈的大小也会传递给 OSTaskStkInit()。

最后，OSTaskCreate() 的“opt”参数会传递给 OSTaskStkInit()，以防 OSTaskStkInit() 需要这些参数用于特殊选项。在 RX600 移植中未使用此参数。

LA-9(2) 这两个参数在 RX600 移植中未使用。此表示法用于避免编译器警告。编译器不应生成任何代码。

LA-9(3) 一个局部指针使用要初始化的栈顶地址进行初始化。该指针在堆栈区域之外初始化。这是有效的，因为“p_stk”在将第一个值放入堆栈之前会先递减。对于 RX600，堆栈从高内存向低内存增长，因此初始栈顶位于堆栈存储区域的最高地址。

LA-9(4) RX600 的程序状态字（PSW）寄存器已初始化。初始值允许所有中断。换句话说，当任务启动时，它允许 MCU 接受中断。

LA-9(5) 该寄存器对应程序计数器。该寄存器初始化为任务入口点的地址。

LA-9(6) RX600 的浮点状态字（FPSW）已初始化。

LA-9(7) 通用寄存器被放置在堆栈上。每个寄存器都被初始化，以便在内存转储中轻松识别它们，或在创建任务后立即使用 HEW 调试器检查其内容。

LA-9(8) R1 包含“p_arg”的地址，因为这是在 HEW 工具链的过程调用期间用于传递第一个参数的寄存器。

LA-9(9) 64 位累加器寄存器（ACC）已初始化。仅初始化并保留累加器寄存器的高 48 位，在上下文切换之间保持不变。

LA-9(10) OSTaskStkInit() 将新的栈顶指针返回给 OSTaskCreate()。该值保存在任务的 OS_TCB 的 .Stkptr 字段中。“p_stk”指向压入堆栈的最后一个元素（即 R1）。

正在创建的任务的堆栈帧如图 A-1 所示，在任务的堆栈上最多使用 20 个 32 位值，即 80 字节。因此建议将 OS_CFG.H 中的 OS_CFG_STK_SIZE_MIN 设置为至少 32（128 字节）。

| 寄存器 | 值 |
| :--- | :--- |
| ACC_hi | (0x12345678) |
| ACC_med | (0xABC) |
| R1 (p_arg) | |
| R2 | (0x20022022) |
| R3 | (0x30033033) |
| R4 | (0x40404040) |
| R5 | (0x50505050) |
| R6 | (0x60606060) |
| R7 | (0x70707070) |
| R8 | (0x80808080) |
| R9 | (0x90909090) |
| R10 | (0x10101010) |
| R11 | (0x11111111) |
| R12 | (0x12121212) |
| R13 | (0x13131313) |
| R14 | (0x14141414) |
| R15 | (0x15151515) |
| FPSW | (0x00000100) |
| PC (p_task) | |
| PSW | (0x00010000) |

p_stk

较低内存地址

通用寄存器

&p_stk_base[stk_size - 1u]

较高内存地址

图 A-1 正在创建的任务的堆栈帧。

## A-2-8 OS_CPU_C.C - OSTaskSwHook()

当 µC/OS-III 执行上下文切换时，会调用 OSTaskSwHook()。事实上，OSTaskSwHook() 在保存被挂起任务的上下文后立即调用。OSTaskSwHook() 在中断禁用状态下调用。

清单 A-10 显示了 OSTaskSwHook() 的代码。此函数相当复杂，包含大量条件编译。

```
void OSTaskSwHook (void)
{
#if OS_CFG_TASK_PROFILE_EN > 0u
    CPU_TS  ts;
#ifdef CPU_CFG_INT_DIS_MEAS_EN
    CPU_TS  int_dis_time;
#endif
#endif

#if OS_CFG_APP_HOOKS_EN > 0u
    if (OS_AppTaskSwHookPtr != (OS_APP_HOOK_VOID)0) {      (1)
        (*OS_AppTaskSwHookPtr)();                            (2)
    }
#endif

#if OS_CFG_TASK_PROFILE_EN > 0u
    ts = OS_TS_GET();                                        (3)
    if (OSTCBCurPtr->OSTCBBindRdyPtr) {
        OSTCBCurPtr->CyclesDelta  = ts - OSTCBCurPtr->CyclesStart;
        OSTCBCurPtr->CyclesTotal += (OS_CYCLES)OSTCBCurPtr->CyclesDelta;
    }
    OSTCBHighRdyPtr->CyclesStart  = ts;                      (4)
#endif

#ifdef CPU_CFG_INT_DIS_MEAS_EN
    int_dis_time = CPU_IntDisMeasMaxCurReset();              (5)
    if (OSTCBCurPtr->IntDisTimeMax < int_dis_time) {
        OSTCBCurPtr->IntDisTimeMax = int_dis_time;
    }
#endif

#if OS_CFG_SCHED_LOCK_TIME_MEAS_EN > 0u
    if (OSTCBCurPtr->SchedLockTimeMax < OSSchedLockTimeMaxCur) {
        OSTCBCurPtr->SchedLockTimeMax = OSSchedLockTimeMaxCur;
    }
    OSSchedLockTimeMaxCur = (CPU_TS)0;
#endif
}
```

清单 A-10 OS_CPU_C.C - OSTaskSwHook()

LA-10(1) 如果应用程序开发人员希望在发生上下文切换时调用自定义函数，则开发人员需要将 **OS_AppTaskSwHookPtr** 的值初始化为指向要调用的所需函数。µC/OS-III 在调用 **OSInit()** 时将 **OS_AppTaskSwHookPtr** 初始化为 NULL，因此应用程序代码必须仅在调用 **OSInit()** 后才设置此指针。

应用程序钩子函数 **必须不** 进行任何阻塞调用，并应尽可能快速地执行其功能。

**OSTaskSwHook()** 从关键区域内部调用。

应用程序钩子的示例位于 **OS_APP_HOOKS.C**。

LA-10(2) 应用程序级任务切换钩子不传递任何参数。但是，全局 µC/OS-III 变量 **OSTCBCurPtr** 和 **OSTCBHighRdyPtr** 将分别指向正在切换出的任务的 **OS_TCB** 和正在切换入的任务的 **OS_TCB**。

LA-10(3) 此代码以 **CPU_TS** 为单位测量每个任务的执行时间。这将由统计任务用于计算每个任务使用的相对 CPU 使用率（百分比）。

此代码通过验证 **OSTCBCurPtr** 是否不同于 **OSTCBHighRdyPtr** 来检查 **OSTaskSwHook()** 是否未从 **OSStartHighRdy()** 调用。

如果启用了任务分析（即，**OS_CFG_TASK_PROFILE_EN** 设置为 1），则获取当前时间戳。如果正在切换入新任务，则计算正在切换出的任务的执行周期。此值将累加到该任务的 **OS_TCB** 的 **.CyclesTotal** 字段（64 位值）中。

LA-10(4) OSTaskSwHook() 随后将读取的时间戳存储为正在切换入的新任务的下一个执行周期的开始时间。

每个任务的执行时间还包括任务执行期间发生的任何中断的执行时间。可以排除此时间，但这将增加 CPU 的开销。

LA-10(5) 如果 CPU_CFG_INT_DIS_MEAS_EN 设置为 1，µC/CPU 将按任务基础测量中断禁用时间。此代码块仅检测每个任务的最大中断禁用时间（以 CPU_TS 为单位），并将其存储在正在切换出的任务的 OS_TCB 的 .IntDisTimeMax 字段中。

LA-10(6) 如果 OS_CFG_SCHED_LOCK_TIME_MEAS_EN 设置为 1，µC/OS-III 将跟踪任务为关键区域锁定调度器的最大时间（以 CPU_TS 为单位）。此值保存在正在切换出的任务的 OS_TCB 的 .SchedLockTimeMax 字段中。

## A-2-9 OS_CPU_C.C - OSTimeTickHook()

OSTimeTickHook() 为移植开发人员提供了添加代码的机会，这些代码将由 OSTimeTick() 调用。OSTimeTickHook() 从时钟中断服务程序调用，不得进行任何阻塞调用（无论如何也不允许），并且必须尽可能快速地执行。

清单 A-11 显示了 OSTimeTickHook() 的 RX600 代码。

```
void OSTimeTickHook (void)
{
#if OS_CFG_APP_HOOKS_EN > 0u
    if (OS_AppTimeTickHookPtr != (OS_APP_HOOK_VOID)0) {       (1)
        (*OS_AppTimeTickHookPtr)();                            (2)
    }
#endif
#if (CPU_CFG_TS_EN == DEF_ENABLED)
    CPU_TS_update();                                           (3)
#endif
}
```

清单 A-11 OS_CPU_C.C - OSTimeTickHook()

