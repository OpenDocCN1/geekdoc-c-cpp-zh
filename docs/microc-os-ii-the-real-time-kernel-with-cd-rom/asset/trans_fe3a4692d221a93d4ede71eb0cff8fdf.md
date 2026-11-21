

### 14.04.06 OSTaskIdleHook()

OS_CPU_C.C 在此函数中不执行任何操作。

```
Listing 14.9 OS_CPU_C.C, OSTaskIdleHook().

void  OSTaskIdleHook (void)
{
}
```

### 14.04.07 OSTaskStatHook()

OS_CPU_C.C 在此函数中不执行任何操作。有关可使用此函数执行的操作示例，请参见第 1 章中的示例 3。

```
Listing 14.10 OS_CPU_C.C, OSTaskStatHook().

void  OSTaskStatHook (void)
{
}
```

### 14.04.08 OSTimeTickHook()

OS_CPU_C.C 在此函数中不执行任何操作。

```
Listing 14.11 OS_CPU_C.C, OSTimeTickHook().

void  OSTimeTickHook (void)
{
}
```

### 14.04.09 OSInitHookBegin()

OS_CPU_C.C 在此函数中不执行任何操作。

```
Listing 14.12 OS_CPU_C.C, OSInitHookBegin().

void  OSInitHookBegin (void)
{
}
```

### 14.04.10 OSInitHookEnd()

OS_CPU_C.C 在此函数中不执行任何操作。

清单 14.13 OS_CPU_C.C, OSInitHookEnd().

```
void OSInitHookEnd (void)
{
}
```

### 14.04.11 OSTCBInitHook()

OS_CPU_C.C 在此函数中不执行任何操作。

清单 14.14 OS_CPU_C.C, OSTCBInitHook().

```
void OSTCBInitHook (void)
{
}
```

## 14.05 OS_CPU_A.ASM

µC/OS-II 移植要求您编写四个汇编语言函数：

- OSStartHighRdy()
- OSCtxSw()
- OSIntCtxSw()
- OSTickISR()

### 14.05.01 OSStartHighRdy()

此函数由 OSStart() 调用，用于启动就绪且优先级最高的任务。但是，在调用 OSStart() 之前，您必须调用 OSInit() 并创建至少一个任务 [参见 OSTaskCreate() 和 OSTaskCreateExt()]。OSStart() 设置 OSTCBHighRdy，使其指向优先级最高任务的 TCB。图 14.7 显示了在 OSStart() 调用 OSStartHighRdy() 之前，由 OSTaskCreate() 或 OSTaskCreateExt() 创建的 80x86 实模式任务的堆栈帧。OSStartHighRdy() 的代码如清单 14.5 所示。

清单 14.15 OSStartHighRdy().

```
_OSStartHighRdy PROC FAR
        MOV AX, SEG _OSTCBHighRdy
        MOV DS, AX
;
        CALL FAR PTR _OSTaskSwHook (1)
;
        MOV AL, 1 (2)
```

```
Listing 14.15  OSStartHighRdy(). (Continued)

MOV    BYTE PTR DS:_OSRunning, AL
:
LES    BX, DWORD PTR DS:_OSTCBHighRdy              (3)
MOV    SS, ES:[BX+2]
MOV    SP, ES:[BX+0]
:
POP    DS                                          (4)
POP    ES
POPA
:
IRET                                               (5)

_OSStartHighRdy   ENDP
```

图 14.7 任务创建时的 80x86 堆栈帧。

![](img/48effe1f78ef38c2e815fdb3029fd137_387_0.png)

L14.15(1) 如第 13 章所述，OSStartHighRdy() 在启动时必须调用 OSTaskSwHook()。请记住，您的 OSTaskSwHook() 函数必须检查 OSRunning 的状态（此时应为 FALSE），以便该函数仅执行恢复上下文操作，而不是保存并恢复上下文操作。

- L14.15(2) OSStartHighRdy() 随后将 OSRunning 设置为 TRUE，以便后续对 OSTaskSwHook() 的调用能够执行保存和恢复操作。由于代码是用汇编语言编写的，无法从 C 编译器获取 TRUE 的精确值。因此，我假设 TRUE 为 1。

- L14.15(3) OSStartHighRdy() 随后从任务的 OS_TCB 中检索并加载堆栈指针。如前所述，我决定将堆栈指针存储在 TCB（即其 OS_TCB）的开头，以便从汇编语言更轻松地访问该指针。

- L14.15(4) OSStartHighRdy() 随后从任务的堆栈中恢复所有 CPU 整数寄存器的内容。

- L14.15(5) 执行 IRET 指令以执行从中断返回。请记住，任务的堆栈帧是创建得看起来好像发生了中断，并且所有 CPU 寄存器都已压入任务的堆栈。IRET 指令弹出任务地址并将其放入 CS:IP 寄存器，随后是要加载到 SW 寄存器的值（称为状态字或标志）。

