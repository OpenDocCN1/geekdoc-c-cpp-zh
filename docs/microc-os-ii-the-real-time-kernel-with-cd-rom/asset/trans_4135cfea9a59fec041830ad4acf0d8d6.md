

所有CPU寄存器的内容。上下文切换代码只需保存被抢占任务的寄存器值，并将要恢复任务的寄存器值加载到CPU中。OS_TASK_SW()是一个宏，通常会调用微处理器软件中断，因为µC/OS-II假设上下文切换将由中断级代码完成。因此，µC/OS-II需要的就是一个行为就像硬件中断的处理器指令（因此得名软件中断）。使用宏是为了通过封装实际的处理器特定软件中断机制，使µC/OS-II可以在多个平台之间移植。第13章“移植µC/OS-II”讨论了如何实现OS_TASK_SW()。

### 图3.6 调用OS_TASK_SW()时的µC/OS-II结构

![](img/48effe1f78ef38c2e815fdb3029fd137_122_0.png)

- F3.6(1) OSTCBCur指向被挂起任务（低优先级任务）的OS_TCB。
- F3.6(2) CPU的堆栈指针（SP寄存器）指向被抢占任务的当前栈顶。
- F3.6(3) OSTCBHighRdy指向上下文切换完成后将要执行的任务的OS_TCB。
- F3.6(4) OS_TCB中的OSTCBStkPtr字段指向要恢复任务的栈顶。
- F3.6(5) 要恢复任务的堆栈包含要加载到CPU中的所需寄存器值。这些值可能之前已由一次上下文切换保存，我们稍后将会看到。暂时，我们只需假设它们具有所需的值。

### 图3.7 保存当前任务的上下文。

![](img/48effe1f78ef38c2e815fdb3029fd137_123_0.png)

- F3.7(1) 调用OS_TASK_SW()会调用软件中断指令，迫使处理器将PSW和PC的当前值保存到当前任务的堆栈上。然后处理器转向软件中断处理程序，该程序负责完成上下文切换的其余步骤。
- F3.7(2) 软件中断处理程序首先按此顺序保存通用寄存器R1、R2、R3和R4。
- F3.7(3) 然后将堆栈指针寄存器保存到当前任务的OS_TCB中。此时，CPU的SP寄存器和OSTCBCur->OSTCBStkPtr都指向当前任务堆栈中的同一位置。

### 图3.8 恢复当前任务。

![](img/48effe1f78ef38c2e815fdb3029fd137_124_0.png)

- F3.8(1) 因为新的当前任务现在是要恢复的任务，所以上下文切换代码将OSTCBHighRdy复制到OSTCBCur。
- F3.8(2) 要恢复任务的堆栈指针从OS_TCB中提取（来自OSTCBHighRdy->OSTCBStkPtr），并加载到CPU的SP寄存器中。此时，SP寄存器指向包含寄存器R4值的堆栈位置。
- F3.8(3) 通用寄存器按逆序（R4、R3、R2和R1）从堆栈中弹出。
- F3.8(4) 通过执行从中断返回指令，将PC和PSW寄存器重新加载到CPU中。由于PC已更改，代码执行将在PC指向的位置恢复，该位置恰好位于新任务的代码中。

上下文切换的伪代码如清单3.11所示。OSCtxSw()通常用汇编语言编写，因为大多数C编译器无法直接从C操作CPU寄存器。第14章“80x86移植；实模式，带模拟浮点支持的大模型”讨论了OSCtxSw()以及其他µC/OS-II函数在真实处理器（Intel 80x86）上的情况。

### 清单3.11 上下文切换伪代码。

```
void OSCtxSw (void)
{
    PUSH R1, R2, R3 and R4 onto the current stack;       See F3.6(2)
    OSTCBCur->OSTCBStkPtr = SP;                          See F3.6(3)
    OSTCBCur                                            = OSTCBHighRdy;       See F3.7(1)
    SP                                                  = OSTCBHighRdy->OSTCBStkPtr; See F3.7(2)
    POP R4, R3, R2 and R1 from the new stack;            See F3.7(3)
    Execute a return from interrupt instruction;         See F3.7(4)
}
```

## 3.07 锁定和解锁调度器

