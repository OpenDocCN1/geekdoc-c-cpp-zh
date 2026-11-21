
For reference, Listing 15.3 shows the code for OSTaskStkInit(), which is identical to the one shown in Chapter 14 (Listing 14.3).

## 15.04.02 OSFPInit()

### Listing 15.3 OS_CPU_C.C OSTaskStkInit().

```
OS_STK *OSTaskStkInit (void (*task)(void *pd),
void *pdata,
OS_STK *ptos,
INT16U opt)
{
INT16U *stk;

opt = opt;
stk = (INT16U *)ptos;
*stk-- = (INT16U)FP_SEG(pdata);
*stk-- = (INT16U)FP_OFF(pdata);
*stk-- = (INT16U)FP_SEG(task);
*stk-- = (INT16U)FP_OFF(task);
*stk-- = (INT16U)0x0202;
*stk-- = (INT16U)FP_SEG(task);
*stk-- = (INT16U)FP_OFF(task);
*stk-- = (INT16U)0xAAAA;
*stk-- = (INT16U)0xCCCC;
*stk-- = (INT16U)0xDDDD;
*stk-- = (INT16U)0xBBBB;
*stk-- = (INT16U)0x0000;
*stk-- = (INT16U)0x1111;
*stk-- = (INT16U)0x2222;
*stk-- = (INT16U)0x3333;
*stk-- = (INT16U)0x4444;
*stk = _DS;
return ((OS_STK *)stk);
}
```

OSFPInit() is called by OSInitHookEnd() when OSInit() is done initializing µC/OS-II's internal structures. OSFPInit() is basically used to initialize the floating-point context-switching mechanism presented in this chapter. OSFPInit() assumes that you enabled µC/OS-II's memory-management functions (i.e., you must set OS_MEM_EN to 1 in OS_CFG.H). The code for OSFPInit() is shown in Listing 15.4.

### Listing 15.4 OS_CPU_C.C OSFPInit().

```
#define OS_NTASKS_FP      (OS_MAX_TASKS + OS_N_SYS_TASKS - 1)       (1)
#define OS_FP_STORAGE_SIZE 128                                      (2)

static  OS_MEM  *OSFPPartPtr;                                       (3)
static  INT32U    OSFPPart[OS_NTASKS_FP][OS_FP_STORAGE_SIZE / sizeof(INT32U)]; (4)

void  OSFPInit (void)
{
    INT8U   err;

#if OS_TASK_STAT_EN
    OS_TCB  *ptcb;
    void    *pblk;
#endif

    OSFPPartPtr = OSMemCreate(&OSFPPart[0][0],                      (5)
                                  OS_NTASKS_FP,
                                  OS_FP_STORAGE_SIZE,
                                  &err);

#if OS_TASK_STAT_EN && OS_TASK_CREATE_EXT_EN
    ptcb      = OSTCBPrioTbl[OS_STAT_PRIO];                         (6)
    ptcb->OSTCBOpt |= OS_TASK_OPT_SAVE_FP;                          (7)
    pblk      = OSMemGet(OSFPPartPtr, &err);                        (8)
    if (pblk != (void *)0) {                                        (9)
        ptcb->OSTCBExtPtr = pblk;                                   (10)
        OSFPSave(pblk);                                             (11)
    }
#endif
}
```

- L15.4(1) Although not actually part of OSFPInit(), I defined this constant that is used to determine how many storage buffers are needed to save FPU register values. In this case, I decided to have as many buffers as I have tasks plus one for the statistic task as described below.

- L15.4(2) The 80x86 FPU requires 108 bytes of storage. I decided to allocate 128 bytes for future expansion. If you are tight on memory, you could save 20 bytes per task by setting this value to 108.

- L15.4(3) We are using a µC/OS-II memory partition for the storage of all the FPU contexts. OSFPPartPtr is a pointer to the partition created for this purpose. Because OSFPPartPtr is declared static, your application does not know it exists.

- L15.4(4) OSFPPart[][] is the actual partition that holds the storage for all of the FPU registers of all the tasks. As you can probably tell, you need to have at least

(OS_MAX_TASKS + 1) * 128

bytes of RAM (i.e., data space) for this partition. Because OSFPPart[][] is declared static, your application does not know it exists.

- L15.4(5) OSFPInit() tells µC/OS-II about this partition. You might recall that OSMemCreate() breaks the partition into memory blocks (each of 128 bytes) and links these blocks in a singly linked list. If an FPU storage block is needed, we simply need to call OSMemGet() (discussed in OSTaskCreateHook()).

- L15.4(6) I decided to change the attributes of OS_TaskStat() to allow it to perform floating-point math. You might wonder why I do this because OS_TaskStat() does not perform any floating-point operations. I did this because you might decide to extend the functionality of OS_TaskStat() through OSTaskStatHook() and possibly perform floating-point calculations. OSFPInit() finds the pointer to the statistic task’s OS_TCB.

- L15.4(7) The .OSTCBOpt flag is set indicating that OS_TaskStat() is a task that needs to save and restore floating-point registers because µC/OS-II doesn’t set this option by default.

