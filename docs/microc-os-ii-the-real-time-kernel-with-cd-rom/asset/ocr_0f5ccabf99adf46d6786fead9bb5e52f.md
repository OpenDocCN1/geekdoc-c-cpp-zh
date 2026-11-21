# Listing 4.12  Task requesting to delete itself. (Continued)

```
pdata = pdata;
for (;;) {
    /* Application code */
    if (OSTaskDelReq(OS_PRIO_SELF) == OS_TASK_DEL_REQ) {      (1)
        Release any owned resources;                          (2)
        De-allocate any dynamic memory;
        OSTaskDel(OS_PRIO_SELF);                              (3)
    } else {
        /* Application code */
    }
}
```

L4.12(1) When OSTaskDelReq() returns OS_TASK_DEL_REQ to its caller, it indicates that another task
has requested that this task needs to be deleted.

L4.12(3) In this case, the task to be deleted releases any resources owned and calls
OSTaskDel(OS_PRIO_SELF) to delete itself. As previously mentioned, the code for the
task is not actually deleted. Instead, µC/OS-II simply does not schedule the task for exec-
ution. In other words, the task code no longer runs. You can, however, recreate the task
by calling either OSTaskCreate() or OSTaskCreateExt().

The code for OSTaskDelReq() is shown in Listing 4.13. As usual, OSTaskDelReq() needs to check
for boundary conditions.

# Listing 4.13  OSTaskDelReq().

```
INT8U  OSTaskDelReq (INT8U prio)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif
    BOOLEAN    stat;
    INT8U      err;
    OS_TCB    *ptcb;

#if OS_ARG_CHK_EN > 0
    if (prio == OS_IDLE_PRIO) {                               (1)
        return (OS_TASK_DEL_IDLE);
    }
}
```