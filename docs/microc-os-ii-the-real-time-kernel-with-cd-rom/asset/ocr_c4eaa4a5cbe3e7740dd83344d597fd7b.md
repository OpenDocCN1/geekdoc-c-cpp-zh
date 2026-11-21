# 15.03.05 OS_CPU.H, Tick Rate

I also decided (see Chapter 14 for additional details) to change the tick rate of the PC from the standard 18.20648Hz to 200Hz (i.e., 5ms between ticks).

# Listing 15.2 OS_CPU.H (Continued)

```
OS_CPU_EXT INT8U OSTickDOSCtr; (10)
```

L15.2(10) This statement declares an 8-bit variable (OSTickDOSCtr) that keeps track of the number of times the ticker is called. Every 11th time, the DOS-tick handler is called. OSTickDOSCtr is used in OS_CPU_A.ASM and really only applies to a PC environment.

# 15.03.06 OS_CPU.H, Floating-Point Functions

This port defines three special functions that are specific to the floating-point capabilities of the 80x86. In other words, I had to add three new functions to the port to handle the floating-point hardware.

# Listing 15.2 OS_CPU.H (Continued)

```
void OSFPInit(void); (11)
void OSFPRestore(void *pblk); (12)
void OSFPSave(void *pblk); (13)
```

L15.2(11) A function has been added to initialize the floating-point handling mechanism described in this port.

L15.2(12) OSFPRestore() is called to retrieve the value of the floating-point registers when a task is being switched in. OSFPRestore() is actually written in assembly language and is thus found in OS_CPU_A.ASM.

L15.2(13) OSFPSave() is called to save the current value of the floating-point registers when a task is being suspended. OSFPSave() is also written in assembly language and found in OS_CPU_A.ASM.

# 15.04 OS_CPU_C.C

As mentioned in Chapters 13 and 14, the µC/OS-II port requires that you write ten fairly simple C functions:

+   - OSTaskStkInit()
+   - OSTaskCreateHook()
+   - OSTaskDelHook()
+   - OSTaskSwHook()
+   - OSTaskIdleHook()
+   - OSTaskStatHook()
+   - OSTimeTickHook()
+   - OSInitHookBegin()
+   - OSInitHookEnd()
+   - OSTCBInitHook()