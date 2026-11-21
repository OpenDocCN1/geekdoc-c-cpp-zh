
The code is shown in Listing 15.16 and is identical to the OSIntCtxSw() presented in Chapter 14. The floating-point registers are handled by OSTaskSwHook(). Figure 15.5 shows the context-switch process from OSIntCtxSw()’s point of view.

### Figure 15.5 80x86 stack frames and FPU storage during an interrupt-level context switch.

![](img/48effe1f78ef38c2e815fdb3029fd137_426_0.png)

As in Chapter 14, let’s assume that the processor receives an interrupt. Let’s also suppose that interrupts are enabled. The processor completes the current instruction and initiates an interrupt-handling procedure.

- F15.5(1) The 80x86 automatically pushes the processor’s SW register, followed by the return address of the interrupted task, onto the stack. The CPU then vectors to the proper ISR. µC/OS-II requires that your ISR begin by saving the rest of the processor’s integer registers. After the registers are saved, µC/OS-II requires that you also save the contents of the stack pointer in the task’s OS_TCB.

Your ISR then needs either to call OSIntEnter() or to increment the global variable OSIntNesting by one. At this point, we can assume that the task is suspended and that we could, if needed, switch to a different task.

The ISR can now start servicing the interrupting device and possibly make a higher priority task ready. This action occurs if the ISR sends a message to a task by calling OSFlagPost(), OSMboxPost(), OSMboxPostOpt(), OSQPostFront(), OSQPost(), or OSQPostOpt(). A higher priority task can also be resumed if the ISR calls OSTaskResume(), OSTimeTick(), or OSTimeDlyResume().

Assume that a higher priority task is made ready to run by the ISR. µC/OS-II requires that an ISR calls OSIntExit() when it has finished servicing the interrupting device. OSIntExit() basically tells µC/OS-II that it's time to return to task-level code if all nested interrupts have completed. In other words, when OSIntNesting is decremented to 0 by OSIntExit(), OSIntExit() returns to task-level code.

When OSIntExit() executes, it notices that the interrupted task is no longer the task that needs to run because a higher priority task is now ready. In this case, the pointer OSTCBHighRdy is made to point to the new task's OS_TCB, and OSIntExit() calls OSIntCtxSw() to perform the context switch.

### Listing 15.16 OSIntCtxSw().

```asm
_OSIntCtxSw PROC  FAR
;
        CALL    FAR PTR _OSTaskSwHook                     (1)
;
        MOV     AX, SEG _OSTCBCur
        MOV     DS, AX
;
        MOV     AX, WORD PTR DS:_OSTCBHighRdy+2           (2)
        MOV     DX, WORD PTR DS:_OSTCBHighRdy
        MOV     WORD PTR DS:_OSTCBCur+2, AX
        MOV     WORD PTR DS:_OSTCBCur, DX
;
        MOV     AL, BYTE PTR DS:_OSPrioHighRdy            (3)
        MOV     BYTE PTR DS:_OSPrioCur, AL
;
        LES     BX, DWORD PTR DS:_OSTCBHighRdy            (4)
        MOV     SS, ES:[BX+2]
        MOV     SP, ES:[BX]
;
        POP     DS                                          (5)
        POP     ES
        POPA
;
        IRET                                                (6)
;
_OSIntCtxSw ENDP
```

- F15.5(2)
- F15.5(3)
- L15.16(1) The first thing OSIntCtxSw() does is call OSTaskSwHook(). Note that when OSTaskSwHook() is called, OSTCBCur points to the current task's OS_TCB, while OSTCBHighRdy points to the new task's OS_TCB. You can thus access each task's OS_TCB from OSTaskSwHook(). As previously discussed, OSTaskSwHook() first saves the current contents of the FPU registers into the storage area allocated to the current task. This storage is pointed to by the .OSTCBExtPtr field of the current task’s OS_TCB. The FPU registers are then loaded with the values stored in the new task’s storage area. Again, the .OSTCBExtPtr field of the new task points to the storage area of the floating-point registers.

- L15.16(2) Upon returning from OSTaskSwHook(), OSTCBHighRdy is copied to OSTCBCur because the new task is now also the current task.

- L15.16(3) OSPrioHighRdy is also copied to OSPrioCur for the same reason.

- F15.5(4)

- L15.16(4) At this point, OSCtxSw() loads the processor’s registers with the new task’s context. This action is done by retrieving the SS and SP registers from the new task’s OS_TCB.

- F15.5(5)

- L15.16(5) The remaining CPU registers are pulled from the stack.

- F15.5(6)

- L15.16(6) An IRET instruction is executed in order to load the new task’s program counter and status word. After this instruction, the processor resumes execution of the new task.

Note that interrupts are disabled during OSIntCtxSw() and also during execution of OSTaskSwHook().

## 15.05.04 OSTickISR()

