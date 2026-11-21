

- L14.18(9) OSTickISR() 随后调用 OSTimeTick()，以便 µC/OS-II 可以更新所有等待时间到期或正在等待某个事件发生（带超时）的任务。

- L14.18(10) 所有 ISR 完成后，会调用 OSIntExit()。如果此 ISR（或任何其他嵌套 ISR）使得更高优先级的任务就绪，且这是最后一个嵌套 ISR，则 OSIntExit() 不会返回到 OSTickISR()！相反，OSIntCtxSw() 会恢复新任务的处理器上下文并发出 IRET 指令。如果该 ISR 不是最后一个嵌套 ISR，或者该 ISR 未导致更高优先级任务就绪，则 OSIntExit() 会返回到 OSTickISR()。

- L14.18(11)

- L14.18(12) 如果 OSIntExit() 返回，是因为 OSIntExit() 未找到任何可运行的更高优先级任务，因此中断任务的处理器寄存器内容已被恢复。当执行 IRET 指令时，ISR 返回到被中断的任务。

### 图 14.10 PC 中断向量表 (IVT)。

![](img/48effe1f78ef38c2e815fdb3029fd137_395_0.png)

OSTickISR() 的实际代码如清单 14.19 所示。清单 14.19 中的编号对应清单 14.18 中的同一项。应注意，文件中的实际代码包含注释。

### 清单 14.19 OSTickISR()。

```
_OSTickISR PROC FAR
;
                    PUSHA                         (1)
                    PUSH  ES
                    PUSH  DS
;
                    MOV   AX, SEG(_OSIntNesting)        (2)
                    MOV   DS, AX
                    INC   BYTE PTR DS:_OSIntNesting
;
                    CMP   BYTE PTR DS:_OSIntNesting, 1  (3)
                    JNE   SHORT _OSTickISR1
                    MOV   AX, SEG(_OSTCBCur)
                    MOV   DS, AX
                    LES   BX, DWORD PTR DS:_OSTCBCur      (4)
*               MOV   ES:[BX+2], SS
                    MOV   ES:[BX+0], SP
;
_OSTickISR1:
                    MOV   AX, SEG(_OSTickDOSCtr)          (5)
                    MOV   DS, AX
                    DEC   BYTE PTR DS:_OSTickDOSCtr
                    CMP   BYTE PTR DS:_OSTickDOSCtr, 0    (6)
                    JNE   SHORT _OSTickISR2
;
                    MOV   BYTE PTR DS:_OSTickDOSCtr, 11   (7)
                    INT   081H
                    JMP   SHORT _OSTickISR3
_OSTickISR2:
                    MOV   AL, 20H                         (8)
                    MOV   DX, 20H
                    OUT   DX, AL
;
_OSTickISR3:
                    CALL  FAR PTR _OSTimeTick             (9)
;
    CALL    FAR PTR _OSIntExit                      (10)
;
    POP     DS                                      (11)
    POP     ES
    POPA
;
    IRET                                            (12)
;
_OSTickISR  ENDP
```

您可以通过不将时钟频率从 18.20648 提高到 200Hz 来简化 OSTickISR()，如清单 14.20 中的伪代码所示。实际代码如清单 14.21 所示，与清单 14.20 中的同一项匹配。提供此代码是为了让您可以以此为模型编写自己的 ISR。

### 清单 14.20 18.2Hz OSTickISR() 的伪代码。

```
void OSTickISR (void)
{
    Save all registers on the current task's stack;              (1)
    OSIntNesting++;                                              (2)
    if (OSIntNesting == 1) {                                     (3)
        OSTCBCur->OSTCBStkPtr = SS:SP                            (4)
    }
    INT 81H;                                                     (5)
    OSTimeTick();                                                (6)
    OSIntExit();                                                 (7)
    Restore all registers that were saved on the current task's stack; (8)
    Return from Interrupt;                                       (9)
}
```

- L14.20(1) 与所有 µC/OS-II ISR 一样，所有寄存器都需要保存到当前任务的堆栈中。

- L14.20(2) 进入 ISR 时，您需要通过调用 OSIntEnter() 或直接递增 OSIntNesting 来告知 µC/OS-II 您正在启动一个 ISR。我倾向于直接递增 OSIntNesting，因为这样更快。

- L14.20(3)

- L14.20(4) 如果此 ISR 是第一个嵌套 ISR，则需要将堆栈指针保存到当前任务的 OS_TCB 中。

