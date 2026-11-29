

OSStatTaskCtr 也通常定义为 32 位无符号整数（参见 OS.H），由统计任务（稍后描述）使用，以在运行时了解 CPU 利用率。

- F5-4(3) 每次循环时，OS_IdleTask() 会调用 OSIdleTaskHook()，这是一个在所使用处理器的 µC/OS-III 移植中声明的函数。OSIdleTaskHook() 允许 µC/OS-III 移植的实现者在空闲时间执行额外处理。此代码非常重要，不能进行会导致空闲任务“等待事件”的调用。这通常不是问题，因为大多数开发 µC/OS-III 移植的程序员都知道要遵循这条简单规则。

OSIdleTaskHook() 可用于将 CPU 置于低功耗模式以供电池供电的应用使用，或如下面的伪代码所示，仅仅是不浪费能源。但是，这样做意味着 OSStatTaskCtr 无法用于测量 CPU 利用率（稍后描述）。

```
void OSIdleTaskHook (void)
{
/* Place the CPU in low power mode */
}
```

通常，大多数处理器在发生中断时会退出低功耗模式。但是，取决于处理器，中断服务例程（ISR）可能需要写入“特殊”寄存器，以将 CPU 恢复到全速或所需速度。如果 ISR 唤醒了高优先级任务（每个任务的优先级都高于空闲任务），则 ISR 不会立即返回到被中断的空闲任务，而是切换到高优先级任务。当高优先级任务完成工作并等待其事件发生时，µC/OS-III 会引发上下文切换，返回到 OSIdleTaskHook() 中导致 CPU 进入低功耗模式的指令“之后”。随后，OSIdleTaskHook() 返回到 OS_IdleTask()，并导致再次遍历“for 循环”。

## 5-6-2 时钟任务 (OS_TICKTASK())

几乎每个 RTOS 都需要一个名为 Clock Tick 或 System Tick 的周期性时间源，以跟踪时间延迟和超时。µC/OS-III 的时钟滴答处理封装在文件 OS_TICK.C 中。

OS_TickTask() 是由 µC/OS-III 创建的任务，其优先级可由用户通过 µC/OS-III 的配置文件 OS_CFG_APP.H 进行配置（参见 OS_CFG_TICK_TASK_PRIO）。通常，OS_TickTask() 设置为相对较高的优先级。事实上，此任务的优先级设置为略低于最重要任务的优先级。

OS_TickTask() 由 µC/OS-III 用于跟踪等待时间到期的任务，或等待带有超时的内核对象的任务。OS_TickTask() 是一个周期性任务，它等待来自时钟 ISR 的信号（如图 5-8 所示，第 9 章“中断管理”第 165 页有描述）。

![](img/ef2060a572efd7e3a5e73acf821080ba_118_0.png)

图 5-8 时钟 ISR 与时钟任务关系

- F5-8(1) 通常使用硬件定时器，并将其配置为以 10 到 1000 Hz 的速率生成中断（参见 OS_CFG_APP.H 中的 OS_CFG_TICK_RATE）。此定时器通常称为 Tick Timer。实际使用的速率取决于处理器速度、所需的时间分辨率以及处理时钟定时器所允许的开销量等因素。

时钟中断不一定由定时器生成，实际上，它可以来自其他定期源，例如电源线频率（50 或 60 Hz），这些源在长时间内已知相当准确。

- F5-8(2) 假设已启用 CPU 中断，CPU 接受时钟中断，抢占当前任务，并向时钟 ISR 传递控制。时钟 ISR 必须调用 OSTimeTick()（参见 OS_TIME.O），它完成 µC/OS-III 所需的大部分工作。然后，时钟 ISR 清除时钟中断（并可能为下一次中断重新加载定时器）。但是，某些定时器可能需要在调用 OSTimeTick() 之前而不是之后进行处理，如下所示。

```c
void TickISR (void)
{
    OSTimeTick();
    /* Clear tick interrupt source    */
    /* Reload the timer for the next interrupt */
}
```

或，

```c
void TickISR (void)
{
    /* Clear tick interrupt source    */
    /* Reload the timer for the next interrupt */
    OSTimeTick();
}
```

OSTimeTick() 在 OSTimeTick() 的开头调用 OSTimeTickHook()，以便 µC/OS-III 移植开发者在处理时钟中断时能尽快做出反应。

- F5-8(3) OSTimeTick() 调用 µC/OS-III 提供的一个服务，以通知时钟任务并使该任务准备好运行。时钟任务一旦成为最重要的任务就会立即执行。时钟任务可能不会立即运行的原因是，时钟中断可能中断了优先级高于时钟任务的任务，并且在时钟 ISR 完成后，µC/OS-III 将恢复被中断的任务。

- F5-8(4) 当时钟任务执行时，它会遍历所有等待时间到期或正在等待带有超时的内核对象的任务列表。从这一点开始，这将被称为时钟列表。时钟任务将使时钟列表中所有时间或超时已到期的任务准备好运行。下面将解释该过程。

µC/OS-III 可能需要将数百个任务（如果应用程序有那么多任务）放入时钟列表。时钟列表的实现方式是，不需要花费太多 CPU 时间来确定放入时钟列表的任务是否已超时，并可能使这些任务准备好运行。时钟列表的实现如图 5-9 所示。

![](img/ef2060a572efd7e3a5e73acf821080ba_120_0.png)

图 5-9 空时钟列表

- F5-9(1) 时钟列表由一个表（OSCfg_TickWheel[]）和一个计数器（OSTickCtr）组成。

- F5-9(2) 该表最多包含 OS_CFG_TICK_WHEEL_SIZE 个条目，这是一个编译时配置值（参见 OS_CFG_APP.H）。条目数量取决于处理器可用的内存（RAM）数量以及应用程序中的最大任务数。OS_CFG_TICK_WHEEL_SIZE 的一个良好起点可能是：#Tasks / 4。建议不要将 OS_CFG_TICK_WHEEL_SIZE 设置为时钟速率的偶数倍。如果时钟速率为 1000 Hz 且应用程序中有 50 个任务，请避免将 OS_CFG_TICK_WHEEL_SIZE 设置为 10 或 20（改用 11 或 23）。实际上，质数是不错的选择。虽然在编译时无法真正规划运行时会发生什么，但理想情况下，表中每个条目等待的任务数量应均匀分布。

- F5-9(3) 表中的每个条目包含三个字段：.NbrEntriesMax、.NbrEntries 和 .FirstPtr。
  - .NbrEntries 表示链接到此表条目的任务数量。
  - .NbrEntriesMax 跟踪表中条目的最高数量。当应用程序代码调用 OSStatReset() 时，此值会被重置。
  - .FirstPtr 包含指向该表位置属于列表的任务双向链表（通过任务 OS_TCB）的指针。

每次时钟 ISR 通知该任务时，计数器由 OS_TickTask() 递增。

当应用程序程序员调用 OSTimeDly() 函数，或当 OSPend() 调用带有非零超时值时，任务会自动插入时钟列表。

## 示例 5-1

使用示例来说明将任务插入时钟列表的过程，假设时钟列表完全为空，OS_CFG_TICK_WHEEL_SIZE 配置为 12，且 OSTickCtr 的当前值为 10，如图 5-10 所示。当调用 OSTimeDly() 时，任务会被放入时钟列表，假设 OSTimeDly() 的调用如下：

```
OSTimeDly(1, OS_OPT_TIME_DLY, &err);
```

参考附录 A 中的 µC/OS-III 参考手册，请注意，此操作指示 µC/OS-III 将当前任务延迟 1 个时钟滴答。由于 OSTickCtr 的值为 10，该任务将休眠，直到 OSTickCtr 达到 11 或在下一个时钟中断时。

任务使用以下公式插入到 OSCfg_TickWheel[] 表中：

```
MatchValue                   = OSTickCtr + dly
Index into OSCfg_TickWheel[] = MatchValue % OS_CFG_TICK_WHEEL_SIZE
```

其中，“dly”是传递给 OSTimeDly() 第一个参数的值（本示例中为 1）。

因此，我们得到以下结果：

