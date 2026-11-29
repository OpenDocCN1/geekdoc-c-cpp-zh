

- LA-18(1) ISR 需要将所有 CPU 寄存器保存到被中断任务的堆栈上。这是通过 `OS_CTX_SAVE` 宏完成的。

- LA-18(2) ISR 随后需要递增 `OSIntNestingCtr`。所有内核感知的 ISR 都必须递增 `OSIntNestingCtr`，以便 µC/OS-III 服务知道它们是从中断而非任务调用的。

- LA-18(3) 如果是第一层中断嵌套，ISR 将当前堆栈顶保存到被中断任务的 `OS_TCB` 中。

## A-4-4 OS_CPU_A.INC - OS_ISR_EXIT

`OS_ISR_EXIT` 宏用于执行内核感知中断服务程序的尾声。它通知 µC/OS-III 中断服务程序已结束，并从被中断任务的堆栈中恢复 CPU 寄存器。

清单 A-19 显示了适用于 Renesas RX 和 GNU RX 汇编器的 `OS_ISR_EXIT` 的 RX600 代码。

### Renesas RX 汇编器

```
OS_ISR_EXIT .MACRO ; Renesas RX Assembler
MOV.L #_OSIntExit, R5 ; Notify uC/OS-III about end of ISR (1)
JSR R5
OS_CTX_RESTORE ; Restore processor registers from stack (2)
RTE (3)
.ENDM
```

### GNU RX 汇编器

```
.macro OS_ISR_EXIT ; GNU RX Assembler
MOV.L #_OSIntExit, R5 ; Notify uC/OS-III about end of ISR (1)
JSR R5
OS_CTX_RESTORE ; Restore processor registers from stack (2)
RTE (3)
.endm
```

- LA-19(1) 每个 ISR 在恢复 CPU 寄存器之前都需要调用 OSIntExit()。这样，如果时钟中断或其他嵌套 ISR 使比被中断任务更重要的任务准备就绪，µC/OS-III 就可以切换到更高优先级的任务。

- LA-19(2) ISR 恢复所有被压入被中断任务堆栈的 CPU 寄存器。

- LA-19(3) 最后，ISR 执行从中断返回以恢复被中断的代码。

## A-5 BSP_TICK_C.C

µC/OS-III 移植需要一个周期性中断源来生成系统时钟滴答。这通常通过使用一个以 10 到 1000 Hz 的速率生成中断的定时器来实现。时钟滴答率越高，µC/OS-III 对应用程序施加的开销就越大。如果超时和时间延迟需要以 1/10 秒的分辨率，则时钟滴答率应设置为 10 Hz。如果需要更高的分辨率，则时钟滴答率必须更高。对于像 RX600 这样的快速处理器，采用更高的时钟滴答率是合理的。

### A-5-1 BSP_TICK_C.C – OS_CPU_TickInit()

对于 RX600 移植，使用 CMT0 来生成此中断并将时钟滴答率设置为 1000 Hz。如果控制循环需要以高速率周期性运行，建议使用 RX600 的其他定时器之一。换句话说，避免为此类应用程序使用时钟滴答率；它并非为此而设计。

清单 A-20 显示了 OS_CPU_TickInit() 的 RX600 代码。

```
void OS_CPU_TickInit (void)
{
    CPU_INT16U  cmcor;


    cmcor = BSP_CPU_PerClkFreq() / (32u * OSCfg_TickRateHz);                   (1)

    MSTP(CM0)      = 0;      /* Enable CM0 module.                             */
    CM0.CMSTR0.BIT.STR0 = 0; /* Stop timer channel 0.                         */
    CM0.CMCR.BIT.CKS = 1;    /* Set peripheral clock divider.                 */

    CM0.CMCOR      = cmcor - 1u; /* Set compare-match value.                  */
    CM0.CMCNT      = 0;      /* Clear counter register.                       */

    IR(CM0, CMI0)  = 0;      /* Clear any pending ISR.                        */
    IPR(CM0, )     = 3;      /* Set interrupt priority.                       */
    IEN(CM0, CMI0) = 1;      /* Enable interrupt source.                      */

    CM0.CMCR.BIT.CMIE = 1;   /* Enable interrupt.                             */

    CM0.CMSTR0.BIT.STR0 = 1; /* Start timer.                                  */
}
```

清单 A-20 OS_TICK_C.C - OS_CPU_TickInit()

- LA-20(1) CM0 被初始化为自动重载比较匹配源，并启用中断。本书附带的 YRDKRX62N 评估板上的外设时钟设置为 48 MHz，因为该频率对其他外设很方便。

