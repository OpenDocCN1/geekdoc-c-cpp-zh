# # 15.04.04 OSTaskDelHook()

You might recall that OSTaskDelHook() is called by OSTaskDel() to extend the functionality of OSTaskDel(). Because we allocated a memory block to hold the contents of the floating-point registers when the task was created, we need to deallocate the block when the task is deleted. Listing 15.6 shows how OSTaskDelHook() accomplishes this action.

# # Listing 15.6 OS_CPU_C.C, OSTaskDelHook().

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

+   - L15.6(1)
+   - L15.6(2) We first need to confirm that we allocated a memory block that was used for floating-point context storage.
+   - L15.6(3) The memory block is returned to its proper memory partition.

# # 15.04.05 OSTaskSwHook()

OSTaskSwHook() is used to extend the functionality of the context-switch code. You might recall that OSTaskSwHook() is called by OSStartHighRdy(), the task-level context-switch function OSCtxSw(), and the ISR context-switch function OSIntCtxSw(). Listing 15.7 shows how OSTaskSwHook() is implemented.

# # Listing 15.7 OS_CPU_C.C, OSTaskSwHook().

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