OSSchedLock()函数（清单3.12）用于防止任务重新调度，直到其对应函数OSSchedUnlock()（清单3.13）被调用。调用OSSchedLock()的任务即使在其他更高优先级任务准备运行时，也会保留对CPU的控制。然而，中断仍然会被识别和服务（假设中断已启用）。OSSchedLock()和OSSchedUnlock()必须成对使用。变量OSLockNesting记录OSSchedLock()被调用的次数。因此，嵌套函数可以包含其他任务无法访问的关键代码。µC/OS-II允许最多255级的嵌套。当OSLockNesting为0时，调度将重新启用。OSSchedLock()和OSSchedUnlock()必须谨慎使用，因为它们会影响µC/OS-II对任务的正常管理。

### 清单3.12 锁定调度器。

```
void OSSchedLock (void)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif

if (OSRunning == TRUE) {                                 (1)
    OS_ENTER_CRITICAL();
    if (OSLockNesting < 255) {                           (2)
        OSLockNesting++;
    }
    OS_EXIT_CRITICAL();
}
}
```

- L3.12(1) 只有在多任务已启动（即已调用OSStart()）时，锁定调度器才有意义。
- L3.12(2) 在递增OSLockNesting之前，我们需要确保没有超过允许的嵌套级数。

调用OSSchedLock()后，您的应用程序不得进行任何会挂起当前任务执行的系统调用；也就是说，在OSLockNesting返回0之前，您的应用程序不能调用OSFlagPend()、OSMboxPend()、OSMutexPend()、OSQPend()、OSSemPend()、OSTaskSuspend(OS_PRIO_SELF)、OSTimeDly()或OSTimeDlyHMSM()，因为OSSchedLock()阻止其他任务运行，从而导致系统死锁。

当低优先级任务需要向多个邮箱、队列或信号量发布消息（参见第6章“事件控制块”），并且您不希望在所有邮箱、队列和信号量都已发布之前，由更高优先级任务接管控制权时，您可能希望禁用调度器。

### 清单3.13 解锁调度器。

```
void OSSchedUnlock (void)
{
#if OS_CRITICAL_METHOD == 3
OS_CPU_SR cpu_sr;
#endif

if (OSRunning == TRUE) {
OS_ENTER_CRITICAL();
if (OSLockNesting > 0) {
OSLockNesting--;
if ((OSLockNesting == 0) && (OSIntNesting == 0)) {
OS_EXIT_CRITICAL();
OS_Sched();
} else {
OS_EXIT_CRITICAL();
}
} else {
OS_EXIT_CRITICAL();
}
}
```

- L3.13(1) 只有在多任务已启动（即已调用OSStart()）时，解锁调度器才有意义。
- L3.13(2) 我们确保OSLockNesting不是已经为0。如果是，则表明您调用OSSchedUnlock()的次数太多。换句话说，OSSchedLock()和OSSchedUnlock()的调用次数不相等。
- L3.13(3) OSLockNesting被递减。
- L3.13(4)
- L3.13(5) 我们只希望在所有嵌套函数完成后才允许调度器执行。OSSchedUnlock()是从任务中调用的，因为在调度被锁定期间，事件可能已使更高优先级任务准备好运行。

## 3.08 空闲任务

µC/OS-II始终会创建一个任务（也称为空闲任务），当没有其他任务准备运行时执行该任务。空闲任务OS_TaskIdle()始终设置为最低优先级OS_LOWEST_PRIO。空闲任务的代码如清单3.14所示。空闲任务永远不能被应用程序软件删除。

### 清单3.14 µC/OS-II空闲任务。

```
void  OS_TaskIdle (void *pdata)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif

pdata = pdata;
for (;;) {
    OS_ENTER_CRITICAL();
    OSIdleCtr++;                          (1)
    OS_EXIT_CRITICAL();
    OSTaskIdleHook();                     (2)
}
}
```

- L3.14(1) OS_TaskIdle()递增一个名为OSIdleCtr的32位计数器，统计任务（参见第3.09节“统计任务”）使用该计数器来确定应用程序软件实际消耗的CPU时间百分比。在递增操作周围会先禁用中断然后再启用中断，因为在8位和大多数16位处理器上，32位递增需要多条指令，这些指令必须受到保护，防止被更高优先级任务或ISR访问。
- L3.14(2) OS_TaskIdle()调用OSTaskIdleHook()，这是一个您可以编写的函数，用于执行几乎任何您想要的操作。您可以使用OSTaskIdleHook()来停止CPU，使其进入低功耗模式。当您的应用程序由电池供电时，此功能很有用。OS_TaskIdle()必须始终准备好运行，因此请不要从OSTaskIdleHook()中调用任何PEND函数、OSTimeDly()函数或OSTaskSuspend()。