- L15.4(8) I get a storage buffer that holds the contents of the floating-point registers for OS_TaskStat() when OS_TaskStat() is switched out.

- L15.4(9) It is always prudent to check for an invalid pointer.

- L15.4(10) The pointer to the FPU storage area is saved in the OS_TCB extension pointer, .OSTCBExtPtr. This process allows the context-switch code to know where floating-point registers are saved.

- L15.4(11) The function OSFPSave() (see OS_CPU_A.ASM) is called to store the current contents of the FPU registers at the location to which pblk points. It doesn’t really matter what the FPU registers contain when we do this. The important thing to realize is that the FPU registers contain valid values, whatever they are. OSFPSave() is discussed in Section 15.05.05, “OSFPSave()”.

You should be careful that your code doesn’t generate any floating-point exceptions (e.g., divide by zero) because µC/OS-II will not do anything about them. Run-time exceptions can, however, be avoided by adding range-testing code to your application. In fact, you should make it a practice to check for possible divide by zero and the like.

## 15.04.03 OSTaskCreateHook()

Listing 15.5 shows the code for OSTaskCreateHook(). Recall that OSTaskCreateHook() is called by OS_TCBInit() [which in turn is called by OSTaskCreate() or OSTaskCreateExt()].

### Listing 15.5 OS_CPU_C.C, OSTaskCreateHook().

```
void OSTaskCreateHook (OS_TCB *ptcb)
{
    INT8U err;
    void *pblk;

    if (ptcb->OSTCBOpt & OS_TASK_OPT_SAVE_FP) {
        pblk = OSMemGet(OSFPPartPtr, &err);
        if (pblk != (void *)0) {
            ptcb->OSTCBExtPtr = pblk;
            OSFPSave(pblk);
        }
    }
}
```

- L15.5(1) If you create a task that performs floating-point calculations, you must set the OS_TASK_OPT_SAVE_FP bit in opt argument of OSTaskCreateExt(). This option tells OSTaskCreateHook() that the task uses the FPU, and thus we need to save and restore the values of these registers during a context switch into or out of this task.

- L15.5(2) Because we are creating a task that uses the FPU, we need to allocate storage for the FPU registers.

- L15.5(3) Again, it's a good idea to validate the pointer.

- L15.5(4) The pointer to the storage area is saved in the OS_TCB of the task being created.

- L15.5(5) Again, the function OSFPSave() (see OS_CPU_A.ASM) is called to store the current contents of the FPU registers at the location to which pblk points. It doesn't really matter what the FPU registers contain when we do this. The important thing to realize is that the FPU registers contain valid values, whatever they are. OSFPSave() is discussed in Section 15.05.05, "OSFPSave()".

Figure 15.3 shows the relationship between some of the data structures after OSTaskCreateHook() has executed.

### Figure 15.3 Initialized stack and FPU register storage.

OS_TCB
.OSTCBStkPtr
.OSTCBExtPtr

Low Memory
DS = Current DS
ES = 0x4444
DI = 0x3333
SI = 0x2222
BP = 0x1111
SP = 0x0000
BX = 0xBBBB
DX = 0xDDDD
CX = 0xCCCC
AX = 0xAAAA
OFF task
SEG task
PSW = 0x0202
OFF task
SEG task
OFF pdata
SEG pdata
High Memory

Integer Registers
Task Stack

Memory Block from
OSFPPart[][]
128 bytes
FPU Registers

## 15.04.04 OSTaskDelHook()

You might recall that OSTaskDelHook() is called by OSTaskDel() to extend the functionality of OSTaskDel(). Because we allocated a memory block to hold the contents of the floating-point registers when the task was created, we need to deallocate the block when the task is deleted. Listing 15.6 shows how OSTaskDelHook() accomplishes this action.

### Listing 15.6 OS_CPU_C.C, OSTaskDelHook().

```
void OSTaskDelHook (OS_TCB *ptcb)
{
    if (ptcb->OSTCBOpt & OS_TASK_OPT_SAVE_FP) {
        if (ptcb->OSTCBExtPtr != (void *)0) {
            OSMemPut(OSFPPartPtr, ptcb->OSTCBExtPtr);
        }
    }
}
```

- L15.6(1)
- L15.6(2) We first need to confirm that we allocated a memory block that was used for floating-point context storage.
- L15.6(3) The memory block is returned to its proper memory partition.

## 15.04.05 OSTaskSwHook()

OSTaskSwHook() is used to extend the functionality of the context-switch code. You might recall that OSTaskSwHook() is called by OSStartHighRdy(), the task-level context-switch function OSCtxSw(), and the ISR context-switch function OSIntCtxSw(). Listing 15.7 shows how OSTaskSwHook() is implemented.

### Listing 15.7 OS_CPU_C.C, OSTaskSwHook().

```
void OSTaskSwHook (void)
{
    INT8U err;
    void *pblk;

    if (OSRunning == TRUE) {
        if (OSTCBCur->OSTCBOpt & OS_TASK_OPT_SAVE_FP) {
            pblk = OSTCBCur->OSTCBExtPtr;
            if (pblk != (void *)0) {
                OSFPSave(pblk);
            }
        }
    }
}
```
