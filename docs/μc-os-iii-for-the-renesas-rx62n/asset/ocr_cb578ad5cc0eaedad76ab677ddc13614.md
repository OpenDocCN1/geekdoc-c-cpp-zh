In Listing 15-4, `OSQPost()` and `OSQPend()` are replaced with `OSTaskQPost()` and `OSTaskQPend()` for the RPM measurement example. Notice that the code is slightly simpler to use and does not require creating a separate message queue object. However, when creating the RPM task, it is important to specify the size of the message queue used by the task and compile the application code with `OS_CFG_TASK_Q_EN` set to 1. The differences between using message queues and the task's message queue will be explained.

```
```c
OS_TCB   RPM_TCB;
OS_STK   RPM_Stk[1000];                                  (1)
CPU_INT32U DeltaCounts;
CPU_INT32U CurrentCounts ;
CPU_INT32U PreviousCounts ;

void  main (void)
{
    OS_ERR  err ;
    OSInit(&err) ;

    void  OSTaskCreate (OS_TCB   *p_tcb,                      (2)
                        CPU_CHAR   *p_name,
                        OS_TASK_PTR p_task,
                        void       *p_arg,
                        PRIO        prio,
                        CPU_STK     *p_stk_base,
                        CPU_STK_SIZE stk_limit,
                        CPU_STK_SIZE stk_size,
                        OS_MSG_QTY  q_size,
                        OS_TICK     time_tick,
                        void        *p_ext,
                        OS_OPT      opt,
                        OS_ERR      *p_err);

    OSStart(&err) ;
}
```
```