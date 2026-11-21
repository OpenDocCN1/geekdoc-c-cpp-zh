

> 注意：您可以通过访问 www.uCOS-II.com 查看 Intel 80x86 处理器上下文切换的动画。

### 14.05.03 OSIntCtxSw()

OSIntCtxSw() 由 OSIntExit() 调用，以从 ISR 执行上下文切换。由于 OSIntCtxSw() 从 ISR 调用，假设所有处理器寄存器已正确保存到被中断任务的堆栈中。

清单 14.17 所示的代码与 OSCtxSw() 相同，不同之处在于无需将寄存器（即，无 PUSHA、PUSH ES 或 PUSH DS）保存到堆栈中，因为假设 ISR 的开头已经完成该操作。同样，假设堆栈指针由 ISR 保存到任务的 OS_TCB 中。图 14.9 从 OSIntCtxSw() 的角度显示了上下文切换过程。

要理解差异，让我们假设处理器接收到一个中断。还假设中断已启用。处理器完成当前指令并启动中断处理过程。

F14.9(1) 80x86 自动将处理器的 SW 寄存器，接着是被中断任务的返回地址，压入堆栈。然后 CPU 向量到相应的 ISR。µC/OS-II 要求您的 ISR 首先保存其余处理器寄存器。保存寄存器后，µC/OS-II 还要求您将堆栈指针的内容保存在任务的 OS_TCB 中。

然后，您的 ISR 需要调用 OSIntEnter() 或将全局变量 OSIntNesting 加 1。此时，可以假设任务已挂起，并且如果需要，可以切换到不同的任务。

ISR 现在可以开始服务中断设备，并可能使高优先级任务就绪。如果 ISR 通过调用 OSFlagPost()、OSMboxPost()、OSMboxPostOpt()、OSQPostFront()、OSQPost() 或 OSQPostOpt() 向任务发送消息，则会发生此操作。如果 ISR 调用 OSTaskResume()、OSTimeTick() 或 OSTimeDlyResume()，也可以恢复高优先级任务。

假设 ISR 使高优先级任务准备好运行。µC/OS-II 要求 ISR 在完成对中断设备的服务后调用 OSIntExit()。OSIntExit() 基本上告诉 µC/OS-II，如果所有嵌套中断都已完成，则是时候返回任务级代码了。换句话说，当 OSIntExit() 将 OSIntNesting 递减到 0 时，OSIntExit() 返回到任务级代码。

当 OSIntExit() 执行时，它会注意到被中断的任务不再是需要运行的任务，因为现在有一个高优先级任务已就绪。在这种情况下，指针 OSTCBHighRdy 被指向新任务的 OS_TCB，并且 OSIntExit() 调用 OSIntCtxSw() 来执行上下文切换。

### Listing 14.17 OSIntCtxSw().

```
_OSIntCtxSw PROC FAR
:
    CALL FAR PTR _OSTaskSwHook       (1)
:
    MOV AX, SEG _OSTCBCur
    MOV DS, AX
:
            MOV     AX, WORD PTR DS:_OSTCBHighRdy+2                       (2)
            MOV     DX, WORD PTR DS:_OSTCBHighRdy
            MOV     WORD PTR DS:_OSTCBCur+2, AX
            MOV     WORD PTR DS:_OSTCBCur, DX
:
            MOV     AL, BYTE PTR DS:_OSPrioHighRdy                        (3)
            MOV     BYTE PTR DS:_OSPrioCur, AL
:
            LES     BX, DWORD PTR DS:_OSTCBHighRdy                        (4)
            MOV     SS, ES:[BX+2]
            MOV     SP, ES:[BX]
:
            POP     DS                                                    (5)
            POP     ES
            POPA
:
            IRET                                                          (6)
*:
_OSIntCtxSw   ENDP
```

L14.17(1) OSIntCtxSw() 首先要做的就是调用用户可定义的任务切换钩子 OSTaskSwHook()。请注意，调用 OSTaskSwHook() 时，OSTCBCur 指向当前任务的 OS_TCB，而 OSTCBHighRdy 指向新任务的 OS_TCB。因此，您可以从 OSTaskSwHook() 访问每个任务的 OS_TCB。同样，如果您从不打算使用上下文切换钩子，可以注释掉该调用，从而在上下文切换期间节省几个时钟周期。

L14.17(2) 从 OSTaskSwHook() 返回后，OSTCBHighRdy 被复制到 OSTCBCur，因为新任务现在也是当前任务。

L14.17(3) 出于同样的原因，OSPrioHighRdy 也被复制到 OSPrioCur。

F14.9(2)

L14.17(4) 此时，OSCtxSw() 将处理器寄存器加载为新任务的上下文。此操作通过从新任务的 OS_TCB 中检索 SS 和 SP 寄存器来完成。

F14.9(3)

L14.17(5) 其余 CPU 寄存器从堆栈中弹出。

F14.9(4)

L14.17(6) 执行 IRET 指令以加载新任务的程序计数器和状态字。执行此指令后，处理器恢复执行新任务。

请注意，在 OSIntCtxSw() 期间以及在用户可定义函数 OSTaskSwHook() 执行期间，中断均被禁用。

### Figure 14.9 80x86 stack frames during an interrupt-level context switch.

![](img/48effe1f78ef38c2e815fdb3029fd137_393_0.png)

### 14.05.04 OSTickISR()

如第 14.03.05 节“OS_CPU.H, Tick Rate”中所述，RTOS 的时钟频率应设置在 10 到 100Hz 之间。在 PC 上，时钟每 54.93ms（18.20648Hz）发生一次，并由中断 CPU 的硬件定时器获得。请回顾，我已将时钟频率重新编程为 200Hz。PC 上的时钟分配给向量 0x08，但 µC/OS-II 将其重新定义，使其向量到 OSTickISR() 而不是 0x08。由于此更改，PC 的时钟处理程序已保存在向量 129（0x81）中[参见 PC.C，PC_DOSReturn()]。但是，为了满足 DOS 要求，PC 的处理程序仍每 54.93ms 被调用一次（稍后说明）。图 14.10 显示了安装 µC/OS-II 前后中断向量表（IVT）的内容。

使用 µC/OS-II 时，在多任务启动后（即调用 OSStart() 后）启用时钟中断非常重要。但是，在 PC 上，在实际执行 µC/OS-II 应用程序之前，时钟中断已经在发生。

为防止 ISR 在 µC/OS-II 准备好之前调用 OSTickISR()，请执行以下操作：

- main()
- 调用 OSInit() 以初始化 µC/OS-II。
- 调用 PC_DOSReturn()（参见 PC.C）
- 调用 PC_VectSet() 以在向量 0x80 安装上下文切换向量 OSCtxSw()
- 创建至少一个应用程序任务
- 当您准备好进行多任务处理时，调用 OSStart()

第一个执行的任务需要在向量 0x08 安装 OSTickISR()

将时钟频率从 18.20648 更改为 200Hz

PC 上的时钟处理程序有些棘手，因此我使用清单 14.18 所示的伪代码进行说明。此代码通常用汇编语言编写。

### Listing 14.18 Pseudocode for OSTickISR().

```
void OSTickISR (void)
{
   Save all registers on the current task's stack;             (1)
   OSIntNesting++;                                             (2)
   if (OSIntNesting == 1) {                                    (3)
      OSTCBCur->OSTCBStkPtr = SS:SP                            (4)
   }
   OSTickDOSCtr--;                                             (5)
   if (OSTickDOSCtr == 0) {                                    (6)
      OSTickDOSCtr = 11;                                        (7)
      INT 81H;   /* Interrupt will be cleared by DOS */
   } else {                                                    (8)
      Send EOI to PIC;
   }
   OSTimeTick();                                               (9)
   OSIntExit();                                               (10)
   Restore all registers that were saved on the current task's stack; (11)
   Return from Interrupt;                                     (12)
}
```

- L14.18(1) 与所有 µC/OS-II ISR 一样，所有寄存器都需要保存到当前任务的堆栈中。
- L14.18(2) 进入 ISR 时，您需要通过调用 OSIntEnter() 或直接递增 OSIntNesting 来告诉 µC/OS-II 您正在启动一个 ISR。我喜欢直接递增 OSIntNesting，因为速度更快。但是，OSIntEnter() 检查您是否将 OSIntNesting 递增超过 255，因此如果您嵌套 ISR，使用它更安全。
- L14.18(3)
- L14.18(4) 如果此 ISR 是第一个嵌套 ISR，则需要将堆栈指针保存到当前任务的 OS_TCB 中。
- L14.18(5)
- L14.18(6)
- L14.18(7) 接下来，计数器 OSTickDOSCtr 被递减，当其达到 0 时，会调用 DOS 时钟处理程序，这每 54.93ms 发生一次。
- L14.18(8) 但是，11 次中有 10 次，会向优先级中断控制器 (PIC) 发送命令以清除中断。请注意，在调用 DOS 时钟时，此操作是不必要的，因为 DOS 时钟处理程序会直接清除中断源。