如图 14.7 所示，执行 IRET 指令后，堆栈指针 (SS:SP) 指向任务的返回地址，看起来好像任务是由普通函数调用的。SS:SP+4 指向传递给任务的参数 pdata。换句话说，您的任务不知道它是由 OSStartHighRdy() 还是任何其他函数调用的！

### 14.05.02 OSCtxSw()

在 80x86 处理器上，通过执行软件中断指令来完成任务级上下文切换。ISR 必须向量到 OSCtxSw()。导致 µC/OS-II 向量到 OSCtxSw() 的事件序列始于当前任务调用 µC/OS-II 提供的服务，这会导致优先级更高的任务准备就绪。在服务调用结束时，µC/OS-II 调用函数 OS_Sched()，该函数得出结论：当前任务不再是最重要的运行任务。OS_Sched() 将优先级最高任务的 OS_TCB 地址加载到 OSTCBHighRdy，然后通过调用宏 OS_TASK_SW() 执行软件中断指令。请注意，变量 OSTCBCur 已经包含指向当前任务 OS_TCB 的指针。OSCtxSw() 的代码如清单 14.16 所示。图 14.8 显示了被挂起任务和被恢复任务的堆栈帧。

清单 14.16 OSCtxSw().

```
_OSCtxSw  PROC  FAR                   (1)
;
            PUSHA                       (2)
            PUSH  ES
            PUSH  DS
;
            MOV   AX, SEG _OSTCBCur
            MOV   DS, AX
;
```

```
Listing 14.16 OSCtxSw(). (Continued)

LES   BX, DWORD PTR DS:_OSTCBCur                      (3)
MOV   ES:[BX+2], SS
MOV   ES:[BX+0], SP
:
CALL  FAR PTR _OSTaskSwHook                           (4)
:
MOV   AX, WORD PTR DS:_OSTCBHighRdy+2                 (5)
MOV   DX, WORD PTR DS:_OSTCBHighRdy
MOV   WORD PTR DS:_OSTCBCur+2, AX
MOV   WORD PTR DS:_OSTCBCur, DX
:
MOV   AL, BYTE PTR DS:_OSPrioHighRdy                  (6)
MOV   BYTE PTR DS:_OSPrioCur, AL
:
LES   BX, DWORD PTR DS:_OSTCBHighRdy                  (7)
MOV   SS, ES:[BX+2]
MOV   SP, ES:[BX]
:
POP   DS                                              (8)
POP   ES
POPA
:
IRET                                                  (9)
:
_OSCtxSw   ENDP
```

F14.8(1)
L14.16(1) 在 80x86 处理器上，软件中断指令强制将 SW 寄存器压入当前任务的堆栈，随后是执行 INT 指令的任务的返回地址（先段后偏移）[即，调用 OS_TASK_SW() 的任务]。

F14.8(2)
L14.16(2) 要挂起任务的其余 CPU 寄存器被保存到当前任务的堆栈上。

F14.8(3)
L14.16(3) 新堆栈帧的指针被保存到任务的 OS_TCB 中。该指针由堆栈段（SS 寄存器）和堆栈指针（SP 寄存器）组成。µC/OS-II 中的 OS_TCB 组织方式是将堆栈指针放在 OS_TCB 结构的开头，以便使用汇编语言更轻松地保存和恢复堆栈指针。

L14.16(4) 随后调用用户可定义的任务切换钩子 OSTaskSwHook()。请注意，调用 OSTaskSwHook() 时，OSTCBCur 指向当前任务的 OS_TCB，而 OSTCBHighRdy 指向新任务的 OS_TCB。因此，您可以从 OSTaskSwHook() 访问每个任务的 OS_TCB。如果您从不打算使用上下文切换钩子，可以注释掉该调用，在上下文切换期间节省几个时钟周期。换句话说，如果您的移植不使用 OSTaskSwHook()，则没有必要经历调用和从函数返回的开销。但是，作为一般规则，我喜欢在不同移植之间保持调用一致。

- L14.16(5) 从 OSTaskSwHook() 返回后，OSTCBHighRdy 被复制到 OSTCBCur，因为新任务现在也是当前任务。

- L14.16(6) 同样，OSPrioHighRdy 被复制到 OSPrioCur，原因相同。

- F14.8(4)

- L14.16(7) 此时，OSCtxSw() 将处理器寄存器加载为新任务的上下文。此操作通过从新任务的 OS_TCB 中检索 SS 和 SP 寄存器来完成。

- F14.8(5)

- L14.16(8) 其余 CPU 寄存器从新任务的堆栈中弹出。

- F14.8(6)

- L14.16(9) 执行 IRET 指令以加载新任务的程序计数器和状态字。执行此指令后，处理器恢复执行新任务。

图 14.8 任务级上下文切换期间的 80x86 堆栈帧。

![](img/48effe1f78ef38c2e815fdb3029fd137_390_0.png)

请注意，在 OSCtxSw() 期间以及在用户可定义函数 OSTaskSwHook() 执行期间，中断均被禁用。