## A-6 BSP_TICK_A.SRC

BSP_TICK_A.SRC 包含 ISR 处理程序 OSTickISR() 的代码。事实上，应用程序员应以 OSTickISR() 为模型来构建任何中断处理程序，如第 855 页的 A-6-1 节所述。

### A-6-1 BSP_TICK_A.SRC – OSTickISR()

时钟滴答 ISR 的完整代码如清单 A-21 所示。应用程序中的其他 ISR 可以将此代码作为模板参考。

```
_OSTickISR:
  OS_ISR_ENTER                 ; Save processor registers on the stack & ... (1)
                               ; ... Notify uC/OS-III about ISR

  MOV.L  #_OSTimeTick, R5      (2)
  JSR    R5

  OS_ISR_EXIT                  ; Notify uC/OS-III about end of ISR & ...
                               ; ... Restore processor registers from stack
```

清单 A-21 BSP_TICK_A.SRC – OSTickISR()

- LA-21(1) 处理程序需要将所有 CPU 寄存器保存到被中断任务的堆栈上，并通知 µC/OS-III 中断服务程序。这是通过 OS_ISR_ENTER 宏完成的。

- LA-21(2) OSTickISR() 随后调用 OSTimeTick()，这是 µC/OS-III 提供的用于处理系统时钟滴答的函数。时钟滴答处理实际上是在 µC/OS-III 时钟滴答任务 (OSTickTask()) 中执行的，OSTimeTick() 只是向该任务发送信号。

- LA-21(3) 处理程序必须通知 µC/OS-III 中断服务程序已结束。这样，如果时钟滴答或其他嵌套 ISR 使比被中断任务更重要的任务准备就绪，µC/OS-III 就可以切换到更高优先级的任务。如果执行流返回到被中断任务，则在从中断返回之前恢复所有 CPU 寄存器。

## A-7 内核感知中断与非内核感知中断

时钟滴答中断被称为内核感知中断，因为它会通知 µC/OS-III 任务需要处理时钟滴答。应用程序可能还有其他需要向任务发送信号以进行进一步处理的 ISR。这些 ISR 被称为内核感知 ISR，因为它们需要与 µC/OS-III 协同工作。OSTickISR() 是内核感知 ISR 的一个示例，因此，所有内核感知 ISR 都应以 OSTickISR() 为模型。

如果 ISR 不需要向任务发送信号或消息，则它被称为 *非内核感知* ISR。换句话说，响应中断所需完成的所有工作都在 ISR 本身中处理。

清单 A-22 显示了一个非内核感知 ISR 的示例。

```
MyNonKernelAwareISR:
    PUSHM   R7-R7?      ; save the registers on the stack       (1)

    MOV.L   #_MyNonKernelAwareISR_Handler, R5
    JSR     R5          ; MyNonKernelAwareISR_Handler();       (2)

    POPM    R7-R7?      ; restore registers from stack       (3)

    RTE                               (4)
```

### 清单 A-22 非内核感知 ISR

- LA-22(1) ISR 需要将所有 CPU 寄存器保存到被中断任务的堆栈上。问号表示 ISR 本身只需保存被修改的寄存器。

- LA-22(2) 随后，ISR 可以直接使用汇编语言处理中断设备，或调用 C 函数来处理中断设备。处理程序应根据中断设备的需要清除中断源。

- LA-22(3) ISR 恢复所有被压入被中断任务堆栈的 CPU 寄存器。这些寄存器必须与 ISR 开始时压入的寄存器相同，且顺序也相同。

- LA-22(4) 最后，ISR 执行从中断返回以恢复被中断的代码。

非内核感知中断通常用于 ISR 非常短以及高速率中断的情况。也就是说，用于发生频率极高且处理量很小的中断。

在 RX600 上，非内核感知中断必须分配高于中断屏蔽级别的优先级。例如，如果中断屏蔽（使用 set_ipl()）设置为 12（参见附录 B 中 CPU_H 的 CPU_CRITICAL_ENTER()），则内核感知中断必须分配到 1 到 12 级，非内核感知中断从 13 级及以上分配。此中断优先级分配如图 A-2 所示。

### RX62N 中断优先级级别

| 级别 |
|---|
| 级别 15 |
| 级别 14 |
| 级别 13 |
| 级别 12 |
| 级别 11 |
| 级别 10 |
| 级别 9 |
| 级别 8 |
| 级别 7 |
| 级别 6 |
| 级别 5 |
| 级别 4 |
| 级别 3 |
| 级别 2 |
| 级别 1 |
| 级别 0 |

图 A-2 内核感知与非内核感知中断优先级

