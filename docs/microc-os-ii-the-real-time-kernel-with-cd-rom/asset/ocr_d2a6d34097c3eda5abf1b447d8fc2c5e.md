OSTaskSwHook(). As previously discussed, OSTaskSwHook() first saves the current contents of the FPU registers into the storage area allocated to the current task. This storage is pointed to by the .OSTCBExtPtr field of the current task’s OS_TCB. The FPU registers are then loaded with the values stored in the new task’s storage area. Again, the .OSTCBExtPtr field of the new task points to the storage area of the floating-point registers.

+   L15.16(2) Upon returning from OSTaskSwHook(), OSTCBHighRdy is copied to OSTBCur because the new task is now also the current task.

+   L15.16(3) OSPrioHighRdy is also copied to OSPrioCur for the same reason.

+   F15.5(4)

+   L15.16(4) At this point, OSCtxSw() loads the processor’s registers with the new task’s context. This action is done by retrieving the SS and SP registers from the new task’s OS_TCB.

+   F15.5(5)

+   L15.16(5) The remaining CPU registers are pulled from the stack.

+   F15.5(6)

+   L15.16(6) An IRET instruction is executed in order to load the new task’s program counter and status word. After this instruction, the processor resumes execution of the new task.

Note that interrupts are disabled during OSIntCtxSw() and also during execution of OSTaskSwHook().

# 15.05.04 OSTickISR()

As mentioned in Section 15.03.05, “OS_CPU.H, Tick Rate”, the tick rate of an RTOS should be set between 10 and 100Hz. On the PC, however, the ticker occurs every 54.93ms (18.20648Hz) and is obtained by a hardware timer that interrupts the CPU. Recall that I reprogrammed the tick rate to 200Hz because it was a multiple of 18.20648Hz. The ticker on the PC is assigned to vector 0x08, but µC/OS-II redefined it so that it vectors to OSTickISR() instead. Because of this change, the PC’s tick handler is saved [see PC.C, PC_DOSSaveReturn()] in vector 129 (0x81). To satisfy DOS, however, the PC’s handler is called every 54.93ms. OSTickISR() for this port is identical to the OSTickISR() presented in Section 14.05.04, “OSTickISR()”, and thus there is no need to repeat the description here. I did, however, include the code in Listing 15.17 for your convenience.

# Listing 15.17 OSTickISR().

```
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