# Listing 1.18 Example #3, TEST.C, empty hook functions. (Continued)

```
```c
void OSTaskIdleHook (void)
{
}

void OSTCBInitHook (OS_TCB *ptcb)
{
    ptcb = ptcb;
}

void OSTimeTickHook (void)
{
}
```
```

The code for OSTaskSwHook() is shown in Listing 1.19 and allows us to measure the execution time of each task, keeps track of how often each task executes, and accumulates total execution times of each task. OSTaskSwHook() is called when µC/OS-II switches from a low priority task to a higher priority task.

# Listing 1.19 The task switch hook, OSTaskSwHook().

```
```c
void OSTaskSwHook (void)
{
    INT16U    time;
    TASK_USER_DATA *puser;

    time = PC_ElapsedStop();                    (1)
    PC_ElapsedStart();                          (2)
    puser = OSTCBCur->OSTCBExtPtr;              (3)
    if (puser != (TASK_USER_DATA *)0) {         (4)
        puser->TaskCtr++;                       (5)
        puser->TaskExecTime  = time;            (6)
        puser->TaskTotExecTime += time;         (7)
    }
}
```
```

L1.19(1) A timer on the PC obtains the execution time of the task being switched out through PC_ElapsedStop().