- L14.20(5) 接下来，通过发出 INT 81H 指令调用 DOS 时钟处理程序（有关 IVT 重映射，请参见图 14.10）。请注意，您不需要清除中断，因为 DOS 时钟会执行此操作。

- L14.20(6) 调用 OSTimeTick()，以便 µC/OS-II 可以更新所有等待时间到期或正在等待某个事件发生（带超时）的任务。如果您的 ISR 不是用于 DOS 时钟，那么这里就是放置服务您自身中断的代码的位置。

- L14.20(7) 完成 ISR 服务后，调用 OSIntExit()。如果 ISR 使更高优先级的任务准备好运行，OSIntExit() 不会返回到此 ISR，而是执行上下文切换到新的、更高优先级的任务。

- L14.20(8) 处理器寄存器已恢复。

- L14.20(9) ISR 通过执行 IRET 指令返回到被中断的源。

请注意，如果使用此版本的代码，则不得通过调用 PC_SetTickRate() 来更改时钟频率。换句话说，您必须保持时钟频率不变。您还必须将配置常量 OS_TICKS_PER_SEC（请参见 OS_CFG.H）从 200 改为 18。应注意，时钟频率实际上不是 18，而是 18.20648。您需要了解此信息，尤其是如果您想延迟任务 10 秒时。您会指定 10 * OS_TICKS_PER_SEC 个时钟滴答，但实际上只有 9.8866 秒！

### 清单 14.21 18.2Hz 版本的 OSTickISR()。

```
_OSTickISR PROC FAR
;
    PUSHA                              (1)
    PUSH   ES
    PUSH   DS
;
    MOV    AX, SEG(_OSIntNesting)      (2)
    MOV    DS, AX
    INC    BYTE PTR DS:_OSIntNesting
;
    CMP    BYTE PTR DS:_OSIntNesting, 1 (3)
    JNE    SHORT _OSTickISR1
    MOV    AX, SEG(_OSTCBCur)
    MOV    DS, AX
    LES    BX, DWORD PTR DS:_OSTCBCur   (4)
    MOV    ES:[BX+2], SS
    MOV    ES:[BX+0], SP
;
_OSTickISR1:
    INT    081H                        (5)
;
    CALL   FAR PTR _OSTimeTick         (6)
;
    CALL   FAR PTR _OSIntExit          (7)
;
POP   DS                      (8)
POP   ES
POPA
;
        IRET                    (9)
;
_OSTickISR ENDP
```

## 14.06 内存使用量

表 14.3 显示了 µC/OS-II 使用的内存量（代码和数据空间），具体取决于配置常量的值。在此情况下，数据指 RAM，代码指 ROM（如果 µC/OS-II 用于嵌入式系统）。

电子表格实际上随随附光盘提供：
\SOFTWARE\uCOS-II\Ix86L\BC45\DOC\80x86L-ROM-RAM.XLS

使用此文件需要 Microsoft Office 2000（或更高版本）的 Microsoft Excel。电子表格允许您根据所选选项进行假设性场景分析。您可以更改配置值（红色显示）并查看它们如何影响 µC/OS-II 在 80x86 上的 ROM 和 RAM 使用量。对于 ???_EN 值，必须使用 0 或 1。

我配置了 Borland 编译器以生成最快的代码。显示的字节数并非旨在精确，而只是为了让您大致了解 µC/OS-II 服务组中的每个服务需要多少代码空间。例如，如果您不需要消息队列服务（OS_Q_EN 设置为 0），则可以节省 1,900 到 2,200 字节的代码空间。

电子表格还会根据 OS_CFG.H 中 OS_ARG_CHK_EN 的值显示代码大小的差异。您不需要更改 OS_ARG_CHK_EN 的值即可查看差异。

数据列不那么直观。请注意，空闲任务和统计任务的堆栈均已设置为 1,024 字节（1KB）。根据您自己的要求，这些数字可能更高或更低。至少，如果您配置了最大任务数（62 个应用程序任务），µC/OS-II 约需要 3,500 字节的 RAM 用于 µC/OS-II 内部数据结构。

表 14.4 显示了 µC/OS-II 如何在禁用大多数服务的情况下缩减所需内存量。在此情况下，我仅允许 16 个任务和 20 个优先级（0 到 19）。请注意，代码空间现在在 2,400 到 2,700 字节之间，而 µC/OS-II 内部的数据空间仅约 500 字节。然而，您在任务中几乎只能使用 OSTimeDly() 这一项服务！当然，您仍然可以进行多任务处理。

如果您使用 80x86 处理器，那么内存很可能不会受到太大限制，因此 µC/OS-II 很可能不会是内存使用量最大的部分。