As mentioned in Section 15.03.05, “OS_CPU.H, Tick Rate”, the tick rate of an RTOS should be set between 10 and 100Hz. On the PC, however, the ticker occurs every 54.93ms (18.20648Hz) and is obtained by a hardware timer that interrupts the CPU. Recall that I reprogrammed the tick rate to 200Hz because it was a multiple of 18.20648Hz. The ticker on the PC is assigned to vector 0x08, but µC/OS-II redefined it so that it vectors to OSTickISR() instead. Because of this change, the PC’s tick handler is saved [see PC.C, PC_DOSSaveReturn()] in vector 129 (0x81). To satisfy DOS, however, the PC’s handler is called every 54.93ms. OSTickISR() for this port is identical to the OSTickISR() presented in Section 14.05.04, “OSTickISR()”, and thus there is no need to repeat the description here. I did, however, include the code in Listing 15.17 for your convenience.

### Listing 15.17 OSTickISR().

```asm
_OSTickISR PROC FAR
;
PUSHA
PUSH ES
PUSH DS
;
MOV AX, SEG(_OSIntNesting)
MOV DS, AX
INC BYTE PTR DS:_OSIntNesting
;
CMP BYTE PTR DS:_OSIntNesting, 1
```

### Listing 15.17 OSTickISR(). (Continued)

```asm
JNE SHORT _OSTickISR1
MOV AX, SEG(_OSTCBCur)
MOV DS, AX
LES BX, DWORD PTR DS:_OSTCBCur
MOV ES:[BX+2], SS
MOV ES:[BX+0], SP
;
_OSTickISR1:
MOV AX, SEG(_OSTickDOSCtr)
MOV DS, AX
DEC BYTE PTR DS:_OSTickDOSCtr
CMP BYTE PTR DS:_OSTickDOSCtr, 0
JNE SHORT _OSTickISR2
;
MOV BYTE PTR DS:_OSTickDOSCtr, 11
INT 081H
JMP SHORT _OSTickISR3
_OSTickISR2:
MOV AL, 20H
MOV DX, 20H
OUT DX, AL
;
_OSTickISR3:
CALL FAR PTR _OStimeTick
;
CALL FAR PTR _OSIntExit
;
POP DS
POP ES
POPA
;
IRET
;
_OSTickISR ENDP
```

## 15.05.05 OSFPSave()

OSFPSave() is not normally part of a µC/OS-II port. OSFPSave() basically takes the contents of the floating-point registers and saves them at the address passed to OSFPSave(). OSFPSave() is called from C but is written in assembly language because the function must execute an FPU instruction that is not available from C. OSFPSave() is called by the C functions OSFInit(), OSTaskCreateHook(), and OSTaskSwHook() as follows

`OSFPSave(void *pblk);`

where pblk is the address of a storage area large enough to hold the FPU context and must be at least 108 bytes. Listing 15.18 shows the code for OSFPSave().

### Listing 15.18 OSFPSave().

```asm
_OSFPSave PROC FAR
;
PUSH BP (1)
MOV BP,SP
PUSH ES
PUSH BX
;
LES BX, DWORD PTR [BP+6] (2)
;
FSAVE ES:[BX] (3)
;
POP BX (4)
POP ES
POP BP
;
RET (5)
;
_OSFPSave ENDP
```

- L15.18(1) OSFPSave() saves integer registers onto the current task's stack because they are needed by this function.
- L15.18(2) The pointer passed to OSFPSave() as an argument is loaded into ES:BX.
- L15.18(3) The FPU instruction FSAVE is executed. This instruction saves the whole context of the FPU (108 bytes worth) at the address found in ES:BX.
- L15.18(4) The temporary registers are retrieved from the stack.
- L15.18(5) OSFPSave() returns to its caller.

## 15.05.06 OSFPRestore()

OSFPRestore() is also not normally part of a µC/OS-II port. OSFPRestore() basically loads the FPU registers with the contents of a memory buffer pointed to by the address passed to OSFPRestore(). OSFPRestore() is called from C but is written in assembly language because the function must execute an FPU instruction that is not available from C. OSFPRestore() is only called by OSTaskSwHook() as follows

`OSFPRestore(void *pblk);`

where pblk is the address of a storage area large enough to hold the FPU context and must be at least 108 bytes. Listing 15.19 shows the code for OSFPRestore().

### Listing 15.19 OSFPRestore().

```asm
_OSFPRestore PROC FAR
;
        PUSH    BP              (1)
        MOV     BP,SP
        PUSH    ES
        PUSH    BX
;
        LES     BX, DWORD PTR [BP+6]      (2)
;
        FRSTOR  ES:[BX]                   (3)
;
        POP     BX                        (4)
        POP     ES
        POP     BP
;
        RET                               (5)
;
_OSFPRestore ENDP
```

- L15.19(1) OSFPRestore() saves integer registers onto the current task's stack because they are needed by this function.
- L15.19(2) The pointer passed to OSFPRestore() as an argument is loaded into ES:BX.
- L15.19(3) The FPU instruction FRSTOR is executed. This instruction loads the FPU with the contents of the memory location pointed to by ES:BX.
- L15.19(4) The temporary registers are retrieved from the stack.
- L15.19(5) OSFPRestore() returns to its caller.

## 15.06 Memory Usage

The only code that has changed in this chapter from the code provided in Chapter 14 is OS_CPU_A.ASM, OS_CPU_C.C, and OS_CPU.H. These files add only an additional 164 bytes of code space (ROM